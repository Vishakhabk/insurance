# Feature: As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is titled "As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash". The backlog provides only the feature title (user-story context, non-normative) under the epic "Scoped cash and device visibility" (ASTRA-5780).

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006, NFR-001) and 49 verified Golden Repo statement(s) (GR-001 to GR-049).

## Scope

In scope: the behaviors defined by acceptance:ASTRA-5786:1 through acceptance:ASTRA-5786:7 (see Functional Requirements).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: analyst (named in the feature title "As an analyst"). This names the persona only; no permissions or behaviors are established by acceptance evidence.
No other source-backed items.

## Feature Development Intent

User-story goal (context only): analyse ATM usage and overstock to spot hotspots, outliers and excess cash (story:ASTRA-5786). Key functionality listed in the story narrative (non-normative): branch transaction-volume map with Low/Medium/High categories; heat map and line chart views with per-day breakdown dialog; Bottom 5% and Top 5% devices by total transactions; overstock analysis by region, branch and device with type and date filters; CSV download of transaction data.

## UI Design & Interaction Contract

- • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend. _(FR-002; Source: acceptance:ASTRA-5786:2)_
- • System lets the user toggle between heat map and line chart views of daily transactions. _(FR-003; Source: acceptance:ASTRA-5786:3)_
- • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected. _(FR-004; Source: acceptance:ASTRA-5786:4)_
- • System lets the user filter overstock analysis by type and date range and drill from region to branch to device. _(FR-005; Source: acceptance:ASTRA-5786:6)_
- • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window. _(NFR-001; Source: acceptance:ASTRA-5786:5)_

From the Golden Repo:
- GR-014. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-016. The user can toggle between Heat map and Line chart views. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-004 — ATM Usage - Line Chart)_
- GR-017. Clicking a point on the line chart opens a dialog for that date. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down)_
- GR-019. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-002 — ATM Usage - Date Range)_
- GR-020. The page includes ATM devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-032. A Device Type pill offers Both, ATMs Only, TCRs Only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-033. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-036. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-039. An area chart plots Start of Day and Dispensed series aggregated per date across the current scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- GR-040. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- GR-047. Overstock analysis — `/cash/position/overstock` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- GR-012. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-015. Marker size and color scale with transaction volume, categorized as Low (navy), Medium (teal), and High (purple), with a legend. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-003 — ATM Usage - Geographic Heat Map)_
- GR-031. The scope switcher drills region to branch to device; clicking a table row drills to that device. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-044. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_

## API Contract

From the Golden Repo:
- GR-001. The architecture's API contract defines GET /atm-usage/heatmap (getAtmUsageHeatmap) returning per-location deposit and dispense buckets, readable by admin and user roles; this endpoint is not admitted in this feature's blueprint apiOperations. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-002. The architecture defines GET /atm-usage/trend (getAtmUsageTrend) returning a daily deposits and dispenses series, with a per-item breakdown when a date is supplied. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-003. The architecture defines GET /atm-usage/rankings (getAtmUsageRankings) returning bottom and top ATMs, with rankedBy of transactions or amount. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-005. The architecture defines GET /overstock/summary (getOverstockSummary) returning overstockedDevices, excessCash, annualCostOfExcessCash and incompleteDays, with cost of funds and insurance rates as query parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-007. The architecture defines GET /overstock/chart (getOverstockChart) returning SOD versus dispensed per day. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-008. The architecture defines GET /overstock/flagged (listOverstockedDevices) returning a sortable flagged devices table, default sort -avgDiscrepancy. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

Related to this feature, not this feature's own source:
- GR-004. The architecture defines GET /atm-usage/export (exportAtmTransactionsCsv) producing an ATM deposit-dispense CSV per day, device and denomination with daily totals and scope/period metadata. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-006. Overstock analysis uses device-level daily SOD and dispensed facts only, excludes coin dispensers, and excludes and counts incomplete device-days. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-009. ATM rankings use transaction count when EJ counts are available, otherwise amount, and report which via rankedBy. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-013. Bottom 5% and Top 5% of devices by total transactions in scope/window; Overview widget shows the 5 least-used devices over the last 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-13 Usage outliers (REQ-CI-AUSE-006, REQ-CI-DASH-009))_
- GR-021. Overstock dispense-exceeds count — 10 — Overstock Analysis _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-022. Overstocked — A device whose effective average discrepancy exceeds the configurable threshold while having exceeded SOD fewer than the dispense-exceeds count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- GR-034. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-035. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-041. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold over the lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-042. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-043. A device projected to run empty before its next scheduled order, or within the days-until-empty threshold, is not flagged, whatever its average discrepancy. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-045. A slider sets the overstock lookback days, ranging 14 to 180. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_
- GR-046. A slider sets the dispense-exceeds count, ranging 1 to 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_

Related to this feature, not this feature's own source:
- GR-018. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-007 — ATM Usage - Export Transactions CSV)_

## Data Model & Validation

From the Golden Repo:
- GR-010. The heatmap reads cash.location_daily_activity and ref.location; trend reads cash.location_daily_activity and cash.device_daily_activity; rankings read cash.device_daily_activity. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-011. Overstock summary and chart read cash.device_daily_activity and cash.inventory_snapshot; flagged devices read cash.device_daily_activity and cfg.rule_assignment. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-024. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-025. ATM Usage — `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo — Heat-map buckets, top/bottom 5% _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-026. Where no EJ feed exists, `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as least used. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-037. Two percentage inputs (cost of funds and insurance) are provided, each defaulting to 5%. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- GR-038. Inputs accept a minimum of 0 and step of 0.25 with a '%' adornment. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- GR-048. Acceptable discrepancy rule — name; acceptable dollar amount; assigned devices — `REQ-CI-SET-005` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-049. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- GR-023. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-027. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

