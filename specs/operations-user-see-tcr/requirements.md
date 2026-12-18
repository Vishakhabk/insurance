## Functional Acceptance Criteria

Non-normative user-story context: the operations user wants visibility of TCR/TCD device health and branch cash positioning in order to act on downtime and cash imbalances. This context establishes no verified behavior or permission.

**Open Questions**
- [R1] acceptance:ASTRA-5787:1: • System shows each TCR/TCD device's health and downtime against the configured downtime threshold _(FR-001)_
- [R2] acceptance:ASTRA-5787:2: • System shows TCR usage health for the selected scope and period _(FR-002)_
- [R3] acceptance:ASTRA-5787:3: • System shows each branch's cash position against the configured thresholds _(FR-003)_
- [R4] acceptance:ASTRA-5787:4: • System shows overview widgets that link to their detail pages _(FR-004)_
- [R5] acceptance:ASTRA-5787:5: • System applies the tenant's configured thresholds and records the configuration version used for each computed figure _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R6] feature:430944 — "As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances" (state: New). Source epic: 430937 "Scoped cash and device visibility" (ASTRA-5780).
- [R7] Reference-only acceptance source points: none.
- [R8] Structural context acceptance source points: none.

- [R9] acceptance:ASTRA-5787:1 — parent story:ASTRA-5787 — TCR/TCD device health and downtime vs threshold
- [R10] acceptance:ASTRA-5787:2 — parent story:ASTRA-5787 — TCR usage health for selected scope and period
- [R11] acceptance:ASTRA-5787:3 — parent story:ASTRA-5787 — branch cash position vs thresholds
- [R12] acceptance:ASTRA-5787:4 — parent story:ASTRA-5787 — overview widgets linking to detail pages
- [R13] acceptance:ASTRA-5787:5 — parent story:ASTRA-5787 — tenant thresholds applied and configuration version recorded

## Assumptions

Not specified in the source.

## Notes

- [R14] Open Questions are consolidated above under the Functional, UI, API, Business Logic, and Non-Functional headings.

## Golden Repo Statements

- [R15] GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R16] GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-003. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R18] GR-004. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R19] GR-005. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R20] GR-006. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- [R21] GR-007. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- [R22] GR-008. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- [R23] GR-009. Each widget is a single clickable action area. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Overview - Navigate to Detail Pages)_
- [R24] GR-010. TCR device health — `/cash/maintenance/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Overview widgets (seven, per REQ-CI-DASH-001/-002))_
- [R25] GR-011. Branch Cash Positioning — Devices not on a scheduled order; overstocked TCRs — No route stated (source OQ-004) _(Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without an Overview widget or stated route)_
- [R26] GR-012. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R27] GR-013. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R28] GR-014. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R29] GR-015. A branch is flagged only when the spread is at or above the configurable branch cash variance threshold AND the branch has at least one overstocked TCR AND the branch as a whole is not overstocked. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)_
- [R30] GR-016. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- [R31] GR-017. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Configure - TCR Maintenance Downtime Threshold)_
- [R32] GR-018. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R33] GR-019. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R34] GR-020. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R35] GR-023. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- [R36] GR-026. The guidance endpoint map lists GET /tcr-health/summary and /tcr-health/flagged for TCR Device Health, for admin, user and service provider roles. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R37] GR-027. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R38] GR-028. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R39] GR-029. The TCR health summary reads health.downtime_episode and ops.device_rule_state, and returns a configVersion with its counts. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- [R40] GR-030. The TCR usage quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours, and returns a configVersion. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R41] GR-031. `REQ-CI-DASH-002` — Overview — Overview - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- [R42] GR-021. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- [R43] GR-022. The page includes ATM devices only. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- [R44] GR-024. GET /dashboard/widgets/{widget} serves each dashboard overview widget (including tcr-health and device-usage), computed from the same sources as the detail page. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R45] GR-025. `Thresholds come from the active configuration version (§10.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

Decision checklist:
- [R46] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Data source: settled by GR-002, GR-004, GR-020, GR-026, GR-027, GR-028, GR-029, GR-030.
- [R48] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Role mapping: settled by GR-002, GR-003.
- [R50] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Empty state: settled by GR-008.
- [R52] Displayed content (which figures, how many rows, in what order): settled by GR-007.

Retrieved for this feature but not used as a statement (read before building):
- [R53] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)
- [R54] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down)
- [R55] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- [R56] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R57] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R58] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- [R59] `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` (Cash Intelligence — seed data for development and tests > 3. What each set fills)
- [R60] `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- [R61] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R62] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R63] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R64] `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

Golden Repo questions, conflicts and decisions:
- [R65] Question: Naming of the TCR/TCD device health and usage pages is inconsistent across the source and 'TCD' is never defined.
- [R66] [BLOCKING] Question: Routes for Branch Cash Positioning and TCR Usage Health are not stated.
- [R67] Question: Open question: whether the 97% uptime cutoff assumes wall-clock uptime, since uptime is computed clipped to branch location hours.

Decisions needed before coding (not blocking):
- [R68] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R69] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R70] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which endpoints serve each behavioral obligation, and what are their request, response, and error behaviors?

Suggested questions (unverified, not blocking):
- [R71] SQ-001. What business rules define "device health", "downtime" and "cash imbalance" for this feature? None are stated in owned behavioral evidence.
- [R72] SQ-002. Are tenant-configured thresholds with documented defaults, and the configuration version carried on figures, required behaviors? This appears only in the story's technical considerations, which are not behavioral acceptance.
- [R73] SQ-003. Are there non-functional targets for this feature? Guidance notes that non-functional requirements are not stated anywhere in the source (OQ-005); none are asserted here.
- [R74] SQ-004. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R75] SQ-005. OQ-004 — Routes are stated only for the seven widget pages. What are the routes for Branch Cash Positioning, TCR Usage Health, Configure (v30: Settings) and Profile? Version 31 changed the seven widget routes (now under /cash/position and /cash/maintenance) but still states no others, and none for the Alert log (OQ-030). — REQ-CI-DASH-002 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
