## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-11:1: • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock _(FR-001)_
- [R2] acceptance:AWSQA18122-11:3: • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support _(FR-003)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**
- [R3] acceptance:AWSQA18122-11:2: • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups _(FR-002)_

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R4] feature:11630 — "As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash" (parent epic 11620: Cash Intelligence Dashboard and Widget Navigation, externalId AWSQA18122-1).
- [R5] Behavioral acceptance source-point IDs: none. Reference-only acceptance IDs: none. Structural context acceptance IDs: none.

| Source point | Obligation location | Parent |
|---|---|---|
| acceptance:AWSQA18122-11:1 | Functional Acceptance Criteria | story:AWSQA18122-11 |
| acceptance:AWSQA18122-11:2 | Business Logic and Data Acceptance Criteria | story:AWSQA18122-11 |
| acceptance:AWSQA18122-11:3 | Functional Acceptance Criteria | story:AWSQA18122-11 |

## Assumptions

- [R6] Application type and platform context cannot be narrowed further because no application types were selected.

## Notes

- [R7] Non-normative context: the primary persona named in the story is an analyst whose goal is to open the Overstock analysis widget's detail page at /overstock to analyze excess cash. This establishes no permissions or verified behavior.
- [R8] Open Questions (consolidated): (1) What behavior is required on widget activation and what must /overstock display? (2) Are any API operations required? (3) Are any role restrictions required for /overstock?

## Golden Repo Statements

- [R9] GR-001. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R10] GR-002. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R11] GR-003. The architecture API specification exposes a dashboard widget endpoint with an overstock widget value in its enum, serving widget totals and top-3 lists. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R12] GR-007. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R13] GR-008. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R14] GR-009. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R15] GR-012. Overstock analysis to /overstock _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R16] GR-013. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R17] GR-014. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R18] GR-016. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- [R19] GR-017. Overstock lookback — 90 days — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R20] GR-018. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R21] GR-019. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- [R22] GR-004. The architecture API specification defines Overstock Analysis detail-page endpoints /overstock/summary, /overstock/chart and /overstock/flagged. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R23] GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R24] GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R25] GR-010. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R26] GR-011. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R27] GR-015. Excluded from Overstock Analysis; the Device Usage widget lists non-coin-dispenser devices. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R28] GR-020. Overstock flagging mirrors the Overstock Analysis rule (acceptable discrepancy subtracted before comparison). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)_

Decision checklist:
- [R29] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R30] Data source: settled by GR-019.
- [R31] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R33] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Empty state: settled by GR-018.
- [R35] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R36] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R37] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R38] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R44] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Screens)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Decisions needed before coding (not blocking):
- [R48] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R49] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R50] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R51] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R52] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R53] SQ-001. Exclusion obligation acceptance:AWSQA18122-11:3 is stated under Functional Acceptance Criteria and is not restated here.
- [R54] SQ-002. Which API operations (METHOD /path), request/response behavior and error behavior back the /overstock page and its device-level data reads?
- [R55] SQ-003. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R56] RS-1. What behavior is required when the analyst activates the Overstock analysis widget (e.g., same-tab navigation to /overstock, state or filter carry-over)? — resolved by GR-007, GR-012, GR-013: GR-007: Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded GR-012: Overstock analysis to /overstock GR-013: Overstock analysis — `/overstock`
