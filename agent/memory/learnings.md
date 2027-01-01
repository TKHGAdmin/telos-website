# Telos Bug Hunter - Learnings

Accumulated notes from past runs. Keep under 2000 lines; compress older entries into summaries once that limit approaches.

## Codebase map (first-pass, 2027-01-01)

- **Public marketing pages**: `index.html`, `pricing.html`, `chs.html`, `shop.html`, `product.html`, `set-password.html`, `coaches.html`, `protein-calculator.html`, `hyrox-predictor.html`, `resources.html`, `privacy.html`, `terms.html`, plus 23 blog posts under `blog/`. All load `css/style.css?v=16` and `js/main.js` (version varies: some `?v=2`, some bare).
- **Dashboards (self-contained, no shared CSS/JS)**: `thomas.html` (admin), `client-dashboard.html` (PWA).
- **Public API (unauthenticated)**: `api/submit-quiz.js`, `api/submit-email.js`, `api/submit-chs-application.js`. All POST-only, all write to Upstash Redis, all use the same rate-limit pattern keyed on `req.headers['x-forwarded-for']`.
- **Admin API**: `api/dashboard/*` - all gated by `verifySession` (HMAC-signed cookie).
- **Client API**: `api/client/*` - all gated by `verifyClientSession` cookie.
- **Crons**: weekly-summary (Mon 14 UTC), engagement-check (daily 15 UTC). Require `CRON_SECRET`.
- **Third-party libs**: Shopify Buy SDK v3 UMD, Supabase JS v2 (for set-password), Upstash Redis REST (no npm), @vercel/blob.
- **Newer additions not in CLAUDE.md's project-structure block**: `coaches.html`, `product.html`, `shop.html`, `set-password.html`. CLAUDE.md is out of date with the tree.

## Established false-positive patterns

_(None yet - populate as denials come in via `decisions.jsonl`.)_

## Known limitations (from CLAUDE.md, do NOT re-report)

- Whop iframe on Safari/iOS blocks third-party cookies - client portal login fails there. Documented, has a planned token-based fix.
- Service-worker cache name is still `telos-v1`; CLAUDE.md flags it under "Known Limitations" as pending.
- `todayStr()` UTC timezone issue in client dashboard streaks - documented in commit 7fa38ff's plan.
- Some tool pages missing `main.js` script tag - documented.
- Old `telos-icon-192.svg` and `telos-icon-512.svg` files are deprecated, no longer referenced.

## Patterns worth re-checking later

- **Rate-limit IP spoofing**: The `x-forwarded-for` pattern repeats across every public submit endpoint. Worth a second look at login/client endpoints too.
- **Username enumeration via divergent 401 strings**: Look for the anti-pattern anywhere a credential gate returns reason text.
- **Orphan navigation**: `coaches.html` has no nav link back to the main site. Watch for the same thing on any other standalone landing page added later (one-page ad landing, etc.).
- **Shopify Buy SDK v3 is on the legacy Checkout API**: Shopify is migrating to the Cart API. Watch for deprecation warnings in future runs; not yet breaking.
- **Mobile-menu cart button inside shop.html**: Opens the cart drawer but does not close the mobile menu first; worth a look during a Visual/UX rotation.

## Areas not yet explored

- `client-dashboard.html` (huge self-contained file; only skimmed)
- `thomas.html` (huge self-contained file; not explored)
- `blog/*.html` (23 articles; not explored)
- `js/main.js` internals - nav/hamburger/scroll behaviour
- `js/quiz.js` - quiz logic
- Supabase config & auth flow (referenced only by `set-password.html`)

## Environment notes

- Project has only one npm dependency (`@vercel/blob`). No build step - pure static HTML + Vercel functions. `npm test`, `npm audit`, `tsc --noEmit` are all non-applicable.
- No lint/format tooling in-repo.
- Live production URL: https://www.telosathleticclub.com
