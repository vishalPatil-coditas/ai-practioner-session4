# Infrastructure: CI/CD and Terraform plan

- Status: Draft
- Owner module: MOD-platform (code lives in `modules/platform/infra/` and `.github/workflows/`)
- Based on: docs/plan.md (sections 2, 4, 5, 9), modules/platform/spec.md (2.31 CI pipeline, 2.32 AWS baseline, 2.34 defaults, BR-47 to BR-68, PT-01 to PT-18), modules/platform/design.md
- Covers: NFR-001, NFR-006, NFR-007, NFR-009, NFR-010 (NFR-008 via audit and traceability of deploys)
- Last updated: 2026-12-17

This is a **plan**, not working code. No Terraform or workflow files exist yet. Every size, threshold
and tool version below is a **proposed default, to confirm** (platform spec OQ-47), unless it is
quoted from the spec or plan. Nothing here has been applied or run against AWS.

## 1. Decisions and what changed

| Decision | Choice | Source |
|----------|--------|--------|
| Infrastructure as code | **Terraform** (HCL) | Requested by the user on 2026-12-17. **Replaces** the proposed default PD-02 (AWS CDK v2), which was never confirmed |
| Cloud and region | AWS `ap-south-1` (Mumbai); backup copies only in `ap-south-2` (Hyderabad), so data stays in India | plan.md section 4, spec 2.32, NFR-006 |
| Compute / database | ECS Fargate, one container image; RDS PostgreSQL 16+ | plan.md section 4, spec 2.32 |
| Accounts | Separate AWS accounts for `staging` and `production` under one AWS Organization | Proposed, OQ-44 (platform) open |
| CI/CD provider | GitHub Actions, **assuming** the repo is on GitHub. Pipeline stages are provider-neutral (spec 2.31) so a port is a rewrite of YAML only | PD-01, OQ-36 open |
| Mobile builds | Expo EAS Build and EAS Update | plan.md section 9 |
| Web hosting (ops-web) | Private S3 + CloudFront | PD-09 |
| Deploys | Staging automatic from `main`; production manual approval of the same image; rolling with automatic rollback | spec 2.31, BR-64 |

**Why Terraform over CDK (for the record):** the user chose it. Practical effects the team should
know: HCL instead of TypeScript (no shared types with the app, and the team's single-language
benefit is lost for infra); the plan/apply review model fits the manual-approval production gate
well; the provider ecosystem is wider if a non-AWS service (for example DNS) is added. Terraform's
licence (BSL) allows internal use like this; OpenTofu is a drop-in alternative if that ever matters.

**Documents that still say CDK and must be updated once this plan is approved** (not edited here,
to avoid overwriting reviewed content): `modules/platform/spec.md` 2.32 and PD-02,
`modules/platform/design.md` (components table, decision table row "technology defaults"),
`modules/platform/tasks.md` T-platform-037 ("CDK app"), and any test case that names CDK.

## 2. Terraform plan

### 2.1 Tooling and conventions

- Terraform `>= 1.10` (needed for native S3 state locking, so no DynamoDB lock table), pinned with
  `required_version`; AWS provider pinned to a major version with `~>`; `.terraform.lock.hcl`
  committed and generated for `linux_amd64`, `darwin_arm64`, `darwin_amd64` and `windows_amd64`
  (`terraform providers lock`) so CI and the team's laptops agree.
- Provider `default_tags`: `project=dabba`, `env=<staging|production>`, `managed_by=terraform`,
  `module=platform` (spec 2.32 tags). See the cost-report caveat in section 6.
- Formatting and checks in CI: `terraform fmt -check`, `terraform validate`, `tflint` (AWS ruleset),
  and an IaC static scan (checkov or trivy config; the spec requires "IaC static scan", BR-55 stage 8).
- Naming: `dabba-<env>-<thing>`, for example `dabba-production-api`.
- No secret values in Terraform, variables or state (BR-47): Terraform creates empty secret
  containers; values are set out of band. The RDS master password is RDS-managed
  (`manage_master_user_password = true`), so it never reaches state.
- `prevent_destroy = true` on the state bucket, KMS keys, RDS instance, and the uploads and exports
  buckets. Production RDS also has `deletion_protection = true` and a final snapshot.

### 2.2 Repository layout

