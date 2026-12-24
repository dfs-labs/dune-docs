# Style

## Concision rules

- Say it once. Lead with the fact.
- Prefer a table, list or diagram to a paragraph when the content is a set of parallel facts.
- Name real files, functions, tables and commands. Write `src/api/auth.ts`, not "the auth module". Exception: `docs/user-guide.md` names none of these (see `user-guide.md`).
- Describe how it works now, not how it was built. No history, no plans, unless a `TODO` exists in the code. Replaced wording goes in `docs/docs-history.md`, never in the doc itself.
- Do not restate what the code makes obvious. Explain structure, flow and the why behind non-obvious choices.
- Present tense, active voice, plain words.

## Banned filler

Do not write: "comprehensive", "robust", "seamless", "powerful", "leverage", "utilize", "cutting-edge",
"state-of-the-art", "easy to use", "simply", "just", "basically", "in order to", "it should be noted that",
"as you can see", "this section describes", "feel free to", "world-class", "blazing", "elegant", "best-in-class".

## Line budgets

Counted in lines of the file, excluding Mermaid blocks. A pass reports any doc over budget; full passes trim it.

| Doc | Small repo (under about 50 source files) | Large repo |
|---|---|---|
| `README.md` | 80 | 150 |
| `docs/architecture.md` | 60 | 120 |
| `docs/code-structure.md` | 60 | 150 |
| `docs/data-flow.md` | 60 | 120 |
| `docs/data-model.md` | 60 | 150 |
| `docs/user-guide.md` | 120 | 250 |
| `CLAUDE.md` | 100 | 200 |
| `docs/docs-history.md` | none (append-only log) | none |
| `docs/docs-ledger.md` | none (a full pass trims it to 20 rows) | none |

A doc over budget is cut by removing filler and repetition first, then detail the code already shows. Never cut
a fact to meet a budget if it cannot be found elsewhere; report the doc as over budget instead.
`CLAUDE.md` is the user's file: report it, never trim it. `docs/user-guide.md` is reported over budget and never trimmed.

Count with this command (it leaves out Mermaid blocks, fence lines included):

```
awk '/^```mermaid/{m=1;next} m&&/^```/{m=0;next} !m{c++} END{print c+0}' <file>
```

## Unverified

Write what cannot be confirmed from the repo as one line:

`**Unverified:** <the claim>. Confirm by <what would confirm it>.`

Examples: a production URL, hosting settings, a plan tier, a dashboard toggle. List every one in the report.

How a tool outside the repo behaves (a database, a host, a browser) is confirmed only if the repo's code, config or
comments show it. Otherwise write it as Unverified, or leave it out.

## Replaced text

Wrong text is replaced in place with the corrected text only. No `OLD` comments, no struck-through text.
The old wording goes to `docs/docs-history.md` (rule 3; format in `history.md`). Pure typo fixes get no entry.
