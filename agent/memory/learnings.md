# Telos Bug Hunter - Accumulated Learnings

Running log of patterns, false-positive traps and codebase conventions
discovered during daily hunts. Keep under 2000 lines; compress older
entries if it grows past that.

---

## Codebase shape (first-pass map)

- Static site at the root (HTML / CSS / vanilla JS), hosted on Vercel.
- Serverless API lives in `api/`:
  - `api/lib/auth.js` - admin session (cookie `telos_dash_session`,
    HMAC-signed, 7 day TTL).
  - `api/lib/client-auth.js` - client session (cookie
    `telos_client_session`, PBKDF2 pw hash, HMAC-signed token).
  - `api/lib/redis.js` - thin Upstash REST client, no npm deps.
- Admin dashboard at `/thomas` (`thomas.html`) - all CSS/JS inline.
- Client PWA at `/client-dashboard` (`client-dashboard.html`) - all
  CSS/JS inline, uses `manifest.json` + service worker `sw.js`.
- Blog at `/blog/*.html` (23 standalone articles).
- Marketing pages (`index`, `pricing`, `chs`, `shop`, `product`,
  `resources`, `privacy`, `terms`, `set-password`, `coaches`,
  `protein-calculator`, `hyrox-predictor`).
- Shared JS at `js/{main,quiz,shop}.js`; shared CSS at `css/style.css?v=16`.

## Conventions worth remembering

- Clean URLs enabled in `vercel.json` - internal links drop `.html`.
- CSS cache busting with `?v=N`; main.js uses `?v=2`.
- CLAUDE.md flags known backlog items; DO NOT re-report:
  - Tool pages (`protein-calculator`, `hyrox-predictor`) missing `main.js`.
  - `.html` extensions in some internal links.
  - `todayStr()` UTC timezone drift in client dashboard streaks.
  - `sw.js` cache version bump (`telos-v1` is stale).
  - Whop iframe on Safari/iOS cookie block.

## False-positive patterns (don't report these again)

- *(none yet)*

## Patterns noticed

- Admin DELETE endpoints (`api/dashboard/clients.js`,
  `api/dashboard/pipeline.js`) only drop the primary record and its
  index entry; they do not clean up reverse-lookup or child keys.
  `clients.js` DELETE especially: orphans `client_email:{email}` and
  all `client_*log:*` / `client_*plan:*` keys. Worth checking every
  CRUD endpoint for similar orphaning.
- Admin auth (`api/lib/auth.js`) uses `timingSafeEqual` for the
  password check (line 58) but `!==` for the session-cookie signature
  comparison (line 27). Client auth is consistent with
  `timingSafeEqual` throughout. The inconsistency is a tell - always
  compare both files when auditing auth.
- Admin-controlled strings (`client.name`, `body.html`, etc.) are
  interpolated into email HTML without escaping in
  `api/client/send-email.js` and `api/cron/engagement-check.js`. Admin
  is trusted today, but assume future admin-impersonation issues might
  reveal this.

## New areas explored

- 2026-12-13: first-run sweep across `api/`, `js/`, the dashboard
  HTML, service worker and vercel.json.
