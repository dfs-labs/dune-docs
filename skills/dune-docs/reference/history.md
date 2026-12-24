# History file

`docs/docs-history.md` in the target repo records wording the skill replaced, so the docs themselves stay clean.
It is a log: rule 3 does not apply to edits of it. Rule 5 does: if the old text held a secret, write
`[secret removed]` in its place.

## Rules

- Created on the first replacement, with the header below. Never created otherwise.
- Append-only. New entries go at the top, directly under the header. Existing entries are never edited,
  reordered or trimmed.
- One entry per replacement. A pure typo fix gets none.
- Today's date, `YYYY-MM-DD`. Doc is the path, then the section heading. Old text is quoted verbatim
  (several lines allowed, as a blockquote). Why names the code fact that made it wrong, with the file.
- No line budget.

## Format

```
# Docs history

Wording replaced by dune-docs, newest first. The docs hold the current text only.

## 2026-12-19: README.md, Quick start
- **Old:** The API listens on port 3000.
- **Why:** `src/server.ts` reads `PORT`, default 8080.
```
