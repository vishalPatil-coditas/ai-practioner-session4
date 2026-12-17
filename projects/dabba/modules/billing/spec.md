# Spec: billing

- Module ID: MOD-billing
- Status: Draft
- Covers: REQ-003, REQ-008, REQ-009, REQ-017, REQ-018, REQ-019, REQ-021, REQ-026, REQ-041, REQ-042, REQ-043, REQ-044, REQ-045, REQ-046, REQ-049, REQ-058, NFR-004, NFR-008

## 1. Summary
`billing` records and moves all money for Dabba. It keeps an append-only double-entry ledger in which every journal balances, carries the id of the event that caused it and has an audit row; corrections are made only by reversing journals (NFR-004, NFR-008). It takes customer payments through Razorpay (order, webhook, confirm, failed/expired/late payments, refunds; UPI and cards), turns each meal outcome reported by subscriptions, orders and delivery into ledger postings (earnings, commission, credits, late-skip charge), keeps customer credits as lots applied to the next monthly subscription charge, pays cooks weekly by bank transfer (RazorpayX) with failure handling and carry-forward, holds steel-box deposits, books Release 2 compensation with cost allocation to the party at fault, and produces the month-end reconciliation report (downloadable CSV, optional XLSX) that proves, to 0 paise tolerance, that money in equals refunds, payouts, commission and platform income, minus platform-borne compensation, plus the balances still held (credits, advances, deposits, cook payable, in-flight items). Open payout questions (OQ-04, OQ-06, OQ-34) are explicit policy flags with labelled proposed defaults. Billing depends on `platform` only and never calls another business module.

Conventions: `Paise`, `Instant`, `BusinessDate`, `Id<P>`, error envelope, `Page<T>`, `@Idempotent()`, `@Roles`, `UnitOfWork`, `EventBus`, `AuditLog`, `JobRunner`, `JobQueue`, `ConfigService`, `FeatureFlags`, `SecretsProvider`, `percentBps`, `allocate` are those of `modules/platform/spec.md` and are not redefined. "Month" = `YYYY-MM` in IST. "Proposed default, to confirm" values are configuration, not assumptions. Illustrative rates in examples (for example 1000 bps) are NOT the commission rate, which is unset (OQ-11).

## 2. Public interface
All HTTP paths are under `/api/v1`. Service functions are exported from `modules/billing/index.ts` as `BillingService` (the only import surface for other modules, platform BR-61). Every function runs inside the caller's `UnitOfWork` if one is active, otherwise opens its own (except `createPaymentOrder` and `requestBoxDeposit`, which must call Razorpay outside a transaction, see their text). Errors thrown are `AppError` with the `BIL_*` or `PLT_*` codes of 2.5.

