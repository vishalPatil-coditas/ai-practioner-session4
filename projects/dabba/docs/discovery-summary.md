# Discovery summary: Dabba

- Sources: S1 = `inputs/Dabba_discovery_call.md` (auto-generated transcript, one call, about 5 minutes; call date not stated; ends abruptly when the call drops)
- Participants: Aniruddha - presents the idea, speaks for product and business rules - our team (internal) | Rahul - runs day to day operations with two others - our team (internal) | Shatakshi - month-end books and finance - our team (internal) | Mitul - delivery (riders, boxes) - our team (internal) | Vandith - asks the questions, states no needs - our team (internal)
- Status: Draft
- Last updated: 2026-12-17

Evidence convention: `[S1 12:41 Priya]` = source 1, timestamp, speaker. Quotes are verbatim.
Confidence: **Explicit** (said directly), **Implied** (reasonably inferred; say from what),
**Single-voice** (one person, not confirmed by others).

Speaker note: the user confirmed all five speakers are internal team members of a product company
who give the requirements; there is no external client. Roles above are descriptions of what each
person talked about, not stated job titles. Seniority and final approver are unknown.

## 1. Draft problem statement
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

## 2. Stakeholders and users
| Name / role | Client or ours | Interest or need | Evidence |
|-------------|----------------|------------------|----------|
| Aniruddha - presents the idea | Ours (internal) | Marketplace connecting home cooks and daily-meal customers; wants four apps | [S1 00:00:15 Aniruddha], [S1 00:04:37 Aniruddha] |
| Rahul - operations (with two more) | Ours (internal) | Cook capacity respected, cook substitution, early warning of problems | [S1 00:01:51 Rahul], [S1 00:04:08 Rahul] |
| Shatakshi - month-end books | Ours (internal) | Books tally at month end, every rupee | [S1 00:04:17 Shatakshi] |
| Mitul - delivery | Ours (internal) | Rider pickups and drops, box returns, rider app that works offline | [S1 00:02:44 Mitul] |
| Vandith - interviewer | Ours (internal) | No needs stated; asks questions | [S1 00:00:11 Vandith] |
| Home cooks ("aunties, retired people") | End users, not on call | Sell food; know the menu and meal capacity; weekly payout; own prices | [S1 00:00:15 Aniruddha], [S1 00:02:27 Aniruddha] |
| Customers (office people, students, flatmates, families) | End users, not on call | Daily home-cooked lunch without thinking; skip, pause, redirect; dietary needs | [S1 00:00:15 Aniruddha], [S1 00:01:29 Aniruddha] |
| Riders | End users, not on call | Pick up from multiple kitchens, deliver before lunch, mark deliveries | [S1 00:02:44 Mitul] |
| Operations team (Rahul and two more) | End users, not on call | One app for the ops team; replace WhatsApp groups | [S1 00:04:08 Rahul], [S1 00:04:37 Aniruddha] |

## 3. Current situation and pain points
| # | Pain point / how it works today | Impact stated | Evidence |
|---|---------------------------------|---------------|----------|
| P1 | Home cooks "have no way to sell it properly" | Good food not reaching buyers | [S1 00:00:15 Aniruddha] "they have no way to sell it properly" |
| P2 | Office people and students want home food daily "without, without thinking" | Unmet demand | [S1 00:00:15 Aniruddha] "they want ghar ka khana every day without, without thinking" |
| P3 | In the pilot cooks were given more meals than they could do | "we lost two cooks in the pilot because of this only" | [S1 00:01:51 Rahul] |
| P4 | When a cook cannot cook (sick, gas cylinder finished, festival), other cooks were called manually | "happens a lot"; customer still has to eat. Rest of sentence inaudible | [S1 00:02:14 Rahul] "we were calling other cooks manually, it was [inaudible]" |
| P5 | Late cancellation hurts cooks, who shop early | Cost of already bought vegetables unresolved | [S1 00:01:06 Rahul] "in time matters because the cooks go to the market early"; [S1 00:01:17 Rahul] "then who pays for the sabzi" |
| P6 | Steel boxes are not returned | "we are losing so many boxes" | [S1 00:02:44 Mitul] |
| P7 | Some offices do not let riders past reception | Delivery access blocked (transcript says "writers", read as riders) | [S1 00:02:44 Mitul] "some offices don't allow writers past reception" |
| P8 | No network in an IT park basement; rider app hangs | "rider doesn't know if it got marked or not" | [S1 00:02:44 Mitul], [S1 00:03:12 Mitul] |
| P9 | Free trial reused by one customer | "one guy did the free trial four times" | [S1 00:03:33 Shatakshi] |
| P10 | Rider and kitchen blame each other for lateness | No clear fault attribution | [S1 00:03:49 Mitul] "rider will say kitchen gave late, kitchen will say rider came late" |
| P11 | Operations coordinated on WhatsApp groups; problems found after customer calls | Team wants to know first | [S1 00:04:08 Rahul] "right now it's all what's up groups" |
| P12 | Books did not tally last month | Amount not stated | [S1 00:04:17 Shatakshi] "last month I was off by, I don't even want to say" |

