# For agents that work on this repository

[docs/spec.md](docs/spec.md) says what to build, [docs/design.md](docs/design.md) why, and [CONTRIBUTING.md](CONTRIBUTING.md) what the design leaves out on purpose.

- **Keep it small.** If a defect seems to need a new mechanism, a new setting or a special case for one program, stop. Say so in the pull request, and propose to change the design or to accept the limit.
- **The maintainer decides.** What you have chosen is a proposal until it is merged. Do not write that something is decided, accepted or approved. Name the choices in the description of the pull request, with the reason and the alternative.
- **Documents describe the present.** No history: no earlier versions, no attempts, no test logs, nothing that a reader cannot find in this repository. The reason for a change belongs in the commit message.
- **No agent is special.** Write for every agent that uses a shell. What concerns a single one belongs in the table in [docs/agents.md](docs/agents.md#connecting-an-agent).
- **There is one first release, and it is complete.** Do not plan stages, and do not leave parts of the specification for later.
