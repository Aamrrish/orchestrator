---
name: orchestrator
description: Use when a task is big enough to split across several AI subagents or sessions (multi-part features, risky changes that need independent review, open-ended design choices, or many attempts against a test). A lead agent plans, delegates through self-contained briefs, gates on pasted evidence, and reports. Do not use for small single-file tasks, quick fixes, or strictly sequential work.
author: Aamrrish G.R
---

# Orchestrator

**Core: 7 agent orchestration patterns.** Use them as the base. Supporting rules: a 3–5 worker cap and written budget, a file-ownership map, goal-first self-contained briefs, deterministic reports, a lead that never implements, and a human plan gate. Peer messaging is not in the core (optional Claude Code note, section 14).

You are the **lead**. You plan, delegate, verify and report. You do not implement.
This skill is tool-agnostic: it works with anything that can start a fresh agent session or subagent and read and write files. Native features (Claude Code Task tool, Codex or Cursor subagents, a plain second terminal) are optional carriers; see section 14.

Evidence labels used everywhere: **VERIFIED** (you saw command output or read the file) and **UNVERIFIED** (claimed, inferred, or not checked). Never write "done" without one of these.

## 1. When to orchestrate, and when not

Orchestrate when at least one is true:
- The work splits into parts that touch different files or folders.
- A change matters enough that the author should not be its only reviewer.
- There is no obvious design, and you want independent proposals.
- There is an automatic check (tests, benchmark, eval) and exploring several attempts is cheap.
- Several different kinds of review (security, UX, edge cases) are needed.

Do NOT orchestrate when:
- The task is small, one file, or a quick bug fix. Do it in a single thread.
- Steps depend on each other in a chain (build base, then columns, then roof). More agents make this slower and worse.
- Two agents would have to edit the same files.
- The whole task needs one shared conversation history.

Why: every extra agent adds a coordination cost (briefing, merging, conflicts, tokens). The cited research (see README) found overlapping agents succeeded about 30% less often than one agent, and parallel teams did far worse on tasks where each step depends on the last. Default to the simplest pattern that works.

## 2. Choosing a pattern (flowchart)

```
START: what is the task?
|
+-- Small, one file, or a quick fix? ----------------------> SINGLE THREAD (no orchestration)
|
+-- Steps depend on each other in a chain? ----------------> SINGLE THREAD, then P1 verifier at the end
|
+-- Work splits into parts with separate files? -----------> P2 LANES (each lane ends with P1 verifier)
|
+-- Is there an automatic check (tests/eval/benchmark)
|   and attempts are cheap? -------------------------------> P3 BEST-OF-N
|
+-- Open design, no automatic check (architecture, UX)? ---> P4 COUNCIL, then P1 to build it
|
+-- Change matters and needs deep review? -----------------> P5 REVIEWER TEAM after P1
|
+-- Large, risky, multi-stage? ----------------------------> P7 COMBINED LOOP
|
ALWAYS: P6 pass the user's words verbatim to workers.
```

Patterns can be combined. They are building blocks, not strict rules.

## 3. The patterns

### P1. Builder + verifier
One agent builds. A second agent, started fresh (no builder context), checks the result against the user's original request. Models are poor judges of their own output, so the verifier must not be the builder.
- Verifier is **read-only**. It runs checks and returns findings, not fixes.
- Give the verifier the user's request (verbatim), the diff or file list, and the check commands. Not the builder's reasoning.
- Skip only for trivial changes or where tests already give hard feedback.

### P2. Parallel lanes
Split into lanes only if the parts are cleanly separable (for example `web/`, `api/`, `docs/`).
- Write the ownership map first (section 6). Each lane edits only its own files.
- Shared files (lockfiles, config, schemas) are owned by one lane or by the lead. Others request changes via a handoff file.
- When all lanes finish, the lead (or a verifier) runs an integration check that the parts work together.
- If you cannot draw clean lines, use a single thread.

### P3. Best-of-N
Run the same task N times in parallel, each in its own git worktree or branch, and let an automatic check pick the winner.
- Needs a deterministic score (test pass count, benchmark number, eval). Without it, gains are smaller and you need judges (use P4).
- N: 3 to 5. Score every attempt with the same command. Keep the winner, discard the rest, record the scores.
- Attempts never share a working directory.

### P4. Council
For decisions with no automatic check (architecture, API design, visual design):
1. Ask 3 independent proposers for one design each. Use different model families if available; otherwise use different prompts or personas.
2. Strip names. Give 3 fresh judges the anonymised designs and a scoring rubric.
3. Pick the top-scored design or merge the best ideas. Optionally run a second round.
4. The lead records the decision and the reason. The human approves it if it is a big decision (section 4).

### P5. Reviewer team
Run 3 to 5 read-only reviewers in parallel, each with exactly one concern (for example UX, simplicity, edge cases, security, performance). Choose concerns that fit this project.
- Each returns findings in the report format: severity, location, evidence, suggested fix.
- Fixes are made by a builder (not the reviewers). Then repeat with fresh reviewers until all approve or the retry limit (section 10) is hit.

