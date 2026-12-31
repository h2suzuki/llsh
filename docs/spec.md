# Specification

This document specifies the externally visible behavior of llsh. The implementation and its tests follow it. The [design](design.md) explains the reasons and the internal structure.

Terms:

- A *command* is any program that runs in the cage.
- An *invocation* is one start of llsh by the agent, together with every process that results from it.
- The *agent* is the program that starts llsh. If the user starts llsh from a terminal, the terminal is the agent. If a command starts llsh again, the agent is still the program that started the first llsh.
- A *program with a rule* is a program that an `allow outside` rule names. It runs outside the cage when its arguments match ([section 5](#5-programs-outside-the-cage)).
- The *broker* is the process of llsh that runs outside the cage, one per invocation. It starts the programs with a rule.
- The *library* is `llsh.so`. llsh preloads it into every program in the cage.
- A path that commands cannot read is *unreadable*. An environment variable that commands do not receive is *withheld*.

Contents:

1. [Installed files](#1-installed-files)
2. [Command line](#2-command-line)
3. [Rules](#3-rules)
4. [What commands can do](#4-what-commands-can-do)
5. [Programs outside the cage](#5-programs-outside-the-cage)
6. [Messages](#6-messages)
7. [Differences from bash](#7-differences-from-bash)
8. [Tests](#8-tests)

## 1. Installed files

`make install` installs these files under `PREFIX`. The default `PREFIX` is `~/.local`.

| File | Content |
|---|---|
| `PREFIX/bin/llsh` | the program |
| `PREFIX/lib/llsh/bin/bash` | a link to the program, for agents that accept only a shell with a known name |
| `PREFIX/lib/llsh/bash-env` | a script that replaces a bash started by the agent with llsh |
| `PREFIX/lib/llsh/llsh.so` | the library |
| `PREFIX/lib/llsh/defaults.conf` | the default rules, from [`defaults.conf`](../defaults.conf). An update overwrites this file |
| the rule file | initially [`llsh.conf`](../llsh.conf), which contains no rule. `make install` does not change an existing rule file. A missing rule file is equivalent to an empty one |

There is one rule file. Its location depends on `PREFIX`:

| `PREFIX` | Install command | Rule file |
|---|---|---|
| in the home directory, such as `~/.local` | `make install` | `~/.config/llsh.conf` |
| anywhere else, such as `/usr/local` | `sudo make install PREFIX=/usr/local` | `/etc/llsh.conf`, for all users. `~` in this file is the home directory of the user who runs llsh |

At run time, llsh chooses the rule file by the location of its own program file. If the program file is in the home directory of the user, llsh reads `~/.config/llsh.conf`. Otherwise it reads `/etc/llsh.conf`.

llsh itself writes only to `~/.local/state/llsh`, where it keeps a directory for [programs that bypass the C library](#54-programs-that-bypass-the-c-library). It also creates the directories named in `allow write DIRECTORY/` rules.

The program and the library are written in C and depend only on the C library.

## 2. Command line

| Invocation | Effect |
|---|---|
| `llsh` | Runs an interactive bash in the cage. |
| `llsh [BASH ARGUMENTS]` | Runs `/bin/bash` with these arguments in the cage. |
| `llsh --add-dir DIRECTORY`, alone or followed by any other form in this table | Also makes this directory readable and writable, for this invocation. |
| `llsh --help`, `llsh --version` | Prints the forms in this table, or the version of llsh, and exits. Under the name `bash`, llsh passes these options to bash. |
| `llsh --rules` | Prints everything in effect and exits: the directories that commands can write to, or the reason why a directory is not writable; the unreadable files; and the rules of both files, with patterns and symbolic links resolved. The output gives the source of each item, and names each rule that has no effect, with the reason. In a cage, the output shows the rules of that cage and says whether the rule file or the default rules have changed since the cage started. |
| `llsh --explain PROGRAM [ARGUMENT...]` | Prints what would happen to this program with these arguments and the rule that decides, and exits. The program is not started. |
| `llsh --bash-env` | Prints the path of the file `bash-env` and exits. If bash could not read that file, llsh prints nothing to standard output and exits with an error. |

llsh recognizes its options only before all other arguments. The output of `--rules` and `--explain` is meant for people, and its format can change.

If a command or a program with a rule starts `llsh`, llsh starts bash in the same cage, and the options work there too. llsh detects this case by looking for the broker, not by an environment variable. A program with `allow everything` has no cage. If it starts `llsh`, that is a new invocation, as if an agent had started it.

**Startup message.** If bash is interactive, llsh writes one line to standard error. Otherwise it writes nothing.

| Case | Message |
|---|---|
| Every directory that should be writable is writable. | `llsh: commands can write to ~/src/app and /tmp. Run "llsh --rules" for details.` |
| A directory is not writable. | `llsh: commands can write only to /tmp. ~ is not writable because it is your home directory. Run "llsh --rules" for details.` Other reasons take the same place, for example `~/notes is not writable because ~/.config/llsh.conf:4 denies access to ~/notes/private.` or `/mnt/c/Users/ann/notes is not writable because a default rule denies access to /mnt/c.` |
| llsh starts in a cage. | `llsh: already inside a cage. Commands can write to ~/src/app and /tmp.` |

**`--add-dir`.** `--add-dir DIRECTORY` is equivalent to `allow read` and `allow write` rules for the directory, for this invocation only.

- The option can be repeated, once per directory.
- The directory can be relative to the working directory. It must exist.
- If the directory is in a Git repository, the whole repository becomes readable and writable, as for the [start directory](#34-default-behavior).
- If llsh starts in a cage, `--add-dir` is an error unless commands can already write to the directory.

**Handover from bash.** An agent that starts bash itself sets the environment variable `BASH_ENV` to this value:

```sh
$(~/.local/bin/llsh --bash-env || kill -9 $$)
```

bash expands the value when it starts for a command or a script, before it executes anything. bash then reads the file whose path llsh printed. This file replaces bash with llsh, with the same command or script, the same arguments, and the shell options that are set, such as `-e` or `pipefail`. If llsh cannot be started, bash dies from `SIGKILL`, and no part of the command is executed. A login shell reads its profile before the handover, outside the cage.

llsh removes `BASH_ENV` from the environment of every process that it starts if the value leads back to llsh.

bash does not read `BASH_ENV` in these cases, and the command then runs without llsh:

- bash is interactive (`-i`), privileged (`-p`) or in POSIX mode, or was started under the name `sh`.
- `SHLVL` is not set, and either standard input is a socket or `SSH_CLIENT` is set. The agent therefore also has to set `SHLVL=1`.

## 3. Rules

Rules come from two files with the same syntax. The **rule file** belongs to the user and can be empty. The **default rules** are installed with llsh. [Section 3.4](#34-default-behavior) specifies what applies when the rule file is empty.

### 3.1 Syntax

llsh reads both files at each invocation. An interactive shell keeps the rules that it started with.

`#` at the start of a line or after white space starts a comment. Every other line is empty or contains one rule. These rules apply to all commands:

| Rule | Meaning |
|---|---|
| `allow write DIRECTORY/` | Commands can create, change, rename and delete everything below this directory. If the directory does not exist, llsh creates it. |
| `allow write PATH` | Without the trailing `/`, PATH is an existing directory or a single file. A directory is writable as above. For a single file, commands can change the content, but cannot replace, rename or delete the file. `sed -i` and editors that replace the file are therefore denied. If nothing exists at PATH, the rule has no effect. |
| `allow read PATH` | Commands can read this file, or everything below this directory, even if it would otherwise be unreadable. PATH can be a pattern as in `glob(7)`. |
| `allow connect SOCKET` | Commands can connect to this Unix socket, or to the sockets below this directory. SOCKET can be a pattern. |
| `allow env $NAME...` | Commands receive these environment variables, even if a `deny env` rule also names them. The names can be patterns. |
| `allow outside PROGRAM [ARGUMENTS]` | This program, with these arguments, runs outside the cage. It gets the additional access that the indented rules below it grant. |
| `deny write PATH` | Commands cannot write to PATH or below it, even if the default behavior would allow it. |
| `deny read PATH` | Commands cannot read this file, or the files below this directory. They can still see that the files exist, with name, size and time. PATH can be a pattern. |
| `deny connect SOCKET` | Commands cannot connect to this socket, or to the sockets below this directory, even if any other user could. |
| `deny env $NAME...` | Commands do not receive these variables. The names can be patterns. |
| `deny outside PROGRAM ARGUMENTS` | This program, with these arguments, runs in the cage, even if an `allow outside` rule matches. |
| `deny outside PROGRAM` | The default `allow outside` rules for this program do not apply. |

**Indented rules.** Consecutive `allow outside` rules form a group. The indented rules below the group apply to every rule in it. An empty line ends the group. If the default rules have indented rules for a program, those also apply to the rules for that program in the rule file. A group without indented rules, for a program that has none in the default rules, is an error.

An indented rule applies only to the programs of its group:

| Indented rule | Meaning |
|---|---|
| `allow read PATH` | The program can read this file, or everything below this directory, including paths that are unreadable to commands. |
| `allow write DIRECTORY/`, `allow write PATH` | The program can write there, as described above. |
| `allow connect SOCKET` | The program can connect to this socket, or to the sockets below this directory. SOCKET can be a pattern. |
| `allow env $NAME...` | The program receives these variables. Each has the value that the command set, or otherwise the value in the environment of the agent, even if the variable is withheld from commands. The names can be patterns. `$*` also matches variables such as `LD_PRELOAD`, through which a command can load its own code into the program. |
| `allow everything` | The program runs without a cage. It receives the environment of the agent, including the withheld variables. `allow env` rules add the variables that the command set. |

**Paths, sockets and programs.**

- A path begins with `/` or `~/` and extends to the end of the line or to a comment.
- If a path leads through symbolic links, the rule applies to the resolved path.
- A trailing `/` is significant only in `allow write`. In every other rule, a path means the same with and without it.
- For sockets, see [section 4.3](#43-services-and-network). `$NAME` at the start of a socket stands for the value of that variable in the environment of the agent. If the variable is not set, the rule has no effect. `@NAME` is a socket in the abstract namespace.
- A program is a name, such as `gh`, or a path that begins with `/` or `~/`, such as `~/bin/deploy`.

**Read and write access.** Without a rule, commands can read everything that is not unreadable, and can write only where [section 3.4](#34-default-behavior) says. `allow write` and `deny write` do not change read access. `allow read` and `deny read` do not change write access. A program that keeps its files in a hidden directory therefore usually needs both rules: without `allow read`, it cannot read an unreadable path there, even one that a command created.

**Precedence.** If two rules conflict, the first of these steps that gives an answer decides:

1. The rule with the more specific path wins. `deny read ~/.config/gh` stays in effect beside `allow read ~/.config`. A literal path is more specific than a pattern.
2. A rule in the rule file wins over a default rule. Whatever [section 3.4](#34-default-behavior) makes accessible or unreadable without a rule counts as a default rule.
3. Two conflicting rules for the same path in the same file are an error.

A rule for commands and an indented rule never conflict, because the indented rule applies only to its program.

**Several rules for one program.** Two rules are for the same program if they resolve to the same file, whether they give its name or its path.

- An `allow outside` rule in the rule file replaces all default `allow outside` rules for that program.
- A `deny outside` rule without arguments in the rule file removes them.
- With the rules that remain, the program runs outside the cage if an `allow outside` rule matches its arguments and no `deny outside` rule with arguments matches them.

| In the rule file | `gh` runs outside the cage with |
|---|---|
| nothing | the arguments that the default rules match |
| `deny outside gh` | nothing: `gh` always runs in the cage |
| `deny outside gh pr merge ...` | the arguments that the default rules match, except `gh pr merge` |
| `allow outside gh (issue\|pr) (list\|view) ...` | these four combinations only, with or without `deny outside gh` beside it |

**Protected paths.** llsh does not make a directory writable if it contains a *protected* path, because nothing inside a writable directory can be protected: commands could replace it, for example with a symbolic link. These paths are protected:

- the home directory
- a path that a `deny read` or `deny write` rule names, unless another rule for the same path overrides it
- the rule file, the default rules, and the installed files of llsh

This applies to the directory of an `allow write` rule and to the [start directory](#34-default-behavior). Example: with `allow write ~/notes/` and `deny read ~/notes/private`, commands cannot write to `~/notes`, and each denial names the `deny read` rule as the reason. To get both, move `private` elsewhere, or write one `allow write` rule for each of the other directories in `~/notes`.

**Rules without effect.**

- An `allow read`, `allow write` or `allow outside` rule has no effect if its path is below a directory that commands can write to, or leads through such a directory by a symbolic link.
- A rule for a path, socket or program that does not exist has no effect. The exception is `allow write DIRECTORY/`, which creates the directory.

### 3.2 Argument patterns

An `allow outside` rule without arguments applies to the program with any arguments. Otherwise the rule describes *all* arguments in order, separated by white space:

- An extended regular expression as in `regex(7)` stands for one argument and must match the whole argument.
- `...` stands for any number of arguments, including none.

| Rule | Matches | Does not match |
|---|---|---|
| `allow outside systemctl --user restart web\.service` | `systemctl --user restart web.service` | the same followed by another service |
| `allow outside gh (pr\|issue) ...` | `gh pr list`, `gh issue create --title "auth token"` | `gh auth token` |

The arguments of a `deny outside` rule have the same syntax. For a `deny outside` rule without arguments, see [section 3.1](#31-syntax).

If several `allow outside` rules match, the first one applies. If none matches, the program runs in the cage like any other command. No rule prevents a program from running.

### 3.3 Errors

On an error, llsh prints `llsh: ` followed by the reason. For an error in the rule file or the default rules, the message includes the file name and the line number. llsh then exits with status 126 and starts nothing.

These are errors:

- The default rules are missing.
- The rule file or the default rules contain anything other than what section 3.1 describes.
- Commands could write to the rule file, the default rules, or the installed files of llsh.
- Two rules in the same file conflict for the same path.
- An `allow write` rule with a trailing `/` names something that is not a directory.
- The directory of `--add-dir` does not exist, contains a protected path, or is reached through a symbolic link that commands could replace.
- `--add-dir` is used in a cage in which commands cannot write to the directory.
- The kernel lacks a feature that the cage needs: Landlock ABI 3 (Linux 6.2), seccomp notifications, `unix_diag`, and either `ptrace_scope` 0 or 1 or no Yama.
- Anything else fails before bash starts.

llsh never runs a command outside the cage because of an error.

### 3.4 Default behavior

**Start directory.** The *start directory* is the Git repository that contains the working directory of llsh at startup. If there is no repository, it is that working directory. Commands can read and write everything in the start directory.

- A repository includes its working tree, its Git directory, and all of its worktrees, wherever they are.
- llsh finds the repository as Git does: it searches upward from the working directory for the first directory that contains `.git`. Environment variables such as `GIT_DIR` are ignored.
- A link between a worktree and its repository counts only if both ends name each other, and only in the places where Git creates such links. The Git directory is the one that contains `worktrees/NAME`. A `commondir` file is ignored.
- A submodule belongs to the repository that contains it.
- A command that changes its working directory does not change where it can write.
- An agent starts llsh anew for each command. If the agent itself changes its working directory between two commands, the next command can write to the new start directory and no longer to the previous one.

Protected paths and rules limit the start directory:

- If the repository contains a [protected](#31-syntax) path, llsh ignores the repository and uses the working directory alone. If the working directory also contains a protected path, the start directory gives commands no access.
- A worktree that contains a protected path is left out.
- Every rule takes precedence over the start directory. If a `deny read` or `deny write` rule names the start directory or a directory above it, commands get no access to the start directory.
- Exception: a Git repository that contains no protected path is readable and writable if only default rules name a path above it. With the default rules, this applies to repositories on the Windows drive `C:` in WSL. Any other directory on that drive needs an `allow read` and an `allow write` rule, or `--add-dir`.

If the start directory gives no access, commands can still read files and run programs, and every denial gives the reason.

**Temporary directories.** Commands can read and write in `/tmp`, `/var/tmp` and `/dev/shm`.

**Private files.** A file is private if it belongs to the user and others have no read permission. A directory is private if it belongs to the user and others have no read permission or no search permission. A private file or directory is unreadable to commands if one of these is true:

- It is in the home directory and its name begins with a dot.
- It is up to three levels below a directory that is in the home directory and has a name that begins with a dot.

Exceptions:

- Permissions decide only where no rule covers read access. An `allow read` rule for the file, or for a directory above it, makes it readable.
- The permissions of `~/.config`, `~/.local`, `~/.local/share` and `~/.local/state` themselves are ignored. llsh examines their entries instead.
- If llsh starts with a umask that removes read permission for others from new files, such as 027 or 077, permissions make nothing unreadable. Only rules apply, and `llsh --rules` says so.

**Default rules.** [`defaults.conf`](../defaults.conf) contains rules for the download caches of package managers, common credential files, the Windows drive `C:` in WSL, and the D-Bus system bus, and rules for the programs `systemctl`, `ssh`, `ssh-keygen`, `gh`, `lsof`, `fuser` and `ss`.

## 4. What commands can do

### 4.1 Files

| Location | A command can |
|---|---|
| below a writable directory: the [start directory](#34-default-behavior), `/tmp`, `/var/tmp`, `/dev/shm`, the directories of `--add-dir`, and the directories in `allow write` rules | create, change, rename and delete files. It can also read there, except for unreadable paths below the directory of an `allow write` rule |
| a single file in an `allow write` rule | change its content |
| an unreadable path | see names, sizes, times and owners, but not content. It cannot overwrite, append to, rename or delete anything there either, unless an `allow write` rule allows it |
| `/dev`, `/proc` | read and write as the user can |
| everywhere else | read and execute as the user can |

Ordinary file permissions remain in effect.

**Permissions, owner and extended attributes.** A command can change these where it can write: below a writable directory, on that directory itself, on a single file in an `allow write` rule, and in `/dev` and `/proc`. This covers `chmod`, `chown`, `setxattr`, `removexattr`, and all their variants. Files without a name, such as pipes, are not restricted. File times can be changed as in bash.

**Errors.** Where a command cannot write, operations have these results:

| Operation | On an unreadable file | On any other file |
|---|---|---|
| read, execute | `EACCES` | allowed |
| overwrite, append, truncate | `EACCES` | `EACCES` |
| delete, rename, move to a writable directory, replace with another file | `EACCES` | `EACCES` |
| create a file, a directory or a link beside it | `EACCES` | `EACCES` |
| create a hard link to it in a writable directory | `EXDEV` | `EXDEV` |
| change permissions, owner or extended attributes | `EACCES` | `EACCES` |
| list the directory, `stat` | allowed | allowed |
| `access`, as in `test -r` or `test -w` | reports no access | reports no write access |
| mount a file system | `EPERM` | `EPERM` |

llsh never causes `EROFS` ("Read-only file system"), because it mounts nothing. `EROFS` means that the file system itself is read-only, or that a sandbox based on mounts is active.

**Unreadable files in a writable directory.** A command can overwrite and delete an unreadable file below the directory of an `allow write` rule. It cannot move or link the file to a location where commands could read it.

**New entries beside unreadable paths.** If an entry is added or replaced in a directory that contains an unreadable path, commands that are already running cannot read the new entry. This affects only the entries of such directories, for example those of the home directory.

### 4.2 Environment

A command receives the environment of the agent, except for the variables that a `deny env` rule withholds. No default rule withholds a variable. llsh sets these variables:

| Variable | Value |
|---|---|
| `LD_PRELOAD` | the library |
| `LLSH` | the names of the programs with a rule and of the withheld variables, for the library |
| `ASAN_OPTIONS` | its previous value plus `verify_asan_link_order=0`. Without this option, programs built with the GCC address sanitizer do not start when another library is preloaded |
| `HISTFILE` | `/dev/null`, so that an interactive bash does not try to write its history |

`LD_PRELOAD`, `LLSH` and `ASAN_OPTIONS` are set again in every program that a command starts. Only [programs that bypass the C library](#54-programs-that-bypass-the-c-library) can start a program without them.

llsh passes everything else to bash unchanged: arguments, file descriptors, working directory, umask, resource limits, signal dispositions, process group and terminal.

### 4.3 Services and network

A command can connect to a Unix socket if one of these is true:

1. An `allow connect` rule names the socket. If the socket is in a directory that commands can write to, its server must have bound it at this path. A socket that was moved there, or that a link leads to, does not count.
2. A command of the same user holds the listening socket, in any invocation.
3. Any other user could connect: the permissions of the socket and of all directories above it grant access to others, the listening socket belongs to another user, and no `deny connect` rule names it.

Otherwise `connect` fails:

- If no process listens on the socket, `connect` fails with `ECONNREFUSED`, as in bash.
- In every other case, `connect` fails with `EACCES`. This includes a listening server whose identity the kernel does not report, such as one in another network namespace, unless an `allow connect` rule names the socket.

For condition 2, a program with a rule and the processes that it starts are not commands, so a server of theirs does not satisfy it. They themselves can connect to the servers of commands and to servers that they started themselves.

The network is the network of the host. llsh does not block any host or port.

### 4.4 Processes

**Exit.** llsh exits with the exit status of bash, or dies from the same signal. Background processes keep running.

**Signals.** A command can see all processes. It can send signals to every process that the same user started through llsh, in any invocation: commands and programs with a rule.

- A signal to any other process, including the processes of llsh itself, fails with `EPERM`.
- A signal to a process group, or to all processes, is delivered to those members that the command may signal.
- Signal 0, which only tests whether a process exists, is not restricted.
- In a PID namespace that a command created, signals work as in bash.
- This covers `kill`, `tkill`, `tgkill`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo` and `pidfd_send_signal`.

**Inspection.** A command can inspect the memory and the open files only of commands of the same invocation. It cannot inspect a program with a rule.

**Termination.**

- If the agent kills llsh, bash receives `SIGTERM`.
- If the agent kills the process group, the broker survives, and processes that have left the group keep running.
- If the user kills the broker, commands that are still running can no longer connect to sockets, change permissions or send signals.

**Privileges.** No command gains more privileges than the user has, not even through a setuid program.

**System calls.** These system calls behave differently:

- These fail with `ENOSYS`: `io_uring_setup`; in the 32-bit interface, `connect` and the calls that change permissions, owner or extended attributes; every call of the x32 interface; and every call with a number above the highest one that llsh knows.
- `ioctl` with `TIOCSTI` or `TIOCLINUX` fails with `EPERM`.
- `prctl(PR_SET_DUMPABLE, 0)` reports success and does nothing.

## 5. Programs outside the cage

### 5.1 Which programs match

A rule for a name, such as `gh`, applies to the first file with this name in the `PATH` of the agent. Directories that commands can write to are skipped in this search. Any other file with the same name is an ordinary command.

A rule for a path applies to that file. The rule has no effect if the file is in a directory that commands can write to.

A program with a rule runs as an ordinary command if no `allow outside` rule matches its arguments.

The rule that applies is the rule for the program that is executed. `bash ~/bin/deploy` executes `bash`, so a rule for `~/bin/deploy` does not apply.

### 5.2 Permissions

A program that runs outside the cage has its own cage. It can do what [section 4](#4-what-commands-can-do) allows, plus what its indented rules allow. The same holds for every process that it starts, unless that process has a rule of its own, in which case it runs in the cage of its own rule. For example, `gh` starts `git` in the cage of `gh`, and this `git` starts `ssh` in the cage of `ssh`.

The program receives the environment of the agent without the withheld variables, plus the variables of its `allow env` rules. llsh removes from its `PATH` the directories that commands can write to. llsh reports denials for the program as it does for a command.

With `allow everything`, the program can do what the user can, except that setuid programs do not work. llsh removes nothing from its environment except `BASH_ENV`, as described in [section 2](#2-command-line), and there are no denials to report.

### 5.3 Starting and exiting

The program inherits all open file descriptors, the working directory, the umask, the resource limits, the process group and the terminal of the command that started it. If that command is in a different session than the agent, the program gets a session of its own.

The command receives the exit status or the signal of the program. If the command is killed, the program receives `SIGTERM`.

### 5.4 Programs that bypass the C library

The library works in every program that is dynamically linked with the C library, such as shells, coreutils, Git, make, Python and Node. Two kinds of programs bypass it:

- A statically linked program does not load the library.
- A program written in Go does not use the C library for file access or for starting programs, however it is linked.

llsh determines from the program file whether a program is of either kind. Such a program is confined like any other, with these differences:

- **Starting a program with a rule by name.** The rule applies as usual: when `git-lfs` starts `ssh`, `ssh` can read its keys. To make this work, llsh puts `~/.local/state/llsh/outside` at the start of `PATH` in such a program. This directory belongs to llsh and contains one link for each name that has a rule. llsh does so even if the program itself has a rule, as `gh` does. Which file a name stands for is decided without this directory, as in [section 5.1](#51-which-programs-match). No other program has this directory in its `PATH`, even if a program that bypasses the C library starts it.
- **Starting a program with a rule by path.** The rule does not apply. A program started as `/usr/bin/ssh` runs as an ordinary command and cannot read its keys.
- **Messages about files.** llsh reports denied files as for any other program, because the kernel asks the broker when such a program accesses a file. If a program of this kind starts another program of this kind, llsh does not learn the exit status of the second and uses that of the first for both.
- **Static PIE.** The kernel cannot distinguish a statically linked, position-independent executable (*static PIE*), as some Rust programs are, from a dynamically linked program. For such a program, llsh prints no message about a file, and `access` reports access although the operation is then denied. The program names the path in its own error message, which can be compared with the output of `llsh --rules`.
- **Withheld variables.** llsh prints no message about a withheld variable.

For a 32-bit program, the dynamic loader prints that the library cannot be loaded and continues.

## 6. Messages

Every message begins with `llsh: `. llsh writes messages to its own standard error, not to that of the program. Redirections such as `2>/dev/null` and pipes in a command therefore do not affect them, and a command does not find them in the output that it reads from a program. llsh does not change the exit status, the output or `errno` of a program.

**Timing.**

- In an interactive shell, a message appears when the program exits. If the denied operation was one of bash itself, the message appears when the command line has finished.
- Otherwise, all messages appear when bash exits, below the output of the command. This includes messages for programs that are still running in the background. llsh does not report what is denied to such a program later.

**Texts.**

| Condition | Message |
|---|---|
| A write, create, delete or rename of a file is denied, or a change of its permissions, owner or extended attributes. | `llsh: denied: write PATH (PROGRAM). Commands can write to PLACES. If this is needed, ask the user to add "allow write DIRECTORY/" to RULES.` |
| The same, and PATH is in the start directory or in the directory of an `allow write` rule, which is not writable because it contains a protected path or because a rule denies access to a directory above it. | `llsh: denied: write PATH (PROGRAM). ~/notes is not writable because ~/.config/llsh.conf:4 denies access to ~/notes/private. Commands can write to PLACES.` |
| The same, and no rule can help, because DIRECTORY contains a protected path. | The last sentence is `If this is needed, ask the user to do it.` |
| The same, and a `deny write` rule in the rule file is the reason. | `llsh: denied: write PATH (PROGRAM). See RULES:LINE.` |
| A read is denied because the file is [private](#34-default-behavior). | `llsh: denied: read PATH (PROGRAM). Its permissions make it private. If this is needed, ask the user to add "allow read PATH" to RULES instead of changing the permissions.` If PATH is below the directory of an `allow write` rule, the suggested rule names that directory, because a rule for a path below it would have no effect. |
| A read is denied because of a default rule. | `llsh: denied: read PATH (PROGRAM). A default rule protects it because it may contain credentials. If this is needed, ask the user to add "allow read PATH" to RULES.` Below the directory of an `allow write` rule, the suggested rule names that directory here too. |
| The execution of a program file is denied because a default rule makes it unreadable, for example a Windows program. | `llsh: denied: execute PATH (PROGRAM). See the default rules. If this is needed, ask the user to run it or to add a rule for it to RULES.` |
| A read is denied because of a `deny read` rule in the rule file. | `llsh: denied: read PATH (PROGRAM). See RULES:LINE.` |
| A read is denied because the file was created or replaced after llsh started; see [section 4.1](#41-files). | `llsh: denied: read PATH (PROGRAM). It was created after this shell started. A new shell can read it.` |
| A signal is denied. | `llsh: denied: signal process NUMBER (NAME). It was not started through llsh. If it must be stopped, ask the user to do it.` |
| A connection to a service of the user is denied. | `llsh: denied: connect to PATH (PROGRAM). This service belongs to the user. If this is needed, ask the user to add "allow connect PATH" to RULES.` |
| A connection to any other service is denied, for example one that runs as root. | `llsh: denied: connect to PATH (PROGRAM). Commands cannot use this service. If this is needed, ask the user to do it.` |
| The inspection of another process is denied. | `llsh: denied: inspect process NUMBER (PROGRAM). It was not started by this shell. "lsof -p NUMBER" shows its open files and working directory.` |
| A setuid or setgid program was started and fails. | `llsh: denied: elevated privileges for PROGRAM. Commands cannot gain the privileges of root or another user. Ask the user to run it.` |
| A program calls `getenv` for a withheld variable. | `llsh: withheld: $NAME (PROGRAM). See RULES:LINE.` |
| A program with a rule fails, and no `allow outside` rule matches its arguments. | `llsh: PROGRAM ran without extra access. No rule for PROGRAM matches the arguments ARGUMENTS. If this is needed, ask the user to change the rule.` If the rule file replaces the default rules for the program, the message adds `RULES:LINE replaces the default rules for PROGRAM.` |
| The same, and a `deny outside` rule is the reason. | `llsh: PROGRAM ran without extra access. RULES:LINE excludes the arguments ARGUMENTS.` |
| A program that runs outside the cage did not receive a variable whose value differs from the one in the environment of the agent, or which is not set there. `PATH`, `PWD`, `OLDPWD`, `SHLVL`, `_`, and the variables that [llsh sets](#42-environment) are exempt. | `llsh: PROGRAM did not receive $NAME. No rule passes it on. If this is needed, ask the user to add it to RULES.` |

**Placeholders.**

- `RULES` is the rule file.
- Paths below the home directory begin with `~/`.
- `PLACES` lists the start directory, the directories of the rule file and of `--add-dir`, and `/tmp`. It omits the other locations that are always writable, such as the download caches.
- `DIRECTORY` is the Git repository that contains PATH. If there is none, it is the parent directory of PATH. For a new directory in the home directory, it is PATH itself.
- In a suggested `allow read` rule, the Git repository that contains the file takes the place of PATH, if there is one and it contains no protected path.
- If PATH is in the working directory in which llsh started, and commands can neither read nor write there, the message suggests both rules for this directory.

**Interactive shells.** In an interactive shell, the messages address the user:

| Instead of | The message says |
|---|---|
| "ask the user to add RULE to RULES" | `exit this shell and add RULE to RULES` |
| the same, for a directory | `exit this shell and run "llsh --add-dir DIRECTORY", or add RULE to RULES` |
| "ask the user to do it" | `exit this shell and do it in bash` |

**When a message is printed.** For files, services, signals, processes and variables, llsh prints a message only if both of these are true:

- The ordinary permissions of the user would have allowed the operation.
- The program did not exit with status 0. This includes a program that is killed by a signal or is still running when bash exits.

A message does not mean that the denial caused the failure: a program can continue without a file and fail for another reason.

The exit status is ignored in these cases:

- A rule, including a default rule, makes the file unreadable, and a read is denied. For example, npm without `~/.npmrc` installs packages from the public registry and succeeds.
- A program that runs outside the cage did not receive a variable, and the program that started it set this variable itself, as in `REGION=eu ~/bin/deploy`.
- The program is a shell, that is, a program listed in `/etc/shells`.
- A shell in the cage is interactive, and a write to a file was denied.

**Limits.** llsh prints one message per program and kind of denial, with up to three paths, separated by commas. After ten messages in one invocation, a final message says how many were omitted.

[Programs that bypass the C library](#54-programs-that-bypass-the-c-library) get all kinds of messages, with the exceptions listed there.

For a file or a service, llsh prints no message if the kernel returns an error other than `EACCES`. [Section 7](#7-differences-from-bash) lists these cases.

## 7. Differences from bash

These commands work in bash but not in llsh, either because of the protection or because the kernel does not allow them in the cage:

| Command | Result |
|---|---|
| `sudo`, `su`, `crontab`, and other setuid or setgid programs | They gain no privileges. |
| `chmod`, `chown`, `setfacl` and `setfattr` on a file that commands cannot write to | Denied. |
| `kill`, `pkill` for a process that was not started through llsh | Denied. |
| `fuser -k` for a server that an earlier command started | `fuser` does not find the server, and a message says that no rule matches. `lsof -t` and `kill` stop it. |
| a program that needs a system call that is newer than llsh | `Function not implemented` |
| `strace -p`, `gdb -p` for a process of an earlier command, where `ptrace_scope` is 0 | Denied. |
| `ssh-add`, `ssh-keygen` without `-Y`, and programs that authenticate with the SSH keys without starting `ssh` | They cannot read `~/.ssh` or reach the `ssh-agent`. |
| `git worktree add ../new`, `git clone` beside the repository, and `git -C ../other commit` | Denied, because only the repository in which llsh starts is writable. They need an `allow write` rule or `--add-dir` for the parent directory. A worktree inside the repository, such as one in `.claude/worktrees`, works. |
| `sed -i`, or an editor that replaces the file, on a single file in an `allow write` rule | Denied, because the directory is not writable. |
| `systemctl restart`, `reboot`, `nmcli`, `loginctl`, and other programs that send requests to a system service over the D-Bus system bus | Denied by a default rule. `systemctl status` and the other subcommands that only query work. |
| a program that requires `io_uring`, or a 32-bit program that opens a connection or changes permissions | `Function not implemented` |
| bubblewrap, Flatpak, and the sandboxes that are built into agents | Mounts are denied. With `allow everything` in a rule, they work. For Claude Code's sandbox around llsh, see [Usage](usage.md#27-use-claude-codes-sandbox-as-well). |
| Podman, snaps | They do not work: mounts are denied, and they need setuid programs. |
| `cat /mnt/c/Users/ann/notes.txt` in WSL | Denied by the default rule `deny read /mnt/c`, unless the file is in the Git repository in which llsh starts. `ls` works. An `allow read` rule for the file or its directory [makes it readable](usage.md#29-access-windows-files-and-programs-from-wsl). |
| Windows programs in WSL, such as `explorer.exe` | Denied, because they would run outside the cage. Default rules make their files on drive `C:` unreadable and deny connections to the socket in `/run/WSL` through which they are started. [A rule](usage.md#29-access-windows-files-and-programs-from-wsl) can allow one to run. |
| a hard link in a writable directory to a file outside it | `Invalid cross-device link` |
| a program that uses seccomp notifications itself | `Device or resource busy` |
| a program that needs a variable that a `deny env` rule in the rule file withholds | It does not receive the variable. If it calls `getenv` for the variable, llsh prints a message. bash and Python read all variables at once and cause no message. |
| a Go program that prints where it found `ssh`, `gh` or another program with a rule | It names a link of llsh; see [section 5.4](#54-programs-that-bypass-the-c-library). |
| the history of an interactive bash | It is empty and is not saved. |

## 8. Tests

`make check` runs without root privileges and without network access. It must pass on Ubuntu 24.04, Ubuntu 26.04 and WSL 2.

**Ways to start a program.** One program with the same arguments is started in every form that bash offers, and from scripts, `make`, `env -i`, `xargs`, `find`, Python, Node, and a Go program. The decision, the output and the exit status are the same in every case.

**Same as bash.** Commands run in bash and in llsh in identical directories. Output, exit status, files, owners and permissions are the same. The commands include:

- Git with worktrees, over SSH and with LFS, and commit signing
- package managers with a local registry
- compilers with sanitizers
- a browser
- `lsof`
- a server in one command and its client in the next
- signals, pipes and background processes
- on WSL 2, a repository on drive `C:`

**Rules.**

- Arguments and rules, with the expected decision.
- The rule file against the default rules, and conflicting paths.
- The start directory, with llsh started: at the top of a repository and below it; in a worktree beside the repository; in a submodule; in a directory without a repository; in a directory that contains a protected path; in the home directory; in a repository that is the home directory; in a repository and in another directory below a path that a default rule makes unreadable; in the same two below a path that the rule file makes unreadable; by a program that runs in another directory; with a command that changes its working directory; and with a forged link in `.git`.
- `--add-dir`: alone, repeated, for a worktree, for the home directory, and from a command.
- Each kind of rule that makes a directory writable, with a protected path in the directory.
- Read and write access independently: each of the four combinations, for a file and for a directory, both unreadable and not.
- Each default rule for a program, with the tools that it is meant for.
- Rules for a name and for a path, with and without indented rules, and each row of the `gh` table in [section 3.1](#31-syntax).
- What a program with a rule and its children can access, including a child that has a rule of its own.
- Which environment variables arrive.
- Connections to servers of the user, of the system, of an earlier command, and of a program with a rule, by path and by abstract name; also when the address is changed during the `connect` call; and to a socket file whose server has exited.

**Messages.** A denial of each kind in [section 6](#6-messages) produces its message exactly once, also with `2>/dev/null`, in a pipe, and from a Go program. An operation that bash would deny as well produces no message. A program that succeeds produces only the messages that section 6 names for that case.

**Rule files and agents.**

- Each error in [section 3.3](#33-errors).
- An empty rule file, and a missing one.
- A change to the rules applies to the next command.
- Each agent in [Usage](usage.md#1-connect-your-agent) runs a command with a local substitute for its model: once with llsh, once after llsh has been removed, and once without the file `bash-env`. In the last two cases, no part of the command is executed.
- For Codex, also the hook: `apply_patch` as a tool is denied, and as a command it changes only what a command can change.
- Claude Code also with its sandbox around llsh, as in [Usage](usage.md#27-use-claude-codes-sandbox-as-well): a command writes only where both allow it, and connects only to the allowed hosts.

**Protection.** Everything that the design does not list as a [known limitation](design.md#8-known-limitations) is denied.

- Files: every combination of location, operation and program. The operations are reading, listing, creating, writing, renaming, linking, deleting, and changing permissions, owner and extended attributes. They are tried in each kind of location, also through links, second mounts and `/proc/NUMBER/root`.
- Signals: every system call that sends one, to a process, to a process group and to all processes. The targets are a command of the same invocation, a command of an earlier invocation, the agent, llsh, and a program of the user.

**Speed.** `llsh -c true` takes at most 10 ms longer than `bash -c true`. On WSL 2, an `allow read` and an `allow write` rule for a directory on drive `C:` add at most another 10 ms, and so does a start in a repository there.

When llsh is complete, the comparison with the sandbox of an agent that the [goal](requirements.md#2-goal) describes is made on WSL 2, because the failures were recorded there.
