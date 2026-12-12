# Telos Bug Hunter - Learnings

## Codebase overview (established Day 1)

- Pure HTML/CSS/JS static site + Vercel serverless functions. No framework.
- Node.js API handlers under `api/` use CommonJS. Upstash Redis REST client in `api/lib/redis.js`.
- Two auth systems: admin (`api/lib/auth.js`, 2-part token, SameSite=Strict) and client (`api/lib/client-auth.js`, 3-part token with clientId, SameSite=None;Partitioned for Whop iframe).
- Two cron jobs defined in `vercel.json`: weekly-summary (Mon 2pm UTC), engagement-check (daily 3pm UTC).
- Redis keys follow a strict naming pattern documented in CLAUDE.md. Many ZSET indexes per client.
- Known pre-existing backlog from April 2026 bug crawl (commit 7fa38ff): tool pages missing main.js, .html in internal links, todayStr() UTC timezone bug, SW cache version bump needed. Do NOT re-report these.

## Patterns worth watching

- `x-forwarded-for` is used directly as rate-limit key in several public endpoints. On Vercel, the leftmost IP is set by edge, but the header is a chain and the raw string varies with proxies. Possible but low-severity bypass vector; skip unless strongly exploitable.
- Resend emails are composed as raw HTML string concatenation with `client.name` interpolated. Admin-authored names are trusted but worth noting if name ever becomes client-editable.
- API DELETE handlers rarely cascade - orphaned secondary indexes (`client_email:`, `client_dailylogs_index:`, etc.) are a recurring risk when a client record is removed.
- Cron reminder/engagement emails have no last-sent dedupe. Any time you see a cron that emails on a condition, check whether it tracks previous-send state.
- `Math.max(1, Math.min(5, parseInt(v, 10) || 0))` idiom in `daily-log.js` can't accept 0 as a legitimate value - a design choice, but worth noting if clients ever need to clear a field.

## Known false-positive patterns to avoid

- Hardcoded Supabase anon key in `set-password.html` is NOT a secret - anon keys are intentionally public and gated by RLS. Do not report.
- Hardcoded Vercel PROJECT_ID in `api/dashboard/analytics.js` is public and not sensitive.
- `telosfitnessllc@gmail.com` in Open Food Facts User-Agent is the business public email and required by their API ToS.
- `sk-` regex matches hit `ffs-task-...` CSS class names in `client-dashboard.html`. Scope secret patterns more tightly next time.
- CLAUDE.md "Known Limitations" section already documents Whop iframe cookie issue, bug crawl backlog items, etc. Check it before reporting.

## Setup notes

- `docs/BUG_REPORT_SCHEMA.md` did not exist on Day 1. I wrote the report in a stable Markdown-with-YAML-frontmatter shape that should be parse-friendly: `id`, `severity`, `title`, `file`, `line`, `evidence`, `repro`, `fix`. If a canonical schema gets added later, migrate past reports.
- `agent/` directory was not pre-created; I bootstrapped `agent/memory/` and `agent/reports/`.
- No per-report IDs exist yet - I'm using `YYYY-MM-DD-NN` (e.g. `2026-12-12-01`) so `decisions.jsonl` has stable references.

## Focus rotation

Day 0 (today): functional - prioritized to find hard, concrete bugs to earn early trust.
Day 1: visual-ux.
Day 2: performance.
Day 3: security.
