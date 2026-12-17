# FDE Platform Repo

Org-wide Claude Code skills and templates that help Forward Deployed Engineers (FDEs) take a project from a raw problem statement to a tested, spec-driven codebase.

This repo holds no product code. Generated project repos live under `projects/<project-slug>/` (e.g. `projects/dabba/`).

## What it does

You run a chain of slash commands (skills). Each one reads the previous output, fills in a template, and writes a document for a human to review before the next step.

| Step | Skill | Output |
|------|-------|--------|
| 0 | `/discovery-to-problem` | `docs/discovery-summary.md` (only if the input is a call transcript or notes) |
| 1 | `/req-from-problem` | `docs/requirements.md` |
| 2 | `/plan-from-requirements` | `docs/plan.md` (architecture and module list) |
| 3 | `/scaffold-repo` | repo skeleton, one folder per module |
| 4 | `/module-specs` | per module: `design.md`, `spec.md`, `tasks.md` |
| 5 | `/module-test-cases` | per module: `test-cases.md` |

### Review and PR skills

Run these any time, usually before a PR.

- `/pr-guidelines`: draft a PR description, or check a branch against the org PR rules.
- `/agent-review`: runs the four reviewers below in parallel and merges one prioritised report.
  - `/review-code`, `/review-security`, `/review-ux`, `/review-ui`: each also works on its own.

Reviewers are read-only. Findings are rated Blocker / Major / Minor / Nit, with `file:line`, a suggested fix and a confidence level. Fixing is a separate step you approve.

## Layout

```
.claude/skills/   the skills above
templates/        output templates the skills follow (edit these to change org standards)
projects/         one folder per engagement
CLAUDE.md         conventions every skill follows
```

## Conventions

- **Stack-neutral.** The skills ask for language, framework, cloud and database once per project and record the answers in `docs/requirements.md`.
- **Stable IDs.** `REQ-001`, `NFR-001`, `MOD-<slug>`, `T-<module>-001`, `TC-<module>-001`. IDs are never renumbered, only deprecated.
- **Traceability.** Every spec item, task and test case cites the REQ/NFR IDs it covers. Every REQ maps to at least one module and one test case.
- **No invented facts.** Unknowns go in an "Open questions" section and are shown at the end of each run.
- **Idempotent.** Re-running a skill updates existing files and keeps your edits.
- **Monorepo by default** (`modules/<name>/`). Separate repos only if modules ship independently or have different owners.

## Quick start

1. Open this repo in Claude Code.
2. Run `/discovery-to-problem` with a transcript, or `/req-from-problem` with a problem statement.
3. Review the output, then run the next skill in the table above.
