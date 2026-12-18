## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-10:1: • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting _(FR-001)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

Not specified in the source.

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R2] Non-normative story context: the Dashboard shows a Cash order management widget; the widget acts as a navigation entry to /forecasting. Out of scope per the story: contents of the cash order management page itself.
- [R3] Reference-only guidance context (not an obligation): the page and widget catalog lists the Cash order management widget with route /forecasting and detail page section Cash Order Management.

- [R4] acceptance:AWSQA18122-10:1 (parent: story:AWSQA18122-10, Story ID 11629) → Functional Acceptance Criteria.

## Assumptions

- [R5] These are configuration, not backlog evidence.
- [R6] Primary story actor: cash operations user. This actor does not establish permissions.

## Notes

Not specified in the source.

## Golden Repo Statements

- [R7] GR-001. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R8] GR-002. `REQ-CI-DASH-006` — Dashboard — Dashboard - Cash Order Management Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R9] GR-008. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R10] GR-009. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R11] GR-012. Cash order management to /forecasting _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R12] GR-013. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R13] GR-014. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_

Related to this feature, not this feature's own source:
- [R14] GR-003. `REQ-CI-COM-002` — Cash Order Management — Cash Order Management - Drill-Down & Search — `req-cash-order-management.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R15] GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R16] GR-005. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R17] GR-006. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R18] GR-007. The Golden Repo OpenAPI describes a POST /cash-orders/recommendations operation (createOrderRecommendation) for Cash Order Management; this is an order-recommendation operation, not a navigation operation for the widget route, and is not in the blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R19] GR-010. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R20] GR-011. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- [R21] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R22] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R23] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R24] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R25] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R26] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R27] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R28] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R29] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R30] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R31] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R32] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- [R33] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R34] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- [R35] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R36] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Decisions needed before coding (not blocking):
- [R38] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R39] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R40] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R41] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R42] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R43] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R44] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R45] SQ-001. Confirm the interaction pattern and expected visible behavior of the Cash order management widget on activation (click, keyboard, or both).
- [R46] SQ-002. Confirm UI acceptance criteria for the widget as a navigation entry (affordance, focus and hover behavior, accessible name). None are supplied as behavioral acceptance.
- [R47] SQ-003. Confirm how the widget's clickable area and visual treatment should be specified.
- [R48] SQ-004. Confirm any non-functional criteria (performance, accessibility, access control) for the navigation; none are supplied.
- [R49] SQ-005. Confirm whether any performance, accessibility, or security expectations apply to the widget navigation.
- [R50] SQ-006. Confirm the acceptance criteria for the navigation behavior (for example, whether the widget click opens /forecasting in the same view, how keyboard activation behaves, and what happens when navigation is unavailable). The story narrative (non-normative context) states only the desired state: clicking the Cash order management widget opens the cash order management detail page at /forecasting.
- [R51] SQ-007. Confirm whether any API call is required when the widget opens /forecasting; none is specified.
