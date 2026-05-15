# AI Development Workflow with Claude Code

One command takes a feature from idea to production-ready code. A Builder agent researches, designs, implements, tests, and documents — then an independent Checker reviews. Autonomous, fast, and minimal.

```bash
/sdlc add-oauth-auth "Implement OAuth2 with Google"
```

That's it. One agent builds everything in a continuous session with full context. A second agent reviews independently. Files are staged and a commit message is suggested.

---

## Prerequisites

- **[Claude Code](https://claude.ai/code)** — the Anthropic CLI (desktop app, VS Code extension, or `npm install -g @anthropic-ai/sdk`)
- A project to work in (any language — the workflow adapts)
- No other setup required — clone this repo and the `/sdlc` command is available immediately

> **New to Claude Code?** It's Anthropic's AI coding assistant that runs in your terminal or IDE. The `/sdlc` command in this repo adds an autonomous full-pipeline workflow on top of it.

---

## Quick Start

```bash
# 1. Clone this repo into your project (or copy .claude/ into an existing project)
git clone https://github.com/denizokcu/claude-code-ai-development-workflow .claude-workflow
cp -r .claude-workflow/.claude .

# 2. Open Claude Code in your project
# 3. Run the command
/sdlc add-oauth-auth "Implement OAuth2 login with Google"
```

The workflow will:
1. Pre-check your environment (existing state, uncommitted changes)
2. **Build**: Research your codebase, design the solution, implement code + tests, fix issues progressively, update CHANGELOG/README
3. **Check**: Independent review for security, quality, and operational readiness
4. **Ship**: Stage files and suggest a commit message

Check progress at any point:
```bash
/sdlc add-oauth-auth --status

# What was built
cat docs/add-oauth-auth/IMPLEMENTATION.md

# Review verdict
cat docs/add-oauth-auth/REVIEW.md
```

---

## Workflow

```
Build → Check → Ship
          ↓
      Fix → Re-check (max 2 loops)
```

| Phase | What happens | Output |
|-------|-------------|--------|
| **Pre-flight** | Checks for existing state, uncommitted changes, valid description | — |
| **Build** | One Opus agent: research → design → implement → test → document (continuous context) | `IMPLEMENTATION.md` + code + CHANGELOG |
| **Check** | One Opus agent: independent security + quality + ops review (fresh context) | `REVIEW.md` |
| **Fix** | Builder fixes blocking issues; Checker re-reviews (max 2 iterations) | Updated code |
| **Ship** | Stage files, suggest commit message | Ready to commit |

---

## Usage

```bash
/sdlc <issue-name> [description] [--resume | --status]
```

### Examples

```bash
# Full workflow
/sdlc add-oauth-auth "Implement OAuth2 with Google"

# Resume after interruption
/sdlc add-oauth-auth --resume

# Check current status
/sdlc add-oauth-auth --status
```

### Arguments

| Argument | Description |
|----------|-------------|
| `issue-name` | Kebab-case identifier, 1-50 chars (e.g. `add-oauth-auth`) |
| `description` | What to build — required for new workflows |
| `--resume` | Continue from where `STATE.json` left off |
| `--status` | Show current workflow state without starting |

---

## Agent Team

| Agent | Model | What it does |
|-------|-------|-------------|
| **Orchestrator** | Sonnet 4.6 | Coordinates Build → Check → Ship, manages state |
| **Builder** | Opus 4.6 | Researches, designs, implements, tests, documents — all in one continuous session |
| **Checker** | Opus 4.6 | Independent review: security (OWASP), quality (tests), ops (config, rollback) |

The Builder carries full context throughout — it doesn't forget what it learned during research when it's implementing. The Checker has fresh eyes and didn't write the code, providing a genuine independent review.

---

## Artifacts

Only 3 files per issue in `docs/{issue-name}/`:

| File | Who writes it | What it contains |
|------|--------------|-----------------|
| `STATE.json` | Orchestrator | Phase tracking for `--resume` (4 fields: phase, iteration, branch) |
| `IMPLEMENTATION.md` | Builder | What was built, files changed, actual test output |
| `REVIEW.md` | Checker | Security/quality/ops review, APPROVED or BLOCKED verdict |

Plus root-level updates: `CHANGELOG.md`, `README.md` (if user-facing).

### Ship Criteria

A feature is ready when:
- Checker returns **APPROVED**
- `CHANGELOG.md` updated
- `IMPLEMENTATION.md` has actual test output (not claims)
- Files are staged and commit message suggested

---

## Design Principles

| Principle | What it means |
|-----------|--------------|
| **Continuous context** | Builder carries full context from research through implementation — no re-reading |
| **Independent review** | Checker has fresh context and didn't write the code |
| **Progressive fixes** | Builder catches and fixes issues during implementation, not in a batch review phase |
| **Minimal artifacts** | 3 files per issue — only what's needed |
| **Evidence required** | Actual command output in IMPLEMENTATION.md — claims don't count |
| **Ship don't commit** | Files staged, commit message suggested — you commit |
| **Secure by default** | Scoped Bash permissions, secret detection in every review |

---

## How It Works

```
/sdlc command (Haiku) — parse and validate input only
            ↓
Orchestrator (Sonnet) — coordinate Build → Check → Ship via Agent tool
            ↓
Builder (Opus) — continuous context, one session
Checker (Opus) — fresh independent context, read-only
```

For the deep dive, see `.claude/sdlc/ARCHITECTURE.md`.

---

## Documentation Index

| File | What's in it |
|------|--------------|
| `README.md` | This file — overview, usage, agent team |
| `CLAUDE.md` | Architecture summary, modification guide |
| `.claude/sdlc/ARCHITECTURE.md` | Visual architecture, model strategy, design rationale |
| `docs/RETROSPECTIVES.md` | Append-only log of completed workflow runs |
| `.claude/sdlc/examples/` | Example IMPLEMENTATION.md and REVIEW.md outputs |