```
modules/platform/infra/
  bootstrap/              # state bucket, KMS for state, GitHub OIDC provider and roles (one-time, local state then migrated)
  modules/                # reusable building blocks, no environment values inside
    network/  rds/  ecs-service/  alb-waf/  s3-private/  cloudfront-spa/
    secrets/  ecr/  alarms/  budgets/  github-oidc-role/  backup/
  stacks/                 # one root module per layer, applied in order
    network/  data/  app/  edge/  observability/
  envs/
    staging/{network,data,app,edge,observability}.tfvars   # plain values, no secrets
    production/{...}.tfvars
  backend/{staging,production}.hcl     # per-environment state backend config
```

Layers are separate root modules (separate state files) so one `apply` cannot touch the database
while changing an alarm, and a failed `app` apply cannot lock the network. Stacks read each other's
outputs with `terraform_remote_state` (read-only role). Deploy-time values that CD needs (subnet IDs,
security group, cluster and service names, bucket and distribution IDs) are also written to SSM
Parameter Store under `/dabba/<env>/deploy/*`, so the CD pipeline reads one place and does not need
Terraform.

```mermaid
flowchart LR
  B[bootstrap<br/>state, KMS, OIDC] --> N[network]
  N --> D[data<br/>RDS, S3, KMS, secrets, ECR, backup]
  D --> A[app<br/>ECS, ALB, WAF, IAM]
  A --> E[edge<br/>CloudFront, DNS, ACM]
  A --> O[observability<br/>alarms, SNS, probes, budgets]
  D --> O
```

### 2.3 State and accounts

| Item | Plan |
|------|------|
| Backend | S3 bucket per account (`dabba-<env>-tfstate`), versioning on, SSE-KMS, block public access, `use_lockfile = true`; one state key per stack (`<stack>/terraform.tfstate`) |
| Accounts | `staging` and `production` accounts each hold their own state and resources, so a staging mistake cannot reach production state. A management account holds only the Organization, billing and IAM Identity Center. Whether accounts already exist is **OQ-44 (platform)** |
| Bootstrap | `bootstrap/` runs once per account with local state, creates the bucket and the OIDC roles, then `terraform init -migrate-state` moves its own state into the bucket. Documented as a runbook |
| Human access | IAM Identity Center (SSO) with MFA and least-privilege permission sets (BR-60); nobody uses long-lived access keys. Permission sets are managed in the management account (later phase, after OQ-44) |
| CI access | GitHub OIDC; no stored AWS keys (spec 2.31). Four roles per account, section 2.6 |

### 2.4 Resources by stack

Sizes are the spec 2.32 initial values for production and a smaller proposal for staging; the M6
load test revises them (PT-01 to PT-03).

| Stack | Resources | Staging | Production | Spec |
|-------|-----------|---------|------------|------|
| `network` | VPC; 2 AZs; public subnets (ALB, NAT only); private app subnets; private data subnets; route tables; NAT gateway(s); S3 gateway endpoint; flow logs to CloudWatch | 1 NAT | NAT per AZ (cost trade-off, decide with OQ-02) | 2.32 |
| `data` | KMS keys (rds, s3, secrets, logs); RDS PostgreSQL 16+ in data subnets, parameter group `rds.force_ssl=1`, gp3 with storage autoscaling, encryption, PITR 14 days, performance insights; Secrets Manager secret containers; S3 buckets `uploads`, `exports`, `logs` (private, SSE-KMS, lifecycle rules); ECR repository (immutable tags, scan on push); AWS Backup plan with daily snapshot copy to `ap-south-2` | single-AZ, 2 vCPU / 4 GB (for example `db.t4g.medium`), no cross-region copy | Multi-AZ, 2 vCPU / 8 GB (for example `db.m6g.large`), deletion protection, cross-region copy | 2.32, BR-48 to BR-50 |
| `app` | ECS cluster; Fargate service `api` (container + ADOT sidecar); migration task definition (same image, command override); task execution role and task role (least privilege: read only `dabba/<env>/*` secrets, use its own buckets and KMS keys, write logs and telemetry); ALB (HTTPS 443, HTTP 80 redirects, TLS 1.2+); target group with health check on `/api/v1/health/ready`; ACM certificate; WAFv2 web ACL with AWS managed rule groups (common, known bad inputs, SQL injection, IP reputation) plus a rate-based rule; security groups (ALB to tasks to RDS only); service autoscaling | 1 task, 1 vCPU / 2 GB | 2 tasks, 1 vCPU / 2 GB, autoscale 2 to 6 on CPU 60% | 2.32, BR-49, BR-54 |
| `edge` | S3 bucket for ops-web (private) + CloudFront with Origin Access Control; SPA fallback (403/404 to `/index.html`); response-headers policy (HSTS `max-age=31536000`, CSP, frame and content-type options); Route 53 records; ACM certificate in `us-east-1` (CloudFront requirement, via a provider alias) | same | same | PD-09, BR-49 |
| `observability` | Log groups (30 days staging, 90 days production); alarms and SNS topics for every item in BR-68; CloudWatch dashboards for the golden signals; Route 53 health check on `/api/v1/health/ready` as the availability probe; AWS Budgets (created only when a budget value is set) | alarms to a staging topic | alarms to a paging topic | PD-06, PD-08, BR-68, PT-05 |
| `bootstrap` | State bucket and KMS key; GitHub OIDC provider; roles in 2.6 | yes | yes | 2.31 |

