# Plan: Dabba

- Status: Draft
- Based on: docs/requirements.md (Draft, last updated 2026-12-17)
- Repo strategy: monorepo (reason: one TypeScript team and one deployable backend; shared types between apps and backend; no evidence of independent release cadence, separate owners or separate access control. Confirmed by the user 2026-12-17.)

## 1. Approach summary
Dabba is built as one TypeScript monorepo: a NestJS modular monolith backend (one Nest module per
backend module, one deployable, one PostgreSQL database), three React Native + Expo mobile apps
(customer, cook, rider) and a React + Vite web app for the operations team. The launch scale
(15 cooks, 2,000 subscribers) does not justify microservices; a modular monolith keeps the money
ledger and the cook capacity cap transactionally consistent, and the module boundaries keep a later
split possible. Modules talk through typed service interfaces and domain events defined in the shared
`platform` contracts; no module reads another module's tables.

Three design choices drive the plan because they carry the most risk:
1. **Capacity and substitution** are enforced in one place (`orders`) inside database transactions,
   so a cook's declared daily capacity cannot be exceeded under concurrent skips and substitutions
   (REQ-024, NFR-003).
2. **Money** lives in an append-only double-entry style ledger (`billing`); every credit, compensation,
   commission, deposit and payout is an entry tied to its causing event (NFR-004, NFR-008).
3. **Rider app is offline-first**: it never blocks on the network, stores every mark locally, shows
   "saved on phone" until the server confirms, and syncs idempotently (NFR-002).

Release 1 is delivered in milestones M0 to M6. Release 2 ("Later") is M7. Effort figures are rough
estimates only; budget, timeline and team size are unknown (OQ-02).

## 2. Architecture overview
Four client apps call one backend through a REST + OpenAPI API. The backend is a set of Nest modules
sharing one PostgreSQL database (AWS Mumbai region, `ap-south-1`) but with module-owned schemas.
External services: Razorpay (pay-in, refunds, bank-transfer payouts), Google Maps Platform (geocoding,
distance/time, route proposals), FCM push and the WhatsApp Business API (notifications only, not
group coordination).

```mermaid
flowchart LR
  subgraph Clients
    CA[customer-app]
    KA[cook-app]
    RA[rider-app<br/>offline-first]
    OW[ops-web]
  end

  subgraph Backend["Backend: NestJS modular monolith + PostgreSQL"]
    ID[identity]
    CAT[catalog]
    SUB[subscriptions]
    ORD[orders]
    DEL[delivery]
    BIL[billing]
    NOT[notifications]
    PLT[platform<br/>contracts, audit, jobs, config]
  end

  subgraph External
    RZP[Razorpay]
    GMP[Google Maps]
    FCM[FCM push]
    WA[WhatsApp Business API]
  end

  CA --> ID & CAT & SUB & BIL
  KA --> ID & CAT & ORD
  RA --> ID & DEL
  OW --> ID & ORD & DEL & BIL & NOT

  SUB --> CAT
  SUB --> BIL
  ORD --> CAT
  ORD --> SUB
  ORD --> BIL
  ORD --> NOT
  DEL --> ORD
  DEL --> CAT
  DEL --> BIL
  DEL --> NOT
  CAT --> ID
  SUB --> ID
  BIL -. events .-> DEL
  ID & CAT & SUB & ORD & DEL & BIL & NOT --> PLT

  BIL --> RZP
  CAT --> GMP
  DEL --> GMP
  NOT --> FCM
  NOT --> WA
```

Notes on the diagram:
- Solid arrows are code dependencies (caller depends on callee). The dotted arrow shows `billing`
  consuming domain events published by `delivery` (stage times and fault decisions) without a code
  dependency, which avoids a `delivery` <-> `billing` cycle.
- Every backend module depends on `platform` (shared contracts, audit log, scheduled jobs, config).
- Daily rhythm: subscriptions generate the day's order book in `orders`; `orders` enforces capacity
  and substitution until the cut-off; `delivery` proposes routes, tracks pickup and drop times and
  box returns; `billing` turns every outcome (skip credit, undelivered credit, late skip charge,
  commission, payout) into ledger entries.

