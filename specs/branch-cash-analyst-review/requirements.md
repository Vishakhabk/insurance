## Functional Acceptance Criteria

Non-normative story context (not an obligation): the story's stated goal is for a branch cash analyst to review historical end-of-day balances and replenishment history so they can understand past cash movement by device.

**Open Questions**
- [R1] acceptance:ASTRA-5768:1: • Users can view historical end-of-day balances for a selected scope and date range _(FR-001)_
- [R2] acceptance:ASTRA-5768:2: • Users can view replenishment history for a selected scope and date range _(FR-002)_
- [R3] acceptance:ASTRA-5768:3: • Results include only data for regions, branches and devices the user is authorized to see _(FR-003)_
- [R4] acceptance:ASTRA-5768:4: • Users can drill from region to branch to device within the historical views _(FR-004)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**
- [R5] acceptance:ASTRA-5768:5: • The API inventory lists the historical end-of-day and replenishment endpoints with links to their approved OpenAPI specifications _(FR-005)_

## Business Logic and Data Acceptance Criteria

Not specified in the source.

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R6] Blueprint apiOperations: none extracted. Blueprint entities: none extracted.
- [R7] Behavioral acceptance source-point IDs: none. Reference-only acceptance IDs: none. Structural context acceptance IDs: none.

| Source point | Covered in |
|---|---|
| acceptance:ASTRA-5768:1 | Functional Acceptance Criteria |
| acceptance:ASTRA-5768:2 | Functional Acceptance Criteria |
| acceptance:ASTRA-5768:3 | Functional Acceptance Criteria |
| acceptance:ASTRA-5768:4 | Functional Acceptance Criteria |
| acceptance:ASTRA-5768:5 | API and Integration Acceptance Criteria |

Parent story: story:ASTRA-5768 (Story ID 430581).

## Assumptions

- [R8] Golden Repo guidance chunks are reference material only and do not establish requirements for this feature.
- [R9] These are configuration, not source evidence.
- [R10] The story's primary persona is a branch cash analyst (user-story context only; no permissions are established by the persona itself).

## Notes

## Golden Repo Statements

- [R11] GR-001. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- [R12] GR-002. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R13] GR-003. **Loads**: CO manual loads link to an order by `CashOrderId` (`source_fk`); EJ auto-loads link by the stored _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R14] GR-004. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R15] GR-005. Load/unload is replenishment, not usage. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R16] GR-007. Trend charts mark days where `reporting_device_count < device_count` (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R17] GR-008. quarantined, or there is none, the dispensed and deposited columns are **NULL**, not 0, and `flow_missing_reason` says why (decision G). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R18] GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- [R19] GR-013. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart; `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- [R20] GR-014. The chart is hidden when the selected range is a single day. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- [R21] GR-015. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- [R22] GR-017. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- [R23] GR-018. The scope switcher displays a count at each level. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- [R24] GR-019. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- [R25] GR-021. All panels (summary cards, chart, and table) react to the selected scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)_
- [R26] GR-026. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R27] GR-027. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R28] GR-028. The OpenAPI file defines GET /eod/denominations returning a denomination breakdown by date for a level, location, device type and from/to period. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R29] GR-029. The OpenAPI file defines GET /eod/export with a required format of csv or audit-report, streamed and logged by an export audit row. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R30] GR-030. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-032. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R32] GR-033. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R33] GR-006. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch; positioning and counted separately ("n days incomplete"). Trend charts mark days where `reporting_device_count < device_count` (§7.3a). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R34] GR-009. §7 — Cash facts — `products/cash-intelligence/data/cash-facts.md` _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- [R35] GR-010. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R36] GR-012. One line is shown per region, branch, or device depending on the current drill level. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- [R37] GR-016. Drill-down is performed via the scope switcher for region and branch. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- [R38] GR-020. Region and branch are selected via the scope switcher; a device is selected by clicking a table row. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)_
- [R39] GR-022. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R40] GR-023. A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R41] GR-024. If a Service Provider has no serviced models, they see no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R42] GR-025. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Overview - Historical EOD Widget)_
- [R43] GR-031. Drill-down and filters — `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decision checklist:
- [R44] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Data source: settled by GR-001, GR-002, GR-003, GR-007, GR-008, GR-026, GR-027, GR-028, GR-029, GR-030.
- [R46] Display formatting: **Decision needed** (GR-013 state part of it; decimals or rounding is not stated).
- [R47] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R48] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R51] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R52] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R53] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R54] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R55] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R56] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R57] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage)
- [R58] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R59] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R60] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

Golden Repo questions, conflicts and decisions:
- [R61] (related page, does not block this feature) Question: Open question source OQ-012: whether the branch cash analyst persona is a distinct role or a label for Admin/User.

Decisions needed before coding (not blocking):
- [R62] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R63] Decision needed: Display formatting (GR-013 state part of it; decimals or rounding is not stated).
- [R64] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R65] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R66] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R67] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R68] SQ-001. What behaviors, filters, date ranges, and per-device breakdowns must the historical end-of-day balance and replenishment history review support?

Open questions resolved by a verified Golden Repo statement:
- [R69] RS-1. Which API operations (if any) serve historical end-of-day balances and replenishment history? — resolved by GR-001, GR-002, GR-003, GR-007, GR-008, GR-026, GR-027, GR-028, GR-029, GR-030: GR-001: cash.inventory_snapshot (tenant_id, device_id, business_date DATE, GR-002: `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). GR-003: **Loads**: CO manual loads link to an order by `CashOrderId` (`source_fk`); EJ auto-loads link by the stored
