---
name: agent-review
description: Run parallel specialist agent reviews (code, security, UX, UI) on a branch, diff or PR and merge them into one prioritised report. Use before opening or merging a PR, or when the user asks for an agent review, full review or multi-angle review.
argument-hint: "[base-branch | PR number | paths] [--only code,security,ux,ui]"
---

# Agent review

Orchestrates four independent reviewers, each defined by its own skill:
`review-code`, `review-security`, `review-ux`, `review-ui`. Read-only: no reviewer edits files.

## Steps

1. **Resolve scope.** Argument, else current branch vs the default branch. Collect
   `git diff base...HEAD --stat` and the changed file list. If the diff is empty, say so and stop.
   For a PR number, use `gh pr diff` / `gh pr view`.
2. **Choose reviewers.** Default all four. `--only` restricts. Skip UX and UI automatically when
   no user-facing files changed (components, styles, templates, copy, CLI output, assets) and
   say they were skipped and why.
3. **Launch reviewers in parallel**, in a single message with one Agent call each:
   - `subagent_type: general-purpose`, `model: sonnet`. Use `opus` for security only when the
     diff touches auth, payments, crypto or multi-tenant boundaries, and state that choice.
   - Prompt each with: the scope (base ref, file list, PR number), an instruction to read
     and follow `.claude/skills/review-<kind>/SKILL.md` and `templates/review-report.md`
     exactly, that it is read-only, and to return only its findings table plus "Not reviewed".
   - Keep reviewers independent: do not share your own opinions or other reviewers' output.
4. **Consolidate** into `templates/review-report.md` format:
   - Merge duplicates across reviewers (keep both reviewer names); resolve severity conflicts
     toward the higher severity when a security or data-loss impact exists.
   - Spot-check every Blocker and any Low-confidence finding against the code yourself;
     drop findings you cannot confirm or label them "unverified".
   - Order by severity, then by reviewer area. Give an overall verdict:
     Block (any confirmed Blocker), Approve with changes (Major only), or Approve.
5. **Save** the report to `docs/reviews/<branch-or-pr>-<date>.md` only if the user asks;
   otherwise print it. Offer to fix the confirmed findings or to paste the summary into the PR.

## Rules
- Reviewers report problems; they do not apply fixes. Fixing is a separate step the user approves.
- Never claim a check was done that was not (for example visual checks without a running app).
- Cost note: four subagents per run. For small diffs suggest `--only`.
