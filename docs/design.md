# Design

This document explains how llsh works and why it is built this way. The exact behaviour is in the [specification](spec.md).

## What is missing

This design does not meet all [requirements](requirements.md) yet. It has to be revised before it is implemented. Nothing in it is decided; only the requirements hold.

| Requirement | What is missing |
|---|---|
| 1 | With the configuration as shipped, `npm`, `cargo` and `go` fail at first, because their download directories are not writable until the user adds a line. |
| 1 | `lsof`, `fuser` and similar programs cannot look into processes that an earlier command has left. [Differences from bash](#differences-from-bash) lists further cases in which a command fails. Which of them fail in the sandbox of today's agents as well has not been compared. |
| 2 | Services of the system are closed as well. Programs that ask them, such as `systemctl status`, are expected to fail. Files outside the writable directories that belong to the user, such as `~/.bashrc`, cannot be changed either, although this needs no `sudo`. |
| 3, 7 | A program that is started without the library runs inside, although a rule names it: after `env -i`, from a statically linked shell, or from a Go program. So the way of starting still matters. |
| 5 | A Go program gets no explanation for a refused file, nor does a shell that goes on after it was refused one. |
| 7 | A rule cannot say that no further arguments may follow: `restart web\.service` also allows `restart web.service other.service`. `...` matches too much: `refuse gh ... auth ... token` also refuses `gh search issues auth token`. |
| 8 | A service that is allowed sees the user, not a restricted user. Services that listen on a network port are open without a rule, also on `localhost`. |
| 9 | Every command can get the login of `gh` through `gh auth git-credential`. |
| 11 | Credentials are hidden by a list, so one that is not in the list can be read. The maintainer has asked to consider an allowed part of the file system that does not contain them. |
| 11 | Codex runs in llsh with its own sandbox switched off. According to the requirements, an agent runs on the host, and a program with a sandbox of its own can be left to it. |
| [means](requirements.md#about-the-means) | Nothing limits the servers in the network that a command can reach. The maintainer has accepted this for a first stage, and there are no stages. |
| 13 | The settings for Gemini CLI, opencode and Codex CLI in [agents.md](agents.md#connecting-an-agent) have not been tried with this design. There is no example for an agent that starts Claude Code, or for `agy`. |
| 14 | Whether the broker and the library in every program are a new attack surface has not been examined. |
| 16 | WSL 2, Ubuntu 26.04 and arm64 have not been tried, nor programs that are installed as snaps, such as Firefox and Chromium on Ubuntu. Snaps need mounts and setuid programs and are expected not to start. |
| 19 | The lists of hidden files and of refused arguments grow with the tools, and `ssh` needs a rule. |
| 20 | The cost of a command, and of the check of a connection, has not been measured. |
| [means](requirements.md#about-the-means) | The broker is the parent of bash, not a process beside it. [The reason](#why-the-broker-is-above-bash) is the way in which services are closed. It falls away if they are closed in another way. |

The specification does not say yet

- how a program outside connects to a server that it has started itself. By the definition of *inside*, it cannot
- what happens to `connect` on a datagram socket, as `syslog()` and `logger` use it
- how `llsh --rules` and `llsh --explain` work inside the sandbox, where `llsh` becomes bash, and how llsh recognizes that it is there
- how the broker knows whether a `connect` came through the C library
- what happens if the kernel module `unix_diag` is not available. In the kernels of WSL 2 it is a module
- what happens to processes in the background if the broker is killed together with the command, for example at a time limit of the agent
- how a program outside can write a single file in the home directory, such as `~/.claude.json`, or how `ssh` outside updates `~/.ssh/known_hosts`
- whether a program outside can have a `write` line for a directory that contains hidden files, as `write ~/.gnupg` does

## Principles

1. **What runs outside is written down, and nothing else gets out.** The configuration names the programs that run outside and the services that commands may use. Whatever it does not name stays inside.
2. **A decision looks at what is executed, not at what was typed.** It is made from the program and its arguments at the moment of the start.
3. **A command inside has no way out. It can only ask for a program to be started outside.** What it can achieve in this way is limited by the rule for this program.
4. **The code knows no program.** Nothing in it is about git, ssh, gh or an agent. What is particular to a program is in the configuration, in one form for all.
5. **The kernel enforces.** The part of llsh that runs in the programs, the library, can be left out or tricked, and then a command can do less, not more.
6. **An explanation names what the sandbox has refused.** It appears only then.

## How a command runs

llsh consists of one program and one library. The program has four roles:

| Role | Where | Task |
|---|---|---|
| front | the process that the agent has started | waits for bash and returns its exit status |
| broker | a child of the front, not confined | starts programs outside, and answers when a command wants to connect to something |
| messenger | inside, in place of a program that is named in the configuration | hands the arguments to the broker, waits, and returns the exit status |
| keeper | a child of the broker, one for each program outside | starts the program in its sandbox and reports its exit status |

### A command inside: `make test`

1. The agent starts `llsh -c 'make test'`. llsh reads `/etc/llsh.conf` and starts the broker.
2. The broker starts a child. The child applies the sandbox to itself and becomes `/bin/bash -c 'make test'`.
3. bash starts `make`, `make` starts the compiler, and so on. All of them are in the sandbox, because the kernel passes it on to every child.
4. If a program fails because the sandbox has refused it a file, the library adds a line that names the file.
5. bash ends, and the front ends with the same status.

### A command outside: `gh pr list | head -3`

1. bash reads the line, creates a pipe, and is about to start two programs: `gh` with `pr`, `list`, and `head` with `-3`.
2. The library is loaded into bash. When a program is executed, it compares the name with those in the configuration. `head` is not there and starts as usual. For `gh`, it executes the messenger instead, with the path and the arguments of `gh`.
3. The messenger sends the broker the path, the arguments, the environment, the working directory and the descriptors 0, 1 and 2. Descriptor 1 is the pipe.
4. The broker looks up the first program with this name in the `PATH` with which llsh was started. If the command has meant another file, for example a script `./gh` in the repository, it goes on inside.
5. The broker compares the arguments with the rules for `gh`. The result is *outside*, *refused*, or *inside*.
6. For *outside*, the broker starts `gh` through a keeper, in a sandbox that is widened by what the rule lists: `gh` can read `~/.config/gh`. Its output goes directly into the pipe, and `head` reads it.
7. `gh` ends, and the messenger ends with the same status. bash cannot tell the difference.

A different way of writing changes steps 1 and 2, and nothing after them.

### A command that wants to use a service: `tmux run-shell ...`

1. `tmux` runs inside and calls `connect` for the socket of the tmux server.
2. The kernel stops the call and asks the broker.
3. The broker finds out which file is meant and who listens. The server was started by the user outside, and no line of the configuration names the socket. The answer is `EACCES`.
4. `tmux` reports the error, and the library adds a line that names the socket.

### Why the broker is above bash

```
agent ─► llsh ─► broker ─► bash ─► gh (messenger) ┄┄► broker ─► keeper ─► gh
        waits    outside   └────── inside ──────┘                outside
```

To start programs outside, the broker could just as well stand beside bash. It has to be above bash because of the services: before it can decide about a `connect`, it has to read the address from the memory of the calling process and to take its socket. Both need the permission to trace the process ([ptrace(2)](https://man7.org/linux/man-pages/man2/ptrace.2.html)), and Linux gives it only to an ancestor, if `ptrace_scope` is 1 as on Ubuntu ([Yama](https://docs.kernel.org/admin-guide/LSM/Yama.html)).

llsh and the broker are two processes because they end at different times. The agent waits for llsh, so llsh ends with bash. A server that the command has left in the background still needs an ancestor that answers its `connect`, so the broker stays.

Being the parent gives bash nothing. Landlock rules and environment go from parent to child, never back.

## Deciding when a program is started

A shell command is a tree: lists of pipelines of simple commands, in subshells, loops and functions. Its leaves are the programs that are executed. llsh decides at the leaves. This has two advantages over reading the command beforehand, as text or as a syntax tree:

- **The values are known.** `$TOOL pr list`, `gh auth $what`, `xargs gh`, an alias and a function can be judged only when they are executed.
- **The rest of the tree is covered.** Scripts, Makefiles, and programs that start other programs reach the same point.

It has one disadvantage: when `make && gh auth token` is refused, `make` has already run. The same is true for every command that fails.

The library is loaded into the programs inside. It replaces the functions of the C library that execute a program, and calls the broker for the programs that the configuration names. It has no rights of its own, and nothing depends on it: a program that does not use these functions, or that has removed the library from its environment, starts `gh` inside. `gh` then cannot read its login, and says so.

## Rules for arguments

A rule consists of the name of a program and of regular expressions, each for one whole argument:

```
outside systemctl --user (status|restart) web\.service
refuse  gh ... auth ... token
```

- Arguments are compared one by one, so a word in the text of another argument does not match. `gh issue create --title "auth token"` is not refused.
- `...` stands for any number of arguments. It is meant for options in front of the word that matters, as in `gh -R owner/repo auth token`.
- Arguments after the last expression are free.
- A `refuse` line is stronger than an `outside` line. The order of the lines does not matter.
- Arguments that match no line run inside, as everything else.

`refuse` prevents accidents, such as printing a token into the transcript of the agent, and keeps back actions that the user wants to decide on. A tool can have more ways to do the same. What a program must not be able to do at all, it must not be granted.

## Inside and outside

**Inside** is bash and everything that it starts. Before bash runs, its process applies the Landlock rules to itself. The kernel passes them on to every child, and no process can remove them again.

**Outside** is what the broker starts. The broker is the parent of bash, not its child, and has no such rules. `gh` is outside: the broker starts it, so the sandbox of bash does not apply to it, and it can read its login.

A command inside therefore cannot take a right from outside. It can only ask the broker for a program. The question is then what this program does, by itself, with the things that come from inside. Three of them matter:

| From inside | What the program outside could do with it | What llsh does |
|---|---|---|
| the arguments | what they say: `gh auth token` prints the token | it compares them with the rules |
| the environment | load a library that a command has written: `LD_PRELOAD=/tmp/own.so ssh ...` makes the loader put it into `ssh` | the broker does not hand it over. The program gets the environment with which the user has started the agent, and of the variables that a command sets only those in `pass` lines |
| the files in the repository | run a program that they name: `gh pr create` runs `git status`, and this runs the program that `core.fsmonitor` in `.git/config` names | these files cannot be withheld, because working with them is the task of `gh`. The program outside gets a second sandbox |

### The second sandbox

The sandbox of `gh` has nothing to do with the sandbox of bash. The broker sets it up for `gh` alone. It has the same rules, and in addition what the lines below `outside gh` list.

Without it, `gh` and all that it starts would have every right of the user. One line in `.git/config`, which every command can write, would then be enough to read the ssh keys and to change `~/.bashrc`, and the sandbox of bash would be worth nothing. With it, a program that is started in this way can read the login of `gh`, and nothing more than any other command.

The usual remedy is a list of dangerous options, variables and settings for each tool, which is never complete. llsh needs no such list.

### What makes a rule narrow

- The program is the one that the user means. It is looked up in the `PATH` with which llsh was started, and it must not lie in a directory that commands can write.
- Other commands cannot connect to a server that it starts, or look into its memory.
- If a command line sets a variable that is not handed over, as in `FOO=1 gh pr list`, llsh says so.

The rest depends on the program. `systemctl` does what its arguments say, so a rule for it grants only this, but also everything that further arguments add. `gh`, `git`, `docker` and agents run what the repository or the arguments name, so everything below their rule is within reach of a command that is after it.

## Services

The rules for programs close one way out. There is a second one: a command can ask a program that is already running outside.

Suppose that the user works in tmux, and a command runs

```sh
tmux run-shell 'cat ~/.ssh/id_ed25519 > /tmp/key'
```

1. `tmux` starts inside, like every program without a rule. It sends the text through a unix socket to the tmux server.
2. The user has started this server in a terminal, so it is outside.
3. The server starts `cat`. This `cat` is a child of the server and not of bash. The sandbox does not apply to it, and it reads the key.

No right was taken from outside, and no program was started there by the broker. The server did what it is made for. Docker, which can mount any directory of the user, and `systemd --user` work in the same way. As long as commands can talk to them, the list of what runs outside is not complete.

A rule for `tmux` would not help, because every program can open the socket; a few lines of Python are enough. What has to be judged is the connection:

- **Landlock** can do this from Linux 7.1 on, which is newer than the kernels of Ubuntu 24.04, 26.04 and WSL 2.
- **Closing all unix sockets** would also close those between programs inside, such as test databases, build daemons and the `multiprocessing` module of Python.
- **A seccomp filter alone** sees that a process calls `connect`, but not where to: the address is in the memory of the process.

llsh therefore uses a filter that stops every `connect` and hands it to the broker. The broker copies the address, decides, and makes the connection itself with the socket of the program. Because it uses its own copy, a program cannot change the address after the decision.

A connection is allowed if

- it goes to the network,
- a `connect` line names the socket, or
- the server runs inside, even if an earlier command has started it. Test databases, build daemons and the like work without configuration.

## Hiding files

Landlock knows only permissions: what no rule allows is refused. A rule covers a directory and everything below, and nothing below can be excluded again.

llsh therefore walks from `/` towards each hidden path. A directory that has nothing hidden below gets one rule. A directory on the way to a hidden path gets no rule for its files; instead, each of its entries gets one. This concerns only `/`, `/home`, the home directory, `~/.config` and a few more.

Two consequences:

- A hidden path cannot lie below a writable directory. llsh refuses such a configuration.
- In the directories on the way to a hidden path, a process can read only the entries that existed when its shell was started. If you replace `~/.gitconfig` while a server is running, the server cannot read the new file. The next command can.

A file system can be mounted in two places, as WSL is expected to do with `/mnt/wslg/distro`. llsh looks up all mounts and hides the path under each name.

## Explaining refusals

Landlock refuses with `EACCES`, the same error as for ordinary permissions. The reason has to come from somewhere else.

The library wraps the functions of the C library that open, create, rename and delete files, and `connect`. If one fails with `EACCES`, the library asks the kernel whether ordinary permissions would have allowed the access. If so, the sandbox has refused it, and the library remembers the path. If the program then ends with an error, it writes one line to standard error. If the program can do without the file, nothing is written.

A program that calls the kernel without the C library, such as a Go program, is confined in the same way, but gets no explanation for files. For a refused connection it gets one from the broker, which has decided it.

The line says what the sandbox has refused, not that this was the reason for the failure: a program can go on without a file and fail because of something else.

## Credentials

Credentials stay in files that only the programs outside can read. Everything else asks these programs: `git push` runs inside, and starts `ssh` or asks `gh auth git-credential` for the login. Therefore git needs no rule, and no command needs a token of its own.

This keeps credentials out of the ordinary work of an agent: it does not come across them, and a program that searches the home directory for them does not find them. It does not stop a command that asks for them on purpose, as `gh auth git-credential` shows. An ssh agent goes further, because it never gives the key away.

## What the sandbox does not stop

| A command can | Why it stays open |
|---|---|
| get what is shown to a program outside, if this program gives it away or starts other programs: `gh auth git-credential`, `ssh -o ProxyCommand=...`, a git hook or a line in `.git/config` | such a program passes its rights on. Show each program only what it needs, and use credentials with few rights |
| do whatever an allowed service does for it. Docker mounts every file of the user | a service does not know the sandbox. Members of the group `docker` are root on the machine in effect; use rootless Docker |
| write something that runs without llsh later: a Makefile, a git hook, the settings of an agent, such as hooks in `.claude/settings.json`, a tool in `~/.cache` or `~/.cargo/bin` | a workplace consists of files that somebody runs. Protecting two or three of them breaks git, and leaves the others |
| send what it can read, and use services that listen on a network port, also on `localhost` | the network is not filtered |
| send datagrams to a unix socket with `sendto` | only `connect` is checked |
| change permissions and times of the user's files everywhere, and see their names and sizes | Landlock does not cover `chmod`, `utime` and `stat` |
| send signals to processes of the user | stopping a server that an earlier command has started needs this |
| read a credential that is not in the configuration | a list can only name what is known. Look through it once |

## Differences from bash

| Difference | Reason |
|---|---|
| `lsof`, `fuser`, `ss -p`, `gdb -p` and `strace -p` cannot look into processes of other commands | Landlock allows this only for processes in the same or an inner sandbox. The same rule keeps a command from reading hidden files through a process outside |
| programs that build a sandbox from mounts do not start, such as bubblewrap, Podman and Flatpak | Landlock forbids mounting |
| programs get no additional rights from the setuid and setgid bits: `sudo`, `su`, `crontab` | `no_new_privs` is set for the broker and everything that it starts, inside and outside |
| a hard link to a file outside the writable directories fails with `Invalid cross-device link` | Landlock reports it in this way |
| `test -w` says that a file can be written although it cannot | Landlock does not take part in `access` |
| `io_uring` is not available, and 32-bit programs cannot connect | both would go around the check of connections |
| a server sees the broker as the process that has connected | the broker makes the connection |
| a program that installs a seccomp filter with a listener of its own fails with `Device or resource busy` | the kernel allows one listener, and llsh has it |
| a program that has made itself unreadable for others (`PR_SET_DUMPABLE`) cannot connect | the broker cannot read the address |
| the broker remains while processes of the command run in the background | they may start programs or connect later |
| on WSL, Windows programs are expected not to start, such as `clip.exe` or `code` | they are started by a service outside. A `connect` line for `/run/WSL` opens it, and then a command can do everything that a Windows program of the user can |
| `LD_PRELOAD`, `LLSH`, `LLSH_PROGRAMS` and `ASAN_OPTIONS` are set | the library needs the first three. A program that is built with GCC's AddressSanitizer does not start behind a preloaded library unless `ASAN_OPTIONS` contains `verify_asan_link_order=0`. If a build sets this variable itself, add the option there, or `unset LD_PRELOAD`, which switches explanations and programs outside off |

## Alternatives

| Alternative | Why not |
|---|---|
| comparing the text of a command | the result depends on the spelling |
| reading the syntax tree before the command runs | does not know the values, and does not see scripts and programs that start other programs |
| a changed bash | must be maintained for every version of bash, and sees only what bash itself starts |
| no sandbox for programs outside | see [above](#the-second-sandbox) |
| namespaces instead of Landlock, as in bubblewrap | in a user namespace, files of root belong to `nobody`. ssh then rejects its own configuration, and an agent draws wrong conclusions |
