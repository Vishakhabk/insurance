## Functional Acceptance Criteria

Non-normative story context (not an obligation): the story persona is a cash operations analyst who wants to analyze ATM usage and overstock by scope in order to target cash reduction and reallocation.

**Open Questions**
- [R1] acceptance:ASTRA-5769:1: • The ATM usage view includes ATM devices only and defaults to the regions view _(FR-001)_
- [R2] acceptance:ASTRA-5769:2: • Region and branch are selected through the scope switcher, each showing a count _(FR-002)_
- [R3] acceptance:ASTRA-5769:3: • Overstock analysis can be scoped by region, branch and device and filtered by type and date range _(FR-003)_
- [R4] acceptance:ASTRA-5769:4: • Clicking an overstock table row drills into that device _(FR-004)_
- [R5] acceptance:ASTRA-5769:5: • Only data within the user's authorized scope is displayed _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

No blueprint apiOperations were extracted for this feature. Open Questions:
- [R6] Which exact METHOD /path endpoints constitute the ATM usage and overstock endpoints to be listed in the API inventory, and where are the approved OpenAPI specification links located?

**Open Questions**
- [R7] acceptance:ASTRA-5769:6: • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications _(FR-006)_

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R8] feature:430582 — Feature: "As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation" (state: New). Parent epic context: Scoped Cash Visibility and TCR Device Health Insight (ASTRA-5756). The feature narrative is non-normative user-story context; it establishes the primary persona (cash operations analyst) only and does not establish permissions or verified behavior.
- [R9] Behavioral acceptance source-point IDs: none.
- [R10] Reference-only acceptance source-point IDs: none.
- [R11] Structural context acceptance source-point IDs: none.

- [R12] Blueprint apiOperations: none. Blueprint entities: none.

- [R13] acceptance:ASTRA-5769:1 through acceptance:ASTRA-5769:6 trace to parent story:ASTRA-5769 (Story ID 430582), .

## Assumptions

Not specified in the source.

## Notes

Non-normative notes only; none are requirements:
- [R14] The story description mentions an ATM usage page limited to ATM devices, defaulting to the region view with a scope switcher showing counts, and overstock analysis scoped by region, branch and device with type and date-range filters and table row drill-down. These are narrative context, not behavioral acceptance obligations.

## Golden Repo Statements

- [R15] GR-001. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R16] GR-003. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R17] GR-004. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- [R18] GR-007. The page includes ATM devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R19] GR-008. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R20] GR-009. Region and branch are selected via the scope switcher, each showing a count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R21] GR-010. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R22] GR-011. All panels react to the selected scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R23] GR-012. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- [R24] GR-013. Columns are: Device, Type, Branch/Site, and Total Txns. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- [R25] GR-014. Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. Both rates default to 5% on screen, minimum 0, step 0.25. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-04 Annual cost of excess cash (REQ-CI-OSA-002, -003))_
- [R26] GR-015. The cost-of-funds and insurance rates are only the **initial values** of the Overstock page inputs; an analyst's changes on that page are a what-if, not saved _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R27] GR-016. The Golden Repo OpenAPI describes GET /overstock/summary, GET /overstock/chart and GET /overstock/flagged for Overstock Analysis, restricted to admin and user roles. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R28] GR-017. Overstock summary uses device-level daily SOD and dispensed facts, excludes coin dispensers, and excludes and counts incomplete device-days. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R29] GR-018. The overstock summary operation reads cash.device_daily_activity and cash.inventory_snapshot. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R30] GR-019. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-020. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R32] GR-021. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R33] GR-023. `REQ-CI-AUSE-001` — ATM Usage — ATM Usage - Drill-Down Navigation — `req-atm-usage.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R34] GR-025. A Device Type pill offers Both, ATMs Only, TCRs Only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R35] GR-026. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R36] GR-027. The chart and table respect the current scope, device type, and date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R37] GR-028. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R38] GR-029. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- [R39] GR-030. A 'Total Avg Discrepancy (Flagged)' card shows the summed average discrepancy (USD). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- [R40] GR-031. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- [R41] GR-035. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R42] GR-036. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R43] GR-037. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

Related to this feature, not this feature's own source:
- [R44] GR-002. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R45] GR-005. This is a navigation aid; the requirements themselves are in `projects/.../02-requirements/`. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Page and Widget Catalog)_
- [R46] GR-006. Identity and access architecture governs roles and scoping for CI. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/identity-and-access.md` — Introduction)_
- [R47] GR-022. Scope is bound server-side to the session user; out-of-scope devices or locations return 404. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R48] GR-024. The scope switcher drills region to branch to device; clicking a table row drills to that device. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R49] GR-032. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R50] GR-033. A User can access all analytics pages (My institution navigation). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R51] GR-034. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R52] GR-038. Scope switcher drill-down Region → Branch → Device: shows the parent, the siblings and the next level, each with a count; device level does not drill further. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

Decision checklist:
- [R53] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Data source: settled by GR-003, GR-004, GR-016, GR-018, GR-019, GR-020, GR-021.
- [R55] Display formatting: **Decision needed** (GR-030, GR-037 state part of it; decimals or rounding is not stated).
- [R56] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R57] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R58] Empty state: settled by GR-036.
- [R59] Displayed content (which figures, how many rows, in what order): settled by GR-012.

Retrieved for this feature but not used as a statement (read before building):
- [R60] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R61] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R62] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R63] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R64] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R65] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R66] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R67] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R68] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

Golden Repo questions, conflicts and decisions:
- [R69] [BLOCKING] Question: Open question in guidance: whether overstock_lookback_days or the page date period drives the overstock flag.
- [R70] Conflict: Guidance describes locations being selected via a location filter parameter (LocationId) and states scope is never a client parameter, whereas the backlog requires analysis scoped by region, branch and device through a scope switcher; guidance does not describe scope-switcher counts or a device scope parameter, so the mapping between UI scoping and API LocationId is unconfirmed. (unverified: quote is not in the cited chunk)

Decisions needed before coding (not blocking):
- [R71] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R72] Decision needed: Display formatting (GR-030, GR-037 state part of it; decimals or rounding is not stated).
- [R73] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R74] Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R75] SQ-001. Which usage and overstock calculation rules apply to this story?
