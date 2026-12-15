# Telos Bug Hunter - Learnings

## 2026-12-15 (Day 0, Security)

### Codebase map notes
- Two separate auth systems:
  - **Admin** (`api/lib/auth.js`): `telos_dash_session` cookie, HMAC-SHA256 token `{expires}.{sig}`, SameSite=Strict. Used by all `api/dashboard/*` and by `api/client/notify.js` + `api/client/send-email.js` (admin-triggered email/push).
  - **Client** (`api/lib/client-auth.js`): `telos_client_session` cookie, HMAC-SHA256 token `{clientId}.{expires}.{sig}`, SameSite=None; Partitioned. Used by every other `api/client/*`. Uses `timingSafeEqual` correctly.
- Public endpoints with rate limiting: `submit-quiz`, `submit-email`, `submit-chs-application`. Pattern = `ratelimit:{area}:{ip}` with `INCR + EXPIRE 3600`.
- `reset-password.js` is the only public-POST endpoint without rate limiting (reported today).

### Signal patterns worth re-checking on future runs
- Any new public-POST endpoint should match the `ratelimit:{area}:{ip}` pattern - grep `ratelimit:` to spot gaps.
- Any new HMAC/password compare should use `crypto.timingSafeEqual` - grep `!==.*expected|===.*expected` in `api/lib/*` and `api/**/login*`, `api/**/reset*`.
- All `api/client/*` handlers (except `login`, `logout`, `reset-password`) should begin with `var clientId = verifyClientSession(req); if (!clientId) return 401;` - as of 2026-12-15 all do, confirmed.
- All `api/dashboard/*` handlers (except `login`, `logout`) should call `verifySession(req)` - as of 2026-12-15 all 14 non-auth dashboard files do, confirmed.

### False-positive patterns to avoid
- Client-field HTML in coach-authored emails is not XSS - the coach owns both ends.
- `innerHTML` in `client-dashboard.html` fed from authenticated JSON endpoints is not immediately XSS; needs source-tracing before reporting.
- `Access-Control-Allow-Origin: *` on cookieless POST endpoints is intentional (allows the quiz widget / tools to be embedded externally).
- `api/client/notify.js` not doing full Web Push RFC 8291 encryption is a known, commented limitation - not a bug.

### Still-unresolved (not yet acted on by Thomas)
- 2026-12-15-01 (admin HMAC timing-unsafe compare)
- 2026-12-15-02 (reset-password unrated)

Re-flag with "still unresolved" if either appears again in a future run and no fix commit is present.
