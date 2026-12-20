# Telos Bug Hunter - Learnings

Accumulated knowledge across runs. Keep under 2000 lines; compress older
entries into summary when approaching the limit.

---

## Session infrastructure

- **2026-12-20 (first run)**: `agent/memory/` and `agent/reports/` did not
  exist; created in this run. `docs/BUG_REPORT_SCHEMA.md` also missing;
  report uses a self-describing Markdown format pending a real schema.
  `decisions.jsonl` is empty, so no feedback signal yet - staying
  conservative on report volume.

## Codebase knowledge

- Client dashboard login path:
  `POST /api/client/login` reads
  `client_email:<normalizedEmail> -> clientId`, then
  `client:<clientId>`, then verifies password against the record's
  `passwordHash` + `passwordSalt` (PBKDF2 SHA-512, 100k iterations).
  Session token format is `<clientId>.<expiry>.<signature>`.
- Admin dashboard uses a separate cookie (`telos_dash_session`) with a
  two-part token `<expiry>.<signature>`.
- `client_email:` reverse-lookup is **only** written when a client's portal
  is enabled, not at client creation. The duplicate-email check in POST
  `/api/dashboard/clients` relies on that lookup existing.
- Client IDs are Redis `INCR id:clients` integers, so token-split-by-dot
  cannot be confused by a client id. Safe assumption going forward.

## False-positive patterns to avoid

(none yet; will fill in as denials come in)

## Candidates for future rotations

- **Security**: `verifyToken` in `api/lib/auth.js` compares HMAC signatures
  with `!==` instead of `crypto.timingSafeEqual`. Both operands are fixed
  64-char hex produced by the server. Theoretical timing oracle only.
  Consider for Security day if other findings are sparse.
- **Security**: `api/client/reset-password.js` has no per-IP or per-email
  rate limit. An attacker could trigger many password-reset emails to a
  known client, both as spam and as a potential email-provider trust hit.
  The 200-always response correctly prevents enumeration, but rate limiting
  is still worth adding.
- **Security**: `api/submit-quiz.js` has no email format validation
  (unlike `submit-chs-application.js`). Trivial, maybe P3.
- **Security**: `api/client/send-email.js` custom template injects
  `body.html` directly into the email body. Admin-controlled, so low risk,
  but if the admin field is ever rendered elsewhere this is an XSS pivot.
- **Functional**: DELETE of a client (clients.js line 143-154) also leaves
  behind `client_nutrition_plan:`, `client_training_program:`, all per-day
  logs, `client_push_sub:`. Possibly intentional for data retention. If the
  product wants a true delete, add a full cleanup. Flag in a future
  Functional rotation if Thomas confirms the data should go.

## Patterns noticed

- The codebase uses Redis `SET` without `GET` first in several places. The
  email-lookup finding is the most impactful one; worth sweeping other
  reverse-lookups (e.g. `password_reset:` creation does SETEX which is
  fine). Consider as a dedicated sweep in a future Functional rotation.
- The admin dashboard (`thomas.html`) is 161KB self-contained. Inspect in
  Visual/UX or Performance rotations - not reviewed yet.
- `client-dashboard.html` is 278KB. Big surface area for future rotations.
- Known P1-P3 backlog (documented in CLAUDE.md) includes: tool pages
  missing main.js, `.html` extensions in links, `todayStr()` UTC bug, SW
  cache version bump. **Do not re-report these.**
