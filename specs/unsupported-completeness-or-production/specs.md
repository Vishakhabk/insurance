# Feature: Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature governs how completeness and production-readiness claims, and the Cash Intelligence dependencies and integrations behind them, are assessed. Its source-backed content is the seven behavioral acceptance obligations (`acceptance:ASTRA-5776:1` through `acceptance:ASTRA-5776:7`) listed under Functional Requirements.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 36 verified Golden Repo statement(s) (GR-001 to GR-036).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

No actor-to-permission mapping is established by backlog acceptance evidence.

From the Golden Repo:
- GR-002. DEP-003 — Host system providing roles, assigned branches/sites and serviced device models — Unidentified (source OQ-002) _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-016. > Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Requirements — Roles & Access Control)_
- GR-030. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_

Related to this feature, not this feature's own source:
- GR-023. The ci-service API answers 404 for a device or location outside the caller's scope, matching the deny-by-default assessment of role-scoped access. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Feature Development Intent

Deliver the source-backed obligations for Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations.

## UI Design & Interaction Contract

- • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area. _(FR-003; Source: acceptance:ASTRA-5776:3)_
- • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status. _(FR-004; Source: acceptance:ASTRA-5776:4)_
- • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap. _(FR-006; Source: acceptance:ASTRA-5776:6)_
- • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement. _(FR-007; Source: acceptance:ASTRA-5776:7)_

## API Contract

From the Golden Repo:
- GR-025. ci-service exposes TCR Usage Health endpoints for quadrant counts, quadrant device detail, and per-device error details, which correspond to the usage health views listed as readiness evidence. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-026. What depends on the shell or on Crossroads is kept to four seams (below), each tied to an open question, so their answers change the base URL and the session hand-off, not the endpoints. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-027. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-024. The route from the KBOP shell to ci-service is an open question, an unverified integration dependency. _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- GR-028. The access-token audience is an open question, an unverified identity dependency. _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Business rules are the behavioral obligations stated once under Functional Requirements (`acceptance:ASTRA-5776:1`, `:2`, `:3`, `:5`, `:6`). No additional source-backed rules.

From the Golden Repo:
- GR-003. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-004. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-005. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-006. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; source OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (`docs/architecture-context-pack.md`) _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-007. source OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — `products/cash-intelligence/integrations/freshness-options.md`, `products/cash-intelligence/data/physical-design-volumes-and-retention.md`, `products/cash-intelligence/architecture/deployment-and-scaling.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- GR-008. source OQ-010 — Alerts go through an outbox and are sent by CI's `jobs` service after commit; reminders until resolved — Email sender and Crossroads ruling (Q13, Q35b); which time zone is "client local time" (Q42) — `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- GR-009. KBOP's tokens carry none of these today, and Crossroads' shell and identity increment is planned for 2026-12-16 to 2027-02-28. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-010. Version 31 of the source states two limits: nothing in the Overview AI summary places an order (`REQ-CI-DASH-001`), and there is no order pipeline, so a recommended order is only exported (`REQ-CI-COM-008`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Non-goals and exclusions)_
- GR-013. This is the production guarantee that no figure on a page is made up: every daily total is tied back to source rows by an independent calculation where one exists, and by a stated cross-check where it cannot. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- GR-014. A break alarms, and the day is marked `is_complete = 0` until explained. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- GR-015. When the day's rows are staged again it is recomputed and reconciled. - **Recompute only complete days.** A touched `(device, business_date)` is recomputed only if all of that day's source rows are still in staging; otherwise the change is logged, the day counted in `days_skipped_partial` and a backfill requested (above). - **Rollups on every feed path.** iQ (TCR), Cash Optimizer and EJ runs each end with the location-rollup step for the (branch or site, business_date) pairs they touched (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_

## Data Model & Validation

The data areas that must be covered by the risk assessment are stated in `acceptance:ASTRA-5776:5` (see Functional Requirements). No field-level validation is source-backed.

From the Golden Repo:
- GR-017. Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its denomination beyond tolerance) go to `ingest.quarantine`. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-018. A — **Standalone data, platform services from Crossroads** — CI has its own ingestion, read model and breach alerting; hosting, identity, product configuration and tenancy follow Crossroads (§2a) — CI reads the source systems itself and shares no tables with other products. No cash data and no breach state goes onto Crossroads topics or Orkes _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-019. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-020. E — **Forecasting is pluggable; CI stores all forecasts with history** — Model registry + run vintages; R1 loads CO forecasts for ATMs and computes a baseline for TCRs (§9) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-021. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_

