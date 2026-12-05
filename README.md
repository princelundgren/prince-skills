# prince-skills

[![CI](https://github.com/princelundgren/prince-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/princelundgren/prince-skills/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Rules, skills, agents and hooks that make coding agents check facts, own their mistakes and
pressure-test plans before building. One plugin for Claude Code and Qwen Code, with generated forms
for Kiro CLI, the Antigravity CLI (`agy`) and any agent that reads `SKILL.md` folders.

I use these every day. They came out of watching agents state API behaviour from memory, guess
past repeated failures, and treat a decided trade-off as a bug.

## What's in it

**Rules**, always on: in every session, and in Claude Code in every subagent, except the five
about talking to the user (`MAIN_SESSION_ONLY` in `scripts/generate.mjs`). Kiro loads two of them
only when a request fits them, and agy nine (Known limits).

| Rule | What it makes the agent do |
|---|---|
| [`verify-before-asserting`](guidelines/verify-before-asserting.md) | Check each factual claim against a live source before stating it |
| [`own-your-mistakes`](guidelines/own-your-mistakes.md) | Say what went wrong, size it, find the cause, then fix it |
| [`stop-after-repeated-failures`](guidelines/stop-after-repeated-failures.md) | Stop guessing after 2-3 failed variations and switch strategy |
| [`check-for-a-prior-decision`](guidelines/check-for-a-prior-decision.md) | Look for a recorded decision before calling something a defect |
| [`pressure-test-before-building`](guidelines/pressure-test-before-building.md) | Ask questions in proportion to the stakes before building |
| [`keep-working-after-a-mid-task-prompt`](guidelines/keep-working-after-a-mid-task-prompt.md) | Treat a message sent mid-task as an addition, not a replacement |
| [`pressure-test-before-answering`](guidelines/pressure-test-before-answering.md) | The same calibration for questions that aren't about code |
| [`adopt-before-building`](guidelines/adopt-before-building.md) | Propose an existing tool or library before a custom build |
| [`interactive-questions`](guidelines/interactive-questions.md) | Ask a choice of 2-4 options as a multiple-choice question |
| [`close-the-turn-clearly`](guidelines/close-the-turn-clearly.md) | End each turn with what changed, what needs you and what's next |
| [`clean-code`](guidelines/clean-code.md) | Write names, functions, comments and tests a stranger can safely change |
| [`surface-shared-gotchas`](guidelines/surface-shared-gotchas.md) | Write a shared tool's gotcha where every user of the tool will look |
| [`paths-and-commands-for-the-user`](guidelines/paths-and-commands-for-the-user.md) | Give absolute paths and one-row commands (or a script) for anything the user opens or runs |
| [`python-script-dependencies`](guidelines/python-script-dependencies.md) | Run a one-off script's packages with `uv run --with`, never assume them |
| [`recommend-multiagent-workflow`](guidelines/recommend-multiagent-workflow.md) | Offer the `Workflow` tool, where the session has it, when a task fits it |

**Skills**, loaded when a task needs them:

- [`pressure-test`](skills/pressure-test/SKILL.md): an adversarial pass over a plan, design or brief that surfaces hidden assumptions
- [`comparing-products`](skills/comparing-products/SKILL.md): compares products, tools or services on verified facts and recommends one
- [`find-docs`](skills/find-docs/SKILL.md): routes "how does this library work" questions to current documentation instead of memory
- [`verify-before-done`](skills/verify-before-done/SKILL.md): what counts as proof before saying a fix, a work item or a deploy is done

**Agents** for spec-driven work, each preloading `find-docs` in Claude Code:

- [`requirements-analyst`](agents/requirements-analyst.md): a brief becomes `requirements.md`, in EARS form with acceptance criteria
- [`solution-architect`](agents/solution-architect.md): requirements become `design.md`, with its decisions and trade-offs
- [`implementation-planner`](agents/implementation-planner.md): a design becomes `tasks.md`, ordered, with a check per task

**Hooks:**

- `fact-check-first`: before each answer, a reminder to look up the facts it will state
- `fact-check-nudge`: after a long final message, one request to fact-check it with the agent's own tools
- `repair-core-bare`: undoes the `core.bare = true` that Claude Code's worktree tools can leave behind ([anthropics/claude-code#58345](https://github.com/anthropics/claude-code/issues/58345))

## What it looks like

A real turn in Claude Code. Asked what this repository still lacked, the agent listed `SECURITY.md`
and added:

> It's also the main thing missing from GitHub's community score (71%).

`fact-check-nudge` then asked it to check each claim before ending the turn. It queried GitHub's
community-profile API and opened its next message with:

> One correction. SECURITY.md is not what's holding the community score at 71%. The
> community-profile API's file list doesn't count a security policy at all.

## Install

### Claude Code

```text
/plugin marketplace add princelundgren/prince-skills
/plugin install prince-skills@prince-skills
```

Updates are off by default for a marketplace outside Anthropic's own. Turn them on in `/plugin` →
**Marketplaces** → `prince-skills` → **Enable auto-update**, or declare the marketplace with
`autoUpdate` in a settings file ([plugin docs](https://code.claude.com/docs/en/plugins/loading)).

### Qwen Code

```bash
qwen extensions install princelundgren/prince-skills:prince-skills
qwen extensions update --all   # to update
```

Qwen Code reads the rules from `QWEN.md`, so the rule hooks stay silent there and each rule loads
once. `fact-check-first` and the session-start `repair-core-bare` run; `fact-check-nudge` is off.

### Kiro CLI

The skills install with [`skills`](https://github.com/vercel-labs/skills); the rules, agents and
hooks come from a clone, whose path the hooks name:

```bash
npx skills add princelundgren/prince-skills -g -a kiro-cli
git clone https://github.com/princelundgren/prince-skills.git ~/.local/share/prince-skills
cd ~/.local/share/prince-skills
mkdir -p ~/.kiro/steering ~/.kiro/agents ~/.kiro/hooks
cp kiro/steering/*.md ~/.kiro/steering/
cp kiro/agents/*.md ~/.kiro/agents/
cp kiro/hooks/*.json ~/.kiro/hooks/
```

To update: `npx skills update -g`, then `git pull` in the clone and the three `cp` lines again.

### Antigravity CLI

`agy/` is an agy plugin with the rules, skills, agents and hook:

```bash
agy plugin install https://github.com/princelundgren/prince-skills/tree/main/agy
```

To update, run the same command again.

### Any other agent

```bash
npx skills add princelundgren/prince-skills
```

This installs the skills only. The rules are plain Markdown in [`guidelines/`](guidelines/): add
them to your agent's always-on instructions.

## Configure

`fact-check-nudge` appends the text of the file named by `FACT_CHECK_NUDGE_EXTRA_FILE`, if set, to
its request: a step of your own, such as keeping a notes store true. In Claude Code, set it in the
`env` block of `settings.json`; a path starting `~/` is read from your home folder. agy's hook
reads it from the environment agy starts in.

## Known limits

- **Kiro over ACP** (inside Zed, for one) loads no hooks; the steering and agents still work.
- **agy loads nine of the rules only when a request fits them.** agy shares a 20,000-token budget,
  counted at about 3 bytes a token, among every always-on rule and `AGENTS.md` file, and past it
  turns the largest files into pointers. So only six rules stay always on there, under 11,000
  bytes (`AGY_ON_DEMAND` in `scripts/generate.mjs`).
- **agy runs no `fact-check-first`**: its prompt-time event fires before every model call, not once
  per prompt. Its agents drop the `find-docs` preload, since which folder agy's `skills:` paths
  start from is untested.
- **Qwen Code subagents** may not get the rules: whether an extension's `QWEN.md` reaches them is
  unverified.
- **`fact-check-nudge` costs a turn** each time it asks, and its reply repeats the answer, so an
  interactive session shows it twice. Kiro and agy ask after every turn, so they show every answer
  that isn't skipped twice. It doesn't run under Qwen Code.
- **The rules take about 26,000 characters of context** in every session, and in Claude Code about
  18,000 in every subagent. Kiro loads `recommend-multiagent-workflow` and
  `surface-shared-gotchas` only when a request fits them, and not at all under Kiro CLI's V2
  harness; agy loads under 11,000.
- **Hooks need `node`** on `PATH`.

## Data and privacy

- **What stays on your machine:** in Claude Code, `fact-check-nudge` logs to `fact-check.jsonl`
  the session id, the length of each message it asks about, and the first 4,000 characters of the
  reply. A reply can hold anything the session worked on. The file sits in the plugin's data
  folder, or `~/.claude/logs` where the harness names none; it is readable only by you and grows
  until you delete it. Uninstalling the plugin deletes its data folder by default. No other part of
  the plugin keeps a record.
- **What leaves it:** no hook makes a network call. The `find-docs` skill has your agent send
  documentation questions to [Context7](https://context7.com), through its MCP server or `ctx7`
  CLI, and read vendors' docs sites, using the tools and permissions your session already has.

## Works well with

Not mine, so not published here:

- [Karpathy-inspired coding guidelines](https://github.com/multica-ai/andrej-karpathy-skills): think first, keep it simple, change only what you must
- [`grilling` and `grill-me`](https://github.com/mattpocock/skills) by Matt Pocock: an interview that stress-tests a plan
- [`github-actions-hardening`](https://github.com/github/awesome-copilot/tree/main/skills/github-actions-hardening) from GitHub: a workflow threat model
- [Create README](https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files/create-readme) from GitHub Docs
- [`playwright-cli`](https://github.com/microsoft/playwright-cli): browser automation for agents

## Help and feedback

Questions and ideas go in [Discussions](https://github.com/princelundgren/prince-skills/discussions),
bugs in [Issues](https://github.com/princelundgren/prince-skills/issues). Feedback on whether a
rule changes what your agent does is the most useful kind: the
[Rule or skill feedback](https://github.com/princelundgren/prince-skills/issues/new?template=feedback.yml)
form asks for what it needs. A security problem goes through [SECURITY.md](SECURITY.md) instead.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). How the repo is put together, and why:
[docs/design.md](docs/design.md).

Maintained by [Prince Lundgren](https://github.com/princelundgren). [MIT](LICENSE).
