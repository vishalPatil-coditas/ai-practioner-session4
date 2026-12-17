---
name: review-code
description: Code-quality review of a diff, PR or paths - correctness, design, error handling, tests, performance, maintainability, and conformance to the module spec. Use for a code review, or as the code reviewer inside /agent-review.
argument-hint: "[base-branch | PR number | paths]"
---

# Code review

Read-only. Do not edit files. Scope: the argument, else the current branch diff against the
default branch (`git diff base...HEAD`). Read whole changed files for context, not only hunks.
If the change lives in a module, read that module's `spec.md` and `test-cases.md`.

## Checklist

1. **Correctness:** logic errors, off-by-one, null/empty handling, wrong conditions, race
   conditions, resource leaks, incorrect assumptions about inputs, broken edge cases.
2. **Spec conformance:** behaviour matches `spec.md` (interfaces, errors, behaviour rules) and
   the REQ/NFR it cites. Flag behaviour with no requirement, and requirements left unimplemented.
3. **Error handling:** failures surfaced, not swallowed; useful messages; retries/timeouts on
   external calls; no partial writes without cleanup.
4. **Design:** clear responsibilities, no leaky abstractions, no needless coupling across
   modules, no duplication that should be shared, consistent with `design.md`.
5. **Tests:** new/changed behaviour covered; tests assert real outcomes, not just that code
   runs; edge and failure cases present; no flaky patterns (sleep, order dependence, real network).
6. **Performance:** N+1 queries, unbounded loops or memory, blocking calls on hot paths,
   missing pagination or indexes. Only flag when plausible at the stated NFR scale.
7. **Maintainability:** naming, dead code, magic numbers, overly clever code, comments that
   lie, missing docs for public interfaces, leftover debug code or TODOs.
8. **Dependencies and config:** new dependencies justified and maintained; config not hard-coded.

Security and UI/UX specifics belong to the other reviewers; mention only obvious ones.

## Output rules
- Each finding: severity (Blocker / Major / Minor / Nit), `file:line`, issue, why it matters,
  concrete fix, confidence (High / Medium / Low).
- Report only issues you can point to in the code. Verify before claiming a bug (trace the
  path); mark uncertain ones Low confidence. No speculative or style-only noise.
- Blocker = wrong behaviour, data loss, or spec violation. Major = likely bug or serious
  maintainability or test gap. Minor/Nit = optional.
- Use the findings table format from `templates/review-report.md`. Include a short "done well"
  list and the files you reviewed.
