# Bug Report Schema

Each daily report is a single Markdown file at `agent/reports/YYYY-MM-DD.md`.
The orchestrator parses this format - do not deviate.

## Required structure

```markdown
# Telos Bug Hunter Report - YYYY-MM-DD

**Focus:** Functional | Visual/UX | Performance | Security
**Bugs found:** N
**Scope scanned:** short free-text list of areas examined

## Bugs

### B-YYYY-MM-DD-01 - <one-line title>
- **Severity:** P0 | P1 | P2 | P3
- **Where:** `path/to/file.ext:LINE` (or multiple)
- **Reproducer:** exact steps or code trace
- **Impact:** what breaks for the user / coach
- **Suggested fix:** one or two sentences (not a patch)

### B-YYYY-MM-DD-02 - ...

## Zero-findings note

If no bugs were found, omit the `## Bugs` section and add:

## No findings

One short paragraph stating what was checked and why nothing surfaced.
```

## Rules

- Bug IDs are `B-YYYY-MM-DD-NN`, zero-padded, sequential within a day.
- Severity must be one of P0/P1/P2/P3 (see run-agent.md for definitions).
- Every bug needs a reproducer concrete enough that Thomas can verify in under a minute.
- Never paste real secrets. Redact to `sk-REDACTED` form and mark P0.
- Keep each bug under 150 words. Depth belongs in `learnings.md`, not the report.
