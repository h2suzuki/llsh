# Design

This document explains how llsh works and why it is built this way. The exact behaviour is in the [specification](spec.md).

## Principles

1. **One sandbox for every command.** No command runs outside, however it is written. A list of exceptions would make the result depend on spelling, and would grow with every tool.
2. **Rules name places, not programs.** The configuration says which directories can be written and which files cannot be read. The program contains nothing about git, ssh or any agent. The shipped configuration names the places where common tools keep their credentials.
3. **The kernel enforces.** llsh sets up the rules and becomes bash. Nothing of it remains that a command could ask for an exception, and it has no rights that the user does not have.
4. **What an agent uses is its own.** The user's credentials are hidden. For its work the agent gets access of its own: an ssh agent, a token with few rights, a login of its own.
5. **An explanation is a fact.** It appears only if a program has failed and the sandbox has refused it something, and it names that thing.

## How a command runs

```
agent ──► llsh -c 'make test'
            1. read /etc/llsh.conf
            2. build the Landlock rule set
            3. apply it to itself, for ever
            4. become /bin/bash -c 'make test'
                 └─ make, cc, git, ...   with a small library that explains refusals
```

The process that the agent has started is bash itself, with the same process number, descriptors and exit status. No other process is involved and no state is kept, so every command sees the current configuration.

llsh passes its arguments to bash without looking at them.

## Hiding files

Landlock knows only permissions: what no rule allows is refused. A rule covers a directory and everything below, and nothing below can be excluded again.

llsh therefore walks from `/` towards each hidden path. A directory that has nothing hidden below gets one rule. A directory on the way to a hidden path gets no rule for its files; instead, each of its entries gets one. This concerns only `/`, `/home`, the home directory, `~/.config` and a few more.

Two consequences:

- A hidden path cannot lie below a writable directory. llsh refuses such a configuration.
- In the directories on the way to a hidden path, a process can read only the entries that existed when its shell was started. If you replace `~/.gitconfig` while a server is running, the server cannot read the new file. The next command can.

A file system can be mounted in two places, as WSL does with `/mnt/wslg/distro`. llsh looks up all mounts and hides the path under each name.

## Explaining refusals

Landlock refuses with `EACCES`, the same error as for ordinary permissions. The reason has to come from somewhere else.

llsh loads a small library into the programs that bash starts (`LD_PRELOAD`). It wraps the functions of the C library that open, create, rename and delete files. If one fails with `EACCES`, the library asks the kernel whether ordinary permissions would have allowed the access. If so, the sandbox is the reason, and the library remembers the path. If the program then ends with an error, it writes one line to standard error. If the program can do without the file, nothing is written.

The library protects nothing. A program that does not use the C library, such as a Go program, is confined in the same way and only gets no explanation.

## Credentials

A program that sends a token has the token in its memory. A command that can use `gh` can therefore also learn the token of `gh`; no sandbox around the command changes that. There are two ways out: another process keeps the credential and signs for the command, or the command gets a credential that it may know.

For ssh, the first way exists and is in use everywhere: the ssh agent. For tokens over https there is no such common way, and GitHub offers the second: tokens that are limited to a few repositories and permissions. llsh relies on both and adds nothing of its own.

## What the sandbox does not stop

llsh protects against mistakes, and against a command that reads a credential or changes a file directly. It does not stop a command that takes a detour.

| A command can | Why it stays open |
|---|---|
| let a service of the user act outside: a tmux server, `systemd-run --user`, Docker, a keyring. It can read hidden files in this way | these services listen on sockets in the file system, and Landlock in the kernels that llsh is made for cannot restrict those. (Linux 7.1 can; llsh does not use it.) Do not run a service that you cannot accept. Members of the group `docker` are root on the machine in effect |
| on WSL, start Windows programs | a service outside starts them. Switch it off with `[interop] enabled=false` in `/etc/wsl.conf` |
| write something into a repository that runs outside later: a Makefile, a git hook, `.git/config`, the settings of an agent, such as hooks in `.claude/settings.json` | a repository consists of files that somebody runs. Protecting two or three of them breaks git, and leaves the others |
| send what it can read | the network is not filtered |
| change permissions and times of the user's files everywhere, and see their names and sizes | Landlock does not cover `chmod`, `utime` and `stat` |
| send signals to processes of the user | stopping a server that an earlier command has started needs this |
| read a credential that is not in the configuration | a list can only name what is known. Look through it once |

## Differences from bash

| Difference | Reason |
|---|---|
| `lsof`, `fuser`, `ss -p`, `gdb -p` and `strace -p` cannot look into processes of other commands | Landlock allows this only for processes in the same or an inner sandbox. The same rule keeps a command from reading hidden files through a process outside |
| programs that build a sandbox from mounts do not start, such as bubblewrap, Podman and Flatpak | Landlock forbids mounting |
| programs get no additional rights from the setuid and setgid bits: `sudo`, `su`, `crontab` | `no_new_privs`, which Landlock requires |
| a hard link to a file outside the writable directories fails with `Invalid cross-device link` | Landlock reports it in this way |
| `test -w` says that a file can be written although it cannot | Landlock does not take part in `access` |
| `LD_PRELOAD`, `LLSH` and `ASAN_OPTIONS` are set | the library needs the first two. A program that is built with GCC's AddressSanitizer does not start behind a preloaded library unless `ASAN_OPTIONS` contains `verify_asan_link_order=0`. If a build sets this variable itself, add the option there, or `unset LD_PRELOAD`, which switches the explanations off |

## Alternatives

| Alternative | Why not |
|---|---|
| namespaces instead of Landlock, as in bubblewrap | in a user namespace, files of root belong to `nobody`. ssh then rejects its own configuration, and an agent draws wrong conclusions |
| a helper with root rights that also covers sockets and single files below a writable directory | closes the first and part of the third gap above, at the price of a new program with root rights on the machine |
| running chosen programs outside | needs a list of programs and of harmless arguments, and is a way out |
