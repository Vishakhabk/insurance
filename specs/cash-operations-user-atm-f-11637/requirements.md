## Functional Acceptance Criteria

Non-normative context (feature title only, not a verified behavior): a cash operations user wants the ATM cash replenish history widget to list the top 3 flagged ATMs so that machines driving unscheduled orders are visible.

**Open Questions**
- [R1] acceptance:AWSQA18122-18:1: • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first. _(FR-001)_
- [R2] acceptance:AWSQA18122-18:2: • Each entry shows device name, branch and unscheduled order count. _(FR-002)_
- [R3] acceptance:AWSQA18122-18:4: • When no ATMs are flagged, the widget displays 'None flagged'. _(FR-004)_

## UI Acceptance Criteria

No other source-backed UI items.

**Open Questions**
- [R4] acceptance:AWSQA18122-18:3: • The count is displayed in the alert colour. _(FR-003)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] acceptance:AWSQA18122-18:1 (parent story:AWSQA18122-18, Story ID 11637): top-3 flagged ATM ranking — Functional Acceptance Criteria.
- [R6] acceptance:AWSQA18122-18:2 (parent story:AWSQA18122-18): entry content — Functional Acceptance Criteria.
- [R7] acceptance:AWSQA18122-18:3 (parent story:AWSQA18122-18): alert colour for count — UI Acceptance Criteria.
- [R8] acceptance:AWSQA18122-18:4 (parent story:AWSQA18122-18): empty state — Functional Acceptance Criteria.

## Assumptions

Not specified in the source.

## Notes

## Golden Repo Statements

- [R9] GR-001. The Golden Repo OpenAPI describes a summary-cards operation for ATM Cash Replenish History returning flaggedAtms, atms, totalOrders, scheduled, unscheduled and unscheduledCost, with orders classified against the device's replenish schedule. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R10] GR-002. The Golden Repo OpenAPI describes a flagged-ATMs list operation (listFlaggedAtms) for ATM Cash Replenish History, defaulting to descending unscheduled order sort; this is reference material, not an admitted blueprint operation. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R11] GR-003. Each flagged ATM item in the reference OpenAPI carries device, region, scheduleName, scheduledDay, totalOrders, scheduled and unscheduled. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R12] GR-004. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R13] GR-006. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R14] GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R15] GR-009. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R16] GR-010. v_cash_order_classified.ci_schedule_class — D — Current schedule rule's weekday mask vs order weekday _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R17] GR-011. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R18] GR-013. When no ATMs are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_

Related to this feature, not this feature's own source:
- [R19] GR-005. `REQ-CI-ARH-005` — ATM Cash Replenish History — ATM Cash Replenish History - Flagged ATMs Table — `req-atm-cash-replenish-history.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R20] GR-007. The DashboardWidget schema has widget, headline totals, top rows, asOf and configVersion; no endpoint path for the replenish-history widget is stated in the delivered chunks. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R21] GR-012. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- [R22] GR-014. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- [R23] GR-015. ATMs with no schedule have all orders counted as unscheduled. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- [R24] GR-016. The widget lists the top 3 devices by cash on hand. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

Decision checklist:
- [R25] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R26] Data source: settled by GR-008, GR-009, GR-010.
- [R27] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R28] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- [R29] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R30] Empty state: settled by GR-013.
- [R31] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R32] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R33] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R34] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R35] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R36] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R38] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Non-goals and exclusions)
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R40] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R42] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R43] `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` (Domain Model > Device types named in the source)

Decisions needed before coding (not blocking):
- [R44] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R45] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R46] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R47] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R48] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: Confirm the columns or fields shown for each of the top 3 flagged ATMs in the widget. / Confirm the date range or time period over which the top 3 are computed.

Suggested questions (unverified, not blocking):
- [R49] SQ-001. Confirm which Dashboard widget the "ATM cash replenish history widget" refers to and where it appears.
- [R50] SQ-002. Confirm the scheduled-versus-unscheduled order classification and the unscheduled-order threshold that determine whether an ATM is flagged.
- [R51] SQ-003. Confirm the widget behavior when fewer than 3 ATMs are flagged and when none are flagged (empty state).
- [R52] SQ-004. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
