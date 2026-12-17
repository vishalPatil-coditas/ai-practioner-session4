# Plan: <Project Name>

- Status: Draft | In review | Approved
- Based on: docs/requirements.md (version/date)
- Repo strategy: monorepo | separate repos  (reason: <...>)

## 1. Approach summary
<5-10 lines: how the solution will be built and why.>

## 2. Architecture overview
<Short description plus a Mermaid diagram of modules and their interactions.>

```mermaid
flowchart LR
  A[module-a] --> B[module-b]
```

## 3. Modules
This table is the source of truth for `/scaffold-repo`, `/module-specs` and `/module-test-cases`.

| Module ID | Slug | Responsibility | Requirements covered | Depends on |
|-----------|------|----------------|----------------------|------------|
| MOD-example | example | | REQ-001 | none |

## 4. Technology decisions
| Decision | Choice | Alternatives considered | Rationale |
|----------|--------|-------------------------|-----------|

## 5. Milestones
| # | Milestone | Modules | Exit criteria | Est. effort |
|---|-----------|---------|---------------|-------------|
| M1 | | | | |

## 6. Build order and dependencies
<Ordered list; call out what can run in parallel.>

## 7. Requirements coverage
| Requirement | Module(s) | Milestone |
|-------------|-----------|-----------|
Every REQ/NFR must appear here. Flag any that do not.

## 8. Risks and mitigations
| Risk | Likelihood | Impact | Mitigation | Owner |
|------|-----------|--------|------------|-------|

## 9. Testing and delivery strategy
<Test levels, environments, CI/CD, release approach, definition of done.>

## 10. Open questions
