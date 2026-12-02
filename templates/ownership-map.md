# Ownership map

Rule: every path that may change has exactly one owner. Unlisted paths are read-only to all workers.
Shared files have one owner; others request changes through `.orchestrator/handoffs/`.

| Path / glob | Owner (worker id or lead) | Notes |
|---|---|---|
| web/** | w-frontend | UI code |
| api/** | w-backend | server code |
| docs/** | w-docs | documentation |
| package.json, lockfiles | lead | change only on request via handoff |
| .orchestrator/** | lead | orchestration files |

## Overlap check (fill in before spawning)
- [ ] No path or glob appears under two owners
- [ ] Shared files have a single owner
- [ ] Integration check defined: `<command>`

## Post-run check
Run `git diff --name-only` and compare. Files outside the owner's scope: <none | list and action>.
