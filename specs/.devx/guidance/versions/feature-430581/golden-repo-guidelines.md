# Golden Repo guidelines — As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device (feature 430581)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-013. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart; `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-014. The chart is hidden when the selected range is a single day. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-015. The default view level is regions. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-017. The device level does not drill down further. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-018. The scope switcher displays a count at each level. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)_
- GR-019. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-021. All panels (summary cards, chart, and table) react to the selected scope. _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)_
- GR-026. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-027. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-028. The OpenAPI file defines GET /eod/denominations returning a denomination breakdown by date for a level, location, device type and from/to period. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-029. The OpenAPI file defines GET /eod/export with a required format of csv or audit-report, streamed and logged by an export audit row. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-033. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-003. **Loads**: CO manual loads link to an order by `CashOrderId` (`source_fk`); EJ auto-loads link by the stored _(`products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-004. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(`products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-005. Load/unload is replenishment, not usage. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-007. Trend charts mark days where `reporting_device_count < device_count` (§7.3a). _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-008. quarantined, or there is none, the dispensed and deposited columns are **NULL**, not 0, and `flow_missing_reason` says why (decision G). _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-001. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(`products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-002. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(`products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-032. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-030. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/data/cash-facts.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
