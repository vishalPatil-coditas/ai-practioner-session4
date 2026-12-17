---
name: plan-from-requirements
description: Create docs/plan.md (architecture overview, module breakdown, milestones, risks, requirement coverage) from an approved requirements.md. Use after /req-from-problem, or when the user asks to plan, break down or decompose a project into modules.
argument-hint: "[project-slug]"
---

# Plan from requirements

Step 2 of the pipeline. Input: `projects/<slug>/docs/requirements.md`. Output:
`projects/<slug>/docs/plan.md`.

## Steps

1. **Read** the requirements file and `templates/plan.md`. If requirements are missing or still
   have blocking open questions, stop and say so. If `plan.md` exists, update it.
2. **Confirm the repo strategy** with the user (one question): monorepo (default) or separate
   repos. Recommend separate repos only if modules ship independently, have different owners or
   access control. Record the choice and reason at the top of the plan.
3. **Confirm technology choices.** Any item still TBD in requirements section 7 must be asked
   about now, offering 2-3 options with trade-offs and a recommendation. Record in "Technology
   decisions". Do not assume a stack.
4. **Decompose into modules.** Aim for modules with one clear responsibility, a small interface
   and few dependencies. Typically 3-8 for a project; justify more. Give each a `MOD-<slug>`
   ID and kebab-case slug. Include cross-cutting modules (shared, infra, observability) only
   when genuinely needed.
5. **Fill the plan:** architecture summary with a Mermaid diagram, module table, milestones with
   exit criteria, build order (note parallelisable work), risks, testing and delivery strategy.
6. **Coverage check:** every REQ and NFR must map to at least one module and milestone in the
   coverage table. Fix gaps or flag them as open questions. Note any module that covers no
   requirement (candidate for removal).
7. **Report:** module list, milestones, coverage gaps, open questions; next step
   `/scaffold-repo <slug>` after the user approves the plan.

## Rules
- The module table is the contract for all later skills; keep slugs stable.
- Effort estimates are rough (S/M/L or days); label them as estimates.
