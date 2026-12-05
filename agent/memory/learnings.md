# Bug Hunter Learnings

Running log of patterns, false-positives, and newly explored areas. Keep under 2000 lines.

## 2026-12-05 (first run — Security focus)

### Patterns worth re-checking on future runs

- **`esc()` in `thomas.html` (line 731) only HTML-escapes `<`, `>`, `&`** — it leaves single and double quotes untouched because it uses the `textNode → innerHTML` trick. Any time its output lands in an HTML *attribute* (especially inside a JS context like `onclick="foo('...')"`), it's a string-break vector. Grep for `onclick=.*esc(` and `onclick=.*JSON.stringify` on every security-focus run.
- **`JSON.stringify(JSON.stringify(x))` embedded inside a double-quoted HTML attribute is always broken** — the outer stringify emits a leading `"` that terminates the attribute. Pattern is itself a bug signal: it suggests the developer wanted a JS string literal but is actually producing an HTML-attribute-terminator. Grep: `JSON\.stringify\(JSON\.stringify`.
- **Rate-limit pattern is consistent (`INCR ratelimit:{name}:{ip}` + `EXPIRE`)** — so an endpoint that *doesn't* grep-hit for `ratelimit:` is a candidate finding when it mutates state or sends outbound. The gap is on auth endpoints (login, reset-password); public lead forms all have it.
- **Server-side email validation is `email.includes('@')` in `submit-email.js`** — the CHS endpoint uses a real regex. Treat the looser one as a reliable XSS pivot for admin-side rendering bugs.
- **Vercel `req.headers['x-forwarded-for']` can be a comma-separated list** behind proxies. On Vercel's edge it's typically a single IP but worth checking if rate-limit is ever bypassable.
- **Admin dashboard is self-contained in `thomas.html`** — all rendering is string concat + `innerHTML`. Any user-controlled data (quiz submissions, email captures, CHS applications) is a candidate stored-XSS source. CHS detail modal (line 2708-2722) uses `esc()` only in text contexts (safe), but the Leads tab injects into attribute contexts (unsafe).
- **Admin auth uses non-constant-time compare** (`api/lib/auth.js:27`); client auth uses `timingSafeEqual`. Inconsistent — bias toward reporting the admin side if asked about timing attacks.

### Known false-positive patterns to avoid next run

- *(none yet — build this list from `decisions.jsonl` as denials accumulate)*

### Areas explored for the first time

- `api/lib/auth.js`, `api/lib/client-auth.js`, `api/lib/redis.js`
- All `api/dashboard/*.js` (auth checks: all gated by `verifySession`)
- All `api/client/*.js` (auth checks: all gated by `verifyClientSession`; `notify.js` and `send-email.js` are admin-gated)
- All `api/cron/*.js` (CRON_SECRET bearer check)
- `api/submit-*.js` (public, rate-limited)
- `thomas.html` rendering functions for Leads, Charleston, Clients, Pipeline

### Open questions for future runs

- The `+ Pipeline` button on quiz rows is currently broken (not just XSS-vulnerable — the attribute is syntactically broken even for benign input). If Thomas denies P0-1 as "already knew about it / low concern," that itself is a signal the Leads workflow isn't used often. Re-check whether to escalate.
- `/thomas` dashboard has no CSP header. Not reported this run — a CSP wouldn't close the inline-handler XSS without rewriting the dashboard, and CLAUDE.md's "no framework, no build step" philosophy suggests inline is intentional. Flag only if a general CSP cleanup becomes in scope.
- `push-subscribe` SSRF is dormant until VAPID is configured. Re-check VAPID status on future runs; escalate if it flips.
