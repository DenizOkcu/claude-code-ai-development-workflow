# Example: SRE.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# SRE Review: add-oauth-login

**When:** 2026-01-12T15:11:00Z

---

## Verdict

**Status:** APPROVED

---

## Operational Surface

| Category | Change | Notes |
|----------|--------|-------|
| New endpoints | Yes | `/auth/google`, `/auth/google/callback` |
| New env vars | Yes | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` |
| External dependencies | Yes | Google OAuth API (accounts.google.com) |
| Data migrations | No | Session schema extended with optional field |

---

## Observability

| Check | Status | Notes |
|-------|--------|-------|
| Error logging | ✓ | Auth failures logged at `warn` level with provider + error code |
| No PII in logs | ✓ | Email/name not logged; only provider and status |
| Metrics | N/A | No metrics infrastructure in current stack |

---

## Configuration

| Variable | Purpose | Default | Required |
|----------|---------|---------|---------|
| `GOOGLE_CLIENT_ID` | Google OAuth2 client identifier | — | Yes |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret | — | Yes |
| `GOOGLE_CALLBACK_URL` | OAuth2 redirect URI | `http://localhost:3000/auth/google/callback` | Yes |

---

## Rollback

**Complexity:** Low
**Plan:** Revert deploy. No data migrations involved. Existing sessions without `provider` field continue to work — backward-compatible. Remove `GOOGLE_*` env vars from deployment config at convenience.

---

## Runbook

### Health check

Verify Google OAuth is functional by initiating a login:

```bash
curl -s -o /dev/null -w "%{http_code}" https://<host>/auth/google
# Expected: 302 (redirect to Google)
```

### Failure modes

| Symptom | Cause | Resolution |
|---------|-------|-----------|
| `/auth/google` returns 500 | `GOOGLE_CLIENT_ID` or `GOOGLE_CLIENT_SECRET` missing or invalid | Verify env vars are set and match Google Cloud Console credentials |
| Callback returns 401 | User denied OAuth consent | Expected behavior — no action needed |
| Callback returns 500 | Google OAuth API unreachable or `GOOGLE_CALLBACK_URL` mismatch | Check network connectivity; verify callback URL matches in Google Cloud Console |
| Session missing `provider` after login | Session store issue or cookie secret mismatch | Check `SESSION_SECRET` is consistent across instances; verify session store (Redis/memory) is healthy |

---

## Issues

### Blocking

None.

### Non-Blocking

None.

---

## Decision

APPROVED: New operational surface is well-documented. Runbook provided. Rollback is low complexity with no data migration concerns.
