# AGENTS.md

llsh is a shell that confines the commands of coding agents. It is not implemented yet: this repository contains only its documentation and rule files, and there is nothing to build or test.

## Documents

| File | Content |
|---|---|
| [README.md](README.md) | overview and installation |
| [docs/requirements.md](docs/requirements.md) | the problem and the requirements |
| [docs/design.md](docs/design.md) | how llsh works, and why |
| [docs/spec.md](docs/spec.md) | exact behavior: options, rules, messages |
| [docs/usage.md](docs/usage.md) | setup for each agent and for common tasks |
| [defaults.conf](defaults.conf) | the default rules |
| [llsh.conf](llsh.conf) | the user's initial rule file, which contains no rules |

State each fact in one document and link to it from the others.

## Conventions

- Do not change `docs/requirements.md` unless the maintainer asks you to. Additional constraints that the design needs go into [Design constraints](docs/design.md#11-design-constraints).
- If a change affects whether a requirement is met, update [Requirements coverage](docs/design.md#10-requirements-coverage).
- Describe only the current design. The history and the reason for a change belong in the commit message.
- Call the restrictions that llsh applies the *cage*. Use *sandbox* only for the sandbox that is built into an agent.
- Make one logical change per commit.
