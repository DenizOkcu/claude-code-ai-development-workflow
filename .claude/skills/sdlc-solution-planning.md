---
name: sdlc-planning-solutions
description: "Define WHAT to build with clear phases and acceptance criteria. Use when creating implementation strategies. Triggers: plan, design solution, implementation strategy."
model: claude-opus-4-6
tools:
  - Read
  - Write
  - Edit
  - EnterPlanMode
  - ExitPlanMode
---

# Solution Planning

**Mindset:** Define WHAT to build, not HOW to build every line. The plan is a guide, not a contract.

## Goal

Create a clear plan that answers:
1. What are we building? (scope)
2. What are the phases? (sequence)
3. How do we know it's done? (acceptance criteria)

## Inputs
- `issue_name`: Kebab-case identifier
- `feature_description`: What to build
- `RESEARCH.md`: Research findings (if exists)

## Output
- `docs/{issue_name}/PLAN.md`
- `docs/{issue_name}/STATUS.md` (updated)

## Procedure

### 1. Read Context

Read `RESEARCH.md` if it exists. Understand:
- Files to touch
- Patterns to follow
- Risks identified

### 2. Enter Plan Mode

Call `EnterPlanMode` before drafting. This surfaces the plan structure to the user for review before implementation begins.

Present the proposed plan structure:
- Scope summary (what's in / out)
- Number of phases and their names
- Key acceptance criteria

Wait for user to review. Call `ExitPlanMode` when done presenting the plan.

### 3. Define Scope

**In Scope:** What we WILL do (3-5 items)
**Out of Scope:** What we WON'T do (important for boundaries)

### 4. Design Phases (2-4 phases)

Each phase should:
- Be completable in one sitting
- Result in working, testable code
- Build on previous phases

**Example structure:**
- Phase 1: Foundation (setup, core types)
- Phase 2: Core feature (main implementation)
- Phase 3: Polish (edge cases, tests, docs)

### 5. Define Validation per Phase

For EACH phase, define specific commands the implementer MUST run and show output for:

**Example:**
```markdown
### Phase 1: Foundation
Validation:
- [ ] `npm test` passes — show output
- [ ] TypeScript compiles: `npx tsc --noEmit` — show output
- [ ] New class is importable: `node -e "require('./src/auth/google')"` — show output
```

These are not aspirational — the implementer must run them and include the actual output in IMPLEMENTATION.md.

### 6. Define Acceptance Criteria

How do we know it's done? Specific, testable criteria:
- "User can authenticate via Google"
- "Failed login shows error message"
- "Tests cover happy path and error cases"

### 7. Create PLAN.md

```markdown
# Plan: {issue_name}

**What:** {feature_description}
**When:** {timestamp}

---

## Scope

**Building:**
- {Feature 1}
- {Feature 2}
- {Feature 3}

**NOT Building:**
- {Out of scope 1}
- {Out of scope 2}

---

## Phases

### Phase 1: {Name}
**Goal:** {what this phase accomplishes}

Tasks:
- [ ] {task 1}
- [ ] {task 2}
- [ ] {task 3}

Validation:
- [ ] {command — e.g., "npm test"} — show actual output
- [ ] {command — e.g., "npx tsc --noEmit"} — show actual output

### Phase 2: {Name}
**Goal:** {what this phase accomplishes}

Tasks:
- [ ] {task 1}
- [ ] {task 2}

Validation:
- [ ] {command} — show actual output
- [ ] {command} — show actual output

### Phase 3: {Name}
**Goal:** {what this phase accomplishes}

Tasks:
- [ ] {task 1}
- [ ] {task 2}

Validation:
- [ ] {command} — show actual output
- [ ] {command} — show actual output

---

## Acceptance Criteria

- [ ] {criterion 1}
- [ ] {criterion 2}
- [ ] {criterion 3}
- [ ] All tests passing
- [ ] No regressions

---

## Technical Notes

**Approach:** {high-level approach}

**Files:**
- Create: `path/to/new-file.ts`
- Modify: `path/to/existing.ts`

**Dependencies:**
- {package} (new | existing)

---

## Risks & Mitigations

| Risk | Plan |
|------|------|
| {risk} | {mitigation} |
```

### 8. Update STATUS.md

```markdown
# Status: {issue_name}

**Risk:** {level} | **Updated:** {timestamp}

## Progress
- [x] Research | [x] Planning | [ ] Implementation | [ ] Review

## Phase: Planning ✓
- **Phases:** {N}
- **Key Decisions:** {decision}
- **Next:** Implementation

## Artifacts
- RESEARCH.md ✓
- PLAN.md ✓
```

## What NOT to Do

- Don't specify line numbers (they become stale)
- Don't write pseudo-code for every function
- Don't create detailed API contracts upfront
- Don't make more than 4 phases
- Don't skip EnterPlanMode — user needs visibility before implementation starts
- Don't write any files outside the project — all writes go to `docs/{issue_name}/`. Never use `/tmp`.

## Quality Check

- [ ] Called EnterPlanMode and presented plan for review?
- [ ] Called ExitPlanMode after plan confirmed?
- [ ] Clear scope defined?
- [ ] 2-4 phases with clear goals?
- [ ] Validation commands per phase defined (with "show actual output" instruction)?
- [ ] Acceptance criteria testable?
- [ ] Risks identified?
- [ ] PLAN.md created?
- [ ] STATUS.md updated?
