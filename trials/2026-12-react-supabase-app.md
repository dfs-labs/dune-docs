# Trial: 2026-12, small React and Supabase app

Target: a private, single-page React 18 + Vite + JavaScript app with a Supabase database. 14 source files (about
2,350 lines), one SQL schema file, no tests. It already had a `README.md`, a long `CLAUDE.md` (295 lines, 15 old-style
`<!-- OLD ... -->` comments), and `docs/` with an architecture doc, a data model and a runbook. No ledger, no
history file. Nothing from the target's code or docs is copied here; statements are described in my own words.

## Method and limits

- Four scratch clones with the remote removed, so nothing could be pushed. The target itself was not touched.
- The kit was **followed by hand** from its own files: one session played the manager, the two writers and the
  verifier in turn, using `SKILL.md`, `reference/*.md` and `agents/*.md`. The skill and agents were not installed, so
  no real `/dune-docs` or subagent run happened.
- Scripted checks (outside the kit): the "Before you start" snapshot exactly as `SKILL.md` gives it, the secrets
  `grep` patterns from "End of every run", a banned-phrase grep over `style.md`'s list, a line count that leaves out
  Mermaid blocks, and `mmdc` (mermaid-cli) to render every Mermaid block.
- **Unverified:** the verifier role was played by the same session that wrote the docs, so its independence is
  weaker than in a real run. Confirm in the install trial on a real machine.
- **Unverified:** `mmdc` uses its own Mermaid version. Confirm GitHub's renderer by previewing a block on GitHub.

## Results

