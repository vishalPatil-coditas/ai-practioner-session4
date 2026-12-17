# Requirements: Dabba

- Status: Draft (updated 2026-12-17 after the open questions were answered in session)
- Source: `projects/dabba/docs/discovery-summary.md` (one ~5-minute internal discovery call, S1, call date not stated; the call ends abruptly), plus the user's answers to the open questions on 2026-12-17. Source column cites summary rows: N = stated need, M = success measure, K = constraint, D = decision, X = out of scope, I = idea, P = pain point, C = contradiction, Q = open question. "A-" rows (section 10) are the user's answers.
- Last updated: 2026-12-17

Note on evidence: all five speakers on the call are internal team members of a product company; there is no external client. The user (final approver, see section 3) answered the open questions in this session; those answers are recorded in section 10 and applied below. The single-voice items (N10, N14, N15, N16, N23, D4) were confirmed by the user on 2026-12-17 and are no longer flagged. Items marked **Implied** are inferred from stated pain points and not stated requirements.

Release tags in the Priority column: **R1** = in release 1 (user-confirmed groups: customer core, cook side, delivery/ops/finance); **Later** = not in release 1; **R?** = release not yet decided (OQ-31). Priorities are proposed (Must / Should / Could) and are for the reviewer to confirm.

## 1. Problem statement
Dabba is a planned product that connects home cooks (described as aunties and retired people who
make good food but have no proper way to sell it) with office workers, students, flatmates and
families who want home-cooked lunch every working day without having to think about it. A customer
finds a cook nearby and subscribes monthly, paying in advance. Subscribers are promised lunch on
every working day. A pilot has already run.

Today the pilot is coordinated through WhatsApp groups and manual phone calls by a small operations
team (Rahul and two others). Known problems from the pilot: cooks were given more meals than they
could cook and two cooks were lost; when a cook cannot cook (illness, gas cylinder finished,
festival) other cooks are called by hand; riders collect from several kitchens, steel boxes are not
coming back, some offices do not let riders past reception, and in at least one basement with no
network the rider app hangs and the rider cannot tell whether a delivery was marked; one person
used the free trial four times; kitchen and rider blame each other for late food; the operations
team hears about problems from customers; and the finance books did not tally at month end.

The team wants a system that runs this subscription meal service at launch scale (15 cooks and
2,000 subscribers, a figure one speaker disputed). Customers should be able to skip, pause or
redirect a delivery if they tell the service in time, and should pay only for what they actually
get. Cooks should never be assigned more meals than they declared, be paid weekly, set their own
prices, and be covered automatically by another cook when they cannot cook. Customers should be
compensated fairly for late, wrong or missing food, with the party at fault bearing the cost. The
operations team wants to learn of problems before customers call, and finance wants every rupee
(advance money, refunds, cook payouts) to tally at month end. Aniruddha asked for four apps: one
each for customers, cooks, riders and the operations team. Customer pricing, the rest of the
delivery detail, timeline and budget were not covered in this call.

## 2. Goals and success criteria
The call gave no numeric success targets (summary section 5), and the user chose to set numeric targets in `/module-specs` (A-29). Criteria use only what was said or answered; "TBD" marks a number still to be supplied.

| ID | Goal | Measurable success criterion |
|----|------|------------------------------|
| G-1 | Run the subscription meal service at launch scale without WhatsApp groups and manual calling (P11, M1) | Launch supports 15 cooks and 2,000 subscribers (A-03); a later phase grows to 50 cooks, subscriber count for that phase TBD. Share of daily coordination done outside the apps: TBD |
| G-2 | Every subscriber gets lunch on every working day (N8, M2, D6) | Working day = Monday to Friday excluding public holidays (A-07); lunch delivered by 12:30 pm (A-07). Share of scheduled meals delivered: TBD (proposed 100%, to confirm) |
| G-3 | No cook is ever assigned more meals than declared (N12, M5) | 0 cases where assigned meals exceed a cook's declared daily capacity |
| G-4 | Customers pay only for what they get and are fairly compensated for late, wrong or missing food (N5, N10) | 0 charges for on-time skipped, paused or undelivered meals; compensation for a late, wrong or missing meal = full meal credit (A-08) |
| G-5 | Operations learns of a problem before the customer calls (N21, M4) | Alerts raised for: cook cannot cook or no substitute, pickup or delivery late against the 12:30 pm window, rider offline or mark unsynced (A-17). Share of such problems seen by ops first: TBD |
| G-6 | Month-end books tally to the rupee (N22, M3) | Unexplained difference between money in, refunds, compensation, commission and payouts at month end: 0 rupees |
| G-7 | The free trial is used once per customer (N9, M6) | 0 phone numbers with more than one free trial (A-12) |
| G-8 | Steel boxes come back (N18, P6; Implied) | Box loss rate: no baseline or target given, TBD |

