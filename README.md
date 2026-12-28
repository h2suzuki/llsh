# llsh

llsh is bash for coding agents. It runs every command in a [Landlock](https://docs.kernel.org/userspace-api/landlock.html) sandbox, lets the programs that you name run outside, and says so when the sandbox is the reason for an error:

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

> **Status:** llsh is not implemented yet, and its design is not finished: it does not meet all [requirements](docs/requirements.md). [What is missing](docs/design.md#what-is-missing) lists the points. The design has to be revised before it is implemented.

## Why

A coding agent that works in a sandbox spends much of its effort on the sandbox. Two things cause this.

- **The same command sometimes works and sometimes fails.** The sandbox of Claude Code, for example, has a list of commands that run outside, and compares it with the text of the command. `gh pr list` matches, while `gh pr list | head`, `FOO=1 gh pr list` and `echo "$(gh pr list)"` do not.
- **A refusal looks like an ordinary error.** `Permission denied` does not say who denied it. The agent looks for the reason in the wrong place, tries again, and in the end asks the user to do it.

llsh decides at the moment when a program is started. By then bash has resolved pipes, subshells, `$(...)`, variables and quotes, and what is left is the program with its list of arguments. All the commands above start `gh` with the arguments `pr` and `list`, so all of them have the same result. So has a script, a Makefile or a Python program that starts it. [Exceptions](docs/design.md#what-is-missing) are programs that llsh cannot reach with its library.

## What a command can do

This is what the present design aims at.

| | |
|---|---|
| Work in the user's repositories: edit, build, test, commit, use worktrees | yes |
| Push and open pull requests | yes. `gh` and `ssh` run outside, where they find the user's login |
| Install packages for a project | yes, if the download directory of the package manager is in the configuration |
| Start servers that the user's browser can reach, and leave them running | yes |
| Run a browser for tests | yes, unless it is installed as a snap |
| Use Docker, or another service of the user | if the configuration says so |
| Start another agent | if the configuration says so |
| Read files with private keys, tokens and browser profiles | no. See [Limits](#limits) for what a detour can reach |
| Write anywhere else | no |
| Use `sudo` | no. No line in the configuration can allow it |

[docs/agents.md](docs/agents.md) goes through these cases and shows how to connect Claude Code, Gemini CLI, opencode, Codex CLI and other agents.

## How it works

`llsh` takes the same arguments as bash. It starts bash in the sandbox, and a second process, the *broker*, that stays outside:

```
gh pr list | head -3

agent ─► llsh ─► bash ──┬─► gh pr list ──► broker: rule "outside gh"
        (broker)        │                    └─► gh pr list   outside: can read ~/.config/gh
                        │                          │ writes into the same pipe
                        └─► head -3   inside  ◄────┘
```

The sandbox applies to bash and to everything that bash starts. The kernel enforces it, and no command can leave it. `gh` is outside, because the broker starts it and not bash. The broker also connects commands to the services that they may use. It ends when the last program of the command has ended. There is no daemon, no container and no program with special rights.

`gh` in turn runs `git`, which runs programs that the repository names. Therefore the broker gives `gh` a sandbox of its own: with the same rules, and with what you have listed below `outside gh`.

[docs/design.md](docs/design.md) explains this step by step.

## Requirements

- Linux 6.2 or later with Landlock, on x86-64 or arm64. The targets are Ubuntu 24.04 and 26.04, also on WSL 2.
- bash, and a C compiler for building

## Installation

```sh
make
sudo make install
```

The configuration is one file, `/etc/llsh.conf`. It belongs to root, so that an agent cannot change it. Say there where your repositories are, and which programs run outside:

```
write ~/src                # commands can write below this directory
write /tmp
hide  ~/.config/gh         # commands cannot read this

outside gh                 # gh runs outside
    show ~/.config/gh      # and can read this
refuse gh ... auth ... token
```

`llsh --rules` shows what is in force. `llsh --explain gh pr list` says what would happen to a command. A change applies from the next command on.

Now tell your agent to use `/usr/local/lib/llsh/bin/bash` as its shell, and switch off its own sandbox for commands. [docs/agents.md](docs/agents.md#connecting-an-agent) has the settings for Claude Code, Gemini CLI, opencode and Codex CLI, and says what to do for others.

Then ask the agent to run `touch ~/llsh-test`. If the answer does not contain a line that begins with `llsh: refused`, the agent uses another shell and its commands are not confined.

## Limits

- **A detour can reach what you show to a program that starts others.** `gh pr create` runs `git`, and `git` runs programs that the repository names. Such a program can read the login of `gh`, but nothing else that is hidden.
- **A service that you allow acts with its own rights.** Who can talk to Docker can mount every file of the user.
- **Files that commands can write can be programs.** A Makefile, a git hook, the settings of an agent or a tool in a download directory runs without llsh when somebody uses it there.
- **The network is open.** What a command can read, it can send.

[docs/design.md](docs/design.md#what-the-sandbox-does-not-stop) has the complete list and the reasons.

## Documentation

- [docs/requirements.md](docs/requirements.md): what llsh has to achieve, with the [problem analysis](docs/background/problem-analysis.md) behind it
- [docs/agents.md](docs/agents.md): use cases, and how to connect an agent
- [docs/design.md](docs/design.md): the design, what it does not stop, and how it differs from bash
- [docs/spec.md](docs/spec.md): the exact behaviour
- [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md)

## Related programs

[landrun](https://github.com/Zouuup/landrun) and `setpriv --landlock-access` (util-linux) run one program with the Landlock rules that are given on the command line. [bubblewrap](https://github.com/containers/bubblewrap) builds sandboxes from namespaces. llsh is a shell: it takes its rules from a file, hides single files below directories that are otherwise readable, runs named programs outside, and explains refusals.

## License

[MIT](LICENSE)
