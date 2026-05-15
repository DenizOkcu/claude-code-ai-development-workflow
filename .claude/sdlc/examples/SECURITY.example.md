# Example: SECURITY.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# Security Review: add-oauth-login

**When:** 2026-01-12T15:10:00Z

---

## Verdict

**Status:** NEEDS_FIX

---

## Dependency Audit

| Tool | Status | Notes |
|------|--------|-------|
| npm audit | ✓ | 0 vulnerabilities (122 packages audited) |
| pip-audit | N/A | No Python dependencies in this project |

---

## OWASP Checks

| Check | Status | Notes |
|-------|--------|-------|
| A01: Broken Access Control | ✓ | Routes protected by session middleware; no privilege escalation paths |
| A02: Cryptographic Failures | ✓ | Tokens handled server-side only; no client-side exposure |
| A03: Injection | ✓ | No user input concatenated into queries; parameterized where applicable |
| A04: Insecure Design | ✓ | Follows existing proven GitHub OAuth pattern |
| A05: Security Misconfiguration | ✓ | No debug endpoints exposed; secrets loaded from env vars |
| A06: Vulnerable Components | ✓ | All packages at latest patch versions |
| A07: Auth Failures | ✗ | **Callback route missing CSRF/state validation** — see blocking issue |
| A08: Data Integrity Failures | ✓ | Session cookie signed with existing secret |
| A09: Logging/Monitoring Failures | ✓ | Auth failures logged without PII |
| A10: SSRF | ✓ | No user-controlled URLs fetched server-side |

---

## Threat Assessment

- **Spoofing:** OAuth `state` parameter mitigates CSRF-based login spoofing — but only if validated on callback (see blocking issue)
- **Tampering:** Session cookie uses `express-session` with HMAC signing — no risk if `SESSION_SECRET` is strong
- **Information Disclosure:** OAuth tokens stored in session only; not logged, not exposed to client — no risk identified
- **Elevation of Privilege:** No admin roles or privilege levels in current system — no risk identified

---

## Issues

### Blocking (must fix)

- `src/routes/auth.ts:47` — Google OAuth callback handler does not validate the `state` parameter. An attacker can forge callback requests to log in as another user. Fix: compare `req.query.state` against the value stored in `req.session.oauthState` before exchanging the authorization code.

### Non-Blocking

- Recommend adding rate limiting on `/auth/google` (e.g., `express-rate-limit` at 5 requests/minute per IP) to prevent abuse of the OAuth initiation endpoint.

---

## Decision

NEEDS_FIX: One blocking issue — CSRF/state validation missing on callback route. Non-blocking rate limiting recommendation deferred.
