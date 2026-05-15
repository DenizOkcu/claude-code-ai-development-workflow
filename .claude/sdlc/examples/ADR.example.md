# Example: ADR.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# ADR: add-oauth-login

**Decision:** Use server-side session storage for OAuth tokens (matching existing GitHub pattern)
**Status:** Accepted
**When:** 2026-01-12T10:55:00Z

---

## Context

Adding Google OAuth2 requires choosing how to store OAuth tokens after authentication. The existing GitHub OAuth implementation stores tokens in server-side sessions via `express-session`. Google tokens expire after 1 hour, which means a refresh mechanism or re-authentication strategy is needed. The choice of storage affects both the implementation complexity and the operational characteristics of the system.

## Decision

We will use server-side session storage for Google OAuth tokens, identical to the existing GitHub OAuth approach. This keeps the authentication layer consistent across providers and avoids introducing a new storage mechanism. Re-authentication on token expiry is acceptable for MVP — users will be redirected to Google login if their token expires.

## Alternatives Rejected

- **JWT tokens** — rejected because it adds a new token management layer (signing, rotation, verification) on top of the existing session system. The codebase has no JWT infrastructure and introducing it would increase the attack surface for no clear user benefit at this stage.
- **Database storage** — rejected because persisting OAuth tokens in the database adds operational complexity (schema migration, encryption at rest, token cleanup cron job) that is overkill for MVP. Session storage is sufficient as long as sessions are short-lived.

## Consequences

**Better:** Consistent authentication pattern across GitHub and Google OAuth — both use the same session serialization, middleware, and logout flow. Simpler implementation with fewer moving parts.
**Harder:** No token refresh capability — expired Google tokens require full re-authentication. Session size grows slightly with additional provider data, which matters more at scale with Redis-backed sessions.

---

## Constraints for Planning

- Follow the `passport.use()` strategy registration pattern from `src/auth/github-strategy.ts` exactly
- `provider` field added to session type must be optional (`provider?: OAuthProvider`) for backward compatibility with existing GitHub sessions
- Do not introduce JWT or database token storage in this iteration
- `passport-google-oauth20` must be pinned to a stable major version to avoid breaking changes
