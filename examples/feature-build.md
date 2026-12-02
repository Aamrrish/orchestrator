# Worked example: add "saved searches" to a small web app

Illustrative run (not a transcript of a real session). It shows the plan gate, ownership map, briefs, a failed gate, the 2-strike rule, and the final report.

## 0. The request (verbatim)
> "Add saved searches. A logged-in user can save the current search with a name, see their saved searches on a page, and delete them. Keep it simple. Don't touch billing."

## 1. Assess (section 1 and flowchart)
Parts split cleanly: `api/` (endpoints and DB), `web/` (UI), `docs/`. Tests exist (`npm test`). Pattern: **P2 lanes**, each lane checked by **P1 verifier**, then **P5 reviewer team** (security and edge cases). Not a council: the design is simple. Not best-of-N: only one correct shape.

## 2. Decisions asked of the human (one batch)
1. Store saved searches in the existing Postgres, table `saved_searches`? 2. Limit per user (proposed: 50)? 3. Is a rename feature in scope (proposed: no)?
Human answers: yes, 50, no. Written to `.orchestrator/decisions.md`.

## 3. Plan (`.orchestrator/plan.md`) - shown to the human
Pattern: P2 + P1 + P5. Workers: `w-api`, `w-web`, `w-docs` (builders), `v-1` (verifier), `r-sec`, `r-edge` (reviewers). Max 5 live at once, max 2 fix rounds, 90-minute limit, stop rule: any gate failing twice.
Done-when: user can save, list and delete a search via the UI; `npm test` and `npm run lint` pass; no changes outside the map.
**Human replies "approved."** Only now do workers start.

## 4. Ownership map (`.orchestrator/ownership.md`)
| Path | Owner |
|---|---|
| api/** | w-api |
| web/** | w-web |
| docs/** | w-docs |
| db/migrations/** | w-api |
| package.json, lockfile | lead (via handoff) |
Overlap check: no path under two owners. Integration command: `npm test`.

## 5. Briefs (abridged `w-web`)
- Goal: UI for saving, listing and deleting searches; `w-api` provides the endpoints.
- User request (verbatim): the quote from step 0, plus decisions.md.
- Owned files: `web/**`. Do not: touch billing, add dependencies.
- Done when: page `/saved` lists items from `GET /api/saved-searches`; Save button calls `POST`; Delete calls `DELETE /api/saved-searches/:id` - proved by `npm test -- web` output pasted in the report.
- Output: `.orchestrator/reports/w-web.md`. Handoff: wait for `.orchestrator/handoffs/w-api-to-w-web.md` (endpoint contract).

## 6. File handoff (core; no peer messaging)
The lead relays through files; peer messaging is not used. `w-api` writes `handoffs/w-api-to-w-web.md` with the three endpoints and JSON shapes. The lead adds "read this file first" to `w-web`'s brief and starts it. (`w-web` could stub against the contract; the lead chose to wait because the shapes were not final.)

## 7. Gates
- Lead re-runs `npm test`: **1 failure** in `api` (`DELETE` returns 200 for a non-owner). `w-api` had claimed all tests passed with no pasted output, so the claim was UNVERIFIED.
- **Strike 1:** lead re-briefs `w-api` with the failing command and output. `w-api` fixes it; `npm test` passes.
- Ownership gate: `git diff --name-only` shows `package-lock.json` changed by `w-web`. A violation: reverted, and a handoff to the lead requested instead.
- Verifier `v-1` (fresh, read-only, given the verbatim request, not the builders' summaries) runs the app flow and reports "save works; deleting someone else's item returns 200" is fixed; a missing "limit 50" check is found.
- **Strike 1** on the limit check, `w-api` adds it with a test. Verifier re-checks: pass.

## 8. Reviewer team (P5)
`r-sec` (injection, auth) and `r-edge` (empty names, duplicate names, 51st save). `r-edge` finds duplicate names are allowed; the human said nothing, so this goes to the report as a **decision needed**, not a silent change. Fix round 1 for an XSS in the name display; fresh reviewers approve. Rounds used: 1 of 2.

## 9. Final report
`python scripts/report.py --test "npm test" --test "npm run lint" --out .orchestrator/final-report` produces the evidence block (see `examples/sample-report.md` for the format). The lead adds, below it: what changed (7 files), what passed (both commands, exit code 0, VERIFIED), what the workers claimed but could not evidence (UNVERIFIED: "works in Safari"), untested cases, and decisions needed (duplicate names). The human has the final say.
