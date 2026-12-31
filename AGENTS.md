# AGENTS.md

llsh has no code yet. This repository contains the documents from which it will be built. The table in the [README](README.md#documents) says which question each document answers. Use it to decide where a statement belongs.

- `docs/requirements.md` contains what the maintainer requires. Change its meaning only if the maintainer asks you to. If you decide how a requirement is to be met, write the decision and its reason in `docs/design.md`.
- Each fact is stated in full in one place. Before you add one, search all documents for it, including the manual pages. If it is already there, write at most a short summary and a link. If you change a fact, change its summaries too.
- Only `man/llsh.1.pod` defines options and general terms, such as *command*. Only `man/llsh.conf.5.pod` defines rules, defaults, default rules, and the terms that belong to them, such as *start directory*. The build will [take the help text and the default rules of the program from these two files](docs/design.md#75-one-source-for-options-rules-and-defaults). After you change one of them, run `podchecker` on it.
- `llsh.conf` is the file that `make install` will copy to `~/.config/llsh.conf` or `/etc/llsh.conf` if that file does not exist yet. It contains a comment of at most five lines and no rules. Explanations belong in `man/llsh.conf.5.pod`.
- If your change affects whether a requirement is met, update the table in [Which requirements are met](docs/design.md#11-which-requirements-are-met).
- Do not write in a document what was different before or what you have changed. That belongs in the commit message. Make one change per commit.
- The link to a section is made from its heading, including the number. If you change a heading, correct the links to it in all documents.
