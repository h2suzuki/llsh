# Specification

> This belongs to a design that is not finished. See [what is missing](design.md#what-is-missing).

This document defines the behaviour of llsh. The [design](design.md) gives the reasons.

## Files

| Path | Content |
|---|---|
| `PREFIX/bin/llsh` | the program |
| `PREFIX/lib/llsh/bin/bash` | a link to it, for agents that insist on the name |
| `PREFIX/lib/llsh/llsh.so` | the library |
| `PREFIX/share/man/man1/llsh.1` | the manual page |
| `/etc/llsh.conf` | the configuration, at first [`llsh.conf`](../llsh.conf) from this repository |

`PREFIX` is `/usr/local` if it is not given. All files belong to root and only root can write them. `make install` leaves an existing configuration as it is.

The program and the library are written in C. They use the C library and nothing else, and need no rights that the user does not have.

## Command line

| Call | Effect |
|---|---|
| `llsh [arguments of bash]` | runs `/bin/bash` with these arguments, unchanged, in the sandbox |
| `llsh --rules` | prints the rules in the form of the configuration and exits: writable directories, hidden paths that exist, and sockets, each as real path; hidden variables; and the rules for programs |
| `llsh --explain PROGRAM [ARGUMENT...]` | prints `inside`, `outside` or `refused` for a program with these arguments, with the line of the configuration that decides, and exits. The program is not started |
| `llsh --outside PATH ARGV...` | the messenger. For the library only |

The last three count only as the first argument. `--rules` counts only if it is the only one.

Inside its own sandbox, `llsh` becomes `/bin/bash` with the same arguments. The sandbox that is already there stays in force.

## Configuration

`/etc/llsh.conf` is read each time. A `#` at the beginning of a line or after white space begins a comment. Every other line that is not empty is one of these:

| Line | Meaning |
|---|---|
| `write DIRECTORY` | commands can do everything below this directory. It is created, with its parents, if it does not exist |
| `hide PATH` | commands cannot read this file, or the files below this directory. The path can be a pattern as in `glob(7)`. It does not have to exist |
| `hide $NAME` | commands do not get this environment variable. The name can be a pattern |
| `connect SOCKET` | commands can connect to this unix socket, or to those below this directory |
| `outside PROGRAM [EXPRESSION...]` | a program with matching arguments runs outside |
| `refuse PROGRAM [EXPRESSION...]` | a program with matching arguments is not started |

Lines that begin with white space belong to the `outside` line above them, and say what the program gets in addition:

| Line | Meaning |
|---|---|
| `show PATH` | it can read this path although it is hidden |
| `show $NAME` | it gets this variable although it is hidden, with the value that llsh was started with |
| `write DIRECTORY` | it can do everything below this directory, even if it is hidden |
| `connect SOCKET` | it can connect to this socket |
| `pass NAME` | it gets this variable with the value that the command has set. The name can be a pattern |

**Paths** begin with `/` or `~/`, and extend to the end of the line without white space at the end. `~` stands for `$HOME`, or for the home directory of the account if `HOME` is not set. If a path leads through symbolic links, the rule applies to the real path. A socket can also begin with `$NAME`, which stands for the value of this variable when llsh was started; if it is not set, the line has no effect. `@NAME` is a socket in the abstract namespace.

A writable directory can lie below a hidden one. It can then be read.

**Programs** are names without `/`.

**Expressions** are separated by white space. Each is an extended regular expression as in `regex(7)` that has to match a whole argument. The first is compared with the first argument after the name of the program, and each further one with the next argument. In front of an expression, `...` stands for any number of arguments. Arguments after the last expression are not compared.

llsh prints `llsh: ` with the reason, and for a line of the configuration its number, starts nothing and exits with 126 if

- the configuration cannot be read, or contains another kind of line or an invalid expression
- a writable path is not a directory or contains a colon
- a hidden path lies below a writable directory, for commands inside or for one of the programs outside
- the kernel has no Landlock, or an ABI before version 3, or no seccomp notification
- `/proc/sys/kernel/yama/ptrace_scope` is 2 or 3, so that the broker could not read addresses
- any other step before the start of bash fails

There is no mode in which commands run without the sandbox.

## Sandbox

The sandbox consists of a Landlock rule set, a seccomp filter and `no_new_privs`.

### Rule set

The rule set handles the file system rights from `EXECUTE` to `TRUNCATE`, and nothing else: no `IOCTL_DEV`, no sockets, no network, no scopes. In the following, *read* means `EXECUTE`, `READ_FILE` and `READ_DIR`, *write* means `WRITE_FILE` and `TRUNCATE`, and *all* means every handled right.

1. **Hidden paths** are the path of each `hide` line as it is written, all existing paths that match it, and their real paths. For each of them, `/proc/self/mountinfo` is searched for other mounts of the same file system that contain it; the path is hidden under these names, too.
2. **Reading.** Beginning with `/`:
   - a hidden path gets no rule
   - a path with no hidden path below gets *read*
   - a directory with a hidden path below gets `READ_DIR`, and each of its entries is treated in the same way. Symbolic links are left out
3. **Writing.** Each writable directory gets *all*.
4. **Always.** `/dev` and `/proc` get *read* and *write*, `/dev/shm` gets *all*.

For a file, the rights that apply only to directories are left out. An entry that has disappeared in the meantime is skipped, and so is a directory that the user cannot list.

The names in a hidden directory can be listed. The contents of its files cannot be read.

For a program outside, the rule set is built in the same way. The paths of its `show` and `write` lines, and everything below them, are taken off the list of hidden paths, and its `write` lines are added to the writable directories.

### Filter

| System call | Result |
|---|---|
| `connect` | the broker answers |
| `io_uring_setup` | `ENOSYS` |
| `connect` and `socketcall` of the 32-bit interface, and every call of the x32 interface | `ENOSYS` |
| everything else | allowed |

The filter is installed with `SECCOMP_FILTER_FLAG_NEW_LISTENER` and `SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV`.

## Processes

1. llsh reads the configuration and sets `no_new_privs`. It starts the broker as a child, waits until bash has ended, and ends with its exit status, or by the same signal. It ignores `SIGINT` and `SIGQUIT` while it waits.
2. The broker becomes the subreaper of its descendants. It starts a child, then replaces its descriptors 0, 1 and 2 by `/dev/null` and closes all others that it has inherited, so that nobody waits for the end of a pipe that only the broker holds.
3. The child removes the hidden variables from the environment, sets the variables below, applies the sandbox, hands the descriptor of the filter to the broker, and executes `/bin/bash`. `argv[0]` is `/bin/bash`, or `-bash` if llsh was called with a name that begins with `-`.
4. When bash ends, the broker reports the status to the front. It goes on as long as it has descendants, and then ends.
5. If the front disappears before bash has ended, the broker sends bash `SIGTERM`.

| Variable | Value |
|---|---|
| `LLSH` | the writable directories, separated by colons |
| `LLSH_PROGRAMS` | the names in `outside` and `refuse` lines, each between colons |
| `LD_PRELOAD` | the library, in front of an existing value and only once |
| `ASAN_OPTIONS` | `verify_asan_link_order=0`, if it is not set |

Everything else is passed on as it is: descriptors, working directory, umask, resource limits, signal settings, process group and terminal. No descriptor of llsh stays open in bash.

## Connections

For each `connect`, the broker

1. takes the socket of the caller with `pidfd_getfd` and copies the address with `process_vm_readv`; if this is not possible, the answer is `EACCES`. Before Linux 6.9, which has no descriptors for threads, it takes the socket from the process of the calling thread
2. for an address of the family `AF_UNIX`, finds the socket. A path is resolved from the root or working directory of the caller, and pinned with a descriptor
3. allows the connection if one of these is true:
   - the family is not `AF_UNIX`
   - a `connect` line of the sandbox of the caller names the socket, or a directory above it
   - the server runs *inside*: every process that holds the listening socket does. The socket is found through `sock_diag` (kernel module `unix_diag`), and the processes through `/proc/<number>/fd`
4. connects the socket of the caller, with its own copy of the address and with the pinned file, and returns the result; or returns `EACCES`

The answer to one caller does not wait for the connection of another.

A process runs *inside* if it descends from a broker, and its nearest ancestor that belongs to llsh is this broker and not a keeper (see below). Broker and keeper are recognized by their program file and their process name, `llsh-broker` and `llsh-keeper`. If a process cannot be examined, it does not count as inside.

If a connection to a unix socket is refused and the call did not come from the C library, the broker writes the line for *connect* from [Explanations](#explanations) to descriptor 2 of the caller, once for each process and socket.

## Programs outside

**Handing over.** The library replaces `execve`, `execv`, `execvp`, `execvpe`, `execl`, `execlp`, `execle`, `posix_spawn` and `posix_spawnp`. If the last part of the path is in `LLSH_PROGRAMS` and the file can be executed, it executes `llsh --outside PATH ARGV...` in its place, with the same environment.

**Request.** The messenger makes a pair of connected sockets, and calls `connect` for one of them with the abstract address `llsh`. The broker recognizes this address and keeps the socket. Through the other one, the messenger sends the path, the arguments, the environment, the descriptors 0, 1 and 2, and a descriptor of its working directory.

**Decision.** The name is the last part of the path.

1. If the path does not lead to the same file as the first program of this name in the `PATH` with which llsh was started, no rule applies.
2. If a `refuse` line matches, the messenger writes `llsh: refused: NAME ARGUMENTS. /etc/llsh.conf:LINE does not allow this; ask the user to do it.` to standard error and exits with 126. `ARGUMENTS` are those that the expressions have matched.
3. If an `outside` line matches, the program runs outside. If several lines match, the first counts. If the file lies below a directory that commands can write, it is refused as in 2, with this reason.
4. In all other cases, the messenger executes the path itself, in the sandbox in which it is.

**Environment.** A program outside gets the environment with which llsh was started, without the hidden variables that its rule does not show, and with

- the variables of the messenger whose name matches a `pass` line
- `PWD`, set to the working directory
- the variables in the table under [Processes](#processes)

If a variable of the messenger is left out, and its name followed by `=` occurs in the arguments with which bash was started, the messenger writes `llsh: NAME runs outside and does not get VARIABLES from this command.` to standard error. This does not apply to `PATH`, `PWD`, `OLDPWD`, `SHLVL` and `_`.

**Start.** The broker starts a *keeper* in the process group of the messenger. The keeper becomes the subreaper of its descendants and starts a child with the arguments, the descriptors 0, 1 and 2 and the working directory of the messenger. It ignores the signals that the messenger ignores, and no others. The child applies its own sandbox and executes the program. The keeper replaces its own descriptors 0, 1 and 2 by `/dev/null`, closes all others except the connection to the messenger, and stays as long as it has descendants.

What a program outside starts stays in its sandbox. If it starts a program that is named in the configuration, the broker decides again.

**End.** The keeper reports the status of the program, and the messenger exits with it, or by the same signal. If the messenger disappears first, the program gets `SIGTERM`.

## Explanations

The library is loaded into every program that is dynamically linked with the C library.

**What it remembers.** It wraps the functions in the table. If one of them fails with `EACCES`, and `faccessat` says that the ordinary permissions of the user allow the access, the library remembers the absolute path.

| Kind | Functions | Permission to check |
|---|---|---|
| read | `open`, `openat`, `fopen` for reading only, `opendir` | reading the file |
| write | `open`, `openat`, `creat`, `fopen` for writing or creating, `truncate` | writing the file; if it does not exist, writing its directory |
| write | `mkdir`, `rmdir`, `unlink`, `rename`, `link`, `symlink`, `mkstemp`, `mkdtemp`, `bind` for a socket in the file system | writing the directory that contains the path |
| connect | `connect` for a socket in the file system | writing the socket |
| process | `readlink` in `/proc/<number>/fd`, and every *read* below `/proc/<number>` | reading the file; for `readlink`, the directory |

The variants of these functions are included: those with `at` and `64` in the name, those for fortified programs, and `mkostemp`. For `rename` and `link`, each of the two paths is remembered unless it lies below a directory in `LLSH`. The library remembers the first three different paths of a process.

**When it speaks.** When the process that was refused ends with a status other than 0, by `exit`, `_exit` or return from `main`, the library writes to descriptor 2 at most one line of each kind:

| Kind | Line |
|---|---|
| read | `llsh: refused: read PATHS. The user has hidden this, or it was replaced after this shell was started.` |
| write | `llsh: refused: write PATHS. Commands can write only below DIRECTORIES; ask the user if something else has to change.` |
| connect | `llsh: refused: connect to PATHS. This service runs outside; ask the user if you need it.` |
| process | `llsh: refused: look into other processes. A command can inspect only those that it has started itself; find others with ps or pgrep, and stop them with kill.` |
| root | `llsh: refused: root rights. This program is installed to run as root, and no command can do that here; ask the user to run it.` |

`PATHS` are separated by a comma and a space, `DIRECTORIES` are the entries of `LLSH`, separated by spaces. Control characters are written as `?`. The last line is for a program whose file belongs to root and has the setuid bit, if the user is not root: the kernel has refused it these rights when it was started.

For all kinds except *root* it speaks before the functions that the program itself has registered with `atexit` at its start, because some of them close descriptor 2. Nothing is written if descriptor 2 is no longer the file that it was at the start of the program.

A child that was created with `fork` starts with nothing remembered. A child that shares the memory of its parent, as with `vfork` and `posix_spawn`, changes nothing in this memory and writes nothing. What a process was refused before it executes another program is forgotten.

**What it must not do.** Results, `errno` and exit status stay as they are. The library opens no descriptor, and can be used from every thread and after `fork` and `vfork`.

## Tests

`make check` runs the tests as an ordinary user and without network.

- **Same as bash.** Commands run with bash and with llsh in identical directories give the same output, exit status and files. They cover the ways to call bash (`-c`, `-lc`, `-s`, script, interactive), signals to the front and to the process group, background processes, pipes whose reader ends first, git with worktrees and a remote over ssh with an ssh agent, signing, a package manager with a local registry, a server in one command and a client in the next, and programs built with the sanitizers of GCC and Clang.
- **Ways of writing.** One program with the same arguments is started in every form that bash has: with pipes, redirections, subshells, `$(...)`, lists, loops, variables, quotes, functions, `eval`, `exec`, in the background, from a script; through `env`, `xargs`, `timeout`, `find -exec`, `make`; from Python and Node; by its absolute path. The decision, the output and the status are the same for all.
- **Rules.** Arguments and rules with the expected decision, including `...` at each position, empty arguments, a `refuse` line before and after an `outside` line, and another program of the same name.
- **Environment.** Variables that a command sets reach a program outside only through `pass`: in front of the command, exported, in a script. `LD_PRELOAD`, `LD_LIBRARY_PATH` and `PATH` have no effect on a program outside without it.
- **Places.** Every combination of place, operation, program and sandbox. Places: writable, readable, hidden file, hidden directory, a second mount, `/proc/<number>/root` of a process outside, a path through a symbolic link. Operations: read, list, create, overwrite, append, truncate, rename in and out, link, delete. Programs: bash, coreutils, Python, a static program. Sandboxes: inside, and outside with `show` and `write`. The expected result follows from place, operation and sandbox alone.
- **What a program outside starts.** A git hook and `core.fsmonitor` that a command has set reach what the rule lists, and nothing else.
- **Connections.** Sockets of a server of the user, of a program outside, inside, and in an earlier command; with absolute, relative and long paths, symbolic links, and abstract names; an address that a second thread changes during the call; blocking and non-blocking; `io_uring`.
- **Explanations.** A dynamically linked program that is refused and fails gives the line of the table. A program that succeeds, or that bash would refuse as well, gives none.
- **Configuration.** Each error above gives its message and status 126, and nothing runs.
- **Agents.** Each agent in the table of [agents.md](agents.md#connecting-an-agent) runs one command with a local substitute for its model. These tests are separate, because they need the agents.

They must pass on Ubuntu 24.04 and 26.04, and on WSL 2, with `ptrace_scope` 1.
