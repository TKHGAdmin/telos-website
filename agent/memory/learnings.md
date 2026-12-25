# Telos Bug Hunter — Learnings

Running log of patterns, false-positive flags, and codebase geography. Kept under 2000 lines; compress older entries into summaries when it grows.

## Codebase geography (first pass, 2026-12-25)

- Pure HTML/CSS/JS front end, Vercel serverless API in `api/`, Upstash Redis via REST.
- Admin auth: `api/lib/auth.js` — HMAC-signed cookie, password compared with `crypto.timingSafeEqual` **but** cookie signature compared with `!==` (inconsistency vs client-auth).
- Client auth: `api/lib/client-auth.js` — PBKDF2 100k iterations, timingSafeEqual throughout. Pattern to emulate for admin.
- Rate limiting: present on `submit-quiz`, `submit-email`, `submit-chs-application` using `ratelimit:*:{ip}` + `INCR` + `EXPIRE 3600`. **Absent** on `api/dashboard/login.js` and `api/client/login.js` and `api/client/reset-password.js`.
- Cron endpoints at `api/cron/*` gated by `Bearer ${CRON_SECRET}` header — correct pattern.
- All email HTML is built with string concatenation. `client.name`, `firstName`, and body params are interpolated into HTML without escaping. Usually safe because the coach controls the names via admin, but worth watching when client-settable fields start feeding emails.
- Known tech debt (CLAUDE.md): `.html` suffixes in blog/ internal links, `todayStr()` UTC timezone bug in client dashboard streaks, SW cache version bump pending, tool pages missing main.js. **Do not re-report.**

## False-positive patterns to skip

- "Blog pages use `../index.html`" — documented known-limitation in CLAUDE.md. Not a bug to re-flag.
- "Service worker cache name still `telos-v1`" — documented known-limitation. Don't flag unless assets actually broke.
- Shopify-controlled strings in `js/shop.js` interpolated into inline `onclick` handlers (`variant.id`, `lineItemId`, `img.src`) — low-probability XSS because Shopify sanitizes IDs/URLs, and the shop owner controls product data. Flag only if a real exploit path emerges.
- Weekly summary execution-score tasks not capped at 50 before `Math.min(100, ...)` — pointless to flag because the final clamp produces the same max (100) and tasks-only maxima differ by at most 10 points, which Thomas has not expressed as a concern.

## Patterns seen worth more inspection next pass

- `api/client/login.js` returns four distinct error messages that reveal whether an email exists in Redis — user-enumeration surface. Flagged today (FND-20261225-02).
- `api/cron/engagement-check.js` has no "last reminder sent" record — an inactive client receives the same email every day. Flagged today (FND-20261225-01).
- All three `submit-*` rate limiters use raw `x-forwarded-for` as the key. Vercel rewrites this, so it works in prod, but any chained proxy would shift identity. Worth a note if we ever move off Vercel.
- `api/lib/auth.js:27` uses `signature !== expected` instead of `timingSafeEqual`. Combined with absent rate-limiting on dashboard login, this is worth a security-day deep dive.
- `client.name` → email HTML interpolation (`reset-password.js:58`, `send-email.js:108`, `weekly-summary.js:94`, `engagement-check.js:63`) — if a coach ever pastes HTML into a client name, that reaches the inbox unescaped. Mark for Security-day pass.

## Open questions / needed from Thomas

- Where does the daily email cap/cool-down belong — in `engagement-check.js` (per-client Redis marker) or a shared `email_log:{clientId}:{date}` key?
- Should the agent treat the CLAUDE.md "Known Limitations" list as auto-approved denials, or just as "do not re-report"?

## Run metadata

- 2026-12-25 — first run. Bootstrapped `agent/`, `docs/BUG_REPORT_SCHEMA.md`. Focus: Functional. Findings: 2 (P1, P2).
