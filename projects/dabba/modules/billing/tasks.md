# Tasks: billing

- Module ID: MOD-billing
- Based on: spec.md, design.md

Sizes: S = up to 1 day, M = 2 to 4 days, L = 5 days or more. Milestones from plan.md: M2 (ledger core, Razorpay pay-in, commission), M3 (credits, outcomes, late skip), M5 (payouts, deposits, reconciliation), M7 (Release 2 compensation). Test-case IDs (TC-billing-nnn) are written later by `/module-test-cases`.

| ID | Task | Covers | Depends on | Est. | Status |
|----|------|--------|------------|------|--------|
| T-billing-001 | Module skeleton: Nest module `billing`, `index.ts` exporting `BillingService` only, folder layout, schema `billing`, import-boundary lint, `defineErrors('BIL', ...)` with every code of spec 2.5 | NFR-004, NFR-008 | none (needs platform T-platform contracts) | S | Todo |
| T-billing-002 | Configuration: `defineConfig` for every key of spec section 7 (types, bounds, `requiredIn`, runtime-editable, reason required), secrets names via `SecretsProvider`, startup validation | REQ-045, REQ-026, REQ-049, NFR-004 | T-billing-001 | S | Todo |
| T-billing-003 | Migration 1: `account` (seeded chart of accounts 4.1), `journal`, `ledger_entry` with CHECKs, FKs, indexes, deferred total trigger, UPDATE/DELETE-blocking triggers, role grants (INSERT, SELECT only) | NFR-004, NFR-008, REQ-041, REQ-042, REQ-043 | T-billing-001 | M | Todo |
| T-billing-004 | `LedgerService.post` and `reverse`: validation of BR-1, BR-2, BR-5 to BR-9, cause event publishing, `sourceRef`, audit row `billing.journal.posted`, `PLT_NO_ACTIVE_TRANSACTION` guard | NFR-004, NFR-008 | T-billing-003 | M | Todo |
| T-billing-005 | Posting rule catalogue PR-01 to PR-13 as typed builders (one function per rule returning entries) with exact-amount unit tests for each rule | NFR-004, REQ-045, REQ-046 | T-billing-004 | M | Todo |
| T-billing-006 | Property tests: random sequences of postings keep sub-ledger = control accounts and funds identity IDF-M/IDF-C = 0 (the same code later used by reconciliation); trigger and permission tests for immutability | NFR-004, NFR-008 | T-billing-005 | M | Todo |
| T-billing-007 | PII registry registration (`cook_bank_account` fields) and retention hooks (webhook payload purge 90 days; ledger rows never deleted); erase handler | NFR-004, REQ-026 | T-billing-001 | S | Todo |
| T-billing-008 | Migration 2: `payment_order`, `payment_attempt`, `refund`, `webhook_event`, `customer_account`, `finance_exception` | REQ-003, REQ-041 | T-billing-003 | S | Todo |
| T-billing-009 | `PaymentProvider` port and Razorpay adapter (orders, fetch payment, list payments, create refund, list refunds, list settlements): timeouts, error mapping to `BIL_PROVIDER_*`, no PII logging, fake adapter for tests with failure injection | REQ-003, REQ-041 | T-billing-002 | M | Todo |
| T-billing-010 | `CommissionCalculator` using platform `percentBps`, bps and mode validation, examples of BR-42 as unit tests | REQ-045, REQ-058, NFR-004 | T-billing-002 | S | Todo |
| T-billing-011 | `CreditService`: lots, FIFO issue, reserve, consume, release, reverse, expiry (inactive while unset), balance read; Migration 3: `credit_lot` | REQ-008, REQ-009, REQ-042 | T-billing-004, T-billing-008 | M | Todo |
| T-billing-012 | `PaymentOrderService.createPaymentOrder`: amount split BR-20, one open order rule BR-21, two-transaction Razorpay call BR-24, zero-due immediate capture BR-28, idempotencyKey, `getCreditBalance` | REQ-003, REQ-008, REQ-009, REQ-058, NFR-004 | T-billing-009, T-billing-011 | L | Todo |
| T-billing-013 | Capture processor (BR-26, BR-38): idempotent per Razorpay payment, journals PR-01/02/03, unallocated receipts, exceptions, `billing.payment.captured` and `.failed` events | REQ-003, REQ-041, NFR-004, NFR-008 | T-billing-012 | M | Todo |
| T-billing-014 | Webhook controller `POST /billing/webhooks/razorpay`: raw body capture, HMAC check, event-id dedupe, payload whitelist, dispatch, 500 on failure, rate-limit exemption note to platform | REQ-041, NFR-004, NFR-008 | T-billing-013 | M | Todo |
| T-billing-015 | Customer confirm endpoint `POST /billing/me/payments/{id}/confirm`, `GET /billing/me/payments`, `GET /billing/me/payments/{id}` | REQ-003, REQ-041 | T-billing-013 | S | Todo |
| T-billing-016 | Job `billing.payment_order_sweep` (expire, release reservations, adopt `creating` orders) | REQ-003, NFR-004 | T-billing-012 | S | Todo |
| T-billing-017 | `RefundService`: refund request, `billing.refund_submit` worker with note lookup idempotency, `refund.processed` and `refund.failed` handling, journals PR-04/05, auto-refund of unallocated receipts | REQ-041, NFR-004 | T-billing-013 | M | Todo |
| T-billing-018 | Migration 4: `meal_outcome`; `MealOutcomeService.recordMealOutcome` with dedupe, validation, policy snapshot, posting for delivered, skipped_on_time, paused, not_delivered | REQ-008, REQ-009, REQ-045, REQ-058, NFR-004 | T-billing-005, T-billing-010, T-billing-011 | L | Todo |
| T-billing-019 | Late-skip charge and policy flags: `skipped_late` with `lateSkipCookPayout` and `lateSkipCommission`; negative-advance exception (BR-45 to BR-47, BR-54) | REQ-046, NFR-004 | T-billing-018 | S | Todo |
| T-billing-020 | Substituted-meal accounting `subscribed_price` and `lower_of_prices` with `BIL_COOK_PRICE_REQUIRED`; trial-meal rules (BR-48 to BR-51) | REQ-009, REQ-045, NFR-004 | T-billing-018 | M | Todo |
| T-billing-021 | `reverseMealOutcome` and BR-18 credit reversal rules | REQ-008, REQ-009, NFR-004, NFR-008 | T-billing-018 | S | Todo |
| T-billing-022 | Customer credits endpoint `GET /billing/me/credits` and events `billing.credit.issued/reversed/expired`; credit expiry job `billing.credit_expiry` | REQ-008, REQ-009, REQ-042 | T-billing-011, T-billing-018 | S | Todo |
| T-billing-023 | Cook endpoints `GET /billing/cook/earnings`, `GET /billing/cook/payouts`, `GET /billing/cook/bank-account` (masked), earnings line mapping (BR-68) | REQ-026, REQ-043, REQ-045 | T-billing-018 | M | Todo |
| T-billing-024 | Migration 5: `cook_bank_account`, `payout_run`, `payout`; RazorpayX adapter (contact, fund account, payout) | REQ-026, REQ-043 | T-billing-009 | M | Todo |
| T-billing-025 | `BankAccountService` and `PUT /billing/ops/cooks/{cookId}/bank-account`: validation, pass-through without persistence or logging, test that the number never appears in logs, audit, errors | REQ-026, NFR-004 | T-billing-024 | M | Todo |
| T-billing-026 | `PayoutService` payout run: weekday gate, cutoff, per-cook balance BR-58, minimum and carry-forward, advisory lock, transfer journal PR-11a, `billing.payout_run` job, `POST /billing/ops/payout-runs` and GET endpoints | REQ-026, REQ-043, NFR-004 | T-billing-024, T-billing-018 | L | Todo |
| T-billing-027 | Payout submission worker `billing.payout_submit` (idempotency header, retries, timeout handling) and payout webhooks (processed, failed, rejected, reversed), journals PR-11b/c/d, events, `payout_failed` and `payout_stuck` exceptions, retry endpoint | REQ-026, REQ-043, NFR-004, NFR-008 | T-billing-026, T-billing-014 | L | Todo |
| T-billing-028 | Migration 6: `box_deposit`; `DepositService.requestBoxDeposit`, `releaseBoxDeposit`, deposit capture handling, refund or credit mode, forfeiture, customer endpoints `GET /billing/me/deposits` and `POST .../payment-order`, events | REQ-049, NFR-004 | T-billing-013, T-billing-017 | L | Todo |
| T-billing-029 | Migration 7: `settlement`, `settlement_item`; `SettlementSyncService` and job `billing.razorpay_sync` (payments, refunds, settlements, payouts; adopt missed webhooks; PR-06 import; exceptions); `POST /billing/ops/razorpay-sync` | REQ-044, NFR-004 | T-billing-013, T-billing-017, T-billing-027 | L | Todo |
| T-billing-030 | `ExceptionService`, `GET /billing/ops/exceptions`, resolve endpoint, event `billing.exception.raised`, gauge `dabba_billing_exceptions_open` | REQ-044, NFR-004 | T-billing-008 | S | Todo |
| T-billing-031 | Ops ledger endpoints `GET /billing/ops/ledger`, `GET /billing/ops/journals/{id}` with filters and required-filter rule | REQ-041, REQ-042, REQ-043, NFR-008 | T-billing-004 | S | Todo |
| T-billing-032 | `AdjustmentService` and `POST /billing/ops/adjustments` for all types of 2.13 with BR-100 to BR-102 and audit | REQ-042, REQ-043, NFR-004, NFR-008 | T-billing-004, T-billing-011, T-billing-017 | M | Todo |
| T-billing-033 | Reconciliation engine: period by IST posting time, account roll-forward, funds identity IDF-M and IDF-C from independent sources, checks CK-01 to CK-10, `unexplainedPaise`, snapshot table (Migration 8), `repeatable_read` read-only | REQ-044, NFR-004, NFR-008 | T-billing-006, T-billing-029 | L | Todo |
| T-billing-034 | Report writers: CSV (long format, BOM, ordering, truncation) and optional XLSX; endpoints `GET/POST /billing/ops/reconciliation...`, file download with `Content-Disposition`; audit of generation and download | REQ-044, NFR-004 | T-billing-033 | M | Todo |
| T-billing-035 | Jobs `billing.reconciliation_month_end` and `billing.integrity_check`; event `billing.reconciliation.generated`; gauge and alarm definitions handed to platform | REQ-044, NFR-004, NFR-009 | T-billing-033 | S | Todo |
| T-billing-036 | Simulated-month test (plan M5 exit): skips, undelivered, late skips, substitutions, credits applied to next payment, refund, deposit charged and released, one failed payout, weekly runs, Razorpay fake settlements; asserts `unexplainedPaise = 0` and a deliberately corrupted ledger gives a named difference | REQ-044, NFR-004 | T-billing-034, T-billing-029 | L | Todo |
| T-billing-037 | Release 2: `CompensationService.recordCompensation` behind `flag.release2.compensation`, Migration 9 `compensation`, posting PR-10 for cook, rider (receivable) and platform fault, rules BR-78 to BR-86, event `billing.compensation.recorded` | REQ-017, REQ-018, REQ-019, REQ-021, NFR-004, NFR-008 | T-billing-018, T-billing-011 | M | Todo |
| T-billing-038 | Release 2 compensation in reconciliation: report section `compensation`, rider receivable lines, adjustment types `rider_receivable_settle` and `write_off` into MoneyIn and Costs | REQ-021, REQ-044, NFR-004 | T-billing-037, T-billing-033 | S | Todo |
| T-billing-039 | OpenAPI: DTOs with `zod`, `@Roles`, `@Idempotent()`, error codes in `x-error-codes`, examples; regenerate `openapi.json`; contract tests against the platform error envelope | NFR-004, NFR-008 | T-billing-015, T-billing-034 | M | Todo |
| T-billing-040 | Event schemas for all billing events (JSON Schema, version 1) in `@dabba/contracts/events/billing.ts` and publish tests with `expectEvent` | NFR-008, REQ-042 | T-billing-004 | S | Todo |
| T-billing-041 | Observability: metrics of spec section 6, structured log fields, redaction tests (no bank number, UPI id, card data), dashboards and alarm specs | NFR-004, NFR-008 | T-billing-013, T-billing-027 | M | Todo |
| T-billing-042 | Replay and concurrency tests: outcome replay x10, webhook duplicates in parallel, two payout runs at once, concurrent `createPaymentOrder` for one reference, credit reservation race | NFR-004, NFR-002 | T-billing-018, T-billing-026, T-billing-012 | M | Todo |
| T-billing-043 | Provider failure tests: Razorpay timeout between transactions (sweep adopts), refund timeout (no double refund), payout timeout (same idempotency header), webhook for unknown order, late capture, amount mismatch | REQ-003, REQ-026, NFR-004 | T-billing-016, T-billing-017, T-billing-027 | M | Todo |
| T-billing-044 | Load and performance tests: 50 outcomes per second, 2,000 outcomes in 10 minutes, payout run for 50 cooks, report for 400,000 entries (supports M6 load test) | NFR-001, NFR-004 | T-billing-036 | M | Todo |
| T-billing-045 | Consumer integration tests with fake subscriptions, orders, delivery callers against the catalogue signatures (names and shapes of 2.1 to 2.8) | REQ-008, REQ-009, REQ-049, NFR-008 | T-billing-021, T-billing-028 | S | Todo |
| T-billing-046 | Docs: `modules/billing/docs/ledger.md` (chart of accounts, posting rules, worked month), finance runbook (month end steps, reading the report, exception types and fixes, payout failure handling, Razorpay account setup and KYC checklist for OQ-103), policy-flag decision sheet for OQ-04, OQ-06, OQ-34 | REQ-044, NFR-004 | T-billing-036 | M | Todo |
| T-billing-047 | Resolve and record decisions on OQ-100 to OQ-109 and the existing OQ-04, OQ-05, OQ-06, OQ-11, OQ-14, OQ-18, OQ-33, OQ-34 with owners; update config defaults and spec | REQ-026, REQ-045, REQ-046, REQ-049 | T-billing-046 | S | Todo |

## Definition of done
- Code implements the spec items listed under "Covers"
- Tests in test-cases.md for those items pass
- Docs and config updated
- Reviewed and merged

## Notes
- Build order matches plan.md: T-billing-001 to 017 are M2 (billing core can start with M1 because it depends only on platform); 018 to 022 and 042 are M3; 023 to 036, 039 to 041, 043 to 046 are M5; 037 and 038 are M7 (Release 2).
- The tasks T-billing-004 to 006 are the highest risk: no other task may post to the ledger except through `LedgerService`.
- Policy flags (T-billing-019, 020) ship with their labelled proposed defaults; decisions on OQ-04, OQ-06, OQ-34 change configuration only, not code.
- Razorpay and RazorpayX field names, statuses, idempotency headers and limits marked "to verify" in the spec must be checked against current provider documentation while implementing T-billing-009, 014, 024, 027, 029 (OQ-103).
- Do not hold a database transaction across any provider call (T-billing-012, 017, 025, 027).
