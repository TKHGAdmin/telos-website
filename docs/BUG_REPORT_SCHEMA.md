# Bug Report Schema

Reports live at `agent/reports/YYYY-MM-DD.md`. Each report is a single Markdown file written by the bug-hunter agent. The orchestrator parses the file and emails the summary to Thomas, so the structure below must be followed exactly.

## File structure

```markdown
# Telos Bug Hunter - YYYY-MM-DD

**Focus:** <Functional | Visual/UX | Performance | Security>
**Status:** <N bugs found | No bugs found>

## Summary

One or two sentences describing what was checked and the headline finding.

## Findings

<For each bug, a level-3 heading with a short title, followed by the fields below.>

### <P0|P1|P2|P3> - <short title>

- **ID:** `YYYY-MM-DD-NN`
- **Severity:** P0|P1|P2|P3
- **File:** `path/to/file.ext:line`  (or `-` if not file-scoped)
- **Area:** one of: functional, visual, ux, performance, security, accessibility
- **Repro:** How to reproduce or trigger the bug (one or two short sentences).
- **Impact:** Who is affected and what breaks (one or two short sentences).
- **Suggested fix:** A brief recommendation.

## What was checked

- Short bullet list of files, endpoints, pages, or scans touched this run.

## Notes for next run

- Anything the next run should pick up, skip, or re-examine.
```

## Rules

1. Severities (P0-P3) must match the definitions in `agent/AGENT_INSTRUCTIONS.md`.
2. The `ID` field must be unique per report: `YYYY-MM-DD-01`, `YYYY-MM-DD-02`, etc.
3. If zero bugs were found, write `## Findings` followed by a single line: `_No bugs found this run._` - do not pad with guesses.
4. Never include secrets in the report. Redact as `REDACTED` if encountered.
5. Keep each field to the specified length - this report is emailed, not read on a terminal.
