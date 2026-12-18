# Feature: As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature delivers a Cash Intelligence Dashboard page that presents seven summary widgets for a cash operations user. The behavioral obligations for the page are stated once in Functional Requirements (acceptance:AWSQA18122-5:1 to acceptance:AWSQA18122-5:8). Structural context is cited by ID (acceptance:AWSQA18122-5:9 to acceptance:AWSQA18122-5:12) and recorded in Source References.

This specification carries 8 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007, NFR-001) and 34 verified Golden Repo statement(s) (GR-001 to GR-034).

## Scope

Out of scope: see acceptance:AWSQA18122-5:12 (recorded in Source References).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: cash operations user (named as the persona of the parent user story only; this does not establish any permission).
- Data visibility scoping by role and assigned scope is stated once under Functional Requirements (acceptance:AWSQA18122-5:4).

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-015. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story context (non-normative): as a cash operations user, the goal is a Dashboard with seven summary widgets to see cash operations across all views at a glance.

## UI Design & Interaction Contract

- • Dashboard page displays a 'Dashboard' heading with descriptive subtext. _(FR-001; Source: acceptance:AWSQA18122-5:1)_
- • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage. _(FR-002; Source: acceptance:AWSQA18122-5:2)_
- • Each widget displays an icon, a title and a divider above its content. _(FR-003; Source: acceptance:AWSQA18122-5:3)_
- • Each widget shows only data within the signed-in user's role and assigned scope. _(FR-004; Source: acceptance:AWSQA18122-5:4)_
- • Where a widget offers branch selection, only branches that have forecasts can be selected. _(FR-005; Source: acceptance:AWSQA18122-5:6)_
- • A widget with no data shows the source-defined empty state instead of an error. _(FR-006; Source: acceptance:AWSQA18122-5:7)_

From the Golden Repo:
- GR-013. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-019. The widget displays total cash across all devices, formatted as USD with no decimal places. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- GR-020. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- GR-023. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- GR-024. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-025. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-028. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-033. A dashboard built from a row of identical metric boxes, none more important than the others. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Reject generated-UI reflexes)_
- GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- GR-014. Current device inventory — `/inventory`; Historical EOD inventory — `/historical`; ATM cash replenish history — `/replenish-history`; Cash order management — `/forecasting`; Overstock analysis — `/overstock`; TCR device health — `/health`; Device usage — `/usage` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-027. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

## API Contract

From the Golden Repo:
- GR-001. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-002. Dashboard — One request per widget, run in parallel (§15 rule 3) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-005. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-006. The guidance API specification defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget), returning one dashboard widget; the page calls the seven in parallel. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

Related to this feature, not this feature's own source:
- GR-007. The widget path parameter is one of seven values: current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-009. The DashboardWidget schema requires widget and configVersion and carries headline, top (maxItems 5), and asOf. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Business rules for this feature are the behavioral obligations stated once under Functional Requirements, in particular role/scope visibility (acceptance:AWSQA18122-5:4), threshold use from the active configuration version (acceptance:AWSQA18122-5:5), branch selection restricted to branches that have forecasts (acceptance:AWSQA18122-5:6) and the no-data empty state (acceptance:AWSQA18122-5:7). Related configuration context is cited by ID: acceptance:AWSQA18122-5:10. No further rules are source-backed.

From the Golden Repo:
- GR-003. `REQ-CI-DASH-001` — Dashboard — Dashboard - View Summary Layout — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2). Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-030. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-032. Every page query joins the caller's scope view (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

Related to this feature, not this feature's own source:
- GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-018. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation)_

## Data Model & Validation