## 3. Stakeholders and users
| Role | Description | Primary needs |
|------|-------------|---------------|
| Customer | Office workers, students, flatmates, families; not on the call | Find a nearby cook, subscribe monthly, skip/pause/redirect, dietary needs, shared subscription, fair compensation (N1-N7, N10) |
| Home cook | Aunties and retired people; not on the call | Publish weekly menu, declare capacity, set own prices, weekly payout, be covered when unable to cook (N11-N15) |
| Rider | Delivers from several kitchens before lunch; not on the call | Pickup/drop list, mark deliveries including offline, reception-only offices (N17, N19, N20) |
| Operations team | Rahul and two others; day-to-day running; one app (N23) | Capacity respected, cook cover, early warning of problems, replace WhatsApp groups (N12, N13, N21) |
| Finance | Shatakshi; month-end books | Every rupee of advance money, refunds and payouts tallies (N22) |
| Product owner | Aniruddha presents the idea and states the business rules | Marketplace connecting cooks and daily-meal customers; four apps (N23) |
| Delivery lead | Mitul; riders and boxes | Box returns, offline rider app, reception-only offices (N18-N20) |
| Final approver | The user (answered "ME" for the sponsor/approver question, A-01) | Approves requirements and settles conflicts |

## 4. Scope
**In scope:**
- Four apps: customer, cook, rider, and one for the operations team (N23)
- Customer discovery of nearby cooks, monthly prepaid subscription, skip/pause/redirect, dietary needs, shared subscriptions, free trial
- Cook menu, capacity, prices, weekly payout, and automatic substitute cover
- Rider pickup/drop, delivery marking with and without network, steel box tracking
- Compensation for late, wrong or missing meals with the cost borne by the party at fault
- Ops visibility and early problem alerts
- Financial records and month-end reconciliation of advance payments, credits, compensation, commission and cook payouts

**Release 1 (user-confirmed, A-24):** customer core (subscribe, pay, skip/pause/redirect, free trial); cook side (menu, capacity cap, weekly payout, automatic substitute); delivery, ops and finance (rider app with offline marking, box tracking, ops alerts, month-end reconciliation).
**Later releases:** ratings and new-cook boost, compensation, shared subscriptions. Dietary matching and cook notifications are not yet placed (OQ-31).

**Out of scope:**
- Platform control of cook prices (X1, D3)
- Referral reward (amount and form not decided, X2, I1); not a requirement until decided
- Anything the call did not reach (X4): remaining delivery detail beyond the answers in section 10. Budget and timeline are open questions, not scope decisions

