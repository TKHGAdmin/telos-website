# Telos Bug Hunter - Accumulated Learnings

This file accumulates patterns, gotchas, and false-positive filters learned across runs.

---

## Run index

- **2026-12-28** (first run, Functional focus): Bootstrap. Scaffolding did not exist before this run; created `agent/memory/` and `agent/reports/`. No prior decisions to learn from. Reported 5 bugs (1 P1 weekly-summary streak, 2 P2 quiz/dup-email, 1 P2 admin timing-safe, 1 P3 Instagram handle).

## Codebase shape (as of 2026-12-28)

- Pure static HTML + Vercel serverless functions. No build step.
- 23 API endpoints under `api/client/*` (require client session cookie)
- 17 endpoints under `api/dashboard/*` (require admin session cookie)
- 3 public endpoints: `submit-quiz`, `submit-email`, `submit-chs-application`
- 2 cron endpoints under `api/cron/*` (CRON_SECRET required)
- Shared auth libs in `api/lib/auth.js` (admin) and `api/lib/client-auth.js` (client)
- Redis via Upstash (`api/lib/redis.js`) - no npm deps
- Frontend JS: `js/main.js`, `js/quiz.js`, `js/shop.js`
- Several newer HTML pages not listed in CLAUDE.md: `coaches.html`, `product.html`, `shop.html`, `set-password.html`

## Known areas to re-check in future runs

- Pricing-page gating + `telosQuizCompleted` localStorage flow
- Client auth cookie format (`{clientId}.{expiry}.{signature}` - 3 parts)
- Admin auth cookie (`telos_dash_session`, 2 parts)
- Redis key conventions: `client:*`, `client_*:{clientId}[:{date}]`, ZSET indexes
- Push notification VAPID config (optional env)
- Open Food Facts proxy (no API key)

## Non-bugs (filters)

- Em dashes: project rule bans them in content but the linter is manual; do NOT report unless user-facing copy changes semantics.
- Inline CSS in `thomas.html` and `client-dashboard.html`: intentional per CLAUDE.md.
- Tool pages (`protein-calculator`, `hyrox-predictor`) not loading `main.js`: documented P1-P3 backlog from April 2026 bug crawl - do NOT re-flag without new evidence.
- `.html` extensions in internal links: same documented backlog.
- `todayStr()` UTC timezone bug in client-dashboard: same documented backlog.
- SW cache name `telos-v1`: same documented backlog; staleness risk, not correctness.
- CSS cache busting `?v=16`: version only bumps when `style.css` changes. All 28 public pages are synced to v=16 (verified 2026-12-28).
- `main.js?v=2` on marketing pages. Consistent across all 28 pages that load it.
- `coaches.html` has its own CSS/fonts and intentionally doesn't use shared `css/style.css` or `js/main.js`. Treat as a standalone landing page.
- Shopify Storefront token in `js/shop.js` is public-by-design, not a secret.
- Supabase anon key in `set-password.html` is public-by-design.
- `User-Agent: TelosFitness/1.0 (telosfitnessllc@gmail.com)` in `food-search.js` is the Open Food Facts API convention - not a leak.

## False-positive patterns to avoid

(None yet - will populate from decisions.jsonl denials.)

## Open questions for Thomas (surface in future reports if relevant)

- Is the old blog bug-crawl backlog (todayStr UTC timezone, SW cache bump, etc.) still intended as a backlog or should it be closed?
- Which Instagram handle is canonical: `@telos_fitness` (CLAUDE.md, footers) or `@telosathleticclub` (nav icon on index.html)? One should be unified.
- Is `docs/BUG_REPORT_SCHEMA.md` intended to exist? The system prompt references it as the parser contract, but no `docs/` directory is in the repo. Current reports use a schema inferred from the prompt.

## Patterns worth probing in future runs

- **Client lifecycle integrity**: deletions in `clients.js` only remove 2 of 10+ related Redis keys for a client. Worth checking if other admin DELETEs (modules, chs-applications) have the same partial-delete pattern.
- **Event-listener accumulation**: `js/quiz.js` adds listeners on re-entry. Scan `js/main.js` and other inline scripts for the same anti-pattern (addEventListener in a function that may be called multiple times).
- **UTC-vs-local timezone handling**: crons compute "today" in UTC, client dashboard mixes UTC and local. Streak/execution-score math across `weekly-summary.js`, `engagement-check.js`, and `client-dashboard.html` should be audited together next time Functional comes up.
- **`client_email` lookup consistency**: only written on portal-enable; absent on create and not deleted on delete. Related: `client_email` key never gets an `EXISTS` cross-check against `clients_index`.
- **`req.body` guards**: most POST handlers don't check that `req.body` exists before destructuring. Minor - try/catch catches the TypeError - but a 400 is more informative than a 500.
