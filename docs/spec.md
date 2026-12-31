# Specification

The specification of llsh has three parts. [llsh(1)](../man/llsh.1.pod) specifies the command line. [llsh.conf(5)](../man/llsh.conf.5.pod) specifies the rules and what applies without them. This document specifies everything else: what exactly happens to a process in the cage and to a program outside it, and what llsh prints. The implementation and its tests must conform to all three. The [design](design.md) gives the reasons and describes the internal parts.

This document uses the [terms of llsh(1)](../man/llsh.1.pod#terms) and of llsh.conf(5), and three more:

- The *user* is the person under whose account the agent and llsh run.
- The *broker* is a process of llsh outside the cage, one per invocation. It starts each program that runs outside the cage.
- The *library* is the installed file `llsh.so`. [Section 2.4](#24-programs-that-bypass-the-c-library) says which programs load it.

The program and the library are written in C and depend only on the C library. `make install` installs the files that [llsh(1)](../man/llsh.1.pod#files) lists.

1. [What commands can do](#1-what-commands-can-do)
2. [Programs outside the cage](#2-programs-outside-the-cage)
3. [Messages](#3-messages)
4. [Differences from bash](#4-differences-from-bash)
5. [Tests](#5-tests)

## 1. What commands can do

This section specifies what the cage allows a command, and how an operation that it denies fails. [Section 2](#2-programs-outside-the-cage) specifies what is different for a program outside the cage.

### 1.1 Files

What a command can do with a file depends on the location of the file. llsh.conf(5) defines which directories are writable: the [start directory](../man/llsh.conf.5.pod#start-directory), the [temporary directories](../man/llsh.conf.5.pod#temporary-directories) and the directories of `allow write` rules, with the exceptions under [protected paths](../man/llsh.conf.5.pod#protected-paths). It also defines which paths are [unreadable](../man/llsh.conf.5.pod#private-files).

| Location | A command can |
|---|---|
| below a writable directory, including a directory of `--add-dir` | create, change, rename and delete files and directories. It can read everything in this location as well. Below the directory of an `allow write` rule, unreadable paths are an exception, and so are the new entries described at the end of this section |
| a single file in an `allow write` rule | change its content only |
| an unreadable path outside these locations | list directories and see names, sizes, times and owners, but not read or execute files |
| `/dev`, `/proc` | read and write as the user can, except as [Inspection](#14-processes) restricts |
| everywhere else | read and execute as the user can |

Ordinary file permissions remain in effect.

**Finding the repository.** To find the Git repository of the start directory, llsh searches upward from its working directory for the first directory that contains `.git` and is not a submodule. If this directory is a worktree, the Git directory of the repository is the directory that contains the `worktrees/NAME` to which the file `.git` refers. llsh finds the repository of an `--add-dir` directory in the same way.

**What llsh writes.** llsh itself writes in two places only: it maintains the directory `~/.local/state/llsh/outside` for [programs that bypass the C library](#24-programs-that-bypass-the-c-library), and it creates the missing directory of an `allow write DIRECTORY/` rule.

**Permissions, owner and extended attributes.** A command can change the permissions, the owner and the extended attributes of a file only where it can write: below a writable directory, on that directory itself, on a single file in an `allow write` rule, and in `/dev` and `/proc`. This restriction covers `chmod`, `chown`, `setxattr`, `removexattr` and the related system calls, such as `fchmodat` and `lsetxattr`. It does not apply to a file that has no name, such as a pipe. llsh does not restrict changes of file times.

**Errors.** The table gives the results of operations on a file that is in none of the writable locations above, and of operations in its directory.

| Operation | On an unreadable file | On any other file |
|---|---|---|
| read, execute | `EACCES` | allowed |
| overwrite, append, truncate | `EACCES` | `EACCES` |
| delete, rename, move to a writable directory, replace with another file | `EACCES` | `EACCES` |
| create a file, a directory or a link in the same directory | `EACCES` | `EACCES` |
| create a hard link to it in a writable directory | `EXDEV` | `EXDEV` |
| change permissions, owner or extended attributes | `EACCES` | `EACCES` |
| list the directory, `stat` | allowed | allowed |
| `access`, as in `test -r` or `test -w` | reports no access | reports no write access |

llsh never causes `EROFS` ("Read-only file system"), because it mounts nothing. An `EROFS` error therefore comes from a file system that is itself read-only, or from the sandbox of an agent that is based on mounts.

**Several mount points.** If a file system is mounted in two places, a path on it that is unreadable below one mount point is unreadable below the other too.

**Unreadable files in a writable directory.** Below the directory of an `allow write` rule, a file can be [unreadable because it is private](../man/llsh.conf.5.pod#private-files), even if a command of an earlier invocation created it. A command can overwrite and delete an unreadable file below such a directory, and rename it within that directory. It cannot move or link the file to a location where commands could read it.

**New entries beside unreadable paths.** If an entry is created or replaced directly in a directory that is above an unreadable path, at any level, the commands of every invocation that started before the change cannot read the new entry. An invocation that starts afterwards treats the new entry like any other. Examples of such directories are `/home` and the home directory. What is created further below, in a readable entry, is not affected.

### 1.2 Environment

A command receives the environment of the agent, except for the variables that `deny env` rules withhold and for `BASH_ENV`, which llsh removes in the case that [llsh(1)](../man/llsh.1.pod#use-by-an-agent) names. llsh sets these variables:

| Variable | Value |
|---|---|
| `LD_PRELOAD` | the library |
| `LLSH` | the names of the named programs and of the withheld variables, for the library |
| `ASAN_OPTIONS` | its previous value plus `verify_asan_link_order=0`. Without this option, programs built with the GCC address sanitizer do not start when another library is preloaded |
| `HISTFILE` | `/dev/null`, so that an interactive bash does not try to write its history |

The library sets `LD_PRELOAD`, `LLSH` and `ASAN_OPTIONS` again in the environment of every program that a command starts, even if the command has removed them. Only a [program that bypasses the C library](#24-programs-that-bypass-the-c-library) can start a program without these three variables.

llsh passes everything else to bash unchanged: the bash arguments, file descriptors, working directory, umask, resource limits, signal dispositions, process group and terminal.

### 1.3 Services and network

[llsh.conf(5)](../man/llsh.conf.5.pod#unix-sockets) says to which Unix sockets a command can connect. llsh applies these definitions when it decides:

- A server runs as another user if another user created its socket.
- A command started a server if a command of this or any other invocation of the same user holds the listening socket. A program that runs outside the cage, and the processes that it starts, are not commands, so a server that one of them started does not count.
- If the socket of an `allow connect` rule is in a directory that commands can write to, llsh compares the rule with the path at which the server bound the socket. The rule does not apply to a socket that was moved to a path that it names, or that a link at such a path leads to.

If a command cannot connect to a socket, `connect` fails with `ECONNREFUSED` if no process listens on the socket, as in bash, and with `EACCES` in every other case. This includes a listening server whose identity the kernel does not report, such as one in another network namespace.

llsh makes an allowed connection to a Unix socket in place of the command. A server that asks the kernel which process is at the other end is told that it is a process with the name `llsh-broker`.

The network is the network of the host. llsh does not block any host or port.

### 1.4 Processes

**Background processes.** Processes that a command left running in the background keep running when llsh [exits](../man/llsh.1.pod#exit-status).

**llsh in a cage.** If a command starts llsh, or a process in the [cage of a program](#22-permissions) does, the new bash runs in the cage of that process.

**Signals.** A command can see all processes. It can send signals to commands, to programs that run outside the cage, and to the processes that these programs start, in this or any other invocation of the same user.

- A signal to any other process, including the processes of llsh outside the cage, fails with `EPERM`.
- A signal to a process group, or to all processes, is delivered only to the processes among them that the command can signal.
- Signal 0, which only tests whether a process exists, is not restricted.
- llsh does not restrict signals that are sent from inside a PID namespace that a command created.
- These restrictions cover the system calls `kill`, `tkill`, `tgkill`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo` and `pidfd_send_signal`.

**Inspection.** A command can inspect the memory and the open files of another process only if that process is a command of the same invocation. In particular, it cannot inspect a program that runs outside the cage.

**Termination.**

- If llsh is killed, bash receives `SIGTERM`.
- If the agent kills the process group of llsh, the broker survives, and processes that have left this group keep running.
- The broker exits when the last of its descendants has exited. If it is killed, the calls with which commands that are still running connect to sockets, change permissions or send signals fail with `ENOSYS`.

**Privileges.** No command gains more privileges than the user has, not even through a setuid program.

**System calls.** For a command, these system calls behave differently than without llsh:

- These fail with `ENOSYS`: `io_uring_setup`; in the 32-bit interface, `connect` and the calls that change permissions, owner or extended attributes; every call of the x32 interface; and every call with a number above the highest system call number that llsh knows.
- Mounting a file system fails with `EPERM`.
- `ioctl` with `TIOCSTI` or `TIOCLINUX` fails with `EPERM`.
- `prctl(PR_SET_DUMPABLE, 0)` reports success and does nothing.

## 2. Programs outside the cage

This section specifies to which programs the rules for programs apply, what a program outside the cage can do, and how it starts and exits.

### 2.1 Which programs match

[llsh.conf(5)](../man/llsh.conf.5.pod#rules-for-programs) says which file a name in such a rule stands for. The rule applies to this file, even if a program starts it by its path (except as [section 2.4](#24-programs-that-bypass-the-c-library) says), and to no other file with the same name. A rule for a path applies to that file.

If the rules do not let a named program run outside the cage with the given arguments, it runs like a program that no rule names, in the cage of the process that starts it.

### 2.2 Permissions

A program that runs outside the cage runs in a cage of its own, unless one of the [indented rules](../man/llsh.conf.5.pod#indented-rules) that apply to it, from its group or from the default rules, is `allow everything`. This document calls that cage the *cage of the program*. In this cage, a process can do what [section 1](#1-what-commands-can-do) allows a command, and in addition what the indented rules for the program allow. It can also connect to the servers that the program or its descendants started. Every descendant of the program runs in the same cage, with one exception: if a process in this cage starts a named program, and the rules let that program run outside the cage with the given arguments, that program runs in a cage of its own. For example, `gh` starts `git` in the cage of `gh`, and this `git` starts `ssh` in the cage of `ssh`.

The program receives the environment of the agent with the exceptions that [section 1.2](#12-environment) gives for a command, and in addition the variables that the indented `allow env` rules for it name, with the values that [llsh.conf(5)](../man/llsh.conf.5.pod#indented-rules) specifies. llsh removes the directories that commands can write to from the `PATH` of the program, and reports what it denies in this cage as it does for a command.

With `allow everything`, the program runs [without a cage](../man/llsh.1.pod#without-a-cage), and llsh reports no denials for it. The processes that it starts run without a cage too. llsh.conf(5) specifies the environment of the program. llsh removes only `BASH_ENV` from it, in the case that [llsh(1)](../man/llsh.1.pod#use-by-an-agent) names. If such a program or one of its descendants starts llsh, this start is a new [invocation](../man/llsh.1.pod#invocation).

### 2.3 Starting and exiting

A program that runs outside the cage starts with the open file descriptors, the working directory, the umask, the resource limits and the terminal of the process that started it. It also starts in the process group of that process, or in a new session if that process is in a different session than the agent.

In the cage of the process that started the program, a process of llsh stands in for the program. It has the process ID that the program would have had there, and it ends with the exit status or the signal of the program. A command can send signals to this process. If a signal terminates it, the program receives `SIGTERM`.

### 2.4 Programs that bypass the C library

A program that is dynamically linked with the C library loads `llsh.so`, both in the cage and in the cage of a program. Shells, coreutils, Git, make, Python and Node are such programs. A *program that bypasses the C library* is a program of one of these two kinds:

- A statically linked program does not load `llsh.so`. This includes a statically linked, position-independent executable (*static PIE*), as some Rust programs are.
- A program written in Go does not use the C library for file access or for starting programs, however it is linked.

llsh recognizes such a program from its program file and confines it like any other program, with these differences:

- **Starting a named program by name.** If such a program starts a named program by its name, the rule applies as it does for any other program: when `git-lfs` starts `ssh`, `ssh` can read the keys in `~/.ssh`. For this purpose, llsh puts the directory `~/.local/state/llsh/outside` at the start of the `PATH` of every program that bypasses the C library, including one that runs outside the cage, such as `gh`, and removes it from the `PATH` of every other program, including one that such a program starts. llsh maintains this directory, which contains one link for each program name that an `allow outside` rule names. Which file a name stands for is decided without this directory, as in [section 2.1](#21-which-programs-match).
- **Starting a named program by path.** If such a program starts a named program by its path, the rule does not apply, and llsh prints no message that says so. `ssh`, started as `/usr/bin/ssh`, then runs like a program that no rule names and cannot read the keys in `~/.ssh`.
- **Messages about files.** llsh reports the file operations that it denies to such a program as it does for any other program, except a static PIE.
- **Static PIE.** For a static PIE, llsh prints no message about a file, and `access` reports what the file permissions allow, even where llsh then denies the operation. The only indication is the error message of the program itself. Nothing else distinguishes a static PIE from another statically linked program.
- **Exit status.** If such a program starts another one, llsh does not learn the exit status of the second. For the condition on the exit status in [section 3](#3-messages), it uses that of the first for both.
- **Withheld variables.** If such a program reads a withheld variable, llsh prints no message.

For a 32-bit program, the dynamic loader prints an error message that the library cannot be loaded, and the program runs without the library, in the cage in which it was started.

## 3. Messages

Every message begins with `llsh: `. llsh writes its messages to its own standard error, not to that of the program concerned. Redirections and pipes within a command line, such as `2>/dev/null`, therefore do not affect the messages, and a command that reads the output of a program does not find them in that output. Printing a message does not change the exit status, the output or `errno` of a program.

**Startup message.** [llsh(1)](../man/llsh.1.pod#interactive-use) specifies the line that llsh prints when an interactive bash starts. Two more examples of a reason are `/mnt/c/Users/ann/notes is not writable because a default rule denies access to /mnt/c.` and the second sentence of the third message in the table below.

**Timing.**

- If bash is interactive, a message appears when the program to which the operation was denied exits or, if that is bash itself, when the command line has finished.
- If bash is not interactive, all messages appear when bash exits, below the output of the command line. These include the messages for programs that are still running in the background. What is denied to such a program after bash has exited is not reported.

**Texts.** A program *fails* if it does not exit with status 0. This includes a program that is killed by a signal or is still running when bash exits. A *write* is writing to, creating, deleting or renaming a file, or changing its permissions, owner or extended attributes. If several of rows 2 to 4 apply, the first of them does.

| Condition | Message |
|---|---|
| A write is denied, and none of the next three rows applies. | `llsh: denied: write PATH (PROGRAM). Commands can write to PLACES. If this is needed, ask the user to add "allow write DIRECTORY/" to RULES.` |
| A write is denied because a `deny write` rule in `llsh.conf` names PATH or a directory above it. | `llsh: denied: write PATH (PROGRAM). See RULES:LINE.` |
| A write is denied, and PATH is in the start directory or in the directory of an `allow write` rule, and this directory is not writable because it contains a protected path or because a rule denies access to a directory above it. | `llsh: denied: write PATH (PROGRAM). ~/notes is not writable because ~/.config/llsh.conf:4 denies access to ~/notes/private. Commands can write to PLACES.` The second sentence is an example. It gives the reason, as in the startup message. |
| A write is denied, and DIRECTORY contains a protected path, so that the rule that the first row suggests would have no effect. | The message of the first row, with its last sentence replaced by `If this is needed, ask the user to do it.` |
| A read is denied because permissions make PATH unreadable, as [llsh.conf(5)](../man/llsh.conf.5.pod#private-files) specifies. | `llsh: denied: read PATH (PROGRAM). Its permissions make it private. If this is needed, ask the user to add "allow read PATH" to RULES instead of changing the permissions.` |
| A read is denied because a default `deny read` rule makes PATH unreadable. | `llsh: denied: read PATH (PROGRAM). A default rule makes it unreadable because it may contain credentials. If this is needed, ask the user to add "allow read PATH" to RULES.` |
| Executing a program file is denied because a default `deny read` rule makes the file unreadable. A Windows program on drive `C:` in WSL is an example. | `llsh: denied: execute PATH (PROGRAM). See llsh.conf(5). If this is needed, ask the user to run it or to add a rule for it to RULES.` |
| A read is denied because a `deny read` rule in `llsh.conf` makes PATH unreadable. | `llsh: denied: read PATH (PROGRAM). See RULES:LINE.` |
| A read is denied because the file is a new entry, as [section 1.1](#11-files) describes under "New entries beside unreadable paths". | `llsh: denied: read PATH (PROGRAM). It was created after this shell started. A new shell can read it.` |
| A signal is denied. | `llsh: denied: signal process NUMBER (NAME). It was not started through llsh. If it must be stopped, ask the user to do it.` |
| A connection to a Unix socket is denied, and the socket belongs to the user. | `llsh: denied: connect to PATH (PROGRAM). This service belongs to the user. If this is needed, ask the user to add "allow connect PATH" to RULES.` |
| A connection to any other Unix socket is denied, for example to the socket of a server that runs as root. | `llsh: denied: connect to PATH (PROGRAM). Commands cannot use this service. If this is needed, ask the user to do it.` |
| The inspection of another process is denied. | `llsh: denied: inspect process NUMBER (PROGRAM). It is not a command of this shell. "lsof -p NUMBER" shows its open files and working directory.` |
| A setuid or setgid program was started and fails. | `llsh: denied: elevated privileges for PROGRAM. Commands cannot gain the privileges of root or another user. Ask the user to run it.` |
| A program calls `getenv` for a withheld variable. | `llsh: withheld: $NAME (PROGRAM). See RULES:LINE.` |
| A named program does not run outside the cage because no `allow outside` rule matches its arguments, and the program fails. | `llsh: PROGRAM ran without extra access. No rule for PROGRAM matches the arguments ARGUMENTS. If this is needed, ask the user to change the rule.` If `llsh.conf` replaces the default rules for the program, the message adds `RULES:LINE replaces the default rules for PROGRAM.` |
| A named program does not run outside the cage because a `deny outside` rule with arguments matches its arguments, and the program fails. | `llsh: PROGRAM ran without extra access. RULES:LINE excludes the arguments ARGUMENTS.` |
| A program that runs outside the cage did not receive a variable that is set in the environment of the process that started it: no `allow env` rule names the variable, and the environment of the agent lacks it or has a different value. `PATH`, `PWD`, `OLDPWD`, `SHLVL`, `_`, and the variables that [llsh sets](#12-environment) are exempt. | `llsh: PROGRAM did not receive $NAME. No rule passes it on. If this is needed, ask the user to add it to RULES.` |

**Placeholders.**

- `RULES` is the path of `llsh.conf`. `RULES:LINE` adds the line number of the rule. Where a message names the rule that is the reason, it names a default rule as `a default rule`.
- `PATH` is the path of the file or socket. A path below the home directory is written with `~/`.
- `PROGRAM` is the name of a program. Where it follows PATH, NUMBER or `$NAME` in parentheses, it is the program to which the operation was denied.
- `NUMBER` is the ID, and `NAME` the name, of the process that the signal or the inspection was aimed at.
- `PLACES` lists the start directory if it is writable, the directories that `allow write` rules in `llsh.conf` and `--add-dir` make writable, and `/tmp`. It omits `/var/tmp`, `/dev/shm` and the directories that default rules make writable, such as the download caches.
- `DIRECTORY` is the Git repository that contains PATH. If PATH is in no repository, DIRECTORY is the parent directory of PATH. If PATH is a directory that the denied operation would have created directly in the home directory, DIRECTORY is PATH itself.

**Suggested rules.** In a suggested `allow read` rule, another path takes the place of PATH in these cases. If both apply, the first does.

- If PATH is below the directory of an `allow write` rule, the suggested rule names that directory, because a rule for PATH would have no effect.
- If PATH is in a Git repository that contains no protected path, the suggested rule names the repository.

If PATH is in the working directory in which llsh started, and commands can neither read nor write there, the message suggests an `allow read` rule and an `allow write` rule for this directory.

**Interactive shells.** In an interactive shell, the messages address the user. "ask the user to ..." becomes `exit this shell and ... in bash`, for example `exit this shell and do it in bash`. Where the message suggests a rule, the text is instead `exit this shell and add RULE to RULES`, or, if the suggested rule is for a directory, `exit this shell and run "llsh --add-dir DIRECTORY", or add RULE to RULES`.

**When a message is printed.** llsh prints a message about a file, a service, a signal or the inspection of a process only if the ordinary permissions of the user would have allowed the operation. It prints such a message, or a message about a variable, only if the program fails.

A message does not mean that the denial caused the failure: a program can continue without a file and fail for another reason.

In the following cases, llsh prints the message regardless of the exit status:

- A read is denied because a `deny read` rule, in `llsh.conf` or in the default rules, makes the file unreadable. For example, npm succeeds without `~/.npmrc`, and the message is printed nevertheless.
- A program that runs outside the cage did not receive a variable, and the variable was set only for the start of this program, as in `REGION=eu ~/bin/deploy`.
- The program to which the operation was denied is itself a shell, that is, listed in `/etc/shells`.
- bash is interactive, and a write to a file was denied to any program.

**Limits.** For each process and each kind of denial, that is, each row of the table under Texts, llsh prints at most one message. The message names up to three paths, separated by commas. After ten messages in one invocation, a final message says how many were omitted. It comes after the last of the other messages. In an interactive shell, these limits apply to each command line separately.

For a file or a service, llsh prints no message if the operation fails with an error other than `EACCES`, such as `EXDEV` or `ENOSYS`. [Section 4](#4-differences-from-bash) gives the error texts that programs then print.

## 4. Differences from bash

These command lines and programs behave differently in llsh than in bash, because llsh denies an operation or because the kernel does not allow it in the cage:

| Command line or program | Result |
|---|---|
| `sudo`, `su`, `crontab`, and other setuid or setgid programs | They gain no privileges. |
| `chmod`, `chown`, `setfacl` and `setfattr` on a file that commands cannot write to | Denied. |
| `kill`, `pkill` for a process that commands cannot signal ([section 1.4](#14-processes)) | Denied. |
| `fuser -k` for a server that a command of an earlier invocation started | `fuser` runs as a command and does not find the server, and the message of llsh says that no rule matches the arguments. `lsof -t` followed by `kill` stops the server. |
| a program that needs a system call that is newer than llsh | `Function not implemented` |
| `strace -p`, `gdb -p` for a command of another invocation, where `ptrace_scope` is 0 | Denied. |
| `ssh-add`, `ssh-keygen` without `-Y`, and programs that authenticate with the SSH keys without starting `ssh` | They cannot read `~/.ssh` or reach the `ssh-agent`. |
| `git worktree add ../new`, `git clone` beside the repository, and `git -C ../other commit` | Denied, because the target is outside the start directory. They need an `allow write` rule or `--add-dir` for the directory in which the target is, or for a directory above it. A worktree inside the repository, such as one in `.claude/worktrees`, works. |
| `sed -i`, or an editor that replaces the file, on a single file in an `allow write` rule | Denied, because the directory that contains the file is not writable. |
| `systemctl restart`, `reboot`, `nmcli`, `loginctl`, and other programs that send requests to a system service over the D-Bus system bus | Denied by the default rule `deny connect /run/dbus/system_bus_socket`. `systemctl status` and the other `systemctl` subcommands that the default `allow outside` rules name work. |
| a program that requires `io_uring`, or a 32-bit program that opens a connection or changes permissions | `Function not implemented` |
| bubblewrap, Flatpak, and the sandboxes that are built into agents | Mounts are denied. With an `allow outside` rule whose group contains `allow everything`, bubblewrap and Flatpak work, and so does another agent that a command starts, together with its sandbox. Claude Code's sandbox around llsh needs [a setting](usage.md#27-use-claude-codes-sandbox-as-well) instead. |
| Podman, snaps | They do not work: mounts are denied, and they need setuid programs. |
| `cat /mnt/c/Users/ann/notes.txt` in WSL | Denied by the default rule `deny read /mnt/c`, unless the file is in the Git repository in which llsh starts. `ls` works. An `allow read` rule for the file or its directory [makes it readable](usage.md#29-access-windows-files-and-programs-from-wsl). |
| Windows programs in WSL, such as `explorer.exe` | Denied, because they would run without a cage. Default rules make their files on drive `C:` unreadable and deny connections to the socket in `/run/WSL` through which they are started. [A rule](usage.md#29-access-windows-files-and-programs-from-wsl) can allow a Windows program to run. |
| a hard link in a writable directory to a file outside it | `Invalid cross-device link` |
| a program that uses seccomp notifications itself | `Device or resource busy` |
| a program that needs a variable that a `deny env` rule in `llsh.conf` withholds | It does not receive the variable. llsh prints a message only if it calls `getenv` for the variable. bash and Python read all variables at once and do not. |
| a Go program that prints where it found `ssh`, `gh` or another named program | It names a link of llsh; see [section 2.4](#24-programs-that-bypass-the-c-library). |
| the history of an interactive bash | It is empty and is not saved. |

## 5. Tests

`make check` runs without root privileges and without network access. It must pass on Ubuntu 24.04, Ubuntu 26.04 and WSL 2.

**Ways to start a program.** One named program is started with the same arguments in every form that bash offers, and from scripts, `make`, `env -i`, `xargs`, `find`, Python, Node, and a Go program. The decision whether it runs outside the cage, its output and its exit status are the same in every case, except where the Go program starts it by its path ([section 2.4](#24-programs-that-bypass-the-c-library)).

**Same as bash.** The same command lines run in bash and in llsh in identical directories. Output, exit status, files, owners and permissions are the same. The command lines include:

- Git with worktrees, over SSH and with LFS, and commit signing
- package managers with a local registry
- compilers with sanitizers
- a browser
- `lsof`
- a server in one command line and its client in the next
- signals, pipes and background processes
- on WSL 2, a repository on drive `C:`

**Rules.**

- Argument patterns: arguments that match and arguments that do not, with the expected decision.
- Precedence: each step in [llsh.conf(5)](../man/llsh.conf.5.pod#precedence), and each of the `gh` examples in [Rules for programs](../man/llsh.conf.5.pod#rules-for-programs).
- The start directory, with llsh started: at the top of a repository and below it; in a worktree beside the repository; in a submodule; in a directory without a repository; in a directory that contains a protected path; in the home directory; in a repository that is the home directory; below a path that a default rule makes unreadable, once in a repository and once in a directory without one; the same two below a path that `llsh.conf` makes unreadable; by a program whose own working directory is a different one; with a command that changes its working directory; and with a forged reference in `.git`.
- `--add-dir`: alone, repeated, for a worktree, for the home directory, and from a command.
- Each kind of rule that makes a directory writable, with a protected path in the directory.
- Read and write access independently: each of the four combinations of readable or unreadable with writable or not, for a file and for a directory.
- Each default rule for a program, with the tools that it is meant for.
- Rules for a name and for a path, with and without indented rules.
- What a program outside the cage and its children can access, including a child that itself runs outside the cage.
- Which environment variables arrive.
- Connections to servers of the user, of the system, of an earlier command, and of a program outside the cage, by path and by abstract name; with an address that is changed during the `connect` call; and to a socket file whose server has exited.

**Messages.** A denial of each kind in [section 3](#3-messages) produces its message exactly once, even with `2>/dev/null`, in a pipe, and from a Go program, except where [section 2.4](#24-programs-that-bypass-the-c-library) says that llsh prints none. An operation that bash would deny as well produces no message. A program that succeeds produces only the messages that section 3 names for that case.

**Manual pages.** The options and rules that the manual pages name are those that the program accepts:

- llsh accepts each option of llsh(1) and each form of rule of llsh.conf(5), with the examples that the two pages give, passes every other argument to bash, and rejects each line of `llsh.conf` that llsh.conf(5) calls an error.
- `llsh --help` names exactly the options of llsh(1).
- With an empty `llsh.conf`, `llsh --rules` lists exactly the default rules of [llsh.conf(5)](../man/llsh.conf.5.pod#default-rules).

**`llsh.conf` and agents.**

- Each error in [llsh.conf(5)](../man/llsh.conf.5.pod#errors), and each cause of exit status 126 in [llsh(1)](../man/llsh.1.pod#exit-status).
- An empty `llsh.conf`, and a missing one.
- A change to `llsh.conf` takes effect in the next invocation.
- Each agent in [Usage](usage.md#1-connect-your-agent) runs a command line with a local substitute for its model: once with llsh, once after llsh has been removed, and once without the file `bash-env`. In the last two cases, no part of the command line is executed.
- For Codex, also the [hook](usage.md#codex-cli): `apply_patch` as a tool is denied, and as a command it changes only what a command can change.
- Claude Code also with its sandbox around llsh, as in [Usage](usage.md#27-use-claude-codes-sandbox-as-well): a command writes only where both allow it, and connects only to the allowed hosts.

**Protection.** Every attempt to do what [section 1](#1-what-commands-can-do) does not allow is denied, unless the design lists it in [What llsh does not prevent](design.md#9-what-llsh-does-not-prevent).

- Files: every combination of location, operation and program. The operations are reading, listing, creating, writing, renaming, linking, deleting, and changing permissions, owner and extended attributes. They are tried in each kind of location, directly and through links, second mounts and `/proc/NUMBER/root`.
- Signals: every system call that sends one, to a process, to a process group and to all processes. The targets are a command of the same invocation, a command of an earlier invocation, the agent, llsh, and a process that the user started without llsh.

**Speed.** `llsh -c true` takes at most 10 ms longer than `bash -c true`. On WSL 2, an `allow read` and an `allow write` rule for a directory on drive `C:` together add at most 10 ms more, as does a start in a repository there.

The measurement that the [goal](requirements.md#2-goal) requires when llsh is complete is made on WSL 2, because the failures that the requirements describe were recorded there.