## 5. Functional requirements
| ID | Requirement | Priority (Must/Should/Could) | Source/Goal |
|----|-------------|------------------------------|-------------|
| REQ-001 | A customer can search for home cooks within a delivery distance limit of their address. The limit is set by delivery time (A-20); value TBD. | Must, R1 | G-1; N1, A-20 |
| REQ-002 | A customer can subscribe to a cook of their choice on a monthly basis. | Must, R1 | G-1; N1, D1, A-13 |
| REQ-003 | A customer pays for the monthly subscription in advance, before the subscription month begins. | Must, R1 | G-6; N1, D1 |
| REQ-004 | A customer can skip a single delivery day. | Must, R1 | G-4; N2 |
| REQ-005 | A customer can pause deliveries for a chosen period (for example holidays). | Must, R1 | G-4; N2 |
| REQ-006 | A customer can redirect one day's delivery to a different address (for example another office). | Must, R1 | G-4; N3 |
| REQ-007 | The system treats a skip, pause or redirect request as on time only if it is made at least 6 hours before the scheduled delivery. | Must, R1 | G-4; N4, C1, A-04 |
| REQ-008 | The customer is not charged for a delivery day skipped or paused by an on-time request; the amount is returned as a credit on the next monthly subscription. | Must, R1 | G-4; N5, C2, A-05 |
| REQ-009 | The customer is not charged for a scheduled meal that was not delivered (including a day with no substitute cook); the amount is returned as a credit on the next monthly subscription. | Must, R1 | G-4; N5, C2, A-05, A-06 |
| REQ-010 | A customer can record dietary restrictions (allergies such as peanut; Jain: no onion, no garlic). | Must, R? | G-2; N6 |
| REQ-011 | The system does not offer or assign a customer a dish whose cook-set tags conflict with the customer's recorded dietary restrictions. The cook is responsible for the tags being correct (A-09). | Must, R? | G-2; N6, A-09 |
| REQ-012 | One subscription can be shared by several people under one account and one payer, with several meals per day and one delivery address. | Should, Later | G-1; N7, A-10, A-24 |
| REQ-013 | A new customer receives a free trial. Length and content are TBD (OQ-12). | Must, R1 | G-7; N9, D5 |
| REQ-014 | The system allows each phone number only one free trial. | Must, R1 | G-7; N9, M6, P9, C5, A-12 |
| REQ-015 | A customer can rate a cook. | Could, Later | G-1; N16, A-24 |
| REQ-016 | The cook listing gives new cooks a visible boost (form, such as a "new" badge or higher position, TBD) so they can receive orders. | Could, Later | G-1; N16, C7, I3, A-13, A-24 |
| REQ-017 | A customer receives a full meal credit when a meal is delivered late. | Should, Later | G-4; N10, A-08, A-24 |
| REQ-018 | A customer receives a full meal credit when a meal is wrong. | Should, Later | G-4; N10, A-08, A-24 |
| REQ-019 | A customer receives a full meal credit when a meal is not delivered. | Should, Later | G-4; N10, A-08, A-24 |
| REQ-020 | For each compensated incident, the system records which party was at fault (cook or rider), decided from the recorded stage times: the kitchen if the meal was not ready on time, the rider if the meal was ready on time but picked up or delivered late. | Should, Later | G-4; N10, C6, A-08, A-24 |
| REQ-021 | The system charges the cost of compensation to the party recorded as at fault. How the cost is charged to a rider is TBD (OQ-08). | Should, Later | G-4; N10, A-24 |
| REQ-022 | A cook can publish a menu for the week. | Must, R1 | G-1; N11 |
| REQ-023 | A cook can declare the number of meals they can prepare per day, with a default for each weekday. | Must, R1 | G-3; N12, A-25 |
| REQ-024 | The system never assigns a cook more meals than the cook's declared daily capacity, including when assigning a substitute cook. | Must, R1 | G-3; N12, K2, M5, P3 |
| REQ-025 | A cook can set and change their own meal prices. How a price change affects prepaid subscribers is TBD (OQ-11). | Must, R1 | G-1; N15, D3, K4 |
| REQ-026 | The system pays each cook weekly, by bank transfer. | Must, R1 | G-6; N14, D2, A-18 |
| REQ-027 | A cook can report that they cannot cook on a given day (for example illness, gas cylinder finished, festival). **Implied** from the substitution need. | Must, R1 | G-2; N13, P4 |
| REQ-028 | When a cook cannot cook on a day, the system arranges a meal for each affected customer from the nearest other cook who matches the customer's diet and has spare declared capacity, without manual phone calls. Who pays any price difference is TBD (OQ-06). | Must, R1 | G-2; N8, N13, P4, A-06 |
| REQ-029 | The system notifies a cook of skips, pauses, redirects and substitutions that change their orders, in time for the cook's market trip. Timing is TBD. **Implied** from "cooks go to the market early". | Should, R? | G-1; K3, P5 |
| REQ-030 | A rider can see the pickups (kitchens) and drops (customers) assigned to them for the day. | Must, R1 | G-2; N17 |
| REQ-031 | A rider can mark a delivery as completed. | Must, R1 | G-2; N20 |
| REQ-032 | A rider can mark a delivery as completed while there is no network connection. | Must, R1 | G-2; N20, K7, P8, A-16 |
| REQ-033 | The rider app shows the rider whether each mark is saved only on the phone or recorded by the system. | Must, R1 | G-2; N20, P8, A-16 |
| REQ-034 | A rider can record a delivery handed over at an office reception, marked with a photo or the receiver's name. | Should, R1 | G-2; N19, K6, P7, A-15 |
| REQ-035 | The system records which customer holds each steel box. **Implied.** | Should, R1 | G-8; N18, P6 |
| REQ-036 | The system records when an empty steel box is returned. **Implied.** | Should, R1 | G-8; N18, P6 |
| REQ-037 | The ops team can see the steel boxes not yet returned. **Implied.** | Should, R1 | G-8; N18, P6 |
| REQ-038 | The system records a time for each stage of a meal (ready at kitchen, picked up, delivered), so a delay can be attributed to kitchen or rider and lateness can be alerted. | Should, R1 | G-4, G-5; P10, C6, A-08 |
| REQ-039 | The system alerts the ops team when a cook reports being unable to cook. | Must, R1 | G-5; N21, M4, P11, A-17 |
| REQ-040 | The ops team can see the status of every meal scheduled for the day. **Implied** from the ops-app ask and the need to replace WhatsApp groups. | Should, R1 | G-1, G-5; N21, N23, P11 |
| REQ-041 | The system records every payment received from customers. | Must, R1 | G-6; N22 |
| REQ-042 | The system records every credit and compensation given to customers. | Must, R1 | G-6; N22 |
| REQ-043 | The system records every payout to cooks. | Must, R1 | G-6; N22, N14 |
| REQ-044 | The system produces a month-end report, as a downloadable file, that reconciles payments received against credits, compensation, commission and cook payouts, to the rupee. | Must, R1 | G-6; N22, M3, K8, A-18 |
| REQ-045 | The system deducts the platform commission from the cook's price on every meal; the customer pays the cook's price. Rate TBD (OQ-11). | Must, R1 | G-6; D4, A-11 |
| REQ-046 | A customer is charged for a delivery day skipped after the cut-off. | Must, R1 | G-4; N4, C2, A-05 |
| REQ-047 | The system alerts the ops team when no substitute cook is found for a customer's meal. | Must, R1 | G-5; N13, A-06, A-17 |
| REQ-048 | A cook can tag each dish with its allergens and its diet type (for example Jain). | Must, R? | G-2; N6, A-09 |
| REQ-049 | The system charges a refundable deposit per steel box to the customer holding it. Amount and boxes per customer TBD (OQ-14). | Should, R1 | G-8; N18, P6, A-14 |
| REQ-050 | A rider can record collecting an empty steel box on the next delivery to the customer. | Should, R1 | G-8; N18, A-14 |
| REQ-051 | A rider can mark a pickup at a kitchen while there is no network connection. | Must, R1 | G-2; N20, K7, A-16 |
| REQ-052 | A rider can record a steel box return while there is no network connection. | Should, R1 | G-8; N20, K7, A-16 |
| REQ-053 | The system alerts the ops team when a pickup or delivery is running late against the 12:30 pm delivery window. Lateness threshold for pickups TBD (OQ-17). | Must, R1 | G-5; N21, A-07, A-17 |
| REQ-054 | The system alerts the ops team when a rider is offline, or a delivery mark stays unsynced, beyond a set time. Time TBD (OQ-16). | Should, R1 | G-5; N21, P8, A-17 |
| REQ-055 | The system proposes rider routes (pickups and drops) from the day's orders. | Should, R1 | G-2; N17, A-26 |
| REQ-056 | The ops team can adjust the rider routes the system proposes. | Should, R1 | G-2; N17, A-26 |
| REQ-057 | The ops team can register a cook, recording identity and the kitchen check. | Must, R1 | G-1; A-22 |
| REQ-058 | The customer is charged the cook's listed price for each meal. | Must, R1 | G-6; D3, A-11 |
| REQ-059 | The cook listing order reflects cook ratings. **Implied** from "good cooks should get more orders". | Could, Later | G-1; N16, A-24 |

