# Design

This document describes how llsh works and why it is built this way. It assumes that you have read the [problem and the requirements](requirements.md). The [specification](spec.md) defines the exact behavior.

1. [Overview](#1-overview)
2. [How a command runs](#2-how-a-command-runs)
3. [The cage](#3-the-cage)
4. [Programs outside the cage](#4-programs-outside-the-cage)
5. [Services](#5-services)
6. [Reporting denials](#6-reporting-denials)
7. [The rules](#7-the-rules)
8. [Known limitations](#8-known-limitations)
9. [Alternatives considered](#9-alternatives-considered)
10. [Requirements coverage](#10-requirements-coverage)
11. [Design constraints](#11-design-constraints)

## 1. Overview

The agent starts llsh instead of `/bin/bash`, with the arguments that it would pass to bash. Each start of llsh by the agent is an *invocation*. llsh runs bash in a *cage*, a set of restrictions that the kernel enforces. A *command* is bash or any other process that runs in this cage. The text that the agent passes to the shell is a *command line*.

```
+-- HOST --------------------------------------------------------------------------+
|                                                                                  |
|  coding agent ----> llsh                                                         |
|                      |                                                           |
|                      | starts the broker, which starts bash in the cage          |
|                      v                                                           |
|  +-- CAGE -------------------+        +-- BROKER -----+   +-- CAGE OF gh -----+  |
|  |                           |        |               |   |                   |  |
|  |  bash                     |        |  checks the   |   |  gh               |  |
|  |   |                       |  (1)   |  default      |   |  can also read    |  |
|  |   +-- gh pr list ---------|------->|  rules and    |-->|  ~/.config/gh     |  |
|  |   |                       |        |  the rule     |   |                   |  |
|  |   |                       |        |  file         |   +-------------------+  |
|  |   |                       |        |               |                          |
|  |   +-- make                |        |               |   +-- SERVICES -------+  |
|  |        |                  |  (2)   |               |   |                   |  |
|  |        +-- tests ---------|------->|               |-->|  tmux, Docker,    |  |
|  |                           |        |               |   |  systemd --user   |  |
|  |                           |        +---------------+   |                   |  |
|  |  can read files, write to |                            +-------------------+  |
|  |  the repository and the   |                                                   |
|  |  temporary directories,   |                                                   |
|  |  use the network          |                                                   |
|  |                           |                                                   |
|  |  cannot read credentials, |                                                   |
|  |  write elsewhere, use the |                                                   |
|  |  services of the user     |                                                   |
|  +---------------------------+                                                   |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

1. An `allow outside` rule names `gh`, which is therefore a *program with a rule*, and matches the arguments `pr list`, so the broker starts `gh` outside the cage, in a cage of its own ([section 2.2](#22-a-program-with-a-rule-gh-pr-list--head--3)).
2. When a command, or a program in a cage of its own, connects to a socket, sends a signal, or makes a *permission change* (a change of the permissions, the owner or the extended attributes of a file), the kernel suspends the system call, and the broker decides whether it is carried out (sections [3.5](#35-permissions-and-signals) and [5](#5-services)).

| Part | Location | Task |
|---|---|---|
| **cage** | in the kernel | restricts bash and every process that descends from it |
| **broker** | outside the cage, one per invocation | decides whether a program runs outside the cage, and starts it there; decides about the system calls of note 2 |
| **library** | in every dynamically linked program that runs in the cage or in the cage of a program | when the program executes a program with a rule, executes the messenger instead; reports denied operations to the broker |
| **messenger** | in the cage, in place of a program with a rule | passes the request to run this program outside the cage to the broker |
| **keeper** | outside the cage, one per program that the broker starts there | puts the program into the program's own cage and reports its exit status to the broker |
| **rules** | in two files: the default rules, which are installed with llsh, and the rule file of the user, which is `~/.config/llsh.conf` if llsh is installed in the home directory | state what commands, and programs that run outside the cage, can and cannot do |

*The cage*, without qualification, is the cage of the commands, and *outside* always means outside this cage. A program that a command executes runs outside the cage only if the broker starts it, which it does only if an `allow outside` rule names the program and matches its arguments. Such a program runs in a cage of its own, as `gh` does, or without a cage if one of its indented rules is `allow everything`.

The rules are enforced by the kernel, through the cage, and by the broker. The library enforces nothing: a program into which it is not loaded, such as a statically linked program, is in the same cage as every other command and gains no access. It can only lose access: a program with a rule that it executes by path runs in the cage as an ordinary command ([section 4.2](#42-how-a-request-reaches-the-broker)).

llsh and the broker are ordinary processes of the user. llsh has no daemon, and no part of llsh runs as root.

## 2. How a command runs

### 2.1 An ordinary command: `make test`

1. The agent starts `llsh -c 'make test'`. llsh reads the rules and starts the broker.
2. The broker starts a child, which puts itself into the cage and executes `/bin/bash -c 'make test'`.
3. bash starts `make`, and `make` starts the compiler. All three are in the cage, because a process inherits the cage of its parent.
4. bash exits, and llsh exits with the same status.

None of these programs has a rule, so the broker decides only if one of them makes a system call that [note 2 of the overview](#1-overview) names.

### 2.2 A program with a rule: `gh pr list | head -3`

The default rules contain, slightly shortened, this rule for `gh`. The second line is an *indented rule*: it applies only to the program that the rule above it names.

```
allow outside gh (pr|issue|repo) ...
    allow read ~/.config/gh
```

1. bash parses the command line, creates a pipe, and prepares to start two programs: `gh` with the arguments `pr` and `list`, and `head` with `-3`.
2. When bash executes `gh`, the library in bash finds that `gh` is a program with a rule. It executes the messenger instead, which passes the request to the broker ([section 4.2](#42-how-a-request-reaches-the-broker)).
3. The broker compares the arguments with the rules for `gh`. The rule above matches, because the first argument is `pr`.
4. The broker starts `gh` outside the cage, in a cage of its own, which differs from the commands' cage only in that `gh` can read `~/.config/gh`. The output of `gh` goes into the pipe that bash created.
5. `gh` exits, and bash receives its exit status as if bash had started `gh` itself.

If `gh` is started in another way, for example through a variable, as in `$TOOL pr list`, or from a script, only step 1 differs. Steps 2 to 5 depend on the program that is executed and on its arguments, not on the text of the command line.

### 2.3 A denied operation: `echo 'alias ll="ls -l"' >> ~/.bashrc`

1. bash opens `~/.bashrc` for writing. The home directory is not among the directories that commands can write to, and no `allow write` rule names the file, so the kernel makes the call fail with `EACCES`.
2. The library in bash asks the kernel whether the file permissions alone would have allowed the write. They would, because `~/.bashrc` belongs to the user, so the cage is the cause, and the library reports the denial to the broker ([section 6](#6-reporting-denials)).
3. bash exits, and llsh prints a message for the denial that the broker has recorded. The message names only some of the writable directories ([specification](spec.md#6-messages)).

```
/bin/bash: line 1: /home/ann/.bashrc: Permission denied
llsh: denied: write ~/.bashrc (bash). Commands can write to ~/src/app and /tmp. If this is needed, ask the user to do it.
```

## 3. The cage

### 3.1 Why Landlock

[Landlock](https://docs.kernel.org/userspace-api/landlock.html) is a kernel feature with which a process restricts itself and all of its later descendants. Landlock changes nothing that the restricted process sees: files keep their owners, the processes and the network are those of the host, and Landlock adds no mounts and no placeholder files. Commands in the cage therefore see the machine as it is, unlike commands in a *sandbox* (the confinement that is built into an agent) that is built from namespaces. Landlock also needs no root privileges, and it works on Ubuntu, which by default prevents ordinary users from creating user namespaces.

llsh requires Landlock ABI 3 (Linux 6.2), which provides all file access rights that llsh uses.

### 3.2 Files

The child of the broker builds the Landlock ruleset as follows:

1. **Reading** is allowed everywhere except for [unreadable](#72-what-commands-cannot-read) paths. Landlock can only allow, and a Landlock rule for a directory covers everything below it. A directory with an unreadable path below it, such as the home directory with `~/.ssh`, therefore gets no such rule: commands can list it, and each of its entries that is not unreadable gets a Landlock rule of its own. An entry that has an unreadable path below it, such as `~/.config` with `~/.config/gh`, is divided into its entries in the same way, which happens to only a few directories.
2. **Writing** is allowed everywhere below the [start directory](#71-where-commands-can-write), the temporary directories such as `/tmp`, the directories of `--add-dir`, and the directories of `allow write` rules, unless a protected path or a `deny` rule excludes the directory (sections [7.1](#71-where-commands-can-write) and [7.2](#72-what-commands-cannot-read)). Below the first three, everything is readable too. An `allow write` rule does not make an unreadable path readable. If an `allow write` rule names a single file, commands can change its content but cannot replace, rename or delete it, because these operations change the directory that contains it, which the rule does not make writable.
3. A path that an `allow read` rule makes readable gets its own Landlock rules. If a more specific rule makes a path below it unreadable, the directories above that path are divided into their entries as in step 1.
4. In `/dev` and `/proc`, commands can read and write whatever the file permissions allow the user.

If a file system is mounted in two places, an unreadable path on it is unreadable below both mount points. llsh reads the mount points from `/proc/self/mountinfo`.

In a directory that is divided into its entries as in step 1, only the entries that exist when the cage is built have a Landlock rule. An entry that is created or replaced there later, for example a new `~/.gitconfig` in the home directory, cannot be read by the commands of an invocation that is already running, only by those of a later one.

**Open file descriptors.** As long as a command runs in the commands' cage, the broker holds a file descriptor open for every file and directory that has a Landlock rule in this cage. A [keeper](#34-processes) does the same for the cage of its program. A Landlock rule is bound to an inode, not to a name, and the file system of the Windows drives in WSL 2 (9p) creates a new inode for a file as soon as no process holds the old one open. Without the descriptor, the rule would refer to an inode that no path leads to any more. Nothing would become accessible that should not be, but commands could not even read the files that the rule was meant to allow, and so could not work on such a drive. Although the broker holds a directory open, a Windows program can still rename it. Other file systems do not need the descriptors, but the broker and the keepers hold them everywhere, so that llsh does not have to know which file systems need them.

### 3.3 System calls

The cage also contains a seccomp filter, for the operations that llsh cannot restrict with Landlock. Depending on the system call, the kernel makes the call fail at once, or suspends it and notifies the broker (seccomp user notification).

| Call | Treatment | Reason |
|---|---|---|
| `connect` | the kernel suspends the call and notifies the broker, which decides | see [Services](#5-services) |
| the calls that make a permission change | as for `connect` | see [Permissions and signals](#35-permissions-and-signals) |
| the calls that send a signal, including those of the 32-bit interface | as for `connect` | see [Permissions and signals](#35-permissions-and-signals) |
| the calls that open, create, rename or delete a file, and `access`; in each case only if the code of the program itself, and not a shared library, makes the call | the kernel suspends the call and notifies the broker, which records the call if the cage is going to deny it and answers `access` itself | the broker needs these calls only for the messages about programs that bypass the C library, see [Reporting denials](#6-reporting-denials) |
| `io_uring_setup` | fails with `ENOSYS` | through `io_uring`, a program could open a connection without making a `connect` call that the filter sees. A program that does not depend on `io_uring` uses the ordinary system calls after this error |
| in the 32-bit interface, `connect` and the calls that make a permission change; all calls of the x32 interface | fail with `ENOSYS` | the arguments of these calls are laid out differently from those of the 64-bit calls |
| calls with a number above the highest one that llsh knows | fail with `ENOSYS` | a system call that is added to the kernel after this version of llsh could connect, make a permission change or send a signal without a notification to the broker. After `ENOSYS`, programs use an older call, as they do on an older kernel |
| `ioctl` with `TIOCSTI` or `TIOCLINUX` | fails with `EPERM` | these requests insert text into the input of the terminal, and the user's shell that reads from it runs outside the cage and would execute the text |
| `prctl(PR_SET_DUMPABLE, 0)` | does nothing and reports success | `ssh-agent` and other programs make this call so that no other process of the user can read their memory. If the call took effect, the broker too could no longer read the arguments of their system calls, such as the address of a `connect`. Ignoring the call exposes little. Landlock prevents the commands of other invocations from reading this memory, because the process is outside their cage. Where `ptrace_scope` is 1, Yama ([Processes](#34-processes)) allows a command of the same invocation to read this memory only if that command is an ancestor of the process |

The broker sets `no_new_privs` for itself, and its descendants inherit this flag. The kernel then ignores the setuid and setgid bits of the program files that these processes execute, so `sudo` and other setuid programs gain no privileges, even if they have a rule or are started by a program with a rule.

### 3.4 Processes

```
agent --- llsh --- broker --+-- bash --- commands                (cage)
                            |
                            +-- keeper --- gh --- what gh starts (cage of gh)
```

- **llsh** waits for bash and exits as soon as bash has, even if commands are still running in the background, because the agent waits for llsh.
- The **broker** keeps running after llsh has exited, as long as a command runs in the background. It is in a process group of its own, so that it survives when the agent kills the process group of llsh.
- The broker is an ancestor of bash. To decide about a `connect` or a `chmod`, it reads the address or the path from the memory of the calling process, and on Ubuntu, which sets `ptrace_scope` to 1, the kernel's security module [Yama](https://docs.kernel.org/admin-guide/LSM/Yama.html) allows only an ancestor of a process to read its memory. llsh is an ancestor of bash too, but exits when bash exits, while a background command may keep running. The broker is therefore a separate process between llsh and bash. If it only had to start programs such as `gh`, it could be a sibling of bash.
- Each program that the broker starts outside the cage has a **keeper** of its own, a small llsh process that is its parent. The keeper puts the program into the program's own cage, unless one of its indented rules is `allow everything`, and reports its exit status to the broker. The keeper itself is not in that cage.
- The broker and the keepers are subreapers (`PR_SET_CHILD_SUBREAPER`): when the parent of one of their descendants exits, the kernel makes the nearest broker or keeper above the orphaned process its new parent. Both stay until their last descendant has exited, so a daemon, which detaches from the process that started it, remains below the same broker or keeper in this tree. The position of a process in this tree identifies it: llsh looks for the nearest broker or keeper among the ancestors of the process. If this is a broker, the process is a command. If it is a keeper, the process belongs to a program that runs outside the cage.

### 3.5 Permissions and signals

Landlock protects the content of a file but has no access right for changing its permissions. Landlock can restrict signals, but only to the cage of the sender. Each invocation has a cage of its own, so with this restriction a command could no longer stop a server that a command of an earlier invocation started. llsh therefore does not use it. With Landlock alone, a mistake such as `chmod -R 000 ~` would change the files of the user, and `pkill node` would kill the user's own processes. The kernel therefore suspends the calls that make a permission change and the calls that send a signal, and notifies the broker, as it does for `connect`:

- **Permission changes.** A program can make them only on a file or directory to which it can write. The broker resolves the path as the kernel would for the program: relative to the program's working directory, and with `/proc/self` standing for the program, not for the broker. It then makes the change itself, on the file that it has resolved, so that the program cannot put another file at the path after the decision. The broker runs as the same user as the program, so the change has the result of the program's own call.
- **Signals.** A program can send a signal to the processes that the user has started through llsh, directly or by way of an agent, in any invocation: commands, programs outside the cage, and the processes that these programs start. It cannot signal the agent, the user's other processes, or the processes of llsh outside the cage. The broker decides by the position of the target in the tree in [Processes](#34-processes). If the call names a single process by its process ID, the broker only decides, and the kernel delivers the signal. If the call names a process group, all processes, or a process by a file descriptor, the broker itself sends the signal to those of the named processes that the program can signal. A program in a PID namespace of its own, such as parts of Chrome, can name only the processes in that namespace, and its process IDs denote other processes outside it. The broker therefore lets the kernel carry out the signal calls of such a program without a decision.

The user writes no rule for either check. While the broker decides, only a signal that kills the program interrupts the suspended call (`SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV`). Without this flag, a signal that the program handles would interrupt the call, and the program would repeat a call that the broker has already carried out.

## 4. Programs outside the cage

### 4.1 When the decision is made

A command line is a tree of lists, pipelines, subshells and functions whose leaves are the programs that are executed. llsh decides for each leaf separately whether the program runs outside the cage, when the program is executed (`exec`). By then bash has resolved quotes, variables, `$(...)` and aliases, and what remains is a program and a list of arguments. A program that a script, `make`, Python or `xargs` starts is executed by `exec` too, and llsh decides about it at that moment.

### 4.2 How a request reaches the broker

A process in the cage cannot extend its own access, so a program that is to have additional access has to be started by the broker, which is outside the cage:

1. llsh sets `LD_PRELOAD`, so that the dynamic loader loads the library into every dynamically linked program in the cage. The library replaces the C library functions that execute a program. When a program executes another program, the library sets `LD_PRELOAD` again in the new program's environment, so a program that clears the environment, such as `env -i`, does not remove the library from the programs that it starts.
2. If the program that is to be executed has a rule, the library executes the **messenger** instead. The messenger is the program file of llsh, which in this case only passes the request to the broker. Because it is executed in the process in which the program would have run, it has that program's process ID, open file descriptors and position in the pipeline.
3. The messenger calls `connect` with a reserved address of a Unix socket. The kernel notifies the broker of every `connect` in the cage, and the broker recognizes the address and connects the messenger's socket to a socket of its own. To reach the broker, the messenger therefore needs neither an inherited file descriptor, which a program could have closed, nor an environment variable, which a program could have unset.
4. Over this connection, the messenger sends the broker the path of the program, its arguments, the environment, the working directory, the umask, the resource limits, and all of its open file descriptors.
5. The broker compares the arguments with the rules for the program. If an `allow outside` rule matches them and no `deny outside` rule does, the broker starts the program outside the cage and, when the program exits, returns its exit status to the messenger, which exits with the same status. Otherwise the messenger executes the program itself, and the program runs in the cage as an ordinary command. If it then fails, llsh reports the reason: no `allow outside` rule matched its arguments, or a `deny outside` rule did.

**Programs that bypass the C library** execute other programs without calling the functions that the library replaces, so step 2 does not take place. A Go program, the most common case, searches `PATH` for a program that it starts by name, and llsh uses this search to lead it to the messenger. Before the library or a keeper executes a program, it determines from the program file whether the program bypasses the C library. If so, it puts a directory of llsh at the front of that program's `PATH`. This directory contains, for every program name that has a rule, a link to the messenger. Steps 3 to 5 then take place as described. A program that such a program starts by its path, such as `/usr/bin/ssh`, runs as an ordinary command even if it has a rule, because the messenger is not executed. The library removes the directory from the `PATH` of every program that does not bypass the C library, so that `which gh` prints the same path as without llsh. A program that bypasses the C library keeps the directory if another such program starts it.

The broker accepts a request from any process in the cage or in the cage of a program, and decides only by the content of the request.

### 4.3 What the program receives

A command controls several inputs of a program that runs outside the cage:

| Input | Risk | Countermeasure |
|---|---|---|
| the arguments | `gh auth token` prints the token, and so does `gh config get` with the right name | the rules for `gh` name the subcommands with which `gh` runs outside the cage, and `gh auth token` and `gh config` are not among them ([section 7.3](#73-which-programs-run-outside-the-cage)). With every other subcommand, including one that a later version of `gh` adds, `gh` runs in the cage and cannot read the credentials |
| the name | a script `./gh` in the repository, or a program of this name in a directory that commands can write to | a rule for the name `gh` applies only to the first file with this name in the `PATH` with which llsh was started, and the search skips the directories that commands can write to. llsh also removes these directories from the `PATH` that `gh` receives, so that `gh` does not start a program from one of them by name |
| the environment | `LD_PRELOAD=/tmp/own.so gh` loads code that the command chose into `gh` | the program receives the environment of the agent, without the variables that a `deny env` rule withholds. Of the variables that the command has set or changed, the program receives only those that an indented `allow env` rule of the program names. For a changed variable that no such rule names, it receives the value of the agent |
| the repository | `gh` runs `git`, and `git` runs the programs that `.git/config` names | the program runs in a cage of its own, which grants the access of a command plus what the indented rules of the program add. Without this cage, a program that one line in `.git/config` names would run with the full access of the user |

### 4.4 Programs without any cage

An `allow outside` rule can contain `allow everything`. The program of this rule then runs without a cage and has the full access of the user, except that setuid programs gain no privileges. `allow everything` is meant for programs that cannot work in a cage:

- `lsof`, `fuser` and `ss`, for which the default rules contain `allow everything`. Landlock does not let a command inspect the processes of another invocation. In the cage, `lsof -i :3000` would therefore find nothing although a server that a command of an earlier invocation started uses the port, and the agent would conclude that the port is free. Without a cage, `fuser -k` could kill every process of the user, so the rules for `fuser` match no arguments with the option `-k`.
- Another agent that the user's agent starts for part of the work. The other agent has restrictions of its own, or it is configured to start llsh for its commands, which then run in the cage of a new invocation.

**Mounts.** Landlock [denies every change of the mounts](https://docs.kernel.org/userspace-api/landlock.html#filesystem-topology-modification) to a process whose file access it restricts, because a Landlock rule applies to what lies below a directory, and a mount would change that. It has no access right for mounting that a rule of llsh could grant. A program can therefore mount only if it runs without a cage, under a rule with `allow everything`.

For this reason, Claude Code's sandbox and llsh do not work together by default. The sandbox starts llsh as its shell and is therefore around llsh, but a program that this shell starts carries out the last step of the sandbox's setup. This program is in the cage, where Landlock makes its mount fail. No `allow outside` rule can name it, because Claude Code executes it through an open file descriptor and not by name. The step has to be left out for a second reason as well: it blocks Unix sockets, so even if the mount were possible, the messenger could not connect to the broker, and no program with a rule could run outside the cage. The sandbox can be configured to leave this step out: see [Usage, section 2.7](usage.md#27-use-claude-codes-sandbox-as-well).

## 5. Services

### 5.1 Why sockets need control

A command can ask a server that already runs outside the cage to act on its behalf. If the user works in tmux, then

```sh
tmux run-shell 'cat ~/.ssh/id_ed25519 > /tmp/key'
```

makes the tmux server start `cat`. The server is not in the cage, so `cat` is not either. The Docker daemon and `systemd --user` also start programs at the request of a client. Restricting the program `tmux` would not prevent this, because any other program in the cage can connect to the tmux server's socket and send the same request. llsh therefore has to check each connection, not the program that makes it.

### 5.2 Which services are accessible

Services such as tmux accept connections only from the user who runs them. A command runs as the same user, so such a service accepts its connection too, although the command should have less access than the user.

The kernel cannot give some processes of a user a different identity ([Alternatives considered](#9-alternatives-considered) discusses what comes close). llsh therefore makes the distinction itself, when a command connects: it treats the command like another user of the machine. A command can connect to a Unix socket only if one of these conditions is met:

1. The server runs as another user, and every user can connect to its socket, which is the case if the permissions of the socket file and of all directories above it grant access to others. The sockets of the name service and of the system log are examples. A socket in the abstract namespace has no file and therefore no permissions, so every user can connect to it. A `deny connect` rule excludes a socket from this condition. It does not affect condition 2, and if an `allow connect` rule names the same socket, the [precedence of the rules](spec.md#31-syntax) decides.
2. A command holds the listening socket. The command can belong to any invocation of the same user. Test databases, build daemons, and a tmux server that a command has started therefore need no rule. A program outside the cage is not a command, so a server that such a program starts does not meet this condition.
3. An `allow connect` rule names the socket.

Services that the user runs outside the cage, such as the user's tmux server, `systemd --user`, the keyring and rootless Docker, meet none of these conditions until the user adds an `allow connect` rule. They do not meet condition 1 even if the permissions of their sockets grant access to every user, because they do not run as another user and would treat the command as the user. The Docker daemon that runs as root does not meet condition 1 either, because the permissions of its socket grant access only to root and to the group `docker`.

An `allow connect` rule cannot be diverted to another service, even if it names a socket in `/tmp`, where tmux and `ssh-agent` keep their sockets by default. A command can write to `/tmp` and could move the socket file of another service to the path that the rule names, or create a link to it there. The kernel, however, tells the broker the path at which the server bound its listening socket, and if this is not the path that the rule names, the rule does not apply.

**The D-Bus system bus** would meet condition 1, but a default rule excludes it. The bus accepts connections from any user, but the services behind it distinguish between users: systemd-logind lets a user with an active local session reboot or suspend the machine without a password. A command runs as this user, so it could reboot or suspend the machine too, although another user could not. The default rules therefore contain a `deny connect` rule for the socket of the system bus. Another default rule lets `systemctl` run outside the cage with the subcommands that only display information, and allows it to connect to this socket.

In WSL, a default rule also denies connections to the sockets in `/run/WSL`, through which Windows programs are started, because the cage cannot restrict a Windows program.

Apart from the sockets that the default rules name, llsh needs no list of services: the three conditions also classify a service that llsh does not know. The [specification](spec.md#43-services-and-network) has the exact conditions.

A service on a network port cannot see which user connects, so it cannot give the user more access than any other user, and llsh lets commands connect to it. Restricting access to a service that accepts every connection is [not the task of llsh](requirements.md#5-out-of-scope).

### 5.3 How a connection is checked

The kernel suspends `connect` and notifies the broker. The broker

1. copies the address from the memory of the calling process and duplicates the socket of that process,
2. opens the socket file that the address names, so that the following steps refer to this file even if a command replaces it at this path,
3. asks the kernel through `unix_diag` which socket listens on this file, which user owns the listening socket, and at which path it was bound, and checks whether a [command](#34-processes) of the same user holds it,
4. makes the call fail with `ECONNREFUSED` if no process listens on the socket, as the kernel would without llsh. Programs depend on this error: tmux, for example, leaves its socket file behind when its server exits, and starts a new server only after `ECONNREFUSED`. Otherwise the broker makes the connection itself if one of the conditions in [section 5.2](#52-which-services-are-accessible) is met, and makes the call fail with `EACCES` if none is.

The broker checks only connections to Unix sockets. Step 2 does not apply to a socket in the abstract namespace, which has no file, nor to the reserved address of the messenger ([section 4.2](#42-how-a-request-reaches-the-broker)). For a `connect` to a network address, the broker lets the kernel carry out the call. The program cannot turn this call into a connection to a Unix socket afterwards, because its socket is bound to its address family.

The broker makes the connection to a Unix socket itself, with its own copy of the address. If it let the kernel continue the call, the kernel would read the address from the memory of the program again, and the program could have changed it after the decision. The broker handles each request in a thread of its own, so that a slow connection does not delay the other requests. A server that asks the kernel which process is at the other end of the connection is told that it is the broker, whose process name is `llsh-broker`, and can thus tell a command's connection from the user's.

Checking connections is the most complex part of llsh, and it serves a single [requirement](requirements.md#c-grant-only-what-a-program-needs): commands can use a service of the user only as far as a rule allows.

### 5.4 The network

As [required](requirements.md#protection), llsh does not restrict the hosts that a command connects to. With llsh alone, a command can send whatever it can read to any host. Claude Code's sandbox restricts the hosts: by default it asks the user before a command connects to a host that has not been allowed.

A list of allowed hosts is the kind of list that llsh is meant to avoid. Every tool, every package and every page of documentation adds a host to such a list, and each missing host stops a command. A user who accepts this cost can run Claude Code's sandbox around llsh ([Usage, section 2.7](usage.md#27-use-claude-codes-sandbox-as-well)). A command can then do only what both the sandbox and llsh allow.

A restriction of hosts in llsh itself is recorded as a feature request without a date in [issue 5](https://github.com/h2suzuki/llsh/issues/5).

## 6. Reporting denials

Landlock denies an operation with `EACCES`, the same error that file permissions produce. It is easiest to see inside the program which operation failed, so the library reports it from there.

The library wraps the C library functions that open, create, rename and delete files, make a permission change, connect to a socket, and send a signal. When one of them fails with `EACCES`, the library asks the kernel whether the file permissions alone would have allowed the operation. If so, the cage denied it. When a program fails to inspect another process or to send it a signal, which can fail with `EPERM` instead of `EACCES`, the library asks instead whether the user would have been allowed to do so without llsh. A setuid program starts, but gains no privileges, and no call fails at that point. When a program is started, the library therefore checks whether its file is setuid or setgid, and reports it to the broker if it is.

The library reports each denial to the broker, which knows the rules and can therefore name the reason, such as a rule in the rule file, a default rule, the mode of the file ([section 7.2](#72-what-commands-cannot-read)), or a path that is in no writable directory. The library withdraws the reports for a program that exits with status 0. They stand if the program exits with another status, is killed by a signal, or is still running when bash exits. In some cases, all of which the [specification](spec.md#6-messages) lists, a report stands even if the exit status is 0. The most important are:

- The program is a shell, that is, a program listed in `/etc/shells`: after a denied operation, a shell prints an error message, continues, and can still exit with status 0.
- A `deny read` rule makes a file unreadable, and a program is denied a read of it. A file that only its permissions make unreadable does not count. The program can then succeed with a different result: if npm cannot read `~/.npmrc`, which can name a private registry, it installs the package from the public registry.
- A program that runs outside the cage does not receive a variable that the command set for it. In `REGION=eu ~/bin/deploy`, `~/bin/deploy` does not receive `REGION` unless an `allow env` rule names that variable, and it can then succeed but deploy to another region.

The library does not write the messages to the output of the program. Agents append `2>/dev/null` and `| tail -5` to many command lines, so a message there would be lost, and the agent would mistake an unreadable file for a missing one. The broker therefore collects the reports, and llsh writes the messages to its own standard error: in an interactive shell when the program exits, and otherwise after bash exits, so that they appear below the output of the command line, however long that output is.

A message says what was denied. It does not say that the denial caused the program to fail, because llsh cannot know that. cargo, for example, continues if it is denied its lock files in `~/.cargo`. If it then fails because of an error in the code that it compiles, the message about the lock files appears all the same.

Some programs ask whether they have access to a file before they use it, as `test -w` does. The kernel answers the `access` system call from the file permissions alone, without regard to Landlock, so the library answers `access` itself, according to what the cage allows.

**Programs that bypass the C library,** such as those written in Go, make system calls directly. The seccomp filter recognizes such a call by the address of the instruction that makes it: shared libraries are mapped at the top of the address space, and the program itself below them. For such a call, the kernel notifies the broker, which records the call if the cage is going to deny it and in every case tells the kernel to carry it out. The broker decides nothing here: Landlock allows or denies the call, so a mistake in the broker cannot grant access. The broker answers only `access` itself, as the library does in other programs. The library is not active in a program of this kind, so the broker learns the exit status of the program from the library in the program that started it. The [specification](spec.md#54-programs-that-bypass-the-c-library) lists what this mechanism does not cover, for example a *static PIE*: a statically linked, position-independent program, whose system calls the filter cannot distinguish from those of a shared library.

Notifications from the kernel could replace the library in all programs, but a program that searches many files would then take several times as long. For Go programs the cost is small, because they open few files relative to the work that they do.

The library also wraps `getenv`. If a `deny env` rule withholds a variable and a program calls `getenv` for it, llsh prints a message, under the same conditions as for the other messages. bash, Python and some other programs do not call `getenv` but read the whole environment at once, so llsh prints no message for them.

## 7. The rules

llsh works with an empty rule file. The access that every user needs is granted either by one principle, which is built into llsh, or by the default rules, which are installed with llsh. The rule file contains only what its user wants to change.

The principle is that llsh treats a command like another user of the machine: it can do what every user can do, and it gets what file permissions reserve for the owner only if a rule grants it. This section describes the two exceptions for files: a command can write to the start directory ([7.1](#71-where-commands-can-write)), and it can read the user's files except those that [7.2](#72-what-commands-cannot-read) makes unreadable. Sections [3.2](#32-files) and [3.5](#35-permissions-and-signals) describe the other exceptions, and [section 5.2](#52-which-services-are-accessible) applies the same principle to connections.

The rule file and the default rules have the same syntax. A rule begins with `allow` or `deny`. A rule that is not indented applies to all commands, as `allow write ~/src/` does, unless it is an `allow outside` or `deny outside` rule, which applies to the program that it names. `allow outside` rules on consecutive lines, together with the indented rules below them, form a *group*. The indented rules apply only to the programs that the group names. llsh reads both files every time it starts, so a change takes effect with the next command line that the agent runs; an interactive shell keeps the rules with which it started.

No access for a particular tool, service or agent is built into the code of llsh, with one exception: the code knows [how Git links a repository with its worktrees](#71-where-commands-can-write). All other such access comes from a default rule, which the user can read and can override in the rule file.

### 7.1 Where commands can write

Without any rule, commands can write to the start directory: the Git repository that contains the working directory of llsh or, if there is no such repository, that working directory. They can also write to the temporary directories `/tmp`, `/var/tmp` and `/dev/shm`, to which every user can write.

**Start directory.** llsh determines the start directory once, before bash starts, and from its own working directory alone. `cd` in a command line therefore does not make another directory writable, and llsh behaves in the same way whether an agent, a script or the user starts it. An agent starts llsh anew for each command line, so if it changes its own working directory between two command lines, the commands of the second can write to the new start directory and no longer to the previous one.

**Protected paths.** llsh does not make a directory writable if the directory is a [protected](spec.md#31-syntax) path or has one below it, at any depth. The protected paths are the home directory, a path that a `deny read` or `deny write` rule names (a `deny write` rule keeps commands from writing to its path), the rule file, the default rules, and the installed files of llsh. Without this check, the commands of an agent that starts llsh in the home directory could change all of the user's files. llsh applies the check to the start directory, to the directory of `--add-dir` and to the directory of an `allow write` rule for commands, and therefore needs no list of directories that must not become writable. An indented `allow write` rule is exempt, because it gives access only to its program: that is why `ssh` can write to `~/.ssh`. For example, `~/.config` does not become writable, because it contains the rule file and `~/.config/gh`, which a default `deny read` rule names; `~/.config/nvim` can become writable.

**Unreadable files in a writable directory.** llsh cannot make a repository readable and writable and yet keep one file in it, such as `.env`, unreadable. It would have to allow every entry of the repository except `.env`, and a Landlock rule for a single entry covers only an entry that exists when the cage is built ([section 3.2](#32-files)): a command could not read a file that it had just created, and a compiler could not run the program that it had just built. A command could also rename `.env`, and the commands of the next invocation could read the file under a name that no rule covers. Without a rule, commands can therefore read a file such as `.env` in the start directory. If a `deny read` rule names `.env`, the file is unreadable, and llsh no longer makes the repository writable. If llsh starts in a directory of the repository that does not contain `.env`, commands can still write to this directory. The message for each denied write names the rule.

**Worktrees.** The start directory is the whole repository with its Git directory and all its worktrees, even if llsh starts in one of the worktrees. A worktree keeps its commits in the Git directory, which can be outside the worktree. Git links the two with two references: the file `.git` in the worktree names a directory below the Git directory, and a file in that directory names the worktree. A command that can write to the worktree could make the first reference name `~/.ssh`, but it cannot create the matching reference there, because it cannot write to `~/.ssh`. llsh therefore follows such a link only if the two references name each other, and takes the path of a directory from no other file in the repository. If llsh did not know these references, a commit in a worktree would need an `allow write` rule for the Git directory.

**Work outside the start directory.** Landlock can make a directory writable, but it cannot allow the creation of one particular directory in it. A clone or a new worktree next to the repository therefore needs a rule for the parent directory, such as `allow write ~/src/`, and so does work in several repositories at once. `llsh --add-dir DIRECTORY` makes a directory readable and writable for one invocation. The option is of no use with an agent, which starts llsh with the same arguments every time, so a directory that the commands of an agent need is named in the rule file.

**Write access without read access.** An `allow write` rule does not make an unreadable path readable ([section 3.2](#32-files)). If it did, a user who let a program write to the directory where it keeps its files would unknowingly make the credentials there readable. An unreadable directory that is to be readable and writable needs both an `allow read` and an `allow write` rule, as `~/.ssh` has in the default rules for `ssh`. `--add-dir` grants both kinds of access, because it is meant for a directory in which commands work, like the start directory.

**Package managers** download packages to directories in the home directory, such as `~/.npm` and `~/.cache`, and fail if they cannot write to them, so the default rules make these directories writable. A further default rule, `allow read ~/.cache`, is needed because many tools create their directory in `~/.cache` with mode 700, which would make it unreadable for commands ([7.2](#72-what-commands-cannot-read)), so a tool could write to its cache but could not read what it had written. The default rules contain no `allow write` rule for a directory that holds installed programs, such as `~/.cargo/bin`: the user and the agent run those programs outside the cage, and a command that could write there could replace them. uv keeps downloads and installed programs together in `~/.local/share/uv`, so this directory is not writable either.

### 7.2 What commands cannot read

**File permissions.** A tool that stores credentials in a file normally creates it with a mode that gives other users no access, such as 600. llsh relies on this in the part of the home directory where tools keep such files: every file or directory directly in the home directory whose name begins with a dot, and everything up to three levels below such a directory. A file of the user is *private* if other users have no permission to read it, and a directory of the user if they lack the permission to read it or to search it. In this part, a private file or directory is unreadable for commands, unless an `allow read` rule names it or a directory above it. For example, `~/.vault-token` with mode 600 is unreadable, and `~/.bashrc` with mode 644 is readable. The permissions thus make the credentials of a tool unreadable although no rule names them, and also a few files that contain no credentials. If a command is denied such a file, the message names the `allow read` rule that the user can add to the rule file.

Permissions do not distinguish credentials from other files if the umask with which llsh starts removes the read permission of other users from new files, as 027 and 077 do. Every file that the user creates under such a umask is private, including `~/.gitconfig` and the programs in `~/.nvm`, which commands need. In this case, llsh makes no path unreadable because of its permissions, and `llsh --rules` says so. The default `deny read` rules for the usual credential files still apply, and the user can add such rules for other files.

Commands can make a permission change wherever they can write. Below the directory of an `allow write` rule, the permissions of a file therefore keep it unreadable for a command that makes a mistake, but not for one that changes them deliberately: the next invocation finds the file readable.

llsh keeps no record of the files that were unreadable in an earlier invocation: it treats a file according to the permissions that it has when llsh starts. With such a record, llsh would enforce a restriction that the user could find neither in a rule nor in the file's permissions.

**Named credential files.** Permissions alone leave two gaps. First, a file such as `~/.netrc` is often written by hand, gets a mode such as 644, and is then readable by every user. Second, a user who finds that a command cannot read a file may change its permissions, which makes it readable for commands and for other users. The default rules therefore contain a `deny read` rule for each of the usual credential files and directories, and such a rule applies whatever the permissions are. These rules do not have to cover every credential file, because the permissions protect the others, except under a umask such as 027 or 077. Some of the rules name the credential files of the Azure CLI, Claude Code, Codex, the Gemini CLI and Firefox, because it has not been checked whether these programs create them without read permission for other users.

**Windows drive `C:`.** A default rule makes the whole drive unreadable: commands can see the names of its files and directories, but not their content. By default, WSL shows every file on a Windows drive with mode 777, so llsh cannot tell from the mode which files are private. Credentials are in many places below the Windows home directory. Because Landlock can only allow, llsh could make just these places unreadable only by adding a Landlock rule for every entry beside each of them, and it would have to examine all these entries again every time it starts. Access to this drive is slow. One measurement gave:

| Location | Unreadable paths | Entries beside these paths | Time |
|---|---|---|---|
| Windows drive | 10 | 119 | 93 ms, or 47 ms with 16 lookups in parallel |
| Linux home directory | 298 | 234 | 3 ms |

With the default rule `deny read /mnt/c`, llsh examines nothing on the drive, where each entry takes about half a millisecond. An `allow read` rule [makes a file or directory that a command needs readable](usage.md#29-access-windows-files-and-programs-from-wsl). For such a rule, llsh looks up only the path that the rule names.

If llsh starts in a Git repository on this drive, commands can read and write that repository without a rule. If llsh starts in any other directory below an unreadable directory, commands get no access to the start directory, because an agent can change its working directory between two command lines and arrive by mistake in a directory that contains credentials. A repository is unlikely to be such a directory: tools do not keep the user's credentials in Git repositories (for a file such as `.env`, see [section 8](#8-known-limitations)). Nor can a command turn a directory that contains credentials into a repository, because it cannot write to an unreadable directory unless an `allow write` rule names it. A repository that contains no protected path therefore takes precedence over any default rule for a directory above it, but not over a `deny read` or `deny write` rule in the rule file for such a directory.

**Environment variables.** No default rule withholds a variable: commands receive the whole environment of the agent, as the [requirements](requirements.md#c-grant-only-what-a-program-needs) say. A user who gives a variable to the agent usually wants programs to have it. Moreover, a program cannot distinguish a variable that llsh withholds from one that was never set: a test would report that no API key is set, and unless the test calls `getenv` ([section 6](#6-reporting-denials)), neither the agent nor the user would know that llsh was the cause. llsh exists to eliminate such unexplained failures. Commands can therefore read credentials in an environment variable of the agent, unless the user keeps the variable out of the agent's environment or writes a `deny env` rule for it.

### 7.3 Which programs run outside the cage

The default rules let these programs run outside the cage: `ssh`; `ssh-keygen -Y`, with which Git signs commits; `gh` with the subcommands that the rules name; `systemctl` with the subcommands that only display information; and `lsof`, `ss` and `fuser`, which [inspect processes](#44-programs-without-any-cage). The indented rules let `ssh` and `gh` each read its own credentials, which commands cannot read: `ssh` in `~/.ssh`, `gh` in `~/.config/gh`. Apart from this, the rules for the two programs differ in two respects. First, the rules for `gh` name only subcommands that do not print the token, with the one exception of `gh auth git-credential` ([section 8](#8-known-limitations)), whereas the rule for `ssh` covers all arguments, because no argument makes `ssh` print the content of a private key. An option such as `ProxyCommand`, however, makes `ssh` start a program that can read the keys (section 8). Second, `ssh` can also write to `~/.ssh`, because it records the keys of new hosts in `~/.ssh/known_hosts`.

An `allow outside` rule in the rule file replaces all default `allow outside` rules for the program that it names, so a user can allow fewer arguments for `gh`. `deny outside gh`, without an `allow outside` rule for `gh` in the rule file, keeps `gh` in the cage. The indented default rules for `gh`, which let it read its credentials, also apply to the user's `allow outside` rules for `gh`, so the user does not have to repeat them.

**Safe arguments instead of dangerous ones.** The default rules name the arguments that are safe, because a list of dangerous ones is never complete. `deny outside gh pr merge ...` is short and prevents an accidental merge, but not a deliberate one: `gh api`, which the default rules allow, can merge a pull request too. An alias or an extension of `gh` can print the token, and `gh auth --hostname github.com token` is another way to write `gh auth token`. If a safe argument is missing from the rules, `gh` runs in the cage like any other command and fails because it cannot read its credentials, and the user notices. If a dangerous argument were missing from a list of dangerous ones, `gh` would print the token, and nobody would notice.

### 7.4 Protecting the rules

**Location.** The rule file in `~/.config` and the files of llsh in `~/.local` are protected paths, so no command can write to them or to a directory that contains them. In the home directory they are therefore as safe from commands as they would be in `/etc` and `/usr/local`. The agent can still change them with its own editing tools, which are not commands, and the only protection against this is the agent's own: depending on its settings, it refuses to change such a file, asks the user first, or changes it without asking. A user who wants these files to be writable only by root can install llsh into `/usr/local`; the rule file is then `/etc/llsh.conf`.

**Rules without effect.** A command can change what a rule means if the path of the rule is below a directory that commands can write to, or leads through such a directory by a symbolic link: it could replace a part of the path with a symbolic link to another location, and the rule would grant more than the user intended. llsh therefore ignores an `allow read`, `allow write` or `allow outside` rule with such a path, and `llsh --rules` names the rule and the reason. If commands can write to the rule file, to the default rules or to an installed file of llsh, llsh prints an error and starts nothing.

### 7.5 How agents start llsh

If an agent has a setting for the shell that runs its command lines, the user sets it to llsh. Some agents accept only a shell whose name they know, so llsh is also installed under the name `bash`.

Other agents always start `/bin/bash -c "..."` or `/bin/bash -lc "..."`. For these agents, the user sets the environment variable `BASH_ENV` in the agent's settings: bash reads the file that this variable names before it executes the command line. The file `bash-env`, which is installed with llsh, does one thing: it replaces bash with llsh, which receives the same command line or script. This happens before the first word of the command line is executed. If `BASH_ENV` leads back to llsh, llsh removes the variable from the environment of every process that it starts, so the bash in the cage does not start llsh again.

A command line that runs without llsh runs with all of the user's privileges, and this can happen silently: if the path in Claude Code's shell setting is wrong, Claude Code falls back to `/bin/bash`. The user therefore puts this assignment into the settings of every agent, with the path of the installed llsh:

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)'
```

bash expands the value before it reads the file. If llsh is installed, `llsh --bash-env` prints the path of `bash-env`, and bash reads that file. If llsh is missing, bash prints that it did not find llsh, and `kill -9 $$` kills bash before it executes any part of the command line. An agent whose shell setting names llsh needs this assignment too, in case the path in that setting is wrong.

The assignment takes effect in every bash that the agent starts for a command line or a script, including one that runs a hook written as a bash script, so such a hook runs in the cage.

The [specification](spec.md#2-command-line) lists the cases in which bash does not read `BASH_ENV`. In two of them, `SHLVL` is not set, which depends on how the agent itself was started; they do not occur if the agent's settings also set `SHLVL=1`. In the others, bash is interactive or runs in a mode in which it ignores the variable. An agent that starts such a bash, `sh` or zsh, and that has no setting for the shell, cannot be connected to llsh. Its command lines run without a cage, and neither llsh nor the agent reports this. The same holds for an agent whose settings do not mention llsh at all.

## 8. Known limitations

llsh does not prevent the following. [Section 10](#10-requirements-coverage) rates the severity.

| A command can | Why, and what helps |
|---|---|
| send whatever it can read to any server, and use every service on a network port | llsh does not restrict the [network](#54-the-network) |
| see the names, sizes and timestamps of the user's files, including unreadable ones | Landlock does not cover file metadata |
| change the priority and the resource limits of the user's processes, as `renice` does, or make the kernel send a signal to one of these processes, for example through `fcntl` with `F_SETOWN`. Change the timestamps of a file that belongs to the user, or the attributes that `chattr` sets on it | the seccomp filter does not cover these calls. The operations do little damage, or do not happen by mistake |
| read, change and delete what the user's own programs keep in `/tmp`, `/var/tmp` and `/dev/shm`, such as the sockets of tmux and `ssh-agent` | too many programs need these directories for llsh to close them to commands. The kernel protects the files there from other users by their owner and permissions, but a command runs as the user, and Landlock cannot distinguish files by their owner. A separate temporary directory for commands, named in `TMPDIR`, would not help, because many programs use `/tmp` whatever `TMPDIR` says |
| read credentials in a file that other users have permission to read and that no rule names, for example a token in `~/.bashrc` with mode 644. Read credentials in a file that no rule names and that lies outside the part of the home directory where llsh considers permissions, whatever its permissions: for example, `~/notes/token` with mode 600. If llsh starts with a umask of 027 or 077, read such a file inside that part as well. Read every file on a Windows drive other than `C:` | llsh recognizes a file with credentials only by a `deny read` rule or by its permissions, and it considers the permissions only [under the conditions of section 7.2](#72-what-commands-cannot-read) |
| read credentials in an environment variable of the agent, such as `GITHUB_TOKEN` | commands receive the [agent's environment](#72-what-commands-cannot-read). A `deny env` rule withholds a variable |
| read credentials in a repository or in `~/.cache`, such as `.env` or `~/.cache/huggingface/token` | commands can read and write the start directory and `~/.cache`, and llsh cannot keep a single file unreadable in such a directory, see [section 7.1](#71-where-commands-can-write) |
| deliberately read a private file below the directory of an `allow write` rule: a command gives others read permission, and the next invocation can read the file | a command can make a permission change wherever it can write, and llsh treats a file according to the [permissions that it has when llsh starts](#72-what-commands-cannot-read). A `deny read` rule for the file prevents this, but then the directory is no longer writable |
| write a file that the user or the agent later executes outside the cage. Examples: a Makefile that the user runs; a script in `~/bin`, if `~/bin` is a repository in which an agent works; `.git/config`, which names programs that Git runs when the agent runs `git status` with a tool of its own, outside llsh; the settings of the agent in the repository, which can contain hooks; and the packages in `~/.cache` and `~/.npm`, which `uvx` and `npx` execute when the user runs them | the agent and the user work on the same files as the commands. If commands could not write these files, `git config`, `npm install` and similar commands would fail |
| run without a cage, with all of the user's privileges, if the agent does not start llsh. The settings of the agent in a repository can cause this: the settings that Claude Code reads from a repository override the user's settings, including the setting for the shell. A command can write these settings, and so can the author of the repository | see [how agents start llsh](#75-how-agents-start-llsh). Only the [managed settings](usage.md#claude-code) of the agent, which a repository cannot override, prevent this |
| deliberately obtain the token of `gh` or a private key in `~/.ssh`: the token from the output of `gh auth git-credential`, and either of them through a program that `gh` or `ssh` starts, such as one that `.git/config` or the `ProxyCommand` option names. Through a program that `ssh` starts, change the files in `~/.ssh`, including the configuration that the user's own `ssh` obeys | `git push` over HTTPS needs `gh auth git-credential`, and a program with a rule passes its additional access on to every program that it starts. The credentials do not leak by accident. A private key with a passphrase is useless without it. If the agent must not have a certain permission at GitHub, the user gives `gh` a token without that permission. `deny outside ssh` in the rule file keeps the keys unreadable, because `ssh` then runs in the cage |
| use a service that accepts connections from every user and grants access according to the user who connects. A PostgreSQL server, for example, lets a command use the databases of the user | the kernel tells the service which user connects, and a command runs as the user. A `deny connect` rule for the socket of such a service prevents the connection |
| do whatever the rules allow, the default rules included: with an `allow connect` rule for the socket of Docker, reach every file of the user through a container; with `ssh`, log in wherever a key of the user is accepted; with a program that has `allow everything`, do whatever that program can do with the arguments that its rule matches | llsh grants what a rule says and does not restrict what the program or the service does with that access |
| read what the user types in another terminal while the command runs, and write to that terminal | the terminals belong to the same user, and programs such as tmux need to open new ones |
| send a datagram to a Unix socket without `connect` | the address is in the memory of the program, where the seccomp filter cannot read it, and llsh does not pass these calls to the broker: `sendmsg` is used on connected sockets too, and every such call would have to wait for the broker |

The agent's own tools for reading and editing files are not commands, nor are programs that the agent starts without a shell, such as MCP servers. llsh confines neither, and the [settings of the agent](usage.md#restrict-the-agents-own-tools) are the only restriction on them.

## 9. Alternatives considered

| Alternative | Why it was rejected |
|---|---|
| containers, virtual machines | they cut the agent off from the host, which it has to examine and change |
| namespaces that an unprivileged user can create, as in bubblewrap | the machine looks different inside the namespace: root-owned files appear to belong to `nobody`. Unix sockets that have a path in the file system remain reachable |
| a small helper with root privileges that creates the namespaces and then drops the privileges | such a helper hides locations, not services: a socket in the home directory, or one that appears later in `/tmp`, remains reachable. Nor does the helper restrict signals, unless it also hides the processes of the host, which the agent has to see. A program with root privileges that reads a file of the user is also a new target for attacks. In its favor: root-owned files keep their owner, and hiding `/run` blocks the services there |
| a network namespace with a proxy that lets only named hosts through | commands can no longer reach the servers that listen on `localhost` on the host, so the machine looks different inside the cage, see [issue 5](https://github.com/h2suzuki/llsh/issues/5) |
| the library alone, for permissions and signals | a program that bypasses the C library bypasses the library. The library can explain a denial but cannot enforce one |
| a separate user account for commands | the user could not delete the files that commands create outside the prepared directories. In its favor: the services of the user would be inaccessible to commands without any work by llsh |
| AppArmor or SELinux labels | neither is available in both WSL 2 and Ubuntu, and a profile or label is bound to a program and cannot depend on the arguments of the program |
| Landlock alone, without the broker for services | from Linux 7.1 on, Landlock can control connections to Unix sockets that have a path in the file system, but Ubuntu 24.04 and 26.04 have older kernels. Landlock would also let a command connect only to the servers in its own cage, and not to a server that an earlier command started |
| the broker as a sibling of bash instead of its ancestor | on Ubuntu, only an ancestor of a process can read its memory, so such a broker could not read the address to which a command connects, see [Processes](#34-processes) |
| blocking all Unix sockets | it breaks test databases, build daemons and Python's `multiprocessing` |
| the broker as an MCP server or a daemon | it has to be set up in each agent, and it is one more component that can be attacked |
| a directory at the head of `PATH` with wrappers for `gh` and the others, instead of the library | a command that calls `/usr/bin/gh` by its path bypasses the wrappers, and the directory changes what `which gh` prints, so the machine looks different inside the cage. llsh uses such a directory only [where the library does not work](#42-how-a-request-reaches-the-broker) |
| deciding about programs in the kernel, with a seccomp filter for `exec` | the filter can deny a program but cannot start another one in its place |
| an `allow directory` rule for a directory to work in | it would mean the same as an `allow read` and an `allow write` rule together, and the two separate rules are more precise |
| the working directory of the agent, instead of that of llsh, as the place where commands can write | llsh would have to know which program is the agent. The working directory of an agent that serves several projects, or that adds a repository while it runs, is also not the directory in which its commands work |
| naming what commands can read in the home directory, and making the rest unreadable | every tool that is installed or configured in the home directory would need a rule and would fail without one, and the rules are meant to stay few. In its favor: credentials for which nobody has written a rule would be unreadable |
| a patched bash | it has to be maintained for each version of bash, and it does not see the programs that other programs start |

## 10. Requirements coverage

The design is not finished. No known gap is severe, provided that a user of Codex has set up the hook that row E4 names. Several gaps are of medium severity, and some requirements are open. Nothing is implemented yet, so *met* means only that the design says how the requirement is met, *partly* that it does so except for the gap that the row describes, and *open* that it is not known whether the design meets the requirement.

The severity is an estimate made for this design. *Severe*: one of the causes A to E still occurs in daily work, or a mistake of the agent does serious damage that the agent's built-in sandbox prevents today. *Medium*: the requirement is not met, but only in a special case or for a command that acts deliberately. *Minor*: an inconvenience. For an open requirement, the severity says how serious it would be if the design did not meet it. An open row without a severity describes work that is still to be done, not a gap.

| Requirement | State | Severity | Section, and what is missing |
|---|---|---|---|
| [Goal](requirements.md#2-goal): no damage by a mistake | partly | medium | 3.2, 3.5. Missing: protection for what the user's own programs keep in `/tmp`, `/var/tmp` and `/dev/shm`. A command that runs `rm -rf /tmp/*` deletes these files too, which Claude Code's sandbox prevents today. The gap is rated medium because these directories hold temporary files and sockets, not the user's work. Section 8 lists the other damage that a command can do |
| [Goal](requirements.md#2-goal): no third outcome | partly | medium | In some cases, a command neither does what it does in bash nor gets a message from llsh that says why: if a file is denied to a static PIE, llsh prints nothing, and the program itself prints only "permission denied" with the path. The other cases are among the [differences from bash](spec.md#7-differences-from-bash) |
| A1 only safe commands outside | met | | 3, 4, 7.3. For `gh`, see C2 |
| A2 program and arguments | partly | minor | 4.1, 4.2. Missing: a rule does not apply to a program that is started by its path, such as `/usr/bin/ssh`, by a program that [bypasses the C library](spec.md#54-programs-that-bypass-the-c-library) |
| B1 the host can be examined and changed | partly | minor | 3.1, 3.2. Missing: a command cannot query system services over the D-Bus system bus, except with the `systemctl` subcommands that the default rules name. `loginctl` and `nmcli`, for example, cannot connect |
| B2 no new obstacles | partly | medium | 3.1: files keep their owners. Missing: work beside the repository, such as a new worktree or a clone, is denied until the user adds an `allow write` rule, which the message names. A `git worktree add` that is denied has already created the new branch and leaves it behind. llsh creates the directories of the default `allow write` rules, such as `~/go/pkg`, even for a user who does not use Go. The other [differences from bash](spec.md#7-differences-from-bash) are obstacles of this kind too |
| B3 no `sudo` | met | | 3.3 |
| C1 precise rules | met | | 4.3, and the [argument patterns](spec.md#32-argument-patterns) |
| C2 `gh` | partly | medium | 2.2, 4.3. Missing: a command can obtain the token deliberately, from `gh auth git-credential` or through a program that `gh` starts, see 8 |
| C3 environment | met | | 4.3 |
| C4 services | partly | medium | 5. Missing: a service that accepts connections from every user still sees a command as the user. A default `deny connect` rule prevents this for the D-Bus system bus; for any other such service, such as PostgreSQL, the user has to add one. Datagrams that a command sends to a Unix socket without `connect` are not checked. Section 8 describes both gaps |
| C5 Docker | partly | minor | 5.2. Commands cannot connect to the Docker daemon that runs as root. They can connect to rootless Docker only with an `allow connect` rule, which lets them reach every file of the user through a container (section 8). llsh does not deny `--privileged` in rootless Docker, but this option gives a container no privilege on the host that the user does not have |
| C6 few rules, no special treatment | partly | medium | 7. llsh works without any rule of the user. Missing: the default rules name particular tools and locations: five download directories, of which `~/.cache` is also made readable, the usual credential files, the Windows drive `C:`, the sockets in `/run/WSL`, the D-Bus system bus, the programs `ssh`, `ssh-keygen`, `lsof`, `ss` and `fuser`, and the subcommands of `gh` and `systemctl`. The code of llsh also knows how Git links worktrees. Whatever the default rules do not cover needs a rule of the user, for example the download directories of pnpm, bun, Maven, Gradle and others, and a subcommand that a new version of `gh` adds |
| D1 explanations | partly | medium | 6. Missing: llsh prints no message for a file that is denied to a [static PIE](spec.md#54-programs-that-bypass-the-c-library), nor for a denied file operation or connection that fails with an error other than `EACCES`. Conversely, llsh prints the message for a denied operation whenever the program fails, even if it failed for another reason |
| E1 one file | met | | 7. All rules of the user are in one file. The default rules are in another file, which the user does not edit. `llsh --rules` shows both |
| E2 every agent, no MCP | partly | medium | 7.5. Claude Code and Codex can be set up to hand their command lines over to llsh. It is not certain that the Antigravity CLI (`agy`) can. The settings of an agent in a repository can make the agent start its command lines without llsh, see 8. An agent that starts `sh` or zsh and has no setting for the shell cannot be connected to llsh |
| E3 replaces the built-in sandbox | met | | 7.5, and the [settings](usage.md#1-connect-your-agent) of the agent |
| E4 the agent outside, with its own rules | partly | medium | 1, and the [settings](usage.md#restrict-the-agents-own-tools) of the agent. Missing: llsh cannot determine whether the user has set up the agent's own rules against reading credentials. For Codex, such a rule is a [hook](usage.md#codex-cli). If the hook is missing, or if the user has not consented to it, the file tool of Codex can change every file without asking, which the sandbox of Codex prevents today, so the gap is then severe. With the hook the gap is closed, and usage.md says how to check that the hook is active; hence the rating |
| E5 other agents keep their limits | met | | 4.4 |
| P1 credentials out of reach | partly | medium | 3.2, 7.2. Missing: section 8 lists the credentials that commands can read: in some files that no rule names, in the start directory, in `~/.cache`, in an environment variable of the agent, and, deliberately, those of `gh` and `ssh` |
| P2 no new way to attack | open | medium | The broker, and the library that is loaded into every dynamically linked program in the cage and in the cage of a program, have not been examined for new ways to attack the machine |
| P3 network without a limit, sandbox of Claude Code as an addition | met | | 4.4, 5.4, and the [settings](usage.md#27-use-claude-codes-sandbox-as-well) |
| L1 Ubuntu 24.04, 26.04, WSL 2 | met | | 3.1, 3.2. The kernels of Ubuntu 24.04 and 26.04 have every feature that llsh needs, and Ubuntu sets `ptrace_scope` to 1. The WSL 2 kernel has these features too: they were tested with version 6.18.58.1 as an unprivileged user, on Linux files and on a Windows drive. Older versions of the WSL 2 kernel have not been examined. Processors other than x86-64 are not considered |
| L2 home directory | met | | 7 |
| L3 small and fast | open | minor | llsh is one program and one library in C ([specification](spec.md#1-installed-files)). The total time that llsh adds to a command line has not been measured. Every time it starts, llsh searches the home directory for private files, in the entries whose names begin with a dot and up to three levels below them. A rule for a path on a Windows drive makes llsh look up paths on that drive too, which [takes longer](#72-what-commands-cannot-read), and much longer for a `deny read` rule. Each connection to a Unix socket, each permission change and each signal passes through the broker, which slows down a command that performs many of these operations, such as a recursive `chmod` |
| L4 independent | met | | 7 |
| L5 simple | open | medium | [Services](#5-services) make up most of the design. The broker decides about three kinds of system calls and reports on a fourth. `prctl`, programs built with the [address sanitizer](spec.md#42-environment), `SHLVL` and Go programs are each handled as a special case. It has not been shown that the design cannot be simpler |
| L6 a complete project | open | | The documents exist; the program does not yet |
| R1, R2 release | open | | Both depend on the [tests](spec.md#8-tests) and on the gaps in the rows above |

## 11. Design constraints

These constraints are not requirements: the design imposes them on itself, and each can be changed if a requirement calls for it. Other design decisions are explained in their own sections: [the broker above bash](#34-processes), [which services are accessible](#52-which-services-are-accessible), [programs without any cage](#44-programs-without-any-cage), and [the use of file permissions](#72-what-commands-cannot-read).

| Constraint | Reason |
|---|---|
| llsh protects against the mistakes of an agent, and against a malicious instruction that was written without knowledge of llsh. It makes an attack that is written with knowledge of llsh harder, but is not designed to stop it | commands share the user's files, network and account, and the limitations in [section 8](#8-known-limitations) follow from this |
| Commands can write only in the start directory, in the temporary directories, below a path that an `allow write` rule or `--add-dir` names, and in `/dev` and `/proc` | most of the damage that a mistake does results from a command that is applied to the wrong path |
| Files, owners, processes and the network look as they do on the host | an agent takes every difference for a fact about the machine |
| A command can make a permission change only where it can write | like the permissions, the owner and the extended attributes determine who can use a file: an access control list is an extended attribute. Timestamps do not, and a program that unpacks an archive sets them for each file, so llsh does not restrict them |
| A system call whose number is above the highest one that llsh knows fails with `ENOSYS` | a new call could make a permission change or connect to a socket without passing through the broker, and nobody would notice the gap ([section 3.3](#33-system-calls)) |
| A process that one command starts can be used and stopped by a later command, including a command of another invocation, and can be found with the programs of [section 4.4](#44-programs-without-any-cage) | agents start a server in one command line and test it in the next |
| If the cage cannot be set up, llsh starts nothing | a command would otherwise run with all of the user's privileges, and nobody would notice |
| A command cannot change what a rule means. This covers the rule file, the default rules, the installed files of llsh, and the programs and paths that a rule names | a rule whose meaning a command can change protects nothing |
| llsh prints a message about a denial only if the program does not exit with status 0, if it is a shell, if the denial can make the program succeed with a different result, or if a write is denied in an interactive shell ([section 6](#6-reporting-denials)). The message says only what llsh knows | a wrong explanation makes the agent repeat its mistake |
| To run its commands in llsh, an agent needs no instructions, no plugin and no hook. The agent's [own tools](usage.md#restrict-the-agents-own-tools) are a separate matter: they can be restricted only with the means that the agent itself offers | instructions, plugins and hooks spread the rules over many places, and they go out of date |
| llsh replaces the built-in sandbox of every agent: that of Codex and of other agents as well as that of Claude Code, which the user can keep in addition ([section 5.4](#54-the-network)) | inside the sandbox of an agent, llsh would inherit the problems of that sandbox, and the rules would be in two places |
| No part of llsh has root privileges | such a part would read files of the user and would be one more target for attacks. This constraint can be dropped if a part with root privileges would close a severe gap in [section 10](#10-requirements-coverage) |
