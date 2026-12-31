# Using llsh with a coding agent

The [README](../README.md) describes the state of llsh. This guide shows what you set up to connect your agent to llsh, and which rules common tasks need. [llsh(1)](../man/llsh.1.pod) and [llsh.conf(5)](../man/llsh.conf.5.pod) define the terms that it uses, the options of llsh, and the rules.

1. [Connect your agent](#1-connect-your-agent)
2. [Set up common tasks](#2-set-up-common-tasks)
3. [When something is denied](#3-when-something-is-denied)

## 1. Connect your agent

You need no rule to begin with. [Section 2](#2-set-up-common-tasks) says which tasks need one.

Every agent needs the same three changes:

- **Make llsh its shell.** If the agent has a setting for its shell, enter `/home/ann/.local/lib/llsh/bin/bash`. This is llsh itself. It is installed under the name `bash` as well, because some agents accept only a shell whose name they know. In addition, set the environment variables `BASH_ENV` and `SHLVL` as shown below. For an agent without a shell setting, this is the only way to connect it. For the others, it is a safeguard in case the shell setting is wrong: every bash that the agent starts for a command line or a script then hands it over to llsh, or kills itself if llsh is not installed. If you remove llsh, remove these settings too, because otherwise every command line of the agent fails. [llsh(1)](../man/llsh.1.pod#use-by-an-agent) describes how this works, and in which cases it does not.
- **Turn off the agent's own sandbox for commands.** llsh replaces it. If it stays on, llsh runs inside it. Both then restrict every command or, as with Claude Code, no command runs at all.
- **Remove what you added only because of the agent's sandbox.** Hooks, skills and instructions that were written for the sandbox would keep blocking commands and giving wrong advice. The agent needs no instructions about llsh. Other hooks can stay. A hook that is a bash script runs in the cage too, because its bash reads `BASH_ENV`. If it reads a path that commands cannot read, or writes where commands cannot write, it needs a rule.

Replace `/home/ann` in the examples with your home directory. Write it in full, because agents often do not expand `~` in a path. In the value of `BASH_ENV`, `~` can stay, because bash expands it. If you installed llsh in `/usr/local`, write `/usr/local` in place of `~/.local` and `/home/ann/.local`. llsh then reads `/etc/llsh.conf` instead of `~/.config/llsh.conf`, and you need root privileges to change this file.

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

`CLAUDE_CODE_SHELL` alone is not enough. If its path is wrong, Claude Code uses `/bin/bash` without a warning.

The sandbox must be off. If it is on, every command fails with `apply-seccomp: mount(MS_PRIVATE): Operation not permitted` or a similar message. To use the sandbox together with llsh, for example to restrict the network, see [section 2.7](#27-use-claude-codes-sandbox-as-well).

The project settings in `.claude/settings.json` and `.claude/settings.local.json` of a repository override the settings in `~/.claude/settings.json`, so check these two files for a `sandbox` entry. Also check them for `CLAUDE_CODE_SHELL` and `BASH_ENV`, above all in someone else's repository: these variables can turn llsh off, and not only the author of the repository but also a command can write them there. To make this check unnecessary, put the settings above into the [managed settings](https://code.claude.com/docs/en/managed-settings), a root-owned file that no project can override.

Claude Code saves your aliases and functions in a file in `~/.claude/shell-snapshots`, and every later command line reads them from this file. Both happen in the cage, where they work only if you add two rules to `~/.config/llsh.conf`:

```
allow write ~/.claude/shell-snapshots/
allow read ~/.claude/shell-snapshots
```

Without these rules, command lines still run, but each of them reads your whole shell profile again.

### Codex CLI

Codex always starts the login shell of your account and has no shell setting. The login shell must be bash. In `~/.codex/config.toml`:

```toml
sandbox_mode = "danger-full-access"    # Codex's sandbox is off; llsh takes its place

[shell_environment_policy]
set = { BASH_ENV = '$(~/.local/bin/llsh --bash-env || kill -9 $$)', SHLVL = "1" }

# Codex's file-editing tool has to go through llsh as well
[[hooks.PreToolUse]]
matcher = "^apply_patch$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '''echo "apply_patch must run as a shell command. Put another command in front of it: true; apply_patch <<'EOF'" >&2; exit 2'''
```

**Do not leave the hook out.** `sandbox_mode` also applies to `apply_patch`, Codex's built-in tool for editing files. With `danger-full-access`, this tool can change any of your files without asking. llsh cannot confine it, because Codex makes the change itself and starts no program. This is so even if the agent writes a command line that begins with `apply_patch`. The hook blocks the tool and tells the agent to put another command in front, as in `true; apply_patch ...`. Codex then starts `apply_patch` as a program. This program runs in the cage and can change only what commands can change.

Codex runs a hook only after you approve it. Start `codex` once in a terminal and approve the hook when Codex asks. Without your approval, `codex exec` skips the hook and does not say so.

If you do not want the hook, leave Codex's sandbox on and do not connect Codex to llsh. The same setup is suitable if you use Codex only as a helper that [another agent runs](#25-let-one-agent-run-another).

### Antigravity CLI (`agy`)

`agy` always starts bash. Set the two variables when you start it:

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)' SHLVL=1 agy
```

In `~/.gemini/antigravity-cli/settings.json`, set `"enableTerminalSandbox": false`. Do not use the `auto` mode, which turns the sandbox on.

### Other agents

If the agent has a shell setting, set it to `/home/ann/.local/lib/llsh/bin/bash`. Start the agent with `BASH_ENV` and `SHLVL` as shown for `agy`. For an agent without a shell setting, the two variables are sufficient if it runs its command lines with `bash -c`. An agent that has no shell setting and starts `sh`, zsh or an interactive bash (`bash -i`) cannot be connected, because these shells do not read `BASH_ENV`.

### Check the setup

Ask the agent to run `echo x > ~/llsh-test`. If the setup is correct, the agent reports a message that begins with `llsh: denied`. If the file is created instead, the agent is not using llsh. No agent warns about this, so repeat the check after every update of the agent. With Codex, also ask for the file to be created with the `apply_patch` tool. If the setup is correct, the hook blocks the tool.

Because llsh is not implemented yet, only the agents' side has been checked: with these settings, Claude Code 2.1.358 and Codex 0.180 pass their command lines to a program at the path of `llsh`. The settings for `agy` are based on a user's report. The llsh [tests](spec.md#5-tests) will cover all of them.

### Restrict the agent's own tools

llsh confines what an agent starts through its shell. The tools that the agent uses to read and edit files are part of the agent, and llsh does not confine them. The same is true of programs that the agent starts without a shell, such as MCP servers. Keep the agent's own permission settings for them. These settings should stop the agent from reading your credentials, and from editing `~/.config/llsh.conf` and the settings that connect the agent to llsh.

For Claude Code, add this to `~/.claude/settings.json`. The list is longer than the default `deny read` rules in [llsh.conf(5)](../man/llsh.conf.5.pod#credentials). Claude Code's tools do not consider the mode of a file, so the list also has to name the files that llsh recognizes as [private](../man/llsh.conf.5.pod#private-files) by their mode, such as `~/.vault-token`. Add every other file in which you keep credentials:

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

A `Read` entry applies in every permission mode and also blocks the `Edit` and `Write` tools for its path. The entries are needed because in `auto` mode Claude Code reads files outside the repository without asking. The setting `sandbox.credentials` is no substitute, because it applies only to commands in Claude Code's sandbox.

## 2. Set up common tasks

| Task | What you set up |
|---|---|
| [Work in a repository](#21-work-in-a-repository): edit, build, test, commit | Nothing. A rule if commands have to write outside the [start directory](../man/llsh.conf.5.pod#start-directory), for example to a second repository |
| [Push, open pull requests, and sign commits](#22-push-open-pull-requests-and-sign-commits) | Nothing for SSH. `gh` must store its token in a file, not in the keyring. Rules for signing with GnuPG |
| [Run a development server](#23-run-a-development-server) and look at the page | Nothing |
| [Use Docker or another service](#24-use-docker-or-another-service) | Rules |
| [Let one agent run another](#25-let-one-agent-run-another) | Rules |
| [Change the system](#26-change-the-system) | Nothing. You run the steps that need `sudo` |
| [Use Claude Code's sandbox as well](#27-use-claude-codes-sandbox-as-well) | A rule and other Claude Code settings |
| [Run your own program outside the cage](#28-run-your-own-program-outside-the-cage) | Rules |
| [Access Windows files and programs from WSL](#29-access-windows-files-and-programs-from-wsl) | Nothing if the start directory is a Git repository on drive `C:`. Rules for any other directory on this drive, and for each Windows program |

The rules shown in this section go into `~/.config/llsh.conf`. [llsh.conf(5)](../man/llsh.conf.5.pod) describes their syntax and lists the [default rules](../man/llsh.conf.5.pod#default-rules).

**How to read a rule.** With the following two rules, `~/bin/deploy` runs outside the cage if its first argument is `staging` or `test`. Each element after the program is a regular expression for one argument, and `...` stands for any number of further arguments. The indented rule applies to the `allow outside` rule above it. [Section 2.8](#28-run-your-own-program-outside-the-cage) uses a similar pair of rules.

```
allow outside ~/bin/deploy (staging|test) ...
    allow read ~/.config/deploy
```

### 2.1 Work in a repository

Reading code, editing, running tests and committing in the start directory need no rule. Start the agent in a directory below your home directory, not in the home directory itself, which is never writable. If the agent changes its working directory between two command lines, the start directory changes with it.

To let the agent clone, create worktrees beside a repository, or write to several repositories in one command line, write an `allow write` rule for the directory that contains the repositories:

```
allow write ~/src/
```

If you run llsh in your own terminal, without an agent, you can add a directory for one session with [`llsh --add-dir ~/src/other`](../man/llsh.1.pod#options). For an agent, use a rule. An agent can have an `--add-dir` option of its own, but this option applies to the agent's tools and has no effect on llsh.

Name a directory that you use only for work. llsh does not make a directory writable if it is a [protected path](../man/llsh.conf.5.pod#protected-paths) or contains one. Your home directory is such a path, and so is a path that a `deny read` or `deny write` rule names. `allow write ~/`, for example, has no effect.

For this reason, do not write a `deny read` rule for a file in a repository, such as `.env`. Commands then cannot read the file, but llsh no longer makes the repository writable, and the messages about the denied writes name the `deny read` rule. Only if the agent starts in a subdirectory that does not contain the file can commands write to this subdirectory. To keep such a file from commands, move it out of the repository.

The default rules make the download directories of pip, uv, npm, cargo and Go writable. Another tool may keep its downloads in a different directory. llsh then denies the writes, and its message names the rule to add, for example `allow write ~/.gradle/caches/`. An `allow write` rule does not allow reading: commands still cannot read a [private](../man/llsh.conf.5.pod#private-files) file in this directory. If the tool fails for this reason, the message names the second rule to add, `allow read ~/.gradle/caches`.

**npm with a private registry.** The address of the registry and the credentials for it are in `~/.npmrc`, which a default rule keeps commands from reading. npm therefore uses the public registry, and llsh reports that npm could not read `~/.npmrc`. If you accept that every command can read these credentials, add the rule `allow read ~/.npmrc`.

**uv.** Downloads go to `~/.cache/uv`, which is writable. Python versions and tools go to `~/.local/share/uv`. Commands cannot write to this directory, because they could otherwise replace programs that you also run in your own terminal, without a cage. Run `uv python install` and `uv tool install` in your own terminal. If the agent needs `uvx`, set `UV_TOOL_DIR` for the agent to a directory below `~/.cache`.

### 2.2 Push, open pull requests, and sign commits

**SSH.** A default rule lets `ssh` run outside the cage, where it can read and write `~/.ssh` and connect to your `ssh-agent`. `git push`, `scp` and `rsync` work with your keys because they start `ssh`. Commands cannot read `~/.ssh`. If your key has a passphrase, add the key to an `ssh-agent` with `ssh-add` before you start the coding agent. To prevent the agent from logging in anywhere with your keys, add the rule `deny outside ssh`. `ssh` then runs in the cage and cannot read them, so pushing over SSH, `scp` and `rsync` fail too.

**HTTPS.** Log in once with `gh auth login` and run `gh auth setup-git`. If `gh auth status` says `keyring`, log in again with `--insecure-storage`. After this login, the token is in a file in `~/.config/gh`. The default rules keep commands from reading this directory, and let `gh` run outside the cage with most of its subcommands, where it can read the directory. A token in the keyring does not work: `gh` cannot connect to the keyring, which is a service that runs under your account, and a rule that allowed the connection would expose more than this token.

The agent can use `gh` in command lines of any form, such as `gh pr checks | grep fail` or `url=$(gh pr view --json url -q .url)`. Commands still cannot read the file with the token:

```
$ cat ~/.config/gh/hosts.yml
cat: /home/ann/.config/gh/hosts.yml: Permission denied
llsh: denied: read ~/.config/gh/hosts.yml (cat). A default rule makes it unreadable because it may contain credentials. If this is needed, ask the user to add "allow read ~/.config/gh/hosts.yml" to ~/.config/llsh.conf.
```

Do not add the rule that this message suggests. Only `gh` needs to read this file.

**Signing with GnuPG** needs the following rules, which let `gpg` use `~/.gnupg` and connect to the key service of GnuPG:

```
allow outside gpg --status-fd=2 -bsau .*
allow outside gpg --keyid-format=long --status-fd=1 --verify .* -
    allow read ~/.gnupg
    allow write ~/.gnupg/
    allow connect $XDG_RUNTIME_DIR/gnupg/
```

The two `allow outside` rules match the arguments with which Git starts `gpg` to sign and to verify. Do not write `allow outside gpg` without arguments. This rule would match every use of `gpg`, and `gpg` can also export private keys and change the settings of its key service, which runs without a cage.

Signing with SSH needs no rule.

**Limiting what the agent does on GitHub.** Use a token that has only the permissions you want to grant. A rule for `gh` prevents only accidents, because a command can deliberately reach the same result in another way. With the following rule, `gh pr merge` runs in the cage, where `gh` cannot read its token, and the other subcommands work as before:

```
deny outside gh pr merge ...
```

All that this rule does is keep `gh pr merge` from reading the file with the token. If the environment of the agent contains a token in `$GH_TOKEN` or `$GITHUB_TOKEN`, every command receives it, and so does `gh` in the cage. No default rule prevents this. You can prevent it with `deny env $GH_TOKEN $GITHUB_TOKEN`.

An `allow outside` rule of your own for `gh` replaces all default `allow outside` rules for `gh`. With the following two rules, `gh` can read the token only for the subcommands that display issues, pull requests and workflow runs:

```
allow outside gh (issue|pr) (checks|diff|list|status|view) ...
allow outside gh run (list|view) ...
```

The indented default rules for `gh`, which let it read `~/.config/gh`, also apply to your `allow outside` rules for `gh`, so you need not repeat them. If you also push over HTTPS, add `allow outside gh auth git-credential ...`. To allow more than the default rules do, copy the default `allow outside` rules for `gh` from [llsh.conf(5)](../man/llsh.conf.5.pod#github-cli) into `llsh.conf` and add your own to them.

A command that is written to steal the token can still get it through `gh`, as the design explains in [What llsh does not prevent](design.md#9-what-llsh-does-not-prevent).

### 2.3 Run a development server

Commands use the host's network, so `http://localhost:3000` is the same address for the agent, for its test browser and for your browser. A server that a command starts in the background keeps running after the command ends. A later command can connect to this server, find it with `lsof -i :3000`, and stop it.

### 2.4 Use Docker or another service

Commands cannot connect to the Unix socket of a service that runs under your account, such as rootless Docker, `systemd --user` or your tmux server, unless a command started the service or a rule allows the connection. The following rules cover two cases: tests that need a database in a container, and an agent that restarts one of your user services:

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

**Docker.** The first group gives commands access to all of your files, because Docker can mount any directory into a container. A program outside the cage receives the variables of the agent, but not those that a command sets. `allow env $*` also passes on every variable that a command sets, as in `TAG=test docker compose up`. This includes variables such as `LD_PRELOAD`, through which a command can load its own code into `docker`. The rule is acceptable here only because a command that can use Docker can reach all of your files in any case.

The group is for rootless Docker, where a container has at most your own privileges, even with `--privileged`. The daemon of a rootful Docker installation runs as root. Do not write a rule for the socket of this daemon: such a rule would give commands access to every file on the machine.

If a test framework connects to the Docker socket itself, without starting the `docker` program, write the `allow connect` rule without indentation. The rule then applies to all commands.

**systemctl.** The first rule of the second group matches `systemctl --user status` and `systemctl --user restart` for the user service `web`, without further arguments. The next two rules repeat the default `allow outside` rules for `systemctl`. This is necessary because your own `allow outside` rules for a program replace the default ones. The indented rules let `systemctl` connect to `systemd --user`; the default rules contain no such rule.

**tmux.** A tmux server that a command started needs no rule. To let commands connect to a tmux server that you started yourself, add this rule, with your user ID from `id -u` in place of 1000:

```
allow connect /tmp/tmux-1000/
```

This rule gives commands at least as much access as the rules for Docker. A program that a command starts through your tmux server runs without a cage and can do what you can.

### 2.5 Let one agent run another

The following two rules let your agent ask a second agent for a review, or hand part of the work to it:

```
allow outside codex exec ...
    allow everything
```

Because of `allow everything`, the second agent runs without a cage and can read every file that you can read, including the file with its own credentials. As in the cage, `sudo` and other setuid programs gain no privileges. Apart from this, only the second agent's own settings restrict it: its sandbox, or llsh if its settings [connect](#1-connect-your-agent) it.

Even with `allow everything`, llsh removes `BASH_ENV` from the environment that the second agent receives. An agent that gets this variable only from the environment in which it is started, such as `agy`, is therefore not connected when a command starts it. If you let commands start such an agent, leave its own sandbox on.

The second agent's own tools can edit your files, and options on its command line can change its settings. To limit the options, write the ones that you allow in place of `...` in the rule.

### 2.6 Change the system

A command cannot install a system package, write a file in `/etc`, or add a line to your `~/.bashrc`. The agent can prepare such a change in the repository, and you apply it. If a command tries to make such a change itself, llsh denies the operation and tells the agent to ask you:

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
sudo: If sudo is running in a container, you may need to adjust the container configuration to disable the flag.
llsh: denied: elevated privileges for sudo. Commands cannot gain the privileges of root or another user. Ask the user to run it.
```

For a file or directory of your own that commands have to change regularly, add an `allow write` rule that names it.

### 2.7 Use Claude Code's sandbox as well

llsh does not restrict the network. Claude Code's sandbox does: it lets commands connect only to the hosts that you allow.

By default, the sandbox and llsh do not work together: the last step of the sandbox's setup, which blocks Unix sockets, needs a mount, which the cage denies, and [no rule can name the program that performs this step](design.md#44-programs-without-a-cage). The setting `allowAllUnixSockets` below leaves this step out. Nothing is lost, because llsh controls Unix sockets itself. llsh then needs one rule: in the sandbox, commands reach the network through a Unix socket of Claude Code, and the rule lets them connect to it.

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

A command can then do only what the sandbox and llsh both allow. The combination has the following disadvantages:

- A command can write to a directory only if both llsh and the sandbox allow it. For the sandbox, the directory needs an entry in `sandbox.filesystem.allowWrite` in the Claude Code settings; without entries, the sandbox allows only the project directory and one directory for temporary files.
- In the sandbox, `gh` cannot read the file with its token, because the sandbox applies [the `Read` entries](#restrict-the-agents-own-tools) to every program, including `gh`. `excludedCommands` makes `gh` run without the sandbox, confined by llsh alone. The sandbox then does not restrict the connections of `gh`. Claude Code decides by the wording of the command line whether to exclude it. If it does not exclude it, `gh` runs in the sandbox and fails.
- llsh does not explain what the sandbox denies. The messages `Read-only file system` and `Connection blocked by network allowlist` come from the sandbox.
- Root-owned files appear to belong to `nobody`, and a command cannot reach a server that you started or that an earlier command started.

### 2.8 Run your own program outside the cage

This example lets the agent deploy with your script, which needs credentials:

```
allow outside ~/bin/deploy (staging|test)
    allow read ~/.config/deploy
```

When a command starts `~/bin/deploy` with the argument `staging` or `test`, the script runs outside the cage. It does not matter whether the command writes the path or finds the script through `PATH`. The script and the programs that it starts can then do what a command can do, and can also read `~/.config/deploy`. If the script starts a program with an `allow outside` rule of its own, such as `ssh`, that program gets the access of its own rule instead.

The script receives the environment variables of the agent, but not a variable that the command sets, as in `REGION=eu ~/bin/deploy test`. To pass `REGION` on to the script, add the indented rule `allow env $REGION`. To run the script without a cage, write `allow everything` in place of the `allow read` rule.

The rule does not stop the script from running with other arguments. `~/bin/deploy production` runs in the cage, and it can deploy if commands can read `~/.config/deploy`. To make sure that they cannot, whatever the mode of this path is, add the rule `deny read ~/.config/deploy`, without indentation. The indented `allow read` rule still lets the script read the path.

Do not keep the script in a directory to which commands can write, because a command could change it. For a script in such a directory, the rule [has no effect](../man/llsh.conf.5.pod#rules-without-effect), and `llsh --rules` says so.

### 2.9 Access Windows files and programs from WSL

The [default rules](../man/llsh.conf.5.pod#windows-files-and-programs-in-wsl) keep commands from reading the files on the Windows drive `C:`. One case needs no rule: if the start directory is a Git repository on this drive, commands can read and write it, unless the repository is a Windows home directory itself, such as `/mnt/c/Users/ann`. To make any other directory on the drive readable, write an `allow read` rule for it:

```
allow read /mnt/c/Users/ann/Downloads
```

To let commands write to that directory as well, add `allow write /mnt/c/Users/ann/Downloads/`.

**An `allow read` or `allow write` rule for a path on drive `C:` delays the start of every command line by about 10 ms.** Each time llsh starts, it looks up the path of the rule on this drive, even if the command line does not use it, and access to this drive from WSL is slow. A start directory on this drive causes the same delay. Without such a rule or start directory, llsh does not access the drive, and there is no delay. If you need a file only once, copy it into the repository yourself and add no rule.

**Do not make your whole Windows home directory readable.** Commands could then read the credentials in it too. Excluding them again with `deny read` rules costs much more time. Each time llsh starts, it then has to look at all the other entries of the directories that contain them. This takes about half a millisecond for each entry, and a home directory can have more than a hundred entries.

Commands can read the other Windows drives without a rule. A rule for a path on one of these drives, or a start directory there, causes the same delay as on drive `C:`.

A Windows program would run without a cage, so the default rules prevent commands from starting one. The following two rules let commands start `clip.exe`, which copies its input to the Windows clipboard:

```
allow outside clip.exe
    allow everything
```

## 3. When something is denied

A message that begins with `llsh: denied` says what was denied. If the program also reported an error of its own, read that error first: a program can continue without a file and fail for another reason. There are three ways to respond to a message from llsh:

- **The agent made a mistake.** Do nothing. The agent sees the message and changes its plan.
- **The operation is needed.** Add the rule that the message names to `~/.config/llsh.conf`. The rule applies from the agent's next command line on; an interactive llsh shell has to be started again. For a file on a Windows drive, first read [what such a rule costs](#29-access-windows-files-and-programs-from-wsl). If the message says that the permissions of a file make it private, do not change the permissions: every user of the machine could then read the file. If only one program has to read the file, write [a rule for that program](#28-run-your-own-program-outside-the-cage) instead of the `allow read` rule.
- **You do it yourself**, in your own terminal.

Three other messages do not report a denied operation:

- `llsh: gh ran without extra access` means that `gh` ran in the cage and failed. It ran there because no `allow outside` rule matched its arguments, or because a `deny outside` rule did.
- `llsh: withheld` means that a `deny env` rule kept an environment variable from a program.
- `llsh: PROGRAM did not receive` means that a program outside the cage did not receive a variable that a command had set, because no `allow env` rule names it.

If a command line fails and no message from llsh follows its output, the cage is usually not the cause. To make sure:

- Run the command line in your own terminal, first in bash and then in the shell that `llsh` starts. If it fails only in the second, the cage is the cause.
- Run `llsh --explain gh pr list` to see whether `gh` would run outside the cage with these arguments, and which rule decides. This does not start `gh`.
- Run `llsh --rules` to see all rules, including the default rules.

For some statically linked programs, among them some Rust programs, llsh prints no message about a denied file. The [specification](spec.md#24-programs-that-bypass-the-c-library) says which programs these are. If the error message of such a program names a path, look for the path in the output of `llsh --rules`, which lists everything that commands cannot read.