## 6. Non-functional requirements
Numeric targets are deferred to `/module-specs` by the user's choice (A-29). "TBD" means a number is still to be supplied; none is assumed here.

| ID | Category (perf, security, availability, compliance, ...) | Requirement | Target |
|----|----------|-------------|--------|
| NFR-001 | Performance / scale | The service supports the launch volume of cooks and subscribers (K1, A-03) | 15 cooks and 2,000 subscribers at launch; 50 cooks in a later phase; peak concurrent use and the later subscriber count TBD |
| NFR-002 | Availability / resilience | The rider app keeps working with no network; marks made offline are saved on the phone, sync when the network returns, and are not lost (K7, P8, A-16) | 0 lost delivery marks; longest supported offline period and sync conflict rules TBD (OQ-16) |
| NFR-003 | Data integrity | A cook's declared capacity limit holds when several orders, skips and substitutions happen at the same time (REQ-024) | 0 capacity violations |
| NFR-004 | Financial accuracy | Money amounts are exact and every movement is reconcilable (M3, K8) | 0 rupees unexplained difference at month end |
| NFR-005 | Performance / timeliness | Meals reach customers by the end of the lunch delivery window (A-07) | Delivery by 12:30 pm on working days (Monday to Friday excluding public holidays) |
| NFR-006 | Security / privacy | Customer data (addresses, allergies, contact details) is collected only as needed and protected; payment details are held by the payment provider, not by the platform (A-23) | Meets India's data-protection law; legal review before launch (OQ-23); other targets TBD |
| NFR-007 | Compliance | Applicable food-safety, licensing, payment and data-protection duties are met (Q9, A-23) | Food-safety and licensing duties TBD (OQ-09) |
| NFR-008 | Auditability | Every money movement and every fault decision can be traced to the event that caused it (Implied from M3, C6) | 100% of money movements and compensation decisions traceable |
| NFR-009 | Availability | The service is available when customers, cooks, riders and ops need it, given the daily lunch promise (D6) | TBD (A-29) |
| NFR-010 | Cost | Budget for build and run (Q2) | TBD (OQ-02) |
| NFR-011 | Localisation | The cook and rider apps are available in English and a local language (A-19) | Which local language TBD (OQ-19); languages for the customer and ops apps TBD |

