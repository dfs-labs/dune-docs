# dune-docs

New to the kit? Follow the step-by-step [guide to using dune-docs](GUIDE.md).

A Claude Code skill that keeps a repo's documentation true to its code: README, architecture, code structure, data
flow, data model, `CLAUDE.md` and, for repos with a user interface, an end-user guide (`docs/user-guide.md`). Accuracy
first, then brevity.

**What it does**

- Writes or updates docs from the code, checking each statement before it is written.
- Marks what it cannot confirm as **Unverified:**, with what would confirm it.
- In `session` mode, touches only the docs that the changes since the last pass affect, and writes the ledger.
- In `full` mode, checks every doc in its doc set against the code, builds missing ones, and writes the ledger. Other
  docs (for example `docs/runbook.md`) are not checked.
- For a repo with a user interface, writes `docs/user-guide.md` for the people who use the app. `/dune-docs` creates it
  in `full` mode only, and it has no screenshots: at most a placeholder comment where one could go. No guide is written
  for a repo with no user interface, or for one that already has an end-user guide elsewhere (for example
  `docs/usage.md`): that guide is left alone and named in the report.
- Keeps a small ledger of what each pass covered, so nothing slips between passes.

**What it does not do**

- It never edits code, and it never commits or pushes. Output stays in your working tree.
- It never writes secrets, only environment variable names.
- It needs `git` and a bash shell (Git Bash works on Windows). Outside a git repo it runs in full mode with no ledger.
- It does not run on its own. You call it, or Claude runs it when you say you are done (see Usage).

**Agents.** Four optional agents run the skill as a team: a manager, two writers and a verifier. See
[Agents](#agents). The skill works without them.

## Install

Pick user-level (every project) or project-level (one repo). Folders are copied, nothing is built.

### Skill only

User-level (run the commands from the root of this repo):

1. Clone or download this repo.
2. Create the target folder. macOS/Linux: `mkdir -p ~/.claude/skills`. Windows (PowerShell): `New-Item -ItemType Directory -Force "$HOME\.claude\skills"`.
3. Copy `skills/dune-docs` into it. macOS/Linux: `cp -R skills/dune-docs ~/.claude/skills/`. Windows: `Copy-Item -Recurse skills\dune-docs "$HOME\.claude\skills\"`.
4. Check that `~/.claude/skills/dune-docs/SKILL.md` exists (Windows: `%USERPROFILE%\.claude\skills\dune-docs\SKILL.md`).
5. Start a new Claude Code session so it loads the skill.

Project-level (from the root of the repo you want documented, with `<kit>` the path to this repo):

1. Clone or download this repo.
2. Create the target folder. macOS/Linux: `mkdir -p .claude/skills`. Windows (PowerShell): `New-Item -ItemType Directory -Force ".claude\skills"`.
3. Copy the skill in. macOS/Linux: `cp -R <kit>/skills/dune-docs .claude/skills/`. Windows: `Copy-Item -Recurse <kit>\skills\dune-docs ".claude\skills\"`.
4. Check that `.claude/skills/dune-docs/SKILL.md` exists.
5. Start a new Claude Code session in that repo. Commit `.claude/skills/` if you want teammates to get it.

### Skill plus agents

The `agents/` folder holds four agents: `kwisatz-haderach.md`, `liet-kynes.md`, `thufir-hawat.md` and `truthsayer.md`. The steps below copy every file in it.

User-level (from the root of this repo): do steps 1 to 4 of "Skill only", user-level, then copy the agents. macOS/Linux:
`mkdir -p ~/.claude/agents && cp agents/*.md ~/.claude/agents/`. Windows: `New-Item -ItemType Directory -Force "$HOME\.claude\agents"`,
then `Copy-Item agents\*.md "$HOME\.claude\agents\"`. Start a new Claude Code session.

Project-level (from the root of the target repo): do steps 1 to 4 of "Skill only", project-level, then copy the agents.
macOS/Linux: `mkdir -p .claude/agents && cp <kit>/agents/*.md .claude/agents/`. Windows: `New-Item -ItemType Directory -Force ".claude\agents"`,
then `Copy-Item <kit>\agents\*.md ".claude\agents\"`. Start a new Claude Code session in that repo.

**Upgrade.** Delete the installed `dune-docs` folder and the four agent files first, then copy again, so files removed in a newer version do not linger.

## Usage

- `/dune-docs`: session mode. Updates only the docs that changes since the last pass affect, and writes the ledger.
- `/dune-docs full`: full mode. Checks every doc in its doc set against the code, creates missing ones, trims docs over
  budget (it only reports `CLAUDE.md` and `docs/user-guide.md` over budget, never trims them), and writes the ledger.
- Say "we're done, update the docs" (or similar) at the end of a session. The skill's description tells Claude to run it.

To have Claude update docs at wrap-up without you asking for docs, paste the two lines from
[examples/claude-md-snippet.md](examples/claude-md-snippet.md) into the project's `CLAUDE.md`.

## Agents

The agents are optional. Each follows the `dune-docs` skill and carries its six rules, so it still behaves if the
skill is not installed. All four set `model: opus`.

| Agent | Job | Writes |
|---|---|---|
| `kwisatz-haderach` | Manager. Surveys the repo, picks session or full mode, delegates, has the verifier check the result, checks the docs agree with each other, writes the ledger and reports. | `README.md` (except the layout and scripts sections), `CLAUDE.md`, the ledger and, with the others, the history file |
| `liet-kynes` | Architecture and data model. | `docs/architecture.md`, `docs/data-model.md` |
| `thufir-hawat` | Code structure and data flow. | `docs/code-structure.md`, `docs/data-flow.md`, the README's layout and scripts sections and, for repos with a user interface, `docs/user-guide.md` |
| `truthsayer` | Independent check. Reads statements against the code, corrects false ones, marks unconfirmed ones **Unverified:**, cuts filler, flags docs over budget and suspected secrets. Adds no sections. | edits the docs it is given; no `Write` tool |

Only Kwisatz Haderach writes `docs/docs-ledger.md`. Every agent that replaces wording adds an entry at the top of
`docs/docs-history.md` (`truthsayer` hands the text to the manager when the file does not exist yet). If a specialist is not installed, Kwisatz Haderach does its part itself. If `truthsayer` is
not installed, it checks the docs itself and says in the report that no independent verifier ran.

**Point Kwisatz Haderach at an existing repo.** Install the skill and agents (see Install), start Claude Code in that
repo, and ask: "Use kwisatz-haderach to document this repo from its code." With no docs present it builds the whole
doc set and a new ledger from the code alone, and marks anything it cannot confirm **Unverified:**.

**Change the model.** `opus` follows Claude Code's current default Opus, so new versions need no edit here; keep Claude
Code updated to get them. To change it, edit the `model:` line in each agent file's frontmatter to `inherit` (uses the
model of your session) or to a full model ID (stays on that version until you change it).

