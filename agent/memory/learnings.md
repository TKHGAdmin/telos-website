# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Patterns noticed, false-positives to avoid, codebase areas explored.

---

## Codebase shape (as of 2026-12-09)

- **Stack**: pure HTML/CSS/JS on Vercel, Upstash Redis for state, Resend for transactional email.
- **Public API endpoints** (no auth, rate-limited): `/api/submit-quiz`, `/api/submit-email`, `/api/submit-chs-application`.
- **Admin endpoints**: all `api/dashboard/*` gated by `verifySession()` (HMAC-signed cookie, DASHBOARD_PASSWORD).
- **Client endpoints**: all `api/client/*` gated by `verifyClientSession()` (PBKDF2 passwords, HMAC-signed session tokens).
- **Cron jobs**: `weekly-summary` (Mon 2pm UTC) and `engagement-check` (daily 3pm UTC). Both authed via `CRON_SECRET`.
- Dashboards (`thomas.html`, `client-dashboard.html`) are self-contained — no shared `main.js` or `style.css`.

## Known backlog items (from CLAUDE.md "P1-P3 backlog")

Do NOT re-report these — they're already tracked:

- Tool pages missing main.js
- `.html` extensions in internal links on some pages (e.g., pricing.html -> index.html#how-it-works)
- `todayStr()` UTC timezone bug in client dashboard streak calculations
- Service worker `CACHE_NAME = 'telos-v1'` needs bump when cached assets change

## Patterns noticed

- Multiple cron + email code paths build HTML with string concatenation and interpolate `client.name` without escaping. Admin-controlled input but defense-in-depth matters.
- Public submit endpoints all rate-limit on `x-forwarded-for` without parsing comma-separated proxy chains. On Vercel this is typically fine (Vercel sets a single IP) but worth watching.
- Both crons compute "last N days" as `new Date(now - d * 86400000).toISOString().split('T')[0]` — UTC-anchored. On a cron that fires at ~9am ET, "today" has zero logs for most clients.

## False positives / things NOT to re-flag

(Populate as denials accumulate.)

## Areas explored

- 2026-12-09: api/, api/lib/, api/client/, api/dashboard/, api/cron/, api/submit-*, client-dashboard.html (auth/reset/training-log sections), index.html quiz form, chs.html application form, sw.js, vercel.json, js/quiz.js.
