# Brief: <worker-id> - <role: builder | verifier | reviewer(<concern>) | proposer | judge | researcher>

Workers start with no context other than this brief. Put the Goal first, then the user's words verbatim.

## Goal
<One or two sentences: the outcome, why it matters, and why teammates exist. This must make sense on its own.>

## User request (verbatim)
> <Paste the user's words, unedited. Add attached specs or transcripts below.>

## Context
- Repo / stack: <...>
- Decisions already made (from .orchestrator/decisions.md): <...>
- Read first: <paths>
- Your interpretation of the request (kept separate from the quote): <...>

## Owned files (you may edit ONLY these)
- <path or glob>
Everything else is read-only. Out-of-scope work goes in your report as a follow-up.

## Do not
- <forbidden actions, e.g. no deploys, no deleting data, no new dependencies without a handoff>

## Done when (each item checkable)
- [ ] <condition> - proved by: <command or observable result>
- [ ] <condition> - proved by: <...>

## Verification (paste the output in your report)
- `<command 1>`
- `<command 2>`

## Output
Write your report to `.orchestrator/reports/<worker-id>.md` using `templates/report.md`.
Artifacts: <paths>

## Handoff
- Needs from: <worker-id, via .orchestrator/handoffs/<from>-to-<to>.md>
- Hands off to: <worker-id>, with: <what>

## Budget
Max <N> steps / <T> minutes / <K> attempts. If exceeded, stop and report what is VERIFIED.
