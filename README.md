# llsh

llsh is bash for coding agents. It runs every command in a [Landlock](https://docs.kernel.org/userspace-api/landlock.html) sandbox, and when the sandbox is the reason for an error, it says so:

```console
$ npm install
npm error code EACCES
npm error path /home/ann/.npm
npm error Your cache folder contains root-owned files, due to a bug in
npm error previous versions of npm which has since been addressed.
npm error To permanently fix this problem, please run:
npm error   sudo chown -R 1000:1000 "/home/ann/.npm"
llsh: refused: write /home/ann/.npm. Commands can write only below /home/ann/src /tmp /var/tmp /home/ann/.cache; ask the user if something else has to change.
```

Without the last line, an agent believes npm and starts to repair a directory that is not broken.

> **Status:** llsh is specified, but not implemented yet. The first release will do everything that is described here.

## Why

A coding agent that works in a sandbox spends much of its effort on the sandbox. Two things cause this.

- **The same command sometimes works and sometimes fails.** Many sandboxes have a list of commands that run outside. Whether a command is on the list depends on how it is written: `git push` may be on it, and `cd app && git push` not. The agent cannot learn a rule from this, because there is none.
- **A refusal looks like an ordinary error.** `Permission denied` does not say who denied it. The agent looks for the reason in the wrong place, tries again, and in the end asks the user to do it.

llsh has one sandbox for all commands and no exceptions. Its rules are about places, not about commands: here you can write, this you cannot read. And it explains a refusal where it happens.

## What a command can do

| | |
|---|---|
| Work in the user's repositories: edit, build, test, commit, use worktrees | yes |
| Push and open pull requests | yes, with an ssh agent or an access token that belongs to the coding agent |
| Install packages for a project | yes, if the download directory of the package manager is in the configuration |
| Start servers that the user's browser can reach, and leave them running | yes |
| Run a browser for tests | yes |
| Use rootless Docker | yes, but see [Limits](#limits) |
| Start another agent | yes |
| Read the user's private keys, tokens and browser profiles | no, but see [Limits](#limits) |
| Write anywhere else | no |
| Use `sudo` | no |

[docs/agents.md](docs/agents.md) goes through these cases and shows how to connect Claude Code, Gemini CLI, opencode, Codex CLI and other agents.

## How it works

`llsh` takes the same arguments as bash. It reads its configuration, builds a Landlock rule set, applies it to itself, and becomes bash. The kernel does the rest. There is no daemon, no container, no program with special rights, and nothing that a command could ask for an exception.

A small library is loaded into the programs that bash starts. When a program fails and the sandbox has refused it a file, the library adds the line that names the file.

## Requirements

- Linux 6.2 or later with Landlock, on x86-64 or arm64. Ubuntu 24.04 and 26.04 have it, also on WSL 2.
- bash, and a C compiler for building

## Installation

```sh
make
sudo make install
```

The configuration is one file, `/etc/llsh.conf`. It belongs to root, so that an agent cannot change it. Say there where your repositories are:

```
write ~/src          # commands can write below this directory
write /tmp
hide ~/.aws          # commands cannot read this
```

`llsh --rules` shows what is in force. A change applies from the next command on.

Now connect your agent. For Claude Code, this goes into `~/.claude/settings.json`:

```json
{
  "env": { "CLAUDE_CODE_SHELL": "/usr/local/lib/llsh/bin/bash" },
  "sandbox": { "enabled": false }
}
```

Then ask the agent to run `touch ~/llsh-test`. If the answer does not contain a line that begins with `llsh: refused`, the agent uses another shell and its commands are not confined. For other agents see [docs/agents.md](docs/agents.md#connecting-an-agent).

## Limits

llsh confines what commands do to *files*. It keeps an agent from changing things outside its workplace and from reading credentials directly. It is not a prison:

- **Services of the user can act for a command.** One line is enough to let a tmux server, `systemd-run --user` or Docker read a hidden file. llsh does not close these ways.
- **Files in a repository can be programs.** What a command writes into a Makefile, a git hook or the settings of an agent runs outside when somebody uses it there.
- **The network is open.** What a command can read, it can send.

[docs/design.md](docs/design.md#what-the-sandbox-does-not-stop) has the complete list and the reasons.

## Documentation

- [docs/agents.md](docs/agents.md): use cases, and how to connect an agent
- [docs/design.md](docs/design.md): the design, what it does not stop, and how it differs from bash
- [docs/spec.md](docs/spec.md): the exact behaviour
- [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md)

## Related programs

[landrun](https://github.com/Zouuup/landrun) and `setpriv --landlock-access` (util-linux) run one program with the Landlock rules that are given on the command line. [bubblewrap](https://github.com/containers/bubblewrap) builds sandboxes from namespaces. llsh is a shell: it takes its rules from a file, hides single files below directories that are otherwise readable, and explains refusals.

## License

[MIT](LICENSE)
