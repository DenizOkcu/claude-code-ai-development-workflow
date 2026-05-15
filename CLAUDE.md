# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What This Repo Is

A Claude Code workflow system providing the `/sdlc` command — a Builder-Checker pipeline that takes a feature from idea to production-ready code with independent review in a single autonomous run.

## Architecture

```
/sdlc <issue> "description"       ← Haiku, parse + validate
    ↓  Agent tool
Orchestrator (sonnet)              ← Lightweight coordination, ~100 lines
    ↓  Agent tool
Builder (opus)                     ← Research → Design → Implement → Test → Document
    ↓  Agent tool                  (continuous context, progressive fixes)
Checker (opus)                     ← Independent security + quality + ops review
    ↓                              (fresh context, read-only)
If BLOCKED → Builder fixes → Checker re-reviews (max 2 loops)
    ↓
Ship: stage files, suggest commit
```

## Agent Team

| Agent | File | Model | Role | Output |
|-------|------|-------|------|--------|
| orchestrator | `.claude/agents/sdlc-orchestrator.md` | Sonnet 4.6 | Coordinate Build → Check → Ship | STATE.json, retrospective |
| builder | `.claude/agents/sdlc-builder.md` | Opus 4.6 | Research, design, implement, test, document | IMPLEMENTATION.md, code, CHANGELOG |
| checker | `.claude/agents/sdlc-checker.md` | Opus 4.6 | Independent security + quality + ops review | REVIEW.md |

## Artifacts (per issue in `docs/{issue-name}/`)

| File | Owner | Purpose |
|------|-------|---------|
| `STATE.json` | Orchestrator | Phase tracking for `--resume` (4 fields) |
| `IMPLEMENTATION.md` | Builder | What was built, changes, actual test output |
| `REVIEW.md` | Checker | Independent review verdict and findings |

Plus root-level updates: `CHANGELOG.md`, `README.md` (if user-facing).

## Key Design Principles

- **Builder carries context** — one agent researches, designs, implements, tests, and documents in a continuous session
- **Checker is independent** — fresh context, didn't write the code, read-only review
- **Progressive fixes** — Builder fixes issues as they're found during implementation, not in a separate review phase
- **Minimal artifacts** — 3 files per issue instead of 14
- **Evidence required** — actual command output in IMPLEMENTATION.md, not claims
- **Fix loop is narrow** — max 2 iterations, Builder only fixes what Checker flagged
- **No worktrees** — all work in the main working directory

## Modifying the Workflow

- **Build behavior** → `.claude/agents/sdlc-builder.md`
- **Check criteria** → `.claude/agents/sdlc-checker.md`
- **Orchestration, fix loop, shipping** → `.claude/agents/sdlc-orchestrator.md`
- **Permissions** → `.claude/settings.json`
- **Architecture docs** → `.claude/sdlc/ARCHITECTURE.md`
- **Retrospectives** → `docs/RETROSPECTIVES.md`

## Supporting Files

- `.claude/sdlc/ARCHITECTURE.md` — visual architecture, model strategy, design rationale
- `docs/RETROSPECTIVES.md` — structured append-only log of completed runs
