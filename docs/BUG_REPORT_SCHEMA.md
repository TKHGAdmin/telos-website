# Bug Report Schema

This is the contract between the Bug Hunter agent and the report parser / emailer in `run.py`. Do not deviate.

## Filename

`agent/reports/YYYY-MM-DD.md` — UTC date of the run.

## Required frontmatter

```yaml
---
date: YYYY-MM-DD           # UTC
focus: Functional | Visual/UX | Performance | Security
bug_count: <integer>       # 0 is valid
---
```

## Body sections (in order)

### `# Telos Bug Hunter - <DATE>`

One H1 with the date.

### `## Summary`

One or two sentences. What was looked at, what was found. If zero bugs, say so plainly.

### `## Findings`

Zero or more bug entries. If zero, the section reads exactly:

```
_No bugs found this run._
```

Each bug is an H3 block using this exact shape:

```
### BUG-YYYYMMDD-NN - <short title>

- **Severity:** P0 | P1 | P2 | P3
- **Area:** <subsystem, e.g. "api/submit-*.js", "coaches.html", "client auth">
- **File(s):** `path/to/file.js:LN`, `path/to/other.html:LN-LN`

**What's wrong**

<1-3 sentences stating the defect.>

**Why it matters**

<1-3 sentences on the real-world impact.>

**Repro / evidence**

<Exact steps, code excerpt, or command that demonstrates it. Prefer snippets with line numbers over paraphrase.>

**Suggested fix**

<One concrete fix. Not exhaustive - just enough to unblock Thomas.>
```

## ID rules

- `BUG-YYYYMMDD-NN` — date of the run, zero-padded two-digit counter starting at 01.
- IDs are assigned in severity order within the report (P0 first, then P1, P2, P3).

## Hard rules

- Exactly one H1.
- No trailing filler ("Let me know if you need anything else", model attribution, etc.).
- Do NOT include raw secrets in the report. If a secret is the bug, redact it.
- Markdown must be valid CommonMark; tables and code fences are fine.
- No emoji.

## Example (one bug, one focus)

```
---
date: 2027-01-01
focus: Functional
bug_count: 1
---

# Telos Bug Hunter - 2027-01-01

## Summary

Reviewed recent shop + coaches additions and public API submit endpoints. Found one rate-limit bypass affecting three public endpoints.

## Findings

### BUG-20270101-01 - Rate-limit key uses spoofable x-forwarded-for

- **Severity:** P1
- **Area:** public API submit endpoints
- **File(s):** `api/submit-quiz.js:23`, `api/submit-email.js:28`, `api/submit-chs-application.js:40`

**What's wrong**

All three endpoints derive the rate-limit bucket from `req.headers['x-forwarded-for']`, which is client-controllable.

...etc.
```