Settings that matter (each is also a review checklist item for the `app` stack):
- Deployment configuration `minimum_healthy_percent = 100`, `maximum_percent = 200`, **deployment
  circuit breaker with rollback enabled**, ALB deregistration delay and ECS `stopTimeout` above the
  25 s drain in BR-67 (set 30 s), so a deploy causes no failed requests (PT-13).
- The ECS service uses `lifecycle { ignore_changes = [task_definition, desired_count] }`. Terraform
  owns the *shape* of the task definition; **CD registers new revisions** with the new image tag.
  This stops `terraform apply` from rolling back or redeploying application code.
- Every instance runs the outbox relay and the job runner (design.md section 3), so there is no
  separate worker service. Production keeps a minimum of 2 tasks so a scheduled tick and the relay
  survive one task dying.
- Container health check uses `/api/v1/health/live`; the ALB uses `/api/v1/health/ready` (spec 2.26).
- Runtime platform `linux/amd64` for the simplest build on hosted runners; Graviton (ARM) is a later
  cost optimisation once the load test is done.
- Outbound calls to Razorpay, Google Maps, FCM and WhatsApp go through the NAT. No public database
  access; administrators use an SSO-based session tool, no bastion host (spec 2.32).

### 2.5 Secrets and configuration

| Secret container (`dabba/<env>/...`) | Used by | Value set by |
|--------------------------------------|---------|--------------|
| `razorpay/key`, `razorpay/webhook`, `razorpay/payout` | billing | Finance/engineer, console or CLI, after OQ-18 |
| `google-maps/key` | catalog, delivery | engineer |
| `fcm/service-account` | notifications | engineer |
| `whatsapp/token` | notifications, identity (OTP) | engineer, after Meta verification |
| `sms/provider` | identity (OTP fallback) | provider TBD (OQ-28) |
| `auth/jwt-signing-key` | identity | generated once; rotation by runbook |
| `sentry/dsn` | platform | engineer, if OQ-45 allows SaaS |
| RDS master credentials | migration task | created and rotated by RDS (not in state) |

Non-secret configuration (the keys in spec section 7) is passed as environment variables in the task
definition from `envs/<env>/app.tfvars` (for example `http.corsOrigins`). Runtime-editable keys such
as `schedule.cutOffHours` live in the database through the config endpoints and are not Terraform's
concern.

### 2.6 Terraform workflow and roles

```mermaid
flowchart LR
  PR[Pull request touching infra/] --> CHK[fmt, validate, tflint, IaC scan]
  CHK --> PLN[plan staging + plan production<br/>read-only role, saved, posted to PR]
  PLN --> REV[Review and merge]
  REV --> AS[Apply to staging<br/>auto, fresh plan]
  AS --> SMK[Smoke tests]
  SMK --> PP[Plan production<br/>manual dispatch]
  PP --> APR[Approval<br/>GitHub environment: production]
  APR --> AP[Apply the same saved plan]
  DR[Weekly schedule] --> DRIFT[plan -detailed-exitcode<br/>alert on drift]
```

