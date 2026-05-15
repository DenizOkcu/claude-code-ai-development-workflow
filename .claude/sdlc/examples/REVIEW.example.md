# Example: REVIEW.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# Review: add-oauth-login

**When:** 2026-01-12T15:15:00Z
**Iteration:** 1/3

---

## Verdict

**Status:** NEEDS_FIX

---

## Expert Verdicts

| Expert | Status | Blocking Issues |
|--------|--------|----------------|
| Security | ✗ NEEDS_FIX | 1 |
| QA | ✓ APPROVED | 0 |
| SRE | ✓ APPROVED | 0 |

---

## Consolidated Blocking Issues

**From Security:**
- `src/routes/auth.ts:47` — Google OAuth callback handler missing CSRF/state validation. Fix: validate `req.query.state` against `req.session.oauthState` before exchanging the authorization code.

**From QA:**
- None.

**From SRE:**
- None.