## 3. Modules
This table is the source of truth for `/scaffold-repo`, `/module-specs` and `/module-test-cases`.

Twelve modules, more than the usual 3-8. Justification: four are separate client apps with different
users, devices and release channels (three mobile, one web), and cannot be merged without mixing
codebases. The other eight are Nest modules inside a single backend deployable, each with one
responsibility. `orders` and `delivery` are kept apart because capacity/substitution (a consistency
problem) and routing/offline sync (a field-operations problem) change for different reasons.

| Module ID | Slug | Responsibility | Requirements covered | Depends on |
|-----------|------|----------------|----------------------|------------|
| MOD-platform | platform | Monorepo tooling, CI/CD, AWS infrastructure, shared TypeScript contracts (API types, domain events), config, scheduled-job runner, audit log, i18n framework, observability, security baseline | NFR-001, NFR-005, NFR-006, NFR-007, NFR-008, NFR-009, NFR-010, NFR-011 | none |
| MOD-identity | identity | Accounts and roles (customer, cook, rider, ops), phone-number verification, authentication and sessions, ops-led cook registration (ID, kitchen check) | REQ-014, REQ-057, NFR-006 | platform |
| MOD-catalog | catalog | Cook profiles and kitchen location, weekly menu, dish allergen and diet tags, daily capacity with weekday defaults, cook-set prices, nearby-cook search within the delivery-time limit, diet filtering, ratings, new-cook boost | REQ-001, REQ-011, REQ-015, REQ-016, REQ-022, REQ-023, REQ-025, REQ-048, REQ-058, REQ-059 | platform, identity |
| MOD-subscriptions | subscriptions | Monthly subscription lifecycle, free trial (one per phone), dietary restrictions, skip, pause, redirect with 6-hour cut-off, shared subscriptions, late-skip charging rule | REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-010, REQ-011, REQ-012, REQ-013, REQ-014, REQ-046 | platform, identity, catalog, billing |
| MOD-orders | orders | Daily order book per cook, capacity enforcement under concurrency, cook "cannot cook" reports, automatic substitute selection (nearest, diet match, spare capacity), no-substitute handling, per-meal status for ops | REQ-006, REQ-009, REQ-024, REQ-027, REQ-028, REQ-029, REQ-039, REQ-040, REQ-047, NFR-003 | platform, catalog, subscriptions, billing, notifications |
| MOD-delivery | delivery | Route proposal and ops adjustment, rider task list, stage timestamps (ready, picked up, delivered), offline-safe mark sync API, reception handover (photo or name), steel box custody, returns and deposit trigger, fault attribution, lateness and offline detection | REQ-020, REQ-030, REQ-031, REQ-032, REQ-034, REQ-035, REQ-036, REQ-037, REQ-038, REQ-049, REQ-050, REQ-051, REQ-052, REQ-053, REQ-054, REQ-055, REQ-056, NFR-002, NFR-005 | platform, orders, catalog, billing, notifications |
| MOD-billing | billing | Append-only ledger, customer payments and refunds via Razorpay, credits and compensation, commission, box deposits, weekly cook payouts, month-end reconciliation report, compensation rules and cost allocation to the party at fault | REQ-003, REQ-008, REQ-009, REQ-017, REQ-018, REQ-019, REQ-021, REQ-026, REQ-041, REQ-042, REQ-043, REQ-044, REQ-045, REQ-046, REQ-049, REQ-058, NFR-004, NFR-008 | platform |
| MOD-notifications | notifications | Delivery of messages over FCM push and WhatsApp Business API (templates, opt-in), alert rules and routing for ops (cook cannot cook, no substitute, pickup/delivery late, rider offline or unsynced), cook order-change notices | REQ-029, REQ-039, REQ-047, REQ-053, REQ-054, NFR-005 | platform |
| MOD-customer-app | customer-app | Mobile app: find cooks, subscribe and pay, dietary needs, skip/pause/redirect, free trial, box deposit view, ratings, shared subscription | REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-010, REQ-012, REQ-013, REQ-015, REQ-049 | platform, identity, catalog, subscriptions, billing |
| MOD-cook-app | cook-app | Mobile app (English + local language): weekly menu, dish tags, daily capacity, prices, "cannot cook" report, order and substitution list, payout view | REQ-022, REQ-023, REQ-025, REQ-027, REQ-029, REQ-048, NFR-011 | platform, identity, catalog, orders |
| MOD-rider-app | rider-app | Mobile app (English + local language), offline-first: pickup/drop list, mark pickup, delivery, reception handover and box return offline, "saved on phone" vs "recorded" status, box collection | REQ-030, REQ-031, REQ-032, REQ-033, REQ-034, REQ-036, REQ-050, REQ-051, REQ-052, NFR-002, NFR-011 | platform, identity, delivery |
| MOD-ops-web | ops-web | Web app for the ops team: cook registration, day board of every meal's status, alerts inbox, route adjustment, unreturned boxes, month-end report download | REQ-037, REQ-040, REQ-044, REQ-056, REQ-057 (plus alert views for REQ-039, REQ-047, REQ-053, REQ-054) | platform, identity, orders, delivery, billing, notifications |

