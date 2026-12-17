# Design: billing

- Module ID: MOD-billing
- Status: Draft
- Covers: REQ-003, REQ-008, REQ-009, REQ-017, REQ-018, REQ-019, REQ-021, REQ-026, REQ-041, REQ-042, REQ-043, REQ-044, REQ-045, REQ-046, REQ-049, REQ-058, NFR-004, NFR-008

## 1. Purpose and boundaries
`billing` is the only place where money is recorded and moved. It owns:
- the append-only double-entry ledger (journals of balanced entries, every journal tied to a cause event and an audit row; corrections only by reversing journals);
- customer pay-in through Razorpay (payment orders, webhook, confirmation, failed and expired payments, refunds; UPI and cards are Razorpay Checkout methods, nothing method-specific is stored);
- customer credits (skip, pause, undelivered, compensation, manual), kept as credit lots and applied to the next monthly subscription charge;
- the accounting of every meal outcome (delivered, skipped on time, paused, skipped late, not delivered, substituted) including commission (REQ-045) and the policy flags for the payout questions that are still open (OQ-04, OQ-06, OQ-34);
- weekly cook payouts by bank transfer (RazorpayX), cook bank-account references, payout states, failure handling and carry-forward;
- steel-box deposits (REQ-049);
- Release 2 compensation and cost allocation to the party at fault (REQ-017 to REQ-021), behind `flag.release2.compensation`;
- the month-end reconciliation report with a downloadable file (REQ-044), and the Razorpay settlement comparison.

It does NOT own: subscription price, subscription state or the cut-off decision (subscriptions tells billing the outcome of each day); cook prices (catalog); which meals were delivered or substituted (orders, delivery); fault decisions from stage times (delivery decides, billing books); notifications to anyone (billing publishes events and a list of exceptions; it never calls another business module); tax invoicing (OQ-101); card or UPI data (Razorpay holds it, BR-52 of platform); the bank statement itself (only the Razorpay settlement data is compared).

Dependency rule: billing depends on `platform` only (UnitOfWork, EventBus, AuditLog, ConfigService, FeatureFlags, JobRunner, JobQueue, SecretsProvider, ObjectStorage, Clock, Money). Other modules call billing functions or listen to billing events. Billing consumes no domain events (deliberate: plan.md draws a dotted arrow from delivery to billing; the contracts catalogue replaced it with direct calls, see OQ-108).

## 2. Context
Callers (per contracts catalogue): subscriptions (`createPaymentOrder`, `getCreditBalance`, `recordMealOutcome`), orders (`recordMealOutcome` outcome `not_delivered`), delivery (`recordMealOutcome` `delivered` or `not_delivered`, `requestBoxDeposit`, `releaseBoxDeposit`, Release 2 `recordCompensation`). Apps: customer-app (credits, payments, deposits, checkout confirm), cook-app (earnings, payouts, masked bank account), ops-web (ledger, payout runs, reconciliation download, adjustments, exceptions). External: Razorpay (orders, payments, refunds, settlements, webhooks), RazorpayX (contacts, fund accounts, payouts, payout webhooks).