## 7. Technical constraints
Answered by the user on 2026-12-17.
- Language/framework: TypeScript across backend and apps (chosen). The specific mobile, web and backend frameworks are TBD, to be decided in `/plan-from-requirements`.
- App platforms: mobile apps for customer, cook and rider; a web app for the ops team (chosen). Mobile is needed for the offline rider case (K7).
- Hosting/cloud: no company standard or existing contract; a managed cloud, decided in planning (A-27).
- Data stores: a relational database is the starting preference, to be confirmed in planning (A-27).
- Integrations/external systems: payment gateway for customer UPI and card payments, refunds/credits and cook bank-transfer payouts (provider TBD); WhatsApp messaging (chosen in A-28). Push notifications, SMS and maps/geolocation were not selected; see OQ-28.
- Existing systems to reuse: WhatsApp groups and manual calls are used in the pilot; the transcript also hints at an existing rider app that hangs offline (C4). Whether any app exists is unconfirmed (OQ-21).
- Compliance: India's data-protection law; payment details held by the payment provider (A-23). Food-safety and licensing duties TBD.

## 8. Assumptions
- A "working day" is Monday to Friday excluding public holidays, and lunch delivery ends at 12:30 pm (user answer A-07).
- Customers, cooks, riders and ops users have accounts. Sign-up for customers was not discussed. Cooks are registered by the ops team (A-22).
- Credits are applied to the next monthly subscription (A-05). Whether credits expire, and what happens to a credit when a subscription ends, is not defined (OQ-05).
- Compensation is a full meal credit (A-08); whether it is applied the same way as skip credits is assumed, to be confirmed.
- Transcript terms were read as: "writers" = riders, "permission" = commission, "launch" = lunch, "energies" = allergies, "jane" = Jain (summary section 13).
- The launch figure of 15 cooks and 2,000 subscribers (about 133 subscribers per cook) is taken from the user's answer A-03 and flagged as a risk.

