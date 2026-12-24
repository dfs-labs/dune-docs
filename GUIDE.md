# Guide to using dune-docs

A step-by-step guide for someone new to dune-docs. It has two parts:

- [Section A](#section-a-document-an-existing-repo): document a repo that has no docs, or stale ones, from its code.
- [Section B](#section-b-keep-docs-current-in-everyday-coding-sessions): keep the docs current as you work.

Then [troubleshooting](#troubleshooting), [opting out of the ledger](#opt-out-of-the-ledger) and
[uninstalling](#uninstall). The [README](README.md) is the reference; this guide is the walk-through.

You need `git` and a bash shell (Git Bash works on Windows). The kit never edits code and never commits or pushes: it
leaves its output in your working tree for you to review.

## Section A: document an existing repo

### 1. Get the kit

1. Clone or download this repo. Below, `<kit>` means the folder you put it in.

### 2. Install the skill and the four agents

Pick one: project-level (one repo) or user-level (every project). Nothing is built; folders are copied.

**Project-level.** Run these from the root of the repo you want documented.

macOS/Linux:

```
mkdir -p .claude/skills
cp -R <kit>/skills/dune-docs .claude/skills/
mkdir -p .claude/agents && cp <kit>/agents/*.md .claude/agents/
```

Windows (PowerShell):

```
New-Item -ItemType Directory -Force ".claude\skills"
Copy-Item -Recurse <kit>\skills\dune-docs ".claude\skills\"
New-Item -ItemType Directory -Force ".claude\agents"
Copy-Item <kit>\agents\*.md ".claude\agents\"
```

Commit `.claude/skills/` (and `.claude/agents/`) if you want teammates to get them.

**User-level.** Run these from the root of the kit.

macOS/Linux:

```
mkdir -p ~/.claude/skills
cp -R skills/dune-docs ~/.claude/skills/
mkdir -p ~/.claude/agents && cp agents/*.md ~/.claude/agents/
```

Windows (PowerShell):

```
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse skills\dune-docs "$HOME\.claude\skills\"
New-Item -ItemType Directory -Force "$HOME\.claude\agents"
Copy-Item agents\*.md "$HOME\.claude\agents\"
```

Then check that `SKILL.md` is where it should be:

- Project-level: `.claude/skills/dune-docs/SKILL.md`
- User-level: `~/.claude/skills/dune-docs/SKILL.md` (Windows: `%USERPROFILE%\.claude\skills\dune-docs\SKILL.md`)

### 3. Open Claude Code in the repo

1. Open a terminal in the root of the repo you want documented.
2. Start a **new** Claude Code session there, so it loads the skill and agents. A session that was already open does
   not see them.

### 4. Ask for the docs

Type exactly:

```
Use kwisatz-haderach to document this repo from its code.
```

### 5. What happens

`kwisatz-haderach` is the manager. It:

1. Snapshots any uncommitted changes you already have, so it can tell its own edits apart from yours.
2. Looks for a ledger and a baseline. With no docs present it runs in full mode and builds the whole doc set from the
   code alone. If the folder is not a git repo it also runs in full mode, with no ledger.
3. Surveys the repo and decides which docs are missing or stale.
4. Hands out the work. `liet-kynes` gets the architecture and data model docs. `thufir-hawat` gets the code structure
   and data flow docs, the README's layout and scripts sections and, when it applies, the end-user guide
   `docs/user-guide.md`. The manager writes the rest of the README and `CLAUDE.md` itself. If a specialist is not
   installed, it does that part itself and says so.
5. Has `truthsayer` check every changed doc against the code. If `truthsayer` is not installed, the manager checks
   and says in the report that no independent verifier ran.
6. Reads all the docs together so names, paths and commands agree.
7. Writes `docs/docs-ledger.md`: one row for the run, with the commit it covered through.
8. Checks that no non-doc file changed and that no doc contains a secret, then reports.

The doc set it builds (see `skills/dune-docs/reference/doc-set.md` for when each applies): `README.md`,
`docs/architecture.md`, `docs/code-structure.md`, `docs/data-flow.md`, `docs/data-model.md` when the repo has a
database or schema, `docs/user-guide.md` when the repo has a user interface and no end-user guide elsewhere,
`CLAUDE.md` if there is none, and `docs/docs-ledger.md`.

### 6. Read the report

The run ends with a report. Before the list below, the manager says which specialists and verifier ran and which it
stood in for. The report then has, in this order:

| Heading | What it tells you |
|---|---|
| **Files** | Every file created or changed, one line each, plus one line saying whether the end-user guide (`docs/user-guide.md`) applies and why. |
| **Unverified** | Statements the code could not confirm, each with what would confirm it. |
| **Replaced** | Wrong statements that were corrected, with the reason and the `docs/docs-history.md` entry holding the old wording. |
| **Over budget** | Docs longer than their line budget. Session mode only reports them; full mode trims them and reports any still over. `CLAUDE.md` and `docs/user-guide.md` are never trimmed. |
| **Not fixed** | Bugs found in the code (including wrong on-screen text and screens nothing in the app leads to), committed secrets, missing docs a session pass did not create, and docs that contradict the code. The kit does not fix code or remove committed secrets: you do. |
| **Baseline** | What the run compared against: the ledger (a commit), the git rule, or full. |
| **Full pass due** | Last line, only when due. See Section B. |

### 7. What "Unverified" means, and how to clear it

A doc line marked **Unverified:** is a claim the code cannot prove, such as a deployed URL or a dashboard setting. The
kit does not guess; it writes the claim, marks it, and says what would confirm it:

```
**Unverified:** <claim>. Confirm by <what would confirm it>.
```

Each one is also listed under "Open Unverified items" in `docs/docs-ledger.md`. To clear one:

1. Do the check named after "Confirm by" yourself (for example, look at the hosting dashboard).
2. Edit the doc so the line is a plain statement, or delete it if it was wrong.
3. Run `/dune-docs full`. Full mode removes open items whose doc line no longer exists. A later pass also removes an
   item when the repo itself confirms the claim.

### 8. Review with git diff

Nothing is committed for you.

1. Run `git status` to see the new and changed files.
2. Run `git diff` to read the changes to existing files. New files are untracked, so open them directly.
3. Fix anything you disagree with by editing the file.

### 9. Commit

Commit the docs and `docs/docs-ledger.md` together, so the next pass starts from the commit this one covered. If
`docs/docs-history.md` exists (it is created the first time wrong wording is replaced), commit it too.

## Section B: keep docs current in everyday coding sessions

### 1. Install

Install the skill as in Section A, step 2. The agents are optional for this use; the skill works without them. For a
team, install it project-level and commit `.claude/skills/`.

### 2. Add the wrap-up lines to your project's CLAUDE.md

Paste this into the project's `CLAUDE.md` (it is also in [examples/claude-md-snippet.md](examples/claude-md-snippet.md)):

```
When I say a session is done or I am wrapping up, run the dune-docs skill (/dune-docs) before you finish.
Leave the doc changes uncommitted so I can review them with git diff.
```

With these lines Claude updates the docs at the end of a session without being asked for docs. You still say you are
done. Without them, the skill's description still tells Claude to run it when you say you are done.

### 3. Code as usual

Nothing runs in the background. The skill does not run on its own.

### 4. At wrap-up

Do either:

- Say "we're done, update the docs" (or similar).
- Type `/dune-docs`.

This is session mode. It finds what changed since the last docs pass, using the ledger, and edits only the docs those
changes affect. If nothing changed that a doc describes, it changes nothing and says so. The ledger still gets a
row. Session mode does not create a missing doc: it lists it under **Not fixed** and suggests `/dune-docs full`.

### 5. When to run `/dune-docs full`

Type `/dune-docs full` to check every doc in the doc set against the code, create missing ones, and trim the ledger to
its newest 20 rows. Run it:

- When a report ends with the line `Full pass due: run /dune-docs full`. That line appears when the last full pass is
  more than 30 days old, or 10 or more session passes have followed it.
- When the report says a doc is missing.
- When the report says the ledger is unreadable.

### 6. Review and commit

1. Read the report.
2. Run `git diff` and read the changes.
3. Commit the docs together with `docs/docs-ledger.md` (and `docs/docs-history.md` if it exists).

## Troubleshooting

| Problem | What to do |
|---|---|
| `/dune-docs` or `kwisatz-haderach` is not found | The skill and agents load when a session starts. Start a new Claude Code session after installing, and check that `SKILL.md` is at the path in Section A, step 2. |
| It fails on Windows | The skill's git snapshot commands need bash. Use Git Bash. Under `sh` or `dash` the second snapshot command prints `read: Illegal option -d` and lists no hashes; wrap both commands in `bash -c '...'`. |
| You are on macOS and the snapshot prints no hashes | **Unverified:** whether the snapshot commands run under zsh, the macOS default. To confirm, run them in zsh in a repo with one modified file. If no hash line appears, wrap them in `bash -c '...'`. |
| The folder is not a git repo | The skill runs in full mode and writes no ledger, and says so in the report. There is no baseline, so every run is a full pass. |
| The report says the ledger is unreadable | Run `/dune-docs full`. It rebuilds the ledger. |
| The report says a doc is missing after a session pass | Session mode never creates docs. Run `/dune-docs full`. |
| No `docs/user-guide.md` was created | The report's **Files** section says whether the guide applies and why. There are three possible reasons. (1) It was a session pass, which never creates docs: run `/dune-docs full`. (2) The repo has no user interface (something that renders one, and at least one screen a person can reach), so it gets no guide. (3) The repo already has an end-user guide elsewhere, for example `docs/usage.md`: it counts as the guide, so it is left alone and named in the report, and `/dune-docs full` does not add a second one. |
| A specialist agent is not installed | The manager does that part itself and says so. Nothing to fix; install all four agents if you want the full team. |

## Opt out of the ledger

Put this line in the project's `CLAUDE.md`:

```
dune-docs: no ledger
```

The skill then neither reads nor writes `docs/docs-ledger.md`, and finds its baseline from the last commit that
touched `README.md`, `CLAUDE.md` or `docs/`. It gives no "Full pass due" reminder. An existing ledger file is left
alone; delete it yourself if you want it gone.

## Uninstall

1. Delete the `dune-docs` folder from `~/.claude/skills/` or `.claude/skills/`.
2. If you installed the agents, delete `kwisatz-haderach.md`, `liet-kynes.md`, `thufir-hawat.md` and `truthsayer.md`
   from `~/.claude/agents/` or `.claude/agents/`.
3. On Windows the same folders are under `%USERPROFILE%\.claude\` or `.claude\`.
4. If you pasted the wrap-up lines or the opt-out line into `CLAUDE.md`, remove them.
5. Docs the skill wrote stay in your repo. Delete `docs/docs-ledger.md` and `docs/docs-history.md` too if you want them
   gone.
