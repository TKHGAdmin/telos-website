# Bug Hunter Learnings

Running log of patterns, false-positives to avoid, and observations about the codebase.

---

## 2026-12-26 — First run (Functional focus)

### Patterns worth remembering

- **Streak/consistency logic that starts at `d=0` (today, UTC)**: brittle because any cron that runs before the client's "today" has had a chance to be logged will see today as empty and short-circuit. Check every streak counter against the clock time of the job that consumes it. (See P1-01 in `2026-12-26.md`.)
- **Admin DELETE handlers in `api/dashboard/*.js`**: many delete only the primary record and the index, not the reverse-lookup keys. The pattern `client_email:{email} → clientId`, `*_index:{id}` and `*:{id}:{date}` all need matching cleanup. (See P2-01.)
- **UTC date construction (`new Date().toISOString().split('T')[0]`)**: used in both server and client code. On the server it's intentional (one canonical key per calendar day); on the client it's the known `todayStr()` bug flagged in CLAUDE.md. Don't double-report the client one.

### False-positive patterns to skip next time

- **Shopify Storefront tokens in client-side JS** (`js/shop.js`): public by design. Not a leak.
- **`firstName` from client name interpolated into email HTML**: admin controls the input; email clients sandbox HTML. Call it only if an unprivileged user can reach the field.
- **`parseInt/parseFloat || 0/null` coercions** where 0 would be a nonsensical input (body weight, steps for a bedridden day): too theoretical.
- **`x-forwarded-for` as rate-limit key**: on Vercel, the edge sets a trusted value. Not spoofable by the client.
- **`main.js` missing on self-contained landing pages** (`chs.html`, `coaches.html`): intentional when the page uses its own nav/scope and the Telos boilerplate would override the design.

### Code areas explored first time

- `api/cron/weekly-summary.js`, `api/cron/engagement-check.js`
- `api/dashboard/clients.js`, `api/dashboard/client-portal.js`
- `api/client/{daily-log, activity-log, training-log, food-search, send-email, reset-password, login}.js`
- `js/quiz.js`, `js/shop.js`
- `client-dashboard.html` reset-password / auth init paths

### Open questions for Thomas

- Is `docs/BUG_REPORT_SCHEMA.md` supposed to exist? The system prompt treats it as a contract but it's not in the repo.
- Is there supposed to be a `run.py` orchestrator that turns these reports into email? It's referenced in step 7 of the agent instructions.
