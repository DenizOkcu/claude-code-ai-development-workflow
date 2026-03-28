# AI Development Workflow with Claude Code

Autonomous expert team pipeline: one command takes a feature from idea to production-ready code, with architecture review, parallel security/QA/SRE sign-offs, and full documentation.

## Quick Start

```bash
/sdlc add-oauth-auth "Implement OAuth2 with Google"
```

Check progress at any point:
```bash
cat docs/add-oauth-auth/STATUS.md
cat docs/add-oauth-auth/PRODUCTION_READINESS.md
```

---

## Workflow

```
Research → Architecture → Plan → Implement → Expert Review (parallel) → Documentation → Production Ready
                                                      ↓
                                             Scoped Fix Loop (max 3)
                                           (only failing experts re-review)
```

### Phases

| Phase | What happens | Output |
|-------|-------------|--------|
| **Research** | Parallel codebase search — files to touch, patterns, risks | `RESEARCH.md` |
| **Architecture** | Design fit review, ADR if non-obvious decision made | `ADR.md` |
| **Planning** | Scope, phases, per-phase validation commands, acceptance criteria | `PLAN.md` |
| **Implementation** | All plan phases built with actual test output captured | `IMPLEMENTATION.md` + code |
| **Expert Review** | Security, QA, and SRE reviewers run simultaneously | `SECURITY.md`, `QA.md`, `SRE.md` |
| **Documentation** | CHANGELOG, README, API docs updated; breaking changes flagged | Updated docs |
| **Production Readiness** | All expert sign-offs aggregated into final gate | `PRODUCTION_READINESS.md` |

---

## Usage

```bash
/sdlc <issue-name> [description] [--resume | --plan | --implement | --review]
```

### Examples

```bash
# Full workflow — research through production readiness
/sdlc add-oauth-auth "Implement OAuth2 with Google"

# Resume after interruption
/sdlc add-oauth-auth --resume

# Start from a specific phase
/sdlc add-oauth-auth --plan
/sdlc add-oauth-auth --implement
/sdlc add-oauth-auth --review
```

### Arguments

| Argument | Description |
|----------|-------------|
| `issue-name` | Kebab-case identifier, 1-50 chars (required) |
| `description` | What to build (required for new workflows) |
| `--resume` | Continue from `STATE.json` current phase |
| `--plan` | Start from Planning (needs `RESEARCH.md` + `ADR.md`) |
| `--implement` | Start from Implementation (needs `PLAN.md`) |
| `--review` | Start from Expert Review (needs `IMPLEMENTATION.md`) |

**Issue name format:** `add-oauth-auth`, `fix-memory-leak`, `refactor-api-layer`

---

## Expert Team

Each expert runs as an isolated subagent with its own context window.

| Expert | Agent/Skill file | Model | Responsibility |
|--------|----------------|-------|---------------|
| Architect | `sdlc-architect` | Opus | Design fit, trade-off analysis, ADR |
| Developer | `sdlc-code-implementation` | Sonnet | Implementation across all plan phases |
| Security Reviewer | `sdlc-security-reviewer` | Opus | OWASP Top 10, STRIDE threat model, dependency audit, secret detection |
| QA Reviewer | `sdlc-qa-reviewer` | Sonnet | Acceptance criteria coverage, test strategy, regression risk |
| SRE Reviewer | `sdlc-sre-reviewer` | Sonnet | Observability, error handling, env vars, rollback plan, runbook |
| Tech Writer | `sdlc-tech-writer` | Sonnet | CHANGELOG, README, API docs, breaking change detection |

Security, QA, and SRE review in **parallel** — all three run simultaneously.

In the fix loop, only the experts that flagged issues re-review. An expert that approved does not re-run.

---

## Artifacts

All files live in `docs/{issue-name}/`:

| File | Owner | Purpose |
|------|-------|---------|
| `STATE.json` | Orchestrator | Machine state — powers `--resume` |
| `STATUS.md` | Each phase | Human-readable progress |
| `RESEARCH.md` | Research | Files, patterns, risks |
| `ADR.md` | Architect | Design decisions + constraints for planner |
| `PLAN.md` | Planner | Scope, phases, validation commands, acceptance criteria |
| `IMPLEMENTATION.md` | Developer | What was built + actual test command output |
| `SECURITY.md` | Security Reviewer | OWASP verdict, dependency audit results |
| `QA.md` | QA Reviewer | Test coverage, acceptance criteria status |
| `SRE.md` | SRE Reviewer | Operational readiness, optional runbook |
| `REVIEW.md` | Orchestrator | Aggregated expert verdict |
| `PRODUCTION_READINESS.md` | Orchestrator | Final gate — all sign-offs checklist |

### Production Readiness Gate

A feature is not complete until:
- Security, QA, and SRE all return APPROVED
- CHANGELOG.md updated
- README.md updated (if user-facing changes)
- `PRODUCTION_READINESS.md` all checks passed

---

## Phase Gates

| Gate | Requirement |
|------|-------------|
| Research → Architecture | 3 research questions answered |
| Architecture → Planning | ADR.md written, constraints defined |
| Planning → Implementation | Scope + phases + per-phase validation commands + criteria |
| Implementation → Review | All phases done + actual test output present |
| Review → Documentation | All three experts APPROVED |
| Documentation → Complete | CHANGELOG updated + PRODUCTION_READINESS.md signed off |

---

## Principles

1. **Single command** — full pipeline in one invocation
2. **Autonomous** — no manual steps between phases
3. **Expert team** — specialized agents for each domain
4. **Parallel review** — Security, QA, SRE run simultaneously
5. **Scoped fix loop** — only failing experts re-review, max 3 iterations
6. **Verified validation** — implementation shows actual command output, not claims
7. **DRY** — each artifact owned by one agent; context flows through files
8. **YAGNI** — ADRs, runbooks, and API docs only written when needed

---

## Documentation

**New here?** README → `CLAUDE.md` → `.claude/sdlc/ARCHITECTURE.md` for internals.
**Modifying the workflow?** See the "Modifying the Workflow" section in `CLAUDE.md`.
**Something broken?** See `.claude/sdlc/TROUBLESHOOTING.md`.

| File | Audience | Purpose |
|------|----------|---------|
| `README.md` | Everyone | Workflow overview, usage, expert team, artifacts |
| `CLAUDE.md` | Contributors | Architecture summary, modification guide, key files |
| `.claude/sdlc/ARCHITECTURE.md` | Deep-dive | Model strategy, subagent isolation, DRY/KISS/YAGNI |
| `.claude/sdlc/STATE_MANAGEMENT.md` | Deep-dive | STATE.json spec, information flow, resume logic |
| `.claude/sdlc/TROUBLESHOOTING.md` | Debugging | Recovery guide for common issues |
| `.claude/sdlc/RETROSPECTIVES.md` | All | Append-only log of completed workflow runs |
| `.claude/sdlc/templates/ARTIFACT_TEMPLATES.md` | Contributors | All artifact format templates |
| `.claude/sdlc/examples/` | Contributors | Example RESEARCH.md and PLAN.md outputs |
