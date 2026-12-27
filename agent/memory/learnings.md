# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Read this at the start of every run.

## Project shape
- Pure static HTML/CSS/JS frontend; no build step, no tests.
- Serverless functions live in `/api/**/*.js` on Vercel, Upstash Redis for storage, Resend for email.
- Auth split: admin uses `telos_dash_session` (HMAC, `SameSite=Strict`); clients use `telos_client_session` (HMAC, `SameSite=None; Partitioned` for Whop iframe).
- Known backlog documented in CLAUDE.md (bug crawl April 2026, commit 7fa38ff): tool pages missing main.js, `.html` extensions in internal blog links, `todayStr()` UTC timezone bug in client dashboard streaks, SW cache version bump. Do NOT re-flag these without new evidence.

## False-positive patterns to avoid
- Blog pages linking to `../index.html#anchor` - the site relies on Vercel's `cleanUrls` to redirect; it's a known P2/P3 item, not a new bug.
- Admin dashboard (thomas.html) injecting user-controlled strings into `innerHTML` - only an authenticated admin ever reaches that code, so XSS there is self-targeted and not a real finding on its own.
- Supabase `anon` key appearing in `set-password.html` - anon keys are designed to be public; flag only if combined with insecure RLS.
- Trusted admin data in email HTML (e.g., `client.name` in Resend emails) - admins create client records, so this is not a user-controllable XSS vector.
- `email.includes('@')` loose validation in `submit-email.js` / `submit-quiz.js` - data-quality nit, not a security bug.

## Codebase areas explored
- `api/lib/auth.js`, `api/lib/client-auth.js` - HMAC session handling, PBKDF2 (100k rounds, SHA-512) for client passwords, timing-safe comparisons.
- All three public `api/submit-*.js` endpoints use the same rate-limit idiom keyed off `req.headers['x-forwarded-for']`.
- `api/client/reset-password.js` - Resend-based password reset, token in Redis with 1h TTL, always returns `ok:true` to prevent email enumeration.
- `api/dashboard/send-email.js`, `api/cron/engagement-check.js`, `api/cron/weekly-summary.js` - email templates share wrap() HTML scaffolding.
- `coaches.html` - new scroll-scene marketing page, no auth surface.
- `set-password.html` - Supabase-driven invite/reset landing for the Telos Method member app; adopts session, updates password, signs out. Clears tokens from URL with `history.replaceState`.

## Patterns worth watching
- Rate-limit keys derived from client-controllable headers (see 2026-12-27 finding for the real version of this).
- Email HTML templates built with string concatenation - as soon as any client-controllable field (name, goals, availability) is rendered in an admin-facing email, confirm HTML-escaping before flagging.
- `innerHTML +=` in client-dashboard.html - acceptable when both operands are trusted strings from code, but risky if the dashboard ever renders coach-authored content without sanitizing.
