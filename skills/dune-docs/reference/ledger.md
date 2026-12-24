# Docs ledger

`docs/docs-ledger.md` in the target repo records what each docs pass covered, so the next pass starts from the
right commit and Unverified items are not forgotten. It is a log, like `docs/docs-history.md` (see
[history.md](history.md)): rule 3 does not apply to it. Rows are added and trimmed without history entries.
Rule 5 does apply: no secrets, not even in notes.

## Rules

- Created on the first pass in a repo, in either mode, unless the user opted out (below).
- Every pass adds exactly one row at the top of the table, even a pass that changed no doc.
- **Covered through** is `git rev-parse --short HEAD` at the end of the pass. If the pass also covered uncommitted
  changes, append ` + uncommitted`: those changes are committed later, after that commit, so the next pass sees them
  again. Re-checking is cheap, and tracking uncommitted work is not reliable. The next pass reads the first word only.
- **docs changed** lists the docs the pass created or edited, not the ledger itself. `none` if empty.
- **notes** is a few words: counts of Unverified items added or resolved, or why the baseline fell back.
- **Last full pass** is `none` until a full pass runs. Only full mode sets it (today's date and `HEAD`).
- **Open Unverified items**: one line per item, in the form `<doc>: <claim>. Confirm by <what would confirm it>.`
  Every pass tries to confirm each item against the repo. An item it confirms is removed, and the doc line is
  corrected to a plain statement. New Unverified lines the pass wrote are added. `none` if empty.
- An item the repo shows to be false is not left open: the pass corrects the doc line under rule 3 (with a history
  entry) and removes the item.
- When the ledger is created or rebuilt, seed the items from the Unverified lines already in `README.md`,
  `CLAUDE.md` and the other docs in the doc set (`doc-set.md`), not the history file, the ledger or docs outside the
  doc set, so a claim marked unconfirmed before the ledger existed is not forgotten.
- **Trimming happens in full mode only.** Full mode drops rows beyond the newest 20 (git history keeps them) and
  removes items whose doc line no longer exists. Session mode adds a row and edits the open items; it never
  drops a row.
- Not a git repo: no ledger is written (there is no `HEAD`). Say so in the report.

## Format

```
# Docs ledger

Maintained by the dune-docs skill. One row per docs pass, newest first. A full pass trims it to 20 rows.

Last full pass: <YYYY-MM-DD>, covered through <short sha>

## Open Unverified items
- <doc>: <claim>. Confirm by <what would confirm it>.

## Passes
| date | mode | covered through | docs changed | notes |
|---|---|---|---|---|
| <YYYY-MM-DD> | <session or full> | <short sha>[ + uncommitted] | <paths, comma separated> | <few words> |
```

## Example

```
# Docs ledger

Maintained by the dune-docs skill. One row per docs pass, newest first. A full pass trims it to 20 rows.

Last full pass: 2026-11-02, covered through 9f3c2ab

## Open Unverified items
- docs/architecture.md: production URL. Confirm by checking the hosting dashboard.

## Passes
| date | mode | covered through | docs changed | notes |
|---|---|---|---|---|
| 2026-12-19 | session | a1b2c3d + uncommitted | docs/architecture.md, docs/data-flow.md | 1 Unverified added |
| 2026-11-20 | session | 5d6e7f8 | none | no doc affected |
| 2026-11-02 | full | 9f3c2ab | README.md, docs/architecture.md, docs/code-structure.md | first full pass |
```

## Reading it

1. Take the first row of the table. Its **covered through** cell's first word is the baseline commit.
2. The ledger is unreadable if the file is missing the table, the header line, or a parseable first row (a conflict
   marker left in it counts). Treat it as missing for this run: use the git baseline in `SKILL.md`, leave the file
   untouched in session mode and report it under **Not fixed**, and rebuild it from scratch in the next full pass.
   The header line is `# Docs ledger`; the wording of the sentence under it does not matter, so ledgers written
   with the older sentence are still readable.
3. **Full pass due**: the report ends with this line when **Last full pass** is more than 30 days before today, or
   10 or more session rows sit above the newest full row (counting the row this pass just added). With
   **Last full pass** `none`, measure the age from the oldest row's date and count every session row.

## Merge conflicts

Two branches can each add a row. The person merging resolves the conflict, by keeping both rows, newest date first (same date: either order), with one
copy of the header. For **Last full pass** keep the later date. For open items keep the union, without duplicates.
Do not edit the rows themselves. The merged `HEAD` descends from both sides, so the newest row's commit is still an
ancestor of it.

The skill never resolves conflict markers itself. It treats a ledger that still contains them as unreadable (see
"Reading it"): session mode leaves it alone and reports it, full mode rebuilds it.

## Opting out

A user who does not want the ledger puts this line in the project's `CLAUDE.md`:

```
dune-docs: no ledger
```

When that line is present, the skill neither reads nor writes `docs/docs-ledger.md` and uses the git baseline
(`SKILL.md`, step 2). The report never says "Full pass due", since there is nothing to measure. An existing ledger file is
left as it is.