- **Pull request:** `terraform plan` runs for **both** environments with the read-only role and
  `-lock=false`, the plan text is posted as a PR comment (sensitive values are never output), and the
  saved plan is attached as an artifact. A reviewer reads the plan, not only the code.
- **Merge to `main`:** apply to staging automatically with a **fresh** plan (a PR plan can be stale).
- **Production:** apply is a manual dispatch. One run does plan, then waits for approval on the
  `production` environment, then applies **that same plan file**. If state changes in between,
  the apply fails rather than applying something unreviewed.
- **Drift check:** weekly scheduled `plan -detailed-exitcode` against both environments; a non-empty
  plan raises an alert (console changes are not allowed except incidents, and must be back-ported).
- **Stack order:** `network`, `data`, `app`, `edge`, `observability`. Apply workflows only apply the
  stacks changed in the PR, in that order.
- **Destroy:** never run by CI. `prevent_destroy` plus no destroy permission in any CI role.

OIDC roles per account (trust policies pin the repository and the `sub` claim, so a PR from a fork or
another branch cannot assume a write role):

| Role | Who can assume it (GitHub `sub`) | Permissions |
|------|----------------------------------|-------------|
| `dabba-<env>-tf-plan` | any pull request or branch in this repo | `ReadOnlyAccess` plus read on the state bucket and its KMS key |
| `dabba-<env>-tf-apply` | `environment:<env>` on `main` only | create/update/delete of the resources this plan lists, scoped by resource name prefix and tag (no IAM admin, no Organization access) |
| `dabba-<env>-deploy` | `environment:<env>` on `main` only | ECR push, ECS register/update/run-task, S3 sync and CloudFront invalidation for ops-web, SSM read of `/dabba/<env>/deploy/*` |
| `dabba-staging-ci-test` | pull requests | ECR pull and push to a scratch repository only, if image builds on PRs need it; otherwise not created |

Terraform cannot create the apply role with enough power to grant itself more; the apply role is
created in `bootstrap` by a human administrator and its permissions are reviewed there.

### 2.7 What Terraform does not manage

Application deploys and image tags (CD), database migrations (CD), runtime config in the database,
secret **values**, Razorpay/WhatsApp/Meta/Apple/Google Play account setup, Expo/EAS project
settings, and the GitHub repository settings (branch protection and environments; configured by
hand at first, and may move to the GitHub Terraform provider later).

## 3. CI/CD plan

### 3.1 Pipelines

All workflows live in `.github/workflows/`. Names are proposals.

| Workflow | Trigger | What it does | Spec |
|----------|---------|--------------|------|
| `ci.yml` | pull request, push to `main` | Stages 1 to 10 of spec 2.31 on affected packages (Turborepo), ending in one aggregate job `ci-gate` | 2.31, BR-64 |
| `deploy-staging.yml` | `ci.yml` green on `main` | Build and push image, migrate, deploy, smoke test, publish ops-web, OTA to `staging` | 2.31 |
| `deploy-production.yml` | manual dispatch (image SHA that is already on staging) | Freeze-window check, approval, migrate, rolling deploy, 10-minute watch, auto rollback | 2.31, BR-64, PT-13 |
| `infra.yml` | pull request or push touching `modules/platform/infra/**`; manual dispatch for production | Terraform workflow in section 2.6 | PD-02 (changed) |
| `mobile.yml` | pull request (on request), push to `main`, manual dispatch | EAS preview, internal-track and production builds, OTA | plan.md section 9 |
| `scheduled.yml` | cron | Nightly dependency scan, weekly Terraform drift check, quarterly reminder issue for the restore drill | PT-14, PT-07 |
| `rollback.yml` | manual dispatch | Re-deploys the previous task definition revision (section 3.5) | PT-13 |

### 3.2 `ci.yml` stages (pull request)

Maps one-to-one to spec 2.31. Package changes are detected with Turborepo so an edit to one module
runs only its dependants (shared `platform` and `contracts` changes run everything).

