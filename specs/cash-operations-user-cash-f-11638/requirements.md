## Functional Acceptance Criteria

Non-normative context: the title states the intent that the Cash order management widget list ATMs that need loading so that a cash operations user can order cash before they run empty. This is user-story context only and is not a verified behavior or requirement.

**Open Questions**
- [R1] acceptance:AWSQA18122-19:1: • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order. _(FR-001)_
- [R2] acceptance:AWSQA18122-19:2: • Each entry shows device name, branch and the relevant metric. _(FR-002)_
- [R3] acceptance:AWSQA18122-19:3: • When no devices qualify, the section displays 'None urgent'. _(FR-003)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R4] Source epic context: 11620 "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1) — non-normative parent context.

- [R5] acceptance:AWSQA18122-19:1, acceptance:AWSQA18122-19:2 and acceptance:AWSQA18122-19:3 trace to parent story:AWSQA18122-19 (Story ID 11638).
- [R6] Each obligation is stated once under Functional Acceptance Criteria.

## Assumptions

- [R7] These are configuration, not backlog evidence.

## Notes

- [R8] Golden Repo guidance was provided as reference material only; none of it is restated here as a requirement, and no guidance items are returned.
- [R9] Open Questions consolidated: (1) the criteria for an ATM to be listed as needing loading; (2) the widget's content, layout and interactions; (3) the endpoint(s) and their request/response/error behavior; (4) the data inputs and rules behind the "needs loading" determination.

## Golden Repo Statements

- [R10] GR-001. `REQ-CI-DASH-006` — Dashboard — Dashboard - Cash Order Management Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R11] GR-004. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R12] GR-005. The guidance API spec defines GET /cash-orders/levels/{panel} (atm-cash, branch-cash, atm-acceptor) returning CashLevelRow items, with the ATM cash panel sortable by device, branch, cash, daysUntilEmpty and nextScheduledOrder, defaulting to most urgent first by daysUntilEmpty. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R13] GR-006. GET /cash-orders/summary reads days-until-empty from the materialized projection cash.device_projection. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R14] GR-007. Cash Order Management — ATM cash level (BAP-67) days until empty before next scheduled order _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- [R15] GR-009. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R16] GR-010. Days until empty — `cash.device_projection` — Refresh queued for the touched devices after each run _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R17] GR-011. The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R18] GR-012. Each listed device shows device name, branch, and the relevant metric. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R19] GR-013. When a section has no urgent devices, it displays 'None urgent'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R20] GR-014. ATM Cash Level Status: ATMs projected to run empty before their next scheduled order; no configuration. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- [R21] GR-016. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R22] GR-018. ATM Cash Level Status requires no configuration; ATMs are flagged when projected empty before their next scheduled order. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-006 — Settings - Cash Order Thresholds)_

Related to this feature, not this feature's own source:
- [R23] GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R24] GR-003. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R25] GR-008. CashLevelRow carries device, branch, cash, daysUntilEmpty and a nullable nextScheduledOrder (date, scheduleName) for the ATM cash panel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R26] GR-015. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now". _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- [R27] GR-017. A sortable, paginated table lists ATMs projected to run empty before their next scheduled order. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-003 — Cash Order Management - ATM Cash Level Status)_

Decision checklist:
- [R28] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R29] Data source: settled by GR-005, GR-006, GR-009, GR-010.
- [R30] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R31] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Cash Replenish History).
- [R32] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Displayed content (which figures, how many rows, in what order): settled by GR-011.

Retrieved for this feature but not used as a statement (read before building):
- [R35] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R36] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R38] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R43] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R46] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

Decisions needed before coding (not blocking):
- [R47] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R48] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R49] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R50] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R51] Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R52] SQ-001. Confirm which metric is the 'relevant metric' shown per entry, and how 'projected to run empty before their next scheduled order' and the top-three ordering are determined. (Displayed content is settled by GR-011)
- [R53] SQ-002. What widget content and layout (columns, sorting, empty state, drill-down) apply to the list of ATMs that need loading? No behavioral acceptance is provided.
- [R54] SQ-003. Confirm the data source and contract if one is required. (GR-005, GR-006, GR-009, GR-010 settle this category but do not mention "contract")
- [R55] SQ-004. The ordering used to select the "top 3" ATMs (for example soonest projected empty date) is not specified in the owned acceptance. Confirm the ranking rule. (Displayed content is settled by GR-011)

Open questions resolved by a verified Golden Repo statement:
- [R56] RS-1. Confirm the business rule for selecting the top three ATMs and for projecting depletion before the next scheduled order. — resolved by GR-011: GR-011: The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order.
