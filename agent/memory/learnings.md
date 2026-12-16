# Telos Bug Hunter — Learnings

Accumulated knowledge across runs. Patterns that work, patterns to avoid.

## Codebase shape
- Pure static HTML/CSS/JS, no build step. API is Vercel serverless functions in `api/`.
- Admin dashboard at `/thomas`, client dashboard at `/client-dashboard` — both self-contained (no shared CSS/JS).
- Redis (Upstash) is the data store. Key patterns documented in CLAUDE.md.
- `docs/BUG_REPORT_SCHEMA.md` is referenced in the agent prompt but does not exist yet. Using a conservative Markdown structure meanwhile.
- Pages not documented in CLAUDE.md as of 2026-12-16: `shop.html`, `product.html`, `coaches.html`, `set-password.html`. Documentation drift, not a bug.

## Known P1-P3 backlog (per CLAUDE.md, April 2026 bug crawl — do NOT re-report)
- Tool pages missing main.js
- `.html` extensions in internal links
- `todayStr()` UTC timezone bug in client dashboard streaks
- SW cache version bump needed

## False-positive patterns to avoid
- Reporting code style preferences as bugs.
- Flagging documented limitations (e.g. Whop iframe Safari cookies) as new bugs — CLAUDE.md lists these.
- Treating missing optional env vars (VERCEL_API_TOKEN, VAPID_*, BLOB_READ_WRITE_TOKEN) as misconfigurations — they are documented optional.

## First-run note
- 2026-12-16: Inaugural run. Started with Functional focus to produce a precise, verifiable first report and establish trust.

## 2026-12-16 run — patterns noticed
- Redis key lifecycle for `client_email:*` is managed in two files (`dashboard/clients.js` and `dashboard/client-portal.js`); none of the three write paths are in sync. Watch for this split-ownership pattern elsewhere — any key that CLAUDE.md says is "unique enforced" but is written from more than one handler is suspect.
- Cron handlers (`engagement-check.js`, `weekly-summary.js`) lack idempotency / cooldown keys. When a Visual or Security rotation revisits cron, check the other cron for similar re-send loops.
- Admin dashboard CRUD modules (`dashboard/*.js`) accept arrays without content validation (empty `tierAccess` saved cleanly). Next Functional pass: scan every POST/PUT for arrays or enums that have no minLength / allowed-value check.
- `verifyToken` uses non-constant-time compare while `verifyPassword` in the same file uses `timingSafeEqual`. Flagging inconsistency inside a single file is a strong signal of oversight vs. intent. Use that heuristic next time.
- Push notifications are scaffolded end-to-end but no front-end code calls `pushManager.subscribe()`. Did not report (may be intentional pre-launch), but hold for next rotation — if VAPID keys are set in prod env, feature is misconfigured; if unset, scaffolding is dead code.
- Service worker fetch handler caches every cross-origin GET indiscriminately. Did not report (P3, non-urgent), hold for a Performance rotation.