| # | Stage | Fails the build when |
|---|-------|----------------------|
| 1 | Checkout, `pnpm install --frozen-lockfile`, cache | lockfile out of date |
| 2 | ESLint, Prettier check | any error |
| 3 | `tsc --noEmit` on affected project references | any type error |
| 4 | Unit tests (Jest backend and React Native, Vitest ops-web) | any failure |
| 5 | Integration tests against a real PostgreSQL container (Testcontainers) with **all** module migrations | any failure |
| 6 | Contract checks: generated OpenAPI vs committed `openapi.json` (breaking change needs the `breaking-api` label and a `/api/v2` route), error-code catalogue and ID-prefix uniqueness, event JSON-Schema compatibility, i18n key check | any mismatch (BR-63) |
| 7 | Module-boundary checks: public `index.ts` imports only, no cross-schema SQL | any violation (BR-61) |
| 8 | Security: dependency scan (critical/high with a fix), secret scan (gitleaks), IaC scan, image scan | any finding above threshold (BR-47, BR-55, PT-14) |
| 9 | Build: backend image (not pushed on PRs), ops-web bundle | build error |
| 10 | `ci-gate` aggregate job | any required job failed or was skipped wrongly |

Branch protection on `main` requires only `ci-gate` plus at least one approving review (spec stage 10).
A single aggregate check is used because path-filtered jobs that are legitimately skipped would
otherwise block merging. Time targets are proposed in the spec: pull-request pipeline p90 <= 15
minutes, main-to-staging <= 20 minutes.

### 3.3 Backend and ops-web delivery

```mermaid
flowchart LR
  M[merge to main] --> CI[ci.yml green]
  CI --> IMG[build image<br/>tag = commit SHA<br/>push to ECR, scan]
  IMG --> MIG1[run migrations<br/>one-off ECS task, advisory lock]
  MIG1 --> DEP1[register task def, update service<br/>circuit breaker on]
  DEP1 --> SMK[smoke tests on staging]
  SMK --> WEB1[ops-web to S3 + CloudFront invalidation]
  SMK --> OTA1[EAS Update to staging channel]
  SMK --> READY{{image SHA is release candidate}}
  READY --> GATE[manual dispatch with SHA]
  GATE --> FRZ{inside 05:00-13:30 IST<br/>on a working day?}
  FRZ -- yes, no hotfix approval --> STOP[blocked]
  FRZ -- no, or approved hotfix --> APPR[approval: production environment]
  APPR --> MIG2[run migrations]
  MIG2 --> DEP2[rolling deploy of the same image]
  DEP2 --> WATCH[watch /health/ready and 5xx alarm for 10 min]
  WATCH -- healthy --> DONE[done, tag release]
  WATCH -- alarm --> RB[automatic rollback]
```

Rules (from spec 2.31, BR-62, BR-64, BR-67, PT-13):
- **One image, promoted, never rebuilt.** The tag is the commit SHA; production deploys the exact
  image that passed staging. Mutable tags (`latest`) are not used (ECR tags are immutable).
- **Migrations before the new code**, as a one-off ECS task from the same image under a PostgreSQL
  advisory lock. They are forward-only and backwards compatible with the previous release
  (expand then contract over two releases), which is what makes a code-only rollback safe.
- **Smoke tests (staging):** `/health/ready`, one authenticated read, one idempotent write and one
  event round-trip. For production the proposal is the non-mutating subset (ready and an
  authenticated read), because production holds real customer data. To confirm.
- **Freeze window:** no production deploy between 05:00 and 13:30 IST on working days, except an
  approved hotfix. The workflow checks the time in `Asia/Kolkata` and the weekday and fails the job
  unless the dispatch input `hotfix: true` is set and a named approver approves. Public holidays
  are not read from the platform calendar in the pipeline, so on a holiday the window is still
  treated as frozen (conservative; revisit if it annoys the team).
- **Rollback:** the ECS circuit breaker rolls back a failing deployment on its own; the 10-minute
  watch step also triggers `rollback.yml` if the 5xx alarm fires or readiness fails after the service
  looks stable. Target: rollback within 10 minutes (PT-13).
- **Graceful drain:** SIGTERM drains in-flight requests for up to 25 s, stops job claiming and
  releases leases (BR-67); ECS `stopTimeout` is 30 s.
- **Ops-web:** built once, uploaded to the environment's bucket with long-cache hashed assets and a
  no-cache `index.html`, then a CloudFront invalidation of `/index.html`. Source maps go to error
  tracking, not to the bucket.

### 3.4 Mobile delivery (customer, cook, rider apps)

