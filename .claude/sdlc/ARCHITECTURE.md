# Architecture Overview

Builder-Checker pattern: a streamlined agentic SDLC that goes from idea to PR in 2-3 agent spawns.

## Why This Architecture

The previous workflow used 10+ agent spawns and 14 artifacts per issue, modeling enterprise org-chart roles (Architect, Security Engineer, QA Engineer, SRE, Tech Writer) as separate agents. This wasted ~40% of tokens on context re-reading between phases and produced artifacts nobody read.

The Builder-Checker pattern recognizes that a single Opus agent with continuous context can research, design, implement, and self-review progressively — catching issues during implementation rather than in a batch review phase. The Checker provides the essential independent second opinion.

## Visual Architecture

```
┌──────────────────────────────────────────────────┐
│                    USER INTERFACE                 │
│                  /sdlc command                    │
│           Model: claude-haiku-4-5-20251001        │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│                  ORCHESTRATOR                     │
│            sdlc-orchestrator agent                │
│            Model: claude-sonnet-4-6               │
│  • Pre-flight checks, branch creation             │
│  • Spawns Builder → Checker → Ship                │
│  • Fix loop coordination (max 2)                  │
└───────┬──────────────────────────┬───────────────┘
        │                          │
   Agent tool                 Agent tool
        │                          │
┌───────▼──────────┐    ┌─────────▼──────────┐
│     BUILDER      │    │      CHECKER        │
│  claude-opus-4-6 │    │  claude-opus-4-6    │
│                  │    │                     │
│ • Research       │    │ • Read git diff     │
│ • Design         │    │ • Security (OWASP)  │
│ • Implement      │    │ • Quality (tests)   │
│ • Test           │    │ • Operations        │
│ • Fix issues     │    │ • Read-only review  │
│ • Document       │    │                     │
│                  │    │ Output: REVIEW.md   │
│ Output:          │    └─────────────────────┘
│  IMPLEMENTATION  │
│  CHANGELOG       │
│  README          │
└──────────────────┘
```

## Model Strategy

| Component | Model | Rationale |
|-----------|-------|-----------|
| `/sdlc` command | Haiku | Pure parsing — no reasoning |
| Orchestrator | Sonnet | Coordination, not reasoning — reads files, spawns agents |
| Builder | Opus | Writes production code — needs strongest reasoning |
| Checker | Opus | Independent review — needs strongest reasoning |

## Key Differences from Previous Architecture

| Dimension | Previous | Builder-Checker |
|-----------|----------|-----------------|
| Agent spawns | 10-11 | 2-3 |
| Artifacts | 14 per issue | 3 per issue |
| Phases | 8 sequential | Build → Check → Ship |
| Context re-reads | ~40% token waste | Near zero (Builder carries context) |
| Cost per feature | $2.70-$5+ | ~$1.50 |
| Review model | 3 separate agents, same model | 1 independent agent |
| Fix approach | Batch: implement all, then review all | Progressive: fix during implementation |

## Design Principles

1. **Continuous context over isolated phases** — Builder carries full context from research through implementation
2. **Progressive over batch** — issues found during implementation are fixed immediately
3. **Independent review** — Checker has fresh context and didn't write the code
4. **Evidence required** — actual command output, not claims
5. **Minimal artifacts** — only what's needed for review and the PR
6. **No worktrees** — all work in main working directory
7. **Ship don't commit** — stage files, suggest commit, user commits
