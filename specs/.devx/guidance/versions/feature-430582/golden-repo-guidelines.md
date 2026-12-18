# Golden Repo guidelines — As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation (feature 430582)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. The page includes ATM devices only. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-008. The default view level is regions. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-009. Region and branch are selected via the scope switcher, each showing a count. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-010. The device level does not drill down further. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-011. All panels react to the selected scope. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-012. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-013. Columns are: Device, Type, Branch/Site, and Total Txns. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-025. A Device Type pill offers Both, ATMs Only, TCRs Only. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-026. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-035. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-036. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-037. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-016. The Golden Repo OpenAPI describes GET /overstock/summary, GET /overstock/chart and GET /overstock/flagged for Overstock Analysis, restricted to admin and user roles. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-014. Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. Both rates default to 5% on screen, minimum 0, step 0.25. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-04 Annual cost of excess cash (REQ-CI-OSA-002, -003))_
- GR-015. The cost-of-funds and insurance rates are only the **initial values** of the Overstock page inputs; an analyst's changes on that page are a what-if, not saved _(`products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-017. Overstock summary uses device-level daily SOD and dispensed facts, excludes coin dispensers, and excludes and counts incomplete device-days. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-023. `REQ-CI-AUSE-001` — ATM Usage — ATM Usage - Drill-Down Navigation — `req-atm-usage.md` _(`projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-027. The chart and table respect the current scope, device type, and date range. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-028. Coin Dispensers are excluded from the analysis. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-029. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-030. A 'Total Avg Discrepancy (Flagged)' card shows the summed average discrepancy (USD). _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-031. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(`projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-003. cash.device_inventory_current (tenant_id, device_id PK, _(`products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-004. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(`products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-018. The overstock summary operation reads cash.device_daily_activity and cash.inventory_snapshot. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-019. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-020. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/data/configuration-and-rules.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
