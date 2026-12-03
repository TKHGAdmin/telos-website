# Bug Hunter Learnings

Running notes the agent accumulates across runs. Patterns that pay off, false-positive
patterns to avoid, and areas of the codebase explored for the first time.

Keep under 2000 lines. Compress older entries into summary blocks once they age out.

---

## 2026-12-03 — Bootstrap run (focus: Visual/UX)

**Infrastructure state on first run:**
- No `agent/` tree, no `docs/BUG_REPORT_SCHEMA.md`, no `run.py` orchestrator existed.
- Bootstrapped `agent/memory/` + `agent/reports/` only; hard rules forbid touching app code
  or creating files outside those two dirs, so the schema doc and orchestrator still need
  to be set up by Thomas before the email leg of the pipeline will work.
- Today's report follows a reasonable default schema (frontmatter + `## Bugs` + severity /
  file / lines / failure / fix sections). If a real schema file gets added later, re-key
  older reports to match.

**Focus rotation:**
- Seeded `focus-rotation.json` from day-of-year % 4 (Dec 3, 2026 → day 337 → index 1 →
  Visual/UX). Tomorrow's index should be 2 (Performance). The file carries `nextFocusIndex`
  explicitly so there is no drift if a run is skipped — next run reads `nextFocusIndex`,
  uses it, then sets `nextFocusIndex = (used + 1) % 4`.

**Codebase map (first look):**
- Static HTML/CSS/JS, no framework, Vercel-hosted.
- Public pages: `index.html`, `pricing.html`, `chs.html`, `protein-calculator.html`,
  `hyrox-predictor.html`, `resources.html`, `coaches.html`, `product.html`, `shop.html`,
  `set-password.html`, `privacy.html`, `terms.html`, plus 23 blog articles under `/blog/`.
- Dashboards (`thomas.html`, `client-dashboard.html`) are self-contained and should not be
  measured by shared stylesheet conventions (per CLAUDE.md).
- Shared assets: `css/style.css` (~3.5k lines), `js/main.js` (335 lines), `js/quiz.js` (443
  lines), `js/shop.js` (514 lines), `sw.js`.
- Quiz logic in `js/quiz.js` is shared by `index.html` (inline mount) and `pricing.html`
  (overlay). Both call the same `setupLeadCapture()`.
- CLAUDE.md "Known Limitations" lists a bug-crawl backlog from April 2026 (commit 7fa38ff
  plan file) — do not re-report those items. Explicitly called out: tool pages missing
  main.js, `.html` extensions in internal links, `todayStr()` UTC timezone bug in client
  dashboard streaks, SW cache version bump.

**Recurring Visual/UX patterns seen:**
- `outline: none` is used on form controls across several pages. Where the author pairs it
  with a `:focus` border-color change (as in `protein-calculator.html`, `hyrox-predictor.html`,
  `chs.html`), focus is still visible. The quiz lead-capture inputs on `index.html` /
  `pricing.html` are the exception — inline `outline: none` with no `:focus` style anywhere
  → reported today.
- Form controls on marketing pages lean on `placeholder` instead of `<label>`. `chs.html`
  is the only page that pairs every input with a `<label for="…">`. Flagged for the quiz
  form today; worth watching whether it's a design-system intent before flagging again.
- All 37 HTML files set `<meta name="viewport">` and a `lang` attribute — do not re-check.
- No real duplicate-ID bugs: `thomas.html`'s two `mod-video-preview` IDs are if/else
  branches of a template literal, only one renders at a time (false positive — do not
  re-flag).

**Triage notes for future runs:**
- The quiz lead-capture `<button type="button">` + inline `required` combo is a *validation*
  bug, not a style bug — belongs in a Functional-focus run too if we re-visit the area.
- Blog nav uses `../` prefixes; blog pages are the only files using those. Do not flag as
  inconsistency with root pages.
- Dashboards use inline `<style>` by design (CLAUDE.md). Finding "unused CSS classes"
  inside them is not a bug.

**Triggers for a Functional-focus follow-up:**
- `submit-quiz.js` / `submit-email.js` server-side validation: if the client lets empty
  values through, does the server accept them and pollute the Leads tab?
- `localStorage.setItem('telosQuizCompleted', 'true')` fires even when name/email were
  blank — that gates the pricing page behind a check the user technically "passed" with
  empty fields.
