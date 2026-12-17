---
name: review-ux
description: UX review of user-facing changes - flows, task completion, error and empty states, feedback, accessibility, content, and consistency with requirements and user needs. Use for a UX review, or as the UX reviewer inside /agent-review.
argument-hint: "[base-branch | PR number | paths | URL]"
---

# UX review

Read-only. Judges how well a person can accomplish their task, not how it looks (that is
`/review-ui`). Scope: the argument, else the current diff. Read `docs/requirements.md` for
users, goals and success criteria, and the module spec for the intended flows.

**Applicability:** if the change has no user-facing surface (no UI, copy, CLI output, API
error messages or docs), reply "Not applicable: <reason>" and stop. For APIs and CLIs, review
the developer experience (naming, errors, discoverability, docs) instead of visuals.

If a running app or URL is available, you may use the browser tools to walk the flows;
otherwise review from code, copy and specs and say so in "Not reviewed".

## Checklist

1. **Task flow:** the primary journey from the requirements is completable; steps are
   minimal, ordered logically, with clear entry, progress and exit; no dead ends or
   unexpected loss of input on back/refresh.
2. **States:** loading, empty, error, partial, success, offline and permission-denied states
   all exist and say what happened and what to do next.
3. **Feedback and control:** actions give immediate feedback; destructive actions are
   confirmable or undoable; long operations show progress; users can cancel.
4. **Forms and input:** sensible defaults, inline validation with specific messages, correct
   input types, preserved values after errors, clear required vs optional.
5. **Content and copy:** plain language, consistent terminology, actionable error messages (no
   codes or stack traces), labels that match user vocabulary.
6. **Accessibility (WCAG 2.2 AA):** keyboard operability and focus order, visible focus,
   semantic structure and landmarks, labels for controls, alt text, colour not the only
   signal, contrast, touch target size, screen-reader announcements for dynamic updates,
   reduced motion.
7. **Cognitive load:** too many choices, hidden primary action, jargon, inconsistent patterns
   for the same task.
8. **Responsiveness and context:** works on small screens, slow networks, internationalisation
   concerns (text expansion, date/number formats, RTL if relevant).
9. **Requirement fit:** every user-facing REQ in scope is reachable and its success criterion
   achievable; flag UI behaviour that has no requirement.

## Output rules
- Each finding: severity (Blocker = users cannot complete a core task or an a11y barrier;
  Major = significant friction; Minor; Nit), location (`file:line` or screen/step), the user
  problem in one sentence (who is affected and how), recommended change, confidence.
- Ground findings in the flow or code you examined; no generic design advice. Prefer
  specific wording and interaction fixes.
- Use the findings table from `templates/review-report.md`.
