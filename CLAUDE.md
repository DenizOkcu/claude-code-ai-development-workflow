# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What This Repo Is

A Claude Code workflow system providing the `/sdlc` command — an autonomous expert team pipeline that takes a feature from idea to production-ready code with full documentation and expert sign-offs.

## Workflow

```
Pre-flight → Research → Architecture → Plan → [Human Review] → Implement → Parallel Expert Review → Documentation → Production Ready
                                                                                    ↓
                                                                    Scoped Fix Loop (max 3 iterations)
                                                                    (only failing experts re-review)
```

## Architecture

```
/sdlc command (.claude/commands/sdlc.md)               — Haiku, parse + validate input only
    ↓  Agent tool
SDLC Orchestrator (.claude/agents/sdlc-orchestrator.md) — Opus, coordination + state management
    ↓  Agent tool (isolated 200K context per phase)
Expert agents and skills (see table below)
    ↓
Artifacts in docs/{issue-name}/
```

## Expert Team

| Agent/Skill | File | Model | Phase | Output |
|-------------|------|-------|-------|--------|
| sdlc-code-research | `.claude/skills/sdlc-code-research.md` | Sonnet 4.6 | Research | `RESEARCH.md` |
| sdlc-architect | `.claude/agents/sdlc-architect.md` | Opus 4.6 | Architecture | `ADR.md` |
| sdlc-solution-planning | `.claude/skills/sdlc-solution-planning.md` | Opus 4.6 | Planning | `PLAN.md` |
| sdlc-code-implementation | `.claude/skills/sdlc-code-implementation.md` | Sonnet 4.6 | Implementation | `IMPLEMENTATION.md` + code |
| sdlc-security-reviewer | `.claude/agents/sdlc-security-reviewer.md` | Opus 4.6 | Review (parallel) | `SECURITY.md` |
| sdlc-qa-reviewer | `.claude/agents/sdlc-qa-reviewer.md` | Sonnet 4.6 | Review (parallel) | `QA.md` |
| sdlc-sre-reviewer | `.claude/agents/sdlc-sre-reviewer.md` | Sonnet 4.6 | Review (parallel) | `SRE.md` |
| sdlc-review-fix | `.claude/skills/sdlc-review-fix.md` | Sonnet 4.6 | Fix loop | Fixed code |
| sdlc-tech-writer | `.claude/agents/sdlc-tech-writer.md` | Sonnet 4.6 | Documentation | CHANGELOG, README, API docs |

The orchestrator aggregates expert verdicts into `REVIEW.md` and assembles `PRODUCTION_READINESS.md`.

**Note:** `.claude/skills/sdlc-code-review.md` is an orphaned legacy file — not referenced by the orchestrator. It should be deleted.

## Artifacts (per issue in `docs/{issue-name}/`)

| File | Owner | Purpose |
|------|-------|---------|
| `STATE.json` | Orchestrator | Machine state for `--resume` — source of truth |
| `STATUS.md` | Phase skills/agents | Human-readable progress — never parsed by orchestrator |
| `RESEARCH.md` | code-research | Files to touch, patterns, risk level |
| `ADR.md` | architect | Design decisions + constraints for planner |
| `PLAN.md` | solution-planning | Scope, phases, validation commands, acceptance criteria |
| `IMPLEMENTATION.md` | code-implementation | What was built + actual command output (updated by fix loop) |
| `SECURITY.md` | security-reviewer | OWASP, dependency audit, secrets verdict |
| `QA.md` | qa-reviewer | Test coverage verdict |
| `SRE.md` | sre-reviewer | Operational readiness + optional runbook |
| `REVIEW.md` | Orchestrator | Aggregated expert verdict |
| `PRODUCTION_READINESS.md` | Orchestrator | Final gate — all sign-offs + deploy checklist |

## Key Design Principles

- **Agent tool for every phase** — orchestrator never runs skill logic inline; each phase is a fresh 200K context
- **Parallel expert review** — Security, QA, SRE spawn simultaneously in one orchestrator response
- **Scoped fix loop** — `failing_experts` in STATE.json tracks who failed; only they re-review after fixes
- **Human checkpoint** — after Planning, orchestrator presents the plan summary and waits for confirmation before spawning Implementation
- **High-risk approval** — if research returns `risk_level: "High"`, orchestrator pauses for user confirmation
- **Single artifact owner** — each file is written by exactly one agent (DRY)
- **YAGNI gates** — ADR only if non-obvious decision; runbook only if new operational surface; README only if user-facing change
- **Verified validation** — implementation must show actual command output, not claims
- **STATE.json is the source of truth** — `--resume` reads it, not STATUS.md
- **No worktrees** — all work in the main working directory; `isolation: "worktree"` is never used

## Pre-Flight Checks

The orchestrator runs these checks before creating any files:
1. **Existing STATE.json** — if present and not `--resume`, warns and stops
2. **Uncommitted changes** — warns but continues (they'll appear in reviewer diffs)
3. **Description length** — must be ≥ 10 characters

## Production Readiness Gate

A feature is not complete until:
1. All three expert reviewers APPROVED (Security, QA, SRE)
2. CHANGELOG.md updated
3. README.md updated if needed
4. `PRODUCTION_READINESS.md` written with all sign-offs and deploy checklist
5. Retrospective appended to `.claude/sdlc/RETROSPECTIVES.md`

## Modifying the Workflow

- **Phase behavior** → edit the skill in `.claude/skills/` or agent in `.claude/agents/`
- **Orchestration, phase order, fix loop** → `.claude/agents/sdlc-orchestrator.md`
- **Expert reviewer criteria** → edit `sdlc-security-reviewer.md`, `sdlc-qa-reviewer.md`, or `sdlc-sre-reviewer.md`
- **Artifact formats** → `.claude/sdlc/templates/ARTIFACT_TEMPLATES.md`
- **STATE.json schema** → `.claude/sdlc/schemas/STATE.json.schema`
- **Permissions** → `.claude/settings.json` (uses scoped Bash patterns — do not add `"Bash"` globally)
- `--resume` logic depends on `current_phase` + `failing_experts` in STATE.json — keep schema stable

## Supporting Files

- `.claude/sdlc/ARCHITECTURE.md` — visual architecture, model strategy, subagent isolation, DRY/KISS/YAGNI
- `.claude/sdlc/STATE_MANAGEMENT.md` — STATE.json spec, information flow between phases, resume logic
- `.claude/sdlc/COMMAND_USAGE.md` — full command syntax and argument reference
- `.claude/sdlc/TROUBLESHOOTING.md` — common issues with correct flag syntax and artifact names
- `.claude/sdlc/RETROSPECTIVES.md` — append-only log of completed workflow runs
- `.claude/sdlc/templates/ARTIFACT_TEMPLATES.md` — all artifact format templates
- `.claude/sdlc/examples/` — example RESEARCH.md and PLAN.md outputs
- `.claude/sdlc/AGENTIC_WORKFLOW_BEST_PRACTICES.md` — expert review, 2026 design patterns, implementation guidance for agents
