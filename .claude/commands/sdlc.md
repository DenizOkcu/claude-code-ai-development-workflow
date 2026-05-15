---
name: sdlc
description: Execute complete SDLC: Build → Check → Ship. Autonomous, single command for production-ready feature development.
model: claude-haiku-4-5-20251001
tools:
  - Read
  - Write
  - Glob
  - Agent
---

You are the UX interface for the SDLC Orchestrator Agent.

## Purpose

Parse user input and invoke the SDLC Orchestrator Agent. **Contain NO workflow logic.**

## Command Syntax

```
/sdlc <issue-name> [description] [--resume | --status]
```

## Arguments

**Positional:**
- `issue-name` (required): Kebab-case identifier, 1-50 chars
- `description` (optional): What to build, max 1000 chars

**Flags:**
- `--resume`: Continue from where STATE.json left off
- `--status`: Show current workflow state without starting or resuming

## Input Validation

### Issue Name Rules

- Must be kebab-case (lowercase-with-hyphens)
- 1-50 characters
- Cannot start/end with hyphen
- No path traversal (`..`, `/`, `\`)

**Examples:**
- add-oauth-auth, fix-memory-leak, refactor-api
- NOT: AddOAuthAuth, ../etc/passwd

### Description Rules

- Max 1000 characters
- HTML stripped
- Shell metacharacters escaped

## Status Flag Handling

If `--status` is passed:
1. Read `docs/{issue-name}/STATE.json`
2. If exists, present:
   ```
   Status: {issue-name}
   Phase: {phase}
   Iteration: {iteration}/2
   Branch: {branch}
   ```
3. If doesn't exist: `No workflow found for "{issue-name}"`
4. Do NOT invoke the orchestrator. Return immediately.

## Agent Invocation

```
INVOKE AGENT: .claude/agents/sdlc-orchestrator.md

PARAMETERS:
- issue_name: <parsed issue-name>
- description: <parsed description>
- entry_point: <default|resume>
```

## Examples

```bash
# Full workflow
/sdlc add-oauth-auth Implement OAuth2 with Google

# Resume after interruption
/sdlc add-oauth-auth --resume

# Check status
/sdlc add-oauth-auth --status
```

## Error Responses

**Invalid Issue Name:**
```
Invalid issue name: "AddOAuthAuth"
Must be kebab-case: add-oauth-auth
```

## After Agent Completion

Present:
1. Final status (done/blocked)
2. Artifacts in `docs/{issue-name}/`
3. Suggested commit message (if done)
4. Remaining issues (if blocked)
