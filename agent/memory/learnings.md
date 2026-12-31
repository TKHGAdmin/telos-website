# Telos Bug Hunter — Learnings

Accumulated knowledge across runs. Keep under 2000 lines; compress older entries into a summary when it gets long.

## Codebase map (static facts)

- **Auth libs:** `api/lib/auth.js` (admin, HMAC-signed cookie `telos_dash_session`) and `api/lib/client-auth.js` (client, PBKDF2 passwords + HMAC-signed cookie `telos_client_session`). The client lib is the newer one and generally more careful (timing-safe signature compare, Partitioned cookie for Whop iframe).
- **Rate-limit pattern:** Redis `INCR` + `EXPIRE` keyed by `ratelimit:<scope>:<ip>`. Used in `submit-quiz.js`, `submit-email.js`, `submit-chs-application.js`. Not used anywhere in `api/dashboard/*` or `api/client/*` as of 2026-12-31.
- **Escape helper in admin dashboard:** `thomas.html` defines `esc(s)` at ~line 731 that uses a `document.createTextNode` round-trip through `innerHTML`. This encodes `<`, `>`, `&` but NOT quotes. That is fine because untrusted strings land only inside double-quoted attributes or text content — never inside single-quoted JS string literals in inline handlers. When you see `onclick="handler(\'' + esc(x) + '\')"`, the inner `esc()` is NOT sufficient against a value containing a `'` or newline. Spot-check these before reporting.
- **Admin dashboard trust model:** `thomas.html` is behind `verifySession` on every endpoint it hits; stored-XSS via public form input (CHS applications, quiz, email captures) would only hit Thomas's own browser. Still worth flagging if found.
- **Service worker (`sw.js`):** uses URL as cache key. The password-reset URL `?reset=TOKEN` would be stored in cache storage if the dashboard is loaded through the SW with the token present.
- **Cron handlers:** `api/cron/weekly-summary.js` and `api/cron/engagement-check.js` guard with `req.headers.authorization !== 'Bearer ' + CRON_SECRET` (non-timing-safe).

## False-positive patterns (don't report)

*(None yet — populated by denials in `decisions.jsonl`.)*

## Open patterns worth re-checking

- Any new admin endpoint should use `verifySession` first. Current coverage is 100% as of 2026-12-31 (except `login.js` and `logout.js`, which is correct).
- Any new public endpoint should rate-limit with the `ratelimit:<scope>:<ip>` Redis pattern.
- Any new HMAC verification must use `crypto.timingSafeEqual` on Buffers of equal length (see `api/lib/client-auth.js:46-49` for the canonical form).

## Run log

### 2026-12-31 (first run, security focus)

Scanned: `api/lib/*`, all of `api/dashboard/*` and `api/client/*`, both `api/cron/*`, `sw.js`, admin XSS surface in `thomas.html`, reset-token flow in `client-dashboard.html`, git history for leaked secrets.

Reported 3 findings: no rate limit on admin login (P1), no rate limit on client login/reset (P2), non-timing-safe HMAC compare in admin auth + cron (P2).

Did NOT report, but noted for later:
- Password-reset token lives in `?reset=` query string; the SW would cache it. Modern browsers default to `strict-origin-when-cross-origin`, and the token is single-use with 1h TTL, so I judged this below the reporting bar for a first run. Revisit if a denial pattern makes me more aggressive.
- `reset-password.js` interpolates `client.name.split(' ')[0]` into the HTML email without escaping. `client.name` is coach-set, not public, so this is not an open XSS vector against clients. Low risk; not reported.
- `addLeadFromQuiz` button handler in `thomas.html:~2526` uses `JSON.stringify(JSON.stringify(s))` inside a double-quoted `onclick=""`. This produces unescaped `"` inside the attribute value — the HTML attribute closes early. The button likely doesn't actually work when clicked. That's a *functional* bug, not a security one — save it for the next functional-focus day and verify by clicking it live first.
