# Bug Report Schema

This is the contract the Telos Bug Hunter agent writes to and the email emitter parses from. Reports live at `agent/reports/YYYY-MM-DD.md`.

## File structure

```markdown
# Telos Bug Hunter Report - YYYY-MM-DD

**Focus:** <Functional | Visual/UX | Performance | Security | Bootstrap>
**Bugs found:** <N>
**Run duration:** <optional, human readable>

## Summary

<One paragraph. If zero bugs: say so plainly and stop there.>

---

## BUG-YYYY-MM-DD-01

**Severity:** <P0 | P1 | P2 | P3>
**Category:** <functional | visual | performance | security | a11y | seo>
**Status:** new

**Title:** <one line, specific>

**Location:**
- `path/to/file.ext:LINE`

**Evidence:**
<Code excerpt, API response, reproduction steps, or measurement. Concrete.>

**Impact:**
<What breaks for the user or system. Why this matters.>

**Suggested fix:**
<One or two sentences. Optional code snippet.>

**Confidence:** <high | medium | low>

---

## BUG-YYYY-MM-DD-02

<...>
```

## Rules

1. **IDs are stable**: `BUG-YYYY-MM-DD-NN`. Never reuse. If a bug recurs, reference the prior ID in the Evidence section.
2. **Zero-bug reports** stop after the Summary. Do not pad.
3. **Max 8 bugs per report** to keep the email actionable. If you see more, keep the top-8 by severity and defer the rest to tomorrow (note them in `learnings.md`).
4. **Severity** is the hard filter for the email subject: P0 bugs trigger an urgent-tagged email, P1+ include a count in the subject.
5. **Status** is always `new` on first report. The approve/deny tool updates `decisions.jsonl`, not the report file.
6. **Code excerpts** in Evidence: 3-15 lines max, with language-tagged fences.
7. **No prose outside the schema.** Every heading in this template is required when there are bugs. Extra sections are ignored by the parser.

## Reserved tokens the emitter looks for

- `**Focus:**` - picks the focus badge on the email
- `**Bugs found:**` - used in the subject line
- `## BUG-` prefix - splits individual bugs
- `**Severity:**` - sorts bugs and tags the email