## 9. Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Launch is 15 cooks for 2,000 subscribers, about 133 meals per cook per day (A-03) | Capacity cap (REQ-024) may be hit constantly; the daily lunch promise may fail | Confirm real daily capacity per cook (OQ-25 is answered as "per day"; values still needed) and the plan for reaching 50 cooks |
| The 6-hour cut-off (A-04) for a 12:30 pm delivery is about 6:30 am, but cooks shop early (K3) | Cooks may have already bought ingredients; late skips cost cooks | Customers pay for late skips (A-05); confirm with Rahul whether 6 hours is enough, and whether the cook is paid for late-skipped meals (OQ-04) |
| Daily lunch guarantee (D6) against hard cook capacity (K2); when no substitute exists the customer gets a credit (A-06) | The promise is broken on those days | Track no-substitute cases through the ops alert (REQ-047); revisit if they are frequent |
| Full meal credit for every late, wrong or missing meal (A-08) with the party at fault bearing the cost | Large compensation volume; disputes over "ready on time" | Define "ready on time" and pickup thresholds (OQ-08); compensation is in a later release |
| Commission is deducted from the cook's price (A-11), so cooks receive less than their listed price | Cook dissatisfaction in a business that already lost two cooks in the pilot | Show cooks their net payout clearly; confirm the commission rate (OQ-11) |
| Offline rider app: marks made offline may conflict on sync (P8) | Deliveries unconfirmed; compensation disputes | Define sync rules (OQ-16); NFR-002 |
| Dietary and allergy mistakes (N6); cook is responsible (A-09) but food-safety duties are undefined | Customer harm and liability | Clarify food-safety and licensing duties (OQ-09) |
| Free trial identified by phone number only (A-12) | A second SIM allows repeat trials | Accept for release 1, or add a second check later |
| WhatsApp is the only messaging channel selected (A-28), and it is the tool the team wanted to move away from (P11) | Confusion between WhatsApp as a notification channel and WhatsApp groups as the coordination tool | Confirm the intended use (OQ-28) |
| Maps/geolocation were not selected, but nearby-cook search (REQ-001) and route proposal (REQ-055) need location data | Features cannot be built without it | Decide in OQ-28 |
| Budget, timeline and pilot facts are still unknown | Planning cannot be sized | Close OQ-02 and OQ-21 before `/plan-from-requirements` |
| Discovery came from a single, short, auto-transcribed call that ended abruptly | Gaps and mis-transcriptions | Hold the follow-up call (A1) and confirm interpreted terms |

## 10. Open questions
**Answered on 2026-12-17** (applied in sections 2 to 9). "A-nn" matches the open question number; discovery references in brackets.

| # | Answer |
|---|--------|
| A-01 | Final approver: the user (answered "ME") (Q1) |
| A-03 | 15 cooks at launch growing to 50 later; 2,000 subscribers at launch; later subscriber count unknown (Q3, C3) |
| A-04 | Cut-off: 6 hours before delivery (Q4, C1) |
| A-05 | Skip/missed-meal refund is a credit on next month's subscription; the customer pays for late skips (after the cut-off) (Q5, C2) |
| A-06 | Substitute: nearest cook with matching diet and spare declared capacity; with no substitute, ops is alerted and the customer is credited for the day (Q6) |
| A-07 | Working day = Monday to Friday excluding public holidays; delivery window ends 12:30 pm (Q7) |
| A-08 | Fault decided from recorded timestamps (ready, picked up, delivered); compensation = full meal credit for late, wrong and missing (Q8, C6) |
| A-09 | Cook tags each dish, system matches, cook is responsible (Q9) |
| A-10 | Shared subscription: one account and payer, several meals per day, one delivery address (Q10) |
| A-11 | Commission deducted from the cook's price; customer pays the cook's price (Q11, D4) |
| A-12 | Free trial: one per phone number (Q12, C5) |
| A-13 | Customer picks a cook from nearby cooks; new cooks get a visible boost in the listing (Q13, C7) |
| A-14 | Refundable deposit per steel box; rider collects the empty on the next delivery (Q14) |
| A-15 | Reception: rider hands over and marks with a photo or the receiver's name (Q15) |
| A-16 | Offline rider app: pickups, drops and box returns can be marked offline, sync later, and show "saved on phone" until synced (Q16) |
| A-17 | Ops alerts: cook cannot cook or no substitute; pickup or delivery late against 12:30 pm; rider offline or mark unsynced past a set time (Q17) |
| A-18 | Finance: UPI and cards for customers, bank transfer for weekly cook payouts, month-end report as a downloadable file (Q18) |
| A-19 | Languages: English plus a local language for the cook and rider apps (Q19) |
| A-20 | Launch area: one city, a few areas around the 15 kitchens, distance limit set by delivery time (Q20) |
| A-22 | Cooks onboarded by hand by the ops team: ID, kitchen check, first menu (Q22) |
| A-23 | Privacy: follow India's data-protection law, collect only needed data, payment details held by the payment provider (Q23) |
| A-24 | Release 1: customer core, cook side, delivery/ops/finance. Later: ratings and new-cook boost, compensation, shared subscriptions (Q24) |
| A-25 | Cook capacity is per day, with a default for each weekday (new) |
| A-26 | System proposes rider routes; ops can adjust (new) |
| A-27 | Hosting and data stores: no standard; managed cloud and relational database, decided in planning (new) |
| A-28 | Messaging: WhatsApp (new) |
| A-29 | Numeric targets are set in `/module-specs` (new) |
| A-30 | Single-voice items (N10, N14, N15, N16, N23, D4) confirmed as agreed requirements (new) |

