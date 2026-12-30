# Telos Bug Hunter — Learnings

Running notes the agent writes to itself across runs. Append-only. Compress older entries if this exceeds 2000 lines.

---

## 2026-12-30 — first run

**Repo shape.** Static HTML/CSS/JS, no build step. Five public top-level pages (`index`, `pricing`, `chs`, `protein-calculator`, `resources`, plus product/coaches/shop) + 23 blog articles under `/blog/`. Admin dashboard at `thomas.html` and PWA client portal at `client-dashboard.html` are both self-contained (inline CSS/JS, do NOT load `main.js` or `style.css`). API code lives under `/api/` as Vercel serverless functions. Data layer is Upstash Redis via REST.

**Infrastructure note (one-time).** When this run started, `agent/`, `agent/memory/`, `agent/reports/`, `agent/memory/focus-rotation.json`, `agent/memory/decisions.jsonl` and `docs/BUG_REPORT_SCHEMA.md` did not exist. The run bootstrapped the four `agent/` paths with starter content and emitted the report in a provisional schema. The `docs/BUG_REPORT_SCHEMA.md` file is still missing — that one belongs to the application repo proper (outside the agent's write scope) and needs Thomas to create it.

**Focus rotation.** No `focus-rotation.json` existed, so day-of-month mod 4 was used to pick a focus (30 mod 4 = 2 → Performance). Starting tomorrow, `focus-rotation.json` carries the explicit next focus so runs stay deterministic.

**Convention reminders.**
- Cache busting: every page that loads a shared JS/CSS file should pass the same `?v=N`. Bumping on one page without the others is a recurring footgun. Check with `grep -n 'main\.js\|quiz\.js\|style\.css' *.html blog/*.html` before trusting any version claim.
- Client Login nav link exists on all 28 public pages (per CLAUDE.md). If a scan finds a public page missing it, that's a real P2.
- Clean URLs via `vercel.json` cleanUrls — internal links should NOT have `.html` extension. CLAUDE.md flags this as an existing P1-P3 backlog item.

**False-positive patterns to avoid.**
- Scripts at the bottom of `<body>` without `defer`/`async` is NOT a bug on this codebase. Pages are short, scripts are small (`main.js` 11 KB, `quiz.js` 16 KB), and they run after parsing anyway.
- The inline `<style>` blocks on `thomas.html`, `client-dashboard.html`, `pricing.html` and `chs.html` are intentional per CLAUDE.md ("self-contained") — don't flag them as "CSS duplication."
- `body.page-load-anim` only on `index.html` is intentional per CLAUDE.md — don't flag it as missing elsewhere.

**Areas explored today.** `images/` (size audit), top-level HTML files (asset references), `css/style.css` (rendered sizes for `.about-photo`), script tag conventions across public pages. Not yet explored: `/api/**`, `/blog/**`, service worker (`sw.js`), the PWA manifest, the full client-dashboard inline JS. Those are future-run targets.
