## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-5:1: • Dashboard page displays a 'Dashboard' heading with descriptive subtext _(FR-001)_
- [R2] acceptance:AWSQA18122-5:2: • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage _(FR-002)_
- [R3] acceptance:AWSQA18122-5:3: • Each widget displays an icon, a title and a divider above its content _(FR-003)_
- [R4] acceptance:AWSQA18122-5:4: • Each widget shows only data within the signed-in user's role and assigned scope _(FR-004)_
- [R5] acceptance:AWSQA18122-5:5: • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget _(NFR-001)_
- [R6] acceptance:AWSQA18122-5:6: • Where a widget offers branch selection, only branches that have forecasts can be selected _(FR-005)_
- [R7] acceptance:AWSQA18122-5:7: • A widget with no data shows the source-defined empty state instead of an error _(FR-006)_

## UI Acceptance Criteria

The heading, widget set, and per-widget icon/title/divider obligations are stated once under Functional Acceptance Criteria (acceptance:AWSQA18122-5:1, acceptance:AWSQA18122-5:2, acceptance:AWSQA18122-5:3) and are not restated here. Structural context acceptance:AWSQA18122-5:11 is cited for traceability only; its text is recorded in Traceability.

**Open Questions**
- [R8] acceptance:AWSQA18122-5:8: • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance _(FR-007)_

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

No additional source-backed items beyond the threshold, scope, and branch-selection obligations stated under Functional Acceptance Criteria (acceptance:AWSQA18122-5:4, acceptance:AWSQA18122-5:5, acceptance:AWSQA18122-5:6). No entities were extracted for this feature.

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R9] Parent epic context (non-normative): epic 11620, "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1).

- [R10] Behavioral acceptance source-point IDs: none. Reference-only acceptance IDs: none. Structural context acceptance IDs: none.

Behavioral obligations: acceptance:AWSQA18122-5:1 through acceptance:AWSQA18122-5:8 (parent story:AWSQA18122-5).

Structural context (recorded once here):

## Assumptions

- [R11] Story narrative (non-normative user-story context): a cash operations user wants a Dashboard showing seven summary widgets for an at-a-glance view of cash operations. This is context only and not a verified requirement.

## Notes

**Open Questions**

## Golden Repo Statements

- [R12] GR-001. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R13] GR-002. Dashboard — One request per widget, run in parallel (§15 rule 3) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R14] GR-003. `REQ-CI-DASH-001` — Dashboard — Dashboard - View Summary Layout — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R15] GR-005. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R16] GR-006. The guidance API specification defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget), returning one dashboard widget; the page calls the seven in parallel. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R17] GR-008. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2). Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R18] GR-010. The page displays a 'Dashboard' heading with descriptive subtext. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- [R19] GR-011. 1 column on mobile (xs); 2 columns on medium screens (md); 3 columns on large screens (lg) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R20] GR-012. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R21] GR-013. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R22] GR-016. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R23] GR-017. The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R24] GR-019. The widget displays total cash across all devices, formatted as USD with no decimal places. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [R25] GR-020. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [R26] GR-021. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R27] GR-022. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [R28] GR-023. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- [R29] GR-024. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- [R30] GR-025. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R31] GR-026. Dashboard (`DASH`) — the tables of the areas below — as below — `small` seed _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [R32] GR-028. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R33] GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R34] GR-030. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R35] GR-031. Dashboard — Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` — Widget totals and top 3s _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R36] GR-032. Every page query joins the caller's scope view (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R37] GR-033. A dashboard built from a row of identical metric boxes, none more important than the others. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Reject generated-UI reflexes)_
- [R38] GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- [R39] GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R40] GR-007. The widget path parameter is one of seven values: current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R41] GR-009. The DashboardWidget schema requires widget and configVersion and carries headline, top (maxItems 5), and asOf. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R42] GR-014. Current device inventory — `/inventory`; Historical EOD inventory — `/historical`; ATM cash replenish history — `/replenish-history`; Cash order management — `/forecasting`; Overstock analysis — `/overstock`; TCR device health — `/health`; Device usage — `/usage` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R43] GR-015. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R44] GR-018. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation)_
- [R45] GR-027. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Decision checklist:
- [R46] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Data source: settled by GR-001, GR-005, GR-006, GR-031.
- [R48] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only)); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R50] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R52] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R53] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R54] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R55] `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` (Introduction)
- [R56] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R57] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R58] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R59] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R60] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R62] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R63] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))

Golden Repo questions, conflicts and decisions:
- [R64] [BLOCKING] Question: source OQ-004 leaves the Dashboard route itself and other page routes unstated.
- [R65] [BLOCKING] Question: source OQ-005: no NFRs stated in the canonical source; accessibility conformance level is open (source OQ-021).
- [R66] [BLOCKING] Question: source OQ-012: the cash operations user actor is not mapped to a defined role.
- [R67] [BLOCKING] Question: source OQ-013 asks whether two pages lacking widgets is intended.
- [R68] [BLOCKING] Question: source OQ-003 naming inconsistencies affecting the TCR device health and Device usage widgets.

Decisions needed before coding (not blocking):
- [R69] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R70] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R71] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R72] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Confirm non-functional acceptance criteria (for example accessibility guidance for widget markup, and independent parallel loading of widgets). These appear only in technical considerations, not in behavioral acceptance.
- [R73] Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R74] SQ-001. Which seven summary widgets, and what content and behavior each widget must provide, are not specified by the owned source evidence.
- [R75] SQ-002. What "across all views at a glance" requires (for example, which views, and whether widgets must navigate to detail pages) is not specified by the owned source evidence.
- [R76] SQ-003. How are role- and scope-based visibility of data and configuration to be verified?
- [R77] SQ-004. Which data sources or API operations supply each widget's data?
- [R78] SQ-005. Source context acceptance:AWSQA18122-5:9: The page loads the seven widgets independently and in parallel.
- [R79] SQ-006. Source context acceptance:AWSQA18122-5:10: Widget values reflect the active configuration version held by the configuration service; the settings schema carries a version, range, step and default for each scalar setting.
- [R80] SQ-007. Source context acceptance:AWSQA18122-5:11: Widget markup follows the platform accessibility guidance.
- [R81] SQ-008. Source context acceptance:AWSQA18122-5:12: OUT OF SCOPE: Functionality beyond the canonical requirements source, and the detail pages themselves.
