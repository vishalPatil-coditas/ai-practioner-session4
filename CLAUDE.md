# FDE Platform Repo

This repo holds org-wide skills and templates used by Forward Deployed Engineers to take any
project from problem statement to a tested, spec-driven codebase. It does NOT hold product code
itself, except under `projects/`.

## Layout

- `.claude/skills/` - the general skills (the pipeline below)
- `templates/` - output templates the skills read; edit these to change org standards
- `projects/<project-slug>/` - one folder per engagement (default location for generated repos)

## Pipeline (run in order, human review between each step)

0. `/discovery-to-problem`    -> `docs/discovery-summary.md` (only when the input is a transcript or call notes)
1. `/req-from-problem`        -> `docs/requirements.md`
2. `/plan-from-requirements`  -> `docs/plan.md` (includes the module list)
3. `/scaffold-repo`           -> repo skeleton, one folder per module
4. `/module-specs`            -> per module: `design.md`, `spec.md`, `tasks.md`
5. `/module-test-cases`       -> per module: `test-cases.md`

## Review and PR skills (run any time, usually before a PR)

- `/pr-guidelines` - org PR rules; `draft` a PR description or `check` a branch against the rules
- `/agent-review` - runs the four reviewers below in parallel and merges one report
  - `/review-code`, `/review-security`, `/review-ux`, `/review-ui` - each usable on its own
- Reviewers are read-only. Findings use severity Blocker / Major / Minor / Nit with `file:line`,
  fix and confidence (format in `templates/review-report.md`). Fixing is a separate, approved step.
- Subagents: set `model` explicitly (sonnet for reviews); never fable.

## Conventions (all skills follow these)

- **Stack-neutral.** Never assume language, framework, cloud or database. Ask the user each time
  (once per project) and record answers in `docs/requirements.md` under "Technical constraints".
- **Project location.** `projects/<slug>/` unless the user names another path. `<slug>` is kebab-case.
- **Stable IDs.** Requirements `REQ-001`, non-functional `NFR-001`, modules `MOD-<slug>`,
  tasks `T-<module>-001`, test cases `TC-<module>-001`. Never renumber; deprecate instead.
- **Traceability.** Every spec item, task and test case cites the REQ/NFR IDs it covers.
  Every REQ must map to at least one module and one test case.
- **Open questions.** Never invent facts. Unknowns go in an "Open questions" section and are
  surfaced to the user at the end of every skill run.
- **Idempotent.** If an output file already exists, read it and update it; do not overwrite user
  edits. Show a short summary of what changed.
- **Templates.** Read the matching file in `templates/` before writing an output. Keep its
  section headings; add sections only when needed.
- **Monorepo vs separate repos.** Default to a monorepo (`modules/<name>/`). Only choose separate
  repos if the user says modules ship independently, or have different owners or access control.
  `/scaffold-repo` asks and records the choice in `docs/plan.md`.
- **Finish each skill** with: files written, open questions, and the next skill to run.
