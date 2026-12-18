# Golden Repo guidelines — As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules (feature 430947)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-004. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-005. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-019. An Admin can access the Admin section, including Configure. _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-022. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(`projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-006. A breach is one device breaking one rule; it opens when the device first breaks the rule and closes once. _(`products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-007. **Reminders** run hourly in ci-service's scheduler, per tenant, and continue until the breach is resolved _(`products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-008. **Alert outbox.** `ops.alert_dispatch` is written in the same transaction as the state change and sent after commit by ci-service's sender, which a commit that wrote dispatch rows signals directly (from ci-ingest, an internal _(`products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-010. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(`projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-011. The source states: these are the default values that drive the Overview widget calculations, and all values are configurable in Configure. _(`projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-013. A configuration change enqueues projection refresh and rule evaluation for the tenant (§10.3). _(`products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-014. **Explicit precedence.** Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule) allow one assignment per target; a second fails, and the Settings UI must explain why (no silent "first rule wins"). _(`products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-015. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(`products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-016. Alert checker runs on page load and every 4 hours. Rules with no recipients are skipped. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-08 Maintenance alerting (REQ-CI-TDH-006, REQ-CI-SET-002))_
- GR-021. Astra flows must carry these forward, not resolve them. _(`projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- GR-012. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` _(`products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-031. **Configuration:** the tenant's configuration document (settings and rule parameters) with the defaults of `02-requirements/default-threshold-settings.md`, plus a non-default variant for the settings tests. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-032. **Operational:** rule state, breaches, alerts and service records from the seed's jobs. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-023. `REQ-CI-SET-001` — Configure — Configure - TCR Maintenance Downtime Threshold — `req-settings.md` _(`projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-026. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-027. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-030. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(`products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-028. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-024. `REQ-CI-HEOD-007` — Historic EOD Inventory — Historic EOD Inventory - Download Audit Report — `req-historic-eod-inventory.md` _(`projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-025. `REQ-CI-ROLE-001` — Roles & Access Control — Roles - Admin Access — `req-roles-and-access-control.md` _(`projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-029. #: I; Decision: **Breach alerting stays in CI** _(`products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-033. H1 needs reads only: writing a configuration version and activating it (rule creation's "one rule, two stores, one write", §10.2, and the Settings pages) is added to the interface and the local adapter with the first feature that writes. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-034. **Email and time.** Mailpit to capture outgoing email; a clock the tests control. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-035. **Configuration stand-in.** The local adapter of CI's configuration interface (DEC-022): it reads `dev/config`, validates each document against `schemas/config/product.v1.json` and notifies subscribers when a document changes. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/architecture-overview.md`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md`
- `products/cash-intelligence/data/configuration-and-rules.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
