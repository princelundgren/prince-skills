---
trigger: always_on
description: "Write absolute paths and one-row commands (or a script) for anything the user opens or runs."
---

# Full paths and one-row commands for the user

Covers paths and commands in messages to the user (not text that lands in a repo, which keeps its
own paths).

- **Absolute, never relative**: `<checkout>/docs/setup.md`, not `docs/setup.md`; the user's
  terminal is rarely in the session's folder.
- **A command says where it runs**: `cd <absolute dir> && <command>`, or absolute paths inside it.
- **One short row, or a script**: a command for the user must fit on one line (under ~80 chars) in
  a fenced block; for anything longer or multi-command, write an executable script outside the
  repo, summarise it, and give its full path to run, since some harnesses break multi-row pastes.
- **Remote paths**: that host's own path, after `ssh <host>`.
- **`file:line` references too**, so they open from any folder.
