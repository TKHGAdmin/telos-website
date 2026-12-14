# Telos Bug Hunter — Learnings

Accumulated knowledge about the Telos Fitness web platform, how to hunt it, and what Thomas cares about. Append new entries at the bottom under a dated heading.

---

## 2026-12-14 — Bootstrap run

### Infrastructure notes
- `agent/` directory did not exist before this run. Bootstrapped `agent/memory/` and `agent/reports/`.
- There is no `docs/BUG_REPORT_SCHEMA.md` committed. Using a conservative inline schema in each report: Metadata header → one `## Bug N — [P?] title` per finding, with `**File / Lines**`, `**Steps / Repro**`, `**Expected**`, `**Actual**`, `**Why it matters**`, `**Suggested fix**`. If Thomas wants a different format, the schema file can be committed and future reports will follow it.
- `CLAUDE.md` documents the project thoroughly; it's the best orientation shortcut each run. Re-read it first.
- Known-and-tracked backlog items (do NOT re-flag unless new evidence):
  - `todayStr()` UTC timezone bug in client dashboard streak logic (frontend, client-dashboard.html:1840).
  - Whop iframe / Safari third-party cookie limitation for client portal login on iOS.
  - Tool pages missing `main.js` (per CLAUDE.md "Bug crawl P1-P3 backlog").
  - `.html` extensions in some internal links.
  - Service worker cache version bump pending.

### Codebase shape (functional focus)
- All API endpoints are Node serverless under `api/`. Shared helpers in `api/lib/`:
  - `auth.js` — admin cookie (`telos_dash_session`), HMAC, timing-safe password compare, token signature compared with `!==` (not timing-safe — flag under security focus).
  - `client-auth.js` — client cookie (`telos_client_session`), PBKDF2-sha512 100k, 7-day expiry, `SameSite=None; Partitioned` for Whop iframe.
  - `redis.js` — Upstash REST wrapper.
- Public submission endpoints (`submit-quiz`, `submit-email`, `submit-chs-application`) all use the same pattern: per-IP rate limit via `INCR` + `EXPIRE` on first hit. Keys: `ratelimit:quiz:`, `ratelimit:email:`, `ratelimit:chs:`. CHS is 5/hr, quiz and email are 10/hr.
- Admin endpoints all call `verifySession(req)` from `auth.js`.
- Client endpoints all call `verifyClientSession(req)` from `client-auth.js`.
- Cron endpoints (`weekly-summary`, `engagement-check`) verify `CRON_SECRET` via Bearer header. Fail closed when secret missing.

### Patterns worth watching
- **UTC dates vs client timezone**: Many endpoints use `new Date().toISOString().split('T')[0]` for "today". Frontend uses the same (`todayStr()`). This is the known timezone-skew bug — avoid re-flagging unless a new angle appears.
- **`.split('.')` on session tokens**: Both auth libs rely on token shape (`clientId.expires.signature` or `expires.signature`). clientId is always numeric in practice (Redis `INCR`), so no injection; the length check before `timingSafeEqual` mitigates malformed signatures.
- **Resend emails inline HTML built via string concat**: `client.name` is interpolated into templates in `reset-password.js`, `engagement-check.js`, `weekly-summary.js`, `send-email.js`. Names are admin-set only, so XSS risk is minimal, but the surface exists — note for a future security run.
- **Email lookup lifecycle**: `client_email:{normalizedEmail}` is created in `client-portal.js` POST and deleted when portal is disabled. It is NOT deleted when the client record is deleted (see 2026-12-14 Bug #2).
- **Cron `weekly-summary.js`**: Streak counter starts at `d=0` (today UTC) — see 2026-12-14 Bug #1.
- **Nutrition/activity/supplement/training logs**: All use the same shape — `client_<kind>_log:{clientId}:{YYYY-MM-DD}` plus a ZSET index at `client_<kind>_logs_index:{clientId}` scored by `new Date(date).getTime()`. Consistent across endpoints.

### False-positive heuristics (apply before reporting)
- Don't report an "HTML injection" sourced from an admin-only field unless the target email is sent to a non-admin.
- Don't report rate-limit bucketing issues based on `x-forwarded-for` string shape — Vercel sets a stable value.
- Don't report `parseInt(x) || 0` clamp quirks that only matter if someone sends negative/zero through the UI deliberately.
- The known `todayStr()` UTC bug is in the backlog. Do not re-file.

### Open questions for Thomas
- Is daily email cadence in `engagement-check.js` intentional? A client inactive 30 days gets ~28 daily "we miss you" emails with no cooldown or escalation. If intentional, note it as design; if not, worth a P2 finding on a future run.
- Is there a `docs/BUG_REPORT_SCHEMA.md` elsewhere? If so, mount it before the next run.
