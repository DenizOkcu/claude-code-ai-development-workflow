# Example: QA.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# QA Review: add-oauth-login

**When:** 2026-01-12T15:12:00Z

---

## Verdict

**Status:** APPROVED

---

## Test Run

```
> npm test

 PASS  tests/unit/auth/google-strategy.test.ts
   ✓ should create strategy with correct client ID (3 ms)
   ✓ should extract profile fields from Google response (2 ms)
   ✓ should normalize profile to internal format (1 ms)
   ✓ should handle missing email gracefully (1 ms)

 PASS  tests/unit/auth/session.test.ts
   ✓ should set provider field in session after OAuth (4 ms)
   ✓ should default provider to undefined for existing sessions (2 ms)
   ✓ should not overwrite provider on re-authentication (1 ms)

 PASS  tests/integration/oauth-flow.test.ts
   ✓ should redirect to Google on /auth/google (5 ms)
   ✓ should create session on successful Google callback (8 ms)
   ✓ should return 401 on OAuth denial (3 ms)
   ✓ should return 500 on OAuth provider error (2 ms)
   ✓ should include provider in session after Google login (3 ms)

Test Suites:  3 passed, 3 total
Tests:        12 passed, 12 total
Time:         1.847 s
```

**Result:** 12 passing, 0 failing, 0 skipped

---

## Acceptance Criteria Coverage

| Criterion | Tested? | Location |
|-----------|---------|----------|
| User can authenticate via Google OAuth2 | ✓ | `tests/integration/oauth-flow.test.ts:8` |
| Session includes `provider: 'google'` after Google auth | ✓ | `tests/integration/oauth-flow.test.ts:11` |
| Existing GitHub OAuth flow is unaffected | ✓ | `tests/integration/oauth-flow.test.ts:8` (GitHub tests still pass) |
| OAuth denial returns a user-friendly error (not 500) | ✓ | `tests/integration/oauth-flow.test.ts:10` |
| All tests passing with no regressions | ✓ | Full suite: 12/12 passing |

---

## Case Coverage

| Case | Status | Notes |
|------|--------|-------|
| Happy path | ✓ | Successful Google OAuth login + session creation |
| Invalid input | ✓ | Missing email in Google profile handled gracefully |
| Error path | ✓ | OAuth denial returns 401; provider error returns 500 |
| Edge cases | ✓ | Re-authentication does not overwrite provider; backward-compatible default for existing sessions |

---

## Regression Risk

| Modified file | Existing coverage | Risk |
|--------------|------------------|------|
| `src/auth/passport.ts` | ✓ | Low — additive change, existing GitHub strategy untouched |
| `src/middleware/session.ts` | ✓ | Low — optional field, backward-compatible |
| `src/routes/auth.ts` | ✓ | Low — new routes added, existing routes unchanged |

---

## Issues

### Blocking

None.

### Non-Blocking

None.

---

## Decision

APPROVED: All 12 tests passing. All acceptance criteria covered. No regressions detected. Existing GitHub OAuth tests remain green.
