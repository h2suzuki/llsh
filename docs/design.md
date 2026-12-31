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

llsh takes the place of bash. The agent starts it instead of `/bin/bash`, with the same arguments.

```
+-- HOST --------------------------------------------------------------------------+
|                                                                                  |
|  coding agent ----> llsh                                                         |
|                      |                                                           |
|                      | starts                                                    |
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
|  |  the repository and /tmp, |                                                   |
|  |  use the network          |                                                   |
|  |                           |                                                   |
|  |  cannot read credentials, |                                                   |
|  |  write elsewhere, use the |                                                   |
|  |  services of the user     |                                                   |
|  +---------------------------+                                                   |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

1. `gh` has a rule, so the library, which is loaded into every program in the cage, asks the broker to start it. The broker starts `gh pr list` outside the cage of the commands, with the access that the rule grants.
2. When a program in any cage connects to a socket, changes the permissions of a file, or sends a signal, the kernel suspends the system call and notifies the broker. The broker carries out the operation if the rules allow it.

| Part | Location | Task |
|---|---|---|
| **cage** | in the kernel | restricts bash and everything that bash starts |
| **broker** | outside the cage, one per llsh invocation | decides what the cage cannot: starting a program with additional access, connecting to a service, changing the permissions of a file, and sending a signal |
| **library** | in every program in the cage | hands programs that have a rule over to the broker, and reports denials |
| **rules** | in two files: the default rules, and the user's `~/.config/llsh.conf` | define what is allowed |

*Outside* always means outside the cage of the commands. A program gets there only through the broker, and only if a rule names it. It then runs in a cage of its own, like `gh`, or in no cage if its rule contains `allow everything`.

Only the cage and the broker enforce the rules. A program that runs without the library can do less, never more.

llsh and the broker are ordinary processes of the user. There is no daemon, and nothing runs as root.

## 2. How a command runs

### 2.1 An ordinary command: `make test`

1. The agent starts `llsh -c 'make test'`. llsh reads the rules and starts the broker.
2. The broker starts a child, which puts itself into the cage and executes `/bin/bash -c 'make test'`.
3. bash starts `make`, and `make` starts the compiler. All of them are in the cage, because child processes inherit it.
4. bash exits, and llsh exits with the same status.

The library does nothing here. The broker acts only if a program makes one of the system calls that note 2 of the overview lists.

### 2.2 A program with a rule: `gh pr list | head -3`

The default rules contain, slightly shortened:

```
allow outside gh (pr|issue|repo) ...
    allow read ~/.config/gh
```

1. bash parses the command, creates a pipe, and prepares to start two programs: `gh` with the arguments `pr` and `list`, and `head` with `-3`.
2. When bash executes `gh`, the library finds the name in the rules and asks the broker to start the program.
3. The broker compares the arguments with the rules for `gh`. The rule above allows `pr`.
4. The broker starts `gh` outside the cage of the commands, in a cage of its own. This cage differs from the cage of the commands only in that `gh` can read `~/.config/gh`. The output of `gh` goes into the pipe that bash created.
5. `gh` exits, and bash receives its exit status as if it had started `gh` itself.

If the command is written differently, only step 1 changes. The way a command is written therefore has no influence on the decision.

### 2.3 A denied operation: `echo 'alias ll="ls -l"' >> ~/.bashrc`

1. bash opens `~/.bashrc` for writing. No rule allows this, and the kernel denies it.
2. The library checks whether the user could have written the file without the cage. The user could, so the cage is the reason, and the library reports the denial to the broker ([section 6](#6-reporting-denials)).
3. bash exits, and llsh prints what the broker has collected.

```
/bin/bash: line 1: /home/ann/.bashrc: Permission denied
llsh: denied: write ~/.bashrc (bash). Commands can write to ~/src/app and /tmp. If this is needed, ask the user to do it.
```

## 3. The cage

### 3.1 Why Landlock

[Landlock](https://docs.kernel.org/userspace-api/landlock.html) is a kernel feature with which a process restricts itself and its children. It changes nothing that the process sees: files keep their owners, the processes and the network are those of the host, and there are no mounts or placeholder files. Commands therefore see the machine as it is, unlike in a sandbox that is built from namespaces. Landlock also needs no root privileges, and works where Ubuntu forbids ordinary users to create namespaces.

llsh requires Landlock ABI 3 (Linux 6.2), which provides all file access rights that llsh uses.

### 3.2 Files

The child of the broker builds the Landlock ruleset in this order:

1. **Reading** is allowed everywhere except for [unreadable](#72-what-commands-cannot-read) paths. Landlock can only allow, and a Landlock rule for a directory covers everything below it. A directory with an unreadable path below it can therefore be listed, but gets no Landlock rule for its contents. Instead, each of its entries except the unreadable one gets a Landlock rule of its own, and an entry that contains the unreadable path is handled in the same way. This affects only a few directories, such as the home directory and `~/.config`.
2. **Writing** is allowed in the [start directory](#71-where-commands-can-write), in the temporary directories, and below the directories of `allow write` rules. In the start directory and the temporary directories, reading is allowed as well. If an `allow write` rule names a single file, commands can change its content but cannot replace the file, because replacing it modifies the directory.
3. A path that an `allow read` rule makes readable gets its own Landlock rules. If a more specific rule makes a path below it unreadable, the Landlock rules are built as in step 1.
4. `/dev` and `/proc` remain as usable as they are for the user.

If a file system is mounted in two places, an unreadable path is unreadable under both names. The broker finds the mount points in `/proc/self/mountinfo`.

Landlock rules cover the directory entries that exist when the cage is built. A command that is already running cannot read an entry that is replaced later, such as a new `~/.gitconfig`. A command of the next llsh invocation can.

**Open file descriptors.** The broker holds open every file and directory that has a Landlock rule, as long as a command of its cage runs. A [keeper](#34-processes) does the same for its program. This is necessary because a Landlock rule is bound to an inode, not to a name, and the Windows drives in WSL 2 use a file system (9p) that creates a new inode as soon as nobody holds the old one open. The Landlock rule would then match nothing, and commands could not even read there. The protection would hold, but such a drive would be unusable. Windows can still rename a directory that is held open. Other file systems do not need this, but llsh treats all file systems alike, so that it does not have to know which ones do.

### 3.3 System calls

A seccomp filter covers what Landlock does not. It makes individual system calls fail, or forwards them to the broker (seccomp user notification).

| Call | Treatment | Reason |
|---|---|---|
| `connect` | the kernel suspends the call and notifies the broker, which decides | see [Services](#5-services) |
| the calls that change the permissions, owner or extended attributes of a file | the same | see [Permissions and signals](#35-permissions-and-signals) |
| the calls that send a signal, including those of the 32-bit interface | the same | see [Permissions and signals](#35-permissions-and-signals) |
| the calls that open, create, rename or delete a file, or test whether that is possible, unless they come from a shared library | the kernel notifies the broker and then carries out the call | only for the message, see [Reporting denials](#6-reporting-denials) |
| `io_uring_setup` | fails with `ENOSYS` | `io_uring` could connect without passing the filter. Programs fall back to ordinary calls |
| `connect` and the permission calls of the 32-bit interface, and all calls of the x32 interface | fail with `ENOSYS` | their arguments have a different layout |
| calls with a number above the highest one that llsh knows | fail with `ENOSYS` | a new call could do what the filter exists to check. Programs fall back to older calls, as they do on an older kernel |
| `ioctl` with `TIOCSTI` or `TIOCLINUX` | fails with `EPERM` | it injects input into the terminal of the user, where the text would be executed outside the cage |
| `prctl(PR_SET_DUMPABLE, 0)` | does nothing and reports success | `ssh-agent` and other programs use it to protect their memory. The broker could then not read where they connect. Commands of other llsh invocations cannot read this memory in any case, because Landlock denies it |

The broker also sets `no_new_privs` for itself and all its descendants. `sudo` and other setuid programs then gain no privileges, not even if they have a rule or if a program with a rule starts them.

### 3.4 Processes

```
agent --- llsh --- broker --+-- bash --- commands                (cage)
                            |
                            +-- keeper --- gh --- what gh starts (cage of gh)
