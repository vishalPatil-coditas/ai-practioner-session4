---
name: module-specs
description: Write design.md, spec.md and tasks.md for each module (or one named module) from requirements.md and plan.md. Use after /scaffold-repo, or when the user asks for module specs, design docs or task breakdowns.
argument-hint: "[project-slug] [module-slug | all]"
---

# Module specs, design and tasks

Step 4 of the pipeline. Inputs: `docs/requirements.md`, `docs/plan.md`, module stubs.
Outputs per module: `design.md`, `spec.md`, `tasks.md`.

## Steps

1. **Resolve scope.** Project slug and module slug (default: all modules in plan order, so
   dependencies are specified before dependents). Read requirements, plan and the three templates
   (`templates/design.md`, `spec.md`, `tasks.md`).
2. **For each module**, read its stub and the specs of modules it depends on (to match
   interfaces exactly). Then:
   - **design.md**: purpose and boundaries, context diagram, components, data model, key flows
     including error paths, design decisions with rationale, cross-cutting concerns.
   - **spec.md**: every public interface with inputs, outputs, errors, pre/postconditions;
     numbered behaviour rules (`BR-1`...) that are each testable; data contracts; dependencies and
     failure handling; module-level NFR targets; configuration.
   - **tasks.md**: ordered implementation tasks `T-<slug>-001`..., each citing the REQ/NFR it
     covers, dependencies and a size (S/M/L). Include tasks for tests, config and docs.
3. **Consistency checks:**
   - Every interface another module calls exists in the callee's spec with the same shape.
   - Every REQ/NFR assigned to the module in the plan is covered by at least one spec item and task.
   - No behaviour is specified that traces to no requirement (flag as gold-plating or add a REQ question).
   - Stack-specific detail appears only where the chosen stack is recorded in the plan.
4. **Open questions** go in each file's last section; do not guess.
5. **Report:** per-module summary (interfaces, rule count, task count), cross-module mismatches,
   open questions; next step `/module-test-cases <slug>` after review.

## Rules
- Specs describe behaviour precisely enough that two engineers would build the same thing and a
  tester could write tests without asking questions.
- Preserve user edits in existing files; update only what the inputs changed.
