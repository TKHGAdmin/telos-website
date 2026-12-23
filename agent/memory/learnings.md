# Telos Bug Hunter — Learnings

Running log of patterns and false-positive traps the agent notices across runs.
Compress entries older than 90 days once this file passes 2000 lines.

---

## 2026-12-23 (first run)

### Codebase patterns

- **Cron jobs count today's absent data as "zero".** Both `weekly-summary.js` and `engagement-check.js` iterate `for (d = 0; d < N; d++)` over `new Date(now - d*86400000)`, with `d=0` = today. Any logic that assumes today's log exists will misreport on morning cron runs — check these before flagging per-day scoring.
- **`todayStr()` in client-dashboard.html uses UTC** (`new Date().toISOString().split('T')[0]`). Known; CLAUDE.md lists it as pending. Any streak/same-day comparison in the client dashboard inherits this.
- **Two auth modules, two timing-safety postures.** `api/lib/auth.js` (admin) uses `!==` on HMAC hex strings; `api/lib/client-auth.js` (client) uses `crypto.timingSafeEqual` on buffers. When comparing the two, assume the admin module is the older, less-updated one.
- **Admin surface = single-user, Thomas-only.** Admin-entered strings (client name, notes, mindset content) land in emails and the client portal without HTML escaping. Not a user-reachable injection path — triage out unless a flow lets a non-admin inject.
- **Shopify-sourced HTML** (`product.descriptionHtml` in `js/shop.js`) is assigned via `innerHTML`. Merchant-controlled → trusted. Don't flag as XSS.
- **Open Food Facts proxy** (`api/client/food-search.js`) needs no key — don't flag "missing API key" on that route.

### False-positive patterns to avoid

- "P1-P3 backlog" items listed in CLAUDE.md ("Known Limitations"): tool pages missing main.js, `.html` extensions in internal links, `todayStr()` UTC bug, SW cache name bump. These are known, tracked, and should not be re-reported.
- `req.body` destructuring without a null guard inside a `try/catch` — technically a code-smell, but it only produces a shaped-500 instead of a shaped-400. Low signal; don't pad reports with it.
- Email enumeration timing on `reset-password.js` — mitigated by Resend rate limiting upstream and by the "always return 200" response shape. Not worth a finding.
- Service worker cache strategy comments ("could be improved") are style. Don't flag.

### Repo areas explored

- `api/lib/*` — both auth modules, redis wrapper
- `api/cron/*` — both weekly-summary and engagement-check
- `api/submit-*.js` — quiz, email, chs-application
- `api/client/login.js`, `api/client/reset-password.js`, `api/client/daily-log.js`
- `api/dashboard/login.js`
- `sw.js`, `vercel.json`, `manifest.json`, `package.json`
- `js/quiz.js`, `js/shop.js` (quick grep pass)

### Not yet explored (candidates for future focus runs)

- `js/main.js` (shared JS behavior)
- `client-dashboard.html` inline JS past line ~3800 (training/nutrition flows)
- `thomas.html` admin dashboard inline JS
- `blog/*.html` (23 articles — likely stable, low-priority)
- `images/` (bundle size, unoptimized assets for Perf focus day)
