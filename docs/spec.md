# Specification

This document says exactly what llsh does, as far as it can be seen from outside. The program and its tests are written after it. The reasons, and how the parts work together, are in the [design](design.md).

A *command* is every program that runs in the cage. A *call* is one start of llsh by the agent, with everything that comes from it. The *agent* is the program that starts llsh; if you start it yourself, it is your terminal. If a command starts llsh again, the agent is still the program that has started the first one.

1. [Files](#1-files)
2. [Command line](#2-command-line)
3. [The rules](#3-the-rules)
4. [What a command can do](#4-what-a-command-can-do) (A, B)
5. [Programs with a rule](#5-programs-with-a-rule) (C)
6. [Messages](#6-messages) (D)
7. [Differences from bash](#7-differences-from-bash)
8. [Tests](#8-tests)

## 1. Files

`make install` puts these files into `PREFIX`, which is `~/.local` unless another one is given:

| File | Content |
|---|---|
| `PREFIX/bin/llsh` | the program |
| `PREFIX/lib/llsh/bin/bash` | a link to it, for agents that accept only a shell with a known name |
| `PREFIX/lib/llsh/bash-env` | hands a bash that was started by the agent over to llsh |
| `PREFIX/lib/llsh/llsh.so` | the library |
| `PREFIX/lib/llsh/defaults.conf` | the default rules, from [`defaults.conf`](../defaults.conf). An update replaces them |
| the rule file | at first [`llsh.conf`](../llsh.conf), which contains no rule. An existing file stays as it is. If it is missing, this is the same as an empty one |

There is one rule file, and its place depends on `PREFIX`:

| `PREFIX` | Command | Rule file |
|---|---|---|
| in the home directory, as `~/.local` | `make install` | `~/.config/llsh.conf` |
| anywhere else, as `/usr/local` | `sudo make install PREFIX=/usr/local` | `/etc/llsh.conf`, for all users. `~` in it is the home directory of the user who runs llsh |

llsh decides by its own place: if its program file is in the home directory of the user, it reads `~/.config/llsh.conf`, and otherwise `/etc/llsh.conf`.

llsh itself writes only in `~/.local/state/llsh`, where it keeps a directory for [programs without the C library](#54-programs-without-the-c-library), and creates the directories of `allow write DIRECTORY/` lines.

The program and the library are written in C and use only the C library.

## 2. Command line

| Call | Effect |
|---|---|
| `llsh` | an interactive bash in the cage |
| `llsh [arguments of bash]` | `/bin/bash` with these arguments, in the cage |
| `llsh --add-dir DIRECTORY`, followed by nothing or by one of the other calls in this table | opens this directory as well, for this call |
| `llsh --help`, `llsh --version` | prints the calls in this table, or the version of llsh, and ends. Under the name `bash`, llsh hands these options on to bash |
| `llsh --rules` | prints everything that applies: the directories that are opened, or why they are not, closed files, and the lines of both files, with patterns and links resolved. Says where each comes from, and which lines have no effect and why. In a cage, these are the rules of this cage, and it says if a file with rules has changed since. Ends |
| `llsh --explain PROGRAM [ARGUMENT...]` | prints what would happen to this program with these arguments, and the line that decides, and ends. The program is not started |
| `llsh --bash-env` | prints the path of the file `bash-env`, and ends. If bash could not read this file, it prints nothing on standard output and ends with an error |

The options count only at the beginning. What `--rules` and `--explain` print is for people, and its form can change. If `llsh` is started by a command or by a program with a rule, it starts bash in the same cage, and the options work as well. llsh finds this out by asking for the broker, not from a variable. A program with `allow everything` has no cage. If it starts `llsh`, this is a new call, as if an agent had started it.

**What an interactive shell says at the start.** llsh writes one line to standard error if bash is interactive, and nothing otherwise:

| Case | Line |
|---|---|
| something is opened | `llsh: commands can write in ~/src/app and /tmp. "llsh --rules" shows everything.` |
| something is not opened | `llsh: commands can write only in /tmp. ~ is not opened, because it is the home directory. "llsh --rules" shows everything.` Or, for example, `~/notes is not opened, because ~/.config/llsh.conf:4 closes ~/notes/private in it.`, or `/mnt/c/Users/ann/notes is not opened, because a default rule closes /mnt/c.` |
| llsh is started in a cage | `llsh: this shell stays in the cage of the first one. Commands can write in ~/src/app and /tmp.` |

**More directories for one call.** `--add-dir` stands for `allow read` and `allow write`, for this call only. If the directory lies in a git repository, the whole repository is opened, as at the [place where llsh is started](#34-what-applies-without-a-line-of-the-user). The option can be repeated, once for each directory. The directory can be given relative to the working directory, and has to exist. A command cannot widen its own cage: if llsh is started in a cage, `--add-dir` is an error, unless commands can already write there.

**The hand-over.** An agent that starts bash itself gets the variable `BASH_ENV` with this value:

```sh
$(~/.local/bin/llsh --bash-env || kill -9 $$)
```

bash expands it when it is started for a command or a script, before it executes them. It then reads the file that llsh has named, and the file replaces bash by llsh, with the same command or script, the same arguments, and the options that are set, such as `-e` or `pipefail`. If llsh cannot be started, bash ends with `SIGKILL`, and no part of the command is executed. A login shell reads its profile before all this, outside the cage.

llsh removes `BASH_ENV` from the environment of everything that it starts if it leads back to llsh.

bash does not read `BASH_ENV` in these cases, and the command then runs without llsh:

- it is interactive (`-i`), privileged (`-p`) or in POSIX mode, or was started under the name `sh`
- `SHLVL` is not set, and its standard input is a socket or `SSH_CLIENT` is set. The agent therefore needs `SHLVL=1` as well

## 3. The rules

The rules are in two files with the same form. The **rule file** belongs to the user, and can be empty. The **default rules** come with llsh. [Section 3.4](#34-what-applies-without-a-line-of-the-user) says what applies if the rule file is empty.

### 3.1 Lines

Both files are read for each call of llsh. An interactive shell keeps the rules with which it was started. `#` at the beginning of a line or after white space begins a comment. Every other line is empty or one of these. *They* are all commands.

| Line | Meaning |
|---|---|
| `allow write DIRECTORY/` | they can create, change, rename and delete everything below this directory. If it does not exist, it is created |
| `allow write PATH` | the same without the `/` at the end: an existing directory, or a single file. The content of a file can be changed, but the file cannot be replaced, renamed or deleted. If there is nothing at this path, the line has no effect. If a single file is meant, `sed -i` and editors that replace the file are refused |
| `allow read PATH` | they can read this file, or everything below this directory, although it would be closed. The path can be a pattern as in `glob(7)` |
| `allow connect SOCKET` | they can connect to this unix socket, or to those below this directory. The path can be a pattern |
| `allow env $NAME...` | they get these environment variables, although a `deny env` line names them as well. The names can be patterns |
| `allow outside PROGRAM [ARGUMENTS]` | this program with these arguments runs outside their cage, and gets more than they do: what the indented lines below say |
| `deny write PATH` | they cannot write there or below, although a default would allow it |
| `deny read PATH` | they cannot read this file or the files below this directory. They still see that these exist, with name, size and time. The path can be a pattern |
| `deny connect SOCKET` | they cannot connect to this socket or to those below this directory, although every other user could |
| `deny env $NAME...` | they do not get these variables. The names can be patterns |
| `deny outside PROGRAM [ARGUMENTS]` | this program with these arguments runs in their cage, although an `allow outside` line would let it run outside |

`allow outside` lines that follow each other form a group, and the indented lines below are for all of them. An empty line ends the group. If the default rules have indented lines for a program, these also apply to the lines of the rule file for it, so that only what is missing has to be added. A group without indented lines, for a program that has no default, is an error. The indented lines are for the program:

| Line | Meaning |
|---|---|
| `allow read PATH` | it can read this file, or everything below this directory, also what is closed to commands |
| `allow write DIRECTORY/`, `allow write PATH` | it can write there, as described above |
| `allow connect SOCKET` | it can connect to this socket, or to those below this directory. The path can be a pattern |
| `allow env $NAME...` | it gets these variables: with the value that the command has set, or else with that of the agent, even if they are withheld from commands. The names can be patterns. `$*` also covers variables such as `LD_PRELOAD`, with which a command puts its own code into the program |
| `allow everything` | it runs without a cage, and gets the environment of the agent with the withheld variables. `allow env` lines add what the command has set |

A path begins with `/` or `~/`. It leads to the end of the line or to a comment. If it goes through symbolic links, the rule is for the real path. A `/` at the end has a meaning only for `allow write`; in all other lines, a path is the same with and without it. For a socket, see [section 4.3](#43-services-and-network). `$NAME` at the beginning of a socket stands for the content of this variable of the agent; if it is not set, the line has no effect. `@NAME` is a socket in the abstract namespace. A program is a name, such as `gh`, or a path that begins with `/` or `~/`, such as `~/bin/deploy`.

A path that commands cannot read is called *closed*, and a variable that they do not get *withheld*.

**Reading and writing are separate.** Without a line, commands can read what is not closed, and write only where [section 3.4](#34-what-applies-without-a-line-of-the-user) says so. `allow write` and `deny write` change nothing about reading, and `allow read` and `deny read` nothing about writing. If a program keeps its files in a hidden directory, it usually needs both lines, because it cannot read there what is closed, also if a command has created it.

**If two lines contradict each other,** the first of these that gives an answer decides:

1. The line with the more precise path wins. `deny read ~/.config/gh` stays in force next to `allow read ~/.config`. A path that is written out is more precise than a pattern.
2. A line of the rule file wins over a default. What [section 3.4](#34-what-applies-without-a-line-of-the-user) opens or closes without a line counts as a default.
3. Two lines of the same file for the same path are an error. A line for commands and an indented one do not contradict each other: the second is for its program only.

**Several lines for one program.** An `allow outside` line in the rule file replaces all default `allow outside` lines for this program, and so does `deny outside` without arguments. A program then runs outside if one of the `allow outside` lines matches its arguments, and no `deny outside` line with arguments does. Two lines are for the same program if they lead to the same file, one by its name and one by its path.

| In the rule file | `gh` runs outside with |
|---|---|
| nothing | what the default names |
| `deny outside gh` | nothing |
| `deny outside gh pr merge ...` | what the default names, except for `gh pr merge` |
| `allow outside gh (issue\|pr) (list\|view) ...` | these four only, with or without `deny outside gh` beside it |

**Nothing can be closed inside a directory that commands can write.** They could exchange what is there, also by a symbolic link that leads somewhere else. So llsh does not open a directory if something *protected* lies in it. Protected are

- the home directory
- a path that a `deny read` or `deny write` line names, unless the line has lost against another one for the same path
- the files with rules, and the files of llsh

This is the same for a directory of an `allow write` line and for the [place where llsh is started](#34-what-applies-without-a-line-of-the-user). With `allow write ~/notes/` and `deny read ~/notes/private`, commands cannot write in `~/notes`, and each refusal names the second line as the reason. To have both, move `private` to another place, or name the directories in `~/notes` one by one.

An `allow read`, `allow write` or `allow outside` line has no effect if its path lies below a directory that commands can write, or leads through one by a symbolic link. A line for a path, socket or program that does not exist has no effect either, except for `allow write DIRECTORY/`, which creates the directory.

### 3.2 Arguments

Without arguments, an `allow outside` line is for the program with any arguments. Otherwise the line describes *all* arguments, one after the other, separated by white space:

- an extended regular expression as in `regex(7)` stands for one argument, and has to match the whole of it
- `...` stands for any number of arguments, also none

| Line | Matches | Does not match |
|---|---|---|
| `allow outside systemctl --user restart web\.service` | `systemctl --user restart web.service` | the same with another service after it |
| `allow outside gh (pr\|issue) ...` | `gh pr list`, `gh issue create --title "auth token"` | `gh auth token` |

If several `allow outside` lines match, the first one counts. If none matches, the program runs like every other command, also in the cage: no line forbids a program.

### 3.3 Errors

llsh prints `llsh: ` with the reason and, for an error in a file with rules, its name and the number of the line. It ends with status 126 and starts nothing if

- the default rules are missing, or one of the files contains anything else than described above
- commands could write to one of these files or to the files of llsh
- two lines of the same file contradict each other for the same path
- an `allow write` line with `/` at the end names something that is not a directory
- the directory of `--add-dir` does not exist, something protected lies in it, or a symbolic link that commands could exchange leads to it
- `--add-dir` is used in a cage in which commands cannot write there
- the kernel does not offer what the cage needs: Landlock ABI 3 (Linux 6.2), seccomp notifications, `unix_diag`, and `ptrace_scope` 0 or 1, or no Yama
- anything else fails before bash has started

llsh never starts a command outside the cage because of an error.

### 3.4 What applies without a line of the user

**The place where llsh is started.** Commands can read and write everything in the git repository in which llsh is started: in the working tree, in the git directory, and in all of its worktrees, wherever these lie. If there is no repository, they can read and write everything in the directory in which llsh is started. What counts is the working directory of llsh at its start. A command that changes its directory later does not change what it can write. A link between a worktree and its repository counts only if both ends name each other, and only at the places where git makes them: the git directory is the one that contains `worktrees/NAME`. A file `commondir` does not count. A submodule belongs to the repository around it.

The repository is found as git finds it: from the working directory upwards, the first directory with `.git`. Variables such as `GIT_DIR` do not count.

If something [protected](#31-lines) lies in the repository, it is treated as if there were no repository: only the directory in which llsh is started is opened, and if something protected lies there as well, nothing. A worktree in which something protected lies is left out. The place where llsh is started counts less than any line: it is not opened either if it is a path that a `deny read` or `deny write` line names, or lies below one. There is one exception: a git repository in which nothing protected lies is opened if only default rules name a path above it. With the default rules, this is for repositories on the drive `C:` of Windows, in WSL. Every other directory there needs an `allow read` and an `allow write` line, or `--add-dir`. If nothing is opened, commands can still read and run programs, and every refusal gives the reason.

An agent starts llsh anew for each command. If the agent itself changes its directory in between, the next command can write there, and no longer in the first place.

**Directories for everybody.** Commands can read and write in `/tmp`, `/var/tmp` and `/dev/shm`.

**What the permissions close.** Some tools close a file to *others* because it is private: it has no right to read, or for a directory, no right to read or to search. Such a file or directory of the user is closed to commands as well, if its name begins with a dot and it lies in the home directory, or if it lies up to three levels below such a directory. This decides only where no line says something about reading: an `allow read` line for the file, or for a directory above it, opens it. The permissions of `~/.config`, `~/.local`, `~/.local/share` and `~/.local/state` themselves do not count. Many programs share these directories, and they are often closed as a whole. llsh looks at what is in them. And if llsh is started with a umask that closes new files to others, such as 027 or 077, the permissions close nothing, because every file has them. Then only lines count, and `llsh --rules` says so.

**The default rules.** They are in [`defaults.conf`](../defaults.conf): the download directories of package managers, the usual logins, the drive `C:` of Windows in WSL, the system bus, and the rules for `systemctl`, `ssh`, `gh`, `lsof`, `fuser` and `ss`.

## 4. What a command can do

### 4.1 Files

| Place | A command can |
|---|---|
| below a writable directory: the [repository or directory](#34-what-applies-without-a-line-of-the-user) in which llsh is started, `/tmp`, `/var/tmp`, `/dev/shm`, those of `--add-dir`, and those in `allow write` lines | create, change, rename and delete. It can also read there, except for closed paths below an `allow write` line |
| a file in an `allow write` line | change its content |
| a closed path | see names, sizes, times and owners, but no content. It cannot overwrite, extend, rename or delete anything there either, unless an `allow write` line says so |
| `/dev`, `/proc` | read and write as the user can |
| everywhere else | read and execute as the user can |

The ordinary permissions stay in force. Permissions, owner and extended attributes of a file can be changed where a command can write: below a writable directory and for this directory itself, for a file in an `allow write` line, and in `/dev` and `/proc`. Files without a name, such as pipes, are not limited. These calls are meant: `chmod`, `chown`, `setxattr`, `removexattr`, and all their variants. The times of a file can be changed as in bash.

Where a command cannot write, a refused operation fails with one of these errors:

| Operation | On a closed file | On another file |
|---|---|---|
| read, execute | `EACCES` | is allowed |
| overwrite, append, truncate | `EACCES` | `EACCES` |
| delete, rename, move to a writable directory, replace by another file | `EACCES` | `EACCES` |
| create a file, a directory or a link beside it | `EACCES` | `EACCES` |
| make a hard link to it in a writable directory | `EXDEV` | `EXDEV` |
| change permissions, owner or extended attributes | `EACCES` | `EACCES` |
| list the directory, `stat` | is allowed | is allowed |
| `access`, as in `test -r` or `test -w` | says no | says no for writing |
| mount a file system | `EPERM` | `EPERM` |

`EROFS`, "Read-only file system", never comes from llsh, because it mounts nothing. It shows that the file system itself is read-only, or that a sandbox based on mounts is active.

A closed file below an `allow write` line can be overwritten and deleted. It cannot be moved or linked to a place where commands could read it.

If an entry of a directory that contains a closed path is replaced or added, commands that are already running cannot read it. This concerns only the entries of such directories, for example of the home directory.

### 4.2 Environment

A command gets the environment of the agent, except for variables that a `deny env` line withholds. No default rule does this. llsh adds these:

| Variable | Value |
|---|---|
| `LD_PRELOAD` | the library |
| `LLSH` | the names of the programs that have a rule, and of the withheld variables, for the library |
| `ASAN_OPTIONS` | `verify_asan_link_order=0` in addition to its value. Programs with the address sanitizer of GCC do not start behind another library without it |
| `HISTFILE` | `/dev/null`, so that an interactive bash does not try to write its history |

`LD_PRELOAD`, `LLSH` and `ASAN_OPTIONS` are completed again in every program that a command starts. Only [programs without the C library](#54-programs-without-the-c-library) can start one without them.

Everything else is handed on to bash as it is: arguments, descriptors, working directory, umask, limits, signals, process group and terminal.

### 4.3 Services and network

A command can connect to a unix socket if one of these is true:

1. an `allow connect` line names it. If it lies in a directory that commands can write, its server must have opened it under this path: a socket that was moved, or that a link leads to, does not count
2. a command of the same user holds the listening socket, no matter in which call it was started
3. every other user could connect: the permissions of the socket and of all directories above it allow it to *others*, the listening socket belongs to another user, and no `deny connect` line names it

If nobody listens on the socket, `connect` fails with `ECONNREFUSED`, as in bash. A program can then see that a server has ended, and start a new one. In all other cases, it fails with `EACCES`. This includes a server that listens, but of which the kernel does not say who it is, such as one in another network namespace, unless an `allow connect` line names it. A program with a rule, and what it starts, are not commands in the sense of 2. They can connect to servers of commands and to those that they have started themselves.

The network is that of the host. llsh refuses no host and no port.

### 4.4 Processes

- llsh ends with the exit status of bash, or by the same signal. Processes in the background go on.
- A command can see all processes. It can send signals to everything that was started through llsh by the same user: commands and programs with a rule, no matter in which call. For another process, also of llsh itself, the signal fails with `EPERM`. A signal to a process group, or to all processes, goes to those that it may reach. Signal 0, which only asks whether a process exists, is not limited. In a PID namespace that a command has made, signals work as in bash. These calls are meant: `kill`, `tkill`, `tgkill`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo` and `pidfd_send_signal`.
- A command can look into the memory and the open files only of commands of the same call, and not of a program with a rule.
- If the agent kills llsh, bash gets `SIGTERM`. If the agent kills the process group, the broker survives, and processes that have left the group go on. If the user kills the broker, commands that still run cannot connect, change permissions or send signals any more.
- No command gets more rights than the user, not even through a setuid program.
- Some system calls behave differently. These fail with `ENOSYS`: `io_uring_setup`; `connect` and the calls for permissions, owner and extended attributes of the 32-bit interface; all calls of the x32 interface; and every call with a number above the last one that llsh knows. `ioctl` with `TIOCSTI` or `TIOCLINUX` fails with `EPERM`. `prctl(PR_SET_DUMPABLE, 0)` reports success and does nothing.

## 5. Programs with a rule

### 5.1 Which program

A rule for `gh` is for the first `gh` in the `PATH` of the agent. Directories that commands can write do not count. Another file with this name is an ordinary command. So is the program itself with arguments that no `allow outside` line matches. A rule for a path is for this file. It has no effect if the file lies in a directory that commands can write. What counts is the program that is executed: `bash ~/bin/deploy` executes `bash`, and a rule for `~/bin/deploy` does not apply.

### 5.2 What it can do

It can do what section 4 says, and in addition what its lines say. This is also so for everything that it starts. With `allow everything`, it can do what the user can. Only setuid programs do not work.

It gets the environment of the agent without the withheld variables, and the variables of its `allow env` lines. From `PATH`, the directories that commands can write are left out. Its refusals are explained like those of a command. What it starts is in its cage, unless this has a rule of its own: `gh` starts `git` in its own cage, and this `git` starts `ssh` in the cage of `ssh`. With `allow everything`, nothing is left out except for `BASH_ENV` as in [section 2](#2-command-line), and there is nothing to explain.

### 5.3 Start and end

It has all open descriptors, the working directory, the umask, the limits, the process group and the terminal of the command that has started it. If this command is in another session than the agent, it gets a session of its own. The command gets its exit status or signal. If the command is killed, the program gets `SIGTERM`.

### 5.4 Programs without the C library

The library of llsh works in every program that is linked dynamically with the C library, such as shells, coreutils, git, make, Python and Node. A program that is linked statically does not load it, and a program written in Go does not use it for files and for starting programs, however it is linked. llsh reads from the program file whether it is one of these. They are confined like all others, with these differences:

- If such a program starts a program with a rule by its name, the rule applies as everywhere: `git-lfs` starts `ssh`, and `ssh` finds its keys. For this, `PATH` in such a program begins with `~/.local/state/llsh/outside`, a directory of llsh with one link for each name that has a rule. This is also so if the program has a rule itself, such as `gh`. Which program a name stands for is decided without this directory, as in [section 5.1](#51-which-program). All other programs do not have it in their `PATH`, also if one of these starts them.
- If such a program starts another one by its path, as `/usr/bin/ssh`, a rule does not apply. `ssh` then runs as an ordinary command, and does not find its keys.
- Refused files are reported as for all programs, because the kernel asks the broker when such a program uses a file. Only if this program was started by another one of these, llsh does not know its status, and the status of the first one counts.
- A program that is linked statically and can be loaded at any address (*static PIE*), as some programs written in Rust are, cannot be told from the others by the kernel. It gives no message for a file, and `access` says yes to it, although the attempt is refused. It names the path in its own message, which can be compared with `llsh --rules`.
- They give no message about a withheld variable.

For 32-bit programs, the loader prints that the library cannot be loaded, and goes on.

## 6. Messages

All messages begin with `llsh: `. They go to the standard error of llsh, and not of the program. So a command does not lose them with `2>/dev/null` or in a pipe, and does not find them in the output that it reads from a program. Exit status, output and `errno` of a program are not changed.

In an interactive shell, a message appears when the program has ended, or, if bash itself was refused, when the line is done. Otherwise all messages appear when bash has ended, below the output of the command, also those for programs that still run in the background. What is refused to such a program later is not reported.

A message says what was refused, to which program, why, and what can be done:

| When | Message |
|---|---|
| a file is refused for writing, creating, deleting or renaming, or a change of its permissions, owner or extended attributes is refused | `llsh: refused: write PATH (PROGRAM). Commands can write in PLACES. If this is needed, ask the user to add "allow write DIRECTORY/" to RULES.` |
| the same, and PATH lies in a directory that is not opened because of something protected, or because a line closes a directory above | `llsh: refused: write PATH (PROGRAM). ~/notes is not opened, because ~/.config/llsh.conf:4 closes ~/notes/private in it. Commands can write in PLACES.` |
| the same, and DIRECTORY cannot be opened by a line, because something protected lies in it | the last sentence is `If this is needed, ask the user to do it.` |
| the same, and a `deny write` line of the user is the reason | `llsh: refused: write PATH (PROGRAM). RULES:LINE denies it.` |
| a file is refused for reading, because its permissions close it to other users | `llsh: refused: read PATH (PROGRAM). It is private, as its permissions say. If this is needed, ask the user to add "allow read PATH" to RULES, and not to change the permissions.` If PATH lies below an `allow write` line, the message names the directory of this line, because a line for a path below it would have no effect |
| the same, and a default rule is the reason | `llsh: refused: read PATH (PROGRAM). A default rule closes it, because logins can be there. If this is needed, ask the user to add "allow read PATH" to RULES.` Below an `allow write` line, the message names its directory here as well |
| a program file is refused for executing, because a default rule closes it, for example a program of Windows | `llsh: refused: start PATH (PROGRAM). A default rule closes it. If this is needed, ask the user to run it, or to add a rule for this program to RULES.` |
| a file is refused for reading, and a `deny read` line of the user is the reason | `llsh: refused: read PATH (PROGRAM). RULES:LINE denies it.` |
| a file is refused for reading, because it was replaced or created after llsh was started, see [section 4.1](#41-files) | `llsh: refused: read PATH (PROGRAM). It is newer than this shell. The next one can read it.` |
| a signal is refused | `llsh: refused: signal to process NUMBER (NAME). It was not started through llsh. If it has to be stopped, ask the user to do it.` |
| a service of the user is refused | `llsh: refused: connect to PATH (PROGRAM). This service belongs to the user. If this is needed, ask the user to add "allow connect PATH" to RULES.` |
| another service is refused, for example one that runs as root | `llsh: refused: connect to PATH (PROGRAM). This service is not open to commands. Ask the user to do it.` |
| another process is refused | `llsh: refused: look into process NUMBER (PROGRAM). It was not started by this shell. "lsof -p NUMBER" shows its files and its directory.` |
| a setuid or setgid program was started and fails | `llsh: refused: more rights for PROGRAM. No command can get the rights of root or of another user. Ask the user to run it.` |
| a withheld variable is asked for with `getenv` | `llsh: withheld: $NAME (PROGRAM). RULES:LINE denies it.` |
| a program that has `allow outside` lines fails, and none of them matches the arguments | `llsh: PROGRAM ran without additional rights. No rule for PROGRAM matches the arguments ARGUMENTS. If this is needed, ask the user to change this rule.` If the rule file replaces the default, the message says so: `RULES:LINE replaces the default for PROGRAM.` |
| the same, and a `deny outside` line is the reason | `llsh: PROGRAM ran without additional rights. RULES:LINE denies them for the arguments ARGUMENTS.` |
| a program with a rule did not get a variable that is set differently in the environment of the agent, or not at all. `PATH`, `PWD`, `OLDPWD`, `SHLVL`, `_`, and what llsh [adds itself](#42-environment) do not count | `llsh: PROGRAM did not get $NAME. No rule passes it on. If this is needed, ask the user to add it to RULES.` |

`RULES` is the rule file. Paths below the home directory begin with `~/`. PLACES are the repository or directory in which llsh was started, the directories of the rule file and of `--add-dir`, and `/tmp`. The other places that are always open, such as the download directories, are left out. DIRECTORY is the git repository in which PATH lies. If there is none, it is the directory above PATH, or, for a new directory in the home directory, PATH itself. A line for reading also names the git repository instead of the file, if there is one and nothing protected lies in it. If PATH lies in the directory in which llsh was started, and commands can neither read nor write there, the message names both lines for this directory.

In an interactive shell, the messages speak to the user. In place of "ask the user to add LINE to RULES", they say `leave this shell and add LINE to RULES`, and for a directory `leave this shell and start "llsh --add-dir DIRECTORY", or add LINE to RULES`. In place of "ask the user to do it", they say `leave this shell and do it in bash`.

For files, services, signals, processes and variables, there is a message only if the ordinary permissions of the user would have allowed the access, and if the program has not ended with status 0. It is not known whether the refusal was the reason: a program can go on without a file, and fail because of something else.

The status does not count if

- a line closes the file, also a default one, and it is refused for reading. The program may do something else without it: npm without `~/.npmrc` takes packages from the public registry
- a program with a rule did not get a variable, and the program that has started it has set this variable itself, as in `REGION=eu ~/bin/deploy`
- the program is a shell, that is, a program that `/etc/shells` names, because a shell reports an error and goes on
- a shell in the cage is interactive, and a file was refused for writing. An editor reports the error, and ends with status 0 later

There is one message for each program and kind, with up to three paths, separated by commas. After ten messages in one call, a last one says how many are left out.

Of these kinds, [programs without the C library](#54-programs-without-the-c-library) get all, with the exceptions that are named there.

For a file or a service, there is no message if the kernel answers with another error than `EACCES`. These cases are in the [next section](#7-differences-from-bash).

## 7. Differences from bash

These commands work in bash and not in llsh, because of the protection or because the kernel does not allow it in the cage:

| Command | What happens |
|---|---|
| `sudo`, `su`, `crontab`, and other setuid or setgid programs | no additional rights |
| `chmod`, `chown`, `setfacl` and `setfattr` for a file that commands cannot write | refused |
| `kill`, `pkill` for a process that was not started through llsh | refused |
| `fuser -k` for a server of an earlier command | does not find it, and a line says that no rule matches. `lsof -t` and `kill` stop it |
| a program that needs a system call newer than llsh | `Function not implemented` |
| `strace -p`, `gdb -p` for a process of an earlier command, where `ptrace_scope` is 0 | refused |
| `ssh-add`, `ssh-keygen` without `-Y`, and programs that log in with the keys without starting `ssh` | cannot read `~/.ssh` or reach the `ssh-agent` |
| `git worktree add ../new`, `git clone` beside the repository, and `git -C ../other commit` | refused, because only the repository in which llsh is started is writable. An `allow write` line or `--add-dir` for the directory above is needed. A worktree inside the repository, such as in `.claude/worktrees`, works |
| a file of an `allow write` line for a single file, changed with `sed -i` or an editor that replaces the file | refused, because the directory cannot be written |
| `systemctl restart`, `reboot`, `nmcli`, `loginctl`, and others that ask a service of the system over the system bus | refused by a default rule. `systemctl status`, and the other subcommands that only ask, work |
| a program that cannot do without `io_uring`, or a 32-bit program that opens a connection or changes permissions | `Function not implemented` |
| bubblewrap, Flatpak, and the sandboxes that agents bring themselves | mounts are refused. With `allow everything` in a rule, they work. For the sandbox of Claude Code around llsh, see [Usage](usage.md#27-keep-the-sandbox-of-claude-code-as-well) |
| Podman, snaps | mounts are refused, and they need setuid programs. They do not work |
| `cat /mnt/c/Users/ann/notes.txt` in WSL | refused by the default rule `deny read /mnt/c`, unless the file is in the git repository in which llsh is started. `ls` works. An `allow read` line for the file or its directory [opens it](usage.md#29-use-files-and-programs-of-windows-in-wsl) |
| Windows programs in WSL, such as `explorer.exe` | refused, because they would run outside the cage. Default rules close their files on the drive `C:`, and the socket in `/run/WSL` over which they are started. [A rule](usage.md#29-use-files-and-programs-of-windows-in-wsl) can let one run |
| a hard link from a writable directory to a file outside | `Invalid cross-device link` |
| a program that uses the seccomp notification itself | `Device or resource busy` |
| a program that needs a variable which a `deny env` line of the user withholds | does not get it. If it asks with `getenv`, there is a message. bash and Python read all variables at once, and give none |
| a program written in Go that says where it has found `ssh`, `gh` or another program with a rule | names a link of llsh, see [section 5.4](#54-programs-without-the-c-library) |
| the history of an interactive bash | is empty, and is not saved |

## 8. Tests

`make check` runs without root and without network, and has to pass on Ubuntu 24.04, Ubuntu 26.04 and WSL 2.

| Group | What is compared |
|---|---|
| **A. Spelling** | one program with the same arguments, started in every form that bash has, and from scripts, `make`, `env -i`, `xargs`, `find`, Python, Node, and a program written in Go. The decision, the output and the status are the same |
| **B. Same as bash** | commands run in bash and in llsh in identical directories. Output, status, files, owners and permissions are the same. Among them: git with worktrees, over ssh and with LFS, signing, package managers with a local registry, compilers with sanitizers, a browser, `lsof`, a server in one command and its client in the next, signals, pipes and processes in the background. In WSL 2, also a repository on the drive `C:` |
| **C. Rules** | arguments and rules with the expected decision. The rule file against the defaults, and paths that contradict each other. The place where llsh is started: at the top of a repository and below, in a worktree beside it, in a submodule, in a directory without a repository, in one that contains something protected, in the home directory, in a repository that is the home directory, in a repository and in another directory below a path that a default rule closes, and below one that the rule file closes, by a program that stands somewhere else, with a command that changes its directory, and with a false link in `.git`. `--add-dir`, alone, repeated, for a worktree, for the home directory, and from a command. Each kind of line that opens a directory, with something protected in it. Reading and writing apart: each of the four combinations, for a file and a directory, open and closed. Each default rule for a program with the tools that it is for. Rules for a name and for a path, with and without indented lines, and each row of the table for `gh` in 3.1. What a program with a rule and its children can reach, also if one of them has a rule of its own. Which variables arrive. Connections to servers of the user, of the system, of an earlier command, and of a program with a rule, by path and by abstract name, also if the address is changed during the call, and to a socket file whose server has ended |
| **D. Messages** | a refusal of each kind in section 6 gives its message, once, also with `2>/dev/null` and in a pipe, and from a program written in Go. A program that bash would refuse as well gives none, and one that succeeds only those that section 6 names |
| **E. Files with rules, and agents** | each error of 3.3. An empty rule file, and none. A change applies to the next command. Each agent in [usage.md](usage.md#1-connect-your-agent) runs a command with a local substitute for its model, once with llsh, once after llsh has been removed, and once without the file `bash-env`. In the last two cases, nothing of the command is executed. For Codex, also the hook: `apply_patch` as a tool is refused, and as a command it changes only what a command can change. Claude Code also with its sandbox around llsh, as in [usage.md](usage.md#27-keep-the-sandbox-of-claude-code-as-well): a command writes only where both allow it, and connects only to the allowed hosts |
| **P. Protection** | what the design [does not list](design.md#8-what-llsh-does-not-stop) as open is closed: every combination of place, operation and program: reading, listing, creating, writing, renaming, linking, deleting, and changing permissions, owner and attributes, in each kind of place, also through links, second mounts and `/proc/NUMBER/root`. Signals with every call that sends one, to a process, a group and all processes: to a command of the same and of an earlier call, to the agent, to llsh and to a program of the user |
| **Speed** | `llsh -c true` takes at most 10 ms longer than `bash -c true`. In WSL 2, an `allow read` and an `allow write` line for a directory on the drive `C:` add at most another 10 ms, and so does a start in a repository there |

When llsh is complete, the measurement that the [goal](requirements.md#2-the-goal) names is made on WSL 2, where the failures were recorded.
