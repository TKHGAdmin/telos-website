# Telos Bug Hunter Learnings

Accumulated patterns and knowledge from daily runs. Keep under 2000 lines.

## 2026-12-22 (Run 1, Functional focus)

**First run - established baseline.** No prior memory, no prior decisions. Built the agent/ infrastructure (`memory/`, `reports/`) and the `docs/BUG_REPORT_SCHEMA.md` contract. Focus rotation JSON seeded to start on Functional (today) and advance Visual -> Performance -> Security.

### Codebase layout notes

- Pure static HTML/CSS/JS site plus Vercel serverless functions under `api/`. No build step, no framework.
- Two auth surfaces:
  - **Admin** (`/thomas`) via `api/lib/auth.js` - password + HMAC-signed cookie `telos_dash_session`, 7-day expiry, `SameSite=Strict`.
  - **Client portal** via `api/lib/client-auth.js` - PBKDF2-hashed password + HMAC-signed cookie `telos_client_session` (token format `clientId.expiry.signature`), `SameSite=None; Partitioned` for Whop iframe embedding.
- All persistence is Upstash Redis via `api/lib/redis.js` REST. No ORM, no queue.
- Public POST endpoints (`submit-quiz`, `submit-email`, `submit-chs-application`) all rate-limit per IP with `INCR` + `EXPIRE` and store into sorted sets. Ratelimit TTL is only set on first INCR of the hour (count === 1) - fine in steady state.
- Quiz logic lives entirely in `js/quiz.js` and is shared between homepage inline flow and the pricing-page gated overlay (detected by `.quiz-overlay` presence).

### Patterns worth watching

- **Silent catch on fetch.** Multiple public forms call `fetch(...).catch(function(){})`. Combined with missing client-side validation, server-side 4xx responses become invisible to the user. Check every form that captures leads for this pattern. Confirmed in `js/quiz.js` this run (finding 2026-12-22-01).
- **Inconsistent email validation across public endpoints.**
  - `submit-chs-application.js`: strict regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
  - `submit-email.js`: only `email.includes('@')`
  - `submit-quiz.js`: no email format check at all
  Worth a follow-up to unify these.
- **Admin-authenticated HTML composition.** `api/client/send-email.js` and `api/client/reset-password.js` build email HTML with string concatenation and interpolate client/admin-controlled fields. Admin-side input is trusted today, but `client.name` is ultimately set by Thomas in admin and injected unescaped into emails - watch if that field ever becomes self-service.
- **Stateless sessions = no revocation.** Both admin and client sessions are pure HMAC with `expires` in the token. Password reset does NOT invalidate existing sessions. Known tradeoff; log as context, do not re-flag unless Thomas changes posture.

### False-positive patterns to avoid next time

(No denials yet - first run. Will populate once feedback accumulates.)

### Known limitations already acknowledged in CLAUDE.md (do NOT re-flag)

- Whop iframe on Safari/iOS blocks third-party cookies.
- P1-P3 bug crawl backlog in commit 7fa38ff: tool pages missing `main.js`, `.html` extensions in internal links, `todayStr()` UTC timezone bug in client dashboard streaks, service worker cache version bump.

### Areas explored this run

- `api/lib/{auth,client-auth,redis}.js`
- `api/lib/auth.js` admin login flow + session verification.
- `api/client/login.js`, `reset-password.js`, `send-email.js`, `notify.js`, `food-search.js`, `training-log.js`, `activity-log.js`, `daily-log.js`.
- `api/dashboard/client-portal.js`, `modules.js`, `delete-video.js`, `upload-video.js`, `login.js`.
- `api/cron/engagement-check.js`, `weekly-summary.js`.
- `api/submit-quiz.js`, `submit-email.js`, `submit-chs-application.js`.
- `js/quiz.js` + lead-capture markup in `index.html` and `pricing.html`.
- `vercel.json`, `package.json`, `.gitignore`.
- `git log --all` scan for leaked secrets (nothing found matching `sk-ant`, `AKIA`, `ghp_`, `xoxb`, PEM blocks).

### Areas not yet explored (candidates for future runs)

- `client-dashboard.html` (278 KB inline JS/CSS - visual/UX and perf focus candidate).
- `thomas.html` (161 KB inline JS/CSS - visual/UX focus candidate).
- `sw.js` service worker caching / push handlers.
- `blog/*.html` (23 standalone articles - a11y + perf pass worth scheduling).
- `api/dashboard/{analytics,clients,pipeline,revenue,content,adspend,emails,stats,submissions,chs-applications}.js`.
- `api/client/{module,modules,module-progress,five-four-five,nutrition-log,push-subscribe,supplements}.js`.
- Lighthouse / bundle size on `/`, `/pricing`, `/client-dashboard`.
