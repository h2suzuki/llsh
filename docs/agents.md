# Using llsh with a coding agent

The first part goes through typical situations and says what you, the user, set up for each and what the agent sees. They are the same for every agent. The second part shows how to connect a particular agent.

- [Work in a repository](#work-in-a-repository)
- [Push and open a pull request](#push-and-open-a-pull-request)
- [Run a server and look at it in a browser](#run-a-server-and-look-at-it-in-a-browser)
- [Start another agent](#start-another-agent)
- [Change something outside the workplace](#change-something-outside-the-workplace)
- [Find out whether the sandbox is the reason](#find-out-whether-the-sandbox-is-the-reason)
- [Confine other programs](#confine-other-programs)
- [Connecting an agent](#connecting-an-agent)
- [The agent's own tools](#the-agents-own-tools)

## Work in a repository

*You ask the agent to fix a defect. It reads the code, makes a branch or a worktree, edits, runs the tests, and commits.*

**You set up** the directory that contains your repositories, not each repository. Then the agent can also clone, and can make worktrees next to a repository. Allow the download directories of the package managers that you use, if they are not below `~/.cache`.

```
write ~/src
write ~/.npm
```

**The agent sees** nothing special. It can read everything except the hidden files, and `git`, compilers and test runners work as in bash. If a tool writes to a place that is not allowed, the agent is told:

```
llsh: refused: write /home/ann/.cargo/registry/index. Commands can write only below /home/ann/src /tmp /var/tmp /home/ann/.cache; ask the user if something else has to change.
```

It asks you, you add `write ~/.cargo` to `/etc/llsh.conf`, and it repeats the command. Nothing has to be restarted.

**Signed commits** work with an ssh key, see below. GnuPG writes lock files next to its private keys, so it works only if you replace the line `hide ~/.gnupg/private-keys-v1.d` by `write ~/.gnupg`. Then the keys are protected only by their passphrase.

## Push and open a pull request

*The agent is done and shall push its branch and open a pull request.*

Your private keys and your GitHub login are hidden. The agent gets access in the ways that ssh and GitHub provide for this.

**For ssh, you run an ssh agent,** and start the coding agent in the same environment.

```sh
eval "$(ssh-agent)"
ssh-add
```

`ssh` in the sandbox then uses your key without being able to read it. To limit the hosts for which the key can be used, add it with `ssh-add -h`.

**For GitHub over https, and for `gh`, you give the agent a token of its own.** Make a [fine-grained token](https://github.com/settings/personal-access-tokens) that covers only the repositories in which the agent works. Set two variables in the environment of the agent:

```sh
GH_TOKEN=github_pat_...            # the token of the agent
GH_CONFIG_DIR=~/.config/gh-agent   # keeps gh away from your own login, which is hidden
```

Run `gh auth setup-git --hostname github.com --force` once in your own terminal, so that git asks `gh` for the login. The agent can read its token. That is intended: it can do only what you have chosen, and you can revoke it without touching your own login.

If you prefer that the agent uses your login, remove the line `hide ~/.config/gh/hosts.yml`. Every command can then read your token.

## Run a server and look at it in a browser

*The agent starts the development server and tests the page. You want to look at it as well.*

**You set up** nothing. Commands use the network of the machine, so `http://localhost:3000` is the same address for the agent, for its test browser and for you.

**The agent sees** that a server in the background goes on when the command ends. A later command can reach it and can stop it.

One thing differs from bash. The kernel does not let a sandboxed command look into processes that another command has started. `ps`, `pgrep`, `pkill` and `kill` work, but `lsof -i :3000`, `fuser` and `ss -p` do not find the process that holds the port. `lsof` and `fuser` then end with an error, and the agent is told what to use instead:

```
llsh: refused: look into other processes. A command can inspect only those that it has started itself; find others with ps or pgrep, and stop them with kill.
```

## Start another agent

*You let your agent ask a second one for a review, or hand it a part of the work.*

An agent that is started from a command is in the sandbox as well. It needs a login that it can read, a directory for its state that it can write, and no second sandbox.

**You set up** a state directory for the inner agent and log in there once, in your own terminal. Most agents have a variable for this, for example `CODEX_HOME` or `CLAUDE_CONFIG_DIR`.

```
write ~/.local/share/inner/codex
```

```sh
CODEX_HOME=~/.local/share/inner/codex codex login
```

The outer agent starts it with the same variable. The login that you use yourself stays hidden.

**Switch the sandbox of the inner agent off,** for example with `codex exec --sandbox danger-full-access`. Despite its name, this gives no access that llsh does not give. A sandbox that is built from mounts, as that of Codex, cannot be set up inside Landlock.

If the shell of the inner agent is llsh again, that is harmless. The rules then apply twice.

## Change something outside the workplace

*A task needs a file in `/etc`, a package, or a line in your `~/.bashrc`.*

**The agent sees:**

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
llsh: refused: root rights. This program is installed to run as root, and no command can do that here; ask the user to run it.
```

It prepares the change and says what has to be done, and you do it in your own terminal. llsh has no way to let a single command out: a way out for one program is a way out for every program in the sandbox.

## Find out whether the sandbox is the reason

*A command fails, and you or the agent want to know whether bash would do the same.*

- `llsh --rules` lists the places. It works inside the sandbox, too.
- Start `llsh` in your terminal. You get an interactive bash under the same rules.
- Some refusals get no explanation: in programs that do not use the C library, for example those written in Go, and when the shell itself is refused a file and goes on, as in `echo x >> ~/.bashrc; echo done`. The error then says `permission denied` with the path, which you can compare with the rules.

## Confine other programs

Whatever can be started through a shell can be confined in the same way, for example a server that gives an agent additional tools:

```sh
llsh -c 'exec some-server --port 8080'
```

## Connecting an agent

llsh takes the arguments of bash, so an agent can use it wherever it would use bash. The installation also provides it under the name `bash`, as `/usr/local/lib/llsh/bin/bash`, because some agents accept only shells whose name they know.

| Agent | Takes its shell from | You set |
|---|---|---|
| Claude Code | `CLAUDE_CODE_SHELL` | in `~/.claude/settings.json`: `"env": {"CLAUDE_CODE_SHELL": "/usr/local/lib/llsh/bin/bash"}` and `"sandbox": {"enabled": false}` |
| Gemini CLI | `bash` in `PATH` | `PATH=/usr/local/lib/llsh/bin:$PATH gemini` |
| opencode | `SHELL` | `SHELL=/usr/local/lib/llsh/bin/bash opencode` |
| Codex CLI | the login shell of the account | run Codex itself in llsh, see below |

**Another agent.** Look in its documentation for a setting for the shell. If there is none, try `SHELL`, then `PATH`, as in the table. If the agent always uses `/bin/bash`, run the agent itself in llsh.

**Running the whole agent in llsh.** It needs to write to its state directory and to read its login. For Codex:

```
write ~/.codex
# and remove the line: hide ~/.codex/auth.json
```

```sh
llsh -c 'codex --sandbox danger-full-access'
```

**One sandbox.** If the agent has a sandbox for commands, switch it off, so that there is one set of rules.

**Check it.** Ask the agent to run `touch ~/llsh-test`. The answer must contain a line that begins with `llsh: refused`. Repeat this after an update of the agent. Claude Code, for example, takes another shell without a word if the file in `CLAUDE_CODE_SHELL` does not exist or its name contains neither `bash` nor `zsh`.

**Telling the agent.** Nothing is needed. If you keep a file with instructions for your agents, one sentence is enough: *Commands run in llsh. A line that begins with `llsh:` gives the reason for the error; do not look for a way around it.*

## The agent's own tools

llsh confines what an agent starts *through its shell*. Tools that are part of the agent, for reading and editing files, run outside. Forbid them the hidden files in the permissions of the agent, and forbid them to change the setting that selects llsh. In the settings of Claude Code, for example:

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/id_*)", "Read(~/.aws/**)", "Read(~/.config/gh/hosts.yml)",
      "Edit(~/.claude/settings.json)"
    ]
  }
}
```

If you run the whole agent in llsh, its own tools are confined as well.
