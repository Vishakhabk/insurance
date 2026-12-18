## Functional Acceptance Criteria

Non-normative user-story context (not a verified obligation): an analyst wants to analyse ATM usage and overstock to spot hotspots, outliers and excess cash. The story's key functionality list (branch transaction-volume map with Low/Medium/High categories, heat map and line chart trend views with per-day breakdown dialog, Bottom 5% and Top 5% devices by total transactions, overstock analysis by region/branch/device with type and date filters, CSV download of transaction data) is narrative only and is not promoted to acceptance criteria.

Each criterion below states one behavioral acceptance obligation for story ASTRA-5786 exactly once.

- [R1] acceptance:ASTRA-5786:1: • System offers period presets of 30, 60, 90, 120 and 180 days defaulting to 90, plus custom start and end dates _(FR-001)_
- [R2] acceptance:ASTRA-5786:2: • System shows a map marker per branch sized and coloured by Low, Medium or High transaction volume with a legend _(FR-002)_
- [R3] acceptance:ASTRA-5786:3: • System lets the user toggle between heat map and line chart views of daily transactions _(FR-003)_
- [R4] acceptance:ASTRA-5786:4: • System opens a per-day breakdown of deposits, dispenses and total when a chart point is selected _(FR-004)_
- [R5] acceptance:ASTRA-5786:5: • System lists the bottom 5% and top 5% devices by total transactions within the current scope and window _(NFR-001)_
- [R6] acceptance:ASTRA-5786:6: • System lets the user filter overstock analysis by type and date range and drill from region to branch to device _(FR-005)_
- [R7] acceptance:ASTRA-5786:7: • System exports transaction data to CSV with per-day, device and denomination values and scope and period metadata _(FR-006)_

**Open Questions**

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R8] feature:430943 — Feature "As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash" (state: New). Source epic: 430937 "Scoped cash and device visibility" (ASTRA-5780). Selected work item IDs: 430935, 430936, 430937, 430943.
- [R9] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R10] Behavioral acceptance source-point IDs: none.
- [R11] Reference-only acceptance source-point IDs: none.
- [R12] Structural context acceptance source-point IDs: none.
- [R13] Story states out of scope: TCR usage health, handled separately (non-normative narrative context).

All seven behavioral obligations trace to parent story:ASTRA-5786 (story ID 430943), .

- [R14] acceptance:ASTRA-5786:1 → period presets and custom dates
- [R15] acceptance:ASTRA-5786:2 → branch map markers and legend
- [R16] acceptance:ASTRA-5786:3 → heat map / line chart toggle
- [R17] acceptance:ASTRA-5786:4 → per-day breakdown on chart point selection
- [R18] acceptance:ASTRA-5786:5 → bottom 5% / top 5% device lists
- [R19] acceptance:ASTRA-5786:6 → overstock filtering and drill-down
- [R20] acceptance:ASTRA-5786:7 → CSV export with metadata

No structural-context or reference-only acceptance points exist for this feature.

## Assumptions

Not specified in the source.

## Notes

- [R21] Open Questions summary: (1) behavioral acceptance criteria for the feature are missing; (2) required API operations are unspecified; (3) business rules for hotspots, outliers and excess cash are unspecified.

## Golden Repo Statements

