# Golden Repo guidelines — As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty (feature 11638)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-004. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-016. Cash order management — `/forecasting` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-005. The guidance API spec defines GET /cash-orders/levels/{panel} (atm-cash, branch-cash, atm-acceptor) returning CashLevelRow items, with the ATM cash panel sortable by device, branch, cash, daysUntilEmpty and nextScheduledOrder, defaulting to most urgent first by daysUntilEmpty. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-006. GET /cash-orders/summary reads days-until-empty from the materialized projection cash.device_projection. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-007. Cash Order Management — ATM cash level (BAP-67) days until empty before next scheduled order _(`cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- GR-014. ATM Cash Level Status: ATMs projected to run empty before their next scheduled order; no configuration. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- GR-018. ATM Cash Level Status requires no configuration; ATMs are flagged when projected empty before their next scheduled order. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-006 — Settings - Cash Order Thresholds)_
- GR-009. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. Days until empty — `cash.device_projection` — Refresh queued for the touched devices after each run _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-011. The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- GR-012. Each listed device shows device name, branch, and the relevant metric. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- GR-013. When a section has no urgent devices, it displays 'None urgent'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- GR-001. `REQ-CI-DASH-006` — Dashboard — Dashboard - Cash Order Management Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
