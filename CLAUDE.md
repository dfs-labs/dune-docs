# CLAUDE.md

Guide for an AI coding agent working in this repo. This repo is a kit of Markdown files; it has no code, no build and
no tests. See `README.md` for what the kit does and how to install it.

## Layout

| Path | Contents |
|---|---|
| `skills/dune-docs/SKILL.md` | The skill: rules, modes, procedure, report format |
| `skills/dune-docs/reference/` | `doc-set.md`, `mermaid.md`, `style.md`, `ledger.md`, `history.md`, `user-guide.md` (rules for the generated end-user guide `docs/user-guide.md`) |
| `agents/` | `kwisatz-haderach.md` (manager), `liet-kynes.md`, `thufir-hawat.md`, `truthsayer.md` |
| `examples/claude-md-snippet.md` | Lines a user pastes into their own `CLAUDE.md` |
| `trials/2026-12-react-supabase-app.md` | Write-up of the first trial on a real repo |
| `README.md`, `GUIDE.md`, `CHANGELOG.md` | User-facing docs; `GUIDE.md` is the step-by-step guide to using the kit (not the generated `docs/user-guide.md`) |

## Rules block must stay identical

The six rules sit between `<!-- dune-rules:start -->` and `<!-- dune-rules:end -->` in `SKILL.md` and in all four agent
files. Any edit goes into all five files. Check that they match (prints one line per file; all five hashes must be equal):

```
for f in skills/dune-docs/SKILL.md agents/*.md; do sed -n '/dune-rules:start/,/dune-rules:end/p' "$f" | md5sum; done
```

## Conventions

- All four agents set `model: opus` in their frontmatter. If you change one, change all four and the
  "Agents" section of `README.md`.
- Tool lists differ on purpose: `truthsayer` has no `Write`; only `kwisatz-haderach` has `Agent`.
- Replace wording outright when you edit the kit's own files. Git history is the record; leave no commented-out old
  text.
- Add a line to `CHANGELOG.md` for any change to behaviour.
- Plain, professional wording in anything a user reads. Dune flavour is limited to the agents' own chat messages;
  text they write into a user's docs has none.
- Keep the kit self-contained: it names no outside project, tool chain or organisation.

## Not yet confirmed

- **Unverified:** a real install and run of `/dune-docs` and the subagents. The trial followed the kit by hand from its
  files (see `trials/2026-12-react-supabase-app.md`). Confirm by installing the kit and running it on a repo.
- **Unverified:** that GitHub renders every Mermaid template in `reference/mermaid.md`; the trial rendered them with a
  different Mermaid version.
