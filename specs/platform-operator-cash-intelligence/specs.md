# Feature: As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature covers ingestion of source data from Cash Optimizer/EJ and iQ so downstream pages rest on current, trustworthy data. Normative obligations are the five behavioral acceptance items, stated once under Functional Requirements.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 34 verified Golden Repo statement(s) (GR-001 to GR-034).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

The feature title names "platform operator" as the primary story actor only. No permissions are source-backed. No other actors or role matrices are stated.

## Feature Development Intent

User-story context (non-normative): the platform operator wants Cash Intelligence to ingest data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data.

## UI Design & Interaction Contract

- • System keeps ingested data isolated per tenant so no row crosses tenants. _(FR-004; Source: acceptance:ASTRA-5783:4)_

## API Contract

No source-backed API operations are admitted for this feature (blueprint apiOperations is empty). Related reference-only guidance (non-normative): the approved ci-service API contract exposes `GET /events` for live updates after feed runs, and current values carry `asOf` with `basis`. Whether this feature requires any of these is an Open Question.

From the Golden Repo:
- GR-015. Freshness and configuration — Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-033. `Current values carry 'asOf' and 'basis' (§4); figures computed from settings carry 'configVersion' (§10.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Business Logic & Rules

Business rules are the behavioral obligations stated once in Functional Requirements; they are cited here by ID only: acceptance:ASTRA-5783:1, acceptance:ASTRA-5783:2, acceptance:ASTRA-5783:3, acceptance:ASTRA-5783:4, acceptance:ASTRA-5783:5.

From the Golden Repo:
- GR-004. Engineering's constraint (kickoff, 2026-10-22): **"No changes in the source applications… There'll be a data pipeline."** CI is about cash records, not transactions, so it stores **daily device-level facts and _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-005. journals and check images are out of scope: CI ingests no check images or card data from any source, and where _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-006. Unknown aliases are quarantined (`unknown_alias`); an `ignore_noncash` or `ambiguous` row that carries XML movement is quarantined (`unexpected_movement`). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- GR-007. A tenant is resolved per row (iQ client; CO `TenantId` scoped by source instance), not per feed, because iQ serves every bank and one Link or CO database can hold several clients. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- GR-008. A row that cannot be resolved stays in the control store's quarantine (`unknown_client`) and is never written to a tenant database. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- GR-009. Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its denomination beyond tolerance) go to `ingest.quarantine`. They do not stop the run; resolving the cause and replaying the quarantined keys recomputes their days. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-010. Every feed path — iQ, Cash Optimizer and EJ — ends with the rollup step for the (location, business_date) pairs it touched; a path that writes device facts without it leaves those branch-days with no rollup (`research/80` §6 _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-011. Feed run (TCR) — Tier A nightly or B every 5–15 min (iQ Mongo), Tier C continuous (iQ Kafka) — iQ `s4_sync_cfm_*` copies or `s4-sync-table` stream — `stg.link_*`, `cash.*`, `health.*`; location rollups once per run _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-012. Feed run (ATM) — Hourly with a ~3-day `LoadDate` window; nightly with a ~45-day window; orders by `UpdatedOn` watermark — CashManagementDB base tables (+ order history, contract tariffs) — `stg.cm_*`, `cash.*`; location rollups once per run _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-013. Freshness monitor — Hourly — Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run — Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-014. Reconciliation sweep — Nightly — `ingest.reconciliation` over the last 45 days; rollups vs `v_device_rollup` — Alarms on unexplained breaks (§5.3), rollup parity breaks (and rewrites the rollups of those pairs), and `unlinked_coin` quarantine rows by age _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-016. only `ApprovalStatus` 2 (Approved) and 4 (Approved/Updated) feed facts; pending rows are staged and promoted when approved; rejected rows never feed facts. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-017. A batch is therefore processed at least once: ci-ingest writes each tenant's rows in that tenant's own transaction, and only when every tenant write of the batch has committed does it advance the checkpoint (fenced, §14.2). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-018. An upsert ignores a row whose `source_seq` is older than the stored one. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-019. When the day's rows are staged again it is recomputed and reconciled. - **Recompute only complete days.** A touched `(device, business_date)` is recomputed only if all of that day's source rows are still in staging; otherwise the change is logged, the day counted in `days_skipped_partial` and a backfill requested (above). - **Rollups on every feed path.** iQ (TCR), Cash Optimizer and EJ runs each end with the location-rollup step for the (branch or site, business_date) pairs they touched (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-020. An allowlisted field missing or retyped stops the feed for that source instance only. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.4 Source changes and format migrations)_
- GR-022. Device, transaction, order and error data — TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source — iQ feed agreement (Q3); ATM transaction counts (Q4) — `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`, `products/cash-intelligence/integrations/freshness-options.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

