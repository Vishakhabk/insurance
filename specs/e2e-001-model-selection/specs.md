# Feature: E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 17 verified Golden Repo statement(s) (GR-001 to GR-017).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

No actor-to-permission mapping is established by backlog acceptance evidence.

## Feature Development Intent

Deliver the source-backed obligations for E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display.

## UI Design & Interaction Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-017. Order recommendation (BAP-70/71) — predicted usage over the period; denomination split from `device_forecast_denom_current` per §9.3 _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_

## API Contract

From the Golden Repo:
- GR-001. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-005. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. No scope rows means no data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-007. R1 has one model per family, so the newest run is the selected model's; a model-selection change (R2) must rebuild the split from the newly selected model's run. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-008. The split therefore never disappears for a stale run. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-009. A current run older than `forecast_stale_days` raises the stale-forecast alarm. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-015. **Current forecast**: for a device on a business day, the latest succeeded run of the model selected for the device's family on that day (and, for ATMs, of the device type's partition). _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-016. Freshness monitor — Hourly — Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run — Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Data Model & Validation

- Source-extracted entity: `A`.
- Source-extracted entity: `B`.
- Fields, relationships, storage technology, and validation details remain unspecified unless stated by a numbered requirement.

From the Golden Repo:
- GR-010. **Current denomination split**: `device_forecast_denom_current` holds the denomination rows of each device's current run (the current forecast's run: the selected model's) and is overwritten when a newer run of that model succeeds for the device (a small, unpartitioned table). _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-011. fcst.model_selection(tenant_id, device_family VARCHAR(8), model_id, effective_from DATE, PRIMARY KEY (tenant_id, device_family, effective_from)) _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-012. fcst.device_forecast_denom_current (tenant_id, device_id, forecast_date, denomination_id, run_id, dispense_count, deposit_count INT, PRIMARY KEY (tenant_id, device_id, forecast_date, denomination_id)) _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-013. fcst.run (run_id BIGINT PK, tenant_id, model_id, _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-014. fcst.device_forecast_denom (tenant_id, run_month DATE, run_id, device_id, forecast_date, denomination_id, dispense_count, deposit_count INT, amount_residual DECIMAL(19,4) NULL, _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_

## Functional Requirements

Not specified in the source.

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-004. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

Related to this feature, not this feature's own source:
- GR-006. §9 — Forecasting — `products/cash-intelligence/data/forecasting.md` _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-002, GR-009, GR-010, GR-011, GR-012, GR-013, GR-014, GR-016.
- Display formatting: settled by GR-005, GR-014.
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Device Health).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` (Delivery model — how requirements, BRDs, backlog and specs relate > 2. Astra settings for this project)
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` (2. Three clickable cards act as tabs, each showing a count: > REQ-CI-TDH-005 — TCR Device Health - Log Service Record)
- `products/cash-intelligence/data/data-processing-flow.md` (4. Core tables:)
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` (Delivery model — how requirements, BRDs, backlog and specs relate > 3. Release 1 structure)
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` (Testing with the harness — guide for specs and test cases > 5. Ingestion: the simulators and their manifests)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

## Acceptance Scenarios

Not specified in the source.

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| GR-001..GR-017 | 17 Golden Repo statements (5 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How do the blueprint entities `A` and `B` map to model records (for example `fcst.model` rows), and which run ids (5001, 5002, 5003, 6001) are fixed test fixtures?
- SQ-002. Is there a source requirement that a later model A run (run 5003) must not override the selection, and where is it specified?
- SQ-003. What is the configured value of `forecast_stale_days` used for the staleness check?

## Source References

- feature:430108 — feature: E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display
- story:ASTRA-5752 — story: E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `products/cash-intelligence/data/forecasting.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 20 verdict(s) logged, 1 ignored (invalid entry); changed: 1 statement(s) moved to related; 1 resolved question(s) reopened; 1 suggestion(s) dropped.