### 2.1 BillingService.createPaymentOrder
- Type: function (per contracts catalogue)
- Purpose: create (or return) the Razorpay payment order for a monthly subscription or a box deposit, applying customer credits to the next monthly subscription charge (REQ-003, REQ-008, REQ-009, REQ-058).
- Inputs: `{ customerId: string, purpose: 'subscription'|'box_deposit', referenceId: string (subscriptionId or depositId), grossAmountPaise: Paise (integer, 100 to billing.maxPaymentPaise), applyCredits: boolean, idempotencyKey?: string }`
- Outputs: `{ paymentOrderId: Id<'pay'>, razorpayOrderId: string | null, amountDuePaise: Paise, creditAppliedPaise: Paise, expiresAt: Instant | null, state: 'created'|'captured', razorpayKeyId: string | null }`. `razorpayOrderId`, `expiresAt` and `razorpayKeyId` are null only when `amountDuePaise = 0` (credits cover everything; state `captured` immediately). `grossAmountPaise = amountDuePaise + creditAppliedPaise`.
- Errors: `PLT_VALIDATION_FAILED` (bad amount or ids); `BIL_AMOUNT_INVALID` (below 100 paise or above `billing.maxPaymentPaise`; `box_deposit` amount different from the deposit's amount); `BIL_ALREADY_PAID` (409, reference already captured); `BIL_DEPOSIT_NOT_FOUND` (purpose `box_deposit` and unknown deposit for this customer); `BIL_PROVIDER_UNAVAILABLE` (503, retryable, Razorpay timeout or 5xx); `BIL_PROVIDER_REJECTED` (422, Razorpay 4xx).
- Preconditions / postconditions: at most one open order (state `creating` or `created`) per (customerId, purpose, referenceId). Same inputs as the open order returns it unchanged. Different `grossAmountPaise` or `applyCredits` cancels the open order (credits released) and creates a new one. For `box_deposit`, `applyCredits` is forced to false. Credits are reserved, not consumed, until capture (BR-13). Razorpay is called outside any DB transaction (two transactions around the call, BR-24).
- Idempotency / side effects: idempotent per open order as above and per `idempotencyKey` when given (same key and different payload: `PLT_IDEMPOTENCY_KEY_REUSED`). Inserts `payment_order`, reserves credit lots, calls Razorpay `POST /v1/orders`; when `amountDuePaise = 0` posts journal PR-01 and publishes `billing.payment.captured` in the same UoW.
- Covers: REQ-003, REQ-008, REQ-009, REQ-041, REQ-058, NFR-004, NFR-008

### 2.2 BillingService.getCreditBalance
- Type: function (per contracts catalogue)
- Purpose: customer credit balance for display and for subscriptions to show the next charge (REQ-008, REQ-009, REQ-042).
- Inputs: `{ customerId: string }` or positional `customerId` (both accepted); optional `includeEntries?: boolean` (default false; max 50 most recent lots).
- Outputs: `{ balancePaise: Paise, reservedPaise: Paise, entries?: CreditLotView[] }`. `balancePaise` = sum over non-expired lots of (`remainingPaise` minus `reservedPaise`), i.e. what a new order could apply now. `reservedPaise` = held by open orders. Unknown customer returns zeros (no error).
- Errors: `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: read-only; consistent snapshot (one statement).
- Idempotency / side effects: none.
- Covers: REQ-008, REQ-009, REQ-042

### 2.3 BillingService.recordMealOutcome
- Type: function (per contracts catalogue; optional fields added)
- Purpose: book one meal outcome: earnings and commission, credit, or late-skip charge (REQ-008, REQ-009, REQ-045, REQ-046, REQ-058; payout policy per OQ-04, OQ-06, OQ-34).
- Inputs: `{ mealRef: { subscriptionId: string, customerId: string, cookId: string, date: BusinessDate, mealId?: string, substitutedFromCookId?: string, isTrial?: boolean, cookPricePaise?: Paise }, outcome: 'delivered'|'skipped_on_time'|'paused'|'skipped_late'|'not_delivered', mealPricePaise: Paise (integer 1 to 10,000,000), idempotencyKey: string (16 to 64 chars of A-Z a-z 0-9 _ -) }`. `cookId` is the cook who cooked or would have cooked and is paid: for a substituted meal it is the substitute cook. `mealPricePaise` is the cook's listed price that the customer pays (REQ-058). `cookPricePaise` (the substitute dish's own price) is needed only when `billing.policy.substitutePayoutBasis = lower_of_prices` and `substitutedFromCookId` is set. `mealId` is part of the dedupe key when present (shared subscriptions, OQ-109).
- Outputs: `{ outcomeId: Id<'out'>, journalId: Id<'jrn'>|null, replayed: boolean, creditIssuedPaise: Paise, creditLotId: Id<'crl'>|null, cookEarningPaise: Paise, commissionPaise: Paise, retainedPaise: Paise }`. `journalId` is null when nothing is posted (trial meals that are not delivered). Posting rules: table PR-07 (4.2).
- Errors: `PLT_VALIDATION_FAILED`; `PLT_IDEMPOTENCY_KEY_REUSED` (same key, different payload); `BIL_OUTCOME_CONFLICT` (409, (subscription, date, meal key) already has a different outcome or price); `BIL_COOK_PRICE_REQUIRED` (422); `BIL_CONFIG_MISSING` (503, `billing.commissionBps` unset in `local`/`test`; staging and production cannot start without it).
- Preconditions / postconditions: the caller (subscriptions for `skipped_on_time`, `paused`, `skipped_late`; orders for `not_delivered` with no substitute; delivery for `delivered` and `not_delivered`) decides the outcome; billing never checks cut-off or capacity. Postcondition: ledger journal balanced, outcome row stored with a snapshot of the policy flags and commission rate, audit row written, events published (BR-56).
- Idempotency / side effects: idempotent per `idempotencyKey` and per (subscriptionId, date, mealId-or-empty): a repeat with the same outcome and price returns the stored result with `replayed: true` and posts nothing. Publishes `billing.meal_outcome.recorded` and, when a credit is issued, `billing.credit.issued`.
- Covers: REQ-008, REQ-009, REQ-042, REQ-045, REQ-046, REQ-058, NFR-004, NFR-008

### 2.4 BillingService.reverseMealOutcome (added)
- Type: function (added; needed when a customer cancels an on-time skip or pause after the outcome was recorded, or ops corrects a wrong outcome; OQ-107)
- Purpose: undo a recorded outcome by a reversing journal so a new outcome can be recorded for the same meal.
- Inputs: `{ mealRef: { subscriptionId, date, mealId? }, reason: string (5 to 500 chars), idempotencyKey: string }`
- Outputs: `{ outcomeId, reversalJournalId, reversed: true }`
- Errors: `BIL_OUTCOME_NOT_FOUND` (404); `BIL_CREDIT_ALREADY_APPLIED` (409, outcome issued a credit lot that is partly consumed or reserved: `remainingPaise <> amountPaise` or `reservedPaise > 0`); `BIL_JOURNAL_NOT_REVERSIBLE` (409, already reversed); `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: mirrors every entry of the outcome journal (swap debit and credit); credit lot set to `remaining = 0` with `status = 'reversed'`; outcome row gets `reversed_at`. Cook payable may go negative if the cook was already included in a payout (shown, carried forward).
- Idempotency / side effects: idempotent per key; second call with a new key on an already reversed outcome returns `BIL_JOURNAL_NOT_REVERSIBLE`. Audited with reason. Publishes `billing.credit.reversed` when a credit existed.
- Covers: REQ-008, REQ-009, NFR-004, NFR-008

### 2.5 Error catalogue (`BIL_*`, declared with `defineErrors('BIL', ...)`)
| Code | HTTP | Retryable | Meaning |
|------|------|-----------|---------|
| `BIL_AMOUNT_INVALID` | 422 | no | Amount outside 100 to `billing.maxPaymentPaise`, or deposit amount mismatch |
| `BIL_ALREADY_PAID` | 409 | no | Reference already has a captured order |
| `BIL_PAYMENT_ORDER_NOT_FOUND` | 404 | no | Unknown order, or not the caller's |
| `BIL_PAYMENT_SIGNATURE_INVALID` | 422 | no | Checkout confirm signature mismatch |
| `BIL_WEBHOOK_SIGNATURE_INVALID` | 401 | no | Webhook signature missing or wrong |
| `BIL_PROVIDER_UNAVAILABLE` | 503 | yes | Razorpay or RazorpayX timeout or 5xx |
| `BIL_PROVIDER_REJECTED` | 422 | no | Razorpay 4xx (`reason` in `params.providerCode`) |
| `BIL_CONFIG_MISSING` | 503 | no | Required `billing.*` key unset (non-production only) |
| `BIL_OUTCOME_CONFLICT` | 409 | no | Meal already has a different outcome or price |
| `BIL_OUTCOME_NOT_FOUND` | 404 | no | No active outcome for the meal |
| `BIL_OUTCOME_REQUIRED` | 409 | yes | Compensation arrived before the meal outcome; caller retries |
| `BIL_COOK_PRICE_REQUIRED` | 422 | no | `cookPricePaise` missing for `lower_of_prices` |
| `BIL_CREDIT_ALREADY_APPLIED` | 409 | no | Credit lot partly consumed or reserved |
| `BIL_INSUFFICIENT_CREDIT` | 422 | no | Adjustment wants more unreserved credit than exists |
| `BIL_DEPOSIT_NOT_CONFIGURED` | 422 | no | `billing.boxDepositPaise` unset |
| `BIL_DEPOSIT_NOT_FOUND` | 404 | no | Unknown deposit |
| `BIL_DEPOSIT_STATE_INVALID` | 409 | no | Deposit in a state that does not allow the call |
| `BIL_COMPENSATION_EXISTS` | 409 | no | Meal already compensated (one per meal) |
| `BIL_FAULT_PARTY_ID_REQUIRED` | 422 | no | `faultPartyId` missing for rider fault |
| `BIL_REFUND_EXCEEDS_PAYMENT` | 422 | no | Refund above captured minus refunded |
| `BIL_PAYOUT_NOT_FOUND` | 404 | no | Unknown payout or run |
| `BIL_PAYOUT_STATE_INVALID` | 409 | no | Payout state does not allow retry |
| `BIL_BANK_ACCOUNT_INVALID` | 422 | no | IFSC, number or holder name fails validation, or provider rejects |
| `BIL_BANK_ACCOUNT_MISSING` | 422 | no | Cook has no active bank account |
| `BIL_REPORT_NOT_FOUND` | 404 | no | No stored report for the month |
| `BIL_MONTH_NOT_STARTED` | 422 | no | Month starts in the future |
| `BIL_FORMAT_NOT_ENABLED` | 422 | no | `format=xlsx` while `billing.reportXlsxEnabled` is false |
| `BIL_ADJUSTMENT_INVALID` | 422 | no | Adjustment parameters fail its rules (2.13) |
| `BIL_JOURNAL_NOT_REVERSIBLE` | 409 | no | Journal type not reversible, or already reversed |
| `BIL_EXCEPTION_NOT_FOUND` | 404 | no | Unknown exception id |
- Covers: NFR-009 (platform), NFR-004

### 2.6 BillingService.requestBoxDeposit
- Type: function (per contracts catalogue; extra optional outputs)
- Purpose: charge the refundable deposit for a steel box to the customer who holds it (REQ-049).
- Inputs: `{ customerId: string, boxId: string }`
- Outputs: `{ depositId: Id<'dep'>, state: 'requested'|'held', amountPaise: Paise, paymentOrderId?: Id<'pay'>, razorpayOrderId?: string, expiresAt?: Instant }`
- Errors: `BIL_DEPOSIT_NOT_CONFIGURED` (422); `BIL_PROVIDER_UNAVAILABLE` (503, retryable; the deposit row still exists in `requested` without an order and the customer endpoint 2.10 can create the order later).
- Preconditions / postconditions: amount = `billing.boxDepositPaise`. One live deposit per (customerId, boxId) (states `requested`, `held`, `release_pending`): a repeat call returns it. Credits never pay deposits.
- Idempotency / side effects: idempotent per (customerId, boxId) while live. Creates the deposit and a Razorpay order (purpose `box_deposit`). Deposit becomes `held` on capture, publishing `billing.deposit.charged`.
- Covers: REQ-049, NFR-004

### 2.7 BillingService.releaseBoxDeposit
- Type: function (per contracts catalogue)
- Purpose: refund or forfeit the deposit when the box comes back or is lost (REQ-049).
- Inputs: `{ depositId: string, reason: 'returned'|'lost', idempotencyKey?: string }`
- Outputs: `{ depositId, state: 'released'|'release_pending'|'forfeited'|'cancelled', refundId?: Id<'rfd'>, creditLotId?: Id<'crl'> }`
- Errors: `BIL_DEPOSIT_NOT_FOUND`; `BIL_DEPOSIT_STATE_INVALID` (a different reason after release, or reason `returned` after `forfeited`).
- Preconditions / postconditions: by (state, reason): `requested` + any: order cancelled, state `cancelled`, nothing posted. `held` + `returned`: with `billing.depositRefundMode = razorpay_refund` (Proposed default, to confirm, OQ-14) posts PR-09a and queues a refund, state `release_pending` until `refund.processed`, then `released`; with `credit` posts PR-09b, state `released`. `held` + `lost`: posts PR-09c, state `forfeited` (Proposed default, to confirm: a lost box forfeits the full deposit, OQ-14). Repeating the same call returns the current result.
- Idempotency / side effects: idempotent per (depositId, reason). Publishes `billing.deposit.released {depositId, outcome}`.
- Covers: REQ-049, NFR-004, NFR-008

### 2.8 BillingService.recordCompensation (Release 2, M7, behind `flag.release2.compensation`)
- Type: function (per contracts catalogue; optional fields added)
- Purpose: give the customer a full meal credit for a late, wrong or undelivered meal and allocate the cost to the party at fault (REQ-017, REQ-018, REQ-019, REQ-021; fault decided by delivery per REQ-020).
- Inputs: `{ mealRef: { subscriptionId, customerId, cookId, date, mealId? }, kind: 'late'|'wrong'|'not_delivered', faultParty: 'cook'|'rider'|'platform', faultPartyId?: string, evidence: { faultDecisionEventId?: string, stageTimes?: { readyAt?: Instant, pickedUpAt?: Instant, deliveredAt?: Instant }, note?: string (max 500) }, idempotencyKey?: string }`. `faultPartyId` = rider id when `faultParty = 'rider'` (required); cook id when `'cook'` (defaults to `mealRef.cookId`).
- Outputs: `{ compensationId: Id<'cmp'>, creditIssuedPaise: Paise, creditLotId: Id<'crl'>|null, allocation: 'cook_recovered'|'rider_receivable'|'platform_borne'|'none', journalId: Id<'jrn'>|null }`
- Errors: flag off: `PLT_FEATURE_DISABLED` (404); `BIL_OUTCOME_REQUIRED` (409, retryable: no recorded outcome yet); `BIL_COMPENSATION_EXISTS` (409, a different compensation already exists for the meal); `BIL_FAULT_PARTY_ID_REQUIRED` (422); `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: `late` and `wrong` need a `delivered` outcome for the meal; `not_delivered` needs a `not_delivered` outcome. Amount and rules: BR-78 to BR-86; posting PR-10.
- Idempotency / side effects: idempotent per (subscriptionId, date, mealId-or-empty): same kind and fault party returns the stored result. Publishes `billing.compensation.recorded` and `billing.credit.issued`. Evidence stored as jsonb (max 8 KB).
- Covers: REQ-017, REQ-018, REQ-019, REQ-021, REQ-042, NFR-004, NFR-008

### 2.9 POST /billing/webhooks/razorpay
- Type: HTTP, `@Public()` (authenticated by signature, not by token; not `@Idempotent()`, de-duplicated by provider event id)
- Purpose: receive Razorpay and RazorpayX events (payments, refunds, payouts, settlements).
- Inputs: raw body (the exact bytes, parsed JSON afterwards), headers `X-Razorpay-Signature` (hex HMAC-SHA256 of the raw body with `billing/razorpay/webhook-secret`), `X-Razorpay-Event-Id`.
- Outputs: 200 `{ "status": "processed" | "duplicate" | "ignored" }`.
- Errors: signature missing or wrong -> 401 `BIL_WEBHOOK_SIGNATURE_INVALID` (nothing stored except metric `dabba_billing_webhook_signature_failures_total`); processing failure -> 500 `PLT_INTERNAL` so Razorpay retries (nothing committed).
- Preconditions / postconditions: events handled: `payment.captured`, `payment.failed`, `order.paid`, `refund.processed`, `refund.failed`, `payout.processed`, `payout.failed`, `payout.rejected`, `payout.reversed`, `settlement.processed` (names to verify against current Razorpay docs). Others: stored, 200 `ignored`.
- Idempotency / side effects: one UoW per delivery: insert `webhook_event` (PK = event id; conflict means `duplicate`), process, commit. Actor for audit and events is `{type:'webhook', source:'razorpay'}`.
- Covers: REQ-041, REQ-026, NFR-004, NFR-008

### 2.10 Customer HTTP (`@Roles('customer')`, own records only; other users' ids return 404)
- `GET /billing/me/credits` -> 200 `{ balancePaise, reservedPaise, creditExpiryDays: number|null, items: CreditLotView[], page }` (Page, newest first). Covers REQ-008, REQ-009, REQ-042.
- `GET /billing/me/payments?cursor&limit` -> `Page<PaymentView>` newest first. Covers REQ-041.
- `GET /billing/me/payments/{paymentOrderId}` -> `PaymentView` (status polling after checkout). Error `BIL_PAYMENT_ORDER_NOT_FOUND`. Covers REQ-041.
- `POST /billing/me/payments/{paymentOrderId}/confirm` (`@Idempotent()`) body `{ razorpayPaymentId, razorpayOrderId, razorpaySignature }` -> 200 `PaymentView`. Verifies BR-29, fetches the payment from Razorpay (outside any transaction), then runs the capture processor (BR-26). If Razorpay does not yet report `captured`, returns the current state with `status: 'pending'` and posts nothing. Errors: `BIL_PAYMENT_SIGNATURE_INVALID`, `BIL_PAYMENT_ORDER_NOT_FOUND`, `BIL_PROVIDER_UNAVAILABLE`. Covers REQ-003, REQ-041.
- `GET /billing/me/deposits` -> `{ items: DepositView[] }` (bounded, at most 20). Covers REQ-049.
- `POST /billing/me/deposits/{depositId}/payment-order` (`@Idempotent()`) -> 200 `{ paymentOrderId, razorpayOrderId, amountDuePaise, expiresAt, razorpayKeyId }`: creates or returns the open order for a `requested` deposit. Errors `BIL_DEPOSIT_NOT_FOUND`, `BIL_DEPOSIT_STATE_INVALID`. Covers REQ-049.

### 2.11 Cook HTTP (`@Roles('cook')`, own records only)
- `GET /billing/cook/earnings?from&to&cursor&limit` (BusinessDates, window at most 93 days) -> `{ summary: { payableBalancePaise, inTransitPaise, paidTotalPaise, nextPayoutDate: BusinessDate|null, commissionBps: number }, items: EarningLineView[], page }`. Lines are the cook's `COOK_PAYABLE` entries (earnings with gross, commission and net; recoveries; adjustments). Covers REQ-026, REQ-043, REQ-045.
- `GET /billing/cook/payouts?cursor&limit` -> `Page<PayoutView>` newest first. Covers REQ-026, REQ-043.
- `GET /billing/cook/bank-account` -> `{ bankName?, ifsc, accountLast4, holderName, status }` or 404 when none. Never returns a full account number. Covers REQ-026.

### 2.12 Ops HTTP: payouts and bank accounts (`@Roles('ops')`)
- `POST /billing/ops/payout-runs` (`@Idempotent()`) body `{ runDate?: BusinessDate (default today IST), cookIds?: string[], reason: string (5..500) }` -> 201 `PayoutRunView` (`runId`, counts, per-cook `{cookId, amountPaise, state|skipReason}`). Starts a run now with the same rules as the scheduled run (BR-57 to BR-60); `cookIds` limits it. Also used for the scheduled weekly run (actor `job`). Errors `BIL_CONFIG_MISSING`. Covers REQ-026, REQ-043.
- `GET /billing/ops/payout-runs?cursor&limit` and `GET /billing/ops/payout-runs/{runId}` -> `Page<PayoutRunView>` / `PayoutRunView` with `payouts: PayoutView[]`. Covers REQ-043.
- `POST /billing/ops/payouts/{payoutId}/retry` (`@Idempotent()`) body `{ reason }` -> 201 `PayoutView` (a new payout for the cook's current payable balance, `retryOfPayoutId` set). Only when the old payout is `failed` or `reversed` and the balance rules of BR-58 pass. Errors `BIL_PAYOUT_NOT_FOUND`, `BIL_PAYOUT_STATE_INVALID`, `BIL_BANK_ACCOUNT_MISSING`. Covers REQ-026.
- `PUT /billing/ops/cooks/{cookId}/bank-account` body `{ holderName: 2..100 chars, accountNumber: 9..18 digits, ifsc: ^[A-Z]{4}0[A-Z0-9]{6}$, bankName?: string }` -> 200 masked view. Creates a RazorpayX contact and fund account (outside a transaction), stores references (BR-69), marks the previous account `replaced`, audits with `reason: 'cook bank account set'` (no number). The number is never logged, stored or returned. Errors `BIL_BANK_ACCOUNT_INVALID`, `BIL_PROVIDER_UNAVAILABLE`. Covers REQ-026.

### 2.13 Ops HTTP: ledger, adjustments, exceptions (`@Roles('ops')`)
- `GET /billing/ops/ledger?from&to&account&customerId&cookId&journalId&causeEventId&sourceRef&cursor&limit` -> `Page<LedgerEntryView>` ordered by `seq` descending. At least one filter, or a `from`/`to` window of at most 31 days, is required (`PLT_VALIDATION_FAILED`). Covers REQ-041, REQ-042, REQ-043, NFR-008.
- `GET /billing/ops/journals/{journalId}` -> `{ journal, entries: LedgerEntryView[], reversedBy?: journalId, auditId }`. Covers NFR-008.
- `POST /billing/ops/adjustments` (`@Idempotent()`) body `{ type, reason: string (5..500), ...params }` -> 201 `{ adjustmentId: Id<'mad'>, journalId, creditLotId?, refundId? }`. Types and posting (4.2 PR-12):
  - `credit_grant { customerId, amountPaise }` - goodwill credit (Dr `ADJUSTMENT_EXPENSE`, Cr `CUSTOMER_CREDITS`; lot source `manual`).
  - `credit_reduce { customerId, amountPaise }` - removes unreserved credit FIFO; `BIL_INSUFFICIENT_CREDIT` if not enough.
  - `credit_refund { customerId, paymentOrderId, amountPaise }` - turns unreserved credit into a Razorpay refund of that captured payment (for a credit left when a subscription ends, OQ-05, OQ-102); `BIL_REFUND_EXCEEDS_PAYMENT` / `BIL_INSUFFICIENT_CREDIT`.
  - `refund_unallocated { paymentOrderId, razorpayPaymentId }` - refunds a receipt held in `UNALLOCATED_RECEIPTS`.
  - `cook_payable_adjust { cookId, amountPaise (signed, non-zero) }` - positive pays more, negative recovers.
  - `rider_receivable_settle { riderId, amountPaise }` (cash received) and `rider_receivable_write_off { riderId, amountPaise }` (Release 2, OQ-08).
  - `reverse_journal { journalId }` - reverses a journal of type `meal_outcome`, `compensation`, `adjustment` (BR-5, BR-102).
  Errors `BIL_ADJUSTMENT_INVALID`, `BIL_JOURNAL_NOT_REVERSIBLE`, and those named above. Every adjustment is audited with `reason`; there is no free-form "debit this, credit that" type. Covers REQ-042, REQ-043, NFR-004, NFR-008.
- `GET /billing/ops/exceptions?status=open|resolved&type&cursor&limit` -> `Page<ExceptionView>`; `POST /billing/ops/exceptions/{exceptionId}/resolve` (`@Idempotent()`) body `{ note: 5..500 }` -> 200. Resolving never changes the ledger; the fix is an adjustment or a sync. Error `BIL_EXCEPTION_NOT_FOUND`. Covers REQ-044, NFR-004.
- `POST /billing/ops/razorpay-sync` (`@Idempotent()`) body `{ fromDate, toDate }` (at most 31 days) -> 202: runs the daily sync of 2.16 for that window. Covers REQ-044.

### 2.14 Ops HTTP: month-end reconciliation (`@Roles('ops')`)
- `GET /billing/ops/reconciliation?month=YYYY-MM&version?&live?` -> 200 `ReconciliationReport` (4.5). Default: latest stored version. `live=true` computes without storing (`reportId: null`). Errors `BIL_REPORT_NOT_FOUND`, `BIL_MONTH_NOT_STARTED`.
- `POST /billing/ops/reconciliation/{month}/generate` (`@Idempotent()`) body `{ reason?: string }` -> 201 `ReconciliationReport` (new version n+1; snapshot immutable). A month that has not ended yields `provisional: true`. Audited. Publishes `billing.reconciliation.generated`.
- `GET /billing/ops/reconciliation/{month}/file?format=csv|xlsx&version?` -> 200 file, `Content-Disposition: attachment; filename="dabba-reconciliation-<month>-v<version>.<ext>"`, `Content-Type: text/csv; charset=utf-8` or `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`. Built only from the stored snapshot (byte-identical on repeat). Default `csv`. Errors `BIL_REPORT_NOT_FOUND`, `BIL_FORMAT_NOT_ENABLED`.
- Covers: REQ-044, NFR-004, NFR-008

### 2.15 Events published by billing
All envelopes per platform 4.2; aggregate and payload below (schemaVersion 1; ids and amounts only, no PII). Billing consumes no events.
| Event | Aggregate (id) | Payload | Consumers |
|-------|----------------|---------|-----------|
| `billing.payment.captured` | `payment_order` (`pay_`) | `{ paymentOrderId, referenceId, purpose, amountPaise (gross = cash + credits), cashPaise, creditAppliedPaise, customerId }` | subscriptions (activate) |
| `billing.payment.failed` | `payment_order` | `{ paymentOrderId, referenceId, purpose, terminal: boolean, reason: 'attempt_failed'\|'expired'\|'creation_failed'\|'cancelled', providerCode?: string }` | subscriptions |
| `billing.credit.issued` | `credit_lot` (`crl_`) | `{ creditLotId, customerId, amountPaise, source: 'skipped_on_time'\|'paused'\|'not_delivered'\|'compensation'\|'manual'\|'deposit_refund', subscriptionId?, mealDate?, journalId }` | none yet |
| `billing.credit.reversed` | `credit_lot` | `{ creditLotId, customerId, amountPaise, journalId }` | none yet |
| `billing.credit.expired` | `credit_lot` | `{ creditLotId, customerId, amountPaise, journalId }` | none yet |
| `billing.meal_outcome.recorded` | `meal_outcome` (`out_`) | `{ outcomeId, subscriptionId, customerId, cookId, date, outcome, mealPricePaise, cookEarningPaise, commissionPaise, creditIssuedPaise, retainedPaise, journalId }` | none yet |
| `billing.compensation.recorded` (R2) | `compensation` (`cmp_`) | `{ compensationId, subscriptionId, date, kind, faultParty, creditIssuedPaise, allocation }` | none yet |
| `billing.payout.created` | `payout` (`pyo_`) | `{ payoutId, runId, cookId, amountPaise }` | none yet |
| `billing.payout.paid` | `payout` | `{ payoutId, cookId, amountPaise, utr?: string }` | none yet |
| `billing.payout.failed` | `payout` | `{ payoutId, cookId, amountPaise, reason, terminal: true }` | none yet |
| `billing.deposit.charged` | `box_deposit` (`dep_`) | `{ depositId, customerId, boxId, amountPaise }` | delivery (optional) |
| `billing.deposit.released` | `box_deposit` | `{ depositId, customerId, boxId, outcome: 'refunded'\|'credited'\|'forfeited'\|'cancelled', amountPaise }` | delivery (optional) |
| `billing.refund.processed` | `refund` (`rfd_`) | `{ refundId, amountPaise, reason }` | none yet |
| `billing.reconciliation.generated` | `reconciliation_report` (`rcn_`) | `{ reportId, month, version, status: 'balanced'\|'unexplained_difference', unexplainedPaise, provisional }` | none yet (ops alert is OQ-108) |
| `billing.exception.raised` | `finance_exception` (`exc_`) | `{ exceptionId, type, severity: 'warning'\|'critical', amountPaise, subjectRef }` | none yet (OQ-108) |
- Covers: REQ-041, REQ-042, REQ-043, REQ-044, NFR-008

### 2.16 Scheduled jobs and workers (platform `JobRunner` / `JobQueue`; all handlers idempotent per `scheduledFor` or `jobId`)
| Name | Schedule (IST) | Purpose |
|------|----------------|---------|
| `billing.payment_order_sweep` | every 60 s | Expire orders past `expiresAt`, release credit reservations, adopt `creating` orders older than 2 minutes (BR-23, BR-25) |
| `billing.payout_run` | cron `0 <h> * * *` at `billing.payoutRunTime`; acts only when the IST weekday = `billing.payoutWeekday` | Weekly payout run (BR-57) |
| `billing.payout_submit` (queue) | on enqueue | Submit one payout to RazorpayX (BR-61) |
| `billing.refund_submit` (queue) | on enqueue | Submit one refund to Razorpay (BR-37) |
| `billing.razorpay_sync` | 04:00 daily | Import payments, refunds, settlements, payouts of the previous IST day; adopt missed webhooks; open exceptions (BR-91) |
| `billing.integrity_check` | 05:00 daily | Run checks CK-01 to CK-06 on the whole ledger, set gauge, open exceptions |
| `billing.credit_expiry` | 00:10 daily | Expire lots (BR-17); no-op while `billing.creditExpiryDays` is unset |
| `billing.reconciliation_month_end` | `0 6 1 * *` | Generate the previous month's report (BR-87) |
| `billing.retention_sweep_hook` | via platform sweep | Purge `webhook_event.payload` older than 90 days |
- Covers: REQ-026, REQ-043, REQ-044, NFR-004, NFR-009 (platform)

## 3. Behaviour rules
Numbered and testable. Numbers use an illustrative rate of 1000 bps unless stated; the real rate is unset (OQ-11).

Ledger and audit
- BR-1: A journal has at least one entry. Every entry has `amountPaise >= 1` (integer), `debitAccount <> creditAccount`, both codes in the chart of accounts (4.1), and the dimension fields required by 4.1. An insert violating this is rejected by the database (CHECK/FK) and the posting throws `PLT_INTERNAL`; nothing commits.
- BR-2: `journal.totalPaise` equals the sum of its entries (deferred constraint trigger). The sum of all entry amounts equals the sum of all journal totals (check CK-01); debits equal credits by construction because each entry is a pair.
- BR-3: `UPDATE` and `DELETE` on `ledger_entry`, `journal` and `reconciliation_report` fail for every role (trigger) and the runtime role has only `INSERT` and `SELECT`. The only editable ledger-adjacent rows are `credit_lot`, `payment_order`, `payout`, `refund`, `box_deposit` state columns (sub-ledger and workflow state, never amounts of posted entries).
- BR-4: Every journal stores `causeEventId` (not null; the id of a billing event published in the same UoW, 2.15) and `sourceRef` (`webhook:<eventId>`, `idem:<key>`, `job:<runId>`, `manual:<auditId>`, `api:<requestId>`), and has one audit row `billing.journal.posted` (`subject = journal`, `causeEventId`). Event, journal and audit commit together or not at all.
- BR-5: Corrections are made only by a reversing journal: one entry per original entry with debit and credit accounts swapped, same amount and dimensions, `reversesJournalId` = original. A journal can be reversed once (unique index); a journal of type `reversal` cannot be reversed; original rows are never modified.
- BR-6: `entryId` is `led_<ULID>`, `journalId` `jrn_<ULID>`, `postedAt` from `Clock`, `effectiveDate` = IST date of `postedAt`.
- BR-7: Posting outside a UnitOfWork throws `PLT_NO_ACTIVE_TRANSACTION`.
- BR-8: Any amount that is not a safe integer is rejected with `PLT_VALIDATION_FAILED`; no floating-point operation touches money (commission uses platform `percentBps`).
- BR-9: Entries on `COOK_PAYABLE` carry `cookId`; on `CUSTOMER_ADVANCE`, `CUSTOMER_CREDITS`, `DEPOSITS_HELD` carry `customerId`; on `RIDER_RECEIVABLE` carry `riderId`; on `PAYOUT_IN_TRANSIT` carry `payoutId`; on `RZP_CLEARING` entries from captures carry `paymentOrderId`.
- BR-10: Every journal type listed in 4.2 is the only way money moves; there is no endpoint that writes entries directly (adjustment types map to 4.2).

Credits
- BR-11: Each credit-issuing posting creates one `credit_lot` (`crl_`) with `amountPaise = remainingPaise`, `reservedPaise = 0`, `source`, `issuedAt`, optional `expiresAt` (BR-17), and publishes `billing.credit.issued`.
- BR-12: Credits are consumed first-in-first-out by `issuedAt`, then lot id.
- BR-13: `createPaymentOrder` with `applyCredits = true` and purpose `subscription` reserves `creditAppliedPaise` across lots (increasing `reservedPaise`); reserved credit is invisible to other orders. On capture, for each reserved lot `remainingPaise -= reserved`, `reservedPaise = 0`, and journal PR-01 posts Dr `CUSTOMER_CREDITS` Cr `CUSTOMER_ADVANCE` for the credit part. Credit is consumed only on capture.
- BR-14: When an order expires, is cancelled by a newer order, or creation fails, its reservations are released (no ledger entry).
- BR-15: Credits apply only to `purpose = 'subscription'`. For `box_deposit` `creditAppliedPaise = 0`.
- BR-16: `getCreditBalance.balancePaise` = sum over lots with (`expiresAt` null or in the future) of `remainingPaise - reservedPaise`.
- BR-17: With `billing.creditExpiryDays = N` set, a new lot gets `expiresAt` = 23:59:59.999 IST on (issue date + N days); lots issued earlier keep the value they had. Job `billing.credit_expiry` (00:10 IST) expires lots whose `expiresAt` has passed and `reservedPaise = 0`: posts PR-08 (Dr `CUSTOMER_CREDITS`, Cr `EXPIRED_CREDIT_INCOME`) for `remainingPaise`, publishes `billing.credit.expired`. While unset (default) no lot ever expires (OQ-05).
- BR-18: A credit lot can be reversed (outcome reversal, `credit_reduce`) only for its unreserved remaining amount; `reverseMealOutcome` requires `remainingPaise = amountPaise` and `reservedPaise = 0`, otherwise `BIL_CREDIT_ALREADY_APPLIED`.

Payment orders
- BR-19: `grossAmountPaise` must be an integer from 100 (one rupee, Razorpay minimum) to `billing.maxPaymentPaise` (Proposed default 5,000,000, to confirm), else `BIL_AMOUNT_INVALID`.
- BR-20: Amount split: `creditAppliedPaise = min(availableCredit, gross)` if `applyCredits`, else 0; `amountDuePaise = gross - creditAppliedPaise`; if `0 < amountDuePaise < 100`, then `creditAppliedPaise -= (100 - amountDuePaise)` so `amountDuePaise = 100`. Examples: gross 220000, available 11000 -> due 209000, applied 11000; gross 11000, available 11000 -> due 0 (captured immediately); gross 11050, available 11000 -> due 100, applied 10950; gross 11000, available 10950 -> due 100, applied 10900.
- BR-21: One open order per (customerId, purpose, referenceId): identical request returns the same `paymentOrderId`, `razorpayOrderId` and `expiresAt`; a changed `grossAmountPaise` or `applyCredits` cancels the old order (state `cancelled`, reservations released, event `billing.payment.failed {terminal:true, reason:'cancelled'}`) and creates a new one.
- BR-22: If the reference already has a `captured` order: `BIL_ALREADY_PAID` (409).
- BR-23: `expiresAt = createdAt + billing.paymentOrderTtlMinutes` (Proposed default 30, to confirm). Sweep every 60 s: state `created` and `expiresAt <= now` becomes `expired`, reservations released, event `billing.payment.failed {terminal:true, reason:'expired'}`. Razorpay orders are not cancelled at Razorpay (no cancel API; to verify); a later capture follows BR-38.
- BR-24: Razorpay order creation: `POST /v1/orders` with `amount = amountDuePaise`, `currency = 'INR'`, `receipt = paymentOrderId`, `notes = { paymentOrderId, purpose, referenceId }`, timeout `billing.provider.timeoutMs` (8,000). Transaction 1 inserts the order (`creating`) and reserves credits and commits before the call; transaction 2 stores `razorpayOrderId`, state `created`. No DB transaction is open during the call. Timeout or 5xx: state `failed_creation`, reservations released, `BIL_PROVIDER_UNAVAILABLE`.
- BR-25: Sweep adopts orders stuck in `creating` for more than 2 minutes: look up Razorpay orders by `receipt`; found -> store ids, `created`; not found -> `failed_creation`, release.
- BR-26: Capture processing (webhook `payment.captured`, `order.paid`, or confirm), one UoW, idempotent per `razorpayPaymentId`: find the order by `razorpayOrderId`; require `currency = INR`, `status = captured`, `amount = amountDuePaise`, order state `created`; then insert `payment_attempt` (status captured, method), post PR-01 (or PR-02 for `box_deposit`), consume reservations, set `captured`, publish `billing.payment.captured` (`amountPaise = gross`). A second event for the same `razorpayPaymentId` changes nothing.
- BR-27: `payment_attempt` stores only provider id, order id, amount, status, method (`upi|card|netbanking|wallet|other`), provider error code and reason, timestamps, fee and tax from the settlement. It never stores VPA, card number, card last four, email or phone.
- BR-28: An order whose `amountDuePaise = 0` is created already `captured`: journal PR-01 (credit part only) and `billing.payment.captured {cashPaise: 0}` post in the creating UoW; no Razorpay call.
- BR-29: Confirm signature: `hex(HMAC_SHA256(razorpayOrderId + "|" + razorpayPaymentId, razorpay key secret))` equals `razorpaySignature` (constant-time compare), and `razorpayOrderId` equals the stored order id, else `BIL_PAYMENT_SIGNATURE_INVALID`. Confirm never posts on the client's word: it fetches the payment from Razorpay and applies BR-26.

Webhook and refunds
- BR-30: The webhook computes `HMAC_SHA256(rawBody, billing/razorpay/webhook-secret)` and compares it with `X-Razorpay-Signature` in constant time. Missing or different: 401 `BIL_WEBHOOK_SIGNATURE_INVALID`, nothing stored, metric incremented, WARN log without the body. The body is never parsed before the check.
- BR-31: `X-Razorpay-Event-Id` is unique in `webhook_event`. A repeat returns 200 `{status:'duplicate'}` and posts nothing, including under two concurrent deliveries (second waits on the unique index).
- BR-32: Stored webhook payload is a whitelist copy (ids, status, amount, currency, method, error code and reason, timestamps, fee, tax, notes keys `paymentOrderId`, `purpose`, `referenceId`). Fields `contact`, `email`, `vpa`, `card`, `bank_account`, `upi` are dropped before storage and never logged. Payload purged after 90 days.
- BR-33: Processing and `webhook_event` insert are one UoW; any failure returns 500 and leaves nothing committed (Razorpay retries).
- BR-34: Unknown event types are stored and answered 200 `ignored`.
- BR-35: Refund states: `requested` -> `submitted` -> `processed` | `failed`. At request: journal PR-04 (source account to `REFUNDS_PAYABLE`) and job `billing.refund_submit`. On `refund.processed`: PR-05 (Dr `REFUNDS_PAYABLE`, Cr `RZP_CLEARING`), event `billing.refund.processed`. On `refund.failed`: state `failed`, exception `refund_failed` (critical); money stays in `REFUNDS_PAYABLE`; ops decides (adjustment).
- BR-36: Total refunds of a payment never exceed `captured - refunded`; else `BIL_REFUND_EXCEEDS_PAYMENT`.
- BR-37: Refund submission is idempotent: before `POST /v1/payments/{id}/refund` the worker lists the payment's refunds and looks for `notes.refundId = <refundId>`; if present it adopts it. Retries follow platform JobQueue backoff.
- BR-38: A captured payment that cannot be applied (order `expired`, `cancelled`, `failed_creation`, already `captured` by another payment, amount differs from `amountDuePaise`, unknown order) is recorded as `payment_attempt`, posted with PR-03 (Dr `RZP_CLEARING`, Cr `UNALLOCATED_RECEIPTS`), an exception (`late_capture`, `duplicate_capture`, `amount_mismatch`, `unknown_payment`; critical) is opened, and with `billing.lateCaptureAutoRefund = true` (Proposed default, to confirm) a refund of the full amount is requested (PR-04 from `UNALLOCATED_RECEIPTS`).

Meal outcomes and commission
- BR-39: Inputs validated as in 2.3; `outcome` and `mealPricePaise` must be consistent with a priced meal (>= 1). `cookId` and `customerId` are opaque non-empty strings of at most 40 characters.
- BR-40: Dedupe key = (`subscriptionId`, `date`, `mealId` or empty string). Same key and same outcome and same price: return stored result, `replayed: true`, no posting. Same key and different outcome or price: `BIL_OUTCOME_CONFLICT`. Same `idempotencyKey` with a different payload: `PLT_IDEMPOTENCY_KEY_REUSED`. A reversed outcome no longer blocks a new one.
- BR-41: `delivered` (paid subscription): `c = commission(m)`, `e = m - c`; post Dr `CUSTOMER_ADVANCE` / Cr `COOK_PAYABLE` for `e` (cookId) and Dr `CUSTOMER_ADVANCE` / Cr `COMMISSION_REVENUE` for `c` (skipped when `c = 0`). Example m = 11000, 1000 bps: c = 1100, e = 9900. The customer is charged exactly `m` (the cook's price, REQ-058).
- BR-42: `commission(m) = percentBps(m, billing.commissionBps, billing.commissionRounding)`, per meal, `billing.commissionRounding` default `half_up` (Proposed default, to confirm). Always `0 <= c <= m` (bps limited to 0..10000). Examples at 250 bps: m = 1020 -> c = 26 (25.5, `half_up`), 25 (`floor`), 26 (`ceil`); m = 1005 -> c = 25 (25.125, `half_up`); m = 10150 -> 254 (253.75, `half_up`). The rate and mode used are stored on the outcome row; later config changes never alter stored outcomes.
- BR-43: `skipped_on_time` and `paused`: post Dr `CUSTOMER_ADVANCE` / Cr `CUSTOMER_CREDITS` for `m`, issue a lot (`source` = the outcome), no cook earning, no commission (REQ-008). One call per skipped or paused day.
- BR-44: `not_delivered` (including a day with no substitute): same posting as BR-43 with `source = 'not_delivered'` (REQ-009); the cook earns nothing.
- BR-45: `skipped_late` (REQ-046): no credit is issued; the customer's advance is consumed. Cook and platform effect follow `billing.policy.lateSkipCookPayout` (BR-46, BR-47).
- BR-46: `billing.policy.lateSkipCookPayout = 'cook_paid'` (Proposed default, to confirm with Rahul and Shatakshi, OQ-04 and OQ-34): the late-skipped meal is booked like BR-41 (cook earns `m - c`, commission `c`). `'platform_retains'`: post Dr `CUSTOMER_ADVANCE` / Cr `LATE_SKIP_REVENUE` for `m`; cook earns nothing.
- BR-47: `billing.policy.lateSkipCommission` (boolean, Proposed default `true`, to confirm): with `cook_paid` and `false`, `c = 0` and the cook earns the full `m`.
- BR-48: Substituted meal (`substitutedFromCookId` present) with `billing.policy.substitutePayoutBasis = 'subscribed_price'` (Proposed default, to confirm, OQ-06 and OQ-34): booked exactly as BR-41 with `cookId` = the substitute cook and `m` = the price the customer pays; the substitute dish's own price is ignored. The original cook earns nothing (no outcome is recorded for them).
- BR-49: With `'lower_of_prices'`: base `b = min(m, cookPricePaise)`; `c = commission(b)`, `e = b - c`; post `CUSTOMER_ADVANCE` to `COOK_PAYABLE` `e`, to `COMMISSION_REVENUE` `c`, and when `m > b` to `SUBSTITUTION_DIFFERENCE_INCOME` `m - b`. Example m = 12000, cookPrice 9000, 1000 bps: b = 9000, c = 900, e = 8100, income 3000; advance debited 12000.
- BR-50: With `lower_of_prices`, missing `cookPricePaise` on a substituted meal returns `BIL_COOK_PRICE_REQUIRED` and posts nothing. Other policy values ignore `cookPricePaise`.
- BR-51: Trial meals (`isTrial = true`, REQ-013, free; funding is OQ-100): `delivered` with `billing.policy.trialMealFunding = 'platform'` (Proposed default, to confirm): post Dr `TRIAL_MEAL_EXPENSE` / Cr `COOK_PAYABLE` for `e = m - commission(m)`; no commission entry, no customer advance. With `'none'` nothing is posted and the cook is not paid. All other trial outcomes post nothing (`journalId = null`) but the outcome row is stored.
- BR-52: The outcome row stores `commissionBps`, `commissionRounding` and the three policy values in force; a change of any `billing.policy.*` key applies only to outcomes recorded after it (audited by platform with reason).
- BR-53: If `billing.commissionBps` is unset the application does not start in `staging` and `production` (`requiredIn`); in `local` and `test` the call fails with `BIL_CONFIG_MISSING` and posts nothing.
- BR-54: `CUSTOMER_ADVANCE` may go negative for a subscription (an outcome for a meal whose month was not paid in full). The posting is never blocked (the meal happened); an exception `negative_advance` (warning) is opened once per subscription and listed in the report.
- BR-55: `reverseMealOutcome` posts the mirror journal (BR-5), sets `reversed_at`, reverses the credit lot per BR-18, publishes `billing.credit.reversed` when applicable, and allows a new `recordMealOutcome` for the meal.
- BR-56: A recorded outcome publishes `billing.meal_outcome.recorded` (always, including trial rows) and `billing.credit.issued` (when a lot is created), in the same UoW as the journal.

Payouts
- BR-57: Job `billing.payout_run` fires daily at `billing.payoutRunTime` (Proposed default 16:00 IST, to confirm) and runs only if `toBusinessDate(now)` has ISO weekday `billing.payoutWeekday`; otherwise it logs INFO `payout.not_run_day` and ends. With the key unset the application does not start in production. Run date = IST business date of `scheduledFor`. Cutoff `T` = 00:00 IST at the start of the run date.
- BR-58: Per cook, payout amount `P` = sum of `COOK_PAYABLE` credits minus debits over entries with `postedAt < T`, plus all entries of journal types `payout_reversal` regardless of time. A payout is created when `P >= billing.payoutMinimumPaise` (Proposed default 10,000 paise, to confirm) and the cook has an active bank account. Otherwise the cook is listed in the run with `skipReason` = `below_minimum`, `negative_or_zero_balance` or `no_bank_account` and the balance carries forward unchanged.
- BR-59: Creating a payout is one UoW: journal PR-11a (Dr `COOK_PAYABLE`, Cr `PAYOUT_IN_TRANSIT`, `P`), `payout` row (`pyo_`, state `queued`, `amountPaise = P`, `cutoffAt = T`, bank account reference), audit, event `billing.payout.created`, enqueue `billing.payout_submit`. Payable cannot be paid twice because the transfer leaves `COOK_PAYABLE` in the same transaction.
- BR-60: Runs take `advisoryLock('billing.payout_run')`; two concurrent runs (scheduled plus manual) serialise and the second finds nothing left to pay.
- BR-61: `billing.payout_submit` calls RazorpayX `POST /v1/payouts` outside any transaction with `account_number` = secret `billing/razorpayx/account-number`, `fund_account_id`, `amount`, `currency INR`, `mode = billing.payoutMode` (Proposed default `IMPS`, to confirm), `purpose = payout`, `reference_id = payoutId`, `narration` `Dabba payout <runDate>` (max 30 chars), and header `X-Payout-Idempotency: <payoutId>:<attempt>` (to verify). Success: state `submitted`, `razorpayPayoutId` stored. Timeout or 5xx: retried up to `billing.payout.maxSubmitAttempts` (3) with the same idempotency header; after that state `failed` (BR-64).
- BR-62: Payout states: `queued` -> `submitted` -> `paid` | `failed`; `paid` -> `reversed`. Razorpay statuses `queued`, `pending`, `processing` map to `submitted`; `processed` to `paid`; `failed`, `rejected`, `cancelled` to `failed`; `reversed` to `failed` when not yet `paid`, else `reversed`.
- BR-63: `payout.processed`: PR-11b (Dr `PAYOUT_IN_TRANSIT`, Cr `BANK`, amount), state `paid`, `paidAt`, `utr` stored, event `billing.payout.paid`.
- BR-64: `failed` (or `reversed` after paid): PR-11c (Dr `PAYOUT_IN_TRANSIT`, Cr `COOK_PAYABLE`) when not yet paid, or PR-11d (Dr `BANK`, Cr `COOK_PAYABLE`) when it had been paid; state `failed`/`reversed`, `failureReason` (`insufficient_balance`, `invalid_account`, `bank_rejected`, `timeout`, `other`), exception `payout_failed` (critical), event `billing.payout.failed`. The amount is again part of the cook's balance and is included in the next run (carry-forward) or by manual retry.
- BR-65: A payout stuck in `submitted` for more than 24 hours opens exception `payout_stuck` (warning) and is checked by `billing.razorpay_sync`.
- BR-66: `POST .../payouts/{id}/retry` is allowed only when the payout is `failed` or `reversed` and no newer payout exists for the cook; it applies BR-58 to the current balance without the weekday rule and creates a new payout with `retryOfPayoutId`.
- BR-67: A cook with a negative balance (compensation recovery above earnings, R2) receives no payout; the negative balance nets against later earnings.
- BR-68: Cook earnings lines are the cook's `COOK_PAYABLE` entries: `kind` = `meal_earning` | `late_skip_earning` | `trial_meal_earning` | `compensation_recovery` | `adjustment` | `payout_transfer` | `payout_reversal`, each with `grossPricePaise`, `commissionPaise`, `netPaise` where applicable; `summary.payableBalancePaise` = current `COOK_PAYABLE` balance of the cook; the cook sees the net amount and the commission per meal (risk in requirements section 9).
- BR-69: `PUT bank-account`: validate formats, create RazorpayX contact (`type = vendor`, name = holder name) and fund account (`account_type = bank_account`) outside a transaction, then store `razorpayContactId`, `razorpayFundAccountId`, `holderName`, `ifsc`, `accountLast4`, `bankName`, status `active`; previous active row becomes `replaced`. The account number is held in memory for the duration of the call only: not stored, not logged, not in audit, not in error messages (tests assert this).
- BR-70: Payout creation and submission happen only for the active fund account at creation time; a bank-account change after creation does not redirect an existing payout.

Box deposits
- BR-71: `requestBoxDeposit` with `billing.boxDepositPaise` unset returns `BIL_DEPOSIT_NOT_CONFIGURED` (422) and creates nothing; production start requires the key (`requiredIn`).
- BR-72: One live deposit per (customerId, boxId); repeat calls return the same `depositId`.
- BR-73: Capture of a `box_deposit` order posts PR-02 (Dr `RZP_CLEARING`, Cr `DEPOSITS_HELD`), sets state `held`, publishes `billing.payment.captured` and `billing.deposit.charged`.
- BR-74: `releaseBoxDeposit('returned')` for `held` posts PR-09a (refund mode) or PR-09b (credit mode, lot `source = 'deposit_refund'`), amount = deposit amount.
- BR-75: `releaseBoxDeposit('lost')` for `held` posts PR-09c (Dr `DEPOSITS_HELD`, Cr `FORFEITED_DEPOSIT_INCOME`), state `forfeited`.
- BR-76: Releasing an unpaid (`requested`) deposit cancels its open order, sets `cancelled`, posts nothing. A payment arriving later for that order follows BR-38.
- BR-77: A repeated release with the same reason returns the current result without posting; with a different reason after the first release: `BIL_DEPOSIT_STATE_INVALID`.

Compensation (Release 2, flag `flag.release2.compensation`)
- BR-78: With the flag off, `recordCompensation` throws `PLT_FEATURE_DISABLED` and writes nothing.
- BR-79: Compensation credit `X = percentBps(m, compensation.mealCreditPercent * 100, 'half_up')`, capped by `compensation.maxPerMealPaise` when set (OQ-08 and OQ-106); `m` is the price stored on the meal's outcome. Default percent 100: a full meal credit (REQ-017 to REQ-019).
- BR-80: For `late` and `wrong`: requires a `delivered` outcome; posts Dr `COMPENSATION_EXPENSE` / Cr `CUSTOMER_CREDITS` for `X` and issues a lot (`source = 'compensation'`); the cook's earnings from the delivered meal stay.
- BR-81: For `not_delivered`: requires a `not_delivered` outcome whose credit (BR-44) is already the full meal credit; no second credit is issued (`creditIssuedPaise = 0`, `allocation = 'none'`); the fault party is recorded only (no cost arises: the customer was not charged and the cook earned nothing). Open as OQ-106.
- BR-82: Allocation `faultParty = 'cook'`: also post Dr `COOK_PAYABLE` / Cr `COMPENSATION_EXPENSE` for `X` (recovery from the cook's payable, may leave it negative); net platform cost 0 (REQ-021).
- BR-83: `faultParty = 'rider'`: also post Dr `RIDER_RECEIVABLE` / Cr `COMPENSATION_EXPENSE` for `X` with `riderId = faultPartyId`; only a receivable is recorded; how it is collected is OQ-08 (settled or written off through adjustments). Missing `faultPartyId`: `BIL_FAULT_PARTY_ID_REQUIRED`.
- BR-84: `faultParty = 'platform'`: nothing else posted; `COMPENSATION_EXPENSE` keeps `X` as platform-borne cost.
- BR-85: One compensation per meal (unique key as BR-40). Same kind and party repeated: replay. Another kind or party: `BIL_COMPENSATION_EXISTS`.
- BR-86: Compensation `evidence` is stored as given (max 8 KB) and never used by billing to recompute or override the fault party (delivery decides, REQ-020); billing trusts `faultParty`.

Reconciliation
- BR-87: Job `billing.reconciliation_month_end` runs at 06:00 IST on the 1st of each month and generates version n+1 for the previous month; `POST .../generate` does the same on demand. Month period `[atLocalTime(first,'00:00'), atLocalTime(firstOfNext,'00:00'))` by `postedAt` (IST); `asOfLedgerSeq` = highest `seq` at generation; entries posted after that belong to later versions only when the period still covers them.
- BR-88: Funds identity (month flow IDF-M and closing IDF-C): with `MoneyIn` = sum of captured payment amounts per `payment_attempt` plus cash received from riders (adjustment type `rider_receivable_settle`), both recorded outside the ledger postings, `Refunds` = net credits to `RZP_CLEARING` by journal type `refund_processed`, `PayoutsPaid` = net credits to `BANK` by journal types `payout_paid` and `payout_reversal`, `Income` = net credits of accounts 4010 to 4050, `Costs` = net debits of 5010, 5020, 5040 (platform-borne compensation, trial meals, adjustments; payment fees 5030 are excluded because they cancel against cash, see 4.3), `Held` = closing balances of 2010, 2020, 2030, 2040, 2050, 2060, 2070, `RiderRec` = closing balance of 1030. Identity: `MoneyIn = Refunds + PayoutsPaid + Income - Costs + Held - RiderRec`. IDF-C uses cumulative values since go-live; IDF-M uses month movements with `Held` and `RiderRec` as changes (closing minus opening). Difference must be 0 (tolerance 0 paise).
- BR-89: Mapping to the finance wording "money in = credits + compensation + commission + payouts + balances held": `credits` = line `2020`, `compensation` = `-Costs` shown with its gross credits and recoveries as memo lines, `commission` = `Income`, `payouts` = `PayoutsPaid` plus `2050`, `balances held` = the other `Held` lines; `Refunds` and `RiderRec` are extra lines needed for exactness.
- BR-90: Integrity checks CK-01 to CK-10 (4.5) run in every report; each has `expectedPaise`, `actualPaise`, `differencePaise = actual - expected`, status `ok|difference|info`, and up to 200 offending items. `unexplainedPaise` = sum of absolute differences of the checks marked `counts` (CK-01 to CK-09 and IDF-M, IDF-C). Report `status = 'balanced'` iff `unexplainedPaise = 0`, else `'unexplained_difference'`.
- BR-91: Razorpay comparison: daily `billing.razorpay_sync` lists Razorpay payments, refunds and settlements for the previous IST day and (a) opens `rzp_payment_unknown` (captured at Razorpay, unknown here; then adopts it through BR-26 or BR-38), (b) opens `rzp_payment_missing` (ours captured, not at Razorpay), (c) flags amount and status differences, (d) imports each settlement once as journal PR-06 (net to `BANK`, fee plus tax to `PAYMENT_FEE_EXPENSE`, gross out of `RZP_CLEARING`) when the sum of its items equals its gross, otherwise exception `settlement_item_unclassified`.
- BR-92: A payment captured but not settled within `billing.settlementExpectedDays` (Proposed default 3, to confirm) days raises `settlement_overdue` (warning); unsettled payments inside the window are listed as a timing item and are not differences.
- BR-93: A non-zero `unexplainedPaise` opens exception `unexplained_difference` (critical), publishes `billing.reconciliation.generated` with that status, sets gauge `dabba_billing_reconciliation_unexplained_paise`, and the file lists it first. Unexplained money is never booked to a suspense account or hidden by rounding.
- BR-94: A stored report is immutable (BR-3); regeneration creates a new version; `GET` without version returns the latest; each file download is built from the stored JSON and is byte-identical for the same version.
- BR-95: CSV (4.6): UTF-8 with BOM, LF line endings, header row, RFC 4180 quoting, columns `section,row,key,label,debit_paise,credit_paise,amount_paise,amount_inr,status,reference`; `amount_inr` is a 2-decimal string derived exactly from paise (for example `1234.50`). XLSX (when `billing.reportXlsxEnabled`) has one sheet per section with the same values.
- BR-96: A month in progress is `provisional: true`; the month-end job never generates for a month that has not ended.
- BR-97: The first report must have zero opening balances on every account; a non-zero opening balance with no prior report is `info` check CK-10 (cutover, OQ-105).
- BR-98: Report generation for a month with 400,000 entries completes within the target in section 6 and uses read-only transactions at `repeatable_read` so all figures share one snapshot.
- BR-99: Every report generation, regeneration and file download of a report is audited (`billing.reconciliation.generated`, `billing.reconciliation.downloaded`).

Adjustments, exceptions, access, privacy
- BR-100: Every adjustment requires `reason` (5 to 500 chars), an `Idempotency-Key`, role `ops`, posts one journal of the types in 4.2 PR-12, an audit row with `reason`, and publishes the event of the effect (for example `billing.credit.issued`).
- BR-101: `credit_reduce`, `credit_refund`, `rider_receivable_*` and `cook_payable_adjust` reject amounts above what exists or zero (`BIL_ADJUSTMENT_INVALID`, `BIL_INSUFFICIENT_CREDIT`).
- BR-102: `reverse_journal` is allowed for journal types `meal_outcome`, `compensation`, `adjustment` only; payments, refunds, settlements, payout journals, deposits and reversals use their own workflows (`BIL_JOURNAL_NOT_REVERSIBLE`).
- BR-103: Exceptions are never deleted; `resolve` records note, actor and time. Open `critical` exceptions older than 24 hours trigger the alarm of section 6.
- BR-104: Customers read only their own credits, payments and deposits; cooks only their own earnings, payouts and masked bank account; other users' ids return 404 (platform convention).
- BR-105: No log line, audit row, event, exception or error body contains a bank account number, UPI id, card data, phone, email or address (platform BR-51 test extended with billing fixtures).
- BR-106: Registered with the PII registry: `cook_bank_account.holder_name`, `ifsc`, `account_last4`, `bank_name` (class `financial_ref`); `erase(userId)` anonymises these (holder name `[erased]`, last four `0000`) and reports ledger, payout and report rows under `retained` (legal retention, OQ-41 platform).
- BR-107: Ledger-related retention is 8 years (Proposed, to confirm, OQ-41 platform); nothing in `ledger_entry`, `journal`, `payout`, `refund`, `reconciliation_report` is deleted by any sweep.
- BR-108: A call to Razorpay or RazorpayX never runs inside a database transaction; `billing.provider.timeoutMs` 8,000 ms; secrets only from `SecretsProvider`.

## 4. Data contracts

### 4.1 Chart of accounts (table `billing.account`, seeded by migration; codes never reused)
| Code | Key | Name | Type | Normal side | Required dimension | Used for |
|------|-----|------|------|-------------|--------------------|----------|
| 1010 | `RZP_CLEARING` | Razorpay clearing | Asset | Debit | paymentOrderId on captures | Cash captured by Razorpay not yet settled; reduced by refunds and settlements |
| 1020 | `BANK` | Bank (settlements in, payouts out) | Asset | Debit | none | Settled money less payouts paid; may be negative until the payout account is funded |
| 1030 | `RIDER_RECEIVABLE` | Receivable from riders | Asset | Debit | riderId | Compensation recoverable from riders (R2, OQ-08) |
| 2010 | `CUSTOMER_ADVANCE` | Customer prepaid (unconsumed) | Liability | Credit | customerId, subscriptionId | Prepaid subscription money until a meal is consumed or credited |
| 2020 | `CUSTOMER_CREDITS` | Customer credits | Liability | Credit | customerId | Skip, pause, undelivered, compensation, manual credits (control account of `credit_lot`) |
| 2030 | `COOK_PAYABLE` | Cook payable | Liability | Credit | cookId | Cook earnings net of commission and recoveries, until paid out |
| 2040 | `DEPOSITS_HELD` | Box deposits held | Liability | Credit | customerId, depositId | Refundable steel-box deposits |
| 2050 | `PAYOUT_IN_TRANSIT` | Payouts in transit | Liability | Credit | payoutId | Payouts created, not yet confirmed paid |
| 2060 | `REFUNDS_PAYABLE` | Refunds in flight | Liability | Credit | refundId | Refunds requested, not yet processed |
| 2070 | `UNALLOCATED_RECEIPTS` | Unallocated receipts | Liability | Credit | paymentOrderId | Captured money that could not be applied (late, duplicate, wrong amount) |
| 4010 | `COMMISSION_REVENUE` | Commission | Revenue | Credit | cookId optional | REQ-045 |
| 4020 | `LATE_SKIP_REVENUE` | Late-skip charge retained | Revenue | Credit | none | Only when `lateSkipCookPayout = platform_retains` |
| 4030 | `SUBSTITUTION_DIFFERENCE_INCOME` | Substitution price difference | Revenue | Credit | none | Only with `lower_of_prices` |
| 4040 | `FORFEITED_DEPOSIT_INCOME` | Forfeited deposits | Revenue | Credit | none | Lost boxes |
| 4050 | `EXPIRED_CREDIT_INCOME` | Expired credits | Revenue | Credit | none | Only when `creditExpiryDays` is set |
| 5010 | `COMPENSATION_EXPENSE` | Compensation cost | Expense | Debit | none | R2: debit when credit issued, credit when recovered from cook or rider; balance = platform-borne |
| 5020 | `TRIAL_MEAL_EXPENSE` | Free-trial meal cost | Expense | Debit | none | Only with `trialMealFunding = platform` |
| 5030 | `PAYMENT_FEE_EXPENSE` | Razorpay fees and tax | Expense | Debit | none | Settlement fee plus tax (OQ-101) |
| 5040 | `ADJUSTMENT_EXPENSE` | Manual adjustments | Expense | Debit | none | Counter-account of manual adjustments |

### 4.2 Posting rules (the complete list of journal types; entry = Dr account / Cr account / amount)
`c` = commission, `e` = `m - c`, `m` = meal price, `X` = compensation amount.
| Rule | Journal type | Entries |
|------|--------------|---------|
| PR-01 | `payment_capture` (subscription) | (1) Dr 1010 / Cr 2010, cash part, skipped if 0; (2) Dr 2020 / Cr 2010, credit part, skipped if 0 |
| PR-02 | `payment_capture` (box_deposit) | Dr 1010 / Cr 2040, deposit amount |
| PR-03 | `unallocated_receipt` | Dr 1010 / Cr 2070, captured amount |
| PR-04 | `refund_request` | Dr (2070 for unallocated receipts and late captures; 2040 via PR-09a; 2020 for `credit_refund`) / Cr 2060, refund amount |
| PR-05 | `refund_processed` | Dr 2060 / Cr 1010, refund amount |
| PR-06 | `settlement` | (1) Dr 1020 / Cr 1010, net settled; (2) Dr 5030 / Cr 1010, fee plus tax, skipped if 0 |
| PR-07 | `meal_outcome` | By outcome: `delivered` BR-41: Dr 2010 / Cr 2030 `e`; Dr 2010 / Cr 4010 `c`. `skipped_on_time`, `paused`, `not_delivered`: Dr 2010 / Cr 2020 `m`. `skipped_late`: `cook_paid` as delivered; `platform_retains` Dr 2010 / Cr 4020 `m`. Substituted with `lower_of_prices`: Dr 2010 / Cr 2030 `e`, Dr 2010 / Cr 4010 `c`, Dr 2010 / Cr 4030 `m - b`. Trial `delivered`: Dr 5020 / Cr 2030 `e` |
| PR-08 | `credit_expiry` | Dr 2020 / Cr 4050, remaining credit |
| PR-09a | `deposit_release` (returned, refund mode) | Dr 2040 / Cr 2060, then refund per PR-05 |
| PR-09b | `deposit_release` (returned, credit mode) | Dr 2040 / Cr 2020 |
| PR-09c | `deposit_release` (lost) | Dr 2040 / Cr 4040 |
| PR-10 | `compensation` (R2) | Dr 5010 / Cr 2020 `X`; plus by fault party: cook Dr 2030 / Cr 5010 `X`; rider Dr 1030 / Cr 5010 `X`; platform none |
| PR-11a | `payout_transfer` | Dr 2030 / Cr 2050 |
| PR-11b | `payout_paid` | Dr 2050 / Cr 1020 |
| PR-11c | `payout_reversal` (not yet paid) | Dr 2050 / Cr 2030 |
| PR-11d | `payout_reversal` (after paid) | Dr 1020 / Cr 2030 |
| PR-12 | `adjustment` | `credit_grant`: Dr 5040 / Cr 2020. `credit_reduce`: Dr 2020 / Cr 5040. `credit_refund`: Dr 2020 / Cr 2060 (then PR-05). `refund_unallocated`: Dr 2070 / Cr 2060 (then PR-05). `cook_payable_adjust` positive: Dr 5040 / Cr 2030; negative: Dr 2030 / Cr 5040. `rider_receivable_settle`: Dr 1020 / Cr 1030. `rider_receivable_write_off`: Dr 5010 / Cr 1030 |
| PR-13 | `reversal` | Mirror of every entry of the reversed journal (accounts swapped) |

Worked month (illustrative 1000 bps; one subscription of 20 meals at 11,000 paise = 220,000, no credits applied): captured 220,000 (PR-01: Dr 1010 / Cr 2010 220,000). 17 delivered: advance debited 187,000, commission 18,700, cook payable 168,300. 1 `skipped_on_time` and 1 `not_delivered`: credits 22,000. 1 `skipped_late` (`cook_paid`): commission 1,100, cook payable +9,900. Advance = 220,000 - 187,000 - 22,000 - 11,000 = 0. Cook payable 178,200, commission 19,800, credits 22,000. After the weekly payout paid 178,200: identity `220,000 = 0 + 178,200 + 19,800 - 0 + 22,000 - 0` holds. If one of the 17 deliveries is compensated late (R2) at 100% with cook at fault: credits 33,000, cook payable 167,200, compensation cost net 0; identity `220,000 = 167,200 + 19,800 + 33,000`. With platform at fault: cook payable 178,200, `Costs` 11,000: `220,000 = 178,200 + 19,800 - 11,000 + 33,000`.

### 4.3 Why payment fees drop out of the identity
Cash held (accounts 1010 + 1020) = `MoneyIn - Refunds - Fees - PayoutsPaid` (cash received from riders counts as money in), and assets = liabilities + revenue - expenses gives `1010 + 1020 + RiderRec = Held + Income - Costs - Fees`. Eliminating cash yields `MoneyIn = Refunds + PayoutsPaid + Income - Costs + Held - RiderRec`; `Fees` cancels. Fees are checked separately against Razorpay settlements (CK-08) and cash against the independent tables (CK-06).

### 4.4 Tables (schema `billing`; `*_paise` are `bigint`; timestamps `timestamptz`; all ids text)
- `journal`: **journal_id**, journal_type, cause_event_id (not null), source_ref (not null), reverses_journal_id (unique, null), total_paise (>0), posted_at, actor jsonb, reason null, audit_id.
- `ledger_entry`: **seq** bigserial, entry_id unique, journal_id (fk), posted_at, effective_date date, debit_account smallint, credit_account smallint, amount_paise (>0), customer_id, cook_id, rider_id, subscription_id, meal_date date, payment_order_id, payout_id, deposit_id, refund_id (all nullable except as required by BR-9), memo (max 200). Indexes: (journal_id), (credit_account, cook_id, seq), (debit_account, cook_id, seq), (customer_id, seq), (posted_at), (subscription_id, meal_date).
- `payment_order`: **payment_order_id**, customer_id, purpose, reference_id, gross_amount_paise, credit_applied_paise, amount_due_paise, cash_paise, razorpay_order_id (unique, null), state (`creating|created|captured|expired|cancelled|failed_creation`), idempotency_key null, expires_at, created_at, captured_at, captured_payment_id null, version int.
- `payment_attempt`: **razorpay_payment_id**, payment_order_id null, razorpay_order_id, status (`captured|failed|refunded|partially_refunded`), amount_paise, method, error_code, error_reason, fee_paise, tax_paise, created_at, captured_at, settlement_id null.
- `refund`: **refund_id**, razorpay_payment_id, razorpay_refund_id (unique, null), amount_paise, reason, source (`unallocated|deposit|credit`), state, payment_order_id null, deposit_id null, created_at, processed_at.
- `credit_lot`: **credit_lot_id**, customer_id, amount_paise, remaining_paise, reserved_paise, source, issued_at, expires_at null, status (`open|exhausted|reversed|expired`), journal_id, outcome_id null, reserved_by_payment_order_id null. Constraints: `remaining_paise >= 0`, `reserved_paise <= remaining_paise`.
- `meal_outcome`: **outcome_id**, subscription_id, customer_id, cook_id, meal_date, meal_key (mealId or ''), outcome, meal_price_paise, cook_price_paise null, substituted_from_cook_id null, is_trial, commission_bps, commission_rounding, policy jsonb {lateSkipCookPayout, lateSkipCommission, substitutePayoutBasis, trialMealFunding}, cook_earning_paise, commission_paise, credit_issued_paise, retained_paise, journal_id null, idempotency_key (unique), request_hash, reversed_at null, reversal_journal_id null, created_at. Unique (subscription_id, meal_date, meal_key) where reversed_at is null.
- `box_deposit`: **deposit_id**, customer_id, box_id, amount_paise, state (`requested|held|release_pending|released|forfeited|cancelled`), payment_order_id null, journal_id null, created_at, released_at null, release_reason null.
- `compensation`: **compensation_id**, subscription_id, meal_date, meal_key, kind, fault_party, fault_party_id null, amount_paise, allocation, evidence jsonb (max 8 KB), journal_id null, credit_lot_id null.
- `cook_bank_account`: **bank_account_id** (`bnk_`), cook_id, holder_name, ifsc, account_last4, bank_name null, razorpay_contact_id, razorpay_fund_account_id, status (`active|replaced`), created_by, created_at. One `active` per cook (partial unique).
- `payout_run`: **run_id** (`prn_`), run_date, trigger (`scheduled|manual`), cutoff_at, reason null, started_at, finished_at, counts jsonb.
- `payout`: **payout_id**, run_id, cook_id, amount_paise, state (`queued|submitted|paid|failed|reversed`), bank_account_id, razorpay_payout_id null, attempt int, retry_of_payout_id null, utr null, failure_reason null, cutoff_at, created_at, submitted_at, paid_at, journal_id.
- `settlement`: **razorpay_settlement_id**, gross_paise, fee_paise, tax_paise, net_paise, settled_at, utr null, journal_id null, status. `settlement_item`: (settlement_id, entity_id), type (`payment|refund|other`), amount_paise, fee_paise, tax_paise.
- `webhook_event`: **provider_event_id**, event_type, received_at, payload jsonb null (sanitised; purged after 90 days), result.
- `reconciliation_report`: **report_id**, month, version, generated_at, generated_by jsonb, provisional bool, as_of_ledger_seq, status, unexplained_paise, report jsonb. Unique (month, version).
- `finance_exception`: **exception_id** (`exc_`), type, severity, subject_ref jsonb, amount_paise, details jsonb, status (`open|resolved`), opened_at, resolved_at, resolved_by, note.
- `customer_account`: **customer_id** (row lock used to serialise credit reservation and deposits), created_at.

New ID prefixes to add to the platform registry (owner billing): `dep` box deposit, `crl` credit lot, `out` meal outcome, `jrn` journal, `rfd` refund, `cmp` compensation, `bnk` bank account, `prn` payout run, `rcn` reconciliation report, `exc` finance exception, `mad` manual adjustment (OQ-108). Existing: `led`, `pay`, `pyo`.

### 4.5 Reconciliation report (JSON, stored in `reconciliation_report.report`)
```ts
interface ReconciliationReport {
  reportId: Id<'rcn'> | null; month: string; version: number; provisional: boolean;
  generatedAt: Instant; generatedBy: Actor; periodStart: Instant; periodEnd: Instant;
  asOfLedgerSeq: number; tolerancePaise: 0;
  status: 'balanced' | 'unexplained_difference'; unexplainedPaise: number;
  fundsIdentity: { flow: IdentityBlock; closing: IdentityBlock };
  accounts: { code: number; key: string; openingPaise: number; debitsPaise: number; creditsPaise: number; closingPaise: number }[];
  checks: Check[];
  razorpay: { capturedPaise: number; refundedPaise: number; settledGrossPaise: number; settledNetPaise: number; feesPaise: number; unsettledPaise: number;
              unsettledPayments: Item[]; overduePayments: Item[] };
  payouts: { paidPaise: number; inTransitPaise: number; failedPaise: number; carriedForwardPaise: number; byCook: { cookId: string; earnedPaise: number; commissionPaise: number; recoveredPaise: number; paidPaise: number; payableClosingPaise: number }[] };
  credits: { openingPaise: number; issuedPaise: number; appliedPaise: number; reversedPaise: number; expiredPaise: number; closingPaise: number; issuedBySource: Record<string, number> };
  compensation: { grossCreditsPaise: number; recoveredFromCooksPaise: number; riderReceivablePaise: number; platformBornePaise: number };
  deposits: { heldPaise: number; refundedPaise: number; forfeitedPaise: number };
  exceptions: { exceptionId: string; type: string; severity: string; amountPaise: number; status: string }[];
}
interface IdentityBlock { moneyInPaise: number; lines: { code: 'refunds'|'payouts_paid'|'income'|'costs'|'held_advance'|'held_credits'|'held_cook_payable'|'held_deposits'|'held_payout_in_transit'|'held_refunds_payable'|'held_unallocated'|'rider_receivable'; label: string; signedPaise: number }[]; rightSidePaise: number; differencePaise: number }
interface Check { code: string; description: string; expectedPaise: number; actualPaise: number; differencePaise: number; status: 'ok'|'difference'|'info'; counts: boolean; items: Item[]; truncated: boolean }
```
Checks: CK-01 `journal totals = entry totals`; CK-02 `captured per payments table = ledger debits to 1010 from captures and unallocated receipts` (items per payment); CK-03 `outcomes: each active outcome's journal consumes exactly m from 2010 (non-trial) or posts the trial/zero rule`; CK-04a..e sub-ledgers vs control: credit lots vs 2020, per-cook payable vs 2030 total (sum of per-cook balances), deposits `held` vs 2040, payouts in `queued|submitted` vs 2050, refunds in `requested|submitted|failed` plus unallocated-and-unrefunded vs 2060 and 2070; CK-05 `ledger entries with no audit row or no cause event = 0`; CK-06 `cash: 1010 + 1020 closing = captured + rider cash received - refunds processed - fees - payouts paid net, from payment, refund, settlement, adjustment and payout tables`; CK-07 `Razorpay payments vs ours` (items); CK-08 `Razorpay settlements vs ledger (gross, net, fees)`; CK-09 `payouts paid per RazorpayX vs ours`; CK-10 informational: negative advance balances, negative cook balances, non-zero opening balance on the first report. `counts = true` for CK-01 to CK-09, IDF-M and IDF-C.

### 4.6 Report file layout (CSV; the same data per sheet in XLSX)
Sections, in this order: `meta` (month, version, provisional, generatedAt, asOfLedgerSeq, tolerance 0, status, unexplained_paise), `exceptions_first` (the non-zero checks and open critical exceptions, empty when balanced), `funds_identity_flow`, `funds_identity_closing`, `account_rollforward` (one row per account: opening, debits, credits, closing in `debit_paise`/`credit_paise`/`amount_paise`), `checks`, `razorpay_summary`, `razorpay_unsettled`, `cook_payouts`, `credits`, `compensation`, `deposits`, `exceptions`. Example rows:
```
section,row,key,label,debit_paise,credit_paise,amount_paise,amount_inr,status,reference
meta,1,status,Reconciliation status,,,,,balanced,
funds_identity_closing,1,money_in,Money in (captured payments),,,22000000,220000.00,,
funds_identity_closing,2,payouts_paid,Cook payouts paid,,,17820000,178200.00,,
funds_identity_closing,9,difference,Difference (must be 0),,,0,0.00,ok,
```
Rows are ordered by (section order, row); within sections cooks and items sort by id; an item list is capped at 5,000 rows per section with a final row `truncated`.

### 4.7 View types (HTTP)
```ts
interface PaymentView { paymentOrderId: Id<'pay'>; purpose: 'subscription'|'box_deposit'; referenceId: string; grossAmountPaise: number; creditAppliedPaise: number; amountDuePaise: number; status: 'pending'|'captured'|'failed'|'expired'|'cancelled'; razorpayOrderId: string|null; razorpayKeyId: string|null; expiresAt: Instant|null; capturedAt: Instant|null; method: 'upi'|'card'|'netbanking'|'wallet'|'other'|null; createdAt: Instant }
interface CreditLotView { creditLotId: Id<'crl'>; amountPaise: number; remainingPaise: number; reservedPaise: number; source: string; issuedAt: Instant; expiresAt: Instant|null; status: string; subscriptionId?: string; mealDate?: BusinessDate }
interface EarningLineView { entryId: Id<'led'>; postedAt: Instant; kind: string; mealDate?: BusinessDate; grossPricePaise?: number; commissionPaise?: number; netPaise: number }   // netPaise signed
interface PayoutView { payoutId: Id<'pyo'>; runId?: Id<'prn'>; amountPaise: number; state: string; cutoffAt: Instant; createdAt: Instant; paidAt?: Instant; utr?: string; failureReason?: string; retryOfPayoutId?: Id<'pyo'> }
interface DepositView { depositId: Id<'dep'>; boxId: string; amountPaise: number; state: string; paymentOrderId?: Id<'pay'>; razorpayOrderId?: string; expiresAt?: Instant }
interface LedgerEntryView { entryId: Id<'led'>; journalId: Id<'jrn'>; journalType: string; postedAt: Instant; effectiveDate: BusinessDate; debitAccount: number; creditAccount: number; amountPaise: number; customerId?: string; cookId?: string; riderId?: string; subscriptionId?: string; mealDate?: BusinessDate; causeEventId: Id<'evt'>; sourceRef: string; memo?: string }
interface ExceptionView { exceptionId: Id<'exc'>; type: string; severity: 'warning'|'critical'; amountPaise: number; status: 'open'|'resolved'; subjectRef: object; openedAt: Instant; resolvedAt?: Instant }
```
Exception types: `late_capture`, `duplicate_capture`, `amount_mismatch`, `unknown_payment`, `rzp_payment_unknown`, `rzp_payment_missing`, `refund_failed`, `payout_failed`, `payout_stuck`, `negative_advance`, `settlement_overdue`, `settlement_item_unclassified`, `unexplained_difference`, `integrity_check_failed`.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| platform (per platform spec) | `UnitOfWork`, `EventBus` (outbox), `AuditLog`, `ConfigService`, `FeatureFlags`, `JobRunner`, `JobQueue`, `SecretsProvider`, `ObjectStorage` (not required in Release 1: files are streamed), `Clock`, Money helpers (`percentBps`, `allocate`), error envelope, `@Idempotent()`, PII registry and retention hooks | Platform failures surface as `PLT_UNAVAILABLE`; jobs retry per platform rules |
| Razorpay (orders, payments, refunds, settlements, webhooks) | `PaymentProvider` adapter over HTTPS, key id and secret from `SecretsProvider`, timeout 8 s | Order creation fails with `BIL_PROVIDER_UNAVAILABLE` (customer retries; credits released); captures are never lost because the webhook is retried by Razorpay for up to 24 hours (to verify) and the daily sync adopts missed payments; refunds and settlement imports retry via JobQueue |
| RazorpayX (contacts, fund accounts, payouts, payout webhooks) | Same adapter, separate credentials | Payout submission retries 3 times with the same idempotency header, then the payout fails and the amount carries forward (BR-64); status disagreements are found by the daily sync |
| subscriptions, orders, delivery | They call billing (per contracts catalogue); billing calls none of them | If billing is unavailable, callers retry with the same `idempotencyKey`; delivery must not drop rider marks because billing failed (their retry path, OQ-107) |
| notifications | None. Billing publishes `billing.exception.raised` and `billing.reconciliation.generated`; no alert type exists for finance (OQ-108) | Ops sees exceptions through the ops-web list |

Contracts catalogue items implemented exactly: `createPaymentOrder`, `getCreditBalance`, `recordMealOutcome`, `requestBoxDeposit`, `releaseBoxDeposit`, `recordCompensation`, HTTP `GET /billing/me/credits`, `GET /billing/me/payments`, `GET /billing/cook/earnings`, `GET /billing/cook/payouts`, `GET /billing/ops/ledger`, `POST /billing/ops/payout-runs`, `GET /billing/ops/reconciliation?month=`, `GET /billing/ops/reconciliation/{month}/file`, `POST /billing/ops/adjustments`, `POST /billing/webhooks/razorpay`, and events `billing.payment.captured`, `billing.payment.failed`, `billing.credit.issued`, `billing.payout.paid`, `billing.payout.failed`, `billing.deposit.charged`, `billing.deposit.released`, `billing.reconciliation.generated`.

## 6. Non-functional targets
Proposed targets (to confirm with Aniruddha/Rahul), sized for 15 cooks and 2,000 subscribers at launch (about 2,000 meals per working day) and 50 cooks later. They use the project-wide values PT-01 to PT-13 of the platform spec.

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-004 | 0 paise unexplained at month end in every report (tolerance 0); 0 unbalanced journals (BR-1, BR-2); every posting rule PR-01 to PR-13 has a test with exact amounts; rounding follows platform `percentBps`; reconciliation on a simulated month (skips, undelivered, late skips, substitutions, credits applied, refunds, deposits, payouts incl. one failed, compensation) shows 0 (plan M5 exit) | Posting-rule unit tests, property test (random outcome sequences keep IDF-M and IDF-C at 0), simulated-month test, daily `billing.integrity_check` |
| NFR-008 | 100% of journals have `cause_event_id`, `source_ref` and an audit row (CK-05 = 0); no update or delete possible on ledger rows | Contract test using platform `expectAudit` and `expectEvent`; trigger and permission tests |
| NFR-001 | `recordMealOutcome` p95 <= 150 ms and >= 50 outcomes per second sustained on one instance (rider sync burst of 2,000 marks in 10 minutes, PT-03, is about 3 per second); `createPaymentOrder` p95 <= 3 s including Razorpay (PT-04); webhook processing p95 <= 500 ms; payout run for 50 cooks creates all payouts <= 60 s and submits all <= 10 minutes; month report for 400,000 entries <= 60 s; file download <= 5 s | k6 and component benchmarks in the M6 load test |
| NFR-002 (supports) | Outcome recording is idempotent under retries, so delivery's offline sync retries never double-book (0 duplicate journals under 10x replay) | Replay tests |
| NFR-009 (supports) | Webhook-to-ledger lag p95 <= 5 s; no ledger write blocked by Razorpay availability; alarms: any `unexplainedPaise > 0`, webhook signature failures > 5 in 5 minutes, any payout `failed`, any open critical exception older than 24 h, payment order sweep lag > 5 minutes | Alarm tests (platform BR-68 style) |
| NFR-006 (supports) | No bank account number, UPI id, card data, phone, email in logs, audit, events or stored webhooks (BR-105); secrets only via `SecretsProvider` | PII test with fixtures, secret scan |

Metrics (names per platform convention): `dabba_billing_journals_posted_total{type}`, `dabba_billing_outcomes_total{outcome}`, `dabba_billing_outcome_conflicts_total`, `dabba_billing_webhook_events_total{event,result}`, `dabba_billing_webhook_signature_failures_total`, `dabba_billing_provider_call_duration_seconds{op}`, `dabba_billing_payment_orders{state}`, `dabba_billing_payouts_total{state}`, `dabba_billing_exceptions_open{type,severity}`, `dabba_billing_reconciliation_unexplained_paise`, `dabba_billing_cook_payable_paise`, `dabba_billing_credits_outstanding_paise`.

## 7. Configuration
All keys use `defineConfig` (owner `billing` unless stated). R = runtime editable (reason required, audited by platform for `billing.*` and `compensation.*`). "Unset" keys with `requiredIn` stop the application from starting in that environment.

| Name | Purpose | Default |
|------|---------|---------|
| `billing.commissionBps` (R) | Commission per meal, integer 0 to 10000 (REQ-045, OQ-11) | unset; `requiredIn` staging, production |
| `billing.commissionRounding` (R) | `half_up`, `floor` or `ceil` via platform `percentBps` | `half_up` (Proposed default, to confirm) |
| `billing.policy.lateSkipCookPayout` (R) | `cook_paid` or `platform_retains` (OQ-04, OQ-34) | `cook_paid` (Proposed default, to confirm) |
| `billing.policy.lateSkipCommission` (R) | Commission applies to a paid late-skip meal | `true` (Proposed default, to confirm) |
| `billing.policy.substitutePayoutBasis` (R) | `subscribed_price` or `lower_of_prices` (OQ-06, OQ-34) | `subscribed_price` (Proposed default, to confirm) |
| `billing.policy.trialMealFunding` (R) | `platform` or `none` (OQ-100) | `platform` (Proposed default, to confirm) |
| `billing.payoutWeekday` (R) | ISO weekday 1 to 7 of the weekly payout (REQ-026) | unset; `requiredIn` production. Suggested, to confirm: 1 (Monday), paying the previous week |
| `billing.payoutRunTime` | Local run time `HH:mm` IST | `16:00` (Proposed default, to confirm) |
| `billing.payoutMinimumPaise` (R) | Minimum payout; smaller balances carry forward | `10000` (Proposed default, to confirm) |
| `billing.payoutMode` | RazorpayX mode `IMPS`, `NEFT` or `UPI` | `IMPS` (Proposed default, to confirm; per-transaction limits to verify) |
| `billing.payout.maxSubmitAttempts` | Retries on timeout or 5xx at submission | `3` |
| `billing.creditExpiryDays` (R) | Credit expiry in days; unset means never (OQ-05) | unset |
| `billing.boxDepositPaise` (R) | Deposit per steel box (REQ-049, OQ-14) | unset; `requiredIn` production |
| `billing.depositRefundMode` (R) | `razorpay_refund` or `credit` (OQ-14) | `razorpay_refund` (Proposed default, to confirm) |
| `billing.paymentOrderTtlMinutes` | Payment order lifetime | `30` (Proposed default, to confirm) |
| `billing.maxPaymentPaise` | Upper bound of one order | `5000000` (Proposed default, to confirm) |
| `billing.lateCaptureAutoRefund` (R) | Refund captures that cannot be applied | `true` (Proposed default, to confirm) |
| `billing.settlementExpectedDays` | Days before an unsettled payment is overdue | `3` (Proposed default, to confirm) |
| `billing.reportXlsxEnabled` (R) | Allow `format=xlsx` | `false` |
| `billing.provider.timeoutMs` | Razorpay and RazorpayX call timeout | `8000` |
| `billing.razorpay.keyId` | Razorpay public key id (non-secret, client visible) | unset; `requiredIn` staging, production |
| `compensation.mealCreditPercent` (R, platform-listed) | Compensation percent of meal price (A-08) | `100` |
| `compensation.maxPerMealPaise` (R) | Cap per compensation (OQ-08) | unset (no cap) |
| `flag.release2.compensation` (platform) | Release 2 switch | `false` in staging and production |
Secrets (not config): `billing/razorpay/key-secret`, `billing/razorpay/webhook-secret`, `billing/razorpayx/key-id`, `billing/razorpayx/key-secret`, `billing/razorpayx/account-number`.

## 8. Out of scope
- Tax invoices, GST on meals, commission or Razorpay fees, TDS (OQ-101).
- Subscription pricing, which meals a subscription contains, subscription state and the cut-off decision (subscriptions); cook price changes (OQ-11, catalog and subscriptions).
- UPI Autopay or card mandates for automatic renewal (OQ-33, OQ-109): renewal is a new payment order each month.
- Chargebacks and disputes (OQ-103); payment of the customer's bank-side refunds failures beyond the exception list.
- Bank statement import; only Razorpay settlement data is compared.
- Fault decision from stage times (delivery, REQ-020) and rider pay deduction (OQ-08): billing records a receivable only.
- Notifications to customers or cooks about credits and payouts (notifications module; billing publishes events).
- Cook self-service bank-account entry in Release 1 (ops enters it, OQ-104).
- A finance role separate from `ops`, and maker-checker approval of adjustments (OQ-105).

## 9. Open questions
Existing: OQ-04 (late-skip cook payout; flag `lateSkipCookPayout`), OQ-05 (credit expiry and credits when a subscription ends; `creditExpiryDays` unset), OQ-06 (substitute price difference; flag `substitutePayoutBasis`), OQ-08 (compensation cap, rider cost, platform-fault cost; rider receivable only, `compensation.maxPerMealPaise` unset), OQ-11 (commission rate unset; price changes), OQ-14 (deposit amount, refund, lost box; `boxDepositPaise` unset, defaults labelled), OQ-18 (provider and taxes; Razorpay assumed, cause of pilot difference), OQ-33 (auto-renew), OQ-34 (payout rules for late-skipped and substituted meals), OQ-41 (platform; retention 8 years proposed).

New (billing):
| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-100 (billing) | Free-trial meals (REQ-013, OQ-12): who funds the cook's pay for a trial meal? Default `platform` (cook paid `m - c`, platform cost in `TRIAL_MEAL_EXPENSE`); alternative `none` (cook unpaid). Is commission taken on a trial meal? Does a trial need a card or payment at all? | Aniruddha, Shatakshi | Before M5 |
| OQ-101 (billing) | Taxes: are meal prices GST-inclusive; is commission subject to GST and who invoices it; is cook payout subject to TDS; how is GST on Razorpay fees booked (currently fee plus tax in one expense account)? | Shatakshi | Before M5 (with OQ-18) |
| OQ-102 (billing) | Unconsumed advance (price change after payment, holiday added after payment, cancelled or ended subscription, trial conversion): returned as credit, refunded or kept? Billing only reports it as "balances held". Credits at subscription end: keep on account, refund through `credit_refund`, or expire (OQ-05) | Shatakshi, Aniruddha | Before M5 |
| OQ-103 (billing) | Razorpay account facts to verify: auto-capture on; webhook retry window; settlement and reconciliation report APIs and field names; RazorpayX payout statuses, idempotency header and mode limits; payout account funding (who tops up and how balance is monitored); chargeback and dispute handling | Shatakshi | Before M2 (pay-in), before M5 (payouts) |
| OQ-104 (billing) | Cook bank details: confirm ops-only entry in Release 1 with the number passing through our server to RazorpayX but never stored (alternative: Razorpay-hosted entry or ops links a fund account created in the dashboard); penny-drop validation; cooling-off after a bank change; cook self-service later; payout holds for suspended or disputed cooks; whether the minimum payout of 10,000 paise and IMPS are right | Shatakshi, Rahul | Before M5 |
| OQ-105 (billing) | Finance access and controls: separate finance role (platform fixes four roles, OQ-46 platform); maker-checker above an amount for adjustments; month "close" lock after sign-off; cutover of pilot balances into the opening ledger (first report assumes zero opening, CK-10) | Shatakshi | Before M5 |
| OQ-106 (billing) | Release 2 compensation: one compensation per meal; no extra credit for `not_delivered` (already credited, BR-81); compensation percent and cap (OQ-08); how a rider receivable is collected and who bears platform-fault cost; whether the cook still earns on a `wrong` meal | Aniruddha, Mitul, Rahul | Before M7 |
| OQ-107 (billing) | CONTRACT-CHANGE (interfaces): (a) `recordMealOutcome.mealRef` gains optional `isTrial`, `substitutedFromCookId`, `cookPricePaise`; `mealRef.cookId` = the cook who cooked (the substitute for substituted meals); (b) added `BillingService.reverseMealOutcome`: subscriptions should record skip and pause outcomes only when final (after the cut-off date passes) or call `reverseMealOutcome` when a customer cancels an on-time skip; (c) `recordCompensation` gains `faultPartyId` and `idempotencyKey`; (d) delivery must retry `recordMealOutcome` with the same key and never lose a mark when billing fails | Reconciliation pass | Before build |
| OQ-108 (billing) | CONTRACT-CHANGE (events and registry): (a) `billing.payment.captured.amountPaise` is defined as gross (cash + credits) with added `cashPaise`, `creditAppliedPaise`, `customerId`; (b) `billing.payment.failed` gains `terminal` and `reason`; (c) new events `billing.meal_outcome.recorded`, `billing.credit.reversed`, `billing.credit.expired`, `billing.compensation.recorded`, `billing.payout.created`, `billing.refund.processed`, `billing.exception.raised`; (d) notifications has no finance alert type: add one (for example `reconciliation_difference`, `payout_failed`) or ops-web polls the exceptions list; (e) plan.md draws delivery events consumed by billing (dotted arrow), the catalogue has direct calls instead: update plan.md; (f) cookId is `usr_` per the catalogue while platform ID registry lists `cok_` for catalog cook profiles: confirm which id billing stores; (g) new ID prefixes `dep`, `crl`, `out`, `jrn`, `rfd`, `cmp`, `bnk`, `prn`, `rcn`, `exc`, `mad` (4.4) | Reconciliation pass, platform | Before build |
| OQ-109 (billing) | Shared subscriptions (Release 2, REQ-012): several meals per day per subscription, so the dedupe key uses `mealId` (BR-40); is price per person and are credits per meal? Automatic monthly renewal (OQ-33): if UPI Autopay is chosen, billing needs a mandate and recurring-charge flow not specified here | Aniruddha | Before M7 / before M2 for OQ-33 |