## 4. Stated needs (candidate requirements)
Every speaker is an internal team member, so none of these is client-confirmed; confidence shows
whether more than one person supported it.

| # | Need (client's meaning, one statement) | Confidence | Priority signal | Evidence |
|---|----------------------------------------|------------|-----------------|----------|
| N1 | Customer can find a cook nearby and subscribe monthly, paying in advance | Explicit | Core flow ("we connect both") | [S1 00:00:44 Aniruddha] "they find a cook near buy and subscribe, monthly, money comes in advance" |
| N2 | Customer can skip a day or pause (for example holidays) | Explicit | Stated as expected behaviour | [S1 00:00:44 Aniruddha] "skip a day or paws for holidays" |
| N3 | Customer can redirect a day's delivery to another office | Explicit | Stated as expected behaviour | [S1 00:00:44 Aniruddha] "say today send it to my other office" |
| N4 | Skip, pause and redirect are accepted only if the customer tells the service in time, but the rule must not be too strict (cut-off not defined) | Explicit, unresolved (see C1) | Both rules argued | [S1 00:00:44 Aniruddha] "as long as they tell us in time"; [S1 00:01:09 Aniruddha] "we can't be very strict also, people will leave" |
| N5 | Customer pays only for what they actually get | Explicit | High ("that's our whole thing") | [S1 00:01:19 Aniruddha] "customer should only pay for what they actually get. that's our whole thing." |
| N6 | Dietary needs are respected: allergies (for example peanut) and Jain (no onion, no garlic) | Explicit | Mentioned unprompted when asked about food | [S1 00:01:29 Aniruddha] "some have energies, like peanut and all. some are jane, no onion no garlic" |
| N7 | One subscription can be shared by several people (flatmates or a family) | Explicit | Stated as common ("many times") | [S1 00:01:29 Aniruddha] "flat mates take one subscription together many times, or a family" |
| N8 | Every subscriber gets lunch every working day | Explicit | High ("that is the promise, it's on the poster") | [S1 00:02:04 Aniruddha] "subscriber is guaranteed launch every working day" |
| N9 | New customers get a free trial, usable once per customer | Explicit (trial); Implied (once only, from "that should not happen") | Raised from a pilot failure | [S1 00:03:21 Aniruddha] "new customers get free trial"; [S1 00:03:36 Aniruddha] "accha that should not happen" |
| N10 | Customer is compensated fairly when food is late, wrong or missing, and whoever made the mistake bears the cost | Single-voice | Stated twice in one turn ("fairly") | [S1 00:03:36 Aniruddha] "if food is late or wrong or not there, customer should get compensated, fairly. and whoever did the mistake should bare the cost." |
| N11 | Cook publishes the menu for the week | Explicit | Describes how cooks work | [S1 00:01:51 Rahul] "cook puts the menu for the week" |
| N12 | Cook declares how many meals she can do and the system never assigns more | Explicit | Very high ("bilkul nahi"; cost: two cooks lost) | [S1 00:01:51 Rahul] "we should never push more than that. bilkul nahi." |
| N13 | When a cook cannot cook, the system arranges a meal for the customer without manual calling | Explicit | High ("happens a lot") | [S1 00:02:14 Rahul] "customer still has to eat"; [S1 00:02:27 Aniruddha] "the system should just handle" |
| N14 | Cooks are paid weekly | Single-voice | Stated as fact (also D2) | [S1 00:02:27 Aniruddha] "cooks get paid weekly" |
| N15 | Cooks can change their own prices | Single-voice | Stated as policy (also D3) | [S1 00:02:27 Aniruddha] "they can change there prices" |
| N16 | Ratings exist; good cooks get more orders, and new cooks still get a chance | Single-voice | Reason given: "otherwise nobody new will join" | [S1 00:03:53 Aniruddha] "good cooks should get more orders but new cooks also should get chance" |
| N17 | Riders pick up from multiple kitchens and drop before lunch | Explicit (how it works); Implied as a need to support it | Describes core delivery work; "before lunch" time not given | [S1 00:02:44 Mitul] "riders pick up from multiple kitchens and drop before lunch" |
| N18 | Steel boxes are tracked so they come back | Implied (from "the boxes have to come back, we are losing so many boxes") | Loss is ongoing | [S1 00:02:44 Mitul] |
| N19 | Delivery works for offices that stop riders at reception | Implied (from "some offices don't allow writers past reception") | Stated as a known case | [S1 00:02:44 Mitul] |
| N20 | Rider can mark a delivery where there is no network, and knows whether it was recorded | Implied (from "there is no network, the app just ... hangs. rider doesn't know if it got marked or not") | Stated as a known case | [S1 00:02:44 Mitul], [S1 00:03:12 Mitul] |
| N21 | Operations team learns of a problem before the customer calls, replacing WhatsApp groups | Explicit (goal); Implied (replacing WhatsApp) | Stated as what the team wants | [S1 00:04:08 Rahul] "we want to know about a problem before the customer calls us" |
| N22 | Books tally at month end to the rupee: advance money, refunds, cook payouts "all of it" | Explicit | High ("every rupee") | [S1 00:04:17 Shatakshi] "the books have to tally at month end. every rupee." |
| N23 | Four apps: customer, cook, rider, and one for Rahul's team | Explicit ask, Single-voice | Closing ask of the call | [S1 00:04:37 Aniruddha] "app for customer, for cook, for rider, and one for Rahul's team" |

