## Functional Acceptance Criteria

Non-normative user-story context (from the feature title; not a verified behavior or permission): the primary persona is a device operations user who wants to see TCR device health and usage with uptime and utilization classifications so that imbalances and errors can be found.

**Open Questions**
- [R1] acceptance:ASTRA-5771:1: • Users can select scope and date range for TCR health and usage views _(FR-001)_
- [R2] acceptance:ASTRA-5771:2: • Devices are classified by uptime and utilization and shown in a quadrant view with details _(FR-002)_
- [R3] acceptance:ASTRA-5771:3: • Imbalances and errors are listed for devices within the user's authorized scope _(FR-003)_
- [R4] acceptance:ASTRA-5771:4: • Users can export the TCR health and usage results _(FR-004)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**
- [R5] acceptance:ASTRA-5771:5: • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications _(FR-005)_

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R6] feature:430584 — feature "As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors" (state: New). Source epic: 430569 / ASTRA-5756 "Scoped Cash Visibility and TCR Device Health Insight". Selected work item IDs: 430566, 430567, 430569, 430584.
- [R7] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

| Source point | Parent | Canonical section |
|---|---|---|
| acceptance:ASTRA-5771:1 | story:ASTRA-5771 | Functional Acceptance Criteria |
| acceptance:ASTRA-5771:2 | story:ASTRA-5771 | Functional Acceptance Criteria |
| acceptance:ASTRA-5771:3 | story:ASTRA-5771 | Functional Acceptance Criteria |
| acceptance:ASTRA-5771:4 | story:ASTRA-5771 | Functional Acceptance Criteria |
| acceptance:ASTRA-5771:5 | story:ASTRA-5771 | API and Integration Acceptance Criteria |

## Assumptions

Not specified in the source.

## Notes

- [R8] Story state is New; story points are not provided.
- [R9] The story's key functionality list (scope and date selection, uptime and utilization classifications, quadrant details, imbalance and error listings, export) and the design prompt are narrative/non-normative; they are not behavioral acceptance obligations and are not restated as requirements here.

## Golden Repo Statements

- [R10] GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R11] GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R12] GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R13] GR-004. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R14] GR-006. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R15] GR-007. Load/unload is replenishment, not usage. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R16] GR-008. The page includes TCR devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R17] GR-009. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R18] GR-010. The gauge, table, and exports respect the current scope and period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R19] GR-011. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R20] GR-012. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- [R21] GR-013. Selecting a quadrant reveals the detail table for that group. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- [R22] GR-014. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R23] GR-016. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R24] GR-017. GET /tcr-usage/quadrants returns device counts per uptime/utilization quadrant for TCRs only, taking location and From/To date parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R25] GR-018. GET /tcr-usage/devices returns the quadrant detail table, requiring a quadrant query parameter, with location, date range, sort and paging parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R26] GR-019. GET /tcr-usage/export exports either the transactions CSV or the usage report CSV, selected by the report parameter, with location and date range parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R27] GR-021. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R28] GR-005. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R29] GR-015. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R30] GR-020. Scope is bound server-side to the session user; out-of-scope devices or locations answer 404. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

Decision checklist:
- [R31] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Data source: settled by GR-002, GR-003, GR-004, GR-006, GR-016, GR-017, GR-018, GR-019, GR-021.
- [R33] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Role mapping: settled by GR-002.
- [R35] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R38] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R39] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R40] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R41] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R42] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R43] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R44] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R45] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)

Golden Repo questions, conflicts and decisions:
- [R46] [BLOCKING] Question: Ranges for uptime/utilization classification thresholds and rule parameters are not stated in the guidance (architecture Q47).
- [R47] [BLOCKING] Question: How service providers are scoped to TCR/TCD device models remains open (Q2), affecting which devices a Service Provider sees in health and usage views.
- [R48] [BLOCKING] Conflict: Service-provider scoping conflict: requirements scope providers by device model while Link links them per device (Q2).
- [R49] [BLOCKING] Question: Open question recorded in guidance: whether the 97% uptime cutoff assumes wall-clock uptime, since downtime is clipped to branch hours (stricter than wall-clock).

Decisions needed before coding (not blocking):
- [R50] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R51] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R52] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which behaviors (scope and date selection, classifications, quadrant details, imbalance and error listings, export) are to be accepted as requirement-grade?
- [R53] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R54] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R55] SQ-001. Are the screen components described in the story's design prompt (classification badges, 2x2 quadrant chart, Quadrant Details side panel, Imbalances and Errors tabs, CSV export button, loading/empty/error states) intended to be acceptance-level requirements? They appear only in the design prompt, which is not behavioral acceptance.
- [R56] SQ-002. Which TCR health, usage and export endpoints apply to this story?
- [R57] SQ-003. What are the exact definitions and thresholds for the uptime and utilization classifications, and the rules for imbalances and errors?
- [R58] SQ-004. Are there performance, security, scope-restriction, or access-control acceptance criteria for this story? None are supplied as behavioral acceptance.
- [R59] SQ-005. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
