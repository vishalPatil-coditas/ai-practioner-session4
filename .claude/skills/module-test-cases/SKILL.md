---
name: module-test-cases
description: Write test-cases.md for each module (or one named module) from its spec.md, with a requirement-to-test coverage matrix. Use after /module-specs, or when the user asks for test cases, a test plan or QA scenarios per module.
argument-hint: "[project-slug] [module-slug | all]"
---

# Module test cases

Step 5 of the pipeline. Inputs: each module's `spec.md` and `design.md`, plus
`docs/requirements.md`. Output per module: `test-cases.md`.

## Steps

1. **Resolve scope** (default: all modules). Read `templates/test-cases.md`, the module spec
   and design, and the REQ/NFR text for the IDs the module covers.
2. **Derive test cases systematically** from the spec, not from intuition:
   - one or more **positive** cases per interface and behaviour rule
   - **negative** cases per documented error and per input constraint
   - **boundary/edge** cases (empty, max, duplicates, ordering, time, concurrency where relevant)
   - **integration** cases for each dependency, including dependency failure and timeout
   - **NFR** cases (performance, security, resilience) with the numeric target from the spec
3. **Write each case** as `TC-<slug>-001`...: type, level, covers (REQ + BR IDs), preconditions,
   numbered steps, expected result, priority (P0 = core path or security, P1 = important, P2 = rest).
   Expected results must be observable and exact; no "works correctly".
4. **Test data and environment** section: fixtures, mocks, how external systems are simulated.
5. **Coverage matrix:** every REQ/NFR/BR for the module maps to at least one case. List gaps
   under "Not covered / deferred" with a reason; never silently skip.
6. **Report:** per-module case counts by type and priority, coverage gaps, requirements with
   only one test case, open questions. Mention that the project-wide check (every REQ has a test)
   can be done from the matrices.

## Rules
- Tests derive from the spec; if the spec is ambiguous, raise a question instead of picking an answer.
- Keep cases atomic: one expected outcome each.
- Preserve existing cases and IDs; add new ones, mark removed ones as deprecated.
