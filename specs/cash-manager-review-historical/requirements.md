## Functional Acceptance Criteria

Non-normative user-story context (story:ASTRA-5785): a cash manager wants to review historical end-of-day balances and replenishment in order to understand cash movement over time. The story narrative lists current device inventory with an as-of time, historic end-of-day balances over a selectable period, ATM cash replenishment history, and CSV export of displayed data with scope and period metadata. These are narrative context, not verified acceptance criteria.

**Open Questions**
- [R1] acceptance:ASTRA-5785:1: • System shows current device inventory with its as-of time and basis _(FR-001)_
- [R2] acceptance:ASTRA-5785:2: • System shows historic end-of-day balances for the selected scope and period _(FR-002)_
- [R3] acceptance:ASTRA-5785:3: • System shows replenishment history for ATMs within the selected scope _(FR-003)_
- [R4] acceptance:ASTRA-5785:4: • System exports the displayed data to CSV including scope and period metadata _(FR-004)_
- [R5] acceptance:ASTRA-5785:5: • System omits devices and locations outside the user's scope from every view and export _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:430942 — Feature: "As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time" (New). Parent epic: ASTRA-5780 "Scoped cash and device visibility" (work item 430937). Selection root: 430942.
- [R7] Behavioral acceptance source-point IDs: none.
- [R8] Reference-only acceptance source-point IDs: none.
- [R9] Structural context acceptance source-point IDs: none.

- [R10] Out of scope per the story description: cash order creation, covered by separate work.

- [R11] acceptance:ASTRA-5785:1 → parent story:ASTRA-5785 (story ID 430942)
- [R12] acceptance:ASTRA-5785:2 → parent story:ASTRA-5785 (story ID 430942)
- [R13] acceptance:ASTRA-5785:3 → parent story:ASTRA-5785 (story ID 430942)
- [R14] acceptance:ASTRA-5785:4 → parent story:ASTRA-5785 (story ID 430942)
- [R15] acceptance:ASTRA-5785:5 → parent story:ASTRA-5785 (story ID 430942)

## Assumptions

- [R16] Non-normative user-story context: the primary persona is a cash manager, whose stated goal is to review historical end-of-day balances and replenishment in order to understand cash movement over time. This establishes no permissions or verified behavior.
- [R17] These are configuration, not backlog source evidence.
- [R18] The story's narrative description is treated as non-normative context only.

## Notes

## Golden Repo Statements

- [R19] GR-006. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R20] GR-007. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R21] GR-010. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R22] GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- [R23] GR-012. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- [R24] GR-014. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R25] GR-015. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R26] GR-016. Freshness and configuration — Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R27] GR-017. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R28] GR-018. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R29] GR-019. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R30] GR-020. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-021. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R32] GR-022. Historical EOD inventory — `/cash/position/history` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R33] GR-023. ATM cash replenish history — `/cash/position/replenish` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R34] GR-024. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R35] GR-025. Period presets with Custom start/end date pickers (presets vary by page; see per-area requirement files). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R36] GR-026. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R37] GR-027. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R38] GR-030. Historic EOD Inventory (`HEOD`) — `cash_inventory_snapshot` — iQ start inventory, CO balances, EOD job — `small` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [R39] GR-031. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- [R40] GR-001. The Golden Repo API contract describes a Historic EOD Inventory denomination breakdown endpoint (GET /eod/denominations) reading cash.inventory_snapshot_line and cash.location_daily_denom, scoped by level, location, device type and date range. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R41] GR-002. The Golden Repo API contract describes an End of Day export endpoint (GET /eod/export) with format csv or audit-report, logged by an export audit row; this is reference guidance and not part of this feature's blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R42] GR-003. The Golden Repo API contract describes an ATM Cash Replenish History summary endpoint (GET /replenish-history/summary) classifying orders against the device's replenish schedule and excluding rejected and superseded orders. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R43] GR-004. The Golden Repo API contract describes a replenishment chart endpoint (GET /replenish-history/chart) returning a daily series of replenishments versus cash orders with the planned series from schedule lines. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R44] GR-005. The Golden Repo API contract describes a flagged ATMs endpoint (GET /replenish-history/flagged) listing ATMs whose unscheduled orders exceed the threshold, default sorted by -unscheduled. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R45] GR-008. Historic EOD Inventory — `location_daily_*` (region/branch, `tcr` + `coin`), `inventory_snapshot*` via `v_device_rollup` (device level, CSV, audit) — Per-level trend, CSV, audit report (export logged by `audit_log_export`) _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R46] GR-009. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R47] GR-013. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-007 — ATM Usage - Export Transactions CSV)_
- [R48] GR-028. EOD CSV — Historic EOD Inventory, "Export to CSV" — `Meridian Bank End of Day Totals Report.csv` — Date, Region, Branch, Device, Type, End of day total, each denomination $100 → $0.01; coin dispensers merged into linked TCR; covers selected date range — `REQ-CI-HEOD-006` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_
- [R49] GR-029. EOD audit report — Historic EOD Inventory, "Download audit report" — Printable, Kinective-branded, titled `{Client} End of Day Totals Report` — Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals — `REQ-CI-HEOD-007` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_

Decision checklist:
- [R50] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Data source: settled by GR-006, GR-007, GR-010, GR-015, GR-016, GR-017, GR-019, GR-020, GR-021, GR-030, GR-031.
- [R52] Display formatting: **Decision needed** (GR-027 state part of it; decimals or rounding is not stated).
- [R53] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R54] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R56] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R57] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R58] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R59] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R60] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R61] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage)
- [R62] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > Architecture open questions (Q1–Q64) > Questions for the KBOP team)
- [R63] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- [R64] `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- [R65] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R66] `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- [R67] `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- [R68] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

Golden Repo questions, conflicts and decisions:
- [R69] [BLOCKING] Question: source OQ-001: CSV export filename convention (client name) is unresolved.

Decisions needed before coding (not blocking):
- [R70] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R71] Decision needed: Display formatting (GR-027 state part of it; decimals or rounding is not stated).
- [R72] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R73] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R74] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R75] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R76] SQ-001. Which historical end-of-day balance views, period selections, and replenishment details are required for the cash manager? The feature title states only the goal of understanding cash movement over time.
- [R77] SQ-002. Which behavioral acceptance criteria apply to this story's key functionality (current inventory with as-of time, historic EOD balances over a selectable period, ATM replenishment history, CSV export with scope and period metadata)? None are supplied as owned behavioral obligations.
- [R78] SQ-003. Which API operations serve current inventory, historic end-of-day balances, ATM replenishment history and CSV export for this feature? Their request, response, and error behavior is not specified in the owned source evidence. (Data source is settled by GR-006, GR-007, GR-010, GR-015, GR-016, GR-017, GR-019, GR-020, GR-021, GR-030, GR-031)
- [R79] SQ-004. How is the "basis" of the as-of time for current device inventory defined, and what values can it take? The owned acceptance text does not specify it.
