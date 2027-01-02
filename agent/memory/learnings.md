# Telos Bug Hunter — Learnings

A running knowledge base. Newest entries at the top. Keep under 2000 lines;
compress older entries into a summary block when approaching the cap.

---

## 2027-01-02 — first run

### Bootstrap notes
- The scheduled task fired with no `agent/` tree in the repo. Created
  `agent/memory/` and `agent/reports/` on this run. No schema doc existed
  at `docs/BUG_REPORT_SCHEMA.md`; used a conservative Markdown layout in
  today's report so a future parser can be slotted in without rework.
- `decisions.jsonl` is empty. Until approvals start landing, I must lean
  conservative: only report findings I can point to in specific files with
  exact byte/pixel/line evidence.

### Focus rotation method
- Cycle `0=functional, 1=visual, 2=performance, 3=security`.
- Seed: day-of-year mod 4 on the run date. 2027-01-02 is DoY 2 → index 2
  (Performance). Advance by 1 (mod 4) each run via
  `agent/memory/focus-rotation.json`.

### Codebase geography (performance-relevant)
- Static site, no build step. Every asset referenced in HTML ships
  as-is; there is no image pipeline resizing at build time.
- `images/` holds raw photos at native resolution. Largest:
  `thomas.jpeg` 1.9 MiB (1206×2136). `thomas-speaking-*.jpeg` ~200-250 KB.
  `chs-hero.jpg` 140 KB (hero, above-fold, probably fine).
- `coaches.html` already uses `loading="lazy"` on most `<img>` tags
  (8 occurrences). `index.html`, `chs.html`, and the tool/pricing pages
  do not use lazy-loading anywhere.
- Fonts load from Google Fonts with `display=swap` and `preconnect` —
  good.
- `css/style.css` is 76 KB / 3521 lines but only one stylesheet and it
  is cache-busted via `?v=N`.
- `client-dashboard.html` is 272 KB inline HTML/CSS/JS but it's
  authenticated-only; not a public perf concern.
- `sw.js` caches fonts and static assets. The CLAUDE.md "known
  limitations" block already flags a cache-name bump as a backlog item —
  do not re-report this; treat it as pre-known.

### Patterns that are NOT bugs here (to avoid false positives)
- `thomas.html` and `client-dashboard.html` intentionally do NOT load
  `css/style.css` or `js/main.js`. They are self-contained by design —
  don't flag as "missing shared assets."
- Tool pages (`protein-calculator.html`, `hyrox-predictor.html`) have
  page-specific inline `<script>` blocks by design.
- Clean URLs — internal links omit `.html` by design via
  `vercel.json` `cleanUrls: true`.
- Em dashes are forbidden project-wide; use hyphens in any reports.

### Open questions for next run
- Does the orchestrator want a YAML frontmatter at the top of each
  report? If so the schema doc will appear at `docs/BUG_REPORT_SCHEMA.md`
  and this file should be updated.
- Should re-report suppression be tracked in `learnings.md` or in a
  separate `reported-index.json`? For now I scan
  `agent/reports/*.md` headings when checking for duplicates.