| Event | Result |
|-------|--------|
| Pull request, on request (label `eas-preview`) | EAS preview build for the changed app, link posted on the PR |
| Push to `main` | EAS internal-track binaries for changed apps; OTA update to the `staging` channel |
| Manual dispatch with approval | Production binaries and OTA to the `production` channel. Store submission stays a manual step |
| Native change (new native module, SDK upgrade) | Needs a new binary; OTA cannot ship it. CI detects a native-fingerprint change and blocks the OTA step |

Notes: one EAS project per app, build profiles `development`, `preview`, `staging`, `production`,
environment-specific API base URL injected at build time. Source maps and native symbols are uploaded
to error tracking in the same job. The rider app's offline store and sync need real-device tests
(Maestro or Detox) before the production channel is promoted; a failing rider-app sync test blocks
its release only. Credentials: an `EXPO_TOKEN` stored as a GitHub environment secret (the only
long-lived secret CI holds; rotate on a schedule).

### 3.5 Environments and approvals

| Environment | Purpose | Deploy | Data | Approval |
|-------------|---------|--------|------|----------|
| `local` | Development | docker-compose PostgreSQL; no AWS | synthetic | none |
| `staging` | Integration, UAT, load and reconciliation runs | automatic from `main` | synthetic seed (15 cooks / 2,000 subscribers) only; Razorpay test mode; WhatsApp test number | none |
| `production` | Live service | manual dispatch of a staging-proven SHA | real; never copied down (NFR-006) | GitHub environment `production`, named reviewers (OQ-INF-3) |

### 3.6 Secrets in CI

- No AWS keys anywhere: GitHub OIDC to the roles in section 2.6.
- GitHub **environment** secrets, not repository secrets, for anything environment-specific
  (`EXPO_TOKEN`, Sentry upload token). The Terraform roles need none.
- gitleaks runs on every PR and on a nightly scan of full history (BR-47).
- Build logs must not print values; the PII redaction rules (BR-51) apply to anything a test logs.

## 4. Quality gates and the Definition of Done

A change is deployable to production only if all of these held on the commit being released:
`ci-gate` green; staging deploy and smoke tests green; no open critical/high vulnerability with a
fix older than 14 days (PT-14); the OpenAPI and event contract checks green; migrations backwards
compatible (expand/contract check, BR-62); and, for infra changes, a reviewed production plan.

Launch-readiness items owned by this plan (feed `modules/platform/docs/launch-readiness.md`, BR-59,
PT-18): restore drill done and RTO recorded (PT-07); rollback rehearsed on staging (PT-13); alarm
tests fired (BR-68); load test at M6 sized the Fargate and RDS settings (PT-01 to PT-03); WAF in
block mode after a monitoring period; budget alarm configured (once OQ-02 is answered).

## 5. Rollout order

Aligned with the platform tasks (`modules/platform/tasks.md`) and M0, whose exit needs a staging
environment with Postgres and a deploy through the full pipeline (T-platform-041).

| Step | What | Plan task |
|------|------|-----------|
| 1 | Confirm Terraform (this document), repo host and AWS accounts (OQ-36, OQ-44) | OQ-47 kickoff |
| 2 | `bootstrap` in staging (state bucket, OIDC, roles); tagging policy | T-platform-037 (re-scoped to Terraform) |
| 3 | `network` and `data` (RDS, buckets, ECR) in staging | T-platform-037, T-platform-038, T-platform-039 |
| 4 | `ci.yml` with all PR stages on a minimal Nest app | T-platform-034 |
| 5 | `app` stack and `deploy-staging.yml`; migrations task; smoke tests; rollback rehearsal | T-platform-035, T-platform-038 |
| 6 | `edge` and ops-web publish; `mobile.yml` with EAS profiles | T-platform-036, T-platform-039 |
| 7 | `observability` stack, alarms and probe; fire each alarm once | T-platform-040 |
| 8 | **M0 exit:** staging live with the full pipeline | T-platform-041 |
| 9 | Production account: `bootstrap`, then the same stacks; `deploy-production.yml` with the freeze gate and approvals | before M6 |
| 10 | Load test on staging, resize; restore drill and cross-region copy; WAF to block; budget alarm | M6, T-platform-042 |

Production infrastructure can be created late (step 9), but its Terraform is exercised from the first
pull request because the plan job already plans production.