From the Golden Repo:
- GR-026. Dashboard (`DASH`) — the tables of the areas below — as below — `small` seed _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-031. Dashboard — Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` — Widget totals and top 3s _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • Dashboard page displays a 'Dashboard' heading with descriptive subtext _(Source: acceptance:AWSQA18122-5:1)_
  - GR-010. The page displays a 'Dashboard' heading with descriptive subtext. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- [FR2] FR-002. • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage _(Source: acceptance:AWSQA18122-5:2)_
  - GR-011. 1 column on mobile (xs); 2 columns on medium screens (md); 3 columns on large screens (lg) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [FR3] FR-003. • Each widget displays an icon, a title and a divider above its content _(Source: acceptance:AWSQA18122-5:3)_
  - GR-012. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [FR4] FR-004. • Each widget shows only data within the signed-in user's role and assigned scope _(Source: acceptance:AWSQA18122-5:4)_
- [FR5] FR-005. • Where a widget offers branch selection, only branches that have forecasts can be selected _(Source: acceptance:AWSQA18122-5:6)_
- [FR6] FR-006. • A widget with no data shows the source-defined empty state instead of an error _(Source: acceptance:AWSQA18122-5:7)_
  - GR-021. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
  - GR-022. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [FR7] FR-007. • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance _(Source: acceptance:AWSQA18122-5:8)_

## Non-Functional Requirements

- NFR-001. • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget _(Source: acceptance:AWSQA18122-5:5)_
  - GR-016. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
  - GR-017. The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-005, GR-006, GR-031.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only)); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))

## Acceptance Scenarios

### Scenario 1: [FR-001] • Dashboard page displays a 'Dashboard' heading with descriptive subtext
**Verify:** • Dashboard page displays a 'Dashboard' heading with descriptive subtext.

### Scenario 2: [FR-002] • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage
**Verify:** • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage.

### Scenario 3: [FR-003] • Each widget displays an icon, a title and a divider above its content
**Verify:** • Each widget displays an icon, a title and a divider above its content.

### Scenario 4: [FR-004] • Each widget shows only data within the signed-in user's role and assigned scope
**Verify:** • Each widget shows only data within the signed-in user's role and assigned scope.

### Scenario 5: [FR-005] • Where a widget offers branch selection, only branches that have forecasts can be selected
**Verify:** • Where a widget offers branch selection, only branches that have forecasts can be selected.

### Scenario 6: [FR-006] • A widget with no data shows the source-defined empty state instead of an error
**Verify:** • A widget with no data shows the source-defined empty state instead of an error.

### Scenario 7: [FR-007] • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance
**Verify:** • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance.

### Scenario 8: [NFR-001] • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget
**Verify:** • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget.

```gherkin
Feature: As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance

  Scenario: FR-001 • Dashboard page displays a 'Dashboard' heading with descriptive subtext
    Then • Dashboard page displays a 'Dashboard' heading with descriptive subtext

  Scenario: FR-002 • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage
    Then • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage

  Scenario: FR-003 • Each widget displays an icon, a title and a divider above its content
    Then • Each widget displays an icon, a title and a divider above its content

  Scenario: FR-004 • Each widget shows only data within the signed-in user's role and assigned scope
    Then • Each widget shows only data within the signed-in user's role and assigned scope

  Scenario: FR-005 • Where a widget offers branch selection, only branches that have forecasts can be selected
    Then • Where a widget offers branch selection, only branches that have forecasts can be selected

  Scenario: FR-006 • A widget with no data shows the source-defined empty state instead of an error
    Then • A widget with no data shows the source-defined empty state instead of an error

  Scenario: FR-007 • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance
    Then • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance

  Scenario: NFR-001 • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget
    Then • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-5:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-5:2 | Scenario 2 | Verify that • Dashboard displays exactly seven widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health and Device usage. |
| FR-003 | acceptance:AWSQA18122-5:3 | Scenario 3 | Verify that • Each widget displays an icon, a title and a divider above its content. |
| FR-004 | acceptance:AWSQA18122-5:4 | Scenario 4 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-004. |
| FR-005 | acceptance:AWSQA18122-5:6 | Scenario 5 | Verify that • Where a widget offers branch selection, only branches that have forecasts can be selected. |
| FR-006 | acceptance:AWSQA18122-5:7 | Scenario 6 | Verify that • A widget with no data shows the source-defined empty state instead of an error. |
| FR-007 | acceptance:AWSQA18122-5:8 | Scenario 7 | Verify that • Widget content is readable and operable by assistive technology in line with the platform accessibility guidance. |
| NFR-001 | acceptance:AWSQA18122-5:5 | Scenario 8 | Verify that • Widget figures use the thresholds from the active configuration version, so a changed and activated threshold is reflected in the widget. |
| GR-001..GR-034 | 34 Golden Repo statements (17 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: source OQ-004 leaves the Dashboard route itself and other page routes unstated. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: source OQ-005: no NFRs stated in the canonical source; accessibility conformance level is open (source OQ-021). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: source OQ-012: the cash operations user actor is not mapped to a defined role. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: source OQ-013 asks whether two pages lacking widgets is intended. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: source OQ-003 naming inconsistencies affecting the TCR device health and Device usage widgets. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which backend endpoint(s) supply each of the seven widgets' data, and what are the request, response and error shapes?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: What exact totals and top-3 list contents does each widget show, and which thresholds drive them?

Suggested questions (unverified, not blocking):
- SQ-001. Which "views" must the Dashboard summarize "across all views at a glance", and what navigation from widgets to those views is required?
- SQ-002. Which roles may access the Dashboard? Confirm access for the cash operations user persona and any scoping behavior, since no acceptance supports a permission statement.
- SQ-003. What loading, error, and empty states must each widget show?
- SQ-004. Which application types apply to this feature? None are selected in the job settings.
- SQ-005. Confirm whether the story's technical considerations (widgets loaded independently and in parallel, values reflecting the active configuration version) are required behavior.
- SQ-006. Which widgets apply branch selection, and is only-branches-with-forecasts selection required for the cash order widget?

## Source References

- feature:11624 — feature: As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance
- story:AWSQA18122-5 — story: As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance
- acceptance:AWSQA18122-5:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:7 — normative backlog acceptance obligation
- acceptance:AWSQA18122-5:8 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 42 verdict(s) logged; changed: 3 settled decision(s) reopened; 6 suggestion(s) dropped.