## 4. Technology decisions
Chosen by the user on 2026-12-17 unless marked otherwise.

| Decision | Choice | Alternatives considered | Rationale |
|----------|--------|-------------------------|-----------|
| Language | TypeScript across backend and all apps | n/a (chosen in requirements section 7) | One language, shared types and validation between apps and backend |
| Repo layout | Monorepo, `modules/<name>/` | Separate repos | Single team, shared contracts, one CI; no independent release or ownership need |
| Mobile apps | React Native + Expo | Flutter; native Android first | Keeps TypeScript and shared types; offline store available; one team. Needs native modules for background sync and camera |
| Ops web app | React + Vite single-page app | Next.js; React-admin/Refine | Internal tool behind login, no SEO or SSR need; shares types and components |
| Backend | NestJS modular monolith, REST + OpenAPI | Fastify/Express microservices; serverless functions | Fits launch scale; module per domain; transactions for ledger and capacity; simpler operations |
| Cloud | AWS, Mumbai region (`ap-south-1`) | GCP Mumbai; Azure Central India | India data residency for the data-protection law (NFR-006); mature managed services |
| Database | PostgreSQL on AWS RDS | Cloud SQL; Azure Postgres | Relational starting preference (A-27); strong transactions and row locking for capacity and ledger |
| Payments | Razorpay (UPI, cards, refunds, bank payouts via RazorpayX) | Cashfree; Stripe | One vendor for pay-in and weekly cook payouts, plus settlement data for reconciliation. **Provisional**: Shatakshi owns OQ-18 |
| Maps and location | Google Maps Platform | Mapbox/OSM; postcode-only | Best India address quality; time-based distance (A-20) and route proposals (REQ-055) |
| Notifications | FCM push + WhatsApp Business API (notification use only) | WhatsApp only; push + SMS | Push is free; WhatsApp reaches cooks and customers outside the app. Not used for coordination groups (resolves part of OQ-28) |
| Release placement of dietary and cook notifications | Release 1 | Dietary R1 only; both Later | Substitution (R1) needs diet matching; allergy safety (resolves OQ-31) |

**Still to decide, low stakes, in `/module-specs` (none blocks the module list):** CI provider (depends
on where the repo is hosted), infrastructure-as-code tool, background job queue (database-backed vs
managed queue), mobile offline store library, authentication approach (OTP provider, session model),
error tracking and logging stack, web hosting for ops-web.

## 5. Milestones
Effort figures are **rough estimates in person-weeks**, accuracy about +/-50%, with no team size,
budget or date known (OQ-02). Do not treat them as commitments.