## 6. Cost notes (NFR-010)

No budget exists (OQ-02), so no figure is given and none should be assumed.
- Largest fixed costs are the NAT gateway(s), Multi-AZ RDS and the ALB. Options already in the plan:
  one NAT in staging, an S3 gateway endpoint, stopping or scaling staging down outside working hours.
- WAF and the Route 53 health probe add a small monthly cost; the cross-region backup copy adds
  storage cost in `ap-south-2`.
- AWS Budgets report in USD, so `budget.monthlyInr` has to be converted by hand (to verify). The
  budget resource is created only when a value is supplied.
- **Gap against PT-17:** the spec asks for "a monthly cost report per module". The backend is one
  deployable on one database, so tags such as `module=platform` cannot split the ECS and RDS bill
  by business module. Per-module reporting is only possible for resources a module owns alone (for
  example its own bucket) or by an agreed allocation rule. PT-17 should be reworded or an allocation
  method chosen.

## 7. Traceability

| Item | Where this plan covers it |
|------|---------------------------|
| NFR-001 (scale) | Fargate autoscaling and RDS sizing (2.4); sizes revised by the M6 load test; staging holds seed data of launch size |
| NFR-006 (security, privacy, residency) | `ap-south-1` and `ap-south-2` only; KMS everywhere; private buckets; TLS 1.2+; OIDC and SSO, no stored keys; separate accounts; no secret values in state or repo (2.1, 2.3, 2.5, 3.6) |
| NFR-007 (compliance) | Launch-readiness items (section 4) |
| NFR-008 (auditability) | Image tagged by commit SHA; approved plans and deploys recorded in GitHub; CloudTrail on in both accounts (to add to `bootstrap`) |
| NFR-009 (availability) | Multi-AZ production, rolling deploys with circuit breaker, health checks, alarms (BR-68), freeze window, PITR and restore drill, PT-04 to PT-07, PT-13 |
| NFR-010 (cost) | Section 6 |
| NFR-011 (localisation) | Ops-web and mobile pipelines run the i18n key gate (stage 6); no other infra impact |

## 8. Open questions

New questions use the prefix `OQ-INF-` because the platform block (OQ-40 to OQ-47) and the next
modules' blocks are already numbered. Existing questions that this plan depends on are listed after.

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-INF-1 | Confirm Terraform replaces CDK (PD-02) and that the CDK references in the platform spec, design and tasks may be updated. | User | Before M0 kickoff |
| OQ-INF-2 | Domain names and who controls DNS: is there a domain, and is it hosted in Route 53 or elsewhere (affects ACM validation, the API host name and ops-web)? | User, Aniruddha | Before `edge` and `app` stacks |
| OQ-INF-3 | Who may approve a production deploy, a production `terraform apply`, and a hotfix inside the 05:00 to 13:30 IST window? | Aniruddha, Rahul | Before production pipeline |
| OQ-INF-4 | Which store platforms ship at launch (Android only, or iOS too), and who owns the Google Play and Apple developer accounts? | Aniruddha | Before M1 mobile builds |
| OQ-INF-5 | Is the daily snapshot copy to `ap-south-2` acceptable for the data-protection review, and is Multi-AZ plus one NAT per AZ affordable in production? | Aniruddha, legal (with OQ-23), User (OQ-02) | Before M6 |

Depends on existing questions: OQ-02 (budget), OQ-23 (legal), OQ-28 (SMS provider), OQ-36 (repo host
and CI provider), OQ-42 (platform) (who receives alarms), OQ-44 (platform) (AWS accounts), OQ-45
(platform) (Sentry location), OQ-47 (platform) (confirm targets and defaults), OQ-18 (payment provider).

## 9. Assumptions in this plan

- The repository is hosted on GitHub. Required reviewers on environments and some protection
  features depend on the GitHub plan for private repositories; check before relying on them (OQ-36).
- A single AWS region with Multi-AZ is enough for the launch availability target (PT-05); no
  multi-region active-active (spec section 8).
- Terraform `>= 1.10` and the AWS provider support every resource named here in `ap-south-1` and,
  for backup copies, in `ap-south-2`. Not yet verified against the current provider docs.
- Two accounts (staging, production) are acceptable to the user; if only one account exists the
  environments share it and the account-level isolation in section 2.3 is lost.
