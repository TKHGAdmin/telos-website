# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Patterns observed, false positives to avoid, codebase areas explored.

## Codebase shape (session 1)
- Pure HTML/CSS/JS, no framework. Vercel serverless functions in `api/`.
- Admin auth: HMAC-signed cookie `telos_dash_session` via `api/lib/auth.js`
- Client auth: PBKDF2 + HMAC-signed cookie `telos_client_session` (3-part token) via `api/lib/client-auth.js`
- Redis via Upstash REST client (no npm deps) in `api/lib/redis.js`
- Admin dashboard (thomas.html) and client dashboard are self-contained (inline CSS/JS, do NOT load main.js or style.css)

## Known backlog items (per CLAUDE.md - do NOT re-report)
- `todayStr()` UTC timezone bug in client dashboard streaks
- Tool pages missing main.js
- `.html` extensions in internal links (vercel cleanUrls handles externally, but internal still works)
- SW cache version bump needed
- Whop iframe on Safari/iOS: third-party cookies blocked (documented limitation)

## False-positive patterns to avoid
- Deprecated SVG icon files (telos-icon-192.svg, telos-icon-512.svg) are documented as safe-to-delete, don't report
- `?v=16` cache busters are intentional; don't flag as missing versioning
- `SameSite=None` + `Partitioned` on client cookie is intentional for Whop iframe

## Patterns noticed
- **Sorted-set score drift on edits** — Several admin endpoints write a Redis sorted-set score from a field on POST (e.g., `adspend_index` scored by `date`, `content_index` scored by `scheduledDate`, `leads_index` scored by `createdAt`) but do not re-`ZADD` on PUT when that field changes. For `adspend_index` this is a real bug (revenue.js uses `ZRANGEBYSCORE` by month). For `content_index` it's masked because content.js re-sorts in-memory in GET. **Rule of thumb:** when auditing a PUT endpoint, check whether any field being updated is the sorted-set score in the corresponding `*_index`, and whether any reader uses `ZRANGEBYSCORE`/`ZRANGE` to range by that score. Other admin PUTs to audit next time with this pattern: `api/dashboard/pipeline.js`, `clients.js`, `chs-applications.js`.
- `revenue.js` computes `monthlyAdSpend` via `ZRANGEBYSCORE adspend_index monthStart +inf` — this is one of the few callers that actually relies on the score being accurate.

## Codebase areas explored (session 1)
- All public submission endpoints and rate-limit logic
- Admin + client auth libs end-to-end
- All client portal API handlers (logs, 545, training, nutrition, supplements, activity, modules)
- Most admin API handlers (adspend, revenue, clients, pipeline, content, chs-applications, modules, analytics, upload-video)
- `js/quiz.js`, `js/main.js`, `set-password.html`, `vercel.json`
