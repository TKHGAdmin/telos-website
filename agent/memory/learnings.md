# Bug Hunter Learnings

Accumulated notes across runs. Keep under 2000 lines.

## 2026-12-24 - First run

### Infrastructure bootstrapped
- Created `agent/memory/`, `agent/reports/`, and `docs/BUG_REPORT_SCHEMA.md`. These did not exist before this run.
- No `decisions.jsonl` history yet, so there is no feedback signal to tune against. Started conservative: two findings only, both verifiable from static reading of the code.

### Project map (so next run doesn't re-derive)
- Static HTML + serverless functions on Vercel. No build step.
- API surface:
  - `api/submit-*.js` - public, rate-limited (10/hr quiz+email, 5/hr CHS).
  - `api/client/*` - session-protected (telos_client_session cookie).
  - `api/dashboard/*` - admin session cookie.
  - `api/cron/*` - CRON_SECRET-guarded.
- Auth helpers: `api/lib/auth.js` (admin HMAC), `api/lib/client-auth.js` (PBKDF2 + HMAC).
- Redis is Upstash via REST (no npm client).

### Patterns worth remembering
- The three `api/submit-*.js` files are the ONLY rate-limited endpoints in the whole API. Any new public write endpoint (e.g. password reset, login, email capture) should follow the same `ratelimit:<name>:<ip>` INCR+EXPIRE pattern.
- `verifyPassword` in `api/lib/auth.js` returns early on length mismatch (acceptable because admin password length is low-entropy to leak; still a nit if ever revisited).
- CLAUDE.md "Known Limitations" explicitly lists: `.html` extensions in internal links, `todayStr()` UTC bug in client dashboard, SW cache version not bumped, tool pages missing main.js. **Do not re-report these.**

### False-positive patterns to avoid
- Shopify descriptionHtml rendered via `innerHTML` in `js/shop.js` - this is admin-controlled content, XSS risk is bounded to the shop owner. Not worth flagging unless Shopify's sanitization changes.
- `document.head.appendChild(rippleStyle)` adds a `<style>` on every page load - harmless and intentional.
- `main.js` applies `overflow:hidden` to every `.btn` for the ripple effect - cosmetic side effect, not a bug.
- Shopify Buy SDK v3 `checkout.*` methods look suspicious because Shopify deprecated the Checkout API in 2024, but the SDK v3 adapters still work via Cart API. Only flag if a live fetch to the shop fails.

### Areas not yet explored
- Blog articles (23 files under `/blog/`) - skipped this run, nothing changed recently.
- Client dashboard inline JS (`client-dashboard.html` is ~278 KB) - only scanned via grep. Deep dive in a future Functional run.
- Push notification flow (`sw.js` + `push-subscribe.js`) - skipped this run.
- Vercel Blob upload type validation (`upload-video.js`) has an OR between content-type and filename extension; not strict but admin-only.

### Open questions for Thomas
- Should rate limits also apply to session-protected endpoints (login, reset-password)? Standard answer is yes; flagged in today's report.