## 5. Success measures
| # | Measure or target (numbers if given) | Evidence |
|---|--------------------------------------|----------|
| M1 | Launch scale: 15 cooks, 2,000 subscribers (Rahul said "fifty"; see C3). This is a volume figure, not a success target | [S1 00:04:33 Aniruddha] "fifteen cooks, two thousand subscribers" |
| M2 | Lunch delivered every working day to every subscriber | [S1 00:02:04 Aniruddha] "guaranteed launch every working day" |
| M3 | Month-end books tally, no unexplained difference | [S1 00:04:17 Shatakshi] "the books have to tally at month end. every rupee." |
| M4 | Operations learns of a problem before the customer calls | [S1 00:04:08 Rahul] "know about a problem before the customer calls us" |
| M5 | No cook is assigned more meals than declared | [S1 00:01:51 Rahul] "we should never push more than that" |
| M6 | Free trial used once per customer | [S1 00:03:36 Aniruddha] "that should not happen" |

No numeric targets (delivery time, error rate, response time) were given.

## 6. Constraints
Technology, budget, timeline and compliance were not discussed; see section 11.

| # | Constraint | Type | Evidence |
|---|-----------|------|----------|
| K1 | Launch volume of 15 cooks and 2,000 subscribers (disputed, see C3) | Volume | [S1 00:04:33 Aniruddha] |
| K2 | A cook's declared meal count is a hard cap | Business rule | [S1 00:01:51 Rahul] |
| K3 | Cooks shop early, so changes must reach them in time | Operational | [S1 00:01:06 Rahul] "the cooks go to the market early" |
| K4 | The platform does not control cook prices | Business policy | [S1 00:02:27 Aniruddha] "it's their business, we are not going to control" |
| K5 | Meals travel in returnable steel boxes | Physical logistics | [S1 00:02:44 Mitul] |
| K6 | Some offices do not allow riders past reception | Environment | [S1 00:02:44 Mitul] |
| K7 | No network in some locations (an IT park basement) | Technical environment | [S1 00:02:44 Mitul] "in the IT park basement there is no network" |
| K8 | Money is collected monthly in advance and cooks are paid weekly, so the books must reconcile both | Financial | [S1 00:00:44 Aniruddha], [S1 00:02:27 Aniruddha], [S1 00:04:17 Shatakshi] |

## 7. Decisions made
These are product rules stated as current policy. The transcript does not show a formal decision or
approval, and each comes from one speaker.

| # | Decision | Who decided | Evidence |
|---|----------|-------------|----------|
| D1 | Subscriptions are monthly, paid in advance | Aniruddha (stated) | [S1 00:00:44 Aniruddha] |
| D2 | Cooks are paid weekly | Aniruddha (stated) | [S1 00:02:27 Aniruddha] "cooks get paid weekly" |
| D3 | Cooks set and change their own prices; the platform does not control them | Aniruddha (stated) | [S1 00:02:27 Aniruddha] "it's their business, we are not going to control" |
| D4 | Revenue is a commission on every meal (transcript says "permission", read as commission, to be confirmed) | Aniruddha (stated) | [S1 00:03:21 Aniruddha] "permission on every meal" |
| D5 | New customers get a free trial | Aniruddha (stated) | [S1 00:03:21 Aniruddha] "new customers get free trial" |
| D6 | The promise to subscribers is lunch every working day | Aniruddha (stated); "it's on the poster" | [S1 00:02:04 Aniruddha] |