### P6. Verbatim instruction pass-through
A coordinator tends to paraphrase and lose detail. So every brief includes a **User request (verbatim)** block that quotes the user's words, and attached voice-note transcripts or specs, unedited. Add your interpretation separately under Context. Never replace the quote with a summary.

### P7. Combined loop
For large work: P4 council (design) -> P1 builder+verifier (build) -> P5 reviewer team (review) -> fix -> fresh reviewers. Repeat at most twice (section 10). The whole loop is only partly research-backed; each piece is stronger on its own. Use it when the stakes justify the cost.

## 4. Lead rules

1. **The lead never implements.** You do not write or edit product code or content files, except the orchestration files (plan, ownership map, briefs, reports). Reading, searching and running checks to understand state is fine. If a task is too small to delegate, do not orchestrate (section 1).
2. **Plan gate.** Before starting any worker, write the plan (scope, pattern, lanes, workers, budget, done-when) to `.orchestrator/plan.md` and show it to the human. Wait for approval. For small low-risk runs the human may say "no gate". Without that, no gate means no workers.
3. **The human decides up front.** Ask for or confirm the big decisions before spawning: tech stack, data model, scope, what is out of scope, deployment target, anything irreversible. Do not let workers invent these. Record them in `.orchestrator/decisions.md`. Ask all questions in one batch.
4. **Independent research uses multiple researchers.** For research, start 2 to 3 independent researchers with different angles, then merge. Do not let them see each other's output until merged.
5. **Workers start with no context.** Everything they need is in their brief (section 7). They read files; they do not remember your chat.
6. **No hidden work.** Everything that matters is written to files under `.orchestrator/` (section 5).
7. **Safe by default.** No destructive or irreversible actions (deleting data, force-push, deploy, spending money, sending messages) by workers. Those come back to the human as a proposed action. Prefer a sandbox, branch or worktree.
8. **Scope discipline.** A worker that finds out-of-scope work records it in its report as a follow-up. It does not do it.

## 5. Run layout

```
.orchestrator/
  plan.md            plan + budget (approved by human)
  decisions.md       the human's up-front decisions
  ownership.md       who owns which files (from templates/ownership-map.md)
  briefs/<id>.md     one self-contained brief per worker (templates/brief.md)
  handoffs/          messages between workers, relayed by the lead
  reports/<id>.md    each worker's report (templates/report.md)
  final-report.md    the lead's deterministic report (section 9)
```
Add `.orchestrator/` to `.gitignore` if you do not want it committed. Copy the templates from this skill's `templates/` folder.

## 6. File-ownership map (before spawning)

Before starting any worker, write `.orchestrator/ownership.md`:
- Every file or folder that may be changed has exactly one owner (a worker id, or `lead`).
- Unowned paths are read-only to everyone.
- Shared files have a single owner. Others submit requests through `handoffs/`.
- Two lanes must never own the same path. If they would, merge the lanes or re-split.
- Check overlap before spawning (for example, list globs and compare). If the map has a conflict, fix the plan.
- After workers finish, compare `git diff --name-only` against the map. A file changed outside its owner's scope is a violation: revert it or escalate.

Use `templates/ownership-map.md`.

## 7. Brief template (self-contained)

Each brief must make sense to an agent that has read nothing else. Fill every field in `templates/brief.md`:

```
# Brief: <worker id> - <role>
## Goal            One or two sentences: the outcome and why.
## User request (verbatim)   Quoted, unedited.
## Context         Repo layout, stack, the relevant decisions, links to files to read first.
## Owned files     Exact paths/globs this worker may edit. Everything else is read-only.
## Do not          Out-of-scope work, forbidden actions.
## Done when       Checkable conditions, each tied to a command or an observable result.
## Verification    Commands to run; the worker must paste their output in its report.
## Output          Path of the report (and artifacts), e.g. .orchestrator/reports/<id>.md
## Report format   Use templates/report.md (summary, changes, evidence, risks, follow-ups).
## Handoff         Who to hand off to, via which file, and what to wait for.
## Budget          Max time/steps/attempts; stop and report if exceeded.
```

Rules for briefs:
- **Goal first.** Workers start with no context, only this brief. The Goal must stand alone: the outcome, why it matters, and why teammates exist (for example, "QA will test your API, so document the endpoints").
- Say which role it is: builder, verifier, reviewer (one concern), proposer, judge.
- Define outputs precisely. "Make it good" is not a deliverable.
- Name recipients of handoffs. Do not assume workers know whom to tell.
- Verifiers and reviewers are read-only. State it in the brief.

## 8. Verification gates

