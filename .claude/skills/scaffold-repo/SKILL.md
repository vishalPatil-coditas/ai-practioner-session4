---
name: scaffold-repo
description: Create the project repo skeleton and one folder per module from docs/plan.md, with placeholder design/spec/tasks/test-cases files. Use after /plan-from-requirements, or when the user asks to scaffold or set up the project structure.
argument-hint: "[project-slug]"
---

# Scaffold repo

Step 3 of the pipeline. Input: `projects/<slug>/docs/plan.md` (module table + repo strategy).

## Steps

1. **Read** `plan.md` and the Technical constraints in `requirements.md`. Stop if the module
   table is missing.
2. **Confirm stack details** you still need (language, package manager, test runner, lint/format,
   CI provider). Ask in one batched question; only for items not already decided. Do not
   assume defaults. If the user wants the layout only with no code tooling, scaffold docs and
   folders only.
3. **Show the planned tree** and get a go-ahead before creating many files.
4. **Create the structure.**

   Monorepo (default):
   ```
   projects/<slug>/
     README.md                 project summary, module table, how to run (fill what is known)
     .gitignore
     docs/
       requirements.md  plan.md  (already present)
     modules/
       <module-slug>/
         README.md             one-line responsibility, link to spec
         design.md  spec.md  tasks.md  test-cases.md   (stubs from templates/)
         src/  tests/          (or the stack's convention)
     shared/                   only if the plan has shared code/contracts
     .github/workflows/        only if a CI provider was chosen
   ```
   Separate repos: create one top-level folder per module, each with the same module contents
   plus its own README and .gitignore, and a `docs/` repo (or folder) holding requirements and plan.
5. **Stubs.** Each stub file is the matching template with the title, Module ID and "Covers"
   lines pre-filled from the plan table, and body sections left as `TODO`. Do not overwrite a
   file that already has content.
6. **Basic tooling** (only for choices the user made): minimal manifest/config, lint and test
   runner config, a trivial passing smoke test per module, CI workflow running lint + tests.
   Keep it minimal; no business logic.
7. **Initialise git** only if the user asks.
8. **Report:** tree created, tooling chosen, anything skipped; next step
   `/module-specs <slug>`.

## Rules
- Module folder names must equal the slugs in the plan.
- Never delete or overwrite existing user files.
