---
name: pr-guidelines
description: Org pull request standards, and a helper to draft a PR title/description or check a branch against them before opening a PR. Use when the user asks to prepare, write, check or review a PR description, branch name, commit history or PR readiness.
argument-hint: "[draft | check] [base-branch]"
---

# PR guidelines

Read `templates/pr-template.md` for the description format. Modes: **draft** (default) writes a
PR title and body; **check** audits the branch against the rules below. Never push, open or
merge a PR unless the user asks; if asked to open one, use `gh pr create` with the drafted body.

## Org rules

**Size and scope**
- One logical change per PR. Target under ~400 changed lines excluding generated files and
  lockfiles; larger changes must be split or justified in the description.
- No drive-by refactors, formatting churn or unrelated fixes. Mechanical changes (renames,
  formatting) go in their own PR.

**Branches and commits**
- Branch: `<type>/<ticket>-<short-slug>`, e.g. `feat/PROJ-123-add-export`.
  Types: feat, fix, refactor, docs, test, chore.
- Commits: imperative subject under 72 chars, optional `type:` prefix, body explains *why*.
  Each commit builds and passes tests. Squash fixup/WIP commits before review.
- Never commit secrets, `.env` files, credentials, customer data or large binaries.

**Title and description**
- Title: `<type>: <what changed>` with ticket ID, under 72 chars.
- Description follows the template: summary, changes, traceability (REQ/MOD/TC IDs), how to
  test, screenshots for UI, risk and rollout, checklist. Delete no sections; write "N/A" with reason.

**Quality gates**
- CI green: lint, type checks, tests, build.
- New behaviour has tests; changed behaviour updates `spec.md` and `test-cases.md`.
- Agent review (`/agent-review`) run and all Blocker/Major findings fixed or explicitly
  answered in the PR.
- At least one human approval; author does not self-merge unless the repo policy allows it.
- Breaking changes, migrations and config changes are called out at the top of the description,
  with a rollback plan.

## Draft mode
1. Determine base (argument, else default branch) and read `git log base..HEAD` and
   `git diff base...HEAD --stat`, then the diff itself for substance.
2. Infer REQ/MOD IDs from the touched module folders and the specs; if unsure, ask.
3. Fill the template from facts in the diff. Do not claim tests pass unless you ran them. Mark
   unknowns `TODO` and list them for the user.
4. Output the title and body as markdown ready to paste.

## Check mode
Run through every rule above against the branch and report a table: rule, pass/fail/unknown,
evidence, fix. Flag oversized diffs, mixed concerns, bad commit messages, files that look like
secrets, missing tests or spec updates. End with a ready / not-ready verdict.