**Edit the rules.** The six rules sit between `<!-- dune-rules:start -->` and `<!-- dune-rules:end -->` in
`skills/dune-docs/SKILL.md` and in all four agent files. Copy any edit to the block into all five files so they stay
identical.

## What you get

Output is left in the working tree, uncommitted. Review it with `git diff` and commit what you want. The run ends
with a report: files changed, **Unverified** items, replaced wording, docs over their line budget, anything not
fixed, and the baseline it used.

Up to two files appear in your repo under `docs/`:

- `docs/docs-ledger.md`: one row per docs pass, with the commit it covered through, plus the date of the last full
  pass and the open **Unverified** items. It exists so the next session pass starts from the last covered commit
  even if later commits touched only docs. Commit it with your docs. Format: [skills/dune-docs/reference/ledger.md](skills/dune-docs/reference/ledger.md).
- `docs/docs-history.md`: created the first time the skill replaces wrong wording. It holds the old text, the date and
  the reason, so the docs themselves stay clean. Format: [skills/dune-docs/reference/history.md](skills/dune-docs/reference/history.md).

**Full pass due.** When the last full pass is over 30 days old, or 10 or more session passes have followed it, the
report ends with "Full pass due: run `/dune-docs full`".

**Opt out of the ledger.** Put this line in the project's `CLAUDE.md`:

```
dune-docs: no ledger
```

The skill then neither reads nor writes `docs/docs-ledger.md`, and finds its baseline from the last commit that
touched `README.md`, `CLAUDE.md` or `docs/`. It gives no "Full pass due" reminder. An existing ledger file is left alone.

## Uninstall

Delete the folders you copied: `dune-docs` from `~/.claude/skills/` or `.claude/skills/` (and, if you installed them,
the agent files from `~/.claude/agents/` or `.claude/agents/`). Windows: the same folders under `%USERPROFILE%\.claude\`
or `.claude\`. If you pasted the wrap-up lines into `CLAUDE.md`, remove the dune-docs lines there too. Docs the skill wrote stay in your repo; delete `docs/docs-ledger.md` and `docs/docs-history.md` too if you want them gone.

## Reference

- [skills/dune-docs/SKILL.md](skills/dune-docs/SKILL.md): the rules, modes, procedure and report format.
- [skills/dune-docs/reference/](skills/dune-docs/reference/): doc set, Mermaid templates, style and line
  budgets, ledger, history, and the rules for the generated end-user guide.
- [CHANGELOG.md](CHANGELOG.md)
