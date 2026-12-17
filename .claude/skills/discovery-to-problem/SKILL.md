---
name: discovery-to-problem
description: Extract a structured, evidence-backed discovery summary and a draft problem statement from one or more discovery call transcripts or meeting notes. Use before /req-from-problem when the input is a transcript, call notes, or several meetings, or when the user says "process this discovery transcript".
argument-hint: "[project-slug] [transcript file(s), oldest first]"
---

# Discovery transcript to problem statement

Step 0 of the pipeline. Inputs: transcript or notes files. Output:
`projects/<slug>/docs/discovery-summary.md`, which `/req-from-problem` then consumes.

Transcripts hold client data. Keep them under `projects/<slug>/inputs/` (gitignored). Do not
send their content to any external service or tool other than reading the local files and
subagents of this session.

## Steps

1. **Resolve inputs.** Get the project slug and file path(s). Multiple files: treat them as
   chronological, oldest first, and label them S1, S2... Ask if the order or date of a file is
   unclear. If `docs/discovery-summary.md` exists, read it and merge new sources into it
   (preserve user edits, add rows, mark changed ones).
2. **Identify speakers.** From file headers or the text, build the participant list and tag
   each as client or our team. If it cannot be determined, ask once; do not guess roles.
3. **Read** `templates/discovery-summary.md`. Read the transcript fully, in parts if long.
   For a transcript over roughly 1,500 lines, split it into chunks and extract each with a
   subagent (`general-purpose`, `model: sonnet`, never fable), giving each the section
   definitions, the speaker list and the evidence convention; then merge and de-duplicate
   the results yourself.
4. **Extract into the template sections.** Rules:
   - Every row carries evidence: source, timestamp (or line number) and speaker, with a short
     verbatim quote for needs, decisions, constraints and contradictions.
   - Separate **commitments** (needs, decisions, constraints) from **opinions and ideas**.
     A brainstormed idea or one person's preference is not a requirement unless confirmed.
   - Mark confidence: Explicit, Implied (state the basis), or Single-voice.
   - Weight client statements over our own team's; note when only our team said something.
   - Keep numbers, names, dates, system names exactly as spoken; flag ambiguous or
     possibly mis-transcribed terms rather than correcting them silently.
   - Ignore small talk, scheduling chatter and repeated filler.
5. **Detect conflicts and changes.** Where a later statement overrides or contradicts an
   earlier one (across or within meetings), record both in section 10. The later, more senior
   client statement wins only if it is clearly a decision; otherwise leave it as an open
   question for a named owner.
6. **Find gaps.** Compare what was said against what a build needs: users, goals and
   success measures, scope boundaries, data and integrations, security/compliance,
   volumes and performance, timeline, budget, who approves. List each missing item as an open
   question with why it matters. Do not fill gaps with assumptions.
7. **Write the draft problem statement** (section 1) last, only from sections 3-8: who, today's
   situation, desired outcome, boundaries. No solution detail beyond what the client stated.
8. **Verify** before finishing: pick the five most important rows and re-check their quotes
   against the source text; confirm no row lacks evidence; confirm no idea or opinion is
   listed as a need.
9. **Report:** file path, counts per section, the contradictions, the top open questions, and
   anything unprocessed. Tell the user to review the summary (especially sections 1, 4 and 10),
   take the open questions back to the client, then run
   `/req-from-problem <slug> projects/<slug>/docs/discovery-summary.md`.

## Rules
- Fidelity over polish: if the transcript does not say it, it is not in the summary.
- Never attribute a statement to a person unless the transcript does.
- Preserve existing user edits when updating; show a short summary of what changed.
