## Functional Acceptance Criteria

Non-normative user-story context (not an obligation): the story expresses the goal that Cash Intelligence ingests source data from Cash Optimizer/EJ and iQ, stages it, reconciles it against reference data and makes it available as cash facts, device health and branch positions.

**Open Questions**
- [R1] acceptance:ASTRA-5783:1: • System ingests source data from Cash Optimizer/EJ and iQ for each onboarded tenant _(FR-001)_
- [R2] acceptance:ASTRA-5783:2: • System stages ingested data and reconciles it against reference data before calculations use it _(FR-002)_
- [R3] acceptance:ASTRA-5783:3: • System records an as-of time and basis with each current value so users can see data freshness _(FR-003)_
- [R4] acceptance:ASTRA-5783:4: • System keeps ingested data isolated per tenant so no row crosses tenants _(FR-004)_
- [R5] acceptance:ASTRA-5783:5: • System rejects or flags source records that fail reconciliation instead of silently using them _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No additional source-backed items beyond the obligations stated once under Functional Acceptance Criteria (acceptance:ASTRA-5783:2, acceptance:ASTRA-5783:3, acceptance:ASTRA-5783:4, acceptance:ASTRA-5783:5).

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:430940 — "As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data" (state: New). Parent epic: ASTRA-5780 "Scoped cash and device visibility" (epic 430937).
- [R7] The source point is a feature title with an empty description. Guidance repository content was used only as non-normative background and is not restated as requirements.

- [R8] Out of scope per the story narrative: building new source connectors beyond the approved sources.

- [R9] acceptance:ASTRA-5783:1 — parent story:ASTRA-5783 (story ID 430940)
- [R10] acceptance:ASTRA-5783:2 — parent story:ASTRA-5783 (story ID 430940)
- [R11] acceptance:ASTRA-5783:3 — parent story:ASTRA-5783 (story ID 430940)
- [R12] acceptance:ASTRA-5783:4 — parent story:ASTRA-5783 (story ID 430940)
- [R13] acceptance:ASTRA-5783:5 — parent story:ASTRA-5783 (story ID 430940)

## Assumptions

- [R14] These are configuration, not backlog evidence.

## Notes

- [R15] Open Questions summary: (1) behavioral acceptance criteria for ingestion are not provided; (2) required integration interfaces and behaviors are unspecified; (3) data-currency and data-trust rules are unspecified.

## Golden Repo Statements

