# Changelog

## 0.2.1 - 2026-12-21

- All four agents now set `model: opus`, which follows Claude Code's current default Opus (was pinned to `claude-opus-5-5`).

## 0.2.0 - 2026-12-21

- Defined the optional `docs/user-guide.md`: new reference file `skills/dune-docs/reference/user-guide.md` (UI detection, sources, structure, style, banned detail, admin screens), a doc-set row, and a 120 / 250 line budget that is reported, never trimmed.
- Skill: full mode creates or verifies the user guide for repos with a user interface; session mode updates the sections a change affects, and lists a missing guide under **Not fixed** only when the repo has a user interface.
- Agents: `kwisatz-haderach` decides whether the guide applies and links it from the README, `thufir-hawat` writes it and reports an evidence list (guide section to source files), and `truthsayer` checks it against that list and removes developer detail.
- README, `GUIDE.md` and `CLAUDE.md` describe the user guide; the kit's own `GUIDE.md` is now called the guide to using dune-docs, so it is not confused with the generated `docs/user-guide.md`. The README and `GUIDE.md` say that an end-user guide already elsewhere in the repo is left alone and no second one is written.
- Fixes from the user guide trial. User guide: labels follow the code's spelling when styling changes the capitals, icon-only controls are described by appearance, messages holding a banned term are quoted up to it, wrong on-screen text and screens nothing leads to are reported under **Not fixed**. Skill: a link to a missing doc is reported with that doc in session mode, and the end-of-run secrets check also covers short secrets found in the code.

## 0.1.2 - 2026-12-19

- Added `GUIDE.md`, a step-by-step user guide (README links to it), and removed the commented-out old-wording blocks from the kit's own files: wording is now replaced outright and git history is the record.

## 0.1.0 - 2026-12-19

First release of the kit.

- `dune-docs` skill: six rules, `session` and `full` modes, and a report format that ends every run.
- Reference files: doc set, Mermaid templates, style and line budgets, history file, docs ledger.
- Docs ledger (`docs/docs-ledger.md`) with "Full pass due" reminder and a `CLAUDE.md` opt-out line.
- Replaced wording goes to `docs/docs-history.md`.
- README with install steps for user-level and project-level, macOS/Linux and Windows.
- `examples/claude-md-snippet.md`: wrap-up lines and the ledger opt-out line.
- `kwisatz-haderach` agent: the document manager (survey, delegate, verify, ledger, report).
- `liet-kynes` (architecture and data model), `thufir-hawat` (code structure and data flow) and `truthsayer` (independent check) agents.
- README "Agents" section: roster, how to point the manager at an existing repo, how to change the model, and how to edit the rules.

## 0.1.1 - 2026-12-19

Fixes from the first trial on a real repo (`trials/2026-12-react-supabase-app.md`).

- Ledger: seeded from Unverified lines already in the docs, drops items the repo proves false, header no longer claims a cap between full passes, `docs/docs-ledger.md` listed in the doc set and budget tables.
- Full mode never trims `CLAUDE.md`; it reports it. Line budgets now come with a counting command.
- Content already in another doc counts as present, old-style `OLD` comments in existing docs are left alone, and outside-tool behavior needs repo evidence or is marked Unverified.
- Snapshot commands: bash required, zsh marked Unverified. An unreadable ledger tells the user to run `/dune-docs full`.
- `kwisatz-haderach`: mode precedence, any failed agent call falls back, ledger opt-out in existing-system mode.
- `liet-kynes`, `thufir-hawat`: started directly, they follow session mode and say no ledger row was written. `truthsayer`: started directly, it checks the changed docs from `git`.
