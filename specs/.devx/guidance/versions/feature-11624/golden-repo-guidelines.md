# Golden Repo guidelines — As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance (feature 11624)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-013. Each widget is a single clickable action area. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-019. The widget displays total cash across all devices, formatted as USD with no decimal places. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- GR-020. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- GR-023. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- GR-024. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-025. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-028. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-033. A dashboard built from a row of identical metric boxes, none more important than the others. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Reject generated-UI reflexes)_
- GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-001. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-002. Dashboard — One request per widget, run in parallel (§15 rule 3) _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-005. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-006. The guidance API specification defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget), returning one dashboard widget; the page calls the seven in parallel. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-003. `REQ-CI-DASH-001` — Dashboard — Dashboard - View Summary Layout — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2). Thresholds come from the active configuration version (§10.1).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-030. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-032. Every page query joins the caller's scope view (§11). _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-026. Dashboard (`DASH`) — the tables of the areas below — as below — `small` seed _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-031. Dashboard — Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` — Widget totals and top 3s _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-010. The page displays a 'Dashboard' heading with descriptive subtext. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- GR-011. 1 column on mobile (xs); 2 columns on medium screens (md); 3 columns on large screens (lg) _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-012. Each widget displays an icon, a title, and a divider above its content. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-021. When no devices are flagged, the widget displays 'None flagged'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-022. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- GR-016. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-017. The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