| # | Milestone | Modules | Exit criteria | Est. effort |
|---|-----------|---------|---------------|-------------|
| M0 | Foundations | platform, identity (accounts, auth) | Monorepo builds; CI runs lint, tests and builds for all modules; staging environment on AWS with Postgres; four roles can log in with phone OTP; audit log and i18n skeleton in place | ~5 pw (M) |
| M1 | Cook onboarding and catalog | identity (cook registration), catalog, cook-app, ops-web (registration) | Ops registers a cook with ID and kitchen check; cook publishes a weekly menu with tags, daily capacity with weekday defaults and own prices; cook-app works in English and the local language (OQ-19 closed) | ~9 pw (M) |
| M2 | Subscribe and pay | subscriptions (core, trial, dietary), billing (ledger core, Razorpay pay-in, commission), catalog (search), customer-app | A customer finds a diet-safe cook within the delivery-time limit, takes a free trial (once per phone), subscribes and pays monthly in advance; payment and commission are ledger entries | ~15 pw (L) |
| M3 | Daily operations | subscriptions (skip, pause, redirect, cut-off), orders, billing (credits, late-skip charge), notifications (push, WhatsApp, cook and ops alerts), cook-app and customer-app updates | Skips/pauses/redirects before the 6-hour cut-off become credits for next month; late skips are charged; a cook reports "cannot cook" and the system picks a diet-matched nearest substitute or alerts ops and credits the customer; concurrency test proves 0 capacity violations | ~17 pw (L) |
| M4 | Delivery | delivery, rider-app, ops-web (day board, routes, boxes), notifications (lateness, offline rules) | Routes proposed and adjustable; rider marks pickups, drops, reception handovers and box returns with no network and sees "saved on phone" until synced; stage times recorded; late and offline alerts reach ops; unreturned boxes listed; offline sync test has 0 lost marks | ~20 pw (L) |
| M5 | Money close | billing (weekly payouts, deposits, reconciliation), ops-web (report), customer-app (deposit) | Weekly cook payout run via bank transfer; box deposit charged and refunded; month-end report downloads and shows 0 rupees unexplained on a simulated month including skips, undelivered meals and commission | ~7 pw (M) |
| M6 | Release 1 hardening and launch | all | Load test at 15 cooks / 2,000 subscribers passes agreed targets (set in `/module-specs`, A-29); security and privacy review done; legal review of data protection (OQ-23) and food-safety duties (OQ-09) closed; full-day dry run with real cooks and riders; runbooks and rollback ready | ~6 pw (M) |
| M7 | Release 2 (Later) | catalog (ratings, boost), billing (compensation, cost allocation), delivery (fault decision), subscriptions (shared), customer-app | Ratings and listing order; new-cook boost; compensation as full meal credit for late, wrong, missing; fault decided from stage times and cost charged to the party at fault; shared subscriptions | ~10 pw (M) |

Release 1 total about 79 pw; Release 2 about 10 pw (estimates).

## 6. Build order and dependencies
1. **M0** `platform` first, then `identity`. Everything else depends on them.
2. **M1** `catalog` and `cook-app` together; `ops-web` registration screens in parallel.
3. **M2** `billing` core (ledger, Razorpay pay-in) can start with M1 since it depends only on
   `platform`. `subscriptions` starts when `catalog` and a billing charge interface exist.
   `customer-app` can start against the published OpenAPI spec and mocks.
4. **M3** `orders` needs `subscriptions` and `catalog`. `notifications` core (FCM and WhatsApp
   plumbing, template approval) should start in M1 because WhatsApp Business verification and template
   approval have external lead time.
5. **M4** `delivery` needs `orders`. `rider-app` offline store and sync can be prototyped early (it is
   the highest-risk client) against a stubbed delivery API.
6. **M5** payouts and reconciliation depend on ledger entries from M2 to M4; deposits need box
   events from `delivery`.
7. **M6** after M5. **M7** after Release 1 is live.

**Parallelisable:** the four client apps with their backend modules once OpenAPI contracts exist;
`billing` core and `catalog`; `notifications` plumbing and everything else; rider-app offline
prototype and `orders`. **Strictly sequential:** `platform` -> `identity` -> everything;
`subscriptions` -> `orders` -> `delivery`.

## 7. Requirements coverage
Milestone shown is where the requirement is complete. "M7" means Later.

