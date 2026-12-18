# Golden Repo guidelines — As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions (feature 430583)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-006. The default view lists branches; a region picker filters to a region, and clicking a branch row drills into that branch. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-007. An Interval control offers presets 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-008. Custom Start and End date pickers override the preset and add a 'Custom' option. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-013. A search box filters by device, branch, or region name. _(`projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_
- GR-014. Region and branch are selected via the scope switcher, each showing a count. _(`projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search; `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- GR-015. The default scope is 'All regions'. _(`projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_
- GR-017. The guidance API specification defines GET /branch-positioning/summary as the branch positioning summary operation, restricted to admin and user roles and reading device-level facts. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-021. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-002. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-004. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded _(`products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-009. All panels respect the selected scope and interval. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-010. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-011. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-012. A 'Low-share devices at risk' card shows the number of low-share devices projected to run empty within a week. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-001. cash.cash_order (cash_order_id BIGINT PK, tenant_id, device_id, _(`products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-003. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(`products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-016. `stg.cm_order`, `stg.cm_order_detail` — `CashOrders`, `CashOrderDetails` ∪ their `*History`; `CashOrderRequests.IsEmergency` — `(source_instance_id, CashOrderId)`; `(source_instance_id, CashOrderDetailsId)` — Dedupe on id preferring live; orders are archived daily. `IsEmergency` is captured on first sight (requests are purged daily and their history omits it). Per-terminal state is `CashOrderDetails.TermStatus` _(`products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-026. The branch positioning summary reads cash.device_daily_activity and cash.device_projection; the branches list reads the same two tables. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-018. The guidance API specification defines GET /branch-positioning/branches as the branches table operation with share spread and flag, accepting locationId, From/To interval, sort, cursor and limit parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-019. The guidance API specification defines GET /branch-positioning/branches/{locationId} as the per-device positioning drill-down for one branch. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-020. The branch positioning operations accept From and To query parameters, which define the interval for the positioning analysis. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-022. Cash Order Management — `GET /cash-orders/summary`, `/cash-orders/levels/{panel}`; `POST /cash-orders/recommendations`, `/recommendations/export` — admin, user — COM-001…008 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
