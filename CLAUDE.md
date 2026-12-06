# unigetui-ignore-list

What is true in this repository now. The story behind each row is in `HISTORY.md`.

- `list.csv` lists WinGet packages whose updates fail through UniGetUI, or that install their own updates, for UniGetUI users to ignore. GitHub shows a CSV file as a table. The rows are sorted by name.
- The README and the GitHub About text are Claude's to write since 5 Dec 2026 ("Public-facing text" in the owner's global CLAUDE.md). Claude wrote the README on 5 Dec 2026. Facts for them are in the owner's notes for their PC, outside this repository.
- The repository is public at https://github.com/kaydenpmd/unigetui-ignore-list since 6 Dec 2026. It has no license file. Its About text is "WinGet packages whose updates fail in UniGetUI, and packages that install their own updates, for UniGetUI users to ignore.", and its topics are `unigetui` and `winget`.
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
- The failures so far come from one PC: UniGetUI 2026.3.6 running as administrator, WinGet 1.30.310, Windows 11 Pro build 26300, 16 Nov to 6 Dec 2026.
- The README's steps for ignoring a package come from UniGetUI's source at the tag `v2026.3.6` and its `docs/CLI.md`. Nobody tried them in the app. `uniget package ignored add` wasn't run, because the only UniGetUI on that PC runs as administrator and a terminal without admin can't reach it.
- The `commit-msg` hook runs vale-ai-tells on each commit message. An error stops the commit. Rewrite the message, never skip the hook.

## Checked against

Each line has a rule from the owner's global CLAUDE.md, the rule's version, the date of the check, and anything left.

- Writing rules for everything Claude writes: 26 Nov 2026, checked 5 Dec 2026. Nothing is left.
- One line per paragraph: 18 Nov 2026, checked 5 Dec 2026. Nothing is left.
- The `commit-msg` hook with vale-ai-tells: 26 Nov 2026, checked 5 Dec 2026. The hook is installed, and nothing is left.
- Public-facing text is Claude's to write: 5 Dec 2026, checked 5 Dec 2026. Claude wrote the README and the About text, and nothing is left.
- Interface text and its rulebook: 5 Dec 2026, checked 5 Dec 2026. The repository has no interface text. The README quotes UniGetUI's labels as UniGetUI shows them.
- Code gets a check too: 26 Nov 2026, checked 5 Dec 2026. The repository has no code.
- The review skills for the project's platform: 26 Nov 2026, checked 5 Dec 2026. The repository has no Swift, WinUI or web page.
- CLAUDE.md for the present and HISTORY.md for the past: 15 Nov 2026, checked 5 Dec 2026. Nothing is left.
- Log everything during development: 15 Nov 2026, checked 5 Dec 2026. The repository has no program.
- Keep every project level: 26 Nov 2026, checked 5 Dec 2026. The hook is a copy of the shared one in the owner's Vale folder. The repository has no other code.
- Follow existing design standards: 28 Nov 2026, checked 5 Dec 2026. The repository has nothing visual.
- Flags instead of values: 24 Sept 2026, checked 5 Dec 2026. The repository has no code.
- Artifacts look like iOS pages: 26 Nov 2026, checked 6 Dec 2026. The repository has no artifacts.