| Requirement | Module(s) | Milestone |
|-------------|-----------|-----------|
| REQ-001 | catalog, customer-app | M2 |
| REQ-002 | subscriptions, customer-app | M2 |
| REQ-003 | billing, subscriptions, customer-app | M2 |
| REQ-004 | subscriptions, customer-app | M3 |
| REQ-005 | subscriptions, customer-app | M3 |
| REQ-006 | subscriptions, orders, customer-app | M3 |
| REQ-007 | subscriptions | M3 |
| REQ-008 | subscriptions, billing | M3 |
| REQ-009 | orders, billing | M3 |
| REQ-010 | subscriptions, customer-app | M2 |
| REQ-011 | catalog (search filter), subscriptions, orders (substitution) | M2, M3 |
| REQ-012 | subscriptions, customer-app | M7 |
| REQ-013 | subscriptions, customer-app | M2 |
| REQ-014 | identity, subscriptions | M2 |
| REQ-015 | catalog, customer-app | M7 |
| REQ-016 | catalog | M7 |
| REQ-017 | billing | M7 |
| REQ-018 | billing | M7 |
| REQ-019 | billing | M7 |
| REQ-020 | delivery (stage times recorded in M4) | M7 |
| REQ-021 | billing | M7 |
| REQ-022 | catalog, cook-app | M1 |
| REQ-023 | catalog, cook-app | M1 |
| REQ-024 | orders, catalog | M3 |
| REQ-025 | catalog, cook-app | M1 |
| REQ-026 | billing | M5 |
| REQ-027 | orders, cook-app | M3 |
| REQ-028 | orders | M3 |
| REQ-029 | notifications, orders, cook-app | M3 |
| REQ-030 | delivery, rider-app | M4 |
| REQ-031 | delivery, rider-app | M4 |
| REQ-032 | delivery, rider-app | M4 |
| REQ-033 | rider-app | M4 |
| REQ-034 | delivery, rider-app | M4 |
| REQ-035 | delivery | M4 |
| REQ-036 | delivery, rider-app | M4 |
| REQ-037 | delivery, ops-web | M4 |
| REQ-038 | delivery | M4 |
| REQ-039 | notifications, orders, ops-web | M3 |
| REQ-040 | orders, delivery, ops-web | M4 |
| REQ-041 | billing | M2 |
| REQ-042 | billing | M3 |
| REQ-043 | billing | M5 |
| REQ-044 | billing, ops-web | M5 |
| REQ-045 | billing | M2 |
| REQ-046 | subscriptions, billing | M3 |
| REQ-047 | notifications, orders | M3 |
| REQ-048 | catalog, cook-app | M1 |
| REQ-049 | billing, delivery, customer-app | M5 |
| REQ-050 | delivery, rider-app | M4 |
| REQ-051 | rider-app, delivery | M4 |
| REQ-052 | rider-app, delivery | M4 |
| REQ-053 | notifications, delivery | M4 |
| REQ-054 | notifications, delivery | M4 |
| REQ-055 | delivery | M4 |
| REQ-056 | ops-web, delivery | M4 |
| REQ-057 | identity, ops-web | M1 |
| REQ-058 | billing, catalog | M2 |
| REQ-059 | catalog | M7 |
| NFR-001 | platform (all modules; verified by load test) | M6 |
| NFR-002 | rider-app, delivery | M4 |
| NFR-003 | orders | M3 |
| NFR-004 | billing | M2 onward, verified M5 |
| NFR-005 | delivery, orders, notifications | M4, verified M6 |
| NFR-006 | platform, identity | M0, review M6 |
| NFR-007 | platform (process and legal review) | M6 (duties undefined, OQ-09) |
| NFR-008 | platform (audit log), billing (ledger) | M0, M5 |
| NFR-009 | platform | M6 (target TBD) |
| NFR-010 | platform | not plannable until OQ-02 is answered |
| NFR-011 | cook-app, rider-app, platform (i18n) | M1, M4 |

