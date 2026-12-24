# CLAUDE.md snippets

Lines a user can paste into a project's `CLAUDE.md` to control the dune-docs skill.

## Run the skill at wrap-up

```
When I say a session is done or I am wrapping up, run the dune-docs skill (/dune-docs) before you finish.
Leave the doc changes uncommitted so I can review them with git diff.
```

Claude then updates the docs at the end of a session without being asked for docs. The skill already offers itself when you
say you are done; these lines make it a standing instruction for the project.

## Turn the docs ledger off

```
dune-docs: no ledger
```

With this line the skill neither reads nor writes `docs/docs-ledger.md`, and finds its baseline from the last
commit that touched `README.md`, `CLAUDE.md` or `docs/`.
