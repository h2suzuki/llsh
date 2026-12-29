# Using llsh with a coding agent

This document is for you if you have [installed](../README.md#install) llsh and want your agent to use it. It says what you set up, and what the agent then sees.

1. [Connect your agent](#1-connect-your-agent) (E)
2. [What to set up for which work](#2-what-to-set-up-for-which-work) (B, C)
3. [When something is refused](#3-when-something-is-refused) (D)

## 1. Connect your agent

llsh needs no rules from you. Commands can write in the repository or directory in which the agent starts them.

Every agent needs the same three things:

- **llsh as its shell.** Some agents have a setting for the shell. For the others, and as a safeguard for all, `BASH_ENV` makes bash hand its command over to llsh. If llsh is missing or the path is wrong, this value stops bash, and the command does not run. `SHLVL` is needed because bash would otherwise ignore `BASH_ENV` in some cases.
- **Its own sandbox for commands switched off.** llsh takes its place. Otherwise llsh would run inside this sandbox, with all its problems, and there would be two sets of rules.
- **No remains of the old sandbox.** Remove the hooks, skills and instructions that you have made only because of it. They would go on refusing commands and giving wrong advice. Hooks with another purpose can stay. If they are bash scripts, they run in the cage, too, and need a rule for what they write or read there.

The examples use `/home/ann`. Settings for a path often do not know `~`, so write your own home directory in full. In the value of `BASH_ENV`, bash resolves the `~`. If you have installed llsh into `/usr/local`, write this in place of `~/.local` and `/home/ann/.local`.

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

Both ways to llsh are needed. With `CLAUDE_CODE_SHELL` alone, Claude Code takes `/bin/bash` without a warning if the path is wrong.

The last line is needed as well. With its sandbox on, Claude Code runs no command at all through llsh: the last step of the sandbox runs in the cage, and has to mount something, which is not possible there. Every command then ends with `apply-seccomp: mount(MS_PRIVATE): Operation not permitted` or a similar message. Look for `sandbox` in `.claude/settings.json` and `.claude/settings.local.json` of the project as well, because they win over your own settings. For the same reason, look there for `CLAUDE_CODE_SHELL` and `BASH_ENV` before you work in a repository of somebody else: its settings can switch llsh off. Settings that no project can change are [managed settings](https://code.claude.com/docs/en/managed-settings), in a file that belongs to root. If you need both, for example for the limit of the network, see [section 2.7](#27-keep-the-sandbox-of-claude-code-as-well).

Claude Code saves your aliases and functions once, in `~/.claude/shell-snapshots`, and each command reads them there. In the cage, this needs two lines in `~/.config/llsh.conf`:

```
allow write ~/.claude/shell-snapshots
allow read ~/.claude/shell-snapshots
```

Without them, everything works as well, but each command reads your whole profile again.

### Codex CLI

Codex always starts the login shell of your account, so it cannot be given another one. This has to be bash. In `~/.codex/config.toml`:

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

**Do not leave the hook out.** Codex has one setting for its commands and for `apply_patch`, its own tool that edits files. With `danger-full-access`, this tool can change every file of yours without asking. llsh does not see it, because Codex makes the change itself and starts no program, even if the agent writes `apply_patch` into the shell. The hook refuses this, and tells the agent how to start `apply_patch` as a program. It is then in the cage, and can change what every other command can change.

Codex runs a hook only after you have agreed to it. Start `codex` once in a terminal, and confirm the hook when it asks. Without your consent, `codex exec` leaves the hook out and does not say so.

If you do not want this, leave the sandbox of Codex on, and do not connect it to llsh. As a helper that [another agent calls](#25-let-one-agent-call-another), Codex does not have to be connected.

### Antigravity CLI (`agy`)

`agy` always starts bash as well. Start it with

```sh
BASH_ENV='$(~/.local/bin/llsh --bash-env || kill -9 $$)' SHLVL=1 agy
```

In `~/.gemini/antigravity-cli/settings.json`, set `"enableTerminalSandbox": false`, and do not use the mode `auto`, which switches the sandbox on.

### Another agent

Look for its setting for the shell, and give it `~/.local/lib/llsh/bin/bash`. Start it with `BASH_ENV` and `SHLVL` as above. If there is no setting for the shell, this alone works for an agent that runs its commands with `bash -c`. It does not work if the agent starts `sh`, zsh, or an interactive bash (`bash -i`). Such an agent cannot be connected.

### Check it

Ask the agent to run `echo x > ~/llsh-test`. It has to report a line that begins with `llsh: refused`. If the file is created instead, the agent does not use llsh, and its commands are not confined. No agent gives a warning about this, so repeat the check after an update. For Codex, also ask it to create `~/llsh-test` with its tool `apply_patch`. The hook has to refuse this.

llsh is not implemented yet, so only the agents could be examined. With these settings, Claude Code 2.1.358 and Codex 0.180 hand their commands over. The setting for `agy` follows from the report of a user. The [tests](spec.md#8-tests) of llsh will cover all of them.

### The tools of the agent itself

llsh confines what an agent starts through its shell. The tools with which it reads and edits files are part of the agent and run outside the cage. So do programs that the agent starts without a shell, such as MCP servers. Keep the rules that your agent has for them. They should forbid it to read your logins, and to edit `~/.config/llsh.conf` and the setting that selects llsh. For Claude Code, add this to `~/.claude/settings.json`. It has to name every place, because these tools do not look at the permissions as llsh does:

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

A `Read` line holds in every permission mode, and also stops the tools `Edit` and `Write` at this path. It is needed: in the mode `auto`, Claude Code reads files outside the repository without asking. The setting `sandbox.credentials` does not replace it, because it is only for commands in the sandbox of Claude Code.

The agent needs no instructions about llsh.

## 2. What to set up for which work

| Work | You set up |
|---|---|
| [edit, build, test, commit](#21-work-in-a-repository) | nothing. A rule for work in several repositories |
| [push, open a pull request, sign](#22-push-open-a-pull-request-sign) | nothing for ssh. For `gh`, once, its login in a file. A rule for GnuPG |
| [run a server and look at it](#23-run-a-server-and-look-at-it) | nothing |
| [use Docker or another service](#24-use-docker-or-another-service) | a rule |
| [let one agent call another](#25-let-one-agent-call-another) | a rule |
| [change the system](#26-change-the-system) | nothing. You do the step that needs `sudo` |
| [keep the sandbox of Claude Code as well](#27-keep-the-sandbox-of-claude-code-as-well) | a rule, and other settings of Claude Code |
| [run a program of your own outside the cage](#28-run-a-program-of-your-own-outside-the-cage) | a rule |
| [use files and programs of Windows, in WSL](#29-use-files-and-programs-of-windows-in-wsl) | nothing for a repository. A rule for everything else, which makes every command start later |

All rules are lines in `~/.config/llsh.conf`.

### 2.1 Work in a repository

*You ask the agent to fix a defect. It reads the code, edits, runs the tests, and commits.*

This needs no rule. A command can write in the whole repository in which the agent starts it, with all of its worktrees. If your work is not in a repository, it can write in the directory in which the agent starts it. Your home directory itself is never opened, so start the agent in a directory below. If the agent changes its directory between two commands, the next one can write there, and no longer in the first place.

If the agent shall also clone, make worktrees beside a repository, or work in several repositories with one command, name the directory that contains it:

```
allow write ~/src/
```

If you start llsh yourself and need another directory only this once, `llsh --add-dir ~/src/other` does it without a line. The option `--add-dir` of an agent is not enough: it is for the tools of the agent, and llsh does not see it.

This has to be a directory of its own. `allow write ~/` has no effect, because the logins lie below. For the same reason, nothing inside a directory with work can be closed, such as `.env` in a repository. If you write `deny read` for it, the repository is not opened any more, and every refusal names your line. Move the file to another place instead.

The download directories of pip, uv, npm, cargo and Go are open. If another tool keeps its downloads somewhere else, the first attempt says so, and you add a line, such as `allow write ~/.gradle/caches/`. This line does not open what is closed there. If the tool also has to read closed files, the refusal says so, and names the line `allow read ~/.gradle/caches`.

**npm with a private registry** has the address and the login in `~/.npmrc`, which is closed. npm then goes on with the public registry, and llsh says so. `allow read ~/.npmrc` opens the file for all commands.

**uv** keeps downloads in `~/.cache/uv`, which works. It installs Python versions and tools into `~/.local/share/uv`, and there commands cannot write: your own terminal runs these programs, outside the cage. Run `uv python install` and `uv tool install` yourself. If the agent shall use `uvx`, set `UV_TOOL_DIR` to a directory below `~/.cache` for it.

### 2.2 Push, open a pull request, sign

*The agent has finished and shall push its branch and open a pull request.*

**With ssh.** `git push`, `ssh`, `scp` and `rsync` work with your keys, and other commands cannot read them. If your key has a passphrase, put it into an `ssh-agent` with `ssh-add` before you start the coding agent.

If the agent shall not log in anywhere with your keys, write `deny outside ssh`.

**With https.** Log in once with `gh auth login`, and run `gh auth setup-git`. If `gh auth status` says `keyring`, repeat the login with `--insecure-storage`. The login is then in a file, which llsh closes to all commands but `gh`. The keyring is a service, and to open it would open more than this login.

The agent writes its commands as it likes: `gh pr checks | grep fail`, or `url=$(gh pr view --json url -q .url)`. It does not come across the login:

```
$ cat ~/.config/gh/hosts.yml
cat: /home/ann/.config/gh/hosts.yml: Permission denied
llsh: refused: read ~/.config/gh/hosts.yml (cat). A default rule closes it, because logins can be there. If this is needed, ask the user to add "allow read ~/.config/gh/hosts.yml" to ~/.config/llsh.conf.
```

Do not add this line. `gh` can read the file already, and no other command needs it.

**Signing with GnuPG** needs its key service:

```
allow outside gpg --status-fd=2 -bsau .*
allow outside gpg --keyid-format=long --status-fd=1 --verify .* -
    allow read ~/.gnupg
    allow write ~/.gnupg/
    allow connect $XDG_RUNTIME_DIR/gnupg/
```

The two lines are what git uses to sign and to verify. Do not write `allow outside gpg` alone: with other arguments, `gpg` exports private keys, and changes the settings of its key service, which runs outside the cage.

Signing with ssh needs no rule.

**To limit what the agent does at GitHub**, use a login that has only the rights that you want to give. Rules help against an accident. With this line, no command merges a pull request with `gh pr merge`, and everything else stays as it is:

```
deny outside gh pr merge ...
```

This is about the login that `gh` keeps in its file. If your agent has one in `$GH_TOKEN` or `$GITHUB_TOKEN`, every command can use it.

An `allow outside` line for `gh` replaces the default ones. With these two, `gh` can only read:

```
allow outside gh (issue|pr) (checks|diff|list|status|view) ...
allow outside gh run (list|view) ...
```

What `gh` needs, its login, is taken over from the default. If you also push over https, add `allow outside gh auth git-credential ...`. To allow more than the default does, copy its lines for `gh` from [`defaults.conf`](../defaults.conf), and add yours.

A command that wants the login can still get it from `gh`; the [design](design.md#8-what-llsh-does-not-stop) says how.

### 2.3 Run a server and look at it

*The agent starts the development server and tests the page. You want to see it as well.*

There is one network, so `http://localhost:3000` is the same address for the agent, for its test browser and for yours. The server goes on when the command ends. The next command can use it, find it with `lsof -i :3000`, and stop it.

### 2.4 Use Docker or another service

*The tests need a database in a container. Or the agent shall restart one service of yours.*

Services that belong to you are closed until you open them:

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

The first rule is wide. Docker can mount every directory, so a command that uses Docker can reach all of your files. `allow env $*` lets a command set variables for it, as in `TAG=test docker compose up`. It is right only here, because such a command can do everything already.

This is for rootless Docker, where a container has at most your own rights, also with `--privileged`. The service of the ordinary Docker runs as root. Do not write a line for its socket: it would open all files of the machine.

The second rule is narrow. Its first line allows two actions for one service of yours, and nothing after it. The two lines after it repeat what llsh allows for the services of the system by default: your lines for a program replace the default ones.

A tmux that the agent starts works without a rule. For **your own tmux**, one line is enough, with your number from `id -u` in place of 1000:

```
allow connect /tmp/tmux-1000/
```

It opens as much as Docker does: what a command starts there runs outside the cage.

If a test framework talks to Docker itself, without the program `docker`, write the `allow connect` line without indentation. It is then for all commands.

### 2.5 Let one agent call another

*Your agent asks a second one for a review, or gives it a part of the work.*

```
allow outside codex exec ...
    allow everything
```

The second agent then runs outside the cage, as if you had started it, and finds its login. It has the limits that you have given it in its own settings: its own sandbox, or llsh if its settings [connect](#1-connect-your-agent) it. llsh does not hand on the `BASH_ENV` of the first agent. An agent that is connected only by this variable, such as `agy`, is therefore not connected when a command starts it. Leave its own sandbox on if you allow this. Note that `allow everything` relies on the second agent. Its own tools can edit your files, and options on its command line can change its settings. If this matters, name the options that you allow in place of `...`.

### 2.6 Change the system

*A task needs a package, a file in `/etc`, or a line in your `~/.bashrc`.*

The agent prepares the change. If it tries to make it, it sees this, and tells you what to run:

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
sudo: If sudo is running in a container, you may need to adjust the container configuration to disable the flag.
llsh: refused: more rights for sudo. No command can get the rights of root or of another user. Ask the user to run it.
```

For places that belong to you and that the agent shall change regularly, add an `allow write` line.

### 2.7 Keep the sandbox of Claude Code as well

*Commands shall connect only to hosts that you have allowed. llsh does not limit the network, but the sandbox of Claude Code does.*

By default, the two do not work together. The last step of the sandbox closes unix sockets, and has to mount something for this. In a cage, the kernel refuses every mount, and [no rule can allow it](design.md#44-programs-without-a-cage). But this step can be left out, because llsh decides about unix sockets itself. The sandbox then needs only one thing from llsh: its way to the network is a socket of Claude Code, to which commands have to connect.

In `~/.claude/settings.json`, replace the line `sandbox`:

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

Like the settings in section 1, these have not been tried with llsh itself yet. A command can then do what both allow, and no more. This has a price:

- Each directory that commands shall write needs a line in both files. In the settings of Claude Code, this is `sandbox.filesystem.allowWrite`. Only the directory of the project and one for temporary files are allowed there from the beginning.
- `gh` does not find its login in the sandbox, because the sandbox applies [the `Read` rules](#the-tools-of-the-agent-itself), too, and to every program. `excludedCommands` lets `gh` run with llsh alone. Its connections are then not limited, it cannot write to its `TMPDIR`, and whether the exception applies depends on how the command is written.
- What the sandbox refuses, llsh does not explain. `Read-only file system` and `Connection blocked by network allowlist` come from the sandbox.
- Files of root belong to `nobody` again, and a command does not reach a server that you have started, or that an earlier command has.

### 2.8 Run a program of your own outside the cage

*The agent shall deploy with your script, which needs a login.*

```
allow outside ~/bin/deploy (staging|test)
    allow read ~/.config/deploy
```

The script and what it starts can then read this login. It gets the variables of your agent, but not those that a command sets, as in `REGION=eu ~/bin/deploy test`. If it shall get one, add `allow env $REGION`, indented as well. With `allow everything` in place of the second line, it runs without a cage.

Other arguments are not forbidden. `~/bin/deploy production` runs like every other command, and fails because it cannot read the login. This needs a login that is closed to commands. If it is in a file that every user can read, close it with a line `deny read ~/.config/deploy`, without indentation.

The script must not lie in a directory that commands can write: they could change it. If it does, the line has no effect, and `llsh --rules` says so.

### 2.9 Use files and programs of Windows, in WSL

*The agent works in WSL. It shall read a log that you have downloaded in Windows.*

The drive `C:` of Windows is closed. The logins of Windows programs are on it, and no permissions show which files these are. Commands see only the names of the files. A git repository on this drive needs no rule if the agent starts its commands there. For everything else, name the directory:

```
allow read /mnt/c/Users/ann/Downloads
```

If commands shall write there, add `allow write /mnt/c/Users/ann/Downloads/`.

**With such a line, every command starts later, by up to about 10 ms.** llsh sets up the cage anew for each command, and then has to find the directory on a drive that is slow to reach from WSL. This is so for each command, also if it does not use the directory. A repository on this drive costs the same while the agent works in it. Otherwise llsh does not look at the drive, and no time is lost. So if a file is needed only once, copy it into the repository yourself, and write no line.

**Do not open your whole Windows home directory.** The logins would be open as well. To close them again with `deny read` lines costs much more time: llsh then has to look at every entry beside them, for about half a millisecond each, and a home directory can have more than a hundred.

The other drives of Windows can be read without a line. An `allow write` line for one of them costs the same time as above.

Programs of Windows would run outside the cage, so commands cannot start them. This rule lets them use the clipboard:

```
allow outside clip.exe
    allow everything
```

## 3. When something is refused

A line that begins with `llsh: refused` says what was refused. If the program has also reported an error of its own, look at that first: a program can go on without a file, and fail because of something else. `llsh: withheld` and `llsh: PROGRAM did not get` say the same about a variable. There are three answers:

- **It was a mistake of the agent.** Nothing has to be done. The agent sees the line and changes its plan.
- **It is needed.** Add the line that it names to `~/.config/llsh.conf`. The next command of the agent can use it, and nothing has to be restarted. For a file on a drive of Windows, see first [what such a line costs](#29-use-files-and-programs-of-windows-in-wsl). Only a shell that you have started yourself keeps its rules until you leave it. If a file is closed, do not change its permissions: this opens it to everybody on the machine. If only one program shall read it, write [a rule for this program](#28-run-a-program-of-your-own-outside-the-cage) instead of the `allow read` line.
- **You do it yourself**, in your own terminal.

If a program with a rule runs with arguments that the rule does not name, it has no more rights than other commands. If it then fails, the line begins with the name of the program instead, as in `llsh: gh ran without additional rights`.

If a command fails without a line of llsh below its output, the cage is usually not the reason. To be sure,

- run the command in your own terminal, once in bash and once in `llsh`
- `llsh --explain gh pr list` says what happens to a program with a rule
- `llsh --rules` shows everything that applies, with the defaults

A few programs that are linked statically give no line for files. The [specification](spec.md#54-programs-without-the-c-library) says how to read their messages.