## 8. Out of scope / explicitly deferred
| # | Item | Evidence |
|---|------|----------|
| X1 | Platform control of cook prices (explicitly not done) | [S1 00:02:27 Aniruddha] "we are not going to control" |
| X2 | Referral reward amount and form: not decided | [S1 00:03:21 Aniruddha] "we haven't decided" |
| X3 | Pricing discussion: asked about, then deferred; delivery taken first | [S1 00:02:39 Shatakshi] "are we on pricing"; [S1 00:02:41 Aniruddha] "we're on cooks. delivery next" |
| X4 | Remaining topics: call ended early | [S1 00:04:49 Shatakshi] "we'll do the rest next time" |

## 9. Ideas and opinions (not commitments)
| # | Idea | Raised by | Evidence |
|---|------|-----------|----------|
| I1 | Reward customers who bring a friend (reward undecided) | Aniruddha | [S1 00:03:21 Aniruddha] "if you bring your friend you get something, like a reward, we haven't decided" |
| I2 | Being too strict on cut-off times would make customers leave | Aniruddha | [S1 00:01:09 Aniruddha] "we can't be very strict also, people will leave" |
| I3 | New cooks need a chance, or nobody new will join | Aniruddha | [S1 00:03:53 Aniruddha] "otherwise nobody new will join" |

## 10. Contradictions and superseded statements
| # | What conflicted or changed | Earlier | Later | Resolution or who must decide |
|---|----------------------------|---------|-------|-------------------------------|
| C1 | Strictness of the notice cut-off | [S1 00:01:06 Rahul] "in time matters because the cooks go to the market early" | [S1 00:01:09 Aniruddha] "we can't be very strict also, people will leave" | Open. Aniruddha and Rahul to set a cut-off and an exception rule (for example illness) |
| C2 | "Pay only for what you get" against advance monthly payment, and who bears cost already spent | [S1 00:01:17 Rahul] "then who pays for the sabzi" | [S1 00:01:19 Aniruddha] "customer should only pay for what they actually get" (principle, no mechanism) | Open. Aniruddha and Shatakshi to define refund or credit and who absorbs spent ingredients |
| C3 | Launch scale | [S1 00:04:33 Aniruddha] "fifteen cooks, two thousand subscribers" | [S1 00:04:36 Rahul] "fifty"; then [S1 00:04:37 Aniruddha] "that's what I said" | Open. "fifty" may be a mis-transcription of "fifteen" or a correction; ask Aniruddha and Rahul |
| C4 | How the pilot is run today | [S1 00:04:08 Rahul] "right now it's all what's up groups" | [S1 00:02:44 Mitul] "the app just ... hangs" (implies an app already exists) | Open. Mitul and Rahul to say what tools the pilot uses |
| C5 | Free trial rule against pilot practice | [S1 00:03:21 Aniruddha] "new customers get free trial" | [S1 00:03:33 Shatakshi] "one guy did the free trial four times"; [S1 00:03:36 Aniruddha] "that should not happen" | Direction clear (once per customer). How to identify the same customer is open |
| C6 | Fault for late food | [S1 00:03:36 Aniruddha] "whoever did the mistake should bare the cost" | [S1 00:03:49 Mitul] "rider will say kitchen gave late, kitchen will say rider came late" | Open. Aniruddha said only "fairly"; he, Mitul and Rahul must define how fault is decided |
| C7 | Reward good cooks against room for new cooks | [S1 00:03:53 Aniruddha] "good cooks should get more orders" | [S1 00:03:53 Aniruddha] "but new cooks also should get chance" | Open. Same speaker states both; the balance is undefined |

