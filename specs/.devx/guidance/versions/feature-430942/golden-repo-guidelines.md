# Golden Repo guidelines — As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time (feature 430942)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-011. The view displays a multi-line chart of EOD totals over the selected date range. _(`projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)_
- GR-012. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value). _(`projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` — REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart)_
- GR-022. Historical EOD inventory — `/cash/position/history` _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-023. ATM cash replenish history — `/cash/position/replenish` _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-024. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-025. Period presets with Custom start/end date pickers (presets vary by page; see per-area requirement files). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-026. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-027. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-014. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-019. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-020. ATM Cash Replenish History — `GET /replenish-history/summary`, `/chart`, `/flagged` — admin, user — ARH-001…008 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-007. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-006. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod _(`products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-030. Historic EOD Inventory (`HEOD`) — `cash_inventory_snapshot` — iQ start inventory, CO balances, EOD job — `small` seed _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-031. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-016. Freshness and configuration — Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-018. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-015. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/cash-facts.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
