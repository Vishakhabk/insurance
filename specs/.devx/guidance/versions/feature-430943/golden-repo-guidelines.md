# Golden Repo guidelines — As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash (feature 430943)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-014. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-016. The user can toggle between Heat map and Line chart views. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-004 — ATM Usage - Line Chart)_
- GR-017. Clicking a point on the line chart opens a dialog for that date. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down)_
- GR-019. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-002 — ATM Usage - Date Range)_
- GR-020. The page includes ATM devices only. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-032. A Device Type pill offers Both, ATMs Only, TCRs Only. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-033. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-036. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-039. An area chart plots Start of Day and Dispensed series aggregated per date across the current scope. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- GR-040. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart)_
- GR-047. Overstock analysis — `/cash/position/overstock` _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-001. The architecture's API contract defines GET /atm-usage/heatmap (getAtmUsageHeatmap) returning per-location deposit and dispense buckets, readable by admin and user roles; this endpoint is not admitted in this feature's blueprint apiOperations. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-002. The architecture defines GET /atm-usage/trend (getAtmUsageTrend) returning a daily deposits and dispenses series, with a per-item breakdown when a date is supplied. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-003. The architecture defines GET /atm-usage/rankings (getAtmUsageRankings) returning bottom and top ATMs, with rankedBy of transactions or amount. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-005. The architecture defines GET /overstock/summary (getOverstockSummary) returning overstockedDevices, excessCash, annualCostOfExcessCash and incompleteDays, with cost of funds and insurance rates as query parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-007. The architecture defines GET /overstock/chart (getOverstockChart) returning SOD versus dispensed per day. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-008. The architecture defines GET /overstock/flagged (listOverstockedDevices) returning a sortable flagged devices table, default sort -avgDiscrepancy. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-006. Overstock analysis uses device-level daily SOD and dispensed facts only, excludes coin dispensers, and excludes and counts incomplete device-days. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-009. ATM rankings use transaction count when EJ counts are available, otherwise amount, and report which via rankedBy. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-013. Bottom 5% and Top 5% of devices by total transactions in scope/window; Overview widget shows the 5 least-used devices over the last 90 days. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-13 Usage outliers (REQ-CI-AUSE-006, REQ-CI-DASH-009))_
- GR-021. Overstock dispense-exceeds count — 10 — Overstock Analysis _(`projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-022. Overstocked — A device whose effective average discrepancy exceeds the configurable threshold while having exceeded SOD fewer than the dispense-exceeds count. _(`projects/branch-automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- GR-034. Coin Dispensers are excluded from the analysis. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-035. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-041. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold over the lookback period. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-042. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-043. A device projected to run empty before its next scheduled order, or within the days-until-empty threshold, is not flagged, whatever its average discrepancy. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- GR-045. A slider sets the overstock lookback days, ranging 14 to 180. _(`projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_
- GR-046. A slider sets the dispense-exceeds count, ranging 1 to 30. _(`projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-004 — Configure - Overstock Thresholds)_
- GR-010. The heatmap reads cash.location_daily_activity and ref.location; trend reads cash.location_daily_activity and cash.device_daily_activity; rankings read cash.device_daily_activity. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Usage)_
- GR-011. Overstock summary and chart read cash.device_daily_activity and cash.inventory_snapshot; flagged devices read cash.device_daily_activity and cfg.rule_assignment. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-024. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(`products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-025. ATM Usage — `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo — Heat-map buckets, top/bottom 5% _(`products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-026. Where no EJ feed exists, `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as least used. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-037. Two percentage inputs (cost of funds and insurance) are provided, each defaulting to 5%. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- GR-038. Inputs accept a minimum of 0 and step of 0.25 with a '%' adornment. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs)_
- GR-048. Acceptable discrepancy rule — name; acceptable dollar amount; assigned devices — `REQ-CI-SET-005` _(`projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-049. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-028. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-029. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-030. (§9.3, §16 Q12) while the entered vault totals are stored through `ops_add_vault_entry` (§10.4); ATM Usage ranks by transaction count where the tenant's EJ counts exist and by amount otherwise, and says which (`rankedBy`, §16 Q4); a _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/data/data-processing-flow.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md`
- `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
