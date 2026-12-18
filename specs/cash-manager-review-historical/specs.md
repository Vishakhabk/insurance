# Feature: As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is titled: "As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time". This is user-story context only (non-normative). It belongs to the epic "Scoped cash and device visibility" (ASTRA-5780).

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 31 verified Golden Repo statement(s) (GR-001 to GR-031).

## Scope

Story-level key functionality (non-normative, from the story description):
- Current device inventory with as-of time
- Historic end-of-day balances over a selectable period
- ATM cash replenishment history
- CSV export of the displayed data with scope and period metadata

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Cash manager.

## Feature Development Intent

User-story context (non-normative): a cash manager wants to review historical end-of-day balances and replenishment in order to understand cash movement over time. No acceptance-backed behavior supports further detail.

## UI Design & Interaction Contract

Open Questions record the unspecified UI details (chart types, columns, drill-down, empty/loading/error states).
- • System shows current device inventory with its as-of time and basis. _(FR-001; Source: acceptance:ASTRA-5785:1)_
- • System shows historic end-of-day balances for the selected scope and period. _(FR-002; Source: acceptance:ASTRA-5785:2)_
- • System shows replenishment history for ATMs within the selected scope. _(FR-003; Source: acceptance:ASTRA-5785:3)_
- • System exports the displayed data to CSV including scope and period metadata. _(FR-004; Source: acceptance:ASTRA-5785:4)_
- • System omits devices and locations outside the user's scope from every view and export. _(FR-005; Source: acceptance:ASTRA-5785:5)_

From the Golden Repo:
- GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-012. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-022. Historical EOD inventory — `/cash/position/history` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-023. ATM cash replenish history — `/cash/position/replenish` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-024. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-025. Period presets with Custom start/end date pickers (presets vary by page; see per-area requirement files). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-026. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-027. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

Related to this feature, not this feature's own source:
- GR-013. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-007 — ATM Usage - Export Transactions CSV)_

## API Contract

From the Golden Repo:
- GR-014. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-019. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-020. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-001. The Golden Repo API contract describes a Historic EOD Inventory denomination breakdown endpoint (GET /eod/denominations) reading cash.inventory_snapshot_line and cash.location_daily_denom, scoped by level, location, device type and date range. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-002. The Golden Repo API contract describes an End of Day export endpoint (GET /eod/export) with format csv or audit-report, logged by an export audit row; this is reference guidance and not part of this feature's blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-003. The Golden Repo API contract describes an ATM Cash Replenish History summary endpoint (GET /replenish-history/summary) classifying orders against the device's replenish schedule and excluding rejected and superseded orders. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-004. The Golden Repo API contract describes a replenishment chart endpoint (GET /replenish-history/chart) returning a daily series of replenishments versus cash orders with the planned series from schedule lines. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-005. The Golden Repo API contract describes a flagged ATMs endpoint (GET /replenish-history/flagged) listing ATMs whose unscheduled orders exceed the threshold, default sorted by -unscheduled. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_

## Business Logic & Rules

Reference context (not requirements): guidance chunks describe that ATM current inventory is the last approved end-of-day with its date shown, and that page queries are scoped to the caller's session user. These are reference material and are not promoted to obligations here.

From the Golden Repo:
- GR-007. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

Related to this feature, not this feature's own source:
- GR-028. EOD CSV — Historic EOD Inventory, "Export to CSV" — `Meridian Bank End of Day Totals Report.csv` — Date, Region, Branch, Device, Type, End of day total, each denomination $100 → $0.01; coin dispensers merged into linked TCR; covers selected date range — `REQ-CI-HEOD-006` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_
- GR-029. EOD audit report — Historic EOD Inventory, "Download audit report" — Printable, Kinective-branded, titled `{Client} End of Day Totals Report` — Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals — `REQ-CI-HEOD-007` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_

## Data Model & Validation

