# prince-skills — instructions for agents

This repository is public: everything in it, its commits and its pull requests are public. Write
nothing about the maintainer's own machines, accounts, private repositories or employer.

- **Sources and generated files.** Edit `guidelines/`, `skills/`, `agents/` and `hooks/*.js`; then
  `npm run generate`, which writes `hooks/hooks.json`, `QWEN.md`, `kiro/` and `agy/`. Never edit those by
  hand: CI fails when they differ from what the generator writes.
- **Test:** one file with `node --test test/<name>.test.mjs`, all of them with `npm test`. A bare
  `node --test test/` fails.
- **Evals:** `claude plugin eval . --scaffold`, run by a person, never by CI or unasked: every run
  is a model call on the runner's account (`CONTRIBUTING.md`).
- **Validate the plugin:** `claude plugin validate .`. Its warning for the missing `version`
  (`docs/design.md`) is expected.
- **The plugin icon:** Anthropic's directory reads it only the first time the plugin is saved or
  submitted there, so replacing it later doesn't change the listing. Write no bundled image's path
  in backticks or a code block: the directory holds that for a reviewer.
- **Hooks are CommonJS** (`require`), run by harnesses as plain `node <script>`. A `"type":
  "module"` in `package.json` breaks every hook; the generator and tests are `.mjs` instead.
- **Rules are named `guidelines/`** because Qwen Code reads an extension's `rules/` folder
  differently (`docs/design.md`).
- **A file that names another rule or skill** names one published here, or a tool the user may not
  have, said as optional.
- **CI** runs on GitHub-hosted runners only, never with `pull_request_target` or `workflow_run`.
- **Claude reviews each pull request a person opens from this repository**, once it is out of draft:
  read its `## Claude review of <sha>` summary, and fix or answer each 🔴 and 🟡 before the
  maintainer merges. Fix a 🔵 only in a push that also fixes something else; otherwise answer it
  and resolve its thread. Forks, drafts and bots' pull requests get no review.
- **Gemini reviews each ready pull request push the maintainer makes**
  (`gemini-code-review.yml`), which comments and never approves. Forks, drafts and bots' pull
  requests get no review.