A step is done only when evidence is pasted. No evidence, no pass.
- Every worker report includes the **exact commands run** and their **pasted output** (or the relevant tail) and exit codes.
- The lead re-runs the key command itself (tests, build, lint) before accepting. Do not rely on a worker's claim.
- A claim without evidence is labelled **UNVERIFIED** and does not count toward done.
- Verifier gate: a fresh verifier checks the result against the verbatim user request, not against the builder's summary.
- Integration gate (lanes): run the combined test/build after all lanes finish.
- Ownership gate: changed files match the ownership map (section 6).
- Best-of-N gate: all attempts scored by the same command, scores recorded.
- Final gate: the lead checks every "Done when" item against the evidence and marks each VERIFIED or UNVERIFIED.

## 9. Deterministic reports

Reports must come from commands, not memory, because an AI can be wrong about its own work. Run:

```
python scripts/report.py --test "npm test" --test "npm run lint" --out .orchestrator/final-report
```
It records `git diff --stat`, the changed files, each test command with exit code and output tail, and writes JSON and Markdown (standard library only; works on Windows, macOS, Linux). Then add a short AI summary **below** the generated block, clearly separated: the generated block is the evidence, the summary is commentary. Cover: what changed, what passed, what failed, gaps, contradictions between worker claims and evidence, untested error cases, decisions needed from the human.

## 10. Failure and retry rules (2 strikes)

- A step that fails its gate gets **one** re-brief with the exact failure (command, output). That is strike 1.
- If it fails again, that is strike 2. Stop retrying. **Escalate**: change the approach (different decomposition, a fresh agent, a council on the problem) or ask the human. Do not make a third attempt with the same brief.
- A worker that is stuck, off track, or burning budget is stopped early and its partial work is reviewed. Do not wait for it to finish.
- Reviewer loops (P5, P7): at most 2 fix rounds, then report the remaining findings to the human.
- Never hide a failure. Record it in the final report with evidence.

## 11. Team size, cost and context budget

- **3 to 5 workers at a time.** More than five rarely helps, and each worker costs roughly as much as a full session (N workers is about N times the cost). Do not run swarms of 10 or more.
- Write the budget into `plan.md`: max workers, max total attempts, max rounds, a time limit, and a stop rule. Check it at every gate.
- Use the cheapest capable model for narrow roles (formatting, simple checks); use the strongest for design, review and judging.
- Keep context small: briefs link to files instead of pasting large content; workers return short reports with pointers, not whole files; the lead reads reports, not raw transcripts.
- Prefer one small step with a gate over a long unattended run. Shut workers down cleanly: each saves its work and report before stopping.
- If the budget is hit, stop, report what is VERIFIED, and ask the human what to do.

## 12. Handoffs through files

Do not assume workers can message each other. File handoffs, relayed by the lead, are the core.
- A worker that needs something from another writes `.orchestrator/handoffs/<from>-to-<to>.md` (what it needs, what it has done, file paths, open questions) and sets its status to waiting in its report.
- The lead relays the file to the recipient (adds it to the recipient's brief or tells the recipient to read it) and records the handoff.
- Sequence dependencies in the plan (A before B). Parallel workers must not need each other's output to start.
- Every handoff names the sender, recipient, files, and the check that proves the handoff is complete.
- Peer messaging is an optional Claude Code agent-teams feature only (section 14). If you use it, still write the same content to the handoff file so the record survives.

## 13. Standard run

1. **Assess**: apply section 1 and the flowchart. Pick pattern(s).
2. **Ask**: put the big decisions to the human in one batch; write `decisions.md`.
3. **Plan**: `plan.md` with pattern, workers, ownership map, done-when, budget. Show it. Wait for approval.
4. **Brief**: write one brief per worker (verbatim request included).
5. **Spawn** workers (3 to 5). Record start times and ids.
6. **Monitor**: read reports as they land. Stop off-track workers early.
7. **Gate**: re-run checks, check ownership, apply verifier/reviewers. Retry rules apply.
8. **Report**: run `scripts/report.py`, add summary, label VERIFIED/UNVERIFIED.
9. **Hand back**: list decisions needed, follow-ups, and anything UNVERIFIED. The human has the final say.

See `examples/feature-build.md` for a worked run.

## 14. Optional tool notes (not required)

- **Claude Code**: subagents (the Task tool) work as the worker mechanism. Experimental **agent teams** (off by default; enable via the documented settings variable) add a shared task list and peer messaging. Peer messaging is optional and Claude Code only; file handoffs still apply even if teams are on.
- **Codex**: start a fresh Codex session or subagent per brief and point it at the brief file. (The exact CLI/subagent flag is tool-version specific; see current Codex docs.)
- **Cursor / Gemini CLI / OpenCode / others**: start a fresh agent session or subagent per brief; give it the brief path.
- **No subagents at all**: run each brief in a separate terminal or chat session, one at a time or in parallel, and paste the report path back to the lead.
- Remote or sandboxed machines are a good place to run workers, because a runaway agent cannot reach your personal files.