**Still open**

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-02 | Target date and budget? ("can we get it by" was cut off; the user chose to type values but gave none.) (Q2) | User, Aniruddha | Before plan |
| OQ-03 | What is the subscriber count for the 50-cook phase? Is about 133 subscribers per cook at launch right? (Q3) | Aniruddha, Rahul | Before plan |
| OQ-04 | Are there exceptions to the 6-hour cut-off (for example illness)? Can pause and redirect also be made late (and charged)? Is the cook paid for late-skipped meals? Is 6 hours enough given that cooks shop early? (Q4, C1) | Rahul, Aniruddha | Before specs |
| OQ-05 | Do credits expire? What happens to a credit when a subscription ends? Is compensation credited in the same way as skip credits? (Q5) | Shatakshi, Aniruddha | Before specs |
| OQ-06 | Who pays any price difference when a substitute cook is cheaper or dearer? Is the customer told of a substitution? (Q6) | Rahul | Before specs |
| OQ-08 | When is a meal "ready on time", and what pickup thresholds apply? Is there a cap on compensation? How is the cost charged to a rider (deduction from pay?) and who bears platform-fault cost? (Q8) | Aniruddha, Mitul, Rahul | Before specs |
| OQ-09 | Food-safety and licensing duties for the platform and cooks (not discussed). (Q9) | Aniruddha | Before plan |
| OQ-10 | Limits on a shared subscription (number of people, meals per day) and its price. (Q10) | Aniruddha | Before specs |
| OQ-11 | What is the commission rate? What happens to prepaid subscribers when a cook changes price? How are ratings collected? (Q11, Q13) | Aniruddha, Shatakshi | Before plan |
| OQ-12 | Free trial: length and content; how is the phone number verified? Referral reward (X2)? (Q12) | Aniruddha | Before specs |
| OQ-14 | Steel box deposit amount, boxes per customer, how the deposit is refunded, and what happens when a box is lost. (Q14) | Mitul | Before specs |
| OQ-16 | Rider app offline: how long offline is supported, sync conflict rules, and the time after which an unsynced mark raises an alert. (Q16) | Mitul | Before specs |
| OQ-17 | Pickup lateness threshold for alerts, and how many ops users there are beyond Rahul and two others. (Q17) | Rahul | Before specs |
| OQ-18 | Which payment provider, how taxes are handled, and what caused last month's book difference. (Q18) | Shatakshi | Before plan |
| OQ-19 | Which local language, and which languages for the customer and ops apps? (Q19) | Aniruddha | Before specs |
| OQ-20 | Which city, and what distance or time limit around the kitchens? (Q20) | Aniruddha | Before plan |
| OQ-21 | Pilot facts: size, length, cooks and subscribers, and which tools were used (including the app that hangs, C4). The user chose to type them but gave none. (Q21) | User, Rahul, Mitul | Before plan |
| OQ-22 | What identity documents and kitchen checks does cook onboarding need, and how will onboarding scale to 50 cooks? (Q22) | Rahul | Before specs |
| OQ-23 | Legal review of data-protection duties before launch. (Q23) | Aniruddha | Before launch |
| OQ-27 | Which managed cloud and database? Decided in `/plan-from-requirements`. | Planning | Before plan |
| OQ-28 | Maps/geolocation and push/SMS were not selected, but REQ-001, REQ-029, REQ-039 and REQ-055 need location and alerts. How will they be delivered, and is WhatsApp messaging meant for notifications (not groups)? | Aniruddha | Before plan |
| OQ-29 | Numeric targets (on-time rate, alert lead time, availability, response time): set in `/module-specs` (A-29). | Aniruddha, Rahul | Before specs |
| OQ-31 | Which release do dietary tagging and matching (REQ-010, REQ-011, REQ-048) and cook notifications (REQ-029) belong to? They were not in the release 1 groups. | User | Before plan |
