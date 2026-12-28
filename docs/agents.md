# Using llsh with a coding agent

> This belongs to a design that is not finished. See [what is missing](design.md#what-is-missing).

The first part goes through typical situations and says what you, the user, set up for each and what the agent sees. They are the same for every agent. The second part shows how to connect a particular agent.

- [Work in a repository](#work-in-a-repository)
- [Push and open a pull request](#push-and-open-a-pull-request)
- [Run a server and look at it in a browser](#run-a-server-and-look-at-it-in-a-browser)
- [Use Docker or another service](#use-docker-or-another-service)
- [Start another agent](#start-another-agent)
- [Change something outside the workplace](#change-something-outside-the-workplace)
- [Find out what the sandbox does with a command](#find-out-what-the-sandbox-does-with-a-command)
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
llsh: refused: write /home/ann/.cargo/registry/index. Commands can write only below /home/ann/src /tmp /var/tmp /home/ann/.cache /home/ann/.npm; ask the user if something else has to change.
```

It asks you, you add `write ~/.cargo` to `/etc/llsh.conf`, and it repeats the command. Nothing has to be restarted.

## Push and open a pull request

*The agent is done and shall push its branch and open a pull request.*

Your ssh keys and your GitHub login are hidden. The two programs that need them, `ssh` and `gh`, run outside and find them there.

**You set up** nothing. The shipped configuration contains, among other lines:

```
outside gh
    show ~/.config/gh
outside ssh
    show ~/.ssh
    connect $SSH_AUTH_SOCK
```

`git` runs inside and needs no rule. For a remote with an ssh address, it starts `ssh`. For one with an https address, it asks `gh` for the login, if you have run `gh auth setup-git` once. If your key has a passphrase, start an ssh agent and add the key before you start the coding agent, as you would for bash.

**The agent sees** `gh` and `git` as in bash. It can write them in any way: `gh pr checks | grep fail`, `url=$(gh pr view --json url -q .url)`, or in a script. It does not come across the login:

```
$ cat ~/.config/gh/hosts.yml
cat: /home/ann/.config/gh/hosts.yml: Permission denied
llsh: refused: read /home/ann/.config/gh/hosts.yml. The user has hidden this, or it was replaced after this shell was started.
$ gh auth token
llsh: refused: gh auth token. /etc/llsh.conf:73 does not allow this; ask the user to do it.
```

**Signing commits** with an ssh key works with an ssh agent and `outside ssh-keygen -Y sign`, with `connect $SSH_AUTH_SOCK` below it. GnuPG needs `outside gpg` with `write ~/.gnupg` and a `connect` line for the socket that `gpgconf --list-dirs agent-socket` prints, usually below `/run/user`.

**To limit what the agent does at GitHub,** add `refuse` lines, for example `refuse gh ... pr ... merge` or `refuse gh ... repo ... delete`. `gh api` can do the same in other ways. If the limit has to hold, log in with a token that has only the rights that you want to give.

## Run a server and look at it in a browser

*The agent starts the development server and tests the page. You want to look at it as well.*

**You set up** nothing. Commands use the network of the machine, so `http://localhost:3000` is the same address for the agent, for its test browser and for you.

**The agent sees** that a server in the background goes on when the command ends. A later command can reach it and can stop it.

One thing differs from bash. The kernel does not let a sandboxed command look into processes that another command has started. `ps`, `pgrep`, `pkill` and `kill` work, but `lsof -i :3000`, `fuser` and `ss -p` do not find the process that holds the port. `lsof` and `fuser` then end with an error, and the agent is told what to use instead:

```
llsh: refused: look into other processes. A command can inspect only those that it has started itself; find others with ps or pgrep, and stop them with kill.
```

## Use Docker or another service

*The tests need a database in a container. Or the agent shall restart a service and look at its log.*

Services that you run outside are closed. You open them for the programs that need them:

```
outside docker
    connect $XDG_RUNTIME_DIR/docker.sock
    show ~/.docker/config.json
    pass *
refuse docker ... --privileged(=.*)?

outside systemctl --user (status|restart) web\.service
    connect $XDG_RUNTIME_DIR/bus
    connect $XDG_RUNTIME_DIR/systemd/private
```

With the first rule the agent can do everything that Docker can do, including mounts of your home directory. `pass *` gives Docker all variables that a command sets, as in `TAG=test docker compose up`.

The second rule is narrower: two actions, and one service that has to be named first. More services can follow in the same command, because arguments after the last expression are free. It has no `pass` line, so that a command cannot change what `systemctl` does. [docs/design.md](design.md#what-makes-a-rule-narrow) says what makes a rule narrow.

Libraries that talk to Docker themselves, as some test frameworks do, run inside. For them, write `connect $XDG_RUNTIME_DIR/docker.sock` as a line of its own.

**The agent sees**, for a service that you have not opened:

```
$ tmux ls
error connecting to /tmp/tmux-1000/default (Permission denied)
llsh: refused: connect to /tmp/tmux-1000/default. This service runs outside; ask the user if you need it.
```

A server that the agent starts itself needs no line.

## Start another agent

*You let your agent ask a second one for a review, or hand it a part of the work.*

The second agent needs its login and a directory for its state. You let it run outside with them:

```
outside codex
    write ~/.codex
    pass CODEX_*
```

The second agent works under the same rules as all other commands, and can also use its login and write its state.

**Switch the sandbox of the second agent off.** This is a choice of the present design, see [what is missing](design.md#what-is-missing). For example `codex exec --sandbox danger-full-access`. Despite its name, this gives no access that llsh does not give. A sandbox that is built from mounts, as that of Codex, cannot be set up inside Landlock.

If the second agent starts `gh` or another program that has a rule, the rule applies as well.

## Change something outside the workplace

*A task needs a file in `/etc`, a package, or a line in your `~/.bashrc`.*

**The agent sees:**

```
$ sudo cp app.service /etc/systemd/system/
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
sudo: If sudo is running in a container, you may need to adjust the container configuration to disable the flag.
llsh: refused: root rights. This program is installed to run as root, and no command can do that here; ask the user to run it.
```

It prepares the change and says what has to be done, and you do it in your own terminal. No line in the configuration can allow `sudo`: with it, a command could do everything, and the sandbox would have no purpose.

## Find out what the sandbox does with a command

*A command fails, and you or the agent want to know whether bash would do the same. Or you have changed a rule and want to test it.*

- `llsh --explain gh pr list` says whether the program would run inside or outside, or be refused, and by which line.
- `llsh --rules` lists what is in force. Both have to work inside the sandbox, too.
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

**Running the whole agent in llsh.** It needs to write to its state directory and to read its login. For Codex, this is the same rule as for a second agent:

```sh
llsh -c 'codex --sandbox danger-full-access'
```

**One sandbox.** If the agent has a sandbox for commands, switch it off, so that there is one set of rules.

**Check it.** Ask the agent to run `touch ~/llsh-test`. The answer must contain a line that begins with `llsh: refused`. Repeat this after an update of the agent. Claude Code, for example, takes another shell without a word if the file in `CLAUDE_CODE_SHELL` does not exist or its name contains neither `bash` nor `zsh`.

**Telling the agent.** Nothing is needed. If you keep a file with instructions for your agents, one sentence is enough: *Commands run in llsh. A line that begins with `llsh:` gives the reason for the error; do not look for a way around it.*

## The agent's own tools

llsh confines what an agent starts *through its shell*. Tools that are part of the agent, for reading and editing files, run outside. Forbid them the hidden files in the permissions of the agent, and forbid them to change the setting that selects llsh. The files are those in the `hide` lines of `/etc/llsh.conf`. In the settings of Claude Code, for example:

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/id_*)", "Read(~/.aws/**)", "Read(~/.config/gh/**)",
      "Edit(~/.claude/settings.json)"
    ]
  }
}
```

If you run the whole agent in llsh, its own tools are confined as well.
