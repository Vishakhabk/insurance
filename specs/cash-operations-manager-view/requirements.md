## Functional Acceptance Criteria

**Open Question:** Which behavioral acceptance criteria apply to story:ASTRA-5770 (scope by region and branch, interval selection, cash order views)? None are supplied as owned obligations.

- [R1] acceptance:ASTRA-5770:1: • The branch positioning view lists branches by default _(FR-001)_
- [R2] acceptance:ASTRA-5770:2: • A region picker filters the branch list to the selected region _(FR-002)_
- [R3] acceptance:ASTRA-5770:3: • Clicking a branch row drills into the selected branch _(FR-003)_
- [R4] acceptance:ASTRA-5770:4: • Users can choose an interval to focus the positioning analysis _(FR-004)_
- [R5] acceptance:ASTRA-5770:5: • Cash order information is limited to the user's authorized scope _(FR-005)_
- [R6] acceptance:ASTRA-5770:6: • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications _(FR-006)_

**Open Questions**

## UI Acceptance Criteria

**Open Question:** Which UI behaviors are required acceptance criteria (for example default branch list, region picker, interval options, row drill-down)? They are not provided as behavioral acceptance obligations for this feature.

**Open Questions**

## API and Integration Acceptance Criteria

**Open Question:** Which branch positioning and cash order endpoints, request/response shapes and error behaviors are required? The story only states they are in the API inventory with linked approved OpenAPI specifications; no endpoint names are admitted.

- [R7] The API inventory obligation is stated once under Functional Acceptance Criteria (acceptance:ASTRA-5770:6).
- [R8] No API operations were admitted by the blueprint for this feature; none are listed here.
- [R9] Open Question: Which API operations (if any) serve branch cash positioning and cash orders by region and branch, and what are their request, response, and error behaviors? No source evidence was supplied.

## Business Logic and Data Acceptance Criteria

**Open Question:** Which data entities and business rules govern branch positioning and cash orders within the user's scope? None are admitted.

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R10] feature:430583 — Feature title and user story ('As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions'). Source epic: ASTRA-5756 'Scoped Cash Visibility and TCR Device Health Insight' (epic id 430569). Selected work item IDs: 430566, 430567, 430569, 430583.
Reference-only acceptance source points: none. Structural context acceptance source points: none.

- [R11] Blueprint apiOperations: none. Blueprint entities: none.

- [R12] acceptance:ASTRA-5770:1 → parent story:ASTRA-5770 (story ID 430583)
- [R13] acceptance:ASTRA-5770:2 → parent story:ASTRA-5770 (story ID 430583)
- [R14] acceptance:ASTRA-5770:3 → parent story:ASTRA-5770 (story ID 430583)
- [R15] acceptance:ASTRA-5770:4 → parent story:ASTRA-5770 (story ID 430583)
- [R16] acceptance:ASTRA-5770:5 → parent story:ASTRA-5770 (story ID 430583)
- [R17] acceptance:ASTRA-5770:6 → parent story:ASTRA-5770 (story ID 430583)

## Assumptions

Not specified in the source.

## Notes

- [R18] Non-normative context from story:ASTRA-5770: the story's stated goal is to let a cash operations manager view branch cash positioning and cash orders by region and branch to focus replenishment and ordering decisions. This is user-story context, not a verified permission or behavior.

## Golden Repo Statements

- [R19] GR-001. cash.cash_order (cash_order_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R20] GR-002. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R21] GR-003. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- [R22] GR-004. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R23] GR-006. The default view lists branches; a region picker filters to a region, and clicking a branch row drills into that branch. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- [R24] GR-007. An Interval control offers presets 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- [R25] GR-008. Custom Start and End date pickers override the preset and add a 'Custom' option. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- [R26] GR-009. All panels respect the selected scope and interval. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- [R27] GR-010. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- [R28] GR-011. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- [R29] GR-012. A 'Low-share devices at risk' card shows the number of low-share devices projected to run empty within a week. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- [R30] GR-013. A search box filters by device, branch, or region name. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_
- [R31] GR-014. Region and branch are selected via the scope switcher, each showing a count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search; `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- [R32] GR-015. The default scope is 'All regions'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_
- [R33] GR-016. `stg.cm_order`, `stg.cm_order_detail` — `CashOrders`, `CashOrderDetails` ∪ their `*History`; `CashOrderRequests.IsEmergency` — `(source_instance_id, CashOrderId)`; `(source_instance_id, CashOrderDetailsId)` — Dedupe on id preferring live; orders are archived daily. `IsEmergency` is captured on first sight (requests are purged daily and their history omits it). Per-terminal state is `CashOrderDetails.TermStatus` _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R34] GR-017. The guidance API specification defines GET /branch-positioning/summary as the branch positioning summary operation, restricted to admin and user roles and reading device-level facts. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [R35] GR-018. The guidance API specification defines GET /branch-positioning/branches as the branches table operation with share spread and flag, accepting locationId, From/To interval, sort, cursor and limit parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [R36] GR-019. The guidance API specification defines GET /branch-positioning/branches/{locationId} as the per-device positioning drill-down for one branch. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [R37] GR-020. The branch positioning operations accept From and To query parameters, which define the interval for the positioning analysis. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [R38] GR-021. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R39] GR-022. Cash Order Management — `GET /cash-orders/summary`, `/cash-orders/levels/{panel}`; `POST /cash-orders/recommendations`, `/recommendations/export` — admin, user — COM-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R40] GR-026. The branch positioning summary reads cash.device_daily_activity and cash.device_projection; the branches list reads the same two tables. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_

Related to this feature, not this feature's own source:
- [R41] GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R42] GR-023. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R43] GR-024. `Scope is never a client parameter. ci-service binds the session's user to the scope views (§11); a device or location outside the caller's scope answers 404, exactly like one that does not exist.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R44] GR-025. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R45] GR-027. The default view level is regions. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- [R46] GR-028. The table reacts to the selected scope and search. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- [R47] GR-029. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R48] GR-030. A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R49] GR-031. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_

Decision checklist:
- [R50] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Data source: settled by GR-001, GR-002, GR-003, GR-004, GR-006, GR-016, GR-017, GR-018, GR-019, GR-021, GR-022, GR-026.
- [R52] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R54] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R56] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R57] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R58] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R59] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R60] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R61] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R62] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R63] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R64] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R65] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R66] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- [R67] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

Decisions needed before coding (not blocking):
- [R68] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R69] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R70] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R71] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R72] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R73] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: What does drilling into a selected branch display? The owned acceptance text does not specify the drill-down content.

Suggested questions (unverified, not blocking):
- [R74] SQ-001. Which behaviors (filters, groupings, displayed measures, ordering) are required to satisfy this story?
- [R75] SQ-002. What page layout, region/branch selection controls, and visualization requirements apply?
- [R76] SQ-003. How is 'branch cash positioning' defined (which measures, which snapshot or day), how are cash orders scoped, and how are regions mapped to branches?
- [R77] SQ-004. What defines the user's "authorized scope" for cash order information (for example, which attributes bound it)? The owned acceptance text does not specify this.
- [R78] SQ-005. What intervals are selectable for positioning analysis, and what is the default interval? The owned acceptance text does not specify this.
- [R79] SQ-006. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