Related to this feature, not this feature's own source:
- GR-031. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

## Data Model & Validation

No source-backed entities were extracted for this feature. Validation behavior is limited to the reconciliation obligations in Functional Requirements (acceptance:ASTRA-5783:2, acceptance:ASTRA-5783:5).

From the Golden Repo:
- GR-001. ESQ Cash Optimizer (CO) — ATM, CDM, recycler — `CashManagementDB` database per bank or cohort, on-prem — A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-002. ESQ EJ parser (`SSTRMM`) — ATM — `EJ_TRANSACTIONS` — Through the same connector; ATM transaction counts only, strict allowlist (§7.3) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-003. Link/S4, through iQ — TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) — `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS — Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-021. ingest.reconciliation (run_id, tenant_id, business_date, _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_

Related to this feature, not this feature's own source:
- GR-023. When the data platform delivers, real ingested data replaces the seed in the same tables, so nothing above the database changes. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — Cash Intelligence — seed data for development and tests)_

## Functional Requirements

- [FR1] FR-001. • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant _(Source: acceptance:ASTRA-5783:1)_
  - GR-025. P6 — **Idempotent, source-keyed ingestion.** Every ingested row has a natural key `(source_instance_id, source_table, source_pk)`. Source identities are per database, not global (Link `cfm_journal.id`, CO `TenantId = 100` everywhere). Replays upsert. Never key on payload hash — `research/60` C3, C13 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
  - GR-027. **ci-ingest** — EKS, continuous — Reads iQ and receives CO/EJ extracts; stages, normalizes, writes current state and history into each tenant's database; reconciles; runs the rule evaluator on every change — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- [FR2] FR-002. • System stages ingested data and reconciles it against reference data before calculations use it _(Source: acceptance:ASTRA-5783:2)_
  - GR-028. CON --> STG --> N1 _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
  - GR-030. CON->>STG: write ingest.reconciliation (source totals vs CI totals per touched day) _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [FR3] FR-003. • System records an as-of time and basis with each current value so users can see data freshness _(Source: acceptance:ASTRA-5783:3)_
  - GR-034. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [FR4] FR-004. • System keeps ingested data isolated per tenant so no row crosses tenants _(Source: acceptance:ASTRA-5783:4)_
  - GR-026. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
  - GR-029. CON->>CON: route each row to its tenant database (iQ client, CO tenant). Unknown source key - hold, never default _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [FR5] FR-005. • System rejects or flags source records that fail reconciliation instead of silently using them _(Source: acceptance:ASTRA-5783:5)_
  - GR-032. **`is_complete`** is a CI rule, since no source signals "all rows landed": 1 when no reconciliation break is open for the device-day, **no quarantined row of the device-day is unresolved** (§5.3), **and** every feed serving _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-024. ci-ingest: CO batch interface (§5.5) — `POST /connector/v1/batches` and `GET /connector/v1/health`: token check, connector registration, tenant from the token only, shape check, idempotent storage in `ingest_connector_run` and `ingest_connector_batch` — `services/ci-ingest/.../ConnectorRoute.kt`, `ConnectorBatches.kt` — Built (transport only; stored batches are not staged, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-002, GR-006, GR-008, GR-010, GR-013, GR-014, GR-015, GR-018, GR-019, GR-021, GR-024, GR-025, GR-026, GR-032, GR-034.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/data/device-health.md` (8. Device health (BAP-21, BAP-85))
