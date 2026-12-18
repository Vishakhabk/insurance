## Functional Acceptance Criteria

Non-normative context (user-story goal, not a verified requirement): as a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends.

Non-normative story context (not an obligation): the story expresses the intent that the Historical EOD inventory widget show a line chart of end-of-day cash totals per region for the last 10 days, with one line per region.

**Open Questions**
- [R1] acceptance:AWSQA18122-16:1: • The widget displays a line chart covering the last 10 days of end-of-day cash totals. _(FR-001)_
- [R2] acceptance:AWSQA18122-16:2: • The chart shows one line per region. _(FR-002)_

## UI Acceptance Criteria

**Open Questions**
- [R3] acceptance:AWSQA18122-16:3: • The Y-axis values are abbreviated in thousands (k). _(FR-003)_
- [R4] acceptance:AWSQA18122-16:4: • Hovering over a point shows a tooltip with the value formatted as currency. _(FR-004)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R5] Source epic context: 11620 "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1), with selected work item IDs 11620 and 11635.

- [R6] acceptance:AWSQA18122-16:1 — parent story:AWSQA18122-16 — Functional Acceptance Criteria
- [R7] acceptance:AWSQA18122-16:2 — parent story:AWSQA18122-16 — Functional Acceptance Criteria
- [R8] acceptance:AWSQA18122-16:3 — parent story:AWSQA18122-16 — UI Acceptance Criteria
- [R9] acceptance:AWSQA18122-16:4 — parent story:AWSQA18122-16 — UI Acceptance Criteria

## Assumptions

- [R10] No assumptions are made about channels, actors, or permissions beyond the primary persona named in the feature title (cash operations user), which establishes no permissions or behaviors on its own.

## Notes

- [R11] Open Questions collected from the sections above: (1) acceptance criteria and edge-case behavior for the regional EOD chart; (2) chart type, axes, legend, tooltip, and interaction requirements; (3) the API operation(s) and their request/response/error behavior; (4) the definition of "last 10 days" and the per-region end-of-day aggregation; (5) any performance, freshness, accessibility, or security targets.

## Golden Repo Statements

- [R12] GR-001. `REQ-CI-DASH-004` — Dashboard — Dashboard - Historical EOD Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R13] GR-006. cash.location_daily_activity (tenant_id, location_id, business_date, device_family VARCHAR(8), -- atm | tcr | coin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R14] GR-007. **Which pages may read the rollups:** Dashboard EOD trend, Historic EOD chart at region and branch level (`tcr` + `coin`, `atm`), ATM Usage map and line chart (`atm`, including the date dialog's deposit/dispense split). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R15] GR-008. Region and enterprise totals sum branch rows (≤ a few hundred per day). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R16] GR-009. "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R17] GR-010. tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R18] GR-011. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, snapshot_kind VARCHAR(8), -- eod | sod (one row per kind per day) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- [R19] GR-012. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R20] GR-013. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R21] GR-014. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R22] GR-015. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [R23] GR-016. Tooltip values are currency-formatted; the Y-axis is abbreviated in thousands (k). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [R24] GR-017. Historical EOD inventory — `/historical` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- [R25] GR-002. `REQ-CI-HEOD-001` — Historic EOD Inventory — Historic EOD Inventory - View EOD Trend Chart — `req-historic-eod-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R26] GR-003. The Golden Repo OpenAPI defines a DashboardWidget schema (widget, headline, top, asOf, configVersion) covering the dashboard widgets REQ-CI-DASH-003 to 009, which includes the Historical EOD widget; no operation path for it is delivered. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R27] GR-004. The OpenAPI DailySeries schema holds named series of dated money points, with an optional region (LocationRef) per series; it is a candidate shape for a per-region daily series but the chunk does not tie it to the Historical EOD widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R28] GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R29] GR-018. A guidance API specification defines a dashboard widget endpoint whose widget path parameter includes the value historical-eod; the page calls the seven widgets in parallel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R30] GR-019. A guidance API specification defines an EOD trend endpoint returning one series per region, branch or device of the current drill level with date, total, devices and reportingDevices points; it belongs to the Historic EOD Inventory page rather than the dashboard widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Historic EOD Inventory)_
- [R31] GR-020. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Decision checklist:
- [R32] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Data source: settled by GR-006, GR-011.
- [R34] Display formatting: **Decision needed** (GR-013, GR-016 state part of it; decimals or rounding is not stated).
- [R35] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- [R36] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R38] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-006 — Historic EOD Inventory - Export to CSV)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-007 — Historic EOD Inventory - Download Audit Report)
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-005 — Historic EOD Inventory - Denomination Breakdown Table)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-003 — Historic EOD Inventory - Select Date Range)
- [R47] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R48] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

Decisions needed before coding (not blocking):
- [R51] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R52] Decision needed: Display formatting (GR-013, GR-016 state part of it; decimals or rounding is not stated). Suggested wording: Confirm the exact Y-axis abbreviation format (for example `$12k`) and the currency format used for tooltips. (Display formatting is only partly settled by GR-013, GR-016 (decimals or rounding not stated))
- [R53] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R54] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R55] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R56] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R57] SQ-001. Which devices and device families (for example ATM, TCR, coin) contribute to each regional end-of-day total?
- [R58] SQ-002. How is a missing or incomplete day for a region handled in the chart?
- [R59] SQ-003. Is the 10-day window calendar days or business days, and does it include the current day?
- [R60] SQ-004. What chart type, axes, legend, tooltip, and interaction behavior are required for the widget? No behavioral acceptance evidence defines them.
- [R61] SQ-005. Which API operation(s) supply the regional end-of-day cash series for the widget, and what are their request, response, and error behaviors? (Data source is settled by GR-006, GR-011)
- [R62] SQ-006. How is "last 10 days" defined (calendar days versus business days, inclusion of the current day), and how is end-of-day cash aggregated per region? No behavioral acceptance evidence defines this.
- [R63] SQ-007. Are there performance, freshness, accessibility, or security targets for this widget? None are stated in the owned source evidence.
