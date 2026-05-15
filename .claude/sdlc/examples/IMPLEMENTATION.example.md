# Example: IMPLEMENTATION.md

**Issue:** add-oauth-login

---

# add-oauth-login

**What:** Add OAuth2 authentication with Google provider
**When:** 2026-05-15T10:30:00Z

---

## Summary

Added Google OAuth2 strategy using `passport-google-oauth20`, following the existing GitHub OAuth pattern in `src/auth/`. Users can now authenticate via `/auth/google`. Session includes an optional `provider` field for tracking.

---

## Changes

### Created
- `src/auth/google-strategy.ts` — Google OAuth2 passport strategy
- `tests/auth/google.test.ts` — Unit tests for Google strategy and callback

### Modified
- `src/auth/passport.ts` — Registered Google strategy
- `src/routes/auth.ts` — Added `/auth/google` and `/auth/google/callback` routes
- `src/types/auth.ts` — Added `OAuthProvider` union type, made `provider` optional in session
- `package.json` — Added `passport-google-oauth20` and `@types/passport-google-oauth20`

---

## Test Results

### Tests
```
$ npm test

PASS tests/auth/google.test.ts
  Google OAuth Strategy
    ✓ should extract profile fields correctly (3 ms)
    ✓ should handle OAuth denial gracefully (1 ms)
    ✓ should create session with provider field (2 ms)
    ✓ should reject invalid state parameter (1 ms)

PASS tests/auth/github.test.ts
  GitHub OAuth Strategy
    ✓ should authenticate via GitHub (2 ms)
    ✓ should handle callback errors (1 ms)

Test Suites: 2 passed, 2 total
Tests:       6 passed, 6 total
Time:        1.2s
```

### Type Check
```
$ npx tsc --noEmit
(no output — 0 errors)
```

### Lint
```
$ npm run lint
(no output — 0 warnings)
```

---

## Notes

- Token refresh not implemented — Google tokens expire in 1 hour, users re-authenticate (matches existing GitHub pattern)
- `provider` field is optional in session to maintain backward compatibility with existing GitHub sessions
