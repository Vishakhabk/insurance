## Functional Acceptance Criteria

Non-normative context only (from the feature title, not a verified behavior): a cash operations user wants each dashboard widget to open its detail page so that the user can drill into the underlying figures.

**Non-normative story context (user-story goal, not a verified behavior):** As a cash operations user, the primary story actor wants each dashboard widget to open its detail page so that they can drill into the underlying figures.

**Open Questions**
- [R1] acceptance:AWSQA18122-7:1: • Selecting any part of a widget opens its corresponding detail page _(FR-001)_
- [R2] acceptance:AWSQA18122-7:2: • Each widget exposes exactly one action area rather than multiple separate links _(FR-002)_
- [R3] acceptance:AWSQA18122-7:3: • Selecting the Current device inventory widget opens the detail page at /inventory _(FR-003)_
- [R4] acceptance:AWSQA18122-7:4: • Selecting each of the other six widgets opens its own corresponding detail page _(FR-004)_
- [R5] acceptance:AWSQA18122-7:5: • The destination page shows only data within the signed-in user's role and assigned scope _(FR-005)_
- [R6] acceptance:AWSQA18122-7:6: • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected _(FR-006)_

## UI Acceptance Criteria

**Open Questions**
- [R7] acceptance:AWSQA18122-7:10: • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element _(FR-010)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No entities were extracted for this feature (blueprint entities is empty).

**Open Questions**
- [R8] acceptance:AWSQA18122-7:7: • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds _(FR-007)_
- [R9] acceptance:AWSQA18122-7:8: • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table _(FR-008)_
- [R10] acceptance:AWSQA18122-7:9: • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown _(FR-009)_

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R11] feature:11626 (feature title and description): the sole owned source point.
- [R12] Source epic context: epic 11620 "Cash Intelligence Dashboard and Widget Navigation" (external ID AWSQA18122-1), listed as selection context only.

- [R13] Behavioral acceptance source-point IDs: none.
- [R14] Reference-only acceptance source-point IDs: none.
- [R15] Structural context acceptance source-point IDs: none.
- [R16] Blueprint apiOperations: none. Blueprint entities: none.

All behavioral obligations above trace to parent story:AWSQA18122-7 (story ID 11626).

Source References (structural context, recorded once here):

## Assumptions

- [R17] Confirm whether this story/feature technical consideration is required: Confirm whether the destination page must apply the same role and assigned-scope restrictions as the widget. This is stated only in the story's technical considerations, not in behavioral acceptance.

## Notes

**Open Questions**

## Golden Repo Statements

- [R18] GR-001. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R19] GR-004. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R20] GR-008. `Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R21] GR-011. CI's configuration schema holds every scalar setting below as a typed field with its range, step and default; the Platform Config Service holds each tenant's values and versions. CI's database has **no settings table**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R22] GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R23] GR-014. A query that needs a setting receives the value as a bind parameter; nothing in SQL reads a settings table. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R24] GR-015. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R25] GR-017. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation)_
- [R26] GR-018. Available vault funds = vault total − vault minimum (default rule $25,000); these are deducted from the branch order total and device orders are scaled down proportionally. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-06 Order recommendation (REQ-CI-COM-006, -007, REQ-CI-SET-007))_
- [R27] GR-019. Vault cash above the minimum is deducted from order recommendations for those branches. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-007 — Settings - Vault Minimum Rules)_
- [R28] GR-020. Config schema (Contract 9) — JSON Schema of one tenant's configuration: every §10.1 setting with type, range and default, and the §10.2 rule parameters — `schemas/config/product.v1.json` — Built. Registration with the Platform Config Service waits for the services SDK (Q62) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 5. Configuration schema)_
- [R29] GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R30] GR-029. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

Related to this feature, not this feature's own source:
- [R31] GR-002. `REQ-CI-DASH-003` — Dashboard — Dashboard - Current Inventory Widget — `req-dashboard.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R32] GR-003. `REQ-CI-CDI-002` — Current Device Inventory — Current Device Inventory - Drill-Down Navigation — `req-current-device-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R33] GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R34] GR-006. `openapi: 3.2.0` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Introduction)_
- [R35] GR-007. The dashboard widget endpoint GET /dashboard/widgets/{widget} returns totals and top lists for the seven widgets: current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage; readable by admin and user roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R36] GR-009. The Current Device Inventory detail page is served by /inventory/summary, /inventory/items and /inventory/denominations, readable by admin and user roles, reading cash.device_inventory_current and related tables. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R37] GR-010. Only branches with forecasts can be selected (REQ-CI-COM-006). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R38] GR-013. The DashboardWidget schema carries widget, headline totals, a top list (max 5 rows) and asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R39] GR-016. Current device inventory — `/inventory` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R40] GR-021. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R41] GR-022. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R42] GR-024. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R43] GR-025. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, computed or roll-up-derived columns (`v_device_rollup.rollup_*` is a `COALESCE` and cannot use an index). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R44] GR-026. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R45] GR-027. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R46] GR-028. acc.v_user_device_scope, v_user_location_scope, v_user_rollup_scope — D — Views over `user_role`, `user_location_access`, `service_provider_model`, `ref.device`, `ref.location` (§11) _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_

Decision checklist:
- [R47] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Data source: settled by GR-011, GR-012, GR-029.
- [R49] Display formatting: **Decision needed** (GR-018 state part of it; decimals or rounding is not stated).
- [R50] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract).
- [R51] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R52] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R54] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R55] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R56] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R57] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R58] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R59] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis)
- [R60] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` (Conceptual Data Dictionary)
- [R62] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R63] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

