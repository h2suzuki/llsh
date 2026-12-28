# Using llsh with a coding agent

This document is for you if you have [installed](../README.md#install) llsh and want your agent to use it. It says what you set up, and what the agent then sees.

1. [Connect your agent](#1-connect-your-agent) (E)
2. [What to set up for which work](#2-what-to-set-up-for-which-work) (B, C)
3. [When something is refused](#3-when-something-is-refused) (D)

## 1. Connect your agent

Every agent needs two settings: llsh as its shell, and its own sandbox for commands switched off. One sandbox is enough, and two have two sets of rules.

The examples use `/home/ann`. Most settings do not know `~`, so write your own home directory in full.

### Claude Code

In `~/.claude/settings.json`:

```json
{
  "env": { "CLAUDE_CODE_SHELL": "/home/ann/.local/lib/llsh/bin/bash" },
  "sandbox": { "enabled": false }
}
```

### Codex CLI

Codex always starts the login shell of your account, so it cannot be given another one. If this is bash, bash can hand its commands over to llsh. In `~/.codex/config.toml`:

```toml
sandbox_mode = "danger-full-access"    # the sandbox of Codex is off; llsh takes its place

[shell_environment_policy]
set = { BASH_ENV = "/home/ann/.local/lib/llsh/bash-env" }
```

### Antigravity CLI (`agy`)

`agy` always starts bash as well. Start it with

```sh
BASH_ENV=~/.local/lib/llsh/bash-env agy
```

In `~/.gemini/antigravity-cli/settings.json`, set `"enableTerminalSandbox": false`, and do not use the mode `auto`, which switches the sandbox on.

### Another agent

Look for a setting for the shell, and give it `~/.local/lib/llsh/bin/bash`. If there is none, start the agent with `BASH_ENV` as above. This works for every agent that runs its commands with `bash -c`.

### Check it

Ask the agent to run `touch ~/llsh-test`. It has to report a line that begins with `llsh: refused`. If the file is created instead, the agent does not use llsh, and its commands are not confined. This also happens later if the path in the setting becomes wrong. No agent gives a warning, so repeat the check after an update.

The setting for Claude Code is known to work with the versions 2.1.353 to 2.1.355. The one for Codex follows from its source code, and the one for `agy` from the report of a user. The [tests](spec.md#8-tests) for the release cover all of them.

### The tools of the agent itself

llsh confines what an agent starts through its shell. The tools with which it reads and edits files are part of the agent and run on the host. Keep the rules that your agent has for them. They should forbid it to read the logins in part 2 of `llsh.conf`, and to edit `~/.config/llsh.conf` and the setting that selects llsh. For Claude Code, in this form:

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.aws/**)", "Read(~/.config/gh/**)",
      "Edit(~/.config/llsh.conf)", "Edit(~/.claude/settings.json)"
    ]
  }
}
```

The agent needs no instructions about llsh.

## 2. What to set up for which work

| Work | You set up |
|---|---|
| [edit, build, test, commit](#21-work-in-a-repository) | the directory of your repositories |
| [push, open a pull request, sign](#22-push-open-a-pull-request-sign) | once: an `ssh-agent`, or the login of `gh` in a file |
| [run a server and look at it](#23-run-a-server-and-look-at-it) | nothing |
| [use Docker or another service](#24-use-docker-or-another-service) | a rule |
| [let one agent call another](#25-let-one-agent-call-another) | a rule |
| [change the system](#26-change-the-system) | nothing. You do the step that needs `sudo` |

All rules are lines in `~/.config/llsh.conf`.

### 2.1 Work in a repository

*You ask the agent to fix a defect. It reads the code, makes a worktree, edits, runs the tests, and commits.*

```
write ~/src/
```

Name the directory that contains your repositories, not each of them. The agent can then also clone, and can make worktrees next to a repository. If a tool keeps its downloads at a place that is not in the file, the first attempt says so, and you add a line.

This has to be a directory of its own. `write ~/` is an error, because the logins lie below. For the same reason, a login inside a repository, such as `.env`, cannot be hidden.

**uv** keeps downloads in `~/.cache/uv`, which works. It installs Python versions and tools into `~/.local/share/uv`, and there commands cannot write: your own terminal runs these programs, outside the cage. Run `uv python install` and `uv tool install` yourself. If the agent shall use `uvx`, set `UV_TOOL_DIR` to a directory below `~/.cache` for it.

### 2.2 Push, open a pull request, sign

*The agent has finished and shall push its branch and open a pull request.*

**With ssh.** The private keys are hidden, but the `ssh-agent` can use them for a command. Put the key into it with `ssh-add` before you start the coding agent. If `echo $SSH_AUTH_SOCK` prints nothing or a path in `/tmp`, start one at another place first, for example in your `~/.bashrc`:

```sh
export SSH_AUTH_SOCK=~/.ssh/agent.sock
ssh-add -l >/dev/null 2>&1
if [ $? = 2 ]; then      # no agent there yet
    rm -f "$SSH_AUTH_SOCK"
    ssh-agent -a "$SSH_AUTH_SOCK" >/dev/null
fi
```

**With https.** Log in once with `gh auth login`, and run `gh auth setup-git`. If `gh auth status` says `keyring`, repeat the login with `--insecure-storage`. The login is then in a file, which llsh hides from all commands but `gh`. The keyring is a service, and to open it would open more than this login.

The agent writes its commands as it likes: `gh pr checks | grep fail`, or `url=$(gh pr view --json url -q .url)`. It does not come across the login:

```
$ cat ~/.config/gh/hosts.yml
cat: /home/ann/.config/gh/hosts.yml: Permission denied
llsh: refused: read ~/.config/gh/hosts.yml. ~/.config/llsh.conf hides it, or it was replaced after this shell was started.
```

**Signing with GnuPG** needs its key service:

```
allow gpg --status-fd=2 -bsau .*
allow gpg --keyid-format=long --status-fd=1 --verify .* -
    write ~/.gnupg/
    connect $XDG_RUNTIME_DIR/gnupg/
```

The two lines are what git uses to sign and to verify. Do not write `allow gpg` alone: with other arguments, `gpg` exports private keys, and changes the settings of its key service, which runs outside the cage.

Signing with ssh needs no rule. Like a push, it uses the `ssh-agent`.

**To limit what the agent does at GitHub**, use a login that has only the rights that you want to give. You can also name less in the `allow` lines for `gh`. If you take out `pr` and `api`, and add the line `allow gh pr (checks|create|diff|list|view) ...` below it, no command merges by accident. A command that wants the login can still get it from `gh`; the [design](design.md#8-what-llsh-does-not-stop) says how.

### 2.3 Run a server and look at it

*The agent starts the development server and tests the page. You want to see it as well.*

There is one network, so `http://localhost:3000` is the same address for the agent, for its test browser and for yours. The server goes on when the command ends. The next command can use it, find it with `lsof -i :3000`, and stop it.

### 2.4 Use Docker or another service

*The tests need a database in a container. Or the agent shall restart one service of yours.*

Services that belong to you are closed until you open them:

```
allow docker
    connect $XDG_RUNTIME_DIR/docker.sock
    write ~/.docker/
    env *

allow systemctl --user (status|restart) web\.service
    connect $XDG_RUNTIME_DIR/bus
    connect $XDG_RUNTIME_DIR/systemd/private
```

The first rule is wide. Docker can mount every directory, so a command that uses Docker can reach all of your files. `env *` lets a command set variables for it, as in `TAG=test docker compose up`. Use rootless Docker: with the ordinary one, it would be all files of the machine.

The second rule is narrow. It allows two actions for one service, and nothing after it.

If a test framework talks to Docker itself, without the program `docker`, write the `connect` line without indentation. It is then for all commands.

### 2.5 Let one agent call another

*Your agent asks a second one for a review, or gives it a part of the work.*

```
allow codex exec ...
    everything
```

The second agent then runs on the host, as if you had started it, and finds its login. If it is [connected](#1-connect-your-agent) to llsh as well, its commands are again in the cage. Note that `everything` relies on the second agent: its own tools can edit your files, and options on its command line can change its settings.

### 2.6 Change the system

*A task needs a package, a file in `/etc`, or a line in your `~/.bashrc`.*

The agent prepares the change and tells you what to run:

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
llsh: refused: more rights for sudo. No command can get the rights of root or of another user. Ask the user to run it.
```

For places that belong to you and that the agent shall change regularly, add a `write` line.

## 3. When something is refused

A line that begins with `llsh: refused` says what was refused. There are three answers:

- **It was a mistake of the agent.** Nothing has to be done. The agent sees the line and changes its plan.
- **It is needed.** Add a line to `~/.config/llsh.conf`. The next command can use it, and nothing has to be restarted.
- **You do it yourself**, in your own terminal.

If a command fails without such a line, the cage is usually not the reason. To be sure,

- run the command in your own terminal, once in bash and once in `llsh`
- `llsh --explain gh pr list` says what happens to a program with a rule
- `llsh --rules` shows everything that is in force.

Programs written in Go give no line for files. The [specification](spec.md#54-programs-without-the-c-library) says how to read their messages. If a variable seems to be missing, look at `LLSH_HIDDEN`.
