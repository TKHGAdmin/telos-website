# Bug Report Schema

The Bug Hunter writes one Markdown file per run at `agent/reports/YYYY-MM-DD.md`.
Every report MUST conform to this schema so the orchestrator can parse it.

## File layout

```markdown
# Telos Bug Hunt - YYYY-MM-DD

**Focus:** <Functional | Visual/UX | Performance | Security>
**Bugs found:** <integer>
**Status:** <clean | findings>

## Summary

<1-2 sentences describing the run. If zero bugs, say so plainly.>

## Findings

<For each bug, one `### BUG-YYYYMMDD-NN` block. Omit this heading entirely
if `Bugs found: 0`.>

### BUG-YYYYMMDD-NN - <short title>

- **Severity:** P0 | P1 | P2 | P3
- **Category:** <correctness | security | performance | accessibility | ux>
- **File(s):** `path/to/file.js:line` (one or more)
- **Reproduce:** <exact steps or trigger condition>
- **Impact:** <who feels this and how>
- **Suggested fix:** <one or two lines - optional if obvious>

## Notes

<Optional. Things explored that produced nothing. New codebase areas touched.
Patterns worth remembering. Keep terse.>
```

## Rules

- IDs are `BUG-<ISO date without dashes>-<two-digit index>`, numbered from 01
  in each day's report. They never change once assigned.
- `Status: clean` iff `Bugs found: 0` iff the `## Findings` section is omitted.
- One finding = one defect. Do not bundle unrelated issues.
- Every file reference uses the `path:line` form so Thomas can click.
- Severity ladder:
  - **P0** - breaks core flow or exposes user data
  - **P1** - degrades experience for many users / blocks a workflow
  - **P2** - affects some users or specific scenarios
  - **P3** - polish, tech debt, minor nit
- Never pad. A clean report is a valid report.
