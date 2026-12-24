---
name: dune-docs
description: Writes and updates accurate, concise project documentation (README, architecture, code structure, data flow, data model, and a user guide when the repo has a user interface) from the code. Use when the user asks to update, write or check docs, runs /dune-docs, or says a coding session is done or they are wrapping up.
---

# dune-docs

Keeps a repo's documentation true to its code. Accuracy first, then brevity.

## Rules

<!-- dune-rules:start -->
1. Every statement is checked against the source before it is written. What can't be confirmed (a deployed URL, a dashboard setting) is written as **Unverified:** with what would confirm it.
2. Short and plain. No filler, no marketing words, no restating the code. `reference/style.md` lists banned phrases and a line budget per doc.
3. Update, don't rewrite. Accurate text is left alone. Wrong text is replaced with the corrected text only; the old wording moves to `docs/docs-history.md` with the date, the doc and section, and why (format in `reference/history.md`). The docs ledger and the history file are logs: edits to them (rows added, and the ledger trimmed) never create history entries; the history file is append-only.
4. Writes only `.md` files and files under `docs/`. Never edits code; bugs found are reported, not fixed.
5. Never writes secrets: no keys, tokens, passwords or connection strings, only env var **names**. A committed secret found in the repo is reported to the user and not copied.
6. Never commits or pushes. The user reviews `git diff`.
<!-- dune-rules:end -->

Breaking a rule is a defect, even if the docs read well.

## Before you start (both modes)

Uncommitted code that is already there belongs to the user. Snapshot it now so the end-of-run check can tell it
apart from anything changed during this run. Run from the repo root (`cd "$(git rev-parse --show-toplevel)"`):

```
git status --porcelain -z --untracked-files=all | tr '\0' '\n'
git status --porcelain -z --untracked-files=all | while IFS= read -r -d '' e; do
  if [ -n "$skip" ]; then skip=; continue; fi
  case "${e:0:2}" in R?|?R|C?|?C) skip=1;; esac
  f="${e:3}"; [ -f "$f" ] && echo "$(git hash-object -- "$f") $f"
done
```

Keep both outputs in your notes (not in a file inside the repo). The first lists the paths already modified or
untracked; the second prints each one's content hash and path, so a later edit to an already-modified file shows.
`-z` keeps paths with spaces or non-ASCII characters intact, and the `case` skips the origin path that follows a
staged rename or copy. Not a git repo: skip the snapshot and the git check at the end, and say so in the report.

These commands need bash (Git Bash on Windows is bash). Under `sh` or `dash` the second command prints an error
(`read: Illegal option -d`) to stderr, exits 0 and prints no hashes, so wrap both commands in `bash -c '...'` if your
shell is one of those.
**Unverified:** that they run under zsh, the macOS default. Confirm by running both in zsh in a repo with one
modified file: if no hash line appears, wrap them in `bash -c '...'` there too.

## Modes

| Mode | Trigger | Scope |
|---|---|---|
| `session` (default) | `/dune-docs`, or the user says the session is done | Only what changed since the last docs pass. Edit only docs those changes affect. |
| `full` | `/dune-docs full`, or no change set can be found | The whole repo, from code alone. Create or verify every doc in the doc set line by line, trim docs over budget, and consolidate the ledger. |

### Session mode: the change set

Run from the repo root (see "Before you start"). First find the baseline commit, in this order:

1. **Ledger.** Skip this step if `CLAUDE.md` has a line `dune-docs: no ledger` (the user opted out). Otherwise read
   `docs/docs-ledger.md` ([reference/ledger.md](reference/ledger.md)). Take the first word of the first row's
   **covered through** cell. If `git merge-base --is-ancestor <sha> HEAD` confirms it, that is the baseline.
2. **Git rule.** If the ledger is opted out, missing, unreadable, or its commit is not an ancestor of `HEAD`
   (history was rewritten), use the last commit that touched `README.md`, `CLAUDE.md` or `docs/`:
   `git log -1 --format=%H -- README.md CLAUDE.md docs/`. Say in the report which of those applied.
3. **Full mode.** If the folder is not a git repo, or no commit has touched those paths, there is no change set.
   Say so and run full mode.

Then gather the change set:

1. `git status` and `git diff HEAD`: uncommitted changes.
2. The commits since the baseline: `git log --stat <baseline>..HEAD` and `git diff <baseline>..HEAD`.

Map each changed file to the docs it affects (see `reference/doc-set.md`) and re-check only those. If nothing
changed that a doc describes, change nothing and say so (the ledger still gets its row). A doc-set doc that does not
exist yet is not created in session mode: list it under **Not fixed** and suggest `/dune-docs full`. List a missing
`docs/user-guide.md` only when the repo has a user interface (see "The user guide"). If a doc still links to a missing
doc, leave the link and name it on the same **Not fixed** line: a full pass recreates the target. The history
file and the ledger are the exceptions: create each when first needed. If the change set is very large (for
example the whole history, because no doc was ever committed after the first commit), say so and recommend full mode.
A doc-set doc whose content already sits in another doc is present, not missing, and old-style `<!-- OLD ... -->`
comments already in a doc are left alone: see "Docs that already exist" in [reference/doc-set.md](reference/doc-set.md).

If `docs/user-guide.md` exists, find the parts of it the change set affects by tracing: from each changed file to the
screens that use it (its importers, the route or screen switch that shows them), then to the guide section for each
screen. Update a section only when what a person sees or does there changed. A new screen gets a section; a removed
screen loses its section, with the old wording in the history file.

