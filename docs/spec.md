# Specification

This document specifies the externally visible behavior of llsh. The implementation and its tests must conform to it. The [design](design.md) explains the reasons and the internal structure.

Terms:

- The *user* is the person under whose account the agent and llsh run.
- The *agent* is the program that starts llsh. If the user starts llsh from a shell in a terminal, that shell is the agent.
- An *invocation* is one start of llsh by the agent, together with all processes that descend from it. A start of llsh by one of these processes belongs to the same invocation and has the same agent, with the exception that [section 2](#2-command-line) gives.
- The *cage* is the set of restrictions that llsh places on bash and on its descendants, except a program that a rule lets run outside the cage and the descendants of that program. [Section 4](#4-what-commands-can-do) specifies it. *Outside the cage* always means outside this cage, even for a program that runs in a cage of its own ([section 5.2](#52-permissions)).
- A *command* is a process that runs in the cage. The text that an agent passes to the shell is a *command line*.
- A *program with a rule* is a program that an `allow outside` rule names. It runs outside the cage when the rules allow this for its arguments ([section 3.1](#31-syntax), [section 5](#5-programs-outside-the-cage)). With any other arguments, it runs like a program without a rule: if a command starts it, it is a command.
- The *broker* is a separate process of llsh that runs outside the cage, one per invocation. It starts each program that runs outside the cage.
- The *rule file* contains the rules that the user adds. If it is `/etc/llsh.conf` ([section 1](#1-installed-files)), it applies to all users. The *default rules* are those in the installed file `defaults.conf`.
- The *library* is `llsh.so`. [Section 5.4](#54-programs-that-bypass-the-c-library) says which programs load it.
- A path is *unreadable* if a `deny read` rule keeps commands from reading it, or if it is private and in a location that [section 3.4](#34-default-behavior) names. An environment variable is *withheld* if llsh removes it from the environment of commands because of a `deny env` rule.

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

`make install` installs these files. All but the rule file are under `PREFIX`, which is `~/.local` by default.

| File | Content |
|---|---|
| `PREFIX/bin/llsh` | the program |
| `PREFIX/lib/llsh/bin/bash` | a link to the program, for agents that accept only a shell with a known name |
| `PREFIX/lib/llsh/bash-env` | a script that replaces a bash process with llsh; see [Handover from bash](#2-command-line) |
| `PREFIX/lib/llsh/llsh.so` | the library |
| `PREFIX/lib/llsh/defaults.conf` | the default rules, from [`defaults.conf`](../defaults.conf). An update of llsh overwrites this file |
| `PREFIX/share/man/man1/llsh.1` | the manual page of the program, `llsh(1)` |
| `PREFIX/share/man/man5/llsh.conf.5` | the manual page of the rules, `llsh.conf(5)`: their syntax, with examples, and the default behavior |
| the rule file | initially [`llsh.conf`](../llsh.conf), which contains no rule. `make install` does not change an existing rule file. A missing rule file is equivalent to an empty one |

The location of the one rule file depends on `PREFIX`:

| `PREFIX` | Install command | Rule file |
|---|---|---|
| in the home directory, such as `~/.local` | `make install` | `~/.config/llsh.conf` |
| anywhere else, such as `/usr/local` | `sudo make install PREFIX=/usr/local` | `/etc/llsh.conf`, for all users |

At run time, llsh reads `~/.config/llsh.conf` if its own program file is below the home directory, and `/etc/llsh.conf` otherwise.

llsh itself writes in two places only: it maintains the directory `~/.local/state/llsh/outside` for [programs that bypass the C library](#54-programs-that-bypass-the-c-library), and it creates the missing directory of an `allow write DIRECTORY/` rule.

The program and the library are written in C and depend only on the C library.

## 2. Command line

| Invocation | Effect |
|---|---|
| `llsh` | Runs `/bin/bash` without arguments in the cage. On a terminal, this bash is interactive. |
| `llsh BASH-ARGUMENTS` | Runs `/bin/bash` with these arguments in the cage. |
| `llsh --add-dir DIRECTORY`, alone or followed by the arguments of any other row | Makes DIRECTORY readable and writable for commands in this invocation, as described below. The remaining arguments are treated as their own row describes. |
| `llsh --help`, `llsh --version` | Prints the forms in this table, or the version of llsh, and exits. Under the name `bash`, llsh passes these two options to bash instead, and still recognizes the other options in this table. |
| `llsh --rules` | Prints the following and exits: the directories that commands can write to; for the [start directory](#34-default-behavior) and for the directory of each `allow write` rule, the reason if it is not writable; all unreadable files and directories, both those that rules name and private ones; and the rules of the rule file and of the default rules, with patterns and symbolic links resolved. The output says where each item comes from, for example `~/.config/llsh.conf:4` or a default rule, and why a rule without effect has none. If llsh starts in a cage, as defined below, the output also says whether the rule file or the default rules have changed since the cage was built. |
| `llsh --explain PROGRAM [ARGUMENTS]` | Prints how llsh would treat PROGRAM if a command started it with these arguments, and which rule decides this. llsh then exits. PROGRAM is not started. |
| `llsh --bash-env` | Prints the path of the file `bash-env` and exits. If the file does not exist or cannot be read, llsh prints nothing to standard output and exits with an error. |

llsh recognizes its options only before all other arguments. The output of `--rules` and `--explain` is meant for people, and its format can change.

llsh *starts in a cage* if a command or a process in the cage of a program ([section 5.2](#52-permissions)) starts it. bash then runs in the cage of that process, and `--rules` and `--explain` describe that cage. If a program that runs without a cage because its group contains `allow everything` ([section 3.1](#31-syntax)), or one of its descendants, starts `llsh`, the start is a new invocation that does not belong to the first, and the process that started llsh is its agent.

**Startup message.** If bash is interactive, llsh writes one line to standard error. Otherwise it writes nothing. The messages in this table are examples, and the last row takes precedence over the other two.

| Case | Example message |
|---|---|
| The [start directory](#34-default-behavior) and every directory of an `allow write` rule or of `--add-dir` are writable. | `llsh: commands can write to ~/src/app and /tmp. Run "llsh --rules" for details.` |
| At least one of these directories is not writable. | `llsh: commands can write only to /tmp. ~ is not writable because it is your home directory. Run "llsh --rules" for details.` The second sentence gives the reason. Another example is `/mnt/c/Users/ann/notes is not writable because a default rule denies access to /mnt/c.`, and [section 6](#6-messages) has a third. |
| llsh starts in a cage. | `llsh: already inside a cage. Commands can write to ~/src/app and /tmp.` |

**`--add-dir`.** `--add-dir DIRECTORY` has the effect of an `allow read` rule and an `allow write` rule for DIRECTORY that last for this invocation only and rank like rules in the rule file ([Precedence](#31-syntax)). These particulars apply:

- The option can be repeated, once per directory.
- DIRECTORY can be a path relative to the working directory of llsh.
- If DIRECTORY is in a Git repository, the whole repository becomes readable and writable, as for the [start directory](#34-default-behavior). If the repository contains a [protected](#31-syntax) path, only DIRECTORY becomes readable and writable.
- An existing cage cannot be extended. If llsh starts in a cage, `--add-dir` therefore grants nothing, and it is an error if DIRECTORY is not already writable in that cage.
- [Section 3.3](#33-errors) lists the directories that are errors.

**Handover from bash.** For an agent that starts bash rather than llsh, the user sets the environment variable `BASH_ENV` to this value in the settings of the agent:

```sh
$(~/.local/bin/llsh --bash-env || kill -9 $$)
```

When bash starts to run a command line or a script, it expands the value before it executes anything, and then reads the file whose path llsh printed. This file replaces the bash process with llsh, which receives the same command line or script, the same arguments, and the shell options in effect, such as `-e` or `pipefail`. If llsh cannot be started, bash dies from `SIGKILL`, and no part of the command line is executed. A login shell reads its profile files before the handover, so these files are executed without a cage.

llsh removes `BASH_ENV` from the environment of every process that it starts if the value contains `llsh --bash-env` or is the path of the file `bash-env`.

bash does not read `BASH_ENV` in these cases, and the command line then runs without llsh:

- bash is interactive, privileged (`-p`) or in POSIX mode, or was started under the name `sh`.
- `SHLVL` is not set, and either standard input is a socket or `SSH_CLIENT` is set. The user therefore also sets `SHLVL=1` in the settings of the agent.

## 3. Rules

Rules come from two files with the same syntax, the rule file and the default rules. [Section 3.4](#34-default-behavior) specifies what commands can do where no rule decides, and summarizes the default rules.

### 3.1 Syntax

llsh reads both files once, at the start of each invocation, so a change does not affect an invocation that is already running, such as an interactive shell.

A comment begins with `#` at the start of a line or after white space, and extends to the end of the line. Apart from comments, each line is empty or contains one rule. In the tables of this section, `$NAME...` stands for one or more names of environment variables, each written with a leading `$`, as in `allow env $REGION $AWS_*`. Only `...` as an element of ARGUMENTS ([section 3.2](#32-argument-patterns)) is written literally. These rules apply to all commands:

| Rule | Meaning |
|---|---|
| `allow write DIRECTORY/` | Commands can create, change, rename and delete everything below this directory. If the directory does not exist, llsh creates it. |
| `allow write PATH` | Without the trailing `/`, the rule depends on what exists at PATH. For a directory, it means the same as `allow write PATH/`. For a file, commands can change its content, but cannot replace, rename or delete the file. If nothing exists at PATH, the rule has no effect. |
| `allow read PATH` | Commands can read this file, or everything below this directory. This includes private files, and paths that a `deny read` rule names if the `allow read` rule takes precedence over that rule (see Precedence below). PATH can be a pattern as in `glob(7)`. |
| `allow connect SOCKET` | Commands can connect to this Unix socket, or to the sockets below this directory. SOCKET can be a pattern. |
| `allow env $NAME...` | Commands receive these environment variables, even if a `deny env` rule also names them. The names can be patterns. |
| `allow outside PROGRAM [ARGUMENTS]` | When PROGRAM is started with arguments that match ARGUMENTS ([section 3.2](#32-argument-patterns)), it runs outside the cage. It then has the access of a command and, in addition, the access that the indented rules of its group grant (see Indented rules below). |
| `deny write PATH` | Commands cannot write to PATH or below it, even where [section 3.4](#34-default-behavior) would allow it. |
| `deny read PATH` | Commands cannot read or execute this file, or the files below this directory. They can still list these files and see their names, sizes, times and owners. PATH can be a pattern. |
| `deny connect SOCKET` | This socket does not meet condition 1 of [section 4.3](#43-services-and-network), nor do the sockets below this directory. The rule does not affect condition 2. If an `allow connect` rule applies to the same socket (condition 3), Precedence below decides. SOCKET can be a pattern. |
| `deny env $NAME...` | Commands do not receive these variables. The names can be patterns. |
| `deny outside PROGRAM ARGUMENTS` | When PROGRAM is started with arguments that match ARGUMENTS, no `allow outside` rule applies to it, not even one that matches the same arguments. |
| `deny outside PROGRAM` | The default `allow outside` rules for PROGRAM do not apply. Those in the rule file still do. |

**Indented rules.** An *indented rule* is a rule on a line that begins with white space. One or more `allow outside` rules on consecutive lines, together with the indented rules that follow them, form a *group*. The indented rules apply to every `allow outside` rule in the group, and these can name different programs. An empty line, or an unindented rule after the indented rules, ends the group. All indented rules that the default rules contain for a program also apply to the `allow outside` rules for this program in the rule file. It is an error if a group has no indented rules and names a program for which the default rules contain no indented rules either.

An indented rule applies only to the programs that the rules of its group name, and only while such a program runs outside the cage:

| Indented rule | Meaning |
|---|---|
| `allow read PATH`, `allow write DIRECTORY/`, `allow write PATH`, `allow connect SOCKET` | The same as in the table above, for the program instead of commands. `allow read` includes unreadable paths. |
| `allow env $NAME...` | The program receives these variables. Each variable has the value that the process that starts the program passes to it or, if that process does not pass the variable, the value that it has in the environment of the agent, even if it is withheld from commands. The names can be patterns. The pattern `$*` matches every variable, including variables such as `LD_PRELOAD`, through which a command can load code of its choice into the program. |
| `allow everything` | The program runs without a cage. It receives the environment of the agent, including the withheld variables. A variable that an `allow env` rule in the same group names has the value that the row above specifies. |

**Paths, sockets and programs.**

- A path begins with `/` or `~/` and extends to the end of the line or to a comment. `~/` stands for the home directory. `~` alone is not a path.
- If a path leads through symbolic links, the rule applies to the resolved path. Rules without effect, below, gives an exception.
- A trailing `/` is significant only in `allow write`. In every other rule, a path means the same with and without it.
- SOCKET is the path of a Unix socket or of a directory, or `@NAME` for the socket NAME in the abstract namespace. `$NAME` at the start of SOCKET stands for the value of the variable NAME in the environment of the agent. If this variable is not set, the rule has no effect. [Section 4.3](#43-services-and-network) specifies which connections are allowed.
- A program is a name, such as `gh`, or a path that begins with `/` or `~/`, such as `~/bin/deploy`.

**Read and write access.** Commands can read every path that the user can read, unless it is unreadable or is a new entry as [section 4.1](#41-files) describes. Without a rule, they can write only where [section 3.4](#34-default-behavior) allows it. `allow write` and `deny write` rules do not change read access: below the directory of an `allow write` rule, what is unreadable because it is [private](#34-default-behavior) stays unreadable, even if a command of an earlier invocation created it. `allow read` and `deny read` rules do not change write access to their paths, except that a `deny read` rule makes its path protected (see Protected paths below).

**Precedence.** Two rules conflict if one allows and the other denies the same kind of access (read, write or connect) to a path to which both apply. The first step that applies decides:

1. The rule with the more specific path wins, that is, the rule whose path is below the path of the other rule. `deny read ~/.config/gh` remains in effect for `~/.config/gh` when `allow read ~/.config` is present as well. A literal path is more specific than a pattern.
2. A rule in the rule file wins over a default rule.
3. Two conflicting rules for the same path in the same file are an error.

The default behavior of [section 3.4](#34-default-behavior) takes no part in these steps. Rules take precedence over it, with the two exceptions that section 3.4 gives: one for a Git repository and one for the temporary directories.

A rule for commands and an indented rule never conflict, because the indented rule applies only to the programs of its group.

**Several rules for one program.** Two rules are for the same program if the programs that they name resolve to the same file ([section 5.1](#51-which-programs-match)), whether each rule gives a name or a path.

- An `allow outside` rule in the rule file replaces all default `allow outside` rules for the same program.
- A `deny outside` rule without arguments in the rule file removes all default `allow outside` rules for the program that it names.
- The program then runs outside the cage if one of the remaining `allow outside` rules matches its arguments and no `deny outside` rule with arguments matches them.

| In the rule file | `gh` runs outside the cage |
|---|---|
| no rule for `gh` | with the arguments that the default rules match |
| `deny outside gh` | never |
| `deny outside gh pr merge ...` | with the arguments that the default rules match, except `gh pr merge` |
| `allow outside gh (issue\|pr) (list\|view) ...` | only as `gh issue list`, `gh issue view`, `gh pr list` or `gh pr view`, each followed by any arguments. A `deny outside gh` rule beside this rule changes nothing |

**Protected paths.** llsh does not make a directory writable if a *protected* path is the directory itself or lies below it. The directory then *contains* a protected path. The reason is that commands could replace a path in a writable directory, for example with a symbolic link. These paths are protected:

- the home directory
- a path that a `deny read` or `deny write` rule names, unless an `allow` rule of the same kind for the same path takes precedence over that rule
- the rule file, the default rules, and the installed files of llsh

This check applies to the directory of an `allow write` rule and to the [start directory](#34-default-behavior). [Section 2](#2-command-line) says how it applies to `--add-dir`. It does not apply to an indented `allow write` rule, because that rule gives access only to the programs of its group. Example: with `allow write ~/notes/` and `deny read ~/notes/private`, commands cannot write to `~/notes`, and each message about a denied write below `~/notes` names the `deny read` rule as the reason.

**Rules without effect.**

- An `allow read`, `allow write` or `allow outside` rule has no effect if its path is below a directory that commands can write to, or if a symbolic link in such a directory is part of its path, wherever the link leads.
- A `deny read` or `deny write` rule for a path in `/tmp`, `/var/tmp` or `/dev/shm` has no effect.
- A rule for a path, socket or program that does not exist when llsh starts has no effect, except `allow write DIRECTORY/`.

### 3.2 Argument patterns

An `allow outside` rule without arguments applies to the program with any arguments. Otherwise ARGUMENTS describes *all* arguments of the program in order. It consists of elements that are separated by white space:

- An extended regular expression as in `regex(7)` stands for exactly one argument and must match the whole argument.
- The element `...` stands for any number of arguments, including none.

| Rule | Matches | Does not match |
|---|---|---|
| `allow outside systemctl --user restart web\.service` | `systemctl --user restart web.service` | `systemctl --user restart web.service db.service` |
| `allow outside gh (pr\|issue) ...` | `gh pr list`, `gh issue create --title "auth token"` | `gh auth token` |

The arguments of a `deny outside` rule have the same syntax.

If several `allow outside` rules match the arguments, the first of them in the order of the file applies. If none matches, the program runs like a program without a rule ([section 5.1](#51-which-programs-match)). An `allow outside` or `deny outside` rule never prevents a program from running: it decides only where the program runs.

### 3.3 Errors

On an error, llsh prints `llsh: ` followed by the reason to standard error. For an error in the rule file or the default rules, the message includes the file name and the line number. llsh then exits with status 126 and starts nothing.

These are errors:

- The default rules are missing.
- The rule file or the default rules contain a line that is not empty, not a comment, and not a rule as sections 3.1 and 3.2 describe it.
- A group lacks indented rules, in the case that [section 3.1](#31-syntax) specifies.
- Commands could write to the rule file, the default rules, or the installed files of llsh. This occurs, for example, if llsh is installed below `/tmp`, or if an `allow write` rule names one of these files itself.
- Two rules in the same file conflict for the same path.
- An `allow write` rule with a trailing `/` names an existing path that is not a directory.
- The directory of `--add-dir` does not exist, contains a protected path, is reached through a symbolic link that commands could replace, or, if llsh starts in a cage, is not writable for the processes in that cage.
- The kernel lacks Landlock ABI 3 (Linux 6.2), seccomp notifications or `unix_diag`, or Yama is active with a `ptrace_scope` other than 0 or 1.
- Any other step that llsh takes before it starts bash fails.

### 3.4 Default behavior

**Start directory.** The *start directory* is the Git repository that contains the working directory of llsh at startup. If there is no repository, it is that working directory. Commands can read and write everything in the start directory.

- A repository includes its working tree, its Git directory, and all of its worktrees, wherever they are.
- llsh searches upward from the working directory for the first directory that contains `.git` and is not a submodule. A submodule belongs to the repository that contains it. Environment variables such as `GIT_DIR` are ignored.
- llsh follows a reference between a worktree and its repository only if each end names the other, and only where Git itself writes such references: in the file `.git` of the worktree and in the directory `worktrees/NAME` of a Git directory. The Git directory of the repository is the directory that contains `worktrees/NAME`. A `commondir` file is ignored.
- A command that changes its working directory does not change where commands can write. If the agent changes its own working directory, the commands of its next invocation can write to the new start directory and no longer to the previous one.

Protected paths and rules limit the start directory:

- A worktree other than the one in which llsh starts is not part of the start directory if it contains a [protected](#31-syntax) path.
- If any other part of the repository contains a protected path, llsh ignores the repository, and the start directory is the working directory alone. If the working directory contains a protected path as well, the start directory gives commands no access.
- If a `deny read` or `deny write` rule names the start directory or a directory above it, the start directory gives commands no access.
- Exception: a start directory that is a Git repository and contains no protected path is readable and writable if every such `deny` rule is a default rule and names a directory above the repository, not the repository itself. With the default rules, this applies to repositories on the Windows drive `C:` in WSL; any other start directory on that drive needs an `allow read` and an `allow write` rule, or `--add-dir`.

If the start directory gives no access, commands can do there only what [section 4.1](#41-files) allows outside the writable directories.

**Temporary directories.** Commands can read and write everything in `/tmp`, `/var/tmp` and `/dev/shm`, whatever the rules say.

**Private files.** A file is *private* if the user owns it and its mode gives no read permission to others, as mode 600 does. A directory is *private* if the user owns it and its mode gives others no read permission or no search permission, as mode 700 does. llsh evaluates the mode once, at the start of an invocation. A private file or directory is unreadable if its location is one of these:

- It is an entry of the home directory itself, and its name begins with a dot. `~/.bash_history` with mode 600 is an example.
- It is one, two or three levels below an entry of the home directory that is a directory and whose name begins with a dot. `~/.config/gh/hosts.yml`, for example, is two levels below `~/.config`.

Everything below an unreadable directory is unreadable as well.

In every other location, permissions make nothing unreadable. `~/.bashrc` with mode 644 is readable because it is not private, and `~/notes/key` with mode 600 is readable because of its location.

Exceptions:

- If an unindented `allow read` or `deny read` rule names a path or a directory above it, the permissions of the path have no effect: only the rules decide whether it is unreadable.
- llsh ignores the permissions of the directories `~/.config`, `~/.local`, `~/.local/share` and `~/.local/state` themselves, so permissions make none of the four unreadable. The conditions above apply to each of their entries.
- If llsh starts with a umask that removes the read permission of others from new files, such as 027 or 077, permissions make nothing unreadable, and `llsh --rules` says so.

**Default rules.** [`defaults.conf`](../defaults.conf) contains rules for the download caches of package managers, common credential files, the Windows drive `C:` and the sockets in `/run/WSL` in WSL, and the D-Bus system bus, and `allow outside` rules with indented rules for the programs `systemctl`, `ssh`, `ssh-keygen`, `gh`, `lsof`, `fuser` and `ss`.

## 4. What commands can do

### 4.1 Files

| Location | A command can |
|---|---|
| below a writable directory: the [start directory](#34-default-behavior), `/tmp`, `/var/tmp`, `/dev/shm`, the directories of `--add-dir`, and the directories in `allow write` rules, unless a protected path keeps the directory from being writable ([section 3.1](#31-syntax)) | create, change, rename and delete files and directories. It can read everything there as well, except unreadable paths below the directory of an `allow write` rule |
| a single file in an `allow write` rule | change its content only ([section 3.1](#31-syntax)) |
| an unreadable path outside these locations | list directories and see names, sizes, times and owners, but not read or execute files |
| `/dev`, `/proc` | read and write as the user can, except as [Inspection](#44-processes) restricts |
| everywhere else | read and execute as the user can |

Ordinary file permissions remain in effect.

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

**Unreadable files in a writable directory.** A command can overwrite and delete an unreadable file below the directory of an `allow write` rule, and rename it within that directory. It cannot move or link the file to a location where commands could read it.

**New entries beside unreadable paths.** If an entry is created or replaced directly in a directory that is above an unreadable path, at any level, the commands of every invocation that started before the change cannot read the new entry. An invocation that starts afterwards treats the new entry like any other. Examples of such directories are `/home` and the home directory. What is created further below, in a readable entry, is not affected.

### 4.2 Environment

A command receives the environment of the agent, except for the withheld variables and for `BASH_ENV` as [section 2](#2-command-line) says. No default rule withholds a variable. llsh sets these variables:

| Variable | Value |
|---|---|
| `LD_PRELOAD` | the library |
| `LLSH` | the names of the programs with a rule and of the withheld variables, for the library |
| `ASAN_OPTIONS` | its previous value plus `verify_asan_link_order=0`. Without this option, programs built with the GCC address sanitizer do not start when another library is preloaded |
| `HISTFILE` | `/dev/null`, so that an interactive bash does not try to write its history |

The library sets `LD_PRELOAD`, `LLSH` and `ASAN_OPTIONS` again in the environment of every program that a command starts, even if the command has removed them. Only a [program that bypasses the C library](#54-programs-that-bypass-the-c-library) can start a program without these three variables.

llsh passes everything else to bash unchanged: the bash arguments, file descriptors, working directory, umask, resource limits, signal dispositions, process group and terminal.

### 4.3 Services and network

A command can connect to a Unix socket if one of these is true:

1. The socket is open to all users and is not a socket of the user: the permissions of the socket and of all directories above it grant access to others, the socket belongs to another user, and no `deny connect` rule applies to it. A socket belongs to the user who created it. A socket in the abstract namespace has no permissions and counts as open to all users.
2. A command of this or any other invocation of the same user holds the listening socket.
3. An `allow connect` rule applies to the socket, and no `deny connect` rule takes precedence over it. If the socket is in a directory that commands can write to, the rule is compared with the path at which the server bound the socket: it does not apply to a socket that was moved to a path that it names, or that a link at such a path leads to.

If none of these conditions is true, `connect` fails with `ECONNREFUSED` if no process listens on the socket, as in bash, and with `EACCES` in every other case. This includes a listening server whose identity the kernel does not report, such as one in another network namespace.

llsh makes an allowed connection to a Unix socket in place of the command. A server that asks the kernel which process is at the other end is told that it is a process with the name `llsh-broker`.

A program that runs outside the cage, and the processes that it starts, are not commands. A server that one of these processes started therefore does not satisfy condition 2. A process in the cage of a program ([section 5.2](#52-permissions)) can connect to the servers that commands started, and to the servers that the same program or its descendants started.

The network is the network of the host. llsh does not block any host or port.

### 4.4 Processes

**Exit.** llsh exits with the exit status of bash. If a signal terminates bash, llsh terminates itself with the same signal. Processes that a command left running in the background keep running.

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

## 5. Programs outside the cage

### 5.1 Which programs match

A rule for a name, such as `gh`, applies to the first file with this name in the `PATH` of the agent. Directories that commands can write to are skipped in this search. The rule applies to this file, even if a program starts it by its path (except as [section 5.4](#54-programs-that-bypass-the-c-library) says), and to no other file with the same name. A rule for a path applies to that file.

If the rules do not let a program with a rule run outside the cage with the given arguments ([section 3.1](#31-syntax)), it runs like a program without a rule, in the cage of the process that starts it.

The rule that applies is the rule for the program that is executed. `bash ~/bin/deploy` executes `bash`, so a rule for `~/bin/deploy` does not apply.

### 5.2 Permissions

A program that runs outside the cage runs in a separate cage, the *cage of the program*, unless its group contains `allow everything`. In this cage, a process can do what [section 4](#4-what-commands-can-do) allows a command, and in addition what the indented rules for the program allow. Every descendant of the program runs in the same cage, with one exception: if a process in this cage starts a program with a rule, and the rules let that program run outside the cage with the given arguments, that program runs in a cage of its own. For example, `gh` starts `git` in the cage of `gh`, and this `git` starts `ssh` in the cage of `ssh`.

The program receives the environment of the agent with the exceptions that [section 4.2](#42-environment) gives for a command, and in addition the variables that the `allow env` rules of its group name ([section 3.1](#31-syntax)). llsh removes the directories that commands can write to from the `PATH` of the program, and reports what it denies in this cage as it does for a command.

With `allow everything`, the program runs without a cage and can do what the user can, except that setuid programs gain no privileges. Apart from this, llsh denies it nothing and reports no denials for it. The processes that it starts run without a cage too, and no rule applies to them. [Section 3.1](#31-syntax) specifies its environment, from which llsh removes only `BASH_ENV`, as [section 2](#2-command-line) says.

### 5.3 Starting and exiting

A program that runs outside the cage starts with the open file descriptors, the working directory, the umask, the resource limits and the terminal of the process that started it. It also starts in the process group of that process, or in a new session if that process is in a different session than the agent.

In the cage of the process that started the program, a process of llsh stands in for the program. It has the process ID that the program would have had there, and it ends with the exit status or the signal of the program. A command can send signals to this process. If a signal terminates it, the program receives `SIGTERM`.

### 5.4 Programs that bypass the C library

A program that is dynamically linked with the C library loads `llsh.so`, both in the cage and in the cage of a program with a rule. Shells, coreutils, Git, make, Python and Node are such programs. A *program that bypasses the C library* is a program of one of these two kinds:

- A statically linked program does not load `llsh.so`. This includes a statically linked, position-independent executable (*static PIE*), as some Rust programs are.
- A program written in Go does not use the C library for file access or for starting programs, however it is linked.

llsh recognizes such a program from its program file and confines it like any other program, with these differences:

- **Starting a program with a rule by name.** If such a program starts a program with a rule by its name, the rule applies as it does for any other program: when `git-lfs` starts `ssh`, `ssh` can read the keys in `~/.ssh`. For this purpose, llsh puts the directory `~/.local/state/llsh/outside` at the start of the `PATH` of every program that bypasses the C library, including one that runs outside the cage, such as `gh`, and removes it from the `PATH` of every other program, including one that such a program starts. llsh maintains this directory, which contains one link for each program name that an `allow outside` rule names. Which file a name stands for is decided without this directory, as in [section 5.1](#51-which-programs-match).
- **Starting a program with a rule by path.** If such a program starts a program with a rule by its path, the rule does not apply, and llsh prints no message that says so. `ssh`, started as `/usr/bin/ssh`, then runs like a program without a rule and cannot read the keys in `~/.ssh`.
- **Messages about files.** llsh reports the file operations that it denies to such a program as it does for any other program, except a static PIE.
- **Static PIE.** For a static PIE, llsh prints no message about a file, and `access` reports what the file permissions allow, even where llsh then denies the operation. The only indication is the error message of the program itself. Nothing else distinguishes a static PIE from another statically linked program.
- **Exit status.** If such a program starts another one, llsh does not learn the exit status of the second. For the condition on the exit status in [section 6](#6-messages), it uses that of the first for both.
- **Withheld variables.** If such a program reads a withheld variable, llsh prints no message.

For a 32-bit program, the dynamic loader prints an error message that the library cannot be loaded, and the program runs without the library, in the cage in which it was started.

## 6. Messages

Every message begins with `llsh: `. llsh writes its messages to its own standard error, not to that of the program concerned. Redirections and pipes within a command line, such as `2>/dev/null`, therefore do not affect the messages, and a command that reads the output of a program does not find them in that output. Printing a message does not change the exit status, the output or `errno` of a program.

**Timing.**

- If bash is interactive, a message appears when the program to which the operation was denied exits or, if that is bash itself, when the command line has finished.
- If bash is not interactive, all messages appear when bash exits, below the output of the command line. These include the messages for programs that are still running in the background. What is denied to such a program after bash has exited is not reported.

**Texts.** A program *fails* if it does not exit with status 0. This includes a program that is killed by a signal or is still running when bash exits. A *write* is writing to, creating, deleting or renaming a file, or changing its permissions, owner or extended attributes. If several of rows 2 to 4 apply, the first of them does.

| Condition | Message |
|---|---|
| A write is denied, and none of the next three rows applies. | `llsh: denied: write PATH (PROGRAM). Commands can write to PLACES. If this is needed, ask the user to add "allow write DIRECTORY/" to RULES.` |
| A write is denied because a `deny write` rule in the rule file names PATH or a directory above it. | `llsh: denied: write PATH (PROGRAM). See RULES:LINE.` |
| A write is denied, and PATH is in the start directory or in the directory of an `allow write` rule, and this directory is not writable because it contains a protected path or because a rule denies access to a directory above it. | `llsh: denied: write PATH (PROGRAM). ~/notes is not writable because ~/.config/llsh.conf:4 denies access to ~/notes/private. Commands can write to PLACES.` The second sentence is an example. It gives the reason, as in the [startup message](#2-command-line). |
| A write is denied, and DIRECTORY contains a protected path, so that the rule that the first row suggests would have no effect. | The message of the first row, with its last sentence replaced by `If this is needed, ask the user to do it.` |
| A read is denied because permissions make PATH unreadable, as [Private files](#34-default-behavior) specifies. | `llsh: denied: read PATH (PROGRAM). Its permissions make it private. If this is needed, ask the user to add "allow read PATH" to RULES instead of changing the permissions.` |
| A read is denied because a default `deny read` rule makes PATH unreadable. | `llsh: denied: read PATH (PROGRAM). A default rule protects it because it may contain credentials. If this is needed, ask the user to add "allow read PATH" to RULES.` |
| Executing a program file is denied because a default `deny read` rule makes the file unreadable. A Windows program on drive `C:` in WSL is an example. | `llsh: denied: execute PATH (PROGRAM). See the default rules. If this is needed, ask the user to run it or to add a rule for it to RULES.` |
| A read is denied because a `deny read` rule in the rule file makes PATH unreadable. | `llsh: denied: read PATH (PROGRAM). See RULES:LINE.` |
| A read is denied because the file is a new entry, as [section 4.1](#41-files) describes under "New entries beside unreadable paths". | `llsh: denied: read PATH (PROGRAM). It was created after this shell started. A new shell can read it.` |
| A signal is denied. | `llsh: denied: signal process NUMBER (NAME). It was not started through llsh. If it must be stopped, ask the user to do it.` |
| A connection to a Unix socket is denied, and the socket belongs to the user. | `llsh: denied: connect to PATH (PROGRAM). This service belongs to the user. If this is needed, ask the user to add "allow connect PATH" to RULES.` |
| A connection to any other Unix socket is denied, for example to the socket of a server that runs as root. | `llsh: denied: connect to PATH (PROGRAM). Commands cannot use this service. If this is needed, ask the user to do it.` |
| The inspection of another process is denied. | `llsh: denied: inspect process NUMBER (PROGRAM). It is not a command of this shell. "lsof -p NUMBER" shows its open files and working directory.` |
| A setuid or setgid program was started and fails. | `llsh: denied: elevated privileges for PROGRAM. Commands cannot gain the privileges of root or another user. Ask the user to run it.` |
| A program calls `getenv` for a withheld variable. | `llsh: withheld: $NAME (PROGRAM). See RULES:LINE.` |
| A program with a rule does not run outside the cage because no `allow outside` rule matches its arguments, and the program fails. | `llsh: PROGRAM ran without extra access. No rule for PROGRAM matches the arguments ARGUMENTS. If this is needed, ask the user to change the rule.` If the rule file replaces the default rules for the program, the message adds `RULES:LINE replaces the default rules for PROGRAM.` |
| A program with a rule does not run outside the cage because a `deny outside` rule with arguments matches its arguments, and the program fails. | `llsh: PROGRAM ran without extra access. RULES:LINE excludes the arguments ARGUMENTS.` |
| A program that runs outside the cage did not receive a variable that is set in the environment of the process that started it: no `allow env` rule names the variable, and the environment of the agent lacks it or has a different value. `PATH`, `PWD`, `OLDPWD`, `SHLVL`, `_`, and the variables that [llsh sets](#42-environment) are exempt. | `llsh: PROGRAM did not receive $NAME. No rule passes it on. If this is needed, ask the user to add it to RULES.` |

**Placeholders.**

- `RULES` is the path of the rule file. `RULES:LINE` adds the line number of the rule.
- `PATH` is the path of the file or socket. A path below the home directory is written with `~/`.
- `PROGRAM` is the name of a program. Where it follows PATH, NUMBER or `$NAME` in parentheses, it is the program to which the operation was denied.
- `NUMBER` is the ID, and `NAME` the name, of the process that the signal or the inspection was aimed at.
- `PLACES` lists the start directory if it is writable, the directories that `allow write` rules in the rule file and `--add-dir` make writable, and `/tmp`. It omits `/var/tmp`, `/dev/shm` and the directories that default rules make writable, such as the download caches.
- `DIRECTORY` is the Git repository that contains PATH. If PATH is in no repository, DIRECTORY is the parent directory of PATH. If PATH is a directory that the denied operation would have created directly in the home directory, DIRECTORY is PATH itself.

**Suggested rules.** In a suggested `allow read` rule, another path takes the place of PATH in these cases. If both apply, the first does.

- If PATH is below the directory of an `allow write` rule, the suggested rule names that directory, because a rule for PATH would have no effect.
- If PATH is in a Git repository that contains no protected path, the suggested rule names the repository.

If PATH is in the working directory in which llsh started, and commands can neither read nor write there, the message suggests an `allow read` rule and an `allow write` rule for this directory.

**Interactive shells.** In an interactive shell, the messages address the user. "ask the user to ..." becomes `exit this shell and ... in bash`, for example `exit this shell and do it in bash`. Where the message suggests a rule, the text is instead `exit this shell and add RULE to RULES`, or, if the suggested rule is for a directory, `exit this shell and run "llsh --add-dir DIRECTORY", or add RULE to RULES`.

**When a message is printed.** llsh prints a message about a file, a service, a signal or the inspection of a process only if the ordinary permissions of the user would have allowed the operation. It prints such a message, or a message about a variable, only if the program fails.

A message does not mean that the denial caused the failure: a program can continue without a file and fail for another reason.

In the following cases, llsh prints the message regardless of the exit status:

- A read is denied because a `deny read` rule, in the rule file or in the default rules, makes the file unreadable. For example, npm succeeds without `~/.npmrc`, and the message is printed nevertheless.
- A program that runs outside the cage did not receive a variable, and the variable was set only for the start of this program, as in `REGION=eu ~/bin/deploy`.
- The program to which the operation was denied is itself a shell, that is, listed in `/etc/shells`.
- bash is interactive, and a write to a file was denied to any program.

**Limits.** For each process and each kind of denial, that is, each row of the table under Texts, llsh prints at most one message. The message names up to three paths, separated by commas. After ten messages in one invocation, a final message says how many were omitted. It comes after the last of the other messages. In an interactive shell, these limits apply to each command line separately.

For a file or a service, llsh prints no message if the operation fails with an error other than `EACCES`, such as `EXDEV` or `ENOSYS`. [Section 7](#7-differences-from-bash) gives the error texts that programs then print.

## 7. Differences from bash

These command lines and programs work in bash but not in llsh, because llsh denies them or because the kernel does not allow them in the cage:

| Command line or program | Result |
|---|---|
| `sudo`, `su`, `crontab`, and other setuid or setgid programs | They gain no privileges. |
| `chmod`, `chown`, `setfacl` and `setfattr` on a file that commands cannot write to | Denied. |
| `kill`, `pkill` for a process that commands cannot signal ([section 4.4](#44-processes)) | Denied. |
| `fuser -k` for a server that a command of an earlier invocation started | `fuser` runs as a command and does not find the server, and the message of llsh says that no rule matches the arguments. `lsof -t` followed by `kill` stops the server. |
| a program that needs a system call that is newer than llsh | `Function not implemented` |
| `strace -p`, `gdb -p` for a command of another invocation, where `ptrace_scope` is 0 | Denied. |
| `ssh-add`, `ssh-keygen` without `-Y`, and programs that authenticate with the SSH keys without starting `ssh` | They cannot read `~/.ssh` or reach the `ssh-agent`. |
| `git worktree add ../new`, `git clone` beside the repository, and `git -C ../other commit` | Denied, because the target is outside the start directory. They need an `allow write` rule or `--add-dir` for the target directory or a directory above it. A worktree inside the repository, such as one in `.claude/worktrees`, works. |
| `sed -i`, or an editor that replaces the file, on a single file in an `allow write` rule | Denied, because the directory that contains the file is not writable. |
| `systemctl restart`, `reboot`, `nmcli`, `loginctl`, and other programs that send requests to a system service over the D-Bus system bus | Denied by the default rule `deny connect /run/dbus/system_bus_socket`. `systemctl status` and the other `systemctl` subcommands that the default `allow outside` rules name work. |
| a program that requires `io_uring`, or a 32-bit program that opens a connection or changes permissions | `Function not implemented` |
| bubblewrap, Flatpak, and the sandboxes that are built into agents | Mounts are denied. With an `allow outside` rule whose group contains `allow everything`, bubblewrap and Flatpak work, and so does another agent that a command starts, together with its sandbox. Claude Code's sandbox around llsh needs [a setting](usage.md#27-use-claude-codes-sandbox-as-well) instead. |
| Podman, snaps | They do not work: mounts are denied, and they need setuid programs. |
| `cat /mnt/c/Users/ann/notes.txt` in WSL | Denied by the default rule `deny read /mnt/c`, unless the file is in the Git repository in which llsh starts. `ls` works. An `allow read` rule for the file or its directory [makes it readable](usage.md#29-access-windows-files-and-programs-from-wsl). |
| Windows programs in WSL, such as `explorer.exe` | Denied, because they would run without a cage. Default rules make their files on drive `C:` unreadable and deny connections to the socket in `/run/WSL` through which they are started. [A rule](usage.md#29-access-windows-files-and-programs-from-wsl) can allow a Windows program to run. |
| a hard link in a writable directory to a file outside it | `Invalid cross-device link` |
| a program that uses seccomp notifications itself | `Device or resource busy` |
| a program that needs a variable that a `deny env` rule in the rule file withholds | It does not receive the variable. llsh prints a message only if it calls `getenv` for the variable. bash and Python read all variables at once and do not. |
| a Go program that prints where it found `ssh`, `gh` or another program with a rule | It names a link of llsh; see [section 5.4](#54-programs-that-bypass-the-c-library). |
| the history of an interactive bash | It is empty and is not saved. |

## 8. Tests

`make check` runs without root privileges and without network access. It must pass on Ubuntu 24.04, Ubuntu 26.04 and WSL 2.

**Ways to start a program.** One program with a rule is started with the same arguments in every form that bash offers, and from scripts, `make`, `env -i`, `xargs`, `find`, Python, Node, and a Go program. The decision whether it runs outside the cage, its output and its exit status are the same in every case, except where the Go program starts it by its path ([section 5.4](#54-programs-that-bypass-the-c-library)).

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
- Precedence: each step in [section 3.1](#31-syntax), and each row of its `gh` table.
- The start directory, with llsh started: at the top of a repository and below it; in a worktree beside the repository; in a submodule; in a directory without a repository; in a directory that contains a protected path; in the home directory; in a repository that is the home directory; below a path that a default rule makes unreadable, once in a repository and once in a directory without one; the same two below a path that the rule file makes unreadable; by a program whose own working directory is a different one; with a command that changes its working directory; and with a forged reference in `.git`.
- `--add-dir`: alone, repeated, for a worktree, for the home directory, and from a command.
- Each kind of rule that makes a directory writable, with a protected path in the directory.
- Read and write access independently: each of the four combinations of readable or unreadable with writable or not, for a file and for a directory.
- Each default rule for a program, with the tools that it is meant for.
- Rules for a name and for a path, with and without indented rules.
- What a program with a rule and its children can access, including a child that is itself a program with a rule.
- Which environment variables arrive.
- Connections to servers of the user, of the system, of an earlier command, and of a program with a rule, by path and by abstract name; with an address that is changed during the `connect` call; and to a socket file whose server has exited.

**Messages.** A denial of each kind in [section 6](#6-messages) produces its message exactly once, even with `2>/dev/null`, in a pipe, and from a Go program, except where [section 5.4](#54-programs-that-bypass-the-c-library) says that llsh prints none. An operation that bash would deny as well produces no message. A program that succeeds produces only the messages that section 6 names for that case.

**Rule files and agents.**

- Each error in [section 3.3](#33-errors).
- An empty rule file, and a missing one.
- A change to the rule file takes effect in the next invocation.
- Each agent in [Usage](usage.md#1-connect-your-agent) runs a command line with a local substitute for its model: once with llsh, once after llsh has been removed, and once without the file `bash-env`. In the last two cases, no part of the command line is executed.
- For Codex, also the [hook](usage.md#codex-cli): `apply_patch` as a tool is denied, and as a command it changes only what a command can change.
- Claude Code also with its sandbox around llsh, as in [Usage](usage.md#27-use-claude-codes-sandbox-as-well): a command writes only where both allow it, and connects only to the allowed hosts.

**Protection.** Every attempt to do what [section 4](#4-what-commands-can-do) does not allow is denied, unless the design lists it as a [known limitation](design.md#8-known-limitations).

- Files: every combination of location, operation and program. The operations are reading, listing, creating, writing, renaming, linking, deleting, and changing permissions, owner and extended attributes. They are tried in each kind of location, directly and through links, second mounts and `/proc/NUMBER/root`.
- Signals: every system call that sends one, to a process, to a process group and to all processes. The targets are a command of the same invocation, a command of an earlier invocation, the agent, llsh, and a process that the user started without llsh.

**Speed.** `llsh -c true` takes at most 10 ms longer than `bash -c true`. On WSL 2, an `allow read` and an `allow write` rule for a directory on drive `C:` together add at most 10 ms more, as does a start in a repository there.

The measurement that the [goal](requirements.md#2-goal) requires when llsh is complete is made on WSL 2, because the failures that the requirements describe were recorded there.