```mermaid
flowchart LR
  SUB[subscriptions] -->|createPaymentOrder, getCreditBalance, recordMealOutcome| BIL
  ORD[orders] -->|recordMealOutcome not_delivered| BIL
  DLV[delivery] -->|recordMealOutcome, deposits, compensation R2| BIL
  CAPP[customer-app] -->|credits, payments, confirm, deposits| BIL
  KAPP[cook-app] -->|earnings, payouts, bank view| BIL
  OPSW[ops-web] -->|ledger, payout runs, reconciliation, adjustments| BIL
  subgraph BIL[billing]
    API[HTTP controllers + service facade]
    LED[LedgerService]
    OUT[MealOutcomeService]
    CRD[CreditService]
    PAY[PaymentOrderService + WebhookProcessor]
    DEP[DepositService]
    CMP[CompensationService R2]
    PYO[PayoutService + jobs]
    REC[ReconciliationService + report writers]
    GW[PaymentProvider port: Razorpay and RazorpayX adapters]
  end
  BIL -->|payment.captured, payment.failed| SUB
  GW <-->|orders, payments, refunds, settlements, payouts, webhooks| RZP[Razorpay / RazorpayX]
  BIL --> PLT[platform: UnitOfWork, EventBus, AuditLog, Config, Jobs, Secrets, Storage]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `LedgerService` | Only writer of `ledger_entry` and `journal`. `post(journalType, causeEvent, sourceRef, entries[])` validates accounts, amounts and balance, inserts the journal and entries, appends the audit row, all in the caller's UoW. `reverse(journalId, reason)` posts the mirror journal. No update or delete API exists |
| `ChartOfAccounts` | Static table of accounts (spec 4.1) and the posting rules per journal type (spec 4.2); the only place account codes appear |
| `CommissionCalculator` | `commission(m)` = platform `percentBps(m, billing.commissionBps, billing.commissionRounding)`; guarantees `0 <= c <= m` |
| `MealOutcomeService` | `recordMealOutcome`, `reverseMealOutcome`: derives journals from the outcome and the policy flags, stores a policy snapshot on the outcome row, enforces idempotency per (subscriptionId, date, meal key) |
| `CreditService` | Credit lots (issue, reserve, consume, release, expire, reverse), FIFO application, balance reads |
| `PaymentOrderService` | `createPaymentOrder`, credit reservation, Razorpay order creation outside the transaction, expiry sweep, client confirm, capture processing |
| `WebhookProcessor` | Signature check, event de-duplication, sanitising, dispatch of `payment.*`, `order.paid`, `refund.*`, `payout.*`, `settlement.*` |
| `RefundService` | Refund requests, submission worker, state machine, ledger postings for refund requested and processed |
| `DepositService` | `requestBoxDeposit`, `releaseBoxDeposit`, deposit states, customer re-pay order |
| `CompensationService` (R2) | `recordCompensation`: credit, cost allocation to cook, rider receivable or platform cost |
| `PayoutService` | Weekly run, per-cook payout creation (ledger transfer), submission worker, webhook state updates, failure and retry, carry-forward |
| `BankAccountService` | Cook bank-account references (RazorpayX contact and fund account ids, masked display); account number passes through memory only |
| `SettlementSyncService` | Daily import of Razorpay payments, refunds, settlements; self-heals missed webhooks; opens exceptions |
| `ReconciliationService` | Computes the month-end snapshot (funds identity, roll-forward, checks, Razorpay comparison, exceptions), stores it immutably, renders CSV (and optional XLSX) |
| `AdjustmentService` | Typed manual adjustments with reason, audited, never free-form account pairs |
| `ExceptionService` | Finance exceptions list (type, severity, amount, subject), open/resolved, event `billing.exception.raised` |
| `PaymentProvider` (port) | `createOrder`, `fetchPayment`, `listPayments`, `createRefund`, `listRefunds`, `listSettlements`, `createContact`, `createFundAccount`, `createPayout`, `verifyWebhookSignature`. Razorpay is the only adapter; plan.md asks for the provider to sit behind an interface (OQ-18) |

## 4. Data model
Schema `billing` (module-owned; no other module reads it). All money columns `bigint` named `*_paise`. IDs are platform `Id<P>` strings. Full column lists are in spec section 4.

| Table | Purpose | Key constraints | Retention |
|-------|---------|-----------------|-----------|
| `journal` | One business transaction (all entries of a meal outcome, a capture, a payout transfer) | PK `journal_id` (`jrn_`); `cause_event_id` NOT NULL; `reverses_journal_id` unique nullable; deferred trigger: `total_paise` = sum of its entries | 8 years (proposed, OQ-41 platform); never deleted |
| `ledger_entry` | One debit leg plus one equal credit leg ("entry pair") | PK `seq` bigserial, unique `entry_id` (`led_`); `amount_paise > 0`; `debit_account <> credit_account`; both accounts in chart; INSERT and SELECT only for the runtime role; trigger raises on UPDATE and DELETE for any role | 8 years; never deleted |
| `account` | Chart of accounts (reference data, seeded by migration) | PK `code` | permanent |
| `payment_order` | One Razorpay order for a subscription or deposit | unique `razorpay_order_id`; partial unique (customer, purpose, reference) where state in (`creating`,`created`) | 8 years |
| `payment_attempt` | Every Razorpay payment seen (captured, failed) | PK `razorpay_payment_id`; method only (no VPA, no card data) | 8 years |
| `refund` | Refund requests and results | PK `refund_id` (`rfd_`); unique `razorpay_refund_id` | 8 years |
| `credit_lot` | Sub-ledger of `CUSTOMER_CREDITS` | `remaining_paise >= 0`, `reserved_paise <= remaining_paise` | 8 years |
| `meal_outcome` | One row per (subscription, date, meal key) with the policy snapshot | unique (subscription, date, meal key) where `reversed_at` is null; unique `idempotency_key` | 8 years |
| `box_deposit` | Deposit per box and customer | partial unique (customer, box) where state in (`requested`,`held`,`release_pending`) | 8 years |
| `compensation` (R2) | One compensation per meal | unique (subscription, date, meal key) | 8 years |
| `cook_bank_account` | Masked reference to the cook's bank account at RazorpayX | one `active` row per cook | until erasure request, then anonymised; ledger rows stay |
| `payout_run`, `payout` | Weekly run and per-cook payout | `payout.state` machine; unique (run, cook) | 8 years |
| `settlement`, `settlement_item` | Imported Razorpay settlements | PK `razorpay_settlement_id` | 8 years |
| `webhook_event` | De-duplication and sanitised payload | PK `provider_event_id` | 90 days (payload), then row kept without payload |
| `reconciliation_report` | Immutable month-end snapshots (JSON) | unique (month, version) | 8 years |
| `finance_exception` | Open and resolved exceptions | | 8 years |

Ownership: every table above is written only by the billing service classes named in section 3. Personal data in billing is limited to the cook bank-account holder name, IFSC and last four digits, registered with the platform PII registry; ledger rows hold only opaque IDs and are retained, never erased (erasure anonymises the bank reference).

## 5. Key flows
1. **Subscription payment.** subscriptions calls `createPaymentOrder`. Transaction 1: lock the customer account row, find an open order for (customer, purpose, reference) or insert one in state `creating`, reserve credits in lots (FIFO) when `applyCredits`. Outside any transaction: create the Razorpay order (receipt = `paymentOrderId`). Transaction 2: store `razorpayOrderId`, state `created`, `expiresAt = now + billing.paymentOrderTtlMinutes`. If Razorpay is down: release the reservation, state `failed_creation`, return `BIL_PROVIDER_UNAVAILABLE` (retryable). If amount due is zero (credits cover everything) no Razorpay order exists: transaction 1 posts the capture journal immediately. The app opens Razorpay Checkout; on success it calls `POST /billing/me/payments/{id}/confirm`; Razorpay also posts `payment.captured` to the webhook. Both paths run the same idempotent capture processor in one UoW: verify amount, post journal PR-01, consume credit reservation, mark `captured`, publish `billing.payment.captured` (subscriptions activates the subscription).
2. **Failed, expired, late payments.** `payment.failed` writes a `payment_attempt` row and publishes `billing.payment.failed {terminal:false}`; the order stays open so the customer can retry. Job `billing.payment_order_sweep` (every 60 s) expires orders past `expiresAt`, releases credit reservations and publishes `billing.payment.failed {terminal:true, reason:'expired'}`. A capture that arrives for an expired, cancelled or already-paid order, or with the wrong amount, is booked to `UNALLOCATED_RECEIPTS`, an exception is opened and, when `billing.lateCaptureAutoRefund` is true, a refund is queued.
3. **Meal outcomes.** subscriptions, orders and delivery call `recordMealOutcome`. One UoW: dedupe on (subscription, date, meal key), compute commission and policy branch, post the journal, issue a credit lot where the outcome creates a credit, store the outcome row, publish `billing.meal_outcome.recorded` (and `billing.credit.issued`), append audit. Replays return the stored result.
4. **Credits applied.** Credits reduce the cash due of the next subscription order (flow 1). They are consumed only when the order is captured; reserved lots are released if the order expires or is cancelled. Expiry job exists but does nothing while `billing.creditExpiryDays` is unset (OQ-05).
5. **Weekly payout.** Job `billing.payout_run` runs daily at `billing.payoutRunTime` and acts only when the IST weekday equals `billing.payoutWeekday`. Under an advisory lock: for each cook with a positive payable balance at or above `billing.payoutMinimumPaise` and an active bank account, post `payout_transfer` (cook payable to payout in transit) and insert a `payout` row, and enqueue `billing.payout_submit`. The worker calls RazorpayX outside a transaction with an idempotency header. Webhook `payout.processed` posts `payout_paid` (in transit to bank) and publishes `billing.payout.paid`. `payout.failed`, `payout.rejected` or `payout.reversed` posts `payout_reversal` (back to cook payable), publishes `billing.payout.failed` and opens an exception; the amount is part of the next run (carry-forward) after ops fixes the bank details or retries the payout manually.
6. **Box deposit.** delivery calls `requestBoxDeposit` (creates deposit and a Razorpay order, credits never apply). Customer pays in the customer app; capture posts to `DEPOSITS_HELD` and publishes `billing.deposit.charged`. `releaseBoxDeposit('returned')` refunds (default) or credits; `'lost'` forfeits to income; unpaid deposits are cancelled.
7. **Compensation (R2).** delivery calls `recordCompensation` (flag on). One UoW: credit lot for the compensation amount against `COMPENSATION_EXPENSE`; then, by fault party: cook => debit cook payable (recovery); rider => rider receivable (OQ-08); platform => cost stays.
8. **Month end.** Job `billing.reconciliation_month_end` (06:00 IST on the 1st) and `POST .../generate` compute and store a snapshot for the previous IST month: funds identity (month flow and closing), account roll-forward, integrity checks, Razorpay comparison and exceptions. A non-zero `unexplainedPaise` marks the report `unexplained_difference`, raises `billing.exception.raised`, sets the alarm metric, and is listed first in the file. Finance downloads CSV (XLSX optional) from ops-web.
9. **Daily integrity and Razorpay sync.** Job `billing.razorpay_sync` (04:00 IST) lists yesterday's Razorpay payments, refunds, settlements and payouts, adopts any payment whose webhook was missed, imports settlements into the ledger, and opens exceptions for differences. Job `billing.integrity_check` (05:00 IST) runs the checks of spec 4.5 on the whole ledger and publishes the gauge `dabba_billing_reconciliation_unexplained_paise`.

Error paths worth testing: webhook with a bad signature (401, nothing stored beyond a counter); duplicate webhook (200, no second posting); crash between Razorpay call and transaction 2 (sweep adopts the order by receipt); Razorpay payout call times out (retry with same idempotency header, never a second payout); outcome replay with changed price (409); credit reversal after the credit was applied (409).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Ledger row shape | One row per leg with signed amounts; one row per debit+credit pair | One row per pair (`debit_account`, `credit_account`, positive `amount_paise`), grouped in a `journal` | An unbalanced entry cannot be represented (NFR-004); reversal is swapping the two accounts; reports sum two indexed columns |
| Negative amounts | Allow negative for reversals | Amounts are strictly positive; reversals swap accounts | No sign confusion; platform allows negatives only where the owning spec says so |
| Cause event | Reference the upstream domain event; own event per journal | Each journal stores `cause_event_id` of a billing event published in the same UoW plus `source_ref` (webhook event id, idempotency key, job run id, audit id) | Callers reach billing by function call, so no upstream event id exists; the billing event is the traceable cause, `source_ref` links upstream (NFR-008) |
| Customer money model | Track cash per customer only; classic advance/credit/revenue accounts | Chart of accounts in spec 4.1 with `CUSTOMER_ADVANCE` consumed meal by meal and `CUSTOMER_CREDITS` as a separate liability | Makes "money in = credits + compensation + commission + payouts + balances held" an accounting identity that is checked from independent sources |
| Credits representation | Single balance column; credit lots | Credit lots as a sub-ledger of the control account | Needed for FIFO, reservation during checkout, optional expiry (OQ-05) and reversal of unused credit |
| Razorpay call and DB transaction | Call inside the transaction; outbox only; call outside with two transactions and a sweep | Two transactions around the call plus an adoption sweep | Platform forbids holding a transaction over an external call; sweep repairs the crash window |
| Source of truth for payment success | Client confirm only; webhook only; both plus daily sync | Webhook is authoritative; client confirm gives fast feedback; daily sync adopts missed webhooks | Money must not depend on a mobile app returning; the sync closes missed-webhook gaps |
| Commission rounding | Per meal; per payout; per month | Per meal, `billing.commissionRounding` (default `half_up`), stored on each outcome | REQ-045 says per meal; stored rate and mode keep history stable when config changes |
| Open payout questions | Hard-code an answer; ask and block; flags with labelled defaults | Policy flags under `billing.policy.*`, snapshot of the flags stored on every outcome row | Finance can change policy without a deploy; past outcomes keep the rule they were booked under (OQ-04, OQ-06, OQ-34) |
| Cook bank details | Store in billing DB; store only provider references | Only RazorpayX ids, holder name, IFSC and last four digits; account number held in memory during the create call and never logged or stored; entered by ops in Release 1 | Meets platform BR-52 and A-23; reduces PII; ops onboarding is already manual (A-22). Alternative in OQ-104 |
| Payout moment of ledger transfer | Move cook payable when money leaves; when the payout is created | At creation (cook payable to payout in transit), paid and reversal later | A payable amount can never be included in two payouts; failed payout reverses cleanly |
| Month boundary | Meal date; posting time | Posting time in IST (`[first day 00:00 IST, first day of next month 00:00 IST)`) | Closed months do not change when an offline mark syncs late; late postings land in the month they were booked |
| Report immutability | Recompute on every read; stored snapshots | Stored snapshots with `asOfLedgerSeq` and version | Finance gets the same numbers on re-download; regenerating creates version n+1 |
| Report file format | CSV; XLSX; PDF | CSV (long format, UTF-8 with BOM) in Release 1, XLSX behind `billing.reportXlsxEnabled` | Meets "downloadable file" (A-18), no dependency; XLSX is optional |
| Consuming delivery events | Consume delivery events (plan.md dotted arrow); direct calls (contracts catalogue) | Direct calls from delivery and orders | Catalogue is the agreed contract; avoids two ways to book one outcome (OQ-108) |
| Materialised balances | Maintain balance table; aggregate from ledger | Aggregate from ledger with indexes in Release 1 | Volume is about 5,000 entries per working day; one source of truth; revisit after the M6 load test |

## 7. Cross-cutting concerns
- Security: webhook authenticated by HMAC (`BR-30`); all other endpoints use platform `@Roles`. Secrets only through `SecretsProvider` (`billing/razorpay/key-secret`, `billing/razorpay/webhook-secret`, `billing/razorpayx/key-id`, `billing/razorpayx/key-secret`, `billing/razorpayx/account-number`). No card number, UPI id or bank account number is stored or logged; webhook payloads are reduced to a whitelist before storage. Customers see only their own records (404 otherwise); cooks only their own earnings and payouts. Finance and ops share the `ops` role (platform fixes four roles, OQ-46 platform, OQ-105).
- Auditability: every journal has an audit row (`billing.journal.posted`) with `causeEventId`; every adjustment, payout run, bank-account change and report generation has an audit row with reason. Ledger rows cannot be updated or deleted (trigger plus role grants).
- Observability: metrics `dabba_billing_*` (spec 6), ERROR log on any failed integrity check, alarm when `dabba_billing_reconciliation_unexplained_paise > 0`, webhook signature failures, any failed payout, any open exception older than 24 h. Logs carry IDs only.
- Error handling: BIL error codes (spec 2.5). Calls to Razorpay use timeout `billing.provider.timeoutMs` (8,000), retries by `JobQueue` with platform backoff, and idempotency keys derived from our IDs. A Razorpay outage never blocks recording meal outcomes (they are internal).
- Performance: all reads are index-driven; `recordMealOutcome` is one transaction of at most 4 inserts plus outcome and audit rows. Ledger growth about 5,000 entries per working day at launch (about 400,000 per month at 50 cooks); monthly partitioning is a later option.
- Configuration: all keys in spec section 7 (`defineConfig`); `billing.*` overrides need a reason and are audited by platform.

## 8. Risks and open questions
| Risk | Impact | Mitigation |
|------|--------|-----------|
| Payout rules for late-skipped and substituted meals are undecided (OQ-04, OQ-06, OQ-34) | Cooks paid wrongly, books disputed | Policy flags with labelled proposed defaults, policy snapshot per outcome, manual adjustments to correct; decision needed before M5 |
| Commission rate unset (OQ-11) | Cannot go live | `billing.commissionBps` required in staging and production (platform refuses to start without it) |
| Missed or duplicated Razorpay webhooks | Customer paid but not activated; double posting | Event-id de-duplication, idempotent processors, daily sync that adopts missed payments, exception list |
| Rounding drift from per-meal commission | Cents of difference between expectation and ledger | Commission is a stored integer per meal; reconciliation sums stored integers, not recomputed percentages |
| Unconsumed advance when a subscription ends, price changes or a holiday is added after payment | Money held with no rule to return it | Shown as "balances held" in the report, never as unexplained; rule is OQ-102 |
| Pilot cause of unbalanced books unknown (OQ-18) | The same cause may recur | Independent-source checks (payments table, Razorpay data, sub-ledgers) so any gap becomes a named exception |
| RazorpayX account funding and KYC lead time | Payout runs fail with insufficient balance | `payout.failed` with reason `insufficient_balance` opens a critical exception; OQ-103 and OQ-104 |
| Ledger is write-once | A bug posts wrong amounts permanently | Reversal journals, `reverse_journal` adjustment, tests of every posting rule, daily integrity job |

Open questions are listed in spec section 9 (OQ-100 to OQ-109 plus the existing OQ-04, OQ-05, OQ-06, OQ-08, OQ-11, OQ-14, OQ-18, OQ-33, OQ-34).
