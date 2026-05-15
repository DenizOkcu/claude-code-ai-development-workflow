# Example: METRICS.md

**Issue:** add-oauth-login
**Feature:** Add OAuth2 authentication with Google and GitHub providers

---

# Metrics: add-oauth-login

**Date:** 2026-01-12

---

## Phase Durations

| Phase | Start | End | Duration |
|-------|-------|-----|----------|
| Research | 10:00 | 10:30 | 30m |
| Architecture | 10:30 | 10:45 | 15m |
| Planning | 10:45 | 11:15 | 30m |
| Implementation | 11:30 | 14:00 | 2h 30m |
| Review | 14:00 | 14:45 | 45m |
| Fix Loop | 14:45 | 15:30 | 45m |
| CI Validation | 15:30 | 15:40 | 10m |
| Documentation | 15:40 | 16:30 | 50m |

---

## Review Metrics

| Metric | Value |
|--------|-------|
| Fix loop iterations | 1/3 |
| Experts failed initially | security |
| Experts passed on retry | security |
| Total blocking issues found | 1 |
| Total non-blocking issues found | 2 |

---

## Lessons Learned

- **OAuth callback CSRF protection:** The initial implementation missed state parameter validation on the OAuth callback. The security reviewer caught this. For future OAuth integrations, always include CSRF/state validation from the start.
- **Session backward compatibility:** Making the `provider` field optional in session worked well. No existing tests broke during implementation.
