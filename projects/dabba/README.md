# Dabba

Subscription home-cooked lunch platform: customers subscribe monthly to a nearby home cook, riders
collect and deliver the meals in steel boxes, and an ops team runs the day. Launch scale is 15 cooks
and 2,000 subscribers.

- Status: scaffold only (folders and spec stubs; no code yet)
- Requirements: [docs/requirements.md](docs/requirements.md)
- Plan: [docs/plan.md](docs/plan.md)
- Discovery summary: [docs/discovery-summary.md](docs/discovery-summary.md)
- Repo strategy: monorepo, `modules/<slug>/` (see plan.md, header)

## Modules

| Module ID | Slug | Responsibility |
|-----------|------|----------------|
| MOD-platform | [platform](modules/platform/) | Monorepo tooling, CI/CD, AWS infra, shared contracts, config, jobs, audit log, i18n, observability |
| MOD-identity | [identity](modules/identity/) | Accounts, roles, phone verification, auth, ops-led cook registration |
| MOD-catalog | [catalog](modules/catalog/) | Cook profiles, weekly menu, tags, capacity, prices, search, ratings |
| MOD-subscriptions | [subscriptions](modules/subscriptions/) | Subscription lifecycle, trial, skip/pause/redirect, cut-off, shared subscriptions |
| MOD-orders | [orders](modules/orders/) | Daily order book, capacity enforcement, "cannot cook", substitution |
| MOD-delivery | [delivery](modules/delivery/) | Routes, rider tasks, stage times, offline-safe sync, box custody, fault attribution |
| MOD-billing | [billing](modules/billing/) | Ledger, payments, credits, commission, deposits, payouts, reconciliation |
| MOD-notifications | [notifications](modules/notifications/) | FCM push and WhatsApp messages, ops alert rules |
| MOD-customer-app | [customer-app](modules/customer-app/) | Customer mobile app |
| MOD-cook-app | [cook-app](modules/cook-app/) | Cook mobile app |
| MOD-rider-app | [rider-app](modules/rider-app/) | Rider mobile app (offline-first) |
| MOD-ops-web | [ops-web](modules/ops-web/) | Ops web app |

Each module folder holds `design.md`, `spec.md`, `tasks.md` and `test-cases.md` (stubs, bodies TODO),
plus empty `src/` and `tests/` folders.

## How to run

TODO. No code or tooling has been added yet. Stack choices are recorded in
[docs/plan.md](docs/plan.md) section 4; CI provider and repo hosting are open (OQ-36).

## Next step

`/module-specs dabba`
