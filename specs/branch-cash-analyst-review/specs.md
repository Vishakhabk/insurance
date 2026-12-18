# Feature: As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature lets a user review historical end-of-day balances and replenishment history for a selected scope and date range, with drill-down from region to branch to device. See Functional Requirements for the behavioral obligations (acceptance:ASTRA-5768:1 through acceptance:ASTRA-5768:5).

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 33 verified Golden Repo statement(s) (GR-001 to GR-033).

## Scope

Non-normative context: the title mentions historical end-of-day balances and replenishment history by device.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (named in the user-story title only): branch cash analyst.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-022. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-023. A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story goal (non-normative context): review historical end-of-day balances and replenishment history in order to understand past cash movement by device. No acceptance-backed intent beyond this is stated.

## UI Design & Interaction Contract

- • Users can view historical end-of-day balances for a selected scope and date range. _(FR-001; Source: acceptance:ASTRA-5768:1)_
- • Users can view replenishment history for a selected scope and date range. _(FR-002; Source: acceptance:ASTRA-5768:2)_
- • Users can drill from region to branch to device within the historical views. _(FR-004; Source: acceptance:ASTRA-5768:4)_
- • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications. _(FR-005; Source: acceptance:ASTRA-5768:5)_

From the Golden Repo:
- GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-013. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart; `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-014. The chart is hidden when the selected range is a single day. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-015. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-017. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-018. The scope switcher displays a count at each level. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-019. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-021. All panels (summary cards, chart, and table) react to the selected scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)_

Related to this feature, not this feature's own source:
- GR-010. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-012. One line is shown per region, branch, or device depending on the current drill level. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-016. Drill-down is performed via the scope switcher for region and branch. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-020. Region and branch are selected via the scope switcher; a device is selected by clicking a table row. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)_
- GR-025. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Overview - Historical EOD Widget)_

## API Contract

The API inventory obligation is stated once under Functional Requirements (acceptance:ASTRA-5768:5).

From the Golden Repo:
- GR-026. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-027. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-028. The OpenAPI file defines GET /eod/denominations returning a denomination breakdown by date for a level, location, device type and from/to period. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-029. The OpenAPI file defines GET /eod/export with a required format of csv or audit-report, streamed and logged by an export audit row. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-033. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-031. Drill-down and filters — `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-003. **Loads**: CO manual loads link to an order by `CashOrderId` (`source_fk`); EJ auto-loads link by the stored _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-004. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-005. Load/unload is replenishment, not usage. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-007. Trend charts mark days where `reporting_device_count < device_count` (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-008. quarantined, or there is none, the dispensed and deposited columns are **NULL**, not 0, and `flow_missing_reason` says why (decision G). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

Related to this feature, not this feature's own source:
- GR-006. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch; positioning and counted separately ("n days incomplete"). Trend charts mark days where `reporting_device_count < device_count` (§7.3a). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

## Data Model & Validation

From the Golden Repo:
- GR-001. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-002. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_

## Functional Requirements

- [FR1] FR-001. • Users can view historical end-of-day balances for a selected scope and date range _(Source: acceptance:ASTRA-5768:1)_
  - GR-032. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • Users can view replenishment history for a selected scope and date range _(Source: acceptance:ASTRA-5768:2)_
- [FR3] FR-003. • Results include only data for regions, branches and devices the user is authorized to see _(Source: acceptance:ASTRA-5768:3)_
  - GR-030. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • Users can drill from region to branch to device within the historical views _(Source: acceptance:ASTRA-5768:4)_
- [FR5] FR-005. • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications _(Source: acceptance:ASTRA-5768:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-009. §7 — Cash facts — `products/cash-intelligence/data/cash-facts.md` _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- GR-024. If a Service Provider has no serviced models, they see no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-002, GR-003, GR-007, GR-008, GR-026, GR-027, GR-028, GR-029, GR-030.
- Display formatting: **Decision needed** (GR-013 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Users can view historical end-of-day balances for a selected scope and date range
**Verify:** • Users can view historical end-of-day balances for a selected scope and date range.

### Scenario 2: [FR-002] • Users can view replenishment history for a selected scope and date range
**Verify:** • Users can view replenishment history for a selected scope and date range.

### Scenario 3: [FR-003] • Results include only data for regions, branches and devices the user is authorized to see
**Verify:** • Results include only data for regions, branches and devices the user is authorized to see.

### Scenario 4: [FR-004] • Users can drill from region to branch to device within the historical views
**Verify:** • Users can drill from region to branch to device within the historical views.

### Scenario 5: [FR-005] • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications
**Verify:** • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications.

```gherkin
Feature: As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device

  Scenario: FR-001 • Users can view historical end-of-day balances for a selected scope and date range
    Then • Users can view historical end-of-day balances for a selected scope and date range

  Scenario: FR-002 • Users can view replenishment history for a selected scope and date range
    Then • Users can view replenishment history for a selected scope and date range

  Scenario: FR-003 • Results include only data for regions, branches and devices the user is authorized to see
    Then • Results include only data for regions, branches and devices the user is authorized to see

  Scenario: FR-004 • Users can drill from region to branch to device within the historical views
    Then • Users can drill from region to branch to device within the historical views

  Scenario: FR-005 • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications
    Then • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5768:1 | Scenario 1 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-001. |
| FR-002 | acceptance:ASTRA-5768:2 | Scenario 2 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-002. |
| FR-003 | acceptance:ASTRA-5768:3 | Scenario 3 | Verify that • Results include only data for regions, branches and devices the user is authorized to see. |
| FR-004 | acceptance:ASTRA-5768:4 | Scenario 4 | Verify that • Users can drill from region to branch to device within the historical views. |
| FR-005 | acceptance:ASTRA-5768:5 | Scenario 5 | Verify that • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications. |
| GR-001..GR-033 | 33 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. (related page, does not block this feature) Question: Open question source OQ-012: whether the branch cash analyst persona is a distinct role or a label for Admin/User. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-013 state part of it; decimals or rounding is not stated).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What should be displayed when a device-day has incomplete data or no replenishment (empty or missing-data states)?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What date range, granularity and filters should the historical review support?
- SQ-002. What end-of-day balance and replenishment fields must be shown per device?
- SQ-003. What entities or data sources back historical end-of-day balances and replenishment history?
- SQ-004. What date-range limits, defaults, and validation apply?

## Source References

- feature:430581 — feature: As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device
- story:ASTRA-5768 — story: As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device
- acceptance:ASTRA-5768:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5768:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5768:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5768:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5768:5 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 31 verdict(s) logged; changed: 2 statement(s) moved to related; 6 suggestion(s) dropped.
