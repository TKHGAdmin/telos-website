# Telos Bug Hunter - Learnings

Accumulated knowledge about the Telos Fitness web platform, patterns to trust, and false-positive signatures to avoid. Keep under 2000 lines; summarize older entries when it grows.

## Codebase shape (first-pass map)

- Static HTML + vanilla JS + Vercel serverless functions. No framework, no build step.
- Public pages: index, pricing, chs, protein-calculator, hyrox-predictor, resources, privacy, terms, set-password, shop, product, coaches, blog/*.
- Self-contained dashboards: thomas.html (admin), client-dashboard.html (client PWA). Neither loads css/style.css or js/main.js - all CSS/JS inline.
- API routes under api/. Admin cookie `telos_dash_session` (SameSite=Strict). Client cookie `telos_client_session` (SameSite=None; Partitioned for iframe).
- Data store: Upstash Redis via REST (no npm deps). Key schemas documented in CLAUDE.md.
- Cron: Monday 14:00 UTC weekly-summary, daily 15:00 UTC engagement-check. Both require CRON_SECRET + RESEND_API_KEY.

## Known pre-existing issues (already in CLAUDE.md backlog - DO NOT re-report unless scope changes)

- `todayStr()` in client-dashboard.html uses `new Date().toISOString().split('T')[0]` which is UTC, not local. Affects streaks, resets, and date keys for users >= UTC-5 past 7pm local. Flagged April 2026.
- Tool pages (protein-calculator.html, hyrox-predictor.html) are missing `js/main.js` - nav/hamburger behavior degraded there.
- Internal links across pages still carry `.html` extensions (vercel.json cleanUrls redirects them, so pages still load, just with an extra 308).
- Service worker CACHE_NAME is still `telos-v1`; no bump has happened despite CSS and HTML updates. Stale assets served until users clear the SW.
- Whop iframe login does not work on Safari/iOS (third-party cookie block, out of scope for a repo fix).

## Patterns to trust (do NOT flag as bugs)

- `req.headers['x-forwarded-for']` as rate-limit key: Vercel appends its own hop, giving a consistent "client, proxy" string per real client. Not perfectly dedup'd across proxies but intentional.
- `escapeHtml` helper in js/shop.js uses `document.createElement('div') + textContent + innerHTML`. Standard and correct.
- Supabase anon key embedded in set-password.html client JS is by design - anon keys are public and scoped by RLS on the backend.
- Email templates interpolate `client.name` without HTML escaping. Names are set only by Thomas through the admin dashboard; no untrusted input path.
- Verify-password length check before `timingSafeEqual` leaks length. For a single admin password this is accepted - length check prevents timingSafeEqual from throwing on mismatched buffers.
- `pricing.html` shows Quiz overlay before prices; localStorage key `telosQuizCompleted` persists that. Intentional gating.

## Running notes

- 2026-12-29 (run 1, focus: functional)
  - Bootstrapped missing agent scaffolding (agent/memory/, agent/reports/) this run; the scheduled task referenced files that did not yet exist. Report explains.
  - Found two real functional bugs: daily engagement-email loop (no dedup) and weekly streak starts-at-today-UTC collapse. Both in api/cron/*.
  - Pricing-toggle on coaches.html correctly skips the Custom "Club" tier (no .price class). Not a bug.
  - Supabase anon key in set-password.html is expected behavior - noted here so future runs don't flag it.
