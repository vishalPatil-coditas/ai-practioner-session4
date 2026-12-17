---
name: req-from-problem
description: Turn a problem statement (pasted text, file, ticket or email) into a structured requirements.md with IDs, scope, NFRs, constraints and open questions. Use at the start of any project, or when the user says "create requirements", "write requirements from this problem", or shares a client problem statement.
argument-hint: "[project-slug] [path-to-problem-statement | inline text]"
---

# Requirements from problem statement

Step 1 of the pipeline in CLAUDE.md. Output: `projects/<slug>/docs/requirements.md`.

## Steps

1. **Resolve inputs.** Get the project slug (kebab-case) and the problem statement from the
   arguments, a file the user points to, or the conversation. If either is missing, ask. If
   `projects/<slug>/docs/requirements.md` exists, read it and update instead of overwriting.
   If the input is a raw transcript or call notes, stop and run `/discovery-to-problem` first.
   If it is a `discovery-summary.md`, use it as the source: take the draft problem statement
   for section 1, build requirements from "Stated needs", "Success measures", "Constraints",
   "Decisions made" and "Out of scope", carry its open questions and contradictions into
   section 10 (do not resolve them), and cite the summary row numbers in the Source column.
   Do not promote "Ideas and opinions" or Single-voice items to requirements without flagging them.
2. **Read** `templates/requirements.md`.
3. **Analyse the statement.** Separate: stated needs, implied needs, constraints, unknowns.
   Never invent facts, numbers or integrations; put anything unclear into Open questions.
4. **Ask about technical constraints** (stack-neutral policy): language/framework, hosting/cloud,
   data stores, existing systems and integrations, compliance. Ask once, in a single batched
   question. If the user does not know, record "TBD" and add an open question.
5. **Write the file** following the template headings:
   - Goals with measurable success criteria (ask or flag when none are given)
   - Functional requirements as atomic, testable statements: `REQ-001`, with MoSCoW priority
   - Non-functional requirements `NFR-001` (performance, security, availability, compliance, cost)
   - Explicit in-scope and out-of-scope lists
   - Assumptions, risks, open questions with an owner
6. **Quality check before finishing:** each REQ is a single testable statement (no "and"
   hiding two behaviours); no vague words ("fast", "user-friendly") without a number; no
   solution detail leaking into requirements; IDs unique.
7. **Report:** file path, counts of REQ/NFR, the top open questions, and the next step:
   `/plan-from-requirements <slug>` after the user reviews and approves.

## Rules
- Requirements say *what*, never *how*.
- Keep the original problem statement verbatim in section 1.
