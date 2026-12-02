# Orchestrator

**Created by Aamrrish G.R.**

A portable skill for running a lead agent that plans, delegates work to subagents or fresh sessions, and gates results on pasted evidence. It works in Claude Code, Codex, Cursor, Gemini CLI, OpenCode, and any tool that can start another agent and read files.

Seven orchestration patterns form the core: builder + verifier, parallel lanes, best-of-N, council of models, reviewer team, verbatim instruction pass-through, and a combined loop. Supporting rules (a worker cap and budget, a file-ownership map, self-contained briefs, deterministic reports, a lead that never implements, and a human plan gate) make them safe to run.

The lead never implements product work. It writes a plan, waits for you to approve it, gives each worker a self-contained brief, and accepts a step only when command output is pasted.

## Quick start

1. Install the skill in your tool (below), or clone/copy this folder. On Windows a typical path is `C:\Users\aamrr\orchestrator`.
2. In a project, ask the agent to orchestrate a multi-part task and to follow this skill.
3. Answer the up-front decisions (stack, scope, anything irreversible). Read `.orchestrator/plan.md` and the ownership map. Approve the plan, or say "no gate" for a small low-risk run. Without approval, no workers start.
4. Workers run from their briefs (3–5 at a time). The lead relays handoffs through files and re-runs the checks itself.
5. When the run ends, from the project root (adjust the skill path if you installed it elsewhere):

```bash
python C:\Users\aamrr\orchestrator\scripts\report.py --test "npm test" --test "npm run lint" --out .orchestrator/final-report
```

On macOS or Linux, use your install path instead of `C:\Users\aamrr\orchestrator`. The script writes `.json` and `.md` from `git diff --stat`, the changed-file list, and each command's exit code. The lead adds a short summary below that block and labels every claim **VERIFIED** or **UNVERIFIED**.

## Install

Copy this whole folder (it must contain `SKILL.md`) into the location your tool reads. Paths below were checked against official docs in December 2026. Any path I could not confirm is marked **UNVERIFIED**.

Windows equivalents use your user folder, for example `C:\Users\aamrr\.claude\skills\orchestrator`. You can also leave the files at `C:\Users\aamrr\orchestrator` and point the tool at that folder (symlink, `gemini skills install`, or a line in `AGENTS.md`).

### Claude Code

- Personal (all local projects): `~/.claude/skills/orchestrator/SKILL.md`
- Project (commit with the repo): `.claude/skills/orchestrator/SKILL.md`

Docs: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills). Invoke with `/orchestrator`, or let Claude pick it from the description.

### Codex

- User: `~/.agents/skills/orchestrator/SKILL.md`
- Project (from the working directory up to the repo root): `.agents/skills/orchestrator/SKILL.md`

Optionally add a one-line pointer in the project `AGENTS.md`, or in `~/.codex/AGENTS.md` for all repos (Codex reads `AGENTS.md` before it starts work). Docs: [Where Codex loads local skills](https://developers.openai.com/codex/skills) and [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md). Invoke with `$orchestrator` or `/skills`. Codex does **not** load skills from `~/.codex/skills` (that path is not in the current docs).

### Cursor

- Project: `.cursor/skills/orchestrator/SKILL.md` and/or `.agents/skills/orchestrator/SKILL.md`
- User: `~/.cursor/skills/orchestrator/SKILL.md` and/or `~/.agents/skills/orchestrator/SKILL.md`

`~/.agents/skills/` is the path both Cursor surfaces were documented as reading. You can also add a pointer in `AGENTS.md`. Older always-on instructions can live in `.cursor/rules` (`.mdc` files in the Agents Window); prefer a skill for this workflow. Docs: [cursor.com/docs/context/skills](https://cursor.com/docs/context/skills).

A Terminal-UI path of `~/.grok/skills/` appeared on the same page in this environment and may be product-specific. Treat it as **UNVERIFIED** for a standard Cursor install.

### Gemini CLI

- User: `~/.gemini/skills/orchestrator/` or the alias `~/.agents/skills/orchestrator/`
- Workspace: `.gemini/skills/orchestrator/` or `.agents/skills/orchestrator/`

In the same tier, `.agents/skills/` takes precedence. You can also install from a folder with `gemini skills install C:\Users\aamrr\orchestrator` (add `--consent` if you want to skip the prompt), or point at this skill from `GEMINI.md` (user: `~/.gemini/GEMINI.md`; project: `GEMINI.md`) with `@` imports. Docs: [Skills](https://geminicli.com/docs/cli/skills/) and [GEMINI.md](https://geminicli.com/docs/cli/gemini-md/).

### OpenCode

- Project: `.opencode/skills/orchestrator/SKILL.md`
- Also loaded for compatibility: project `.claude/skills` and `.agents/skills`, and user `~/.claude/skills` and `~/.agents/skills`
- Lower-precedence global: `~/.config/opencode/skills/orchestrator/`

Docs: [opencode.ai/docs/skills](https://opencode.ai/docs/skills/).

### Generic (any other tool)

Paste `SKILL.md` into the system prompt, or add this line to `AGENTS.md` (this repo already has it):

```
For multi-agent or subagent work, read and follow SKILL.md in this folder (the orchestrator skill).
```

Point the path at your copy, for example `C:\Users\aamrr\orchestrator\SKILL.md`.

## What this adds

These go beyond the source material and turn it into one complete, portable package:

- A text flowchart for choosing a pattern (single thread, then P1–P7).
- Explicit done-when conditions and an output path in every brief.
- Verification gates that require pasted command or test output; the lead re-runs the key check.
- A 2-strike retry rule, then escalate or change approach (no third attempt with the same brief).
- A written cost and context budget (worker cap, rounds, time, stop rule).
- Tool-agnostic wording, with native subagents or teams only in optional notes.
- File-based handoffs that work when there is no peer messaging.
- **VERIFIED** / **UNVERIFIED** labels on every claim.
- `scripts/report.py`, a deterministic report from git and test commands (standard library only; works on Windows).
- Safe-by-default rules (no destructive actions by workers; prefer a worktree or sandbox).

## How it was made

Created by **Aamrrish G.R**. This skill was developed over multiple working sessions, drawing on multiple public resources on agent orchestration. Those were compared against each other, and only the points that held up were kept.

## License

MIT License. Copyright (c) 2026 Aamrrish G.R. See [LICENSE](LICENSE).
