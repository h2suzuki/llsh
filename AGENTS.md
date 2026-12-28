# For agents that work on this repository

Each document answers one question. Write a fact only where it belongs, and link to it from elsewhere.

| Question | Document |
|---|---|
| What is this, and how do I try it? | [README.md](README.md) |
| Why does it exist, and what has to be true in the end? | [docs/requirements.md](docs/requirements.md) |
| How is it built, and why so? | [docs/design.md](docs/design.md) |
| What exactly does it do, as seen from outside? | [docs/spec.md](docs/spec.md) |
| What do I set up for my agent and my work? | [docs/usage.md](docs/usage.md) |
| What may commands do if the user says nothing? | [defaults.conf](defaults.conf) |
| What does the user say about it? | [llsh.conf](llsh.conf) |

The causes A to E of the [problem](docs/requirements.md#12-why-it-happens) are the thread through all of them.

- **The requirements belong to the maintainer.** What the design needs in addition is a [condition of the design](docs/design.md#11-conditions-of-the-design), not a requirement.
- **Check a proposal against all requirements,** not only against the latest finding. If the state of a requirement changes, change its line in [section 10 of the design](docs/design.md#10-how-the-requirements-are-met).
- **If a defect seems to need an exception, a new setting or a special case for one tool, change the design instead.**
- **What you have chosen is a choice.** Give the reason. Do not call it decided or accepted; the maintainer decides by merging.
- **Write about the present.** No earlier versions, no attempts, nothing that is not in this repository. The reason for a change belongs in the commit message.
- **Write simple English,** for every agent and not for one. Use the same word for the same thing: command, cage, broker, library, rule. The *cage* is what llsh puts commands into. *Sandbox* is only for what an agent brings itself.
- **One change is one commit.**
