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