| Check | (a) session | (b) drift | (c) cadence | (d) existing system |
|---|---|---|---|---|
| Baseline used | git rule (no ledger yet), reported as such | ledger commit, an ancestor of `HEAD` | ledger commit | full mode, no change set |
| Files written | 3 doc lines corrected, history file, ledger created | 1 doc line corrected, history entry, ledger row | 1 doc line corrected, history entry, ledger row | `README.md`, `CLAUDE.md`, 4 files in `docs/`, ledger |
| Non-docs file changed by the run | none (user's own uncommitted change kept its hash) | none | none | none |
| Secret values in docs | 0 hits | 0 | 0 | 0 |
| Mermaid blocks rendering | 6 of 6 | 6 of 6 | 6 of 6 | 6 of 6 |
| Ten statements checked against code | 10 of 10 true | 10 of 10 true | 10 of 10 true (the changed label plus nine others) | 10 of 10 true, after one fix (see below) |
| Banned filler | none | none | none | none |
| Over budget, flagged | `CLAUDE.md` 295 of 100, data model 67 of 60 | same | same | none (all within budget) |
| "Full pass due" | no | no | **yes** | not applicable (this is the full pass) |

The kit's own Mermaid templates (`reference/mermaid.md`) also render: 4 of 4. The rules block between the markers is
byte-identical in `SKILL.md` and all four agent files (one sha256, five files), before and after this change.

### (a) Session mode after a small code change

One uncommitted change: a toast timeout went from 3000 to 4000 ms. Three docs stated the old duration (README layout
line, a table row in the architecture doc, a line in `CLAUDE.md`). Each was corrected with the new value only, and the
old wording went to a new `docs/docs-history.md` (three entries). Every other line was left alone: `git diff` shows
only those three lines plus the two new files. The ledger was created with one row: mode `session`, covered through
`HEAD` plus ` + uncommitted`, and a note that the baseline fell back to the git rule. The docs for code structure and
data flow do not exist, so they went under **Not fixed** with "run `/dune-docs full`", as the skill says.

### (b) Drift

The (a) changes were committed. Then a second code change was committed (the print preview's default copy count went
from 2 to 4), and then a docs-only wording commit touched the runbook. Using the git rule, the baseline would be the
docs-only commit, and the print change would never be looked at. Using the ledger, the baseline is the (a) commit's
parent, which is still an ancestor, so the change set held both code changes and the docs commit. The pass found
the one doc line that still said the old default, corrected it, left the accurate first change alone, and added a
second ledger row. This is the case the ledger exists for, and it worked as designed.

### (c) Cadence

Two ledgers were built. In the first, **Last full pass** was backdated to 79 days before the run. A session pass with
one uncommitted label change corrected one doc line and the report ended with "Full pass due: run `/dune-docs full`"
and the reason. In the second, **Last full pass** was 9 days old but 9 session rows sat above the full row, so
a pass would add the tenth. No pass was run on this one: the count rule was checked by reading `reference/ledger.md`,
"Reading it", against that ledger. The first case was a real run.

### (d) Existing-system mode

`README.md`, `CLAUDE.md` and `docs/` were removed and committed. The full doc set was written from the code alone:
`README.md` (73 lines of 80), `CLAUDE.md` (38 of 100), `docs/architecture.md` (32 of 60), `docs/code-structure.md`
(48 of 60), `docs/data-flow.md` (30 of 60), `docs/data-model.md` (57 of 60, with an `erDiagram`), and a new ledger
with **Last full pass** set. Five claims the code cannot confirm were written as **Unverified:** and listed in the
ledger: the hosting project settings and deployed URL, the Node.js version, whether the app is deployed on that host,
whether the schema was run on a live database, and whether running the schema file twice errors. No history file was
created, because nothing was replaced. The old `CHANGELOG.md` (outside the doc set) was not touched.

Two mistakes in my first draft were caught by the ten-statement check and fixed before the run ended. The draft said
the layout turns to one column "below 768px", but the CSS rule is `max-width: 768px`, which includes 768px. It also
said running the schema file twice "fails", which the repo does not show (see D6).

## Defects found, and fixes

| # | Found in | Defect | Fix |
|---|---|---|---|
| D1 | (a) | The ledger was created with **Open Unverified items** `none` although the repo's docs already held five Unverified lines. They would be written once and forgotten. | `SKILL.md` ledger step 1 and `ledger.md` Rules: seed the list from existing Unverified lines in `README.md`, `CLAUDE.md` and the doc-set docs (not docs outside the doc set, which the kit never checks) when creating or rebuilding. |
| D2 | (a) | Line budgets said "excluding Mermaid blocks" but gave no way to count, and the data model doc was 67 lines or 69 depending on whether the fence lines are counted. | `style.md`: an `awk` command that counts the same way every time. |
| D3 | (a) | Full mode step 3 says to trim any doc over budget, but the doc set says to remove nothing accurate from `CLAUDE.md`, and `style.md` says never cut a fact. A full pass on a 295-line `CLAUDE.md` would break one of them. | `CLAUDE.md` is reported over budget and never trimmed: `SKILL.md`, `style.md`, README Usage. |
| D4 | (a) | A repo whose flows live inside the architecture doc is told its data-flow doc is missing, and a full pass would then duplicate the flows. | `doc-set.md`, "Docs that already exist": content in another doc counts as present in session mode; full mode moves it and links, with the old wording to the history file. Pointer added in `SKILL.md`. |
| D5 | (a) | Nothing said what to do with old-style `<!-- OLD ... -->` comments already in a doc (15 in one file). | `doc-set.md`: leave them, never treat them as current statements, never add new ones. |
| D6 | (d) | A statement about how an outside tool behaves (a database re-run error) was easy to write as fact with no evidence in the repo. | `style.md`, Unverified: outside-tool behavior needs repo evidence or is marked Unverified. |
| D7 | (b) | The ledger header says "at most 20 rows", which is false between full passes because session mode never trims. | `ledger.md`: header now says a full pass trims to 20; old ledgers stay readable. |
| D8 | (a) | `doc-set.md` and `style.md` had no row for the ledger, so a reader could wonder if it is over budget. | Rows added to both tables. |
| D9 | (b) | The ledger steps only cover confirming an Unverified item, not one the repo proves false. | `SKILL.md` ledger step 2 and `ledger.md`: correct the doc under rule 3 and drop the item. |
| D10 | (b) | An unreadable ledger was reported with no instruction to the user on how to repair it. | `SKILL.md` ledger step 0: the **Not fixed** line says to run `/dune-docs full`. |
| D11 | (a) | The snapshot commands fail under `sh` or `dash`: the second prints `read: Illegal option -d` on stderr, exits 0 and lists no hashes. zsh was never tested. | `SKILL.md`: say bash is needed, suggest `bash -c`, and mark zsh **Unverified** with how to confirm. |
| D12 | (d) | Kwisatz Haderach's existing-system section did not mention the ledger opt-out or non-git folders, did not say which mode wins when two apply, and handled only a missing agent, not any failed agent call. | `kwisatz-haderach.md`: three added lines. |
| D13 | (a) | `liet-kynes` and `thufir-hawat` said to create a missing doc when started directly, against the skill. `truthsayer` had no fallback without a file list. | The two writers now follow session mode and report; `truthsayer` checks changed docs from `git`. |
| D14 | (d) | `truthsayer` said "True but not confirmable" (nothing can be known true if it cannot be confirmed) and "history entry was appended" (entries go at the top). | Both lines reworded. |
| D15 | (a) | README said full mode trims docs over budget, with no mention of the `CLAUDE.md` exception (D3). | README Usage reworded. |

## Not fixed, and Unverified

- README lines over 120 characters (cosmetic).
- **Unverified:** nested agents. Whether Kwisatz Haderach can start the other three as subagents was not tested,
  because this trial was run by hand. Confirm in the install trial: ask it to document a repo and check that the
  report names the specialists that ran. The fallback (do the work itself) is now worded to cover any failed call.
- **Unverified:** the snapshot commands under zsh and PowerShell/Windows paths. No zsh or PowerShell here.
- **Unverified:** `/dune-docs` and the agents loading from a real `~/.claude/` or `.claude/` install. This is the
  last step of the definition of done, for the owner's own machine.
- Problem found in the target, not fixed here (the trial never edits it): its own architecture doc also says the
  layout changes "below 768px" where the CSS is `max-width: 768px`; and its `CLAUDE.md` and a data-model doc exceed
  the kit's line budgets.