### Full mode

1. Map the repo first: `Glob` for layout, then entry points, config, scripts and schema or migrations. On a large
   repo, work area by area.
2. For each doc in `reference/doc-set.md` that applies: create it, or read it line by line against the code and
   fix it. `docs/user-guide.md` applies only when the repo has a user interface (see "The user guide").
3. Trim any doc over its line budget (`reference/style.md`).
   Two exceptions are reported over budget and never trimmed: `CLAUDE.md`, because it is the user's own file, and
   `docs/user-guide.md`, because its length follows the number of screens.
4. Consolidate the ledger (below): set **Last full pass**, remove open items whose doc line no longer exists, and
   after this pass's row is added keep only the newest 20 rows. An unreadable ledger is rebuilt from scratch here: header, **Last full pass**, the
   open Unverified items from this pass, and this pass's row.

### The user guide

`docs/user-guide.md` is for the people who use the app, not for developers. Its rules, including how to tell whether
the repo has a user interface, are in [reference/user-guide.md](reference/user-guide.md).

- No user interface: write no guide, and never list it as missing.
- An end-user guide already exists elsewhere in the repo: it counts as present. Leave it alone and name it in the report.
- The guide names no source files, so keep a list of guide section to the source files that prove it while you write.
  Check the guide against that list. It belongs in your notes or report, never in the guide.
- When `docs/user-guide.md` exists and the README does not link to it, add a one-line link.

## The ledger (every pass)

Unless the user opted out (`dune-docs: no ledger` in `CLAUDE.md`) or the folder is not a git repo, finish every
pass, in either mode, by updating `docs/docs-ledger.md`. Format, example, conflict handling and opt-out are in
[reference/ledger.md](reference/ledger.md).

0. If `reference/ledger.md` calls the ledger unreadable (this includes merge-conflict markers), session mode skips
   steps 1 to 3, leaves the file exactly as it is and reports it under **Not fixed**. Full mode rebuilds it (Full mode
   step 4).
   The **Not fixed** line reads "ledger unreadable: run `/dune-docs full` to rebuild it".
1. Create it if it is missing, with **Last full pass** `none` (session mode) or today's date and `HEAD` (full mode).
   When you create or rebuild it, seed **Open Unverified items** from the docs already in the repo: run
   `grep -niE 'unverified' README.md CLAUDE.md` plus the same search over the docs in `reference/doc-set.md`
   (not `docs/docs-history.md`, `docs/docs-ledger.md` or any other file in `docs/`, which this skill never checks or
   edits), and add one item per hit that marks a claim as unconfirmed (not every use of the word).
2. Try to confirm each open Unverified item against the repo. Remove the ones you confirm and correct the doc line
   to a plain statement. Add the Unverified lines this pass wrote.
   If the repo shows an item's claim is false, correct the doc line under rule 3 (with a history entry) and remove
   the item.
3. Add one row at the top of the table: today's date, the mode, `HEAD` as **covered through** (short sha, plus
   ` + uncommitted` if uncommitted changes were covered), the docs changed, a few words of notes.
4. Session mode never drops a row or sets **Last full pass**. Full mode does both: after step 3 it keeps the newest
   20 rows (so the result is 20, not 21) and sets **Last full pass**, as in Full mode step 4.
5. Decide "Full pass due" as `reference/ledger.md` says (over 30 days, or 10+ session rows) and put it last in
   the report.

## Writing

- Doc set, required contents and when each applies: [reference/doc-set.md](reference/doc-set.md)
- Diagram templates GitHub renders and the pitfalls that break it: [reference/mermaid.md](reference/mermaid.md)
- Concision rules, banned filler, line budgets, Unverified convention: [reference/style.md](reference/style.md)
- User guide for repos with a user interface (when it applies, structure, style, banned detail):
  [reference/user-guide.md](reference/user-guide.md)
- History file format and a filled-in example: [reference/history.md](reference/history.md)
- Ledger format, filled-in example, merge conflicts, opt-out: [reference/ledger.md](reference/ledger.md)

## End of every run

1. Repeat the two commands from "Before you start". A file that is not `.md` and not under `docs/` is a defect
   if it is absent from the starting list, or its hash differs from the starting hash, or it was present and is now
   gone. Report it and do not touch it further. Changes that were already there at the start are the user's: never
   report them as defects.
2. Check no doc contains a secret value (rule 5): `grep -nEi` the docs you wrote, including `docs/docs-history.md` and `docs/docs-ledger.md`, for `\bsk-[A-Za-z0-9_-]{16,}`, `eyJ[A-Za-z0-9]`,
   `://[^/ ]+:[^@ /]+@`, `(key|token|secret|password)[A-Za-z_]*\s*[=:]\s*\S{8,}`, and any long random-looking string.
   These patterns miss short or plain passwords. For each secret you found in the code during the run, whatever its
   length, also check that its value is not in those docs. Never write the value in the report or your notes.
3. Report, in this order:
   - **Files**: created or changed, one line each. Add one line saying whether the user guide applies, and why.
   - **Unverified**: every item, with what would confirm it.
   - **Replaced**: every old statement replaced, with the reason, and the `docs/docs-history.md` entry it went to.
   - **Over budget**: docs over their line budget (`reference/style.md`), with line count and budget.
   - **Not fixed**: bugs, committed secrets, and docs that contradict code.
   - **Baseline**: the change set used: ledger (commit), git rule (with why the ledger was not used), or full.
   - **Full pass due**: last line, only when due: "Full pass due: run `/dune-docs full`" and the reason.
