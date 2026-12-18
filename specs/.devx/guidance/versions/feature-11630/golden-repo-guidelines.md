# Golden Repo guidelines — As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash (feature 11630)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-007. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-018. When no devices are flagged, the widget displays 'None flagged'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-003. The architecture API specification exposes a dashboard widget endpoint with an overstock widget value in its enum, serving widget totals and top-3 lists. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-008. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-017. Overstock lookback — 90 days — Overstock Analysis _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-009. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-012. Overstock analysis to /overstock _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- GR-013. Overstock analysis — `/overstock` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-014. Each widget is a single clickable action area. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-019. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-016. Coin Dispensers are excluded from the analysis. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
