# Telos Bug Hunter - Report Schema

Daily reports live at `agent/reports/YYYY-MM-DD.md`.

## File structure

```markdown
# Bug Report — YYYY-MM-DD

**Focus:** <Functional | Visual/UX | Performance | Security>
**Run status:** <OK | partial | error>
**Bugs found:** <N>

## Summary

<1-3 sentence plain-English summary. If zero bugs, say so.>

## Findings

### [B-YYYYMMDD-NN] <short title>
- **Severity:** <P0 | P1 | P2 | P3>
- **File:** `<repo-relative path>:<line>`
- **Description:** <what is wrong, 2-3 sentences>
- **Repro / Trigger:** <exact steps or trigger condition>
- **Impact:** <who is affected and how>
- **Suggested fix:** <one-liner; optional>

(repeat per finding, ordered by severity desc)

## Notes

<Optional: things checked that were fine, areas skipped and why.>
```

## Rules

- Bug ID format: `B-YYYYMMDD-NN` — date plus two-digit index within the day.
- Zero-bug days: still emit the file with "Bugs found: 0" and a one-line summary. No padding.
- Never duplicate a bug reported in the last 14 days. If recurring, say "still unresolved" and reference prior ID.
- Severities in docstring (P0/P1/P2/P3) match the definitions in `agent/AGENT.md`.