## 11. Open questions and gaps
| # | Question | Why it matters | Suggested owner |
|---|----------|----------------|-----------------|
| Q1 | Who is the sponsor and final approver, and what is each person's role? | Needed to settle conflicts such as C1, C3, C6 | Aniruddha, Vandith |
| Q2 | Target date and budget? ("can we get it by" was cut off) | Scope and phasing | Aniruddha |
| Q3 | Is launch scale 15 or 50 cooks? At 15 cooks and 2,000 subscribers, that is about 133 subscribers per cook; is that right? | Sizing, and cook capacity (N12) | Aniruddha, Rahul |
| Q4 | What are the cut-off times for skip, pause and redirect, and what exceptions exist? | Core rule for N2-N4 | Rahul, Aniruddha |
| Q5 | How are refunds or credits calculated for skipped days, cook-cancelled days and compensation, and who absorbs spent ingredient cost? | N5, books (N22) | Shatakshi, Aniruddha |
| Q6 | How is a substitute cook chosen (diet match, area, spare capacity)? Who pays any price difference? What if none is available, given the "guaranteed" promise? | N8, N12, N13, D3 | Rahul |
| Q7 | What counts as a "working day"? What is "before lunch" as a time? | Guarantee and delivery window | Aniruddha, Mitul |
| Q8 | How is fault decided between kitchen and rider, what proof is used, and what compensation amounts or limits apply? | N10, C6 | Aniruddha, Mitul, Rahul |
| Q9 | How are allergens and Jain preferences matched to cooks and menus, and who is responsible? Any food-safety or licensing duties? (not discussed) | N6, liability | Aniruddha |
| Q10 | How does a shared subscription work (number of people, one or more meals a day, who pays, delivery addresses)? | N7 | Aniruddha |
| Q11 | What do customers pay (cook price plus commission?), what is the commission rate, and what happens to prepaid subscribers when a cook changes price? | D3, D4, pricing deferred (X3) | Aniruddha, Shatakshi |
| Q12 | Free trial: length, content, and how to spot a repeat customer (phone, address, payment)? Referral reward? | N9, C5, I1 | Aniruddha |
| Q13 | Does the customer choose the cook, or does the platform assign orders? How are ratings collected and orders spread to new cooks? | N1 against N12 and N16, C7 | Aniruddha, Rahul |
| Q14 | Steel boxes: who bears a lost box, is there a deposit, how many boxes per customer, how are empties collected? | N18 | Mitul |
| Q15 | At reception-only offices, how is delivery confirmed (who receives, what proof)? | N19 | Mitul |
| Q16 | Rider app offline: which actions, how long offline, how does it sync? What app is used today (C4)? | N20 | Mitul |
| Q17 | What counts as a "problem" the ops team must see first, and how many ops users are there beyond Rahul and two others? | N21 | Rahul |
| Q18 | Finance details: payment provider, refund and payout methods, taxes, report format, and what caused last month's difference? | N22 | Shatakshi |
| Q19 | Platforms for the four apps (mobile or web), languages, integrations (payments, maps, messaging)? Technology stack is not stated | N23 | Aniruddha |
| Q20 | Which city or areas at launch, and what delivery radius ("near buy")? | Scope | Aniruddha |
| Q21 | Pilot facts: size, length, cooks and subscribers, and which tools were used? | Baseline and learning | Rahul |
| Q22 | How are cooks onboarded and verified? (not discussed) | Cook supply, quality | Rahul |
| Q23 | Privacy and security of customer data (addresses, allergies, payments)? (not discussed) | Compliance | Aniruddha |
| Q24 | Which needs are in the first release and which later? | Phasing | Aniruddha |

## 12. Action items mentioned
| # | Action | Owner | Due | Evidence |
|---|--------|-------|-----|----------|
| A1 | Hold a follow-up call to cover the rest, including pricing | Not stated | Not stated | [S1 00:04:49 Shatakshi] "we'll do the rest next time" |

## 13. Coverage notes
- Whole transcript read; nothing skipped. Small talk at 00:00:04 and the audio problems at 00:03:09 and 00:04:45 were ignored.
- The call ends abruptly: Aniruddha dropped while asking for a date ("can we get it by"). The deadline is unknown.
- Gaps in the audio: `[inaudible]` at 00:02:14 (Rahul, about manual calling of cooks) and `[crosstalk]` at 00:02:44 (completed by Mitul at 00:03:12).
- Likely mis-transcriptions, kept as spoken in quotes and read as follows (to confirm): "home books" = home cooks; "so the bar" = unclear, the name is Dabba; "near buy" = nearby; "paws" = pause; "launch" (00:02:04) = lunch; "energies" = allergies; "jane" = Jain; "writers" = riders (Mitul said "riders" earlier in the same turn); "permission on every meal" = commission; "bare" = bear; "re funds" = refunds; "what's up groups" = WhatsApp groups; "fifty" (00:04:36) = unclear, see C3. "sabzi" = vegetables.
- Speaker roles are descriptions of what each person discussed. The user confirmed all five are internal team members; no external client was present, so the usual weighting of client over team statements does not apply.
- Quoted evidence was checked against `inputs/Dabba_discovery_call.md`, a verbatim copy of the transcript saved for this project.
