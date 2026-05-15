# Example: REVIEW.md

**Issue:** add-oauth-login

---

# Review: add-oauth-login

**When:** 2026-05-15T11:00:00Z
**Iteration:** 1/2

---

## Verdict

**APPROVED**

---

## Security

| Check | Status | Notes |
|-------|--------|-------|
| Dependency audit | ✓ Clean | npm audit: 0 vulnerabilities |
| OWASP scan | ✓ | No injection vectors; state parameter validates CSRF |
| Secrets | ✓ Clean | Client ID/secret from env vars only |
| AI vulnerabilities | N/A | No LLM/AI functionality |

## Quality

| Check | Status | Notes |
|-------|--------|-------|
| Tests pass | ✓ 6 passing | 4 new tests for Google strategy + 2 existing pass |
| Description fulfilled | ✓ | Google OAuth2 flow working end-to-end |
| Edge cases covered | ✓ | OAuth denial, invalid state, backward compat tested |
| Code follows patterns | ✓ | Matches existing github-strategy.ts pattern |

## Operations

| Check | Status | Notes |
|-------|--------|-------|
| Error handling | ✓ | OAuth denial returns user-friendly error (not 500) |
| New env vars documented | ✓ | GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_CALLBACK_URL |
| Rollback clear | ✓ | Low complexity — revert deploy, no data migration |
| Observability adequate | ✓ | Error logging at ERROR level with OAuth provider context |

---

## Suggestions

- Consider rate limiting on `/auth/google` to prevent OAuth abuse
- Could add token refresh in a follow-up if users report frequent re-authentication

---

## Decision

**APPROVED**: Safe to ship.
