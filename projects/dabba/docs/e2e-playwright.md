# Dabba: Playwright E2E test plan

- Status: Draft
- Based on: `docs/requirements.md`, `docs/plan.md` (Release 1 only)
- Format: what to test only, no code. Test IDs use `E2E-nnn`; each cites its REQ/NFR IDs.

## 1. Scope and approach
- Playwright drives **ops-web** (React + Vite) directly in the browser.
- customer, cook and rider apps are React Native + Expo. Playwright cannot drive native builds, so run them as the **Expo web build**. Offline and device-only behaviour (NFR-002) stays on real-device tests.
- Where an app step is not reachable in the browser, set it up through the backend API and check the result in ops-web.
- Run against staging with the Razorpay test mode and a WhatsApp test number. Never use production data.
- Browsers: Chromium for all tests; WebKit smoke on ops-web and customer-app.

## 2. Test setup
- Seed: 15 cooks, a handful of customers, 2 riders, 1 ops user, one city with a delivery-time limit.
- Seed one cook with spare capacity, one at full capacity, one Jain-tagged cook.
- Test clock control for the 6-hour cut-off, the 12:30 pm window and the weekly payout.
- Fixed phone-OTP in staging. One browser context per role (customer, cook, rider, ops).

## 3. Journeys to test

### A. Cook onboarding and catalog (M1)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-001 | Ops registers a cook (ID, kitchen check); the cook can then log in | REQ-057 |
| E2E-002 | Cook publishes a weekly menu with allergen and diet tags | REQ-022, REQ-048 |
| E2E-003 | Cook sets daily capacity, weekday defaults and own prices | REQ-023, REQ-025 |
| E2E-004 | Cook app shows English and the local language | NFR-011 |

### B. Customer subscribe and pay (M2)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-005 | Customer finds nearby cooks within the limit; far cooks are not listed | REQ-001 |
| E2E-006 | Customer with a dietary restriction (for example Jain) does not see conflicting dishes | REQ-010, REQ-011 |
| E2E-007 | Free trial works once; a second trial on the same phone number is blocked | REQ-013, REQ-014 |
| E2E-008 | Customer subscribes and pays monthly in advance (UPI or card, test mode); subscription becomes active | REQ-002, REQ-003, REQ-041 |
| E2E-009 | Customer is charged the cook's listed price; commission is deducted on the cook side | REQ-045, REQ-058 |

### C. Skip, pause, redirect (M3)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-010 | Skip at least 6 hours before delivery: no charge, credit shown for next month | REQ-004, REQ-007, REQ-008 |
| E2E-011 | Skip less than 6 hours before delivery: not accepted as on time, meal is charged | REQ-007, REQ-046 |
| E2E-012 | Pause for a date range: those days are not delivered or charged | REQ-005, REQ-008 |
| E2E-013 | Redirect one day to another address: rider drop shows the new address | REQ-006 |
| E2E-014 | Cook sees order counts change after a skip, pause or redirect | REQ-029 |

### D. Cook cannot cook and capacity (M3)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-015 | Cook reports "cannot cook": ops gets an alert | REQ-027, REQ-039 |
| E2E-016 | Affected customers move to the nearest cook with matching diet and spare capacity | REQ-028 |
| E2E-017 | Substitution never pushes a cook over their declared capacity | REQ-024, NFR-003 |
| E2E-018 | No substitute available: ops is alerted and the customer gets a credit for the day | REQ-009, REQ-047 |
| E2E-019 | Substitute never gets a dish that conflicts with the customer's diet | REQ-011 |

### E. Delivery and rider (M4)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-020 | System proposes routes; ops adjusts one; rider sees the updated list | REQ-055, REQ-056, REQ-030 |
| E2E-021 | Rider marks pickup and delivery; ops day board shows each meal status | REQ-031, REQ-040 |
| E2E-022 | Rider marks with no network (browser set offline): shows "saved on phone"; after reconnect shows "recorded"; no mark lost | REQ-032, REQ-033, REQ-051, NFR-002 |
| E2E-023 | Reception handover is recorded with a photo or receiver name | REQ-034 |
| E2E-024 | Stage times (ready, picked up, delivered) are recorded | REQ-038 |
| E2E-025 | Pickup or delivery late against 12:30 pm raises an ops alert | REQ-053 |
| E2E-026 | Rider offline or mark unsynced past the set time raises an ops alert | REQ-054 |
| E2E-027 | Box deposit is charged; rider collects the empty box; ops list of unreturned boxes updates | REQ-035, REQ-036, REQ-037, REQ-049, REQ-050 |

### F. Money close (M5)
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-028 | Weekly cook payout runs and appears in the cook's payout view and the ledger | REQ-026, REQ-043 |
| E2E-029 | Ops downloads the month-end report; on a simulated month (skips, undelivered, commission, deposits) the unexplained difference is 0 rupees | REQ-044, NFR-004 |
| E2E-030 | Every credit and payment in the report traces back to its event | REQ-041, REQ-042, NFR-008 |

### G. Access and security
| ID | What to test | Covers |
|----|--------------|--------|
| E2E-031 | Phone-OTP login works for all four roles; wrong OTP is rejected | M0 |
| E2E-032 | A role cannot open another role's screens (customer cannot reach ops-web) | NFR-006 |

## 4. Full-day smoke (run before each release)
Register cook, publish menu, customer subscribes and pays, one skip, one cook-cannot-cook with substitute, rider delivers (one mark offline), ops sees all statuses and alerts, payout and report check.

## 5. Not covered here
- Release 2 (ratings, boost, compensation and fault decision, shared subscriptions).
- Real-device offline and background sync (rider app), load test at 2,000 subscribers, and concurrency tests for the capacity cap. These belong to the module test plans.
- Numeric targets and some rules are still open (OQ-04, 05, 06, 08, 12, 14, 16, 17), so related expected results (cut-off exceptions, credit expiry, deposit amount, alert timing) must be confirmed before these tests are finalised.
