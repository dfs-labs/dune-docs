# Doc set

Scale each doc to the repo: a small repo gets short docs. Line budgets are in `style.md`.

| Doc | Required contents | When |
|---|---|---|
| `README.md` | What it is, features, stack, quick start, scripts, env var names, layout | always |
| `docs/architecture.md` | Mermaid system context diagram and component diagram, each with a short explanation | always |
| `docs/code-structure.md` | Directory map, entry points, key modules and what each owns, conventions | always |
| `docs/data-flow.md` | One Mermaid sequence diagram for each of the one to three most important flows, plus state and storage notes | always |
| `docs/data-model.md` | Mermaid `erDiagram` from the schema or migrations, a table per entity, JSON column shapes, access rules | only when a database or schema exists |
| `docs/user-guide.md` | Task-based guide for end users: what the app is, getting started, one section per screen or flow, glossary, troubleshooting. Rules in `user-guide.md` (reference file) | only when the repo has a user interface; not for CLI-only, library or API-only repos |
| `docs/docs-history.md` | Append-only log of replaced text: date, doc and section, old text, why. Format in `history.md` | created on the first replacement; never otherwise |
| `docs/docs-ledger.md` | What each pass covered, last full pass, open Unverified items. Format in `ledger.md` | every pass in a git repo, unless the user opted out |
| `CLAUDE.md` | Verified and corrected line by line | when present (see below) |

## Where each fact comes from

- Stack, scripts, env var names: `package.json`, `pyproject.toml`, config files, `.env.example`. Names only, never values.
- Entry points and modules: the code, not the old docs.
- Data model: schema files and migrations. If none exist, skip the doc; do not infer tables from queries alone.
- Flows: trace the code path end to end. Name the real files and functions.

## Docs that already exist

- **Same content, different file.** A doc in the table is present if its required content already sits in another doc
  (for example the flow diagrams inside `docs/architecture.md`, with no `docs/data-flow.md`). Session mode does not
  call it missing. Full mode creates the table's doc, moves that content into it, and leaves a one-line link in the
  old place; the removed wording goes to `docs/docs-history.md`. Never keep the same content in two docs.
- **Old-style `<!-- OLD ... -->` comments** (from tools that kept replaced text inside the doc). Leave them. Do not
  treat their text as a current statement, and do not add new ones: replaced wording goes to the history file.
- **An end-user guide that already exists elsewhere** (for example a hand-written `docs/usage.md`) counts as the
  table's `docs/user-guide.md`. It is not moved, copied or checked, even in full mode, and the report names it. This
  overrides the first bullet.
- **Docs outside the table** (for example `docs/runbook.md`, `CHANGELOG.md`) are not checked and not edited.

## CLAUDE.md

- Present: correct it line by line. Keep its structure, voice and the user's own rules. Remove nothing
  that is accurate. Wrong lines are replaced under rule 3 (corrected text in place, old wording in the history file).
- Absent: create one only in `full` mode, short, covering commands, layout and conventions that Claude needs first.
  In `session` mode, do not create it.
