# Command Usage Reference

Quick reference for the `/sdlc` workflow command.

---

## `/sdlc <issue-name> [description] [flags]`

Execute the complete expert team pipeline: Research → Architecture → Plan → Implement → Expert Review → Documentation → Production Ready.

### Syntax

```bash
/sdlc <issue-name> [description] [--resume | --plan | --implement | --review]
```

### Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `issue-name` | Yes | Kebab-case identifier (1-50 chars) |
| `description` | Yes* | What to build (max 1000 chars) |
| `--resume` | No | Continue from `STATE.json` current phase |
| `--plan` | No | Start from Planning (needs `RESEARCH.md` + `ADR.md`) |
| `--implement` | No | Start from Implementation (needs `PLAN.md`) |
| `--review` | No | Start from Expert Review (needs `IMPLEMENTATION.md`) |

*Required for new workflows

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

### Issue Name Format

- Kebab-case: `add-oauth-auth`
- 1-50 characters, no path traversal

**Good:** `add-oauth-auth`, `fix-memory-leak`, `refactor-api-layer`
**Bad:** `AddOAuthAuth` (not kebab-case), `fix` (too vague), `../etc/passwd` (path traversal)

### Check Progress

```bash
cat docs/{issue-name}/STATE.json        # machine state (current phase)
cat docs/{issue-name}/STATUS.md         # human-readable progress
cat docs/{issue-name}/PRODUCTION_READINESS.md  # final sign-off checklist
```

---

For full workflow documentation, see `README.md`.
For architecture details, see `.claude/sdlc/ARCHITECTURE.md`.
For STATE.json format, see `.claude/sdlc/STATE_MANAGEMENT.md`.
