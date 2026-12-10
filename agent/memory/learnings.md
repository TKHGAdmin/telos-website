# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Append new entries at the bottom. Keep under 2000 lines; compress old entries if it grows.

## 2026-12-10 - Bootstrap run

### Repo layout observations

- Pure HTML/CSS/JS, no framework, no build step. Vercel static + serverless. All `api/**/*.js` are Node.js CommonJS modules.
- `thomas.html` and `client-dashboard.html` are self-contained (inline CSS/JS). Very large files (160KB and 278KB). Hard to grep end-to-end; search by pattern.
- Blog articles (23) all share the same nav/footer skeleton. Any pattern-level bug in nav will affect all 23.
- Known P1-P3 backlog documented in CLAUDE.md:
  - Tool pages missing main.js
  - `.html` extensions in internal links (blog articles use `../index.html`)
  - `todayStr()` UTC timezone bug in client dashboard streaks
  - SW cache version bump needed

### False-positive patterns to AVOID in future reports

- **Shopify Storefront token in js/shop.js** (`c18766911a02794c7e00f4b7d98aea1b`): INTENDED to be public. Shopify Storefront API tokens are designed for client-side use. Do NOT flag as "exposed secret."
- **Blog article `../index.html` links**: already in the known backlog (CLAUDE.md "Known Limitations"). Do not re-flag.
- **Tool pages missing `js/main.js`**: already in the known backlog. Do not re-flag.
- **`todayStr()` UTC timezone bug in client dashboard**: already in the known backlog.
- **SW cache version `telos-v1`**: already in the known backlog as "SW cache version bump needed."

### Patterns worth tracking

- All three submit endpoints (`submit-quiz`, `submit-email`, `submit-chs-application`) use the same `req.headers['x-forwarded-for'] || req.headers['x-real-ip'] || 'unknown'` pattern for rate-limit keys. If one of these ever gets refactored, verify the rate-limit key is derived from a header the client cannot spoof. On Vercel, `x-real-ip` is the safer default.
- Admin login (`api/dashboard/login.js`) and client password-reset (`api/client/reset-password.js`) do NOT rate-limit. Repeated findings may want to be consolidated.
- Client auth token format is 3-part (`clientId.expiry.signature`), admin is 2-part (`expiry.signature`). Keep this distinction in mind when reviewing auth code.
- `thomas.jpeg` is 1.9MB (seriously big) and appears on index.html and chs.html. Flagged once this run; avoid re-flagging unless still unfixed in N days.
- Several endpoints (`training-log.js`, `activity-log.js`, `nutrition-log.js`, etc.) require `YYYY-MM-DD` dates; validation is done consistently with `/^\d{4}-\d{2}-\d{2}$/`. Good pattern.

### Files not yet explored in depth

- `client-dashboard.html` (278KB, 4900+ lines) - only pattern-grepped
- `thomas.html` (161KB) - not yet opened
- `pricing.html`, `product.html`, `protein-calculator.html`, `hyrox-predictor.html`
- `api/dashboard/analytics.js`, `api/dashboard/modules.js`, `api/dashboard/upload-video.js`
- Individual blog articles (23 files) - checked only nav pattern

### Methodology notes

- Start with CLAUDE.md to understand intended behavior; it has the full architecture and known-issues list.
- `git show 7fa38ff` is the prior bug crawl - P0s were all auth/cron-secret / canonical-URL related, so those vectors are probably well-covered now.
- Grep for `innerHTML.*\${` to find unsafe HTML injection; most matches so far are properly escaped with `esc()`.
- Grep for `eval(|Function(|document.write` turned up zero hits. Good.