## Functional Requirements

- [FR1] FR-001. • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates _(Source: acceptance:ASTRA-5786:1)_
- [FR2] FR-002. • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend _(Source: acceptance:ASTRA-5786:2)_
- [FR3] FR-003. • System lets the user toggle between heat map and line chart views of daily transactions _(Source: acceptance:ASTRA-5786:3)_
- [FR4] FR-004. • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected _(Source: acceptance:ASTRA-5786:4)_
  - GR-028. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR5] FR-005. • System lets the user filter overstock analysis by type and date range and drill from region to branch to device _(Source: acceptance:ASTRA-5786:6)_
  - GR-029. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR6] FR-006. • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata _(Source: acceptance:ASTRA-5786:7)_

## Non-Functional Requirements

- NFR-001. • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window _(Source: acceptance:ASTRA-5786:5)_
  - GR-030. (§9.3, §16 Q12) while the entered vault totals are stored through `ops_add_vault_entry` (§10.4); ATM Usage ranks by transaction count where the tenant's EJ counts exist and by amount otherwise, and says which (`rankedBy`, §16 Q4); a _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-002, GR-003, GR-005, GR-007, GR-008, GR-010, GR-011, GR-025, GR-026, GR-028, GR-029, GR-030, GR-049.
- Display formatting: **Decision needed** (GR-040, GR-048 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): settled by GR-013, GR-014.

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Introduction)
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis)
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Introduction)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` (1. The page displays three summary cards: > REQ-CI-COM-005 — Cash Order Management - ATM Bill Acceptor Status)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates
**Verify:** • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates.

### Scenario 2: [FR-002] • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend
**Verify:** • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend.

### Scenario 3: [FR-003] • System lets the user toggle between heat map and line chart views of daily transactions
**Verify:** • System lets the user toggle between heat map and line chart views of daily transactions.

### Scenario 4: [FR-004] • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected
**Verify:** • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected.

### Scenario 5: [FR-005] • System lets the user filter overstock analysis by type and date range and drill from region to branch to device
**Verify:** • System lets the user filter overstock analysis by type and date range and drill from region to branch to device.

### Scenario 6: [FR-006] • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata
**Verify:** • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata.

### Scenario 7: [NFR-001] • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window
**Verify:** • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window.

```gherkin
Feature: As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash

  Scenario: FR-001 • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates
    Then • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates

  Scenario: FR-002 • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend
    Then • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend

  Scenario: FR-003 • System lets the user toggle between heat map and line chart views of daily transactions
    Then • System lets the user toggle between heat map and line chart views of daily transactions

  Scenario: FR-004 • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected
    Then • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected

  Scenario: FR-005 • System lets the user filter overstock analysis by type and date range and drill from region to branch to device
    Then • System lets the user filter overstock analysis by type and date range and drill from region to branch to device

  Scenario: FR-006 • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata
    Then • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata

  Scenario: NFR-001 • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window
    Then • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5786:1 | Scenario 1 | Verify that • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates. |
| FR-002 | acceptance:ASTRA-5786:2 | Scenario 2 | Verify that • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend. |
| FR-003 | acceptance:ASTRA-5786:3 | Scenario 3 | Verify that • System lets the user toggle between heat map and line chart views of daily transactions. |
| FR-004 | acceptance:ASTRA-5786:4 | Scenario 4 | Verify that • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected. |
| FR-005 | acceptance:ASTRA-5786:6 | Scenario 5 | Verify that • System lets the user filter overstock analysis by type and date range and drill from region to branch to device. |
| FR-006 | acceptance:ASTRA-5786:7 | Scenario 6 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-006. |
| NFR-001 | acceptance:ASTRA-5786:5 | Scenario 7 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for NFR-001. |
| GR-001..GR-049 | 49 Golden Repo statements (13 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question: whether the overstock_lookback_days setting or the page period drives the overstock flag (architecture Q40). _(Golden Repo: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- OQ-002. [BLOCKING] Question: Device scope of the usage widget (non-coin-dispenser devices) differs from the ATM Usage page (ATM devices only); recorded as source OQ-003 in guidance. _(Golden Repo: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Overview widgets (seven, per REQ-CI-DASH-001/-002))_
- OQ-003. [BLOCKING] Question: source OQ-025: whether overstock flagging uses the page's period or the configurable 90-day lookback is unresolved in the guidance. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: source OQ-001: CSV export file naming (client name versus placeholder) is unresolved, which affects the ATM usage transactions export. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-040, GR-048 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which permissions and roles apply to the analyst for ATM usage, overstock analysis and CSV export? No acceptance evidence defines them.
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which volume thresholds define Low, Medium and High transaction volume for branch map markers?
- SQ-002. How are CSV export files named, and is the client name a placeholder (guidance OQ-001)?
- SQ-003. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:430943 — feature: As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash
- story:ASTRA-5786 — story: As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash
- acceptance:ASTRA-5786:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5786:7 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/glossary.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 56 verdict(s) logged; changed: 1 statement(s) moved to related; 8 suggestion(s) dropped.
