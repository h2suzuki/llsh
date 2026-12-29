# Design

This document says how llsh is built, and why in this way. It answers the causes A to E of the [problem](requirements.md#12-why-it-happens). What exactly llsh does, as seen from outside, is in the [specification](spec.md).

1. [Overview](#1-overview)
2. [The way of a command](#2-the-way-of-a-command)
3. [The cage](#3-the-cage) (A, B)
4. [Programs that get more](#4-programs-that-get-more) (C)
5. [Services](#5-services) (C)
6. [Explaining refusals](#6-explaining-refusals) (D)
7. [The rules](#7-the-rules) (E)
8. [What llsh does not stop](#8-what-llsh-does-not-stop)
9. [Alternatives](#9-alternatives)
10. [How the requirements are met](#10-how-the-requirements-are-met)
11. [Conditions of the design](#11-conditions-of-the-design)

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
|  |  bash                     |        |  compares     |   |  gh               |  |
|  |   |                       |  (1)   |  with the     |   |  can also read    |  |
|  |   +-- gh pr list ---------|------->|  default      |-->|  ~/.config/gh     |  |
|  |   |                       |        |  rules and    |   |                   |  |
|  |   |                       |        |  yours        |   +-------------------+  |
|  |   |                       |        |               |                          |
|  |   +-- make                |        |               |   +-- YOUR SERVICES --+  |
|  |        |                  |  (2)   |               |   |                   |  |
|  |        +-- tests ---------|------->|               |-->|  tmux, Docker,    |  |
|  |                           |        |               |   |  systemd --user   |  |
|  |                           |        +---------------+   |                   |  |
|  |  can read files, write in |                            +-------------------+  |
|  |  the repository and /tmp, |                                                   |
|  |  use the network          |                                                   |
|  |                           |                                                   |
|  |  cannot read logins, write|                                                   |
|  |  elsewhere, use services  |                                                   |
|  +---------------------------+                                                   |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

1. "Start `gh` with `pr list`." The library asks, because `gh` has a rule. The broker starts it outside the cage of the commands, with what the rule gives it.
2. "Connect to this socket", "change the permissions of this file", "send this signal". The kernel asks, for every program in a cage. The broker does it if the rules allow it.

| Part | Runs | Task |
|---|---|---|
| **cage** | in the kernel | takes rights away from bash and from everything that bash starts |
| **broker** | outside the cage, one for each call of llsh | decides about what the cage cannot decide: starting a program with more rights, connecting to a service, changing the permissions of a file, and sending a signal |
| **library** | in every program in the cage | passes programs that have a rule on to the broker, and explains refusals |
| **rules** | the default rules of llsh, and `~/.config/llsh.conf` of the user | say what is allowed |

*Outside* always means: not in the cage of the commands. A program gets there only through the broker, and only if a rule names it. It is then in a cage of its own, like `gh`, or in none if its rule says `allow everything`.

The cage protects. The library only helps: a program without it can do less, not more.

llsh and the broker are ordinary programs of the user. There is no daemon, and nothing runs as root.

## 2. The way of a command

### 2.1 An ordinary command: `make test`

1. The agent starts `llsh -c 'make test'`. llsh reads the rules and starts the broker.
2. The broker starts a child. The child puts itself into the cage and becomes `/bin/bash -c 'make test'`.
3. bash starts `make`, `make` starts the compiler. All of them are in the cage, because the kernel passes it on to every child.
4. bash ends, and llsh ends with the same status.

The library has nothing to do. The broker is asked only if a program connects to something, changes the permissions of a file, or sends a signal.

### 2.2 A program with a rule: `gh pr list | head -3`

The default rules contain, somewhat shortened,

```
allow outside gh (pr|issue|repo) ...
    allow read ~/.config/gh
```

1. bash resolves the line. It makes a pipe and is about to start two programs: `gh` with the arguments `pr` and `list`, and `head` with `-3`.
2. When `gh` is executed, the library finds the name in the rules and asks the broker instead.
3. The broker compares the arguments with the rules for `gh`. `pr` is among those that it may start.
4. The broker starts `gh` outside the cage of the commands, in a cage of its own. It is the same as the one of the commands, except that `gh` can read `~/.config/gh`. Its output goes into the pipe that bash has made.
5. `gh` ends, and bash gets its exit status, as if it had started `gh` itself.

Another way of writing the command changes step 1 only. This is why causes A and C disappear together.

### 2.3 A refusal: `echo 'alias ll="ls -l"' >> ~/.bashrc`

1. bash opens `~/.bashrc` for writing. No rule allows this, and the kernel refuses.
2. The library asks the kernel whether the user could have written the file without the cage. This is so, therefore the cage is the reason, and the library tells the broker.
3. bash ends, and llsh writes what the broker has collected.

```
/bin/bash: line 1: /home/ann/.bashrc: Permission denied
llsh: refused: write ~/.bashrc (bash). Commands can write in ~/src/app and /tmp. If this is needed, ask the user to do it.
```

## 3. The cage

### 3.1 Landlock, not namespaces

[Landlock](https://docs.kernel.org/userspace-api/landlock.html) is a part of the kernel with which a process takes rights away from itself and its children. It changes nothing that the process sees. Files keep their owners, processes and the network are those of the host, and no mounts or placeholder files are made. This is what removes cause B. It also needs no root, and works where Ubuntu forbids namespaces to ordinary users.

llsh requires Landlock ABI 3 (Linux 6.2), which covers all the rights for files that are used here.

### 3.2 Files

The broker's child builds the rule set in this order:

1. **Reading** is allowed everywhere except for [closed](#72-what-commands-cannot-read) paths. Landlock can only allow, and a Landlock rule for a directory covers everything below. Therefore a directory with a closed path below can be listed, but gets no Landlock rule for its files. Its entries get one each, and those that contain the closed path are treated in the same way. This concerns only a few directories, such as the home directory and `~/.config`.
2. **Writing** is allowed in the [place where llsh is started](#71-where-commands-can-write), in the temporary directories, and below the directories in `allow write` lines. In the first two, reading is allowed as well. If the line names a single file, its content can be changed, but the file cannot be replaced by another one. That would be a change of the directory.
3. What an `allow read` line opens gets Landlock rules of its own. If a more precise line closes something below, they are made as in step 1.
4. `/dev` and `/proc` stay usable as they are for the user.

If a file system is mounted in two places, a closed path is closed under both names. The broker finds them in `/proc/self/mountinfo`.

Because Landlock rules are for the entries that exist at the start, a command that is already running cannot read an entry that is replaced later, such as a new `~/.gitconfig`. The next one can.

**The broker keeps open what has a Landlock rule,** as long as a command of its cage runs. A [keeper](#34-processes) does the same for its program. A Landlock rule is not for a name, but for the inode, with which the kernel represents a file or directory. The Windows drives in WSL 2 are a file system (9p) that makes a new inode as soon as nobody has the old one open. The rule would then match nothing, and commands could not even read there. This would not be a gap in the protection, but nobody could work on such a drive. Windows can still rename such a directory. The other file systems do not need this. They are treated in the same way, so that llsh does not have to know which ones do.

### 3.3 System calls

A seccomp filter, with which the kernel can refuse or forward single system calls, covers what Landlock does not:

| Call | Treatment | Reason |
|---|---|---|
| `connect` | the kernel stops the call and asks the broker | see [Services](#5-services) |
| the calls that change permissions, owner or extended attributes of a file | the same | see [Permissions and signals](#35-permissions-and-signals) |
| the calls that send a signal, also those of the 32-bit interface | the same | the same |
| the calls that open, create, rename or delete a file or ask whether this is possible, if they do not come from a shared library | the kernel asks the broker, and then carries them out | only for the message, see [Explaining refusals](#6-explaining-refusals) |
| `io_uring_setup` | fails with `ENOSYS` | it could connect without the filter. Programs fall back to ordinary calls |
| `connect` and the calls for permissions of the 32-bit interface, and all calls of the x32 interface | fail with `ENOSYS` | their arguments have another form |
| calls with a number above the last one that llsh knows | fail with `ENOSYS` | one of them could do what the filter is there to judge. Programs fall back to older calls, as they do on an older kernel |
| `ioctl` with `TIOCSTI` or `TIOCLINUX` | fails with `EPERM` | it types into the terminal of the user, where the text would be executed outside the cage |
| `prctl(PR_SET_DUMPABLE, 0)` | does nothing and reports success | `ssh-agent` and others protect their memory with it. The broker could then not see where they connect. Other calls of llsh cannot read the memory in any case, because Landlock forbids it |

The broker also sets `no_new_privs` for itself and everything below. With it, `sudo` and other setuid programs get no additional rights, not even in a program with a rule.

### 3.4 Processes

```
agent --- llsh --- broker --+-- bash --- commands                (cage)
                            |
                            +-- keeper --- gh --- what gh starts (cage of gh)
```

- **llsh** waits for bash and ends with it, because the agent waits for llsh.
- The **broker** stays as long as a command runs in the background. It is in a process group of its own, so that it survives when the agent stops the group of the command.
- **The broker is above bash, and not beside it.** To decide about a `connect` or a `chmod`, the broker has to read the address or the path from the memory of the calling process. Ubuntu allows this only to an ancestor of the process ([Yama](https://docs.kernel.org/admin-guide/LSM/Yama.html)). llsh is an ancestor, too, but it ends with bash, while a command in the background goes on. So there has to be another process between the two. For starting `gh` alone, a place beside bash would do.
- A **keeper** is a small process of llsh above each program with a rule. It puts the program into its cage and reports its status.
- Broker and keeper adopt the processes below them whose parent has ended (`PR_SET_CHILD_SUBREAPER`), and stay until the last one has ended. So a daemon does not leave its place in this tree. The tree says who a process is: a *command*, if the nearest process of llsh above it is a broker, and part of a program with a rule, if it is a keeper.

### 3.5 Permissions and signals

Landlock protects what is in a file, but has no right for changing its permissions. It can limit signals, but then also between two calls of llsh, and a server of an earlier command could not be stopped any more. A mistake such as `chmod -R 000 ~` or `pkill node` would therefore hit the user. So the kernel stops these calls and asks the broker, as it does for `connect`:

- **Permissions, owner and extended attributes** can be changed where the rules let the program write, and nowhere else. The broker finds the file as the program would find it, from its working directory and with its `/proc/self`, and makes the change itself. The program can then not exchange the file after the decision. The broker belongs to the same user, so the result is the same.
- **Signals** reach what llsh has started: commands and programs with a rule, no matter in which call. They do not reach the agent, the programs of the user, and the processes of llsh itself. The tree of [Processes](#34-processes) says which is which. If the call names one process by its number, the broker only decides, and the kernel does the rest. If it names a group or a descriptor, the broker sends the signal itself, to those that it may reach. A program in a PID namespace of its own, such as a part of Chrome, can name only what it has started itself, and by numbers that mean something else outside. The kernel carries out its calls without a decision.

Neither needs a rule. While the broker decides, only a signal that kills the program interrupts the call (`SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV`). Otherwise the program would repeat a call that the broker has already carried out.

## 4. Programs that get more

### 4.1 When the decision is made

A shell command is a tree of lists, pipelines, subshells and functions. Its leaves are the programs that are executed. llsh decides at the leaves, at the moment of `exec`. By then bash has done all the work: quotes, variables, `$(...)` and aliases are resolved, and what is left is a program and a list of arguments. Scripts, Makefiles, Python and `xargs` arrive at the same point.

Reading the command beforehand, as a text or as a syntax tree, would not know the value of `$TOOL` and would not see what a script starts.

### 4.2 How the request reaches the broker

A process in the cage cannot get more rights. The program has to be started by somebody else, which is the broker:

1. The library is loaded into every program through `LD_PRELOAD`, and replaces the functions of the C library that execute a program. It puts itself into the environment of each new program again, so that `env -i` does not lose it.
2. If the name of the program has a rule, the library executes the **messenger** in its place, which is llsh in another role. It has the process number, the descriptors and the place in the pipeline that the program would have had.
3. The messenger calls `connect` for a reserved name. The broker sees every `connect` anyway, recognizes the name, and keeps the other end. So the messenger needs no descriptor and no variable, which a program could have closed or removed.
4. The messenger sends the path, the arguments, the environment, the working directory, the umask and the limits, and all open descriptors.
5. The broker decides. If an `allow outside` line matches, it starts the program and returns its exit status, with which the messenger ends. If none matches, the messenger starts the program as an ordinary command. If the program then fails, the messenger says that no rule has matched.

**Programs without the C library** do not reach step 2. Programs written in Go are the most frequent ones. They look for a program in `PATH`, and this gives a second way: the library, or the keeper, sees from the file which it starts that it is such a program, and puts a directory at the head of its `PATH`. There, every name with a rule leads to the messenger. The rest is the same. In all other programs, the directory is taken out again, so that `which gh` says what it says in bash.

The broker accepts such a request from every process in the cage, and decides from what it receives. If a program avoids the library, it does not get more: `gh` then runs as an ordinary command, without its login.

### 4.3 What the program gets, and what it does not

The program is exposed to things that a command controls. Each needs an answer:

| From the command | Danger | Answer |
|---|---|---|
| the arguments | `gh auth token` prints the login, and so does `gh config get` with the right name | the rule names the subcommands that are safe. Every other one, also one that comes with a new version, runs in the cage of the commands, without the login. `ssh` has no argument that prints a key as it is, so its rule is for all arguments |
| the name | a script `./gh` in the repository, or a program of this name in a directory that commands can write | only the first `gh` in the `PATH` of the agent has the rule. Directories that commands can write are left out of this `PATH`, also for what `gh` itself starts |
| the environment | `LD_PRELOAD=/tmp/own.so gh` loads foreign code into `gh` | the program gets the environment of the agent, without the withheld variables. Of the variables that the command sets, only those get through that an `allow env` line names |
| the repository | `gh` runs `git`, and `git` runs what `.git/config` names | the program is in a cage of its own: what every command can do, and what its rule adds. Without it, one line in `.git/config` would have all rights of the user |

The cage for `gh`, and naming what is safe, replace a list of dangerous options, variables and settings for each tool. Such a list would never be complete.

### 4.4 Programs without a cage

A rule can contain the line `allow everything`. The program then has the rights of the user, except that setuid programs do not work. This is for programs to which a cage does not apply:

- `lsof`, `fuser` and `ss`. Landlock does not let a command look into processes of an earlier command, and `lsof -i :3000` would end with nothing found, although a server uses the port. An agent would take this for a fact. Without a cage, `fuser -k` could stop every process of the user, so its rule leaves this out. The default rules contain them.
- another agent, which your agent starts for a part of the work. It has its own limits, or its commands go through llsh again if it is connected to it.

**Why no rule can allow a mount.** Landlock [refuses every change of the mounts](https://docs.kernel.org/userspace-api/landlock.html#filesystem-topology-modification) as soon as it limits files. Its rules hold for what lies below a directory, and a mount would change what lies there. It knows no right for this that a line of the rule file could give. A program can mount only if it runs without a cage.

This is why the sandbox of Claude Code does not work with llsh by default: its last step runs in the cage, and has to mount something. A rule for the program that sets it up would not help. Claude Code starts this program through an open descriptor and not by a name, so that no `allow outside` line can name it. The program also closes unix sockets, over which a command reaches the broker, so that no program with a rule would start any more. But the sandbox can be told to leave out this program: [Usage, section 2.7](usage.md#27-keep-the-sandbox-of-claude-code-as-well).

## 5. Services

### 5.1 The way around the cage

A command can ask a program that is already running on the host. If the user works in tmux, then

```sh
tmux run-shell 'cat ~/.ssh/id_ed25519 > /tmp/key'
```

makes the tmux server start `cat`. The server is not in the cage, so `cat` is not either. Docker and `systemd --user` work in the same way. A rule for the program `tmux` does not help, because every program can open the socket of the server. The connection has to be judged.

### 5.2 Which services are open

These services protect themselves. They let their own user in, and nobody else. The mistake is only that a command of the agent *is* this user. It should be seen as somebody with fewer rights.

The kernel has no such identity for a part of a user ([Alternatives](#9-alternatives) shows what comes close). So llsh asks, for every connection, the question that this identity would answer: **could any other user of the machine connect here?** The permissions of the socket and of the directories above it give the answer, as they do for other users. A service of the user stays closed even if they let others in, because it would take the command for its user.

- tmux, `systemd --user`, the keyring and a rootless Docker keep their sockets in directories of the user. They are closed. The socket of an ordinary Docker is for the group `docker`, so it is closed as well.
- The name service and the log run as another user and are there for everybody. They are open.
- A socket in the abstract namespace has no permissions. It is open if its server runs as another user.
- A server that a command has started is open, although other users could not connect. Test databases, build daemons, and a tmux of the agent work without a rule, also from one command to the next.
- An `allow connect` line opens a service of the user. This is safe also in `/tmp`, where tmux and `ssh-agent` keep their sockets by default. A command can write there, and could move or link the socket of another service to the place that the line names. But the kernel tells the broker under which path the server has opened its socket. If this is another one, the line does not count.

**One exception: the system bus.** Every user can connect to it, but the services behind it look at who asks. In a session at the screen, they let the user restart or suspend the machine without a password. A command would then get what another user does not get. A default rule closes the system bus, and another one lets `systemctl` ask for the state of a service.

Apart from this, no list of services is needed, and a new one falls into the right group by itself. The [specification](spec.md#43-services-and-network) has the exact conditions.

A service on a network port cannot see which user connects. It treats all users alike, and commands can reach it. If it lets everybody in, closing the entrance is [its own task](requirements.md#5-not-the-task-of-llsh).

### 5.3 How a connection is judged

The kernel stops `connect` and tells the broker. The broker

1. takes a copy of the address and of the socket from the calling process,
2. opens the socket file, so that it cannot be exchanged any more,
3. asks the kernel which socket listens there, to which user it belongs, and with which path it was opened (`unix_diag`), and looks whether a [command](#34-processes) of the same user holds it,
4. makes the connection itself, or answers `EACCES`. If nobody listens there, it answers `ECONNREFUSED`: tmux, for example, leaves its socket behind, and starts a new server only after this answer.

It makes the connection itself, with its own copy, because the program could otherwise change the address after the decision. Every request has a thread of its own, so that a slow connection does not hold up the others. The server sees a process named `llsh-broker` at the other end, by which it can tell a command of an agent from its user.

This is the most complex part of llsh. It is there for one requirement, that a service is open only as far as a rule says (C4).

### 5.4 The network

llsh does not limit the hosts to which a command connects ([P3](requirements.md#protection)). With llsh alone, a command can send what it can read to any host. This is looser than the sandbox of Claude Code, which by default asks the user before a command connects to a host that has not been allowed.

A list of hosts is again the kind of list that llsh is to end. Every tool, every package and every page of documentation adds to it, and each gap stops a command (C6). Whoever accepts this for the limit can keep the sandbox of Claude Code around llsh: [Usage, section 2.7](usage.md#27-keep-the-sandbox-of-claude-code-as-well). This is a trade-off: the cage is then not as free of friction as llsh alone.

A limit in llsh itself is a feature request without a date. [Issue 5](https://github.com/h2suzuki/llsh/issues/5) has what is known about it.

## 6. Explaining refusals

Landlock refuses with `EACCES`, like ordinary permissions. The reason has to be added in the program that was refused, because only there it is known what the program wanted.

The library replaces the functions of the C library that open, create, rename and delete files, that change their permissions, and that connect or send a signal. If one fails with `EACCES`, it asks the kernel whether the ordinary permissions would have allowed it. If so, the cage was the reason. It does the same for a look into another process and for a signal, which can also fail with `EPERM`. For a setuid program, it looks at the program file at the start.

The library then tells the broker what was refused. The broker knows the rules, and so the reason: a line of the user, the permissions of the file, or another place than the one where llsh was started. If the program ends with success, the library takes it back. So a program that is killed, or that still runs when bash has ended, is reported as well. A shell takes nothing back, because it reports an error and goes on. `/etc/shells` says which programs are shells. The library also does not take back what makes a program succeed with another result: npm, for example, takes a package from the public registry if it cannot read the settings for a private one, and `REGION=eu ~/bin/deploy` deploys to another place if the variable does not arrive.

**The line is written by llsh, and below everything else.** Agents write `2>/dev/null` and `| tail -5` behind many commands. If the program wrote the line itself, it would be lost there, and the agent would take a closed file for a missing one. So the broker collects the lines, and llsh writes them to its own standard error when bash has ended. There they are also easy to find below a long output.

The line says what was refused, and not that this was the reason for the error. The library cannot know that. For example, cargo goes on without its lock files in `~/.cargo`, and then reports an error in the code.

Some programs do not try, but ask first, as with `test -w`. The kernel answers `access` from the ordinary permissions, and does not think of Landlock. So the library answers in its place, as the broker would.

**Programs without the C library,** such as those written in Go, call the kernel themselves. The filter can see this from the address of the call: shared libraries lie at the top of the address space, and the program itself below. For such a call, the kernel asks the broker. It notes what the cage will refuse, and lets the kernel carry the call out in every case. So it decides nothing here, and a mistake opens nothing. Only a question with `access` it answers itself, as the library does. Whether the program has ended with success, it hears from the library in the program that has started it. The [specification](spec.md#54-programs-without-the-c-library) says where this has a gap.

This could replace the library in all programs. But a program that searches many files would then take several times as long. Programs written in Go open few files, compared with the work that they do.

If the user withholds a variable with a `deny env` line, a program that asks for it with `getenv` gives a line as well. bash, Python and some others read all variables at once, and give none. No default rule withholds a variable.

## 7. The rules

llsh works with an empty rule file. What is the same for every user is not a question for the user. It follows from a principle, or it is a default rule that comes with llsh. A line in the rule file is there only for what one user wants differently.

The principle is the one of [Services](#52-which-services-are-open), where it decides about connections: **a command is like another user of the machine.** What every user can do, it can do. What the permissions keep for the owner, it does not get, unless a rule says so.

The rule file and the default rules have the same form. Each line begins with `allow` or `deny`, and is for all commands, as `allow write ~/src/`. The indented lines below an `allow outside` line are for the program that it names. Both files are read for each call of llsh, so that a change applies at once.

Apart from [how git connects a repository with its worktrees](#71-where-commands-can-write), the program of llsh contains no rule about a tool, a service or an agent. What concerns a particular one is a line, in the same form for all. The user can see the default rules, and replace each of them.

### 7.1 Where commands can write

The work is where llsh is started. So commands can write there without a rule: in the repository, or, if there is none, in the directory. They can also write in the directories in which every user can write, such as `/tmp`.

**Only the place of llsh counts.** It is known however llsh is started: by an agent, by a script, or by the user in a terminal. Who started it, and where this program stands, makes no difference. The place is taken once, before bash starts. `cd` in a command does therefore not open another directory. If the agent itself changes its directory between two commands, the next one can write there, and no longer in the first one.

**A directory is not opened if something in it has to be protected:** the home directory, a login, the rules, or llsh. An agent that is started in the home directory could otherwise change everything. This is one rule for every way to open a directory, by the place of llsh, by a line, or by `--add-dir`. No list of directories is needed for it. `~/.config` is not opened, because the login of `gh` is in it, and `~/.config/nvim` is.

**Why nothing can be closed inside a directory with work.** This is the one thing that users will want and that llsh cannot do: work in a repository, but without `.env`. Landlock can only allow. If all files of a directory were allowed except for one, a new file in it could not be read by the command that has created it, and a compiler could not start what it has built. And commands could move the closed file to another name. So there are two answers only, and the safe one is chosen: the directory is not opened, and the refusal names the line.

**A repository is more than a directory.** A worktree keeps its commits in the git directory of the repository, which can lie somewhere else. git connects the two with a link at each end. A command can write the end that is in the repository, and could name `~/.ssh` there. It cannot write the other end. So llsh follows a link only if both ends name each other, and takes nothing else in the repository as the name of a directory. This is the one thing that the program of llsh knows about a tool. Without it, a commit in a worktree would need a rule.

**What needs a line.** Landlock can open a directory, but not the creation of one certain directory in it. A clone or a new worktree beside the repository therefore needs a line for the directory above, such as `allow write ~/src/`. So does work in several repositories at the same time. If this is for one call only, `llsh --add-dir DIRECTORY` does it without a line. An agent does not pass this option on: it starts llsh itself, always in the same way. Directories for an agent are therefore lines in the rule file.

**To write is not to read.** An `allow write` line gives only what its word says. Otherwise a user who lets a program write into its directory would also open a login that lies there, and would not know it. Where both are wanted, there are two lines, as for `ssh` in its directory. `--add-dir` stands for both, because it is for a directory with work, like the place where llsh is started.

**Package managers** keep their downloads at places of their own in the home directory, and fail if they cannot write there. The default rules name them. `~/.cache` may be read as well: programs often create their directory there closed to others, and could not use it a second time. The default rules do not name the directories for installed programs, such as `~/.cargo/bin`. The user and the agent run what is there, outside the cage, and a command could have replaced it. uv keeps downloads and installed programs together in `~/.local/share/uv`, so this directory is not opened either.

### 7.2 What commands cannot read

**The permissions say what is private.** A tool that keeps a login in a file closes this file to other users. llsh takes this as its mark: what is closed to other users among the hidden files of the home directory, commands cannot read either, unless a line says so. A login of a tool that llsh does not know is then closed as well. This also closes a few files that contain no login. If a command needs one, the refusal says so, and names the line for the rule file.

This needs permissions that mean something. If the umask of the user is 027 or 077, every file is closed to others, also `~/.gitconfig` and the programs in `~/.nvm`. The mark then says nothing, and llsh does not use it. The usual logins are still closed by their names, and the user can add others.

And commands can change the permissions of a file where they can write. Below an `allow write` line, a closed file is therefore safe from a mistake, but not from an intention. A `deny read` line for the whole directory holds in every case.

**The usual logins are named in addition.** Permissions alone have two gaps. A file such as `~/.netrc` is often written by hand, and stays open to everybody. And a user who sees that a file cannot be read may change its permissions, which opens it to commands, and to the other users of the machine. The default rules therefore name the usual places. This list does not have to be complete, because it is the second layer.

**The drive `C:` of Windows is closed as a whole.** In WSL, the files of Windows show no permissions, so the mark means nothing there. Their logins are in many places below the home directory of Windows. To close only these, llsh would have to look at everything beside them, and again for each command, because Landlock can only allow. On such a drive this is slow. Where it was measured, 10 closed paths had 119 entries beside them, and it took 93 ms, or 47 ms with 16 looks at the same time. The home directory in Linux took 3 ms, with 298 closed files and 234 entries. Even to close only `/mnt/c/Users`, llsh would have to look at everything beside it, at about half a millisecond each. A default rule therefore closes `/mnt/c`, so that llsh does not look at anything on it. Commands still see the names of the files, and a line [opens what is needed](usage.md#29-use-files-and-programs-of-windows-in-wsl). llsh then looks for this one path only.

A git repository on this drive needs no line if llsh is started in it. A place that lies in a closed directory is otherwise not opened, because an agent can change its directory between two commands, and may be in the directory of a login by mistake. A repository is different: it is made for work, and the directories in which programs keep their logins are none. A command cannot turn a closed directory into one, because it cannot write there. So a repository wins over a default rule for a directory above it. A line of the user still wins over the repository.

**Variables are not withheld.** Commands get the whole environment of the agent (C3). Whoever gives a variable to the agent usually wants programs to have it. And a missing variable is no error that a program could report: a test would say that no key is set, and nobody would know why. This is the third case that llsh is to end. A login in a variable is therefore in reach of commands. A user who does not want this keeps it out of the environment of the agent, or writes a `deny env` line.

llsh does not remember that a file was closed before its permissions changed. It would then have rules that no file shows.

### 7.3 Which programs run outside

The default rules let `ssh`, `gh`, `systemctl` with a question, and a few programs that [look at processes](#44-programs-without-a-cage) run outside the cage of the commands. `ssh` and `gh` are treated alike. Both read a login that is closed to commands. They differ in two points. Some arguments of `gh` print the login, and the rule names the others. And `ssh` also writes in its directory, because it remembers new hosts there.

If the rule file has an `allow outside` line for a program, the default ones for this program do not apply any more. So a user can name less for `gh`, or keep it in the cage with `deny outside gh`. What `gh` needs, its login, is taken over from the default, so that the user does not have to know it.

**Why the default names what is safe.** `deny outside gh pr merge ...` is short, and good against an accident. It is no protection: `gh api` can merge as well. A list of what is dangerous is never complete, because an alias or an extension of `gh` can print the login, and `gh auth --hostname github.com token` is another way to write `gh auth token`. The default rules therefore name what is safe, and everything else gets nothing in addition. A gap then means that a program lacks its login, which is noticed, and not that the login is shown, which is not.

### 7.4 What protects the rules

**Why in the home directory.** Commands cannot write there, so the rule file in `~/.config` and the program in `~/.local` are as safe as they would be in `/etc` and `/usr/local`. What can change them is the agent itself with its own tools for editing, because these are not commands. The agent asks its user before it uses them, or its settings forbid it. If a user wants to rely on root instead, llsh can be installed into `/usr/local`, and then its rules are in `/etc/llsh.conf`.

**Why a line can have no effect.** A rule is worth nothing if a command can change what it means. A path that leads through a directory that commands can write is such a case: a command could put a link to another place there. llsh ignores a line that would open something in this way, and `llsh --rules` says so. It does not start if commands could write to the rules or to llsh.

### 7.5 How a command gets to llsh

An agent that lets its user choose the shell gets llsh as its shell. Some agents accept only a program with a known name, so llsh is also there under the name `bash`.

Other agents always start `/bin/bash -c "..."` or `/bin/bash -lc "..."`. For them, llsh uses `BASH_ENV`: bash reads the file that this variable names before it executes the command. The file `bash-env` of llsh contains one step, `exec llsh -c "..."` with the same command. bash is thus replaced by llsh before the first word of the command is executed.

**Without llsh, no command may run.** If the path in its setting is wrong, Claude Code takes `/bin/bash` without a word, and commands would have all rights of the user. The settings for every agent therefore contain this value:

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)'
```

bash expands it before it reads the file. If llsh is there, it prints the name of the file, and the command goes to llsh. If llsh is missing, bash ends before it executes the command, and prints that it has not found llsh. An agent that has llsh as its shell gets this in addition, so that a wrong path does not matter.

This is for every bash that the agent starts, also for a hook that is a bash script. Such a hook runs in the cage.

bash does not always read `BASH_ENV`. The [specification](spec.md#2-command-line) has the list. Two cases depend on how the agent itself was started, and `SHLVL=1` in the settings removes them. The others depend on how the agent starts its shell: if it starts `sh`, zsh or an interactive bash, and has no setting for the shell, it cannot be connected to llsh. Its commands then run without a cage, and nothing says so. The same is true if the settings of the agent do not mention llsh at all.

## 8. What llsh does not stop

These ways stay open. How much each of them weighs, is in [section 10](#10-how-the-requirements-are-met).

| A command can | because |
|---|---|
| send what it can read to any server, and use every service on a network port | llsh does not limit the [network](#54-the-network) |
| see the names, sizes and times of the user's files, also of closed ones | Landlock does not cover this |
| change the priority and the limits of the user's processes, as with `renice`, or send them a signal in a roundabout way, such as `fcntl` with `F_SETOWN`. Change the times of a file, or the attributes that `chattr` sets | the filter does not cover this. It does little damage, or does not happen by mistake |
| read, change and delete what the user's own programs keep in `/tmp`, `/var/tmp` and `/dev/shm`, such as the sockets of tmux and `ssh-agent` | too many programs need these directories. Another user could not do it, because the kernel looks at the owner of a file there. Landlock cannot. A directory for commands only, in `TMPDIR`, would not help: many programs write `/tmp` as a fixed name |
| read a login in a file that every user can read and that no rule names, also in `~/.bashrc` or `~/.profile`, or in a file outside the hidden directories, whatever its permissions are. With a umask of 027 or 077, also in the hidden ones. The same is true for every file on another drive of Windows than `C:` | the permissions say what is private, see [the rules](#72-what-commands-cannot-read) |
| read a login in a variable of the agent, such as `GITHUB_TOKEN` | see [above](#72-what-commands-cannot-read). A `deny env` line withholds it |
| read a login in a repository or in `~/.cache`, such as `.env` or `~/.cache/huggingface/token` | commands work there, and nothing can be left out, see [Files](#32-files) |
| write something that runs outside the cage later. For example, the user runs a Makefile, or has a repository such as `~/bin`, and an agent works in it. The agent itself runs `git status`, which runs what `.git/config` names, and it reads its settings in the repository, which can contain hooks. `uvx` and `npx`, used by the user, run what is in `~/.cache` and `~/.npm` | the agent and the user work in the same files as the commands. If these files were protected, `git config`, `npm install` and similar commands would fail |
| run with all rights of the user, if the agent does not start llsh. The settings in a repository can bring this about: those of Claude Code win over the settings of the user, also for the shell. A command can write them, and so can the author of the repository | see [above](#75-how-a-command-gets-to-llsh). Only [managed settings](usage.md#claude-code) of the agent prevent it |
| get the login of `gh` or a key of `ssh` on purpose: from `gh auth git-credential`, or from a program that `gh` or `ssh` starts, such as a line in `.git/config` or `ProxyCommand`. Change files in `~/.ssh` in the same way, whose settings the user's own ssh follows | `git push` over https needs the first, and a program passes its rights on to what it starts. The login does not appear by accident. A key with a passphrase is of no use without it. If the agent must not have a right at GitHub, use a login without this right. `deny outside ssh` keeps the keys closed |
| ask a service that is open for everybody and looks at the name of the user, for example PostgreSQL for the databases of the user | the connection carries the name of the user. A `deny connect` line closes such a service |
| do what the user has opened: with Docker, reach every file of the user; with `ssh`, log in wherever a key of the user is accepted; with a program that is allowed everything, what the options of this program can do | a rule gives what it says |
| read what the user types in another terminal while it runs, and write there | the terminals belong to the same user, and programs such as tmux need to open new ones |
| send a datagram to a unix socket without `connect` | the filter does not see the address |

The tools of the agent itself, with which it reads and edits files, are not commands. The same is true for programs that it starts without a shell, such as MCP servers. llsh does not see them, and the [settings of the agent](usage.md#the-tools-of-the-agent-itself) are their only limit.

## 9. Alternatives

| Alternative | Why not |
|---|---|
| containers, virtual machines | the host is out of reach (B1) |
| namespaces that an ordinary user can make, as in bubblewrap | cause B: files of root belong to `nobody`. And unix sockets that are files stay reachable |
| a small program with the rights of root, which makes the namespaces and then gives its rights up | files of root keep their owner, and a hidden `/run` closes the services there. But it hides places and not services: a socket in the home directory, or one that appears later in `/tmp`, stays reachable. It does not limit signals either, unless it also hides the processes of the host (B1). And a program with the rights of root that reads a file of the user is a new target (P2) |
| a network namespace with a proxy that lets only named hosts through | takes `localhost` away (cause B), see [issue 5](https://github.com/h2suzuki/llsh/issues/5) |
| only the library, for permissions and signals | a program without the C library passes it by. The library explains, and the cage protects |
| a separate user account for commands | services would be closed without any work of llsh, but files that commands create outside the prepared directories could not be deleted by the user (B2) |
| labels of AppArmor or SELinux | WSL 2 and Ubuntu do not offer the same one, and a label cannot look at the arguments of a program |
| Landlock alone, without the broker for services | can judge unix sockets from Linux 7.1 on, but Ubuntu 24.04 and 26.04 have older kernels. It lets a command connect to servers in its own cage, and not to one that an earlier command has started |
| the broker beside bash | cannot read where a command connects, see [Processes](#34-processes) |
| closing all unix sockets | breaks test databases, build daemons and Python's `multiprocessing` |
| the broker as an MCP server or a daemon | needs setup in each agent (E2), and is one more thing that can be attacked (P2) |
| a directory at the head of `PATH` with stand-ins for `gh` and others, instead of the library | is passed by with `/usr/bin/gh`, and changes what `which gh` says (cause B). llsh does it only [where the library does not work](#42-how-the-request-reaches-the-broker) |
| deciding about programs in the kernel, with a filter for `exec` | the filter can refuse a program, but cannot start another one in its place |
| a line `allow directory` for a place with work | says the same as `allow read` and `allow write` together, and these are more precise |
| the directory of the agent, instead of the one of llsh, as the place where commands can write | llsh would have to know who started it. An agent that serves several projects, or adds a repository while it runs, does not stand where it works |
| naming what commands can read in the home directory, and closing the rest | a login that nobody has thought of is safe, but every tool that is installed or configured in the home directory needs a line, and fails without it (C6) |
| a changed bash | has to be maintained for each version, and does not see what other programs start |

## 10. How the requirements are met

**The design is not finished.** No gap is severe, as far as is known. Several are medium, or open. Nothing is implemented yet, so *met* means only that the design has an answer. *Open* means that the answer is not known.

The weight is an estimate of the design. *Severe*: a cause A to E is still there in daily work, or a mistake does damage that the sandbox of today prevents. *Medium*: the requirement is not reached, but this needs a special case or an intention. *Light*: an inconvenience.

| Requirement | State | Weight | Where, and what is missing |
|---|---|---|---|
| [Goal](requirements.md#2-the-goal): no damage by a mistake | partly | medium | 3.2, 3.5. Missing: what lies in `/tmp`. `rm -rf /tmp/*` also deletes what the user's own programs have there, which is seldom more than temporary files and sockets. The rest is in 8 |
| [Goal](requirements.md#2-the-goal): no third case | partly | medium | some commands neither do what they do in bash nor say why: a static PIE is refused a file, and says only "permission denied" with the path. The others are among the [differences](spec.md#7-differences-from-bash) |
| A1 only safe commands outside | met | | 3, 4, 7.3. For `gh`, see C2 |
| A2 program and arguments | partly | light | 4.1, 4.2. Missing: `/usr/bin/ssh` started with its path by a program [without the C library](spec.md#54-programs-without-the-c-library) |
| B1 the host can be examined and changed | partly | light | 3.1, 3.2. Missing: questions over the system bus, except for those of `systemctl`. `loginctl` and `nmcli` are refused |
| B2 no new trouble | partly | medium | 3.1: owners do not change. Missing: work beside the repository, such as a new worktree or a clone, needs a rule once, which the refusal names. If it is refused, `git worktree add` leaves the new branch behind. llsh creates the directories of the default rules, such as `~/go/pkg`, also for a user who has no Go. And other [differences](spec.md#7-differences-from-bash) |
| B3 no `sudo` | met | | 3.3 |
| C1 precise rules | met | | 4.3, and the [syntax](spec.md#32-arguments) |
| C2 `gh` | partly | medium | 2.2, 4.3. Missing: a command that is out for the login gets it through `gh`, see 8 |
| C3 environment | met | | 4.3 |
| C4 services | partly | medium | 5. Missing: a service that is open for everybody still sees the user, and not somebody with fewer rights. For the system bus, a default rule prevents this. For others, such as PostgreSQL, the user has to add a line. Datagrams. Both in 8 |
| C5 Docker | partly | light | 5.2. The ordinary Docker is closed. In rootless Docker, `--privileged` is not refused, but gives a container no right on the host that the user does not have |
| C6 few rules, no special treatment | partly | medium | 7. The user needs no rule. Missing: llsh itself still names things in its default rules: five download directories, the usual logins, the drive of Windows, the system bus, `ssh`, `lsof` and two similar programs, and the subcommands of `gh` and `systemctl`. It also knows how git connects worktrees. What is missing there needs one line of the user: the downloads of pnpm, bun, Maven, Gradle and others, and a new subcommand of `gh` |
| D1 explanations | partly | medium | 6. Missing: files in a [static PIE](spec.md#54-programs-without-the-c-library), and refusals that are not `EACCES`. The line also appears if the program has failed for another reason |
| E1 one file | met | | 7. All rules of the user are in one file. The defaults are in another one, which the user does not edit. `llsh --rules` shows both |
| E2 every agent, no MCP | partly | medium | 7.5. Claude Code and Codex hand their commands over. For `agy` it is not certain. The settings in a repository can switch llsh off, see 8. An agent that starts `sh` or zsh and has no setting for the shell cannot be connected |
| E3 instead of the built-in sandbox | met | | 7.5 |
| E4 the agent outside, with its own rules | partly | medium | 1, and the [settings](usage.md#the-tools-of-the-agent-itself) of the agent. Missing: llsh cannot see whether the user has set these rules up. For Codex this is a [hook](usage.md#codex-cli), and it counts more there: without the hook, or without the consent of the user to it, the file tool of Codex can change every file without asking, which its sandbox prevents today. This would be severe, so usage.md says how to check it |
| E5 other agents keep their limits | met | | 4.4 |
| P1 logins out of reach | partly | medium | 3.2, 7.2. Missing: logins in files that every user can read and that no rule names, those in a repository, in `~/.cache` or in a variable, and those of `gh` and `ssh`, see 8 |
| P2 no new way to attack | open | medium | the broker, and the library in every program, have not been examined for this |
| P3 network without a limit, sandbox of Claude Code as an addition | met | | 5.4, and the [settings](usage.md#27-keep-the-sandbox-of-claude-code-as-well) |
| L1 Ubuntu 24.04, 26.04, WSL 2 | met | | 3.1, 3.2. The kernels of 24.04 and 26.04 have everything that llsh needs, and Ubuntu sets `ptrace_scope` to 1. The kernel of WSL 2 has it as well: tried with version 6.18.58.1 as an ordinary user, on Linux files and on a Windows drive. Older versions of it have not been examined. Windows programs start only with a connection to a socket in `/run/WSL`, which a default rule closes. Other processors than x86-64 are not considered |
| L2 home directory | met | | 7 |
| L3 small and fast | open | light | 1: one program and one library in C. The time for a command is not measured. llsh looks through a part of the home directory for closed files at each call. A line for a path on a drive of Windows makes it look there as well, which [takes longer](#72-what-commands-cannot-read), and much longer for a `deny read` line. Each change of permissions, and each signal, takes a way through the broker. This counts if a command does it for many files |
| L4 independent | met | | 7 |
| L5 simple | open | medium | [Services](#5-services) make up most of the design, the broker decides about three kinds of system calls, and explains a fourth. `prctl`, the address sanitizer, `SHLVL` and programs written in Go have a treatment of their own. It is not shown that this cannot be simpler |
| L6 a complete project | open | | the documents are there, the program is not |
| R1, R2 release | open | | the [tests](spec.md#8-tests), and the lines above |

## 11. Conditions of the design

These are not requirements. The design has set them itself, and they can change if a requirement asks for it. Other choices are explained where they matter: [the broker above bash](#34-processes), [which services are open](#52-which-services-are-open), [programs without a cage](#44-programs-without-a-cage), and [what the permissions say](#72-what-commands-cannot-read).

| Condition | Reason |
|---|---|
| The protection is for an agent that makes mistakes, or that follows a bad instruction without knowing it. It makes an attack harder, but does not promise to stop one that is written for llsh | the agent shares its files, the network and the user account with its user, and this leaves the ways of [section 8](#8-what-llsh-does-not-stop) open |
| Commands write, and change permissions, only in the repository or directory in which llsh is started, in the temporary directories, where a rule or `--add-dir` names a place, and in `/dev` and `/proc` | most damage by mistake is a wrong path |
| Files, owners, processes and the network look as they do on the host | cause B |
| Outside the places where a command can write, it cannot change the owner and the extended attributes of a file either, not only its permissions | they decide who can use a file as well: an access list is an attribute. The times do not. A program that unpacks an archive sets them for each file, so llsh leaves them alone |
| A system call that llsh does not know fails with `ENOSYS`, like on an older kernel | new kernels add calls. One of them could change permissions or connect, and nobody would notice the gap |
| What one command starts, the next one can use, find and stop | agents start a server in one command, and test it in the next |
| If the cage cannot be set up, llsh starts nothing | a command would otherwise have all rights, and nobody would notice |
| A command cannot change what a rule means. This concerns the files with rules, llsh itself, and the programs and paths that a rule names | a rule that can be changed protects nothing |
| The line about a refusal appears only if a program fails, or if it could succeed with another result, and says only what is known | a wrong explanation makes the agent repeat its mistake |
| For its commands, the agent needs no instructions, no plugin and no hook. Its [own tools](usage.md#the-tools-of-the-agent-itself) are another matter: they need what this agent offers to limit them | cause E |
| llsh also takes the place of the sandbox of Codex and other agents | llsh would otherwise run inside this sandbox and inherit its problems, and two sets of rules are cause E |
| No part of llsh has the rights of root | such a part would read files of the user, and would be one more target (P2). If a part with the rights of root closes a severe gap of [section 10](#10-how-the-requirements-are-met), it falls |
