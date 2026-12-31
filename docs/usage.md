# Using llsh with a coding agent

This guide shows how to connect your agent to llsh and which rules common tasks need. [Install](../README.md#install) llsh first.

llsh is not implemented yet, so nothing in this guide has been tried with llsh itself. [Check the setup](#check-the-setup) says what has been checked.

1. [Connect your agent](#1-connect-your-agent)
2. [Set up common tasks](#2-set-up-common-tasks)
3. [When something is denied](#3-when-something-is-denied)

## 1. Connect your agent

llsh needs no rules from you. Commands can write to the repository or directory in which the agent starts them.

Every agent needs the same three changes:

- **Make llsh its shell.** Some agents have a shell setting. For the others, and as a safeguard for all, `BASH_ENV` makes bash hand each command over to llsh. If llsh is missing or the path is wrong, this value kills bash before the command runs. `SHLVL` is needed because bash otherwise [ignores `BASH_ENV` in some cases](spec.md#2-command-line).
- **Turn off the agent's own sandbox for commands.** llsh replaces it. Otherwise llsh runs inside the sandbox, with all of the sandbox's problems, and two sets of rules apply.
- **Remove what you added only because of the old sandbox.** Such hooks, skills and instructions would keep blocking commands and giving wrong advice. Other hooks can stay. A hook that is a bash script also runs in the cage and needs a rule for anything it reads or writes that commands cannot.

The examples use the home directory `/home/ann`. Path settings often do not expand `~`, so write your home directory in full. In the value of `BASH_ENV`, `~` can stay, because bash expands it. If you installed llsh in `/usr/local`, use that path in place of `~/.local` and `/home/ann/.local`; your rule file is then `/etc/llsh.conf`.

### Claude Code

In `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_SHELL": "/home/ann/.local/lib/llsh/bin/bash",
    "BASH_ENV": "$(~/.local/bin/llsh --bash-env || kill -9 $$)",
    "SHLVL": "1"
  },
  "sandbox": { "enabled": false }
}
```

`CLAUDE_CODE_SHELL` alone is not enough: if its path is wrong, Claude Code uses `/bin/bash` without a warning.

The sandbox must be off. With it on, no command runs: each one fails with `apply-seccomp: mount(MS_PRIVATE): Operation not permitted` or a similar message. To use both, for example to restrict the network, see [section 2.7](#27-use-claude-codes-sandbox-as-well).

Project settings in `.claude/settings.json` and `.claude/settings.local.json` override yours, so check them for `sandbox` as well. Before you work in someone else's repository, also check them for `CLAUDE_CODE_SHELL` and `BASH_ENV`: they can turn llsh off. Only [managed settings](https://code.claude.com/docs/en/managed-settings), which are in a root-owned file, cannot be overridden by a project.

Claude Code saves your aliases and functions once in `~/.claude/shell-snapshots`, and each command reads them from there. In the cage, this needs two rules in `~/.config/llsh.conf`:

```
allow write ~/.claude/shell-snapshots
allow read ~/.claude/shell-snapshots
```

Without them, everything still works, but each command reads your whole shell profile again.

### Codex CLI

Codex always starts the login shell of your account and has no shell setting. The login shell must be bash. In `~/.codex/config.toml`:

```toml
sandbox_mode = "danger-full-access"    # the sandbox of Codex is off; llsh takes its place

[shell_environment_policy]
set = { BASH_ENV = '$(~/.local/bin/llsh --bash-env || kill -9 $$)', SHLVL = "1" }

# the tool of Codex that edits files has to go through llsh as well
[[hooks.PreToolUse]]
matcher = "^apply_patch$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '''echo "apply_patch has to run as a command here. Start it behind another one: true; apply_patch <<'EOF'" >&2; exit 2'''
```

**Do not leave the hook out.** `sandbox_mode` also applies to `apply_patch`, the built-in tool with which Codex edits files. With `danger-full-access`, this tool can change any of your files without asking. llsh does not see it: Codex makes the change itself and starts no program, even if the agent types `apply_patch` into the shell. The hook blocks the tool and tells the agent how to start `apply_patch` as a program, which runs in the cage and can change only what other commands can.

Codex runs a hook only after you approve it. Start `codex` once in a terminal and approve the hook when asked. Without your approval, `codex exec` skips the hook and does not say so.

If you do not want the hook, leave the Codex sandbox on and do not connect Codex to llsh. Codex need not be connected when [another agent runs it](#25-let-one-agent-run-another) as a helper.

### Antigravity CLI (`agy`)

`agy` always starts bash. Set the two variables when you start it:

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)' SHLVL=1 agy
```

In `~/.gemini/antigravity-cli/settings.json`, set `"enableTerminalSandbox": false`. Do not use the `auto` mode, which turns the sandbox on.

### Other agents

If the agent has a shell setting, set it to `~/.local/lib/llsh/bin/bash`. Start the agent with `BASH_ENV` and `SHLVL` as shown for `agy`. Without a shell setting, the two variables are enough for an agent that runs its commands with `bash -c`. They have no effect if the agent starts `sh`, zsh, or an interactive bash (`bash -i`); such an agent cannot be connected.

### Check the setup

Ask the agent to run `echo x > ~/llsh-test`. It must report a message that begins with `llsh: denied`. If the file is created instead, the agent is not using llsh and its commands are not confined. No agent warns about this, so repeat the check after every update. For Codex, also ask it to create `~/llsh-test` with its `apply_patch` tool. The hook must block this.

Because llsh is not implemented yet, only the agents' side has been checked: with these settings, Claude Code 2.1.358 and Codex 0.180 pass their commands to the program that is installed as `llsh`. The settings for `agy` are based on a user's report. The llsh [tests](spec.md#8-tests) will cover all of them.

### Restrict the agent's own tools

llsh confines what an agent starts through its shell. The tools that the agent uses to read and edit files are part of the agent and run outside the cage. So do programs that the agent starts without a shell, such as MCP servers. Keep the agent's own permission settings for them. These settings should stop the agent from reading your credentials and from editing `~/.config/llsh.conf` and the settings that select llsh.

For Claude Code, add this to `~/.claude/settings.json`. The list must name every path, because these tools, unlike llsh, do not consider file permissions:

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.gnupg/private-keys-v1.d/**)", "Read(~/.netrc)",
      "Read(~/.git-credentials)", "Read(~/.config/git/credentials)",
      "Read(~/.config/gh/**)", "Read(~/.docker/config.json)", "Read(~/.aws/**)",
      "Read(~/.azure/**)", "Read(~/.config/gcloud/**)", "Read(~/.kube/**)",
      "Read(~/.pypirc)", "Read(~/.npmrc)", "Read(~/.cargo/credentials*)",
      "Read(~/.pgpass)", "Read(~/.vault-token)", "Read(~/.local/share/keyrings/**)",
      "Read(~/.Xauthority)", "Read(~/.bash_history)",
      "Read(~/.claude/.credentials.json)", "Read(~/.codex/auth.json)",
      "Read(~/.gemini/oauth_creds.json)", "Read(~/.mozilla/**)",
      "Read(~/.config/google-chrome/**)", "Read(~/.config/chromium/**)",
      "Read(~/snap/firefox/**)", "Read(~/snap/chromium/**)",
      "Edit(~/.config/llsh.conf)", "Edit(~/.claude/settings.json)",
      "Edit(~/.local/bin/llsh)", "Edit(~/.local/lib/llsh/**)"
    ]
  }
}
```

A `Read` entry applies in every permission mode and also blocks the `Edit` and `Write` tools for its path. The entries are needed because in `auto` mode Claude Code reads files outside the repository without asking. `sandbox.credentials` is no substitute: it applies only to commands in Claude Code's sandbox.

The agent needs no instructions about llsh.

## 2. Set up common tasks

| Task | What you set up |
|---|---|
| [Work in a repository](#21-work-in-a-repository): edit, build, test, commit | Nothing. A rule if the agent works in several repositories |
| [Push, open pull requests, and sign commits](#22-push-open-pull-requests-and-sign-commits) | Nothing for SSH. For `gh`, store its token in a file once. A rule for GnuPG |
| [Run a development server](#23-run-a-development-server) and look at the page | Nothing |
| [Use Docker or another service](#24-use-docker-or-another-service) | A rule |
| [Let one agent run another](#25-let-one-agent-run-another) | A rule |
| [Change the system](#26-change-the-system) | Nothing. You run the steps that need `sudo` |
| [Use Claude Code's sandbox as well](#27-use-claude-codes-sandbox-as-well) | A rule and other Claude Code settings |
| [Run your own program outside the cage](#28-run-your-own-program-outside-the-cage) | A rule |
| [Access Windows files and programs from WSL](#29-access-windows-files-and-programs-from-wsl) | Nothing for a repository. A rule for everything else. A rule for drive `C:` delays the start of every command by up to about 10 ms |

All rules go into `~/.config/llsh.conf`.

### 2.1 Work in a repository

Reading code, editing, running tests and committing need no rule. A command can write to the whole repository in which the agent starts it, including all its worktrees, or, outside a repository, to the directory in which the agent starts it. Your home directory itself is never writable, so start the agent in a directory below it. If the agent changes its directory between two commands, the next command can write to the new directory and no longer to the first.

To let the agent clone, create worktrees beside a repository, or work in several repositories with one command, name the directory that contains them:

```
allow write ~/src/
```

If you start llsh yourself and need another directory only once, `llsh --add-dir ~/src/other` does the same without a rule. An agent's own `--add-dir` option is not enough: it applies to the agent's tools, and llsh does not see it.

Name a directory that you use only for work. `allow write ~/` has no effect, because your credentials are below your home directory, and llsh cannot protect anything inside a writable directory. For the same reason, you cannot make a file inside a work directory unreadable, such as `.env` in a repository: a `deny read` rule for it makes the whole repository unwritable, and every denial names your rule. Move the file elsewhere instead.

The download directories of pip, uv, npm, cargo and Go are writable. If another tool keeps its downloads elsewhere, its first attempt to write there is denied with a message. Add a rule such as `allow write ~/.gradle/caches/`. This rule does not make unreadable files there readable. If the tool also has to read them, the denial says so and names the rule `allow read ~/.gradle/caches`.

**npm with a private registry.** The registry address and credentials are in `~/.npmrc`, which is unreadable. npm therefore uses the public registry, and llsh says so. `allow read ~/.npmrc` makes the file readable for all commands.

**uv.** Downloads go to `~/.cache/uv`, which is writable. Python versions and tools go to `~/.local/share/uv`, where commands cannot write, because you also run these programs in your own terminal, outside the cage. Run `uv python install` and `uv tool install` yourself. If the agent needs `uvx`, set `UV_TOOL_DIR` for the agent to a directory below `~/.cache`.

### 2.2 Push, open pull requests, and sign commits

**SSH.** `git push`, `ssh`, `scp` and `rsync` work with your keys, and other commands cannot read the keys. If your key has a passphrase, add it to an `ssh-agent` with `ssh-add` before you start the coding agent. To stop the agent from logging in anywhere with your keys, write `deny outside ssh`.

**HTTPS.** Log in once with `gh auth login` and run `gh auth setup-git`. If `gh auth status` says `keyring`, log in again with `--insecure-storage`. The token is then in a file that no command except `gh` can read. The keyring is a service, and allowing access to it would expose more than this token.

The agent can write its `gh` commands in any form, such as `gh pr checks | grep fail` or `url=$(gh pr view --json url -q .url)`. The token stays unreadable to every other command:

```
$ cat ~/.config/gh/hosts.yml
cat: /home/ann/.config/gh/hosts.yml: Permission denied
llsh: denied: read ~/.config/gh/hosts.yml (cat). A default rule protects it because it may contain credentials. If this is needed, ask the user to add "allow read ~/.config/gh/hosts.yml" to ~/.config/llsh.conf.
```

Do not add this rule. `gh` can already read the file, and no other command needs it.

**Signing with GnuPG** needs access to the GnuPG key service:

```
allow outside gpg --status-fd=2 -bsau .*
allow outside gpg --keyid-format=long --status-fd=1 --verify .* -
    allow read ~/.gnupg
    allow write ~/.gnupg/
    allow connect $XDG_RUNTIME_DIR/gnupg/
```

The two `allow outside` rules match what Git runs to sign and to verify. Do not write `allow outside gpg` alone: with other arguments, `gpg` can export private keys and change the settings of its key service, which runs outside the cage.

Signing with SSH needs no rule.

**Limiting what the agent does on GitHub.** Use a token that has only the permissions you want to grant. Rules protect only against accidents. With this rule, no command merges a pull request with `gh pr merge`, and everything else works as before:

```
deny outside gh pr merge ...
```

The rule affects only the token that `gh` keeps in its file. If the agent's environment has a token in `$GH_TOKEN` or `$GITHUB_TOKEN`, every command can use it.

An `allow outside` rule of your own for `gh` replaces all default `allow outside` rules for `gh`. With these two rules, `gh` can only read:

```
allow outside gh (issue|pr) (checks|diff|list|status|view) ...
allow outside gh run (list|view) ...
```

`gh` still gets its access to the token from the default rules. If you also push over HTTPS, add `allow outside gh auth git-credential ...`. To allow more than the default rules do, copy their `gh` rules from [`defaults.conf`](../defaults.conf) and add your own.

A command that sets out to obtain the token can still get it through `gh`, as the design's [known limitations](design.md#8-known-limitations) explain.

### 2.3 Run a development server

Commands use the host's network, so `http://localhost:3000` is the same address for the agent, for its test browser and for your browser. The server keeps running after the command ends. A later command can use it, find it with `lsof -i :3000`, and stop it.

### 2.4 Use Docker or another service

Commands cannot use services that belong to you until you allow it. These rules allow two examples, tests that need a database in a container and an agent that restarts one of your user services:

```
allow outside docker
    allow connect $XDG_RUNTIME_DIR/docker.sock
    allow read ~/.docker
    allow write ~/.docker/
    allow env $*

allow outside systemctl --user (status|restart) web(\.service)?
allow outside systemctl (cat|is-.*|list-.*|show|status) ...
allow outside systemctl --no-pager (cat|is-.*|list-.*|show|status) ...
    allow connect $XDG_RUNTIME_DIR/bus
    allow connect $XDG_RUNTIME_DIR/systemd/private
```

**Docker.** The first group is broad. Docker can mount any directory, so a command that uses Docker can reach all your files. `allow env $*` lets a command set variables for `docker`, as in `TAG=test docker compose up`. This rule is appropriate only here, where such a command can already do everything.

The group is for rootless Docker, where a container has at most your own privileges, even with `--privileged`. The daemon of ordinary Docker runs as root. Do not write a rule for its socket: it would expose every file on the machine.

If a test framework talks to Docker directly, without the `docker` program, write the `allow connect` rule without indentation. It then applies to all commands.

**systemctl.** The second group is narrow. Its first rule allows two actions for one of your user services, with no further arguments. The next two rules repeat the default rules for system services, because your rules for a program replace the default rules for it.

**tmux.** A tmux server that the agent starts works without a rule. Your own tmux needs one rule, with your user ID from `id -u` in place of 1000:

```
allow connect /tmp/tmux-1000/
```

This rule exposes as much as the Docker group: whatever a command starts in your tmux runs outside the cage.

### 2.5 Let one agent run another

To let your agent ask a second agent for a review, or hand part of the work to it:

```
allow outside codex exec ...
    allow everything
```

The second agent runs outside the cage, as if you had started it, and can read its credentials. Only its own settings restrict it: its sandbox, or llsh if its settings [connect](#1-connect-your-agent) it.

llsh does not pass on the first agent's `BASH_ENV`. An agent that is connected only through this variable, such as `agy`, is therefore not connected when a command starts it. If you let commands start such an agent, leave its own sandbox on.

The second agent's own tools can edit your files, and options on its command line can change its settings. If this matters, list the options that you allow in place of `...`.

### 2.6 Change the system

Some tasks need a package, a file in `/etc`, or a new line in your `~/.bashrc`. The agent prepares the change. If it tries to apply the change, the command is denied, and the agent tells you what to run:

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
sudo: If sudo is running in a container, you may need to adjust the container configuration to disable the flag.
llsh: denied: elevated privileges for sudo. Commands cannot gain the privileges of root or another user. Ask the user to run it.
```

For your own files and directories that the agent has to change regularly, add an `allow write` rule.

### 2.7 Use Claude Code's sandbox as well

llsh does not restrict the network. Claude Code's sandbox does: it lets commands connect only to the hosts that you allow.

By default, the two do not work together: the sandbox's last step, which blocks Unix sockets, needs a mount, and [no rule can allow a mount](design.md#44-programs-without-any-cage). The settings below leave that step out, because llsh controls Unix sockets itself. The sandbox then needs one thing from llsh: commands reach the network through a socket of Claude Code and must be able to connect to it.

In `~/.claude/settings.json`, replace the `sandbox` entry:

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowAllUnixSockets": true,
      "allowedDomains": ["github.com", "registry.npmjs.org"]
    },
    "excludedCommands": ["gh *"]
  }
}
```

In `~/.config/llsh.conf`:

```
allow connect /tmp/claude-http-*.sock
```

A command can then do only what both the sandbox and llsh allow. Like the settings in section 1, these have not been tried with llsh itself. The combination has costs:

- Each directory that commands write to needs an entry in both files. In the Claude Code settings, this is `sandbox.filesystem.allowWrite`, which initially allows only the project directory and one directory for temporary files.
- `gh` cannot find its token in the sandbox, because the sandbox applies [the `Read` entries](#restrict-the-agents-own-tools) too, and applies them to every program. `excludedCommands` makes `gh` run with llsh alone. Its connections are then not restricted, and it cannot write to its `TMPDIR`. Whether the exclusion applies depends on how the command is written.
- llsh does not explain what the sandbox denies. `Read-only file system` and `Connection blocked by network allowlist` come from the sandbox.
- As in the sandbox alone, root-owned files appear to belong to `nobody`, and a command cannot reach a server that you started or that an earlier command started.

### 2.8 Run your own program outside the cage

This example lets the agent deploy with your script, which needs credentials:

```
allow outside ~/bin/deploy (staging|test)
    allow read ~/.config/deploy
```

The script and everything it starts can then read `~/.config/deploy`. The script gets the agent's environment variables, but not those that a command sets, as in `REGION=eu ~/bin/deploy test`. To pass one on, add the indented rule `allow env $REGION`. With `allow everything` in place of the `allow read` rule, the script runs without a cage.

Other arguments are not forbidden. `~/bin/deploy production` runs in the cage like any other command and fails because it cannot read the credentials. This protection works only if the credentials are unreadable to commands. If every user can read the file, add `deny read ~/.config/deploy`, without indentation.

The script must not be in a directory that commands can write to, because they could change it. If it is, the rule has no effect, and `llsh --rules` says so.

### 2.9 Access Windows files and programs from WSL

Commands cannot read the Windows drive `C:`. It holds the credentials of Windows programs, and WSL shows no file permissions that would tell which files these are. Commands see only the file names. A Git repository on this drive needs no rule if the agent starts its commands in it. For anything else, name the directory:

```
allow read /mnt/c/Users/ann/Downloads
```

To let commands write there too, add `allow write /mnt/c/Users/ann/Downloads/`.

**An `allow read` or `allow write` rule for drive `C:` delays the start of every command by up to about 10 ms.** For each command, llsh looks up the directory on this drive, which is slow to access from WSL, even if the command does not use the directory. A repository on this drive costs the same while the agent works in it. Otherwise llsh does not access the drive, and there is no delay. If you need a file only once, copy it into the repository yourself and add no rule.

**Do not make your whole Windows home directory readable.** The credentials in it would be readable too. Protecting them again with `deny read` rules costs much more time: llsh then has to look at every entry beside them, at about half a millisecond each, and a home directory can have more than a hundred.

Commands can read the other Windows drives without a rule. An `allow write` rule for one of them causes the same delay.

Windows programs would run outside the cage, so commands cannot start them. This rule lets commands use the clipboard:

```
allow outside clip.exe
    allow everything
```

## 3. When something is denied

A message that begins with `llsh: denied` says what was denied. `llsh: withheld` and `llsh: PROGRAM did not receive` say the same about an environment variable. If the program also reported an error of its own, look at that first: a program can continue without a file and fail for another reason. There are three possible responses:

- **The agent made a mistake.** Do nothing. The agent sees the message and changes its plan.
- **The operation is needed.** Add the rule that the message names to `~/.config/llsh.conf`. The agent's next command uses it, and nothing has to be restarted. Only an interactive shell that you started yourself keeps the rules that it started with. For a file on a Windows drive, first read [what such a rule costs](#29-access-windows-files-and-programs-from-wsl). If a file is unreadable, do not change its permissions, because that makes it readable to every user on the machine. If only one program has to read it, write [a rule for that program](#28-run-your-own-program-outside-the-cage) instead of the `allow read` rule.
- **You do it yourself**, in your own terminal.

If a program that has a rule runs with arguments that the rule does not cover, it has no more access than other commands. If it then fails, the message begins with the program's name, as in `llsh: gh ran without extra access`.

If a command fails and no llsh message follows its output, the cage is usually not the cause. To make sure:

- Run the command in your own terminal, once in bash and once in `llsh`.
- `llsh --explain gh pr list` shows what happens to a program that has a rule.
- `llsh --rules` shows every rule in effect, including the default rules.

A few statically linked programs produce no message for files. The [specification](spec.md#54-programs-that-bypass-the-c-library) explains how to read their own messages.
