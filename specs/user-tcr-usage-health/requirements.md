## Functional Acceptance Criteria

Non-normative user-story context (from the feature title, not a verified behavior): a user wants TCR usage health views with scope and date selection to see uptime, utilization, imbalances and errors for the devices they are allowed to view.

**Open Questions**
- [R1] acceptance:ASTRA-5774:1: • System lets the user select a scope and a date range for the TCR usage health view _(FR-001)_
- [R2] acceptance:ASTRA-5774:2: • System classifies each device's uptime and utilization and shows the classification in the view _(FR-002)_
- [R3] acceptance:ASTRA-5774:3: • System shows quadrant details that group devices by their uptime and utilization classifications _(FR-003)_
- [R4] acceptance:ASTRA-5774:4: • System shows device imbalances and errors for the selected scope and date range _(FR-004)_
- [R5] acceptance:ASTRA-5774:5: • System exports the displayed TCR usage health results _(FR-005)_
- [R6] acceptance:ASTRA-5774:6: • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models _(FR-006)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Non-normative note: the story's technical considerations state that the view and its export are filtered by the same role, institution, tenant, location and serviced-device-model restrictions as every other page. This is not a behavioral acceptance obligation and is not asserted here as a requirement.

**Open Questions**

## Traceability

- [R7] acceptance:ASTRA-5774:1 — parent story:ASTRA-5774
- [R8] acceptance:ASTRA-5774:2 — parent story:ASTRA-5774
- [R9] acceptance:ASTRA-5774:3 — parent story:ASTRA-5774
- [R10] acceptance:ASTRA-5774:4 — parent story:ASTRA-5774
- [R11] acceptance:ASTRA-5774:5 — parent story:ASTRA-5774
- [R12] acceptance:ASTRA-5774:6 — parent story:ASTRA-5774

## Assumptions

- [R13] These are admitted configuration, not backlog source evidence.

## Notes

- [R14] Requirements for this feature must be added once behavioral acceptance criteria are supplied.

## Golden Repo Statements

- [R15] GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R16] GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-003. with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R18] GR-005. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R19] GR-006. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R20] GR-007. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R21] GR-008. The scope switcher drills region to branch. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R22] GR-009. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- [R23] GR-010. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- [R24] GR-011. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- [R25] GR-012. An empty-state message is shown when no TCRs are in the group for the current scope and period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- [R26] GR-013. Clicking an error badge opens a dialog grouping errors by message with Occurrences, Total Downtime (Min), and Error Descriptions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)_
- [R27] GR-014. The filename follows the pattern 'Meridian Bank TCR-TCD Usage Report {date}.csv'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)_
- [R28] GR-015. "Imbalanced" when left/right usage differ by more than 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-11 TCR Usage Health quadrants (REQ-CI-TUH-002, -003))_
- [R29] GR-016. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R30] GR-017. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R31] GR-019. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R32] GR-021. Guidance describes a quadrants read for TCR Usage Health that takes locationId and a from/to period and returns device counts per quadrant plus configVersion. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R33] GR-022. The quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R34] GR-023. The quadrant detail operation reads cash.device_daily_activity and health.device_error_event (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R35] GR-024. The device errors operation reads health.device_error_event and ref.error_code (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R36] GR-025. The export operation for TCR Usage Health produces either a transactions CSV or a usage report CSV selected by the report parameter. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R37] GR-026. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R38] GR-027. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R39] GR-028. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R40] GR-029. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R41] GR-030. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R42] GR-004. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R43] GR-018. TCR Usage Health — `device_daily_activity`, `device_error_event` — Uptime %, utilization quadrant, imbalance _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R44] GR-020. `source_refs:; "SRC-CONF-CIR-001 §TCR Usage Health"` _(related, not this feature's source; Golden Repo approved design, confirm: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — Introduction)_

Decision checklist:
- [R45] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Data source: settled by GR-002, GR-003, GR-005, GR-006, GR-019, GR-022, GR-023, GR-024, GR-026, GR-027, GR-029, GR-030.
- [R47] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R49] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Empty state: settled by GR-012.
- [R51] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R52] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R53] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R54] `products/cash-intelligence/data/data-processing-flow.md` (3.2 Data processing flow)
- [R55] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R56] `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R57] `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- [R58] `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis > REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)
- [R59] `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` (1. The widget displays two metrics for the last 90 days: > REQ-CI-DASH-009 — Overview - Device Usage Widget)
- [R60] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R61] `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- [R62] `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- [R63] `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

Golden Repo questions, conflicts and decisions:
- [R64] [BLOCKING] Question: source OQ-003: canonical page name for TCR usage health is unresolved.
- [R65] [BLOCKING] Question: source OQ-029: whether the scope carries over to TCR-only pages is unresolved.
- [R66] [BLOCKING] Question: Whether the 97% uptime cutoff assumes wall-clock uptime is open (§16 Q19), since uptime is clipped to branch hours.

Decisions needed before coding (not blocking):
- [R67] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R68] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R69] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which access-scoping rule limits the devices a user may view ("devices I am allowed to view")? The title mentions it, but no behavioral acceptance specifies it.
- [R70] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which endpoints, request/response shapes, and error behavior serve the TCR usage health views and their export?
- [R71] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R72] SQ-001. Confirm them.