## Functional Requirements

- [FR1] FR-001. • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected. _(Source: acceptance:ASTRA-5776:1)_
- [FR2] FR-002. • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified. _(Source: acceptance:ASTRA-5776:2)_
- [FR3] FR-003. • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area. _(Source: acceptance:ASTRA-5776:3)_
- [FR4] FR-004. • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status. _(Source: acceptance:ASTRA-5776:4)_
- [FR5] FR-005. • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap. _(Source: acceptance:ASTRA-5776:5)_
- [FR6] FR-006. • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap. _(Source: acceptance:ASTRA-5776:6)_
- [FR7] FR-007. • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement. _(Source: acceptance:ASTRA-5776:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-001. > **Open questions of the approved architecture (DEC-006, DEC-013).** Generated output carries these forward and never > answers them. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — Cash Intelligence architecture — 16. Open questions)_
- GR-011. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-022. > **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-029. Device, transaction, order and error data TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source iQ feed agreement (Q3); ATM transaction counts (Q4) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-031. ci-ingest: staging, recompute, EOD capture — Stage Link journal rows, recompute device-day facts, error events, reconciliation controls and rollups, nightly EOD capture, close stale downtime episodes — `services/ci-ingest/.../staging/` — Partial: reached only through `ci-ingest job...` (`dev/ci.sh ingest`); no iQ feed readers, no CO batch-to-staging, no EOD schedule, no reconciliation sweep (TM-16, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-032. Configuration interface — `ConfigSource` with its local file adapter (`FileConfigSource`), validating each document against the config schema and keeping the last good version — `services/common/.../config/` — Partial: the Crossroads services SDK adapter is not built (TM-06, Q62) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-033. Maintenance unit — Audit chain verification, audit archive and its verification, offboarding steps 1, 3, 6–7, re-onboarding from the archived head, month partitions; run as `ci-service maint <step>` — `services/ci-service/.../maint/` — Partial: no CronJob; the archive is a database stand-in, not the tenant's S3 bucket (TM-10) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-035. **Cash Optimizer:** a CO database with the allowlisted tables, a CO simulator (daily imports, approvals that change; rows, EJ loads) and the real CO connector reading it. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H2 — source stand-ins)_
- GR-036. **Identity stand-in.** The template server library's development token mode to run the app, and a mock token; issuer with its own JWKS for the security tests: valid tokens per role (admin, user, service provider) and _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_

Related to this feature, not this feature's own source:
- GR-012. **Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. These remain open (see `02-requirements/assumptions-dependencies-open-questions.md`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- GR-034. Dashboard (`DASH`) — the tables of the areas below — as below — `small` seed _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-002, GR-016, GR-030.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (Requirements — Configure)

## Acceptance Scenarios

### Scenario 1: [FR-001] • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected
**Verify:** • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected.

### Scenario 2: [FR-002] • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified
**Verify:** • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified.

### Scenario 3: [FR-003] • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area
**Verify:** • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area.

### Scenario 4: [FR-004] • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status
**Verify:** • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status.

### Scenario 5: [FR-005] • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap
**Verify:** • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap.

### Scenario 6: [FR-006] • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap
**Verify:** • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap.

### Scenario 7: [FR-007] • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement
**Verify:** • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement.

```gherkin
Feature: Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations

  Scenario: FR-001 • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected
    Then • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected

  Scenario: FR-002 • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified
    Then • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified

  Scenario: FR-003 • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area
    Then • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area

  Scenario: FR-004 • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status
    Then • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status

  Scenario: FR-005 • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap
    Then • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap

  Scenario: FR-006 • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap
    Then • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap

  Scenario: FR-007 • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement
    Then • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5776:1 | Scenario 1 | Verify that • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected. |
| FR-002 | acceptance:ASTRA-5776:2 | Scenario 2 | Verify that • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified. |
| FR-003 | acceptance:ASTRA-5776:3 | Scenario 3 | Verify that • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area. |
| FR-004 | acceptance:ASTRA-5776:4 | Scenario 4 | Verify that • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status. |
| FR-005 | acceptance:ASTRA-5776:5 | Scenario 5 | Verify that • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap. |
| FR-006 | acceptance:ASTRA-5776:6 | Scenario 6 | Verify that • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap. |
| FR-007 | acceptance:ASTRA-5776:7 | Scenario 7 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-007. |
| GR-001..GR-036 | 36 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Legal and Security have not yet accepted that the api account can write tables directly, protected by the write layer, grants, history triggers and anchored audit head (Q65). _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- OQ-002. [BLOCKING] Question: No non-functional requirements are stated in the source, which bears on what evidence a production-readiness claim can reference. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: Technology stack, hosting, data sources and ingestion are not stated, so the verification status of these dependencies cannot be derived from the requirements alone. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: Whether Cash Intelligence or the host owns user administration is open, affecting identity and access dependency status. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: The host system that provides a Service Provider's serviced device models is not identified (source OQ-002); this is an unverified Cash Intelligence dependency. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- OQ-006. [BLOCKING] Question: The sources of device, transaction, order and error data are not stated in the source (source OQ-006); the dependency is assumed, not verified. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- OQ-007. Question: The map provider and the source of branch geocoordinates are not stated, so the geographic map dependency is unverified. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- OQ-008. [BLOCKING] Question: Design guidance leaves open the serviced device models (Q2), the Contract 16 claim timeline (Q1), the iQ feed agreement (Q3), ATM transaction counts (Q4), the email sender (Q13, Q35b), the alert time zone (Q42) and the geocoding service; these integrations remain unconfirmed. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- OQ-009. Question: Open question named in GR-001: > **Open questions of the approved architecture (DEC-006, DEC-013).** Generated output carries these forward and never > answers them. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — Cash Intelligence architecture — 16. Open questions)_
- OQ-010. Question: Open question named in GR-024: The route from the KBOP shell to ci-service is an open question, an unverified integration dependency. _(Golden Repo: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- OQ-011. Question: Open question named in GR-026: What depends on the shell or on Crossroads is kept to four seams (below), each tied to an open question, so their answers change the base URL and the session hand-off, not the endpoints. _(Golden Repo: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- OQ-012. Question: Open question named in GR-028: The access-token audience is an open question, an unverified identity dependency. _(Golden Repo: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What is the intended deliverable of this feature (for example, an audit of unsupported completeness/production-readiness claims, or removal/qualification of such claims)? The feature record has no description.
- SQ-002. Which specific completeness or production-readiness claims are considered unsupported, and where do they appear?
- SQ-003. Which Cash Intelligence dependencies and integrations must be verified, and what evidence counts as verification? Guidance lists open items (DEP-003 host identity, DEP-005 Crossroads platform, DEP-007 iQ feed, DEP-008 Link/S4 and Cash Optimizer, DEP-010 Legal review); confirm which are in scope.
- SQ-004. Who is the accountable owner and needed-by date for each unverified dependency (guidance records "accountable role and needed-by date TBC")? (Role descriptions are in GR-002, GR-016, GR-030, but none maps "accountable role and needed-by date tbc" to a role)
- SQ-005. What performance, availability, accessibility and browser targets apply (OQ-005 states none are stated anywhere)?
- SQ-006. Will Legal and Security accept the direct api-account write design (Q65)?
- SQ-007. Which email sender and Crossroads ruling apply to alert delivery (OQ-010, Q13, Q35b)?
- SQ-008. How is the "agreed disposition" in `acceptance:ASTRA-5776:1` represented and who agrees it? The acceptance text does not specify.
- SQ-009. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-010. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-011. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-012. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

## Source References

- feature:430589 — feature: Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations
- story:ASTRA-5776 — story: Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations
- acceptance:ASTRA-5776:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5776:7 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/open-questions.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md`
- Selected guidance: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 45 verdict(s) logged, 3 ignored (invalid entry); changed: 2 statement(s) moved to related; 1 blocking item(s) made non-blocking; 1 settled decision(s) reopened; 2 suggestion(s) dropped.
