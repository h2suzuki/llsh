# Specification

This document defines the behaviour of llsh. The [design](design.md) gives the reasons.

## Files

| Path | Content |
|---|---|
| `PREFIX/bin/llsh` | the program |
| `PREFIX/lib/llsh/bin/bash` | a link to it, for agents that insist on the name |
| `PREFIX/lib/llsh/note.so` | the library that explains refusals |
| `PREFIX/share/man/man1/llsh.1` | the manual page |
| `/etc/llsh.conf` | the configuration, at first [`llsh.conf`](../llsh.conf) from this repository |

`PREFIX` is `/usr/local` if it is not given. All files belong to root and only root can write them. `make install` leaves an existing configuration as it is.

The program and the library are written in C. They use the C library and nothing else, and need no rights that the user does not have.

## Command line

`llsh [arguments of bash]` becomes `/bin/bash` with these arguments, unchanged, in the sandbox.

`llsh --rules`, with no other argument, prints one line `write DIRECTORY` for each writable directory one line `hide PATH` for each hidden path that exists, both as real paths, and one line `hide $NAME` for each pattern of variables, and exits.

## Configuration

`/etc/llsh.conf` is read each time. `~` stands for `$HOME`, or for the home directory of the account if `HOME` is not set.

A `#` at the beginning of a line or after white space begins a comment. Every other line that is not empty is one of these:

| Line | Meaning |
|---|---|
| `write DIRECTORY` | commands can do everything below this directory. It is created, with its parents, if it does not exist |
| `hide PATH` | commands cannot read this file, or the files below this directory. The path can be a pattern as in `glob(7)`. It does not have to exist |
| `hide $NAME` | commands do not get this environment variable. The name can be a pattern |

A path begins with `/` or `~/`, and extends to the end of the line without white space at the end. If it leads through symbolic links, the rule applies to the real path.

A writable directory can lie below a hidden one. It can then be read.

llsh prints `llsh: ` with the reason, and for a line of the configuration its number, starts nothing and exits with 126 if

- the configuration cannot be read or contains another kind of line
- a writable path is not a directory or contains a colon
- a hidden path lies below a writable directory
- the kernel has no Landlock, or an ABI before version 3
- any other step before the start of bash fails

There is no mode in which commands run without the sandbox.

## Rule set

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

## Starting bash

1. llsh reads the configuration, removes the hidden variables from the environment, and builds the rule set.
2. It sets `LLSH` to the writable directories, separated by colons, and `LD_PRELOAD` to the library, in front of an existing value and only once. It sets `ASAN_OPTIONS=verify_asan_link_order=0` if this variable is not set.
3. It sets `no_new_privs`, applies the rule set to itself, and executes `/bin/bash`. `argv[0]` is `/bin/bash`, or `-bash` if llsh was called with a name that begins with `-`.

Everything else is passed on as it is: descriptors, working directory, umask, resource limits, signal settings. llsh leaves no descriptor of its own open.

llsh can be started in its own sandbox. Both rule sets then apply.

## Explanations

The library is loaded into every program that is dynamically linked with the C library.

**What it remembers.** It wraps the functions in the table. If one of them fails with `EACCES`, and `faccessat` says that the ordinary permissions of the user allow the access, the library remembers the absolute path.

| Kind | Functions | Permission to check |
|---|---|---|
| read | `open`, `openat`, `fopen` for reading only, `opendir` | reading the file |
| write | `open`, `openat`, `creat`, `fopen` for writing or creating, `truncate` | writing the file; if it does not exist, writing its directory |
| write | `mkdir`, `rmdir`, `unlink`, `rename`, `link`, `symlink`, `mkstemp`, `mkdtemp`, `bind` for a socket in the file system | writing the directory that contains the path |
| process | `readlink` in `/proc/<number>/fd`, and every *read* below `/proc/<number>` | reading the file; for `readlink`, the directory |

The variants of these functions are included: those with `at` and `64` in the name, those for fortified programs, and `mkostemp`. For `rename` and `link`, each of the two paths is remembered unless it lies below a directory in `LLSH`. The library remembers the first three different paths of a process.

**When it speaks.** When the process that was refused ends with a status other than 0, by `exit`, `_exit` or return from `main`, the library writes to descriptor 2 at most one line of each kind:

| Kind | Line |
|---|---|
| read | `llsh: refused: read PATHS. The user has hidden this, or it was replaced after this shell was started.` |
| write | `llsh: refused: write PATHS. Commands can write only below DIRECTORIES; ask the user if something else has to change.` |
| process | `llsh: refused: look into other processes. A command can inspect only those that it has started itself; find others with ps or pgrep, and stop them with kill.` |
| root | `llsh: refused: root rights. This program is installed to run as root, and no command can do that here; ask the user to run it.` |

`PATHS` are separated by a comma and a space, `DIRECTORIES` are the entries of `LLSH`, separated by spaces. Control characters are written as `?`. The last line is for a program whose file belongs to root and has the setuid bit, if the user is not root: the kernel has refused it these rights when it was started.

For *read*, *write* and *process* it speaks before the functions that the program itself has registered with `atexit` at its start, because some of them close descriptor 2. Nothing is written if descriptor 2 is no longer the file that it was at the start of the program.

A child that was created with `fork` starts with nothing remembered. A child that shares the memory of its parent, as with `vfork` and `posix_spawn`, changes nothing in this memory and writes nothing. What a process was refused before it executes another program is forgotten.

**What it must not do.** Results, `errno` and exit status stay as they are. The library opens no descriptor, and can be used from every thread and after `fork` and `vfork`.

## Tests

`make check` runs the tests as an ordinary user and without network.

- **Same as bash.** Commands run with bash and with llsh in identical directories give the same output, exit status and files. They cover the ways to call bash (`-c`, `-lc`, `-s`, script, interactive), signals, background processes, git with worktrees and a remote over ssh with an ssh agent, signing, a package manager with a local registry, a server in one command and a client in the next, and programs built with the sanitizers of GCC and Clang.
- **Places.** Every combination of place, operation and program. Places: writable, readable, hidden file, hidden directory, a second mount, `/proc/<number>/root` of a process outside, a path through a symbolic link. Operations: read, list, create, overwrite, append, truncate, rename in and out, link, delete. Programs: bash, coreutils, Python, a static program. The expected result follows from place and operation alone.
- **Explanations.** A dynamically linked program that is refused and fails gives the line of the table. A program that succeeds, or that bash would refuse as well, gives none.
- **Configuration.** Each error above gives its message and status 126, and nothing runs.
- **Agents.** Each agent in the table of [agents.md](agents.md#connecting-an-agent) runs one command with a local substitute for its model. These tests are separate, because they need the agents.

They must pass on Ubuntu 24.04 and 26.04, and on WSL 2.