- [R22] GR-001. The architecture's API contract defines GET /atm-usage/heatmap (getAtmUsageHeatmap) returning per-location deposit and dispense buckets, readable by admin and user roles; this endpoint is not admitted in this feature's blueprint apiOperations. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R23] GR-002. The architecture defines GET /atm-usage/trend (getAtmUsageTrend) returning a daily deposits and dispenses series, with a per-item breakdown when a date is supplied. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R24] GR-003. The architecture defines GET /atm-usage/rankings (getAtmUsageRankings) returning bottom and top ATMs, with rankedBy of transactions or amount. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R25] GR-005. The architecture defines GET /overstock/summary (getOverstockSummary) returning overstockedDevices, excessCash, annualCostOfExcessCash and incompleteDays, with cost of funds and insurance rates as query parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R26] GR-006. Overstock analysis uses device-level daily SOD and dispensed facts only, excludes coin dispensers, and excludes and counts incomplete device-days. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R27] GR-007. The architecture defines GET /overstock/chart (getOverstockChart) returning SOD versus dispensed per day. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R28] GR-008. The architecture defines GET /overstock/flagged (listOverstockedDevices) returning a sortable flagged devices table, default sort -avgDiscrepancy. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R29] GR-009. ATM rankings use transaction count when EJ counts are available, otherwise amount, and report which via rankedBy. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R30] GR-010. The heatmap reads cash.location_daily_activity and ref.location; trend reads cash.location_daily_activity and cash.device_daily_activity; rankings read cash.device_daily_activity. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R31] GR-011. Overstock summary and chart read cash.device_daily_activity and cash.inventory_snapshot; flagged devices read cash.device_daily_activity and cfg.rule_assignment. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R32] GR-013. Bottom 5% and Top 5% of devices by total transactions in scope/window; Overview widget shows the 5 least-used devices over the last 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-13 Usage outliers (REQ-CI-AUSE-006, REQ-CI-DASH-009))_
- [R33] GR-014. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- [R34] GR-016. The user can toggle between Heat map and Line chart views. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-004 — ATM Usage - Line Chart)_
- [R35] GR-017. Clicking a point on the line chart opens a dialog for that date. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down)_
- [R36] GR-019. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-002 — ATM Usage - Date Range)_
- [R37] GR-020. The page includes ATM devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R38] GR-021. Overstock dispense-exceeds count — 10 — Overstock Analysis _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R39] GR-022. Overstocked — A device whose effective average discrepancy exceeds the configurable threshold while having exceeded SOD fewer than the dispense-exceeds count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- [R40] GR-024. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R41] GR-025. ATM Usage — `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo — Heat-map buckets, top/bottom 5% _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R42] GR-026. Where no EJ feed exists, `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as least used. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R43] GR-028. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R44] GR-029. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R45] GR-030. (§9.3, §16 Q12) while the entered vault totals are stored through `ops_add_vault_entry` (§10.4); ATM Usage ranks by transaction count where the tenant's EJ counts exist and by amount otherwise, and says which (`rankedBy`, §16 Q4); a _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R46] GR-032. A Device Type pill offers Both, ATMs Only, TCRs Only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R47] GR-033. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R48] GR-034. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R49] GR-035. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- [R50] GR-036. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- [R51] GR-037. Two percentage inputs (cost of funds and insurance) are provided, each defaulting to 5%. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- [R52] GR-038. Inputs accept a minimum of 0 and step of 0.25 with a '%' adornment. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- [R53] GR-039. An area chart plots Start of Day and Dispensed series aggregated per date across the current scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- [R54] GR-040. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- [R55] GR-041. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold over the lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- [R56] GR-042. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- [R57] GR-043. A device projected to run empty before its next scheduled order, or within the days-until-empty threshold, is not flagged, whatever its average discrepancy. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- [R58] GR-045. A slider sets the overstock lookback days, ranging 14 to 180. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_
- [R59] GR-046. A slider sets the dispense-exceeds count, ranging 1 to 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_
- [R60] GR-047. Overstock analysis — `/cash/position/overstock` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R61] GR-048. Acceptable discrepancy rule — name; acceptable dollar amount; assigned devices — `REQ-CI-SET-005` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R62] GR-049. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- [R63] GR-004. The architecture defines GET /atm-usage/export (exportAtmTransactionsCsv) producing an ATM deposit-dispense CSV per day, device and denomination with daily totals and scope/period metadata. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- [R64] GR-012. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R65] GR-015. Marker size and color scale with transaction volume, categorized as Low (navy), Medium (teal), and High (purple), with a legend. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-003 — ATM Usage - Geographic Heat Map)_
- [R66] GR-018. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-007 — ATM Usage - Export Transactions CSV)_
- [R67] GR-023. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R68] GR-027. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R69] GR-031. The scope switcher drills region to branch to device; clicking a table row drills to that device. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R70] GR-044. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_

Decision checklist:
- [R71] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R72] Data source: settled by GR-001, GR-002, GR-003, GR-005, GR-007, GR-008, GR-010, GR-011, GR-025, GR-026, GR-028, GR-029, GR-030, GR-049.
- [R73] Display formatting: **Decision needed** (GR-040, GR-048 state part of it; decimals or rounding is not stated).
- [R74] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R75] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R76] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R77] Displayed content (which figures, how many rows, in what order): settled by GR-013, GR-014.

Retrieved for this feature but not used as a statement (read before building):
- [R78] `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Introduction)
- [R79] `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis)
- [R80] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Introduction)
- [R81] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))
- [R82] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- [R83] `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- [R84] `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- [R85] `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` (1. The page displays three summary cards: > REQ-CI-COM-005 — Cash Order Management - ATM Bill Acceptor Status)
- [R86] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R87] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R88] `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)
- [R89] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

Golden Repo questions, conflicts and decisions:
- [R90] [BLOCKING] Question: Open question: whether the overstock_lookback_days setting or the page period drives the overstock flag (architecture Q40).
- [R91] [BLOCKING] Question: Device scope of the usage widget (non-coin-dispenser devices) differs from the ATM Usage page (ATM devices only); recorded as source OQ-003 in guidance.
- [R92] [BLOCKING] Question: source OQ-025: whether overstock flagging uses the page's period or the configurable 90-day lookback is unresolved in the guidance.
- [R93] [BLOCKING] Question: source OQ-001: CSV export file naming (client name versus placeholder) is unresolved, which affects the ATM usage transactions export.

Decisions needed before coding (not blocking):
- [R94] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R95] Decision needed: Display formatting (GR-040, GR-048 state part of it; decimals or rounding is not stated).
- [R96] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R97] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R98] Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R99] SQ-001. Which behavioral acceptance criteria should be authored for `story:ASTRA-5786`? The story contains no acceptance list.
- [R100] SQ-002. Confirm UI acceptance criteria (for example, category thresholds for Low/Medium/High, the per-day breakdown dialog contents, and filter controls) because the story narrative alone does not establish them.
- [R101] SQ-003. Confirm whether any API endpoints are required for map data, trend data, outlier devices, overstock analysis and CSV download.
- [R102] SQ-004. What thresholds define Low, Medium and High transaction volume for branch markers?
- [R103] SQ-005. Confirm any non-functional expectations (performance, access control, audit) for the analysis pages and CSV export.
- [R104] SQ-006. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