**Coverage check result:** all 59 REQs and 11 NFRs map to at least one module and milestone. No module
is without a requirement. `platform` covers only NFRs; it is kept because the monorepo, CI, AWS
infrastructure and shared contracts are needed by every module. Gaps and weak spots to resolve:
- NFR-007 (compliance) and NFR-009 (availability) have no concrete target or duty list, so no
  testable exit criterion yet (OQ-09, OQ-29).
- NFR-010 (cost) cannot be planned without a budget (OQ-02).
- REQ-020 is split: stage times are recorded in M4, but the fault decision ships in M7, so
  compensation disputes in Release 1 are handled manually by ops.

## 8. Risks and mitigations
Owner is a proposed role, not an assigned person.

| Risk | Likelihood | Impact | Mitigation | Owner |
|------|-----------|--------|------------|-------|
| Launch is 15 cooks for 2,000 subscribers (about 133 meals per cook per day, A-03); if one cook cannot cook, other cooks rarely have spare capacity, so most substitutions will fail and become credits | High | High | Confirm real capacity per cook (OQ-03, OQ-25 values); model substitution capacity in M3 with realistic numbers; make no-substitute handling and ops alert first-class | Product owner |
| Rider app offline behaviour (hangs, lost or conflicting marks, P8) | Medium | High | Offline-first design; build a prototype early (see section 6); idempotent mark IDs; device tests with network off; Expo background-sync limits checked in the prototype | Rider-app lead |
| Capacity cap broken by concurrent skips, substitutions and order generation | Medium | High | Single enforcement point in `orders` with row locks or serialisable transactions; concurrency tests (NFR-003) | Backend lead |
| Ledger does not tally at month end (the pilot's problem, M3) | Medium | High | Append-only ledger, every entry tied to an event, reconciliation tested on simulated months in M5, Razorpay settlement data compared; find the pilot cause (OQ-18) | Billing lead, Finance |
| WhatsApp Business API needs business verification, opt-in and approved message templates (external lead time) | High | Medium | Start the Meta application and template drafts at M1; push (FCM) is the fallback channel | Backend lead |
| Razorpay payout (RazorpayX) account and KYC take time; provider choice not confirmed by Finance | Medium | Medium | Confirm provider with Shatakshi before M2 (OQ-18); abstract the payment provider behind an interface | Finance, Product owner |
| 6-hour cut-off (about 6:30 am for a 12:30 pm delivery) is too late for cooks who shop early (K3) | Medium | Medium | Cut-off is a configuration value; confirm with Rahul (OQ-04); cook notifications are in Release 1 (OQ-31) | Operations |
| Dietary or allergy mistakes; food-safety duties undefined (OQ-09) | Low | High | Cook tags, system filters in search and substitution; legal and food-safety review in M6; tag audit trail | Product owner |
| Compensation disputes before Release 2 (fault decision ships in M7) | Medium | Medium | Stage times recorded from M4; ops handles disputes manually until M7 | Operations |
| Free trial abuse with extra SIM cards (A-12) | Medium | Low | Accept for Release 1; add device or payment check later | Product owner |
| Google Maps cost or quota at routes and searches | Low | Low | Cache geocodes; compute distance matrices once per day; budget alert | Backend lead |
| Budget, timeline and team size unknown (OQ-02); estimates may be far off | High | High | Treat estimates as relative sizes; re-plan once a team and date are known | User, Aniruddha |
| Single short auto-transcribed discovery call; terms such as "permission = commission" interpreted | Medium | Medium | Confirm interpreted terms in the follow-up call (A1) before `/module-specs` | Product owner |
| Number of riders, ops users and pilot facts unknown (OQ-17, OQ-21); the "existing app that hangs" may be reusable code | Medium | Medium | Close OQ-17, OQ-21 and the rider count before M4 sizing | Operations, Delivery lead |

## 9. Testing and delivery strategy
- **Test levels (per module, detailed in `/module-test-cases`):** unit tests; integration tests against
  a real PostgreSQL instance (containerised); API contract tests against the OpenAPI spec; end-to-end
  tests for the main journeys per app (subscribe and pay; skip/pause/redirect; cook cannot cook and
  substitute; offline delivery marking; month-end reconciliation).
- **Targeted high-risk tests:** concurrency tests for the capacity cap (NFR-003); property-based tests
  that ledger entries always balance and month-end difference is 0 (NFR-004); offline/airplane-mode and
  sync-conflict tests on real Android devices for rider-app (NFR-002); time-travel tests for the cut-off,
  12:30 pm window and weekly payout schedule; load test at launch volume (NFR-001).
- **Environments:** local, shared staging on AWS (`ap-south-1`) with Razorpay test mode and a WhatsApp
  test number, production. Seed data for 15 cooks and 2,000 subscribers is used for load and
  reconciliation runs. Production data is never copied to lower environments (NFR-006).
- **CI/CD:** every pull request runs lint, type-check, unit and integration tests for changed modules
  and the shared contracts; main deploys the backend and ops-web to staging automatically; production
  deploys are manual and gated. Mobile builds through Expo EAS with internal test tracks first.
  CI provider and IaC tool are decided in `/module-specs`.
- **Release approach:** Release 1 goes live in one city (A-20) after a full-day dry run in M6, starting
  with the free trial and a small group of cooks if the user wants a soft launch (open question below).
  Feature flags for Release 2 features. Backwards-compatible database migrations; a tested rollback.
- **Definition of done (per task and module):** code reviewed (using `/agent-review`); tests written
  from the spec's acceptance criteria pass; every requirement ID cited in the spec has a passing test
  case; audit log entries exist for money and fault decisions; no open Blocker or Major review
  findings; docs and OpenAPI updated; strings are translatable in the cook and rider apps.

## 10. Open questions
Carried from requirements section 10 where they still matter to planning, plus new ones found while
planning. Numbering follows the requirements file; new items start at OQ-32.

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-02 | Target date, budget and team size. Effort estimates here are unsized without them. | User, Aniruddha | Before M0 |
| OQ-03 | Subscriber count for the 50-cook phase; is about 133 subscribers (meals) per cook per day right? | Aniruddha, Rahul | Before M3 |
| OQ-09 | Food-safety and licensing duties for the platform and cooks. | Aniruddha | Before M6 |
| OQ-11 | Commission rate; price change effect on prepaid subscribers; how ratings are collected. | Aniruddha, Shatakshi | Before M2 |
| OQ-18 | Payment provider is provisionally Razorpay; Finance must confirm. Taxes, and the cause of last month's book difference. | Shatakshi | Before M2 |
| OQ-20 | Which city, and the delivery-time limit around kitchens (needed for catalog search). | Aniruddha | Before M1 |
| OQ-21 | Pilot facts and whether the existing rider app (the one that hangs) has reusable code. | User, Rahul, Mitul | Before M4 |
| OQ-28 | Mostly resolved: maps = Google Maps, notifications = FCM + WhatsApp Business API (notifications only). Remaining: confirm WhatsApp is not to be used for group coordination. | Aniruddha | Before M3 |
| OQ-04, 05, 06, 08, 10, 12, 14, 16, 17, 19, 22, 23, 29 | Unchanged from requirements; all are "before specs" (or launch for OQ-23) and affect `/module-specs`, not the module list. | as in requirements | Before specs |
| OQ-32 | How many riders are there and how are they engaged (employees, gig)? Needed for route proposals and the rider-fault cost rule (OQ-08). | Mitul | Before M4 |
| OQ-33 | Is the monthly subscription renewed automatically (UPI Autopay or card mandate) or does the customer pay manually each month? REQ-003 says "in advance" but not how renewal works. | Aniruddha, Shatakshi | Before M2 |
| OQ-34 | Do cooks get paid for meals skipped after the cut-off and for meals where a substitute cooked? (Part of OQ-04 and OQ-06, but it decides the payout rules in M5.) | Rahul, Shatakshi | Before M5 |
| OQ-35 | Will launch be a soft launch with a subset of cooks and subscribers first, or the full 15 cooks and 2,000 subscribers at once? | User, Aniruddha | Before M6 |
| OQ-36 | Which CI provider and where is the repository hosted? Needed to set up M0. | User | Before M0 |
