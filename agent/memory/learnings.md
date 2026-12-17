# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Patterns, false-positive filters, codebase landmarks.

## Codebase landmarks

- **Admin auth**: `api/lib/auth.js` (HMAC-signed admin session cookie, `telos_dash_session`).
- **Client auth**: `api/lib/client-auth.js` (PBKDF2 passwords, HMAC-signed client session cookie, `telos_client_session`). Uses `timingSafeEqual` for signature comparison; admin auth does NOT.
- **Rate limit pattern**: `INCR ratelimit:{scope}:{ip}` + conditional `EXPIRE 3600`, bail at threshold. Present in `submit-quiz.js`, `submit-email.js`, `submit-chs-application.js`. NOT present in `api/client/reset-password.js`.
- **Client ID format**: integer from `INCR id:clients`. Never contains `.`, so the 3-part split in `verifyClientToken` is safe.
- **Email lookup key**: `client_email:{normalizedEmail}` points to clientId. Created/removed in `api/dashboard/client-portal.js` (portal enable/disable) and in `api/dashboard/clients.js` PUT handler (when email changes AND portal is enabled). NOT cleaned up in `clients.js` DELETE.
- **Date helper**: `client-dashboard.html` → `todayStr()` returns UTC date, not client-local. Causes evening-of logs to be filed under the next day.
- **Service worker**: `sw.js` cache name is static `telos-v1`; the `activate` cleanup only runs when the constant changes, which it hasn't.
- **Known backlog (per CLAUDE.md)**: tool pages missing main.js, .html extensions in internal links, `todayStr()` UTC bug, SW cache version bump.

## Patterns worth re-checking each run

- Every DELETE handler: does it clean up every secondary index/key associated with the record?
- Every public POST endpoint: does it have rate limiting on expensive side-effects (Resend emails, SMS, Redis writes)?
- Every place that writes `client_email:` - is the paired DEL guaranteed on the inverse path?
- Every date calculation involving streaks or "today" — does it use local time or UTC?

## False-positive patterns (avoid re-reporting)

- `signature !== expected` in admin auth — tempting to flag, but HMAC-SHA256 timing differences are not exploitable over internet latency. Only report if paired with a concrete attack path.
- Inline HTML concatenation of admin-sourced fields (client name) in email templates — this is self-XSS at worst; admin controls their own input.
- Loose email regex `^[^\s@]+@[^\s@]+\.[^\s@]+$` — intentional, not a bug.

## New areas explored this run

- `api/dashboard/clients.js` (CRUD + email lookup lifecycle)
- `api/dashboard/client-portal.js` (portal enable/disable, email lookup lifecycle)
- `api/client/login.js`, `api/client/reset-password.js`
- `api/submit-chs-application.js`, `api/submit-quiz.js`, `api/submit-email.js`
- `api/lib/auth.js`, `api/lib/client-auth.js`
- `api/cron/weekly-summary.js`
- `client-dashboard.html` date helpers (lines 1840-1867)
- `sw.js`
