# Telos Bug Hunter - Accumulated Learnings

_Append new entries at the bottom. Keep under 2000 lines; compress older notes into
summaries once the file grows._

## Architecture map (initial)

- Pure HTML/CSS/JS static site + Vercel serverless functions. No framework, no build.
- Redis (Upstash) is the only data store. Keys follow strict `type:id` or
  `type:clientId:date` patterns documented in CLAUDE.md.
- Two auth systems: admin (`telos_dash_session`, HMAC-signed, 2-part cookie) and
  client (`telos_client_session`, HMAC-signed, 3-part cookie, PBKDF2 passwords).
- `api/lib/redis.js` is a REST wrapper over Upstash with no library deps.
- Service worker (`sw.js`) caches static assets under `telos-v1`. Cache name is
  never bumped - known P2 item from the project's own backlog (CLAUDE.md).
- Dashboard page (`thomas.html`) and client portal (`client-dashboard.html`) are
  fully self-contained - no shared CSS/JS.

## Known backlog items (from CLAUDE.md, do not re-report)

- Tool pages (`protein-calculator.html`, `hyrox-predictor.html`) do not load
  `main.js` - hamburger nav does not work there. Known P1-P3 item.
- Blog pages use `../index.html#...` instead of `../index#...` in nav links.
  Known P1-P3 item.
- `todayStr()` UTC timezone bug in client dashboard streaks. Known.
- `sw.js` cache name never bumped. Known.
- Whop iframe on Safari/iOS: third-party cookies blocked, no login possible.
  Known limitation.

## False-positive patterns to avoid

- The Shopify Storefront token in `js/shop.js` is public by design (Storefront
  API tokens are intended to be exposed client-side). Not a secret leak.
- `set-password.html` uses the Supabase anon key - also public by design.
- Blog pages linking to `../index.html#faq` etc. are the documented backlog item,
  not a new finding.
- `main.js?v=2` / `style.css?v=16` are the current versioning scheme. Not a bug
  just because they differ.

## Day-1 learnings (2026-12-06, Functional focus)

- `client_email:{email}` lookup in Redis is written by `api/dashboard/client-portal.js`
  on portal-enable and cleared on portal-disable or email-change-while-enabled.
  It is NOT cleared on `clients.js` DELETE. This creates an orphan key that
  blocks recreating a client with the same email. Shipped today as the first
  real finding.
- `verifyPassword()` in `api/lib/auth.js` filters by JavaScript `string.length`
  but then compares UTF-8 `Buffer`s - a request with multi-byte UTF-8 characters
  of equal character count but unequal byte count will pass the length check and
  crash in `crypto.timingSafeEqual`. The handler has no try/catch, so it surfaces
  as a 500 instead of a 401. Low-impact (admin-only, rare keystroke) but real.
- Multiple handlers destructure `req.body` without a `req.body || {}` fallback;
  the chs and chs-admin endpoints already use the fallback and should be the
  template. Noted but not reported this run.

## Open hypotheses to check on future runs

- The DELETE handler in `clients.js` also does not clean up per-client Redis
  data (training logs, nutrition logs, 545 data, etc.). This is likely
  intentional (preserves history / allows undo) but worth asking Thomas.
- The pricing-page gate relies solely on a localStorage flag
  (`telosQuizCompleted`). Clearing it, incognito, or visiting from a different
  device all bypass the gate. May be intentional UX (not a hard paywall).
- `coaches.html` is fully self-contained and does not use shared CSS/JS -
  future visual drift between this page and the rest of the site is likely.