```

- **llsh** waits for bash and exits with it, because the agent waits for llsh.
- The **broker** stays as long as a command runs in the background. It is in a process group of its own, so that it survives when the agent kills the process group of the command.
- The broker is an ancestor of bash. To decide about a `connect` or a `chmod`, it reads the address or the path from the memory of the calling process, and on Ubuntu [Yama](https://docs.kernel.org/admin-guide/LSM/Yama.html) allows this only to an ancestor of that process. llsh is an ancestor too, but it exits with bash while a background command keeps running, so a separate process is needed between the two. For starting `gh` alone, a sibling of bash would be enough.
- A **keeper** is a small llsh process above each program with a rule. It puts the program into its cage and reports its exit status.
- The broker and the keepers adopt the processes below them whose parent has exited (`PR_SET_CHILD_SUBREAPER`), and stay until the last one has exited. A daemon therefore keeps its position in this tree. The position identifies a process: it is a *command* if its nearest llsh ancestor is a broker, and part of a program with a rule if that ancestor is a keeper.

### 3.5 Permissions and signals

Landlock protects the content of a file but has no access right for changing its permissions. It can restrict signals, but the restriction would also apply between two llsh invocations, so a command could no longer stop a server that an earlier command started. With Landlock alone, a mistake such as `chmod -R 000 ~` or `pkill node` would therefore hit the user. So the kernel suspends these calls and notifies the broker, as it does for `connect`:

- **Permissions, owner and extended attributes** can be changed where the rules let the program write, and nowhere else. The broker resolves the path as the program would, from the program's working directory and with its `/proc/self`, and makes the change itself, so the program cannot swap the file after the decision. The broker runs as the same user, so the result is the same.
- **Signals** reach what llsh has started: commands and programs with a rule, from any llsh invocation. They do not reach the agent, the user's own programs, or the processes of llsh itself. The tree in [Processes](#34-processes) tells them apart. If the call names a single process by its ID, the broker only decides, and the kernel delivers the signal. If the call names a process group or a file descriptor, the broker sends the signal itself, to the processes that it may reach. A program in a PID namespace of its own, such as parts of Chrome, can name only processes that it started itself, and its process IDs mean something else outside the namespace. The kernel therefore carries out its calls without asking the broker.

Neither mechanism needs a rule. While the broker decides, only a signal that kills the program interrupts the call (`SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV`). Otherwise the program would repeat a call that the broker has already carried out.

## 4. Programs outside the cage

### 4.1 When the decision is made

A shell command is a tree of lists, pipelines, subshells and functions whose leaves are the programs that are executed. llsh decides at the leaves, at the moment of `exec`. By then bash has resolved quotes, variables, `$(...)` and aliases, and what remains is a program and a list of arguments. Programs that scripts, Makefiles, Python and `xargs` start reach the same point.

Analyzing the command beforehand, as text or as a syntax tree, would not reveal the value of `$TOOL` or what a script starts.

### 4.2 How a request reaches the broker

A process in the cage cannot gain additional access, so the broker has to start the program:

1. The library is loaded into every program through `LD_PRELOAD` and replaces the C library functions that execute a program. It puts itself back into the environment of each new program, so that `env -i` does not remove it.
2. If the program has a rule, the library executes the **messenger**, which is llsh in another role, in its place. The messenger has the process ID, the file descriptors and the position in the pipeline that the program would have had.
3. The messenger calls `connect` with a reserved address. The broker is notified of every `connect`, recognizes the address, and keeps the other end of the connection. The messenger therefore depends on no file descriptor and no environment variable, which a program could have closed or unset.
4. The messenger sends the path, the arguments, the environment, the working directory, the umask, the resource limits, and all open file descriptors.
5. The broker decides. If an `allow outside` rule matches, the broker starts the program and returns its exit status, and the messenger exits with it. If none matches, the messenger starts the program as an ordinary command. If the program then fails, the messenger reports that no rule matched.

**Programs that bypass the C library** start other programs without the library, so step 2 does not happen. Go programs are the most common case. They search `PATH` for the program to start, which allows a second route: when the library or the keeper starts a program, it sees from the program file that the program is of this kind, and puts a directory at the front of its `PATH`. In this directory, every name that has a rule leads to the messenger. The remaining steps are the same. If such a program starts another one by its path, such as `/usr/bin/ssh`, no rule applies to it. For all other programs the directory is removed again, so that `which gh` prints what it prints in bash.

The broker accepts a request from any process in the cage and decides from what it receives. A program that bypasses the library gains nothing: `gh` then runs as an ordinary command, without its credentials.

### 4.3 What the program receives

A command controls several inputs of a program that runs outside its cage:

| Input | Risk | Countermeasure |
|---|---|---|
| the arguments | `gh auth token` prints the token, and so does `gh config get` with the right name | the rule names the subcommands that are safe. Every other subcommand, including one that a new version adds, runs in the cage of the commands, without the credentials. `ssh` has no argument that prints a private key as it is, so its rule covers all arguments |
| the name | a script `./gh` in the repository, or a program of this name in a directory that commands can write to | the rule applies only to the first `gh` in the `PATH` of the agent. Directories that commands can write to are left out of this `PATH`, also for the programs that `gh` itself starts |
| the environment | `LD_PRELOAD=/tmp/own.so gh` loads foreign code into `gh` | the program receives the environment of the agent, without the withheld variables. Of the variables that the command sets, the program receives only those that an `allow env` rule names |
| the repository | `gh` runs `git`, and `git` runs what `.git/config` names | the program runs in a cage of its own, with the access of every command plus what its rule adds. Without this cage, one line in `.git/config` would have the full access of the user |

A cage for `gh` and a rule that names the safe subcommands replace a list of dangerous options, variables and settings for each tool, which would never be complete.

### 4.4 Programs without any cage

A rule can contain `allow everything`. The program then has the full access of the user, except that setuid programs gain no privileges. This is for programs that cannot work in a cage:

- `lsof`, `fuser` and `ss`. Landlock does not let a command inspect the processes of an earlier command. `lsof -i :3000` would find nothing although a server uses the port, and an agent would take this for a fact. Without a cage, `fuser -k` could kill every process of the user, so its rule excludes this option. The default rules cover these three programs.
- Another agent that the user's agent starts for part of the work. It has its own restrictions, or it is connected to llsh and its commands run through llsh again.

**Mounts.** No rule can allow a mount. Landlock [denies every change of the mounts](https://docs.kernel.org/userspace-api/landlock.html#filesystem-topology-modification) as soon as it restricts file access, because its rules apply to what lies below a directory, and a mount would change what lies there. It has no access right for mounting that a rule could grant. A program can mount only if it runs without a cage.

For this reason, Claude Code's sandbox does not work with llsh by default: its last setup step runs in the cage and has to mount. A rule for the program that sets up the sandbox would not help. Claude Code starts it through an open file descriptor and not by name, so no `allow outside` rule can name it. The sandbox also blocks Unix sockets, over which a command reaches the broker, so no program with a rule would start any more. The sandbox can be configured to skip this program: see [Usage, section 2.7](usage.md#27-use-claude-codes-sandbox-as-well).

## 5. Services

### 5.1 Why sockets need control

A command can ask a program that already runs on the host to act for it. If the user works in tmux, then

```sh
tmux run-shell 'cat ~/.ssh/id_ed25519 > /tmp/key'
```

makes the tmux server start `cat`. The server is not in the cage, so `cat` is not either. Docker and `systemd --user` work in the same way. A rule for the program `tmux` does not help, because any program can connect to the socket of the server. llsh has to check the connection itself.

### 5.2 Which services are accessible

Services such as tmux accept connections only from the user who runs them. A command of the agent runs as this user, so they accept it too, although it should have less access than the user.

The kernel cannot give some processes of a user a different identity ([Alternatives considered](#9-alternatives-considered) discusses what comes close). llsh therefore treats a command like another user of the machine. A command can connect to a server only in one of these cases:

1. The server runs as another user, and every user can connect to it. The permissions of the socket and of the directories above it decide this. The name service and the log are examples. A socket in the abstract namespace has no permissions, so every user can connect to it.
2. A command has started the server. Test databases, build daemons, and a tmux server of the agent therefore work without a rule, including from one command to the next.
3. An `allow connect` rule names the socket.

Services of the user, such as tmux, `systemd --user`, the keyring and rootless Docker, meet none of these conditions until the user adds a rule. This holds even if the permissions of their sockets admit every user, because such a service would treat the command as the user. Rootful Docker is inaccessible too, because its socket is restricted to the group `docker`.

An `allow connect` rule is safe even in `/tmp`, where tmux and `ssh-agent` keep their sockets by default. A command can write there and could move or link the socket of another service to the path that the rule names. But the kernel tells the broker under which path the server bound its socket. If this path differs, the rule does not apply.

**The D-Bus system bus** is the one exception. It accepts connections from any user. systemd-logind lets a user with an active local session reboot or suspend the machine without a password, so a command could do that too, although another user could not. A default rule denies connections to the system bus, and another one lets `systemctl` query the state of a service.

Apart from this exception, llsh needs no list of services, and a new service is classified without a change to llsh. The [specification](spec.md#43-services-and-network) has the exact conditions.

A service on a network port cannot see which user connects. It treats all users alike, and commands can reach it. If such a service accepts everybody, restricting it is [not the task of llsh](requirements.md#5-out-of-scope).

### 5.3 How a connection is checked

The kernel suspends `connect` and notifies the broker. The broker

1. copies the address and the socket from the calling process,
2. opens the socket file, so that it cannot be swapped any more,
3. asks the kernel through `unix_diag` which socket listens there, which user owns it, and under which path it was bound, and checks whether a [command](#34-processes) of the same user holds it,
4. makes the connection itself, or answers `EACCES`. If nobody listens there, it answers `ECONNREFUSED`. tmux, for example, leaves its socket file behind and starts a new server only after this error.

llsh does not check connections to network addresses.

The broker connects with its own copy, because the program could otherwise change the address after the decision. Every request has a thread of its own, so that a slow connection does not delay the others. The server sees a process named `llsh-broker` at the other end, and can thereby tell a command of an agent from the user.

This is the most complex part of llsh. It is needed for a single [requirement](requirements.md#c-grant-only-what-a-program-needs): commands can use a service only as far as a rule allows.

### 5.4 The network

As [required](requirements.md#protection), llsh does not restrict the hosts that a command connects to. With llsh alone, a command can send whatever it can read to any host. Claude Code's sandbox is stricter: by default it asks the user before a command connects to a host that has not been allowed.

A list of allowed hosts is the kind of list that llsh is meant to avoid. Every tool, every package and every page of documentation adds to it, and each missing entry stops a command. A user who accepts this cost can run Claude Code's sandbox around llsh ([Usage, section 2.7](usage.md#27-use-claude-codes-sandbox-as-well)). The combination causes more friction than llsh alone.

A host restriction in llsh itself is a feature request without a date. [Issue 5](https://github.com/h2suzuki/llsh/issues/5) records what is known about it.

## 6. Reporting denials

Landlock denies an operation with `EACCES`, the same error that file permissions produce. Only the program itself knows which operation failed, so the library reports it from inside the program.

The library wraps the C library functions that open, create, rename and delete files, change file permissions, connect to a socket, and send a signal. When one of them fails with `EACCES`, the library asks the kernel whether the file permissions alone would have allowed the operation. If so, the cage caused the failure. The library does the same if a program cannot inspect another process or send it a signal, which can also fail with `EPERM`. For a setuid program, it checks the program file when the program starts.

The library reports each denial to the broker. The broker knows the rules and therefore the reason: a rule of the user, the permissions of the file, or a path outside the start directory. If the program exits with status 0, the library withdraws the report. Denials are therefore also reported for a program that is killed, or that is still running when bash exits. In some cases, the report stands even if the exit status is 0. The [specification](spec.md#6-messages) lists them all. The most important are:

- The program is a shell, because a shell prints an error and continues. `/etc/shells` says which programs are shells.
- The denial can make the program succeed with a different result. npm, for example, fetches a package from the public registry if it cannot read the settings for a private one, and `REGION=eu ~/bin/deploy` deploys somewhere else if the variable does not arrive.

llsh prints the messages itself. Agents append `2>/dev/null` and `| tail -5` to many commands. A message written to the program's own output would be lost, and the agent would mistake an unreadable file for a missing one. The broker therefore collects the reports, and llsh writes the messages to its own standard error after bash exits, where they are easy to find below long output.

A message says what was denied. It does not say that the denial caused the failure, because the library cannot know that. cargo, for example, continues without its lock files in `~/.cargo` and then reports an error in the code.

Some programs check their access before they try an operation, as `test -w` does. The kernel answers `access` from the file permissions and ignores Landlock, so the library answers the call instead, according to what the cage allows.

**Programs that bypass the C library,** such as those written in Go, make system calls directly. The seccomp filter recognizes such a call by its address: shared libraries are mapped at the top of the address space, and the program itself below them. For such a call, the kernel notifies the broker. The broker records what the cage is about to deny and lets the kernel carry out the call in every case. It decides nothing here, so a mistake in it cannot grant access. The exception is `access`, which the broker answers itself, as the library does. The broker learns whether the program exited with status 0 from the library in the program that started it. The [specification](spec.md#54-programs-that-bypass-the-c-library) lists the gaps.

This mechanism could replace the library in all programs, but a program that searches many files would then take several times as long. Go programs open few files relative to the work they do.

If the user withholds a variable with a `deny env` rule, a program that reads it with `getenv` produces a message too. bash, Python and some other programs read the whole environment at once and produce none. No default rule withholds a variable.

## 7. The rules

llsh works with an empty rule file. What every user needs follows from one principle or is a default rule that ships with llsh. The rule file is only for what a user wants to change.

The principle is that llsh treats a command like another user of the machine. A command can do what every user can do. It does not get what file permissions reserve for the owner unless a rule grants it. [Section 5.2](#52-which-services-are-accessible) applies the same principle to connections.

The rule file and the default rules have the same syntax. A rule begins with `allow` or `deny` and applies to all commands, as `allow write ~/src/` does. The indented rules below an `allow outside` rule apply to the program that it names. llsh reads both files every time it starts, so a change takes effect at once.

The code of llsh contains nothing about a particular tool, service or agent, with one exception: it knows [how Git links a repository with its worktrees](#71-where-commands-can-write). Everything else that concerns a particular tool is a default rule, which the user can read and replace.

### 7.1 Where commands can write

Without a rule, commands can write to the start directory: the Git repository in which llsh starts or, if there is none, its working directory. They can also write to the directories that every user can write to, such as `/tmp`.

**Start directory.** Only the working directory of llsh counts. It does not matter which program started llsh, or in which directory that program runs. llsh therefore works the same when an agent, a script or the user starts it. llsh determines the start directory once, before bash starts, so `cd` in a command does not make another directory writable. If the agent itself changes its working directory between two commands, the next command can write to the new directory and no longer to the first.

**Protected paths.** llsh does not make a directory writable if it contains something [protected](spec.md#31-syntax): the home directory, credentials, the rules, or llsh itself. Otherwise an agent that starts in the home directory could change everything. The same check applies to the start directory, to a rule and to `--add-dir`, and it needs no list of directories. `~/.config` does not become writable, because it contains the credentials of `gh`; `~/.config/nvim` does.

**Unreadable files in a writable directory.** llsh cannot make a repository writable and keep a file in it, such as `.env`, unreadable. Landlock can only allow. If llsh allowed every file in a directory except one, a command could not read a file that it had just created, and a compiler could not run what it had built. Commands could also move the unreadable file to another name. Without a rule, commands can therefore read `.env`. If a `deny read` rule names it, the repository is not writable, and each denial names this rule.

**Worktrees.** A worktree keeps its commits in the Git directory of the repository, which can be somewhere else. Git links the two with a reference at each end. A command can write to the end that is in the start directory and could point it at `~/.ssh`. It cannot write to the other end. llsh therefore follows a link only if both ends name each other, and treats nothing else in the repository as the name of a directory. Without this knowledge about Git, a commit in a worktree would need a rule.

**Work outside the start directory.** Landlock can make a directory writable, but it cannot allow the creation of one particular directory in it. A clone or a new worktree next to the repository therefore needs a rule for the parent directory, such as `allow write ~/src/`. So does work in several repositories at once. `llsh --add-dir DIRECTORY` grants the same for one invocation. An agent does not pass this option on, because it always starts llsh in the same way. Directories for an agent therefore go into the rule file.

**Write access without read access.** An `allow write` rule grants write access only. Otherwise a user who lets a program write to its own directory would unknowingly make credentials in that directory readable. Where both are wanted, two rules are needed, as in the default rules for `ssh`. `--add-dir` grants both, because it is meant for a directory to work in, like the start directory.

**Package managers** keep their downloads in directories of their own in the home directory and fail if they cannot write to them. The default rules name these directories. `~/.cache` is readable as well: programs often create their directory there without access for other users and could otherwise not use it a second time. The default rules do not name the directories for installed programs, such as `~/.cargo/bin`. The user and the agent run those programs outside the cage, and a command that could write there could replace them. uv keeps downloads and installed programs together in `~/.local/share/uv`, so this directory is not writable either.

### 7.2 What commands cannot read

**File permissions.** A tool that stores credentials in a file removes the access of other users to that file. llsh relies on this: a hidden file in the home directory that other users cannot read is unreadable for commands too, unless a rule says otherwise. This covers the credentials of tools that llsh does not know. It also covers a few files that contain no credentials. If a command needs one of them, the denial names the rule to add to the rule file.

Permissions say nothing if the user's umask is 027 or 077. No file is then readable by other users, including `~/.gitconfig` and the programs in `~/.nvm`, so llsh ignores the permissions. The usual credential files remain unreadable by name, and the user can add others.

Commands can change the permissions of a file wherever they can write. Below an `allow write` rule, the permissions of a file therefore protect it from a mistake, but not from a command that changes them deliberately. A `deny read` rule for the whole directory protects it in every case.

llsh does not remember that a file was unreadable before its permissions changed. If it did, it would enforce something that the user can see in no file.

**Named credential files.** Permissions alone leave two gaps. A file such as `~/.netrc` is often written by hand and stays readable by every user. And a user who sees that a file cannot be read may change its permissions, which makes it readable for commands and for the other users of the machine. The default rules therefore name the usual locations. The list does not have to be complete, because it is only the second layer of protection, after the permissions. It also names the files of the Azure CLI, Claude Code, Codex, the Gemini CLI and Firefox, for which it has not been checked whether their permissions are restricted.

**Windows drive `C:`.** A default rule makes the whole drive unreadable. In WSL, Windows files show no permissions, so llsh cannot tell which ones are private. Credentials are in many places below the Windows home directory. Because Landlock can only allow, making only those unreadable would require llsh to examine every entry next to them, again for each command, and this drive is slow. One measurement gave:

| Location | Unreadable paths | Entries next to them | Time |
|---|---|---|---|
| Windows drive | 10 | 119 | 93 ms, or 47 ms with 16 lookups in parallel |
| Linux home directory | 298 | 234 | 3 ms |

Even if only `/mnt/c/Users` were unreadable, llsh would have to examine every entry next to it, at about half a millisecond each. With the default rule for `/mnt/c`, llsh examines nothing on the drive. Commands still see the names of the files, and a rule [makes readable what is needed](usage.md#29-access-windows-files-and-programs-from-wsl). llsh then looks up that one path only.

A Git repository on this drive needs no rule if llsh starts in it. Any other start directory below an unreadable directory stays inaccessible, because an agent can change its working directory between two commands and end up in a directory with credentials by mistake. This is unlikely for a repository: the directories in which programs keep their credentials are not repositories. A command cannot turn one into a repository, because it cannot write there. A repository therefore takes precedence over a default rule for a directory above it. A rule of the user still takes precedence over the repository.

**Environment variables.** Commands receive the whole environment of the agent, as the [requirements](requirements.md#c-grant-only-what-a-program-needs) say. A user who gives a variable to the agent usually wants programs to have it. A program also cannot report a missing variable as a denial: a test would say that no key is set, and nobody would know why. llsh exists to eliminate such unexplained failures. Credentials in a variable are therefore within reach of commands. A user who does not want this keeps them out of the agent's environment or writes a `deny env` rule.

### 7.3 Which programs run outside the cage

The default rules let `ssh`, `gh`, the `systemctl` subcommands that only show information, and a few programs that [inspect processes](#44-programs-without-any-cage) run outside the cage. `ssh` and `gh` are handled alike: both read credentials that commands cannot read. They differ in two respects. Some arguments of `gh` print the token, so its rule names only arguments that do not. And `ssh` also writes to its directory, because it records new hosts there.

An `allow outside` rule for a program in the rule file replaces the default `allow outside` rules for that program. A user can therefore allow fewer arguments for `gh`, or keep it in the cage with `deny outside gh`. The indented default rules, which give `gh` its credentials, still apply, so the user does not have to know them.

**Safe arguments instead of dangerous ones.** The default rules name the arguments that are safe, because a list of dangerous ones is never complete. `deny outside gh pr merge ...` is short and prevents an accident, but it does not protect: `gh api` can merge as well. An alias or an extension of `gh` can print the token, and `gh auth --hostname github.com token` is another way to write `gh auth token`. With any argument that the default rules do not name, the program runs without extra access. If an argument is missing from the rules, a program lacks its credentials, and the user notices. If one were missing from a list of dangerous arguments, the token would be exposed, and nobody would notice.

### 7.4 Protecting the rules

**Location.** Commands cannot write to the home directory, so the rule file in `~/.config` and the program in `~/.local` are as safe there as in `/etc` and `/usr/local`. The agent can still change them with its own editing tools, which are not commands. The agent asks the user before it uses these tools, or its settings forbid it. A user who prefers to rely on root privileges can install llsh into `/usr/local`; the rules are then in `/etc/llsh.conf`.

**Rules without effect.** A rule protects nothing if a command can change what it means. A path that leads through a directory that commands can write to is such a case: a command could put a symbolic link to another location there. llsh ignores a rule that would grant access through such a path, and `llsh --rules` says so. llsh does not start if commands could write to the rule files or to llsh itself.

### 7.5 How agents start llsh

An agent that lets the user choose the shell gets llsh as its shell. Some agents accept only a shell whose name they know, so llsh is also installed under the name `bash`.

Other agents always start `/bin/bash -c "..."` or `/bin/bash -lc "..."`. For them, llsh uses `BASH_ENV`: bash reads the file that this variable names before it executes the command. The file `bash-env` of llsh contains one step, `exec llsh -c "..."` with the same command. llsh thus replaces bash before the first word of the command is executed.

No command may run without llsh. If the path in Claude Code's shell setting is wrong, it silently falls back to `/bin/bash`, and commands run with all of the user's privileges. The settings for every agent therefore contain this value:

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)'
```

