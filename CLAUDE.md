# unigetui-ignore-list

What is true in this repository now. The story behind each row is in `HISTORY.md`.

- `list.csv` lists WinGet packages whose updates fail through UniGetUI, or that install their own updates, for UniGetUI users to ignore. GitHub shows a CSV file as a table. The rows are sorted by name.
- The README and the GitHub About text are Claude's to write since Dec 5, 2026 ("Public-facing text" in the owner's global CLAUDE.md). Claude wrote the README on Dec 5, 2026. Facts for them are in the owner's notes for their PC, outside this repository.
- The repository is public at https://github.com/kaydenpmd/unigetui-ignore-list since Dec 6, 2026. Since Dec 29, 2026, it's under GPL-3.0, as the owner asked for all their public repositories. `LICENSE` is the license's own text, and README.md names it with "Copyright (C) 2026 kaydenpmd". Its About text is "WinGet packages whose updates fail in UniGetUI, and packages that install their own updates, for UniGetUI users to ignore.", and its topics are `unigetui` and `winget`.
- Columns of `list.csv`:
  - `manager`: UniGetUI's manager id, `winget` in every row so far.
  - `id`: the package id. UniGetUI stores an ignore rule as `manager\id` with the version `*`.
  - `name`: the name UniGetUI shows in Software Updates, which is the WinGet catalog's name. For `Blizzard.BattleNet` that's "Battle.net Setup", while Windows lists "Battle.net".
  - `fails_when`: when the update fails. Empty for a package listed only because it installs its own updates.
  - `updates_itself`: `yes` when the vendor's own page says the app installs its own updates, or when the WinGet manifest sets `RequireExplicitUpgrade`. The manifest schema says that field marks packages that upgrade themselves.
  - `error`: WinGet's error code and message, or UniGetUI's message, word for word.
  - `source`: links that show the cause or the self-updating, separated by spaces. Links into GitHub repositories are permalinks to a commit.
  - `checked`: the date the row was last confirmed.
- Each row is backed by an error from UniGetUI's operation history, or by a manifest field or vendor page in `source`. One-off failures stay out, such as network errors or 0x80070020 while another WinGet install held the queue.
- The failures so far come from one PC: UniGetUI 2026.3.6 running as administrator, WinGet 1.30.310, Windows 11 Pro build 26300, Nov 16 to Dec 6, 2026.
- The README's steps for ignoring a package come from UniGetUI's source at the tag `v2026.3.6` and its `docs/CLI.md`. Nobody tried them in the app. `uniget package ignored add` wasn't run, because the only UniGetUI on that PC runs as administrator and a terminal without admin can't reach it.
- The `commit-msg` hook runs vale-ai-tells on each commit message. An error stops the commit. Rewrite the message, never skip the hook.

## Checked against

Each line has a rule from the owner's global CLAUDE.md, the rule's version, the date of the check, and anything left.

- Writing rules for everything Claude writes: Nov 26, 2026, checked Dec 5 and 29, 2026. Nothing is left.
- One line per paragraph: Nov 18, 2026, checked Dec 5, 2026. Nothing is left.
- American dates: Dec 7, 2026, checked Dec 29, 2026. README.md and this file have American dates. HISTORY.md's entries keep theirs, and the `checked` column of `list.csv` keeps 2026-12-05, the form for data.
- American spelling: Dec 11, 2026, checked Dec 29, 2026. No British spelling was left in README.md, this file or `list.csv`.
- The `commit-msg` hook with vale-ai-tells: Nov 26, 2026, checked Dec 5, 2026. The hook is installed, and nothing is left.
- Public-facing text is Claude's to write: Dec 23, 2026, checked Dec 29, 2026. Claude wrote the README and the About text. They copy no other project's words.
- Interface text and its rulebook: Dec 27, 2026, checked Dec 29, 2026. The repository has no interface text. The README quotes UniGetUI's labels as UniGetUI shows them.
- Code gets a check too: Nov 26, 2026, checked Dec 5, 2026. The repository has no code.
- CLAUDE.md for the present and HISTORY.md for the past: Nov 15, 2026, checked Dec 5 and 29, 2026. Nothing is left.
- Keep every project level, on the screen too: Dec 23, 2026, checked Dec 29, 2026. The hook is a copy of the shared one in the owner's Vale folder. The repository has no other code and no screen.
- These don't apply, because the repository has no program, app, website, artifact or picture (Dec 29, 2026): the review skills (Dec 17, 2026), Cloudflare's `workers-best-practices` skill (Dec 27, 2026), log everything during development (Nov 15, 2026), follow existing design standards (Dec 23, 2026), check each app against its platform's whole guidelines (Dec 26, 2026), flags instead of values (Dec 7, 2026), pull from ktiays's and moerat's code (Dec 25, 2026), no pinch zoom (Dec 25, 2026), artifacts look like iOS pages (Dec 25, 2026), app screenshots stay current (Dec 17, 2026) and versions are dates (Dec 17, 2026).
