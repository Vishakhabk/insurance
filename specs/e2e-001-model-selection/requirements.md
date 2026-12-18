## Functional Acceptance Criteria

Non-normative context (title only, not a requirement): the feature title names a model selection change from A to B that rebuilds a device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display.

**Open Questions**

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

- [R1] Open Question: Confirm whether accessibility, tenant isolation (TEN-B data untouched) and no-staleness-removal expectations should be formalized as non-functional acceptance criteria.

## Traceability

- [R2] feature:430108 — Feature "E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display" (State: New; description empty). Covered as source context only; it contributes no behavioral acceptance obligations.
- [R3] ApiOperations none.

- [R4] Source context (non-normative narrative): the story describes a baseline recording, a same-model newer run overwrite with no rebuild, a selection change from model A to B, a rebuild from model B's run 6001, a later model A run 5003 not overriding the selection, and TEN-B DEV-2001 remaining untouched.

## Assumptions

- [R5] No behavior is assumed beyond the owned source evidence.
- [R6] These are configuration, not backlog source evidence.
- [R7] No requirements are asserted beyond what the owned source evidence supports; story narrative is treated as non-normative context.

## Notes

- [R8] Open Questions are recorded in the sections above and should be resolved before the story's test steps are promoted to normative acceptance criteria.

## Golden Repo Statements

- [R9] GR-001. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R10] GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R11] GR-003. No scope rows means no data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R12] GR-004. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R13] GR-005. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R14] GR-007. R1 has one model per family, so the newest run is the selected model's; a model-selection change (R2) must rebuild the split from the newly selected model's run. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R15] GR-008. The split therefore never disappears for a stale run. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R16] GR-009. A current run older than `forecast_stale_days` raises the stale-forecast alarm. _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R17] GR-010. **Current denomination split**: `device_forecast_denom_current` holds the denomination rows of each device's current run (the current forecast's run: the selected model's) and is overwritten when a newer run of that model succeeds for the device (a small, unpartitioned table). _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R18] GR-011. fcst.model_selection(tenant_id, device_family VARCHAR(8), model_id, effective_from DATE, PRIMARY KEY (tenant_id, device_family, effective_from)) _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R19] GR-012. fcst.device_forecast_denom_current (tenant_id, device_id, forecast_date, denomination_id, run_id, dispense_count, deposit_count INT, PRIMARY KEY (tenant_id, device_id, forecast_date, denomination_id)) _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R20] GR-013. fcst.run (run_id BIGINT PK, tenant_id, model_id, _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R21] GR-014. fcst.device_forecast_denom (tenant_id, run_month DATE, run_id, device_id, forecast_date, denomination_id, dispense_count, deposit_count INT, amount_residual DECIMAL(19,4) NULL, _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R22] GR-015. **Current forecast**: for a device on a business day, the latest succeeded run of the model selected for the device's family on that day (and, for ATMs, of the device type's partition). _(Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- [R23] GR-016. Freshness monitor — Hourly — Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run — Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

Related to this feature, not this feature's own source:
- [R24] GR-006. §9 — Forecasting — `products/cash-intelligence/data/forecasting.md` _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- [R25] GR-017. Order recommendation (BAP-70/71) — predicted usage over the period; denomination split from `device_forecast_denom_current` per §9.3 _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_

Decision checklist:
- [R26] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R27] Data source: settled by GR-001, GR-002, GR-009, GR-010, GR-011, GR-012, GR-013, GR-014, GR-016.
- [R28] Display formatting: settled by GR-005, GR-014.
- [R29] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Device Health).
- [R30] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R31] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R33] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R34] `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` (Delivery model — how requirements, BRDs, backlog and specs relate > 2. Astra settings for this project)
- [R35] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R36] `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` (2. Three clickable cards act as tabs, each showing a count: > REQ-CI-TDH-005 — TCR Device Health - Log Service Record)
- [R37] `products/cash-intelligence/data/data-processing-flow.md` (4. Core tables:)
- [R38] `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` (Delivery model — how requirements, BRDs, backlog and specs relate > 3. Release 1 structure)
- [R39] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R40] `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` (Testing with the harness — guide for specs and test cases > 5. Ingestion: the simulators and their manifests)
- [R41] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R42] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R43] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

Decisions needed before coding (not blocking):
- [R44] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R45] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R46] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R47] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: Open Question: The story `story:ASTRA-5752` describes a model A to model B selection change for DEV-1001 (TEN-A / ATM), but no behavioral acceptance obligations were extracted for this feature. Confirm which behavioral acceptance obligations (rebuild, non-empty split, no model A rows, no staleness removal, tenant isolation) should become normative requirements.
- [R48] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R49] SQ-001. What are the acceptance criteria for rebuilding the device's current denomination split when the selected model changes from A to B (including what "no gap" and "no staleness removal" mean in testable terms)?
- [R50] SQ-002. What specific accessibility criteria apply to the display of the denomination split (standard, level, and verification method)?
- [R51] SQ-003. Open Question: Confirm whether the keyboard/screen reader expectations in the story test steps (accessible region name, reading order, focus order, no keyboard trap) are required UI acceptance criteria.
- [R52] SQ-004. Which API operation(s), if any, perform or expose the model selection change and the rebuilt denomination split, and what are their request, response, and error behaviors? (Data source is settled by GR-001, GR-002, GR-009, GR-010, GR-011, GR-012, GR-013, GR-014, GR-016)
- [R53] SQ-005. What does tenant isolation require for this feature beyond the title mention?
