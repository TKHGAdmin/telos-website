# Telos Bug Hunter - Learnings

Accumulated knowledge from past runs. Patterns, false-positives, areas explored.

## 2026-12-21 - Bootstrap run

### Infrastructure state at first run
- `agent/memory/` and `agent/reports/` did not exist at the start of this run and were created here.
- `docs/BUG_REPORT_SCHEMA.md` does not exist. The first report uses an inferred schema; a future commit to the repo should add the schema doc (that is an application/repo change, outside this agent's write scope).
- No `run.py` orchestrator was observed. The report is written to the expected path; any email delivery wiring will need to be set up separately. This run also sends a direct push notification so Thomas gets the findings.

### Areas explored
- `/api/` - serverless functions (admin dashboard, client portal, cron, submit endpoints)
- `/api/lib/auth.js` and `/api/lib/client-auth.js` - admin and client session auth
- `/api/cron/weekly-summary.js` and `/api/cron/engagement-check.js` - scheduled emails
- `/js/main.js`, `/js/quiz.js`, `/js/shop.js` - shared client-side logic
- `index.html`, `pricing.html`, `product.html`, `shop.html`, `chs.html`, `coaches.html`, `set-password.html` - top-level pages
- `thomas.html` and `client-dashboard.html` - self-contained dashboards (not fully read; noted for future runs)

### Patterns worth remembering
- **CLAUDE.md is a trusted inventory.** It lists env vars, Redis keys, API routes, the CSS cache-busting convention (`?v=16`), and known limitations. Diff from CLAUDE.md is a high-signal starting point.
- **"Known Limitations" section in CLAUDE.md is a dedup list.** Anything called out there (Whop iframe on Safari, tool pages missing main.js, `.html` extensions in internal links, `todayStr()` UTC timezone bug, SW cache name bump) is already known - do not re-report as new.
- **Admin dashboard and client dashboard are self-contained** (all CSS/JS inline, do NOT load main.js). Do not flag "missing main.js" on `thomas.html` or `client-dashboard.html`.
- **Coaches page (`coaches.html`) is also self-contained** with its own nav/styles. Does not use the shared nav or `main.js`. Do not flag missing nav patterns.
- **Shopify variant IDs look like `gid://shopify/ProductVariant/...` base64-ish strings.** They do not contain single quotes, so the inline `onclick="addToCart(this, '${variant.id}')"` pattern in `js/shop.js:291` is not exploitable in practice - but it is fragile. Noted, not reporting unless a real vector appears.
- **The streak counter in `api/cron/weekly-summary.js:86-90` starts from today.** Reported today as P2. If Thomas denies this finding, treat future "streak starts today" signals as noise.
- **`api/lib/auth.js` uses non-timing-safe string compare on the admin session cookie signature** (line 27), while its sibling `client-auth.js` uses `crypto.timingSafeEqual`. Reported today as P2 security. If denied, this is a known accepted-risk pattern.

### False-positive patterns to avoid
- (empty - no denials yet)

### Open questions / ambiguity
- Several pages (chs, pricing, product, resources, shop) omit the "Execution Score Quiz" item from their Tools dropdown that index/privacy/set-password/terms include. Could be intentional (quiz lives inline on home + pricing). Mentioned as a nit in today's report. Watch for Thomas's call.
- `js/main.js` loads as `main.js?v=2` on 8 pages but `chs.html` uses bare `main.js` (no version). Low-impact; not reported.