Golden Repo questions, conflicts and decisions:
- [R64] [BLOCKING] Question: source OQ-004: Routes stated only for the seven widget pages; routes for Branch Cash Positioning, TCR Usage Health, Settings and Profile are unresolved.
- [R65] [BLOCKING] Question: source OQ-021: Whether WCAG 2.2 AA is the Cash Intelligence accessibility requirement and who tests the assembled product is unresolved.
- [R66] [BLOCKING] Conflict: The Device usage widget is routed to /usage, while the detail page named ATM Usage is ATM-only and the widget covers non-coin-dispenser devices; the destination may not match the widget's content (source OQ-003).

Decisions needed before coding (not blocking):
- [R67] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: Source context acceptance:AWSQA18122-7:13: The settings schema holds each scalar setting as a typed field with range, step and default, and the configuration service holds each tenant's values and versions; no settings are stored in the product's own database.
- [R68] Decision needed: Display formatting (GR-018 state part of it; decimals or rounding is not stated).
- [R69] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Source context acceptance:AWSQA18122-7:11: The destination page applies the same role and assigned-scope restrictions as the widget.
- [R70] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R71] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R72] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R73] SQ-001. Behavioral acceptance criteria for widget click, keyboard activation, and navigation are not defined; they need to be supplied before any functional requirement can be asserted.
- [R74] SQ-002. Confirm whether the story's narrative description (whole widget as one action area covering icon, title, divider and content; keyboard operable; announced as a single actionable element to assistive technology) is intended to be requirement-grade. It appears only in the story description and technical considerations, not in a behavioral acceptance list.
- [R75] SQ-003. Related structural context: acceptance:AWSQA18122-7:15 (see Source References in Traceability).
- [R76] SQ-004. Are any API endpoints required to support widget-to-detail-page navigation? None are named in the owned source evidence.
- [R77] SQ-005. Confirm whether, on destination pages offering branch selection for cash order recommendations, only branches with forecasts should be selectable, and whether the settings driving it (such as the vault minimum default of $25,000) come from the active configuration version. This appears only in technical considerations.
- [R78] SQ-006. Confirm the hub-mode derivation behavior for devices connected through N.O.R.M or Aspyn shown on device pages (derived from hub cluster when available, otherwise from communication mode, pending Link team confirmation). This appears only in technical considerations.
- [R79] SQ-007. Related structural context: acceptance:AWSQA18122-7:12, acceptance:AWSQA18122-7:13, acceptance:AWSQA18122-7:14 (see Source References in Traceability).
- [R80] SQ-008. Are there access-control, scoping, performance, or accessibility expectations for widget drill-down navigation? None are stated in the owned source evidence.
- [R81] SQ-009. Confirm whether the keyboard-operable and single-actionable-element assistive-technology announcement noted in technical considerations is a required accessibility criterion.
- [R82] SQ-010. Source context acceptance:AWSQA18122-7:12: Where a destination page offers branch selection for cash order recommendations, only branches that have forecasts are selectable, and the settings that drive it (such as the vault minimum default of $25,000) come from the active configuration version.
- [R83] SQ-011. Source context acceptance:AWSQA18122-7:14: Hub-connection information shown on device pages: devices connected through N.O.R.M or Aspyn show their hub mode where the data is available. The hub mode is derived from the device's hub cluster when cluster data is available, and otherwise from the communication mode (TCP/IP or Serial Converter shown as device-driven, N.O.R.M shown as unknown) until the Link team confirms the mapping.
- [R84] SQ-012. Source context acceptance:AWSQA18122-7:15: The widget is keyboard operable and announced as a single actionable element to assistive technology.
- [R85] SQ-013. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R86] SQ-014. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R87] SQ-015. OQ-002 — Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? — REQ-CI-ROLE-004, REQ-CI-PROF-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R88] SQ-016. OQ-013 — The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? — REQ-CI-DASH-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R89] SQ-017. OQ-016 — Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? REQ-CI-CDI-005 says the filter applies at all drill levels; the cards are not a drill level, and REQ-CI-CDI-001 says "all devices". Raised by Astra's backlog generation, 2026-11-12. — REQ-CI-CDI-001, REQ-CI-CDI-005 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R90] SQ-018. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
