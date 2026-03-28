# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A Claude Code workflow system providing the `/sdlc` command — an autonomous expert team pipeline that takes a feature from idea to production-ready code with full documentation and expert sign-offs.

## Workflow

```
Research → Architecture → Plan → Implement → Parallel Expert Review → Documentation → Production Ready
```

Fix loop (scoped): only experts that failed re-review after each fix iteration.

## Architecture

```
/sdlc command (.claude/commands/sdlc.md)          — Haiku, parse only
    ↓
SDLC Orchestrator (.claude/agents/sdlc-orchestrator.md)  — Opus, coordination
    ↓ Agent tool (isolated 200K context per phase)
Expert agents and skills (see table below)
    ↓
Artifacts in docs/{issue-name}/
```

## Expert Team

| Agent/Skill | File | Model | Phase | Output |
|-------------|------|-------|-------|--------|
| sdlc-code-research | `.claude/skills/sdlc-code-research.md` | sonnet | Research | `RESEARCH.md` |
| sdlc-architect | `.claude/agents/sdlc-architect.md` | opus | Architecture | `ADR.md` |
| sdlc-solution-planning | `.claude/skills/sdlc-solution-planning.md` | opus | Planning | `PLAN.md` |
| sdlc-code-implementation | `.claude/skills/sdlc-code-implementation.md` | sonnet | Implementation | `IMPLEMENTATION.md` + code |
| sdlc-security-reviewer | `.claude/agents/sdlc-security-reviewer.md` | opus | Review (parallel) | `SECURITY.md` |
| sdlc-qa-reviewer | `.claude/agents/sdlc-qa-reviewer.md` | sonnet | Review (parallel) | `QA.md` |
| sdlc-sre-reviewer | `.claude/agents/sdlc-sre-reviewer.md` | sonnet | Review (parallel) | `SRE.md` |
| sdlc-review-fix | `.claude/skills/sdlc-review-fix.md` | sonnet | Fix loop | Fixed code |
| sdlc-tech-writer | `.claude/agents/sdlc-tech-writer.md` | sonnet | Documentation | CHANGELOG, README, API docs |

The orchestrator aggregates expert verdicts into `REVIEW.md` and assembles `PRODUCTION_READINESS.md`.

## Artifacts (per issue in `docs/{issue-name}/`)

| File | Owner | Purpose |
|------|-------|---------|
| `STATE.json` | Orchestrator | Machine state for `--resume` |
| `STATUS.md` | Phase skills/agents | Human progress |
| `RESEARCH.md` | code-research | Codebase context |
| `ADR.md` | architect | Design decisions + planner constraints |
| `PLAN.md` | solution-planning | Scope, phases, validation cmds, criteria |
| `IMPLEMENTATION.md` | code-implementation | What was built + actual command output |
| `SECURITY.md` | security-reviewer | OWASP, deps, secrets verdict |
| `QA.md` | qa-reviewer | Test coverage verdict |
| `SRE.md` | sre-reviewer | Operational readiness + optional runbook |
| `REVIEW.md` | Orchestrator | Aggregated expert verdict |
| `PRODUCTION_READINESS.md` | Orchestrator | Final gate — all sign-offs + docs |

## Key Design Principles

- **Agent tool for every phase** — orchestrator never runs skill logic inline; each phase is a fresh 200K context
- **Parallel expert review** — Security, QA, SRE spawn simultaneously in one orchestrator response
- **Scoped fix loop** — `failing_experts` in STATE.json tracks who failed; only they re-review after fixes
- **Single artifact owner** — each file is written by exactly one agent (DRY)
- **YAGNI gates** — ADR only if non-obvious decision; runbook only if new operational surface; README only if user-facing change
- **Verified validation** — implementation must show actual command output, not claims
- **STATE.json is the source of truth** — `--resume` reads it, not STATUS.md

## Production Readiness Gate

A feature is not complete until:
1. All three expert reviewers APPROVED (Security, QA, SRE)
2. CHANGELOG.md updated
3. README.md updated if needed
4. `PRODUCTION_READINESS.md` written with all sign-offs checked
5. Retrospective appended to `.claude/sdlc/RETROSPECTIVES.md`

## Modifying the Workflow

- Phase behavior → edit the skill in `.claude/skills/` or agent in `.claude/agents/`
- Orchestration, phase order, fix loop → `.claude/agents/sdlc-orchestrator.md`
- Expert reviewer criteria → edit the relevant `sdlc-security-reviewer.md`, `sdlc-qa-reviewer.md`, or `sdlc-sre-reviewer.md`
- Artifact formats → `.claude/sdlc/templates/ARTIFACT_TEMPLATES.md`
- STATE.json schema → `.claude/sdlc/schemas/STATE.json.schema`
- `--resume` logic depends on `current_phase` + `failing_experts` in STATE.json — keep schema stable

## Supporting Files

- `.claude/sdlc/ARCHITECTURE.md` — model strategy, subagent isolation, DRY/KISS/YAGNI application
- `.claude/sdlc/STATE_MANAGEMENT.md` — STATE.json spec, information flow between phases, resume logic
- `.claude/sdlc/TROUBLESHOOTING.md` — common issues with correct flag syntax and artifact names
- `.claude/sdlc/RETROSPECTIVES.md` — append-only log of completed workflow runs
- `.claude/sdlc/templates/ARTIFACT_TEMPLATES.md` — all artifact format templates
- `.claude/sdlc/examples/` — example RESEARCH.md and PLAN.md outputs