From the Golden Repo:
- GR-006. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-030. Historic EOD Inventory (`HEOD`) — `cash_inventory_snapshot` — iQ start inventory, CO balances, EOD job — `small` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-031. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- GR-008. Historic EOD Inventory — `location_daily_*` (region/branch, `tcr` + `coin`), `inventory_snapshot*` via `v_device_rollup` (device level, CSV, audit) — Per-level trend, CSV, audit report (export logged by `audit_log_export`) _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-009. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • System shows current device inventory with its as-of time and basis _(Source: acceptance:ASTRA-5785:1)_
  - GR-016. Freshness and configuration — Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System shows historic end-of-day balances for the selected scope and period _(Source: acceptance:ASTRA-5785:2)_
  - GR-018. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • System shows replenishment history for ATMs within the selected scope _(Source: acceptance:ASTRA-5785:3)_
- [FR4] FR-004. • System exports the displayed data to CSV including scope and period metadata _(Source: acceptance:ASTRA-5785:4)_
  - GR-017. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR5] FR-005. • System omits devices and locations outside the user's scope from every view and export _(Source: acceptance:ASTRA-5785:5)_
  - GR-015. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-006, GR-007, GR-010, GR-015, GR-016, GR-017, GR-019, GR-020, GR-021, GR-030, GR-031.
- Display formatting: **Decision needed** (GR-027 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > Architecture open questions (Q1–Q64) > Questions for the KBOP team)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System shows current device inventory with its as-of time and basis
**Verify:** • System shows current device inventory with its as-of time and basis.

### Scenario 2: [FR-002] • System shows historic end-of-day balances for the selected scope and period
**Verify:** • System shows historic end-of-day balances for the selected scope and period.

### Scenario 3: [FR-003] • System shows replenishment history for ATMs within the selected scope
**Verify:** • System shows replenishment history for ATMs within the selected scope.

### Scenario 4: [FR-004] • System exports the displayed data to CSV including scope and period metadata
**Verify:** • System exports the displayed data to CSV including scope and period metadata.

### Scenario 5: [FR-005] • System omits devices and locations outside the user's scope from every view and export
**Verify:** • System omits devices and locations outside the user's scope from every view and export.

```gherkin
Feature: As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time

  Scenario: FR-001 • System shows current device inventory with its as-of time and basis
    Then • System shows current device inventory with its as-of time and basis

  Scenario: FR-002 • System shows historic end-of-day balances for the selected scope and period
    Then • System shows historic end-of-day balances for the selected scope and period

  Scenario: FR-003 • System shows replenishment history for ATMs within the selected scope
    Then • System shows replenishment history for ATMs within the selected scope

  Scenario: FR-004 • System exports the displayed data to CSV including scope and period metadata
    Then • System exports the displayed data to CSV including scope and period metadata

  Scenario: FR-005 • System omits devices and locations outside the user's scope from every view and export
    Then • System omits devices and locations outside the user's scope from every view and export
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5785:1 | Scenario 1 | Verify that • System shows current device inventory with its as-of time and basis. |
| FR-002 | acceptance:ASTRA-5785:2 | Scenario 2 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-002. |
| FR-003 | acceptance:ASTRA-5785:3 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5785:4 | Scenario 4 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-004. |
| FR-005 | acceptance:ASTRA-5785:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| GR-001..GR-031 | 31 Golden Repo statements (11 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: source OQ-001: CSV export filename convention (client name) is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-027 state part of it; decimals or rounding is not stated). Suggested wording: What fields and format does the CSV export contain, and how are scope and period metadata represented (including filename)? (Display formatting is only partly settled by GR-027 (decimals or rounding not stated))
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: What permissions or role and branch scoping apply to the cash manager persona?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Are the reference Golden Repo operations (`/eod/denominations`, `/eod/export`, `/replenish-history/summary`, `/replenish-history/chart`, `/replenish-history/flagged`) required by this feature, and with what request, response and error behavior?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What does "replenishment" cover (orders, scheduled versus unscheduled, planned versus actual) and how is it related to balances?
- SQ-002. What are the selectable period options and default period for historic end-of-day balances?
- SQ-003. How is the "as-of time" for current device inventory displayed, and what applies to ATMs versus TCRs?

## Source References

- feature:430942 — feature: As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time
- story:ASTRA-5785 — story: As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time
- acceptance:ASTRA-5785:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5785:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5785:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5785:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5785:5 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 30 verdict(s) logged; changed: 1 settled decision(s) reopened; 1 resolved question(s) reopened; 5 suggestion(s) dropped.