- `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` (Cash Intelligence — seed data for development and tests > 3. What each set fills)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Dashboard)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant
**Verify:** • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant.

### Scenario 2: [FR-002] • System stages ingested data and reconciles it against reference data before calculations use it
**Verify:** • System stages ingested data and reconciles it against reference data before calculations use it.

### Scenario 3: [FR-003] • System records an as-of time and basis with each current value so users can see data freshness
**Verify:** • System records an as-of time and basis with each current value so users can see data freshness.

### Scenario 4: [FR-004] • System keeps ingested data isolated per tenant so no row crosses tenants
**Verify:** • System keeps ingested data isolated per tenant so no row crosses tenants.

### Scenario 5: [FR-005] • System rejects or flags source records that fail reconciliation instead of silently using them
**Verify:** • System rejects or flags source records that fail reconciliation instead of silently using them.

```gherkin
Feature: As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data

  Scenario: FR-001 • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant
    Then • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant

  Scenario: FR-002 • System stages ingested data and reconciles it against reference data before calculations use it
    Then • System stages ingested data and reconciles it against reference data before calculations use it

  Scenario: FR-003 • System records an as-of time and basis with each current value so users can see data freshness
    Then • System records an as-of time and basis with each current value so users can see data freshness

  Scenario: FR-004 • System keeps ingested data isolated per tenant so no row crosses tenants
    Then • System keeps ingested data isolated per tenant so no row crosses tenants

  Scenario: FR-005 • System rejects or flags source records that fail reconciliation instead of silently using them
    Then • System rejects or flags source records that fail reconciliation instead of silently using them
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5783:1 | Scenario 1 | Verify that • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant. |
| FR-002 | acceptance:ASTRA-5783:2 | Scenario 2 | Verify that • System stages ingested data and reconciles it against reference data before calculations use it. |
| FR-003 | acceptance:ASTRA-5783:3 | Scenario 3 | Verify that • System records an as-of time and basis with each current value so users can see data freshness. |
| FR-004 | acceptance:ASTRA-5783:4 | Scenario 4 | Verify that • System keeps ingested data isolated per tenant so no row crosses tenants. |
| FR-005 | acceptance:ASTRA-5783:5 | Scenario 5 | Verify that • System rejects or flags source records that fail reconciliation instead of silently using them. |
| GR-001..GR-034 | 34 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: The iQ feed agreement (Kafka topic, key, deletes, reference tables) and contract tests remain open dependencies (DEP-007). _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- OQ-002. [BLOCKING] Question: Cash Optimizer schema-change notice, CO versions in the field, contract tests and the ATM bill-acceptor fill source remain open (DEP-008). _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which endpoints, request/response/error behaviors, and entities does the feature require?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What freshness target applies per page so data is considered "current" (architecture Q5 remains open)?
- SQ-002. What defines "trustworthy" data for this feature (for example reconciliation tolerances or quarantine handling)?
- SQ-003. Confirm whether the tenant-scoping and seed-data-replacement notes in the story's technical considerations are required behavior.
- SQ-004. Which application types apply to this feature, since none were selected in the job settings?
- SQ-005. Confirm how rejected or flagged records are surfaced to platform operators (detail not specified beyond acceptance:ASTRA-5783:5).
- SQ-006. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-007. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-008. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-009. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-010. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

## Source References

- feature:430940 — feature: As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data
- story:ASTRA-5783 — story: As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data
- acceptance:ASTRA-5783:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5783:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5783:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5783:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5783:5 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `products/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 35 verdict(s) logged; changed: 1 statement(s) moved to related.
