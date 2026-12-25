# Bug Report Schema

Every daily report at `agent/reports/YYYY-MM-DD.md` must follow this shape. The parser downstream (email emitter, approval UI) depends on headings staying stable — edit with care.

## Top-level structure

```markdown
# Telos Bug Hunter — YYYY-MM-DD

**Focus:** <Functional | Visual/UX | Performance | Security>
**Findings:** <N>
**Approvals since last report:** <N | unknown>
**Denials since last report:** <N | unknown>

## Summary

One short paragraph. If zero findings, say so plainly here and stop.

## Findings

### FND-YYYYMMDD-NN — <short title>

- **Severity:** P0 | P1 | P2 | P3
- **Area:** <file path or feature name>
- **Status:** new | recurring (prior FND-id)

**What's wrong**

<1-3 sentences, concrete, no hedging.>

**Where**

- `path/to/file.ext:line` — short pointer
- `path/to/file.ext:line` — short pointer

**Impact**

<Who it affects and how. One or two sentences.>

**Reproduction / evidence**

<Numbered steps, a code excerpt, or a direct quote from the file. Must be enough that Thomas can verify without re-reading the agent's exploration.>

**Suggested fix**

<One concrete direction. Not a full patch. Leave implementation to whoever approves it.>

---
```

## Rules

1. One `### FND-…` block per finding. The ID format is `FND-YYYYMMDD-NN` where NN is a zero-padded ordinal starting at 01.
2. Severity must be one of `P0 | P1 | P2 | P3`. Any other value breaks the parser.
3. A recurring finding **must** cite the prior ID in the `Status:` line (e.g. `recurring (FND-20261101-03)`) and add a one-line note about elapsed time.
4. Keep each finding under ~300 words. Longer reports lose Thomas's attention and get skipped.
5. If `Findings: 0`, drop the `## Findings` section entirely. The `## Summary` section alone is fine.
6. No emojis. No ASCII art. Plain Markdown only.
7. Code references use backticks and `file:line` format so editors can jump to them.

## Example (zero-finding day)

```markdown
# Telos Bug Hunter — 2026-12-26

**Focus:** Visual/UX
**Findings:** 0
**Approvals since last report:** unknown
**Denials since last report:** unknown

## Summary

Reviewed responsive breakpoints on index, pricing, chs, shop, and client-dashboard across 375/768/1024 widths. No new issues. The `.html`-suffix links in blog/ remain a known tech-debt item (CLAUDE.md), not re-reported.
```
