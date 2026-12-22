# Bug Report Schema

Daily reports from the Telos Bug Hunter agent live at `agent/reports/YYYY-MM-DD.md` and follow this exact structure. The orchestrator parses these files, so deviation breaks the email pipeline.

## Required front matter

```
# Telos Bug Hunter Report - YYYY-MM-DD

- Focus: Functional | Visual/UX | Performance | Security
- Findings: <integer count>
- Previous day focus: <same enum>
```

## Per-finding block

Each finding is a level-2 heading with this skeleton:

```
## [P0 | P1 | P2 | P3] <short title>

- ID: <YYYY-MM-DD>-<nn>           (two-digit sequence per day, starting 01)
- Category: <kebab-case>          (correctness, lead-capture, auth, xss, perf, a11y, etc.)
- File: <repo-relative path>
- Line: <1-indexed line or range, e.g. "42" or "42-61">
- Reproducer: <one short sentence or exact URL / curl / click path>
- Impact: <one short sentence>
- Suggested fix: <one or two sentences>
```

A code block may follow the metadata list if a diff / snippet clarifies the fix.

## Zero-finding days

If the hunt produced no findings, the report body after the front matter is:

```
No findings today. All checks passed under the <Focus> focus area.
```

No fake findings, no padding.

## Hard rules

- The file must be valid Markdown (no HTML, no front-matter YAML).
- Severity tags are literal: `P0`, `P1`, `P2`, `P3`.
- Line numbers refer to the file at the time of the report.
- Reproducers describe steps, not conclusions.
- Reports are append-only once written; corrections go in the next day's report.
