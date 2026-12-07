# Telos Bug Hunter — Accumulated Learnings

Updated: 2026-12-07

## Repo map (for faster orientation on future runs)

- Static site (pure HTML/CSS/JS, no framework, no build step) on Vercel
- Serverless functions under `api/` — some public, some admin-auth, some client-auth, some cron
- Rate-limiting pattern (used in 3 of 4 public submit endpoints): Redis `INCR` + `EXPIRE 3600`, cap 5/hr per IP
  - Present: `api/submit-chs-application.js`, `api/submit-email.js`, `api/submit-quiz.js`
  - **Missing (bug)**: `api/client/reset-password.js` — public POST that triggers Resend emails
- Admin-only email sender at `api/client/send-email.js` (verifySession)
- Admin dashboard (`/thomas`) and client portal (`/client-dashboard`) are self-contained — do NOT load `main.js` or `style.css`
- Fresh code (October–December 2026): `/coaches`, `/shop`, `/product`, `/set-password`
- Blog pages live in `/blog/` with `../` prefix on shared assets; all on CSS `?v=16` as of this run

## Patterns worth repeat-checking

- **Cron job email dedup**: cron jobs that email clients should carry a "last sent" marker so inactive-user reminders don't fire every day until the user logs in
- **"Streak from today" bug class**: when a cron runs in the morning (before users have logged), any streak calculator that starts at `d=0` (today) and breaks on first missing day will always report streak=0
- **Clean URL discipline**: CLAUDE.md requires internal links without `.html`; `index.html` is still used literally in several nav/footer/logo links. Not broken (Vercel serves `/index.html` for both) but violates convention and spreads
- **HTML in admin-set email templates**: `client.name` is interpolated into email HTML without escaping in `send-email.js`, `reset-password.js`, `weekly-summary.js`. Admin-sourced, so low risk, but worth noting

## False-positive patterns to avoid

(none yet — this is run #1)

## Areas explored this run

- All of `api/client/*` and `api/cron/*` for auth + rate-limit coverage
- `js/shop.js` (Shopify Buy SDK integration, cart flow)
- `coaches.html` (scroll-scene JS, cost calculator)
- `set-password.html` (Supabase auth landing)
- Cross-page CSS versioning and internal-link conventions

## Areas not yet explored (TODO for future runs)

- `thomas.html` (160KB admin dashboard — huge surface)
- `client-dashboard.html` (278KB PWA — huge surface)
- Blog articles for stale/dead links
- `sw.js` service worker cache/notification behavior
- Vercel Blob video upload flow
- Dashboard analytics proxy
- Push notification subscribe/unsubscribe flow