- [R16] GR-001. ESQ Cash Optimizer (CO) — ATM, CDM, recycler — `CashManagementDB` database per bank or cohort, on-prem — A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R17] GR-002. ESQ EJ parser (`SSTRMM`) — ATM — `EJ_TRANSACTIONS` — Through the same connector; ATM transaction counts only, strict allowlist (§7.3) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R18] GR-003. Link/S4, through iQ — TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) — `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS — Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R19] GR-004. Engineering's constraint (kickoff, 2026-10-22): **"No changes in the source applications… There'll be a data pipeline."** CI is about cash records, not transactions, so it stores **daily device-level facts and _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R20] GR-005. journals and check images are out of scope: CI ingests no check images or card data from any source, and where _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R21] GR-006. Unknown aliases are quarantined (`unknown_alias`); an `ignore_noncash` or `ambiguous` row that carries XML movement is quarantined (`unexpected_movement`). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- [R22] GR-007. A tenant is resolved per row (iQ client; CO `TenantId` scoped by source instance), not per feed, because iQ serves every bank and one Link or CO database can hold several clients. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- [R23] GR-008. A row that cannot be resolved stays in the control store's quarantine (`unknown_client`) and is never written to a tenant database. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.1 Feeds)_
- [R24] GR-009. Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its denomination beyond tolerance) go to `ingest.quarantine`. They do not stop the run; resolving the cause and replaying the quarantined keys recomputes their days. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R25] GR-010. Every feed path — iQ, Cash Optimizer and EJ — ends with the rollup step for the (location, business_date) pairs it touched; a path that writes device facts without it leaves those branch-days with no rollup (`research/80` §6 _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R26] GR-011. Feed run (TCR) — Tier A nightly or B every 5–15 min (iQ Mongo), Tier C continuous (iQ Kafka) — iQ `s4_sync_cfm_*` copies or `s4-sync-table` stream — `stg.link_*`, `cash.*`, `health.*`; location rollups once per run _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R27] GR-012. Feed run (ATM) — Hourly with a ~3-day `LoadDate` window; nightly with a ~45-day window; orders by `UpdatedOn` watermark — CashManagementDB base tables (+ order history, contract tariffs) — `stg.cm_*`, `cash.*`; location rollups once per run _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R28] GR-013. Freshness monitor — Hourly — Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run — Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R29] GR-014. Reconciliation sweep — Nightly — `ingest.reconciliation` over the last 45 days; rollups vs `v_device_rollup` — Alarms on unexplained breaks (§5.3), rollup parity breaks (and rewrites the rollups of those pairs), and `unlinked_coin` quarantine rows by age _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R30] GR-015. Freshness and configuration — Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-016. only `ApprovalStatus` 2 (Approved) and 4 (Approved/Updated) feed facts; pending rows are staged and promoted when approved; rejected rows never feed facts. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R32] GR-017. A batch is therefore processed at least once: ci-ingest writes each tenant's rows in that tenant's own transaction, and only when every tenant write of the batch has committed does it advance the checkpoint (fenced, §14.2). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R33] GR-018. An upsert ignores a row whose `source_seq` is older than the stored one. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R34] GR-019. When the day's rows are staged again it is recomputed and reconciled. - **Recompute only complete days.** A touched `(device, business_date)` is recomputed only if all of that day's source rows are still in staging; otherwise the change is logged, the day counted in `days_skipped_partial` and a backfill requested (above). - **Rollups on every feed path.** iQ (TCR), Cash Optimizer and EJ runs each end with the location-rollup step for the (branch or site, business_date) pairs they touched (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R35] GR-020. An allowlisted field missing or retyped stops the feed for that source instance only. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.4 Source changes and format migrations)_
- [R36] GR-021. ingest.reconciliation (run_id, tenant_id, business_date, _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- [R37] GR-022. Device, transaction, order and error data — TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source — iQ feed agreement (Q3); ATM transaction counts (Q4) — `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`, `products/cash-intelligence/integrations/freshness-options.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- [R38] GR-024. ci-ingest: CO batch interface (§5.5) — `POST /connector/v1/batches` and `GET /connector/v1/health`: token check, connector registration, tenant from the token only, shape check, idempotent storage in `ingest_connector_run` and `ingest_connector_batch` — `services/ci-ingest/.../ConnectorRoute.kt`, `ConnectorBatches.kt` — Built (transport only; stored batches are not staged, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R39] GR-025. P6 — **Idempotent, source-keyed ingestion.** Every ingested row has a natural key `(source_instance_id, source_table, source_pk)`. Source identities are per database, not global (Link `cfm_journal.id`, CO `TenantId = 100` everywhere). Replays upsert. Never key on payload hash — `research/60` C3, C13 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R40] GR-026. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R41] GR-027. **ci-ingest** — EKS, continuous — Reads iQ and receives CO/EJ extracts; stages, normalizes, writes current state and history into each tenant's database; reconciles; runs the rule evaluator on every change — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- [R42] GR-028. CON --> STG --> N1 _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R43] GR-029. CON->>CON: route each row to its tenant database (iQ client, CO tenant). Unknown source key - hold, never default _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R44] GR-030. CON->>STG: write ingest.reconciliation (source totals vs CI totals per touched day) _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R45] GR-032. **`is_complete`** is a CI rule, since no source signals "all rows landed": 1 when no reconciliation break is open for the device-day, **no quarantined row of the device-day is unresolved** (§5.3), **and** every feed serving _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R46] GR-034. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_

Related to this feature, not this feature's own source:
- [R47] GR-023. When the data platform delivers, real ingested data replaces the seed in the same tables, so nothing above the database changes. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — Cash Intelligence — seed data for development and tests)_
- [R48] GR-031. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R49] GR-033. `Current values carry 'asOf' and 'basis' (§4); figures computed from settings carry 'configVersion' (§10.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

Decision checklist:
- [R50] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Data source: settled by GR-002, GR-006, GR-008, GR-010, GR-013, GR-014, GR-015, GR-018, GR-019, GR-021, GR-024, GR-025, GR-026, GR-032, GR-034.
- [R52] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- [R54] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R56] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R57] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R58] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R59] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R60] `products/cash-intelligence/data/device-health.md` (8. Device health (BAP-21, BAP-85))
- [R61] `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` (Cash Intelligence — seed data for development and tests > 3. What each set fills)
- [R62] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Dashboard)
- [R63] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R64] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)

Golden Repo questions, conflicts and decisions:
- [R65] [BLOCKING] Question: The iQ feed agreement (Kafka topic, key, deletes, reference tables) and contract tests remain open dependencies (DEP-007).
- [R66] [BLOCKING] Question: Cash Optimizer schema-change notice, CO versions in the field, contract tests and the ATM bill-acceptor fill source remain open (DEP-008).

Decisions needed before coding (not blocking):
- [R67] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R68] Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: The definition of "basis" recorded with each current value, and the format of the as-of time, are not specified; confirm details.
- [R69] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R70] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Confirm which ingestion interfaces and contract behavior are required for Cash Optimizer/EJ and iQ; the story names the sources but specifies no request, response, error, or payload behavior.
- [R71] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R72] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R73] SQ-001. Which testable acceptance criteria apply to ingestion from Cash Optimizer/EJ and iQ, staging, and reconciliation? The story provides none.
- [R74] SQ-002. The reference data against which ingested data is reconciled, the reconciliation rules, and whether failing records are rejected versus flagged are not specified; confirm details.
- [R75] SQ-003. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R76] SQ-004. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R77] SQ-005. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R78] SQ-006. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R79] SQ-007. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