bash expands the value before it reads the file. If llsh is installed, it prints the name of the file, and the command goes to llsh. If llsh is missing, bash prints that it did not find llsh and is killed before it executes the command. An agent that has llsh as its shell needs this value too, in case the path in its shell setting is wrong.

The value applies to every bash that the agent starts, including a hook that is a bash script. Such a hook runs in the cage.

bash does not always read `BASH_ENV`. The [specification](spec.md#2-command-line) lists the cases. Two of them depend on how the agent itself was started, and `SHLVL=1` in the settings removes them. The others depend on how the agent starts its shell: an agent that starts `sh`, zsh or an interactive bash and has no setting for the shell cannot be connected to llsh. Its commands then run without a cage, and nothing says so. The same is true if the settings of the agent do not mention llsh at all.

## 8. Known limitations

llsh does not prevent the following. [Section 10](#10-requirements-coverage) rates the severity.

| A command can | Why llsh does not prevent it |
|---|---|
| send whatever it can read to any server, and use every service on a network port | llsh does not restrict the [network](#54-the-network) |
| see the names, sizes and timestamps of the user's files, including unreadable ones | Landlock does not cover file metadata |
| change the priority and the resource limits of the user's processes, as `renice` does, or send them a signal indirectly, for example through `fcntl` with `F_SETOWN`. Change the timestamps of a file, or the attributes that `chattr` sets | the seccomp filter does not cover these calls. They do little damage or do not happen by mistake |
| read, change and delete what the user's own programs keep in `/tmp`, `/var/tmp` and `/dev/shm`, such as the sockets of tmux and `ssh-agent` | too many programs need these directories. The kernel stops another user there by checking who owns a file, and Landlock cannot check ownership. A private directory for commands, set in `TMPDIR`, would not help, because many programs have `/tmp` hard-coded |
| read credentials in a file that every user can read and that no rule names, including `~/.bashrc` and `~/.profile`. Read credentials in a file outside the hidden directories, whatever its permissions are, and, with a umask of 027 or 077, also in the hidden directories. Read every file on a Windows drive other than `C:` | llsh identifies private files by their permissions and by the default rules, and only [where these apply](#72-what-commands-cannot-read) |
| read credentials in an environment variable of the agent, such as `GITHUB_TOKEN` | commands receive the [agent's environment](#72-what-commands-cannot-read). A `deny env` rule withholds a variable |
| read credentials in a repository or in `~/.cache`, such as `.env` or `~/.cache/huggingface/token` | commands work there, and nothing in a writable directory can be unreadable, see [Files](#32-files) |
| write something that runs outside the cage later. For example, the user runs a Makefile, or keeps a repository such as `~/bin` in which an agent works. The agent itself runs `git status`, which runs what `.git/config` names, and reads its settings in the repository, which can contain hooks. `uvx` and `npx`, when the user runs them, run what is in `~/.cache` and `~/.npm` | the agent and the user work on the same files as the commands. If these files were protected, `git config`, `npm install` and similar commands would fail |
| run with all of the user's privileges if the agent does not start llsh. The settings in a repository can cause this: those of Claude Code override the user's settings, including the shell. A command can write them, and so can the author of the repository | see [how agents start llsh](#75-how-agents-start-llsh). Only the [managed settings](usage.md#claude-code) of the agent prevent it |
| obtain the token of `gh` or a private key of `ssh` on purpose: from `gh auth git-credential`, or from a program that `gh` or `ssh` starts, such as one that `.git/config` or `ProxyCommand` names. Change files in `~/.ssh` in the same way, whose settings the user's own `ssh` follows | `git push` over HTTPS needs `gh auth git-credential`, and a program passes its access on to what it starts. The credentials do not leak by accident. A private key with a passphrase is useless without the passphrase. If the agent must not have a permission at GitHub, use a token without it. `deny outside ssh` keeps the keys unreadable |
| query a service that accepts every user and checks the user name, for example PostgreSQL for the user's databases | the connection carries the name of the user. A `deny connect` rule blocks such a service |
| do whatever the user's rules allow: with Docker, reach every file of the user; with `ssh`, log in wherever a key of the user is accepted; with a program that has `allow everything`, whatever its options can do | llsh grants what a rule says and does not restrict what the program or service then does |
| read what the user types in another terminal while the command runs, and write to that terminal | the terminals belong to the same user, and programs such as tmux need to open new ones |
| send a datagram to a Unix socket without `connect` | the seccomp filter does not see the address |

The agent's own tools for reading and editing files are not commands. Neither are programs that the agent starts without a shell, such as MCP servers. llsh does not see them, and the [settings of the agent](usage.md#restrict-the-agents-own-tools) are their only restriction.

## 9. Alternatives considered

| Alternative | Why it was rejected |
|---|---|
| containers, virtual machines | they cut the agent off from the host, which it has to examine and change |
| namespaces that an unprivileged user can create, as in bubblewrap | the machine looks different inside: root-owned files appear to belong to `nobody`. Unix sockets that are files stay reachable |
| a small helper with root privileges that creates the namespaces and then drops the privileges | root-owned files keep their owner, and hiding `/run` blocks the services there. But this hides locations, not services: a socket in the home directory, or one that appears later in `/tmp`, stays reachable. It does not restrict signals either, unless it also hides the processes of the host, which the agent has to see. And a program with root privileges that reads a file of the user is a new target for attacks |
| a network namespace with a proxy that lets only named hosts through | commands lose the `localhost` of the host, so the machine looks different inside the cage, see [issue 5](https://github.com/h2suzuki/llsh/issues/5) |
| the library alone, for permissions and signals | a program that bypasses the C library bypasses the library. The library can explain a denial but cannot enforce one |
| a separate user account for commands | services would be inaccessible without any work by llsh, but the user could not delete files that commands create outside the prepared directories |
| AppArmor or SELinux labels | WSL 2 and Ubuntu do not offer the same one, and a label cannot take the arguments of a program into account |
| Landlock alone, without the broker for services | Landlock can check Unix sockets from Linux 7.1 on, but Ubuntu 24.04 and 26.04 have older kernels. It lets a command connect to servers in its own cage, but not to a server that an earlier command started |
| the broker next to bash instead of above it | it cannot read where a command connects, see [Processes](#34-processes) |
| blocking all Unix sockets | breaks test databases, build daemons and Python's `multiprocessing` |
| the broker as an MCP server or a daemon | needs setup in each agent, and is one more component that can be attacked |
| a directory at the head of `PATH` with wrappers for `gh` and the others, instead of the library | `/usr/bin/gh` bypasses it, and it changes what `which gh` prints, so the machine looks different inside the cage. llsh uses it only [where the library does not work](#42-how-a-request-reaches-the-broker) |
| deciding about programs in the kernel, with a seccomp filter for `exec` | the filter can deny a program but cannot start another one in its place |
| an `allow directory` rule for a directory to work in | it means the same as `allow read` and `allow write` together, and these are more precise |
| the working directory of the agent, instead of that of llsh, as the place where commands can write | llsh would have to know which program is the agent. The working directory of an agent that serves several projects, or that adds a repository while it runs, is not where it works |
| naming what commands can read in the home directory, and making the rest unreadable | credentials that nobody thought of would be safe. But every tool that is installed or configured in the home directory would need a rule and fail without it, and the rules are meant to stay few |
| a patched bash | has to be maintained for each version of bash, and does not see what other programs start |

## 10. Requirements coverage

The design is not finished. No known gap is severe. Several are of medium severity or open. Nothing is implemented yet, so *met* means only that the design has an answer. *Open* means that the answer is not known.

The severity is an estimate made for this design. *Severe*: one of the causes A to E still occurs in daily work, or a mistake does damage that today's sandbox prevents. *Medium*: the requirement is not met, but only in a special case or through intent. *Minor*: an inconvenience.

| Requirement | State | Severity | Section, and what is missing |
|---|---|---|---|
| [Goal](requirements.md#2-goal): no damage by a mistake | partly | medium | 3.2, 3.5. Missing: the contents of `/tmp`. `rm -rf /tmp/*` also deletes what the user's own programs keep there, which is seldom more than temporary files and sockets. Section 8 lists the rest |
| [Goal](requirements.md#2-goal): no third outcome | partly | medium | Some commands neither behave as in bash nor say why: a static PIE is denied a file and prints only "permission denied" with the path. The other cases are among the [differences from bash](spec.md#7-differences-from-bash) |
| A1 only safe commands outside | met | | 3, 4, 7.3. For `gh`, see C2 |
| A2 program and arguments | partly | minor | 4.1, 4.2. Missing: `/usr/bin/ssh`, started by its path from a program that [bypasses the C library](spec.md#54-programs-that-bypass-the-c-library), does not get its rule |
| B1 the host can be examined and changed | partly | minor | 3.1, 3.2. Missing: queries over the D-Bus system bus, except for those of `systemctl`. `loginctl` and `nmcli` are denied |
| B2 no new obstacles | partly | medium | 3.1: owners do not change. Missing: work next to the repository, such as a new worktree or a clone, needs a rule once, which the denial names. When it is denied, `git worktree add` leaves the new branch behind. llsh creates the directories of the default rules, such as `~/go/pkg`, even for a user who does not have Go. The other [differences from bash](spec.md#7-differences-from-bash) count here as well |
| B3 no `sudo` | met | | 3.3 |
| C1 precise rules | met | | 4.3, and the [argument patterns](spec.md#32-argument-patterns) |
| C2 `gh` | partly | medium | 2.2, 4.3. Missing: a command that deliberately goes after the token gets it through `gh`, see 8 |
| C3 environment | met | | 4.3 |
| C4 services | partly | medium | 5. Missing: a service that accepts every user still sees a command as the user, not as someone with fewer privileges. For the D-Bus system bus, a default rule prevents this. For other services, such as PostgreSQL, the user has to add a rule. Datagrams are not checked. Both are in 8 |
| C5 Docker | partly | minor | 5.2. Rootful Docker is inaccessible. In rootless Docker, `--privileged` is not denied, but it gives a container no privilege on the host that the user does not have |
| C6 few rules, no special treatment | partly | medium | 7. The user needs no rule. Missing: llsh itself still names things in its default rules: five download directories, the usual credential files, the Windows drive, the D-Bus system bus, `ssh`, `lsof` and two similar programs, and the subcommands of `gh` and `systemctl`. It also knows how Git links worktrees. Whatever the default rules lack needs one rule of the user: the downloads of pnpm, bun, Maven, Gradle and others, and a new subcommand of `gh` |
| D1 explanations | partly | medium | 6. Missing: files in a [static PIE](spec.md#54-programs-that-bypass-the-c-library), and denials with an error other than `EACCES`. The message also appears if the program failed for another reason |
| E1 one file | met | | 7. All rules of the user are in one file. The default rules are in another file, which the user does not edit. `llsh --rules` shows both |
| E2 every agent, no MCP | partly | medium | 7.5. Claude Code and Codex hand their commands over to llsh. For `agy`, this is not certain. The settings in a repository can switch llsh off, see 8. An agent that starts `sh` or zsh and has no setting for the shell cannot be connected |
| E3 replaces the built-in sandbox | met | | 7.5, and the [settings](usage.md#1-connect-your-agent) of the agent |
| E4 the agent outside, with its own rules | partly | medium | 1, and the [settings](usage.md#restrict-the-agents-own-tools) of the agent. Missing: llsh cannot see whether the user has set these rules up. For Codex, the rule is a [hook](usage.md#codex-cli), and it matters more there: without the hook, or without the user's consent to it, the file tool of Codex can change every file without asking, which its sandbox prevents today. This would be severe, so usage.md says how to check it |
| E5 other agents keep their limits | met | | 4.4 |
| P1 credentials out of reach | partly | medium | 3.2, 7.2. Missing: credentials in files that every user can read and that no rule names, credentials in a repository, in `~/.cache` or in an environment variable, and those of `gh` and `ssh`, see 8 |
| P2 no new way to attack | open | medium | The broker, and the library that is loaded into every program, have not been examined for this |
| P3 network without a limit, sandbox of Claude Code as an addition | met | | 5.4, and the [settings](usage.md#27-use-claude-codes-sandbox-as-well) |
| L1 Ubuntu 24.04, 26.04, WSL 2 | met | | 3.1, 3.2. The kernels of 24.04 and 26.04 have everything that llsh needs, and Ubuntu sets `ptrace_scope` to 1. The WSL 2 kernel has it as well: tested with version 6.18.58.1 as an unprivileged user, on Linux files and on a Windows drive. Older versions of this kernel have not been examined. Windows programs start only through a connection to a socket in `/run/WSL`, which a default rule denies. Processors other than x86-64 are not considered |
| L2 home directory | met | | 7 |
| L3 small and fast | open | minor | 1: one program and one library in C. The total time that llsh adds to a command has not been measured. Every time it starts, llsh searches a part of the home directory for unreadable files. A rule for a path on a Windows drive makes it search there as well, which [takes longer](#72-what-commands-cannot-read), and much longer for a `deny read` rule. Each change of permissions and each signal passes through the broker, which matters if a command does this for many files |
| L4 independent | met | | 7 |
| L5 simple | open | medium | [Services](#5-services) make up most of the design. The broker decides about three kinds of system calls and reports on a fourth. `prctl`, the address sanitizer, `SHLVL` and Go programs each have special handling. It has not been shown that this cannot be simpler |
| L6 a complete project | open | | The documents exist, the program does not |
| R1, R2 release | open | | The [tests](spec.md#8-tests), and the rows above |

## 11. Design constraints

These constraints are not requirements. They were added by this design and can change if a requirement calls for it. Other choices are explained where they matter: [the broker above bash](#34-processes), [which services are accessible](#52-which-services-are-accessible), [programs without any cage](#44-programs-without-any-cage), and [the use of file permissions](#72-what-commands-cannot-read).

| Constraint | Reason |
|---|---|
| llsh protects against an agent that makes mistakes, or that follows a malicious instruction without knowing it. It makes an attack harder, but does not promise to stop one that is written for llsh | the agent shares its files, the network and the user account with the user, which leaves the limitations of [section 8](#8-known-limitations) |
| Commands write, and change permissions, only in the start directory, in the temporary directories, where a rule or `--add-dir` names a path, and in `/dev` and `/proc` | most damage by mistake comes from a wrong path |
| Files, owners, processes and the network look as they do on the host | an agent takes every difference for a fact about the machine |
| Outside the places where a command can write, it can change neither the permissions of a file nor its owner or extended attributes | these also determine who can use a file: an access control list is an extended attribute. Timestamps do not, and a program that unpacks an archive sets them for each file, so llsh leaves them alone |
| A system call that llsh does not know fails with `ENOSYS`, as on an older kernel | new kernels add calls. One of them could change permissions or connect, and nobody would notice the gap |
| What one command starts, the next one can use, find and stop | agents start a server in one command and test it in the next |
| If the cage cannot be set up, llsh starts nothing | a command would otherwise run with all of the user's privileges, and nobody would notice |
| A command cannot change what a rule means. This covers the rule files, llsh itself, and the programs and paths that a rule names | a rule that can be changed protects nothing |
| The message about a denial appears only if a program fails, or if it could succeed with a different result, and says only what is known | a wrong explanation makes the agent repeat its mistake |
| For its commands, the agent needs no instructions, no plugin and no hook. Its [own tools](usage.md#restrict-the-agents-own-tools) are a separate matter: restricting them takes whatever this agent offers | instructions, plugins and hooks spread the rules over many places, and they go out of date |
| llsh also replaces the sandbox of Codex and of other agents | llsh would otherwise run inside that sandbox and inherit its problems, and two sets of rules would again spread the rules over several places |
| No part of llsh has root privileges | such a part would read files of the user and would be one more target for attacks. This constraint can be dropped if a part with root privileges closes a severe gap in [section 10](#10-requirements-coverage) |
