# Feature: As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is titled: "As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device".

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 19 verified Golden Repo statement(s) (GR-001 to GR-019).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor (named in the feature title as a structured user story): cash operations user.

## Feature Development Intent

User-story context (non-normative): the cash operations user wants the dashboard widgets to rearrange to the user's screen size so that they can be read on any device.

## UI Design & Interaction Contract

- • On mobile screens the widgets are arranged in a single column. _(FR-001; Source: acceptance:AWSQA18122-6:1)_
- • On medium screens the widgets are arranged in two columns. _(FR-002; Source: acceptance:AWSQA18122-6:2)_
- • On large screens the widgets are arranged in three columns. _(FR-003; Source: acceptance:AWSQA18122-6:3)_
- • All seven widgets remain visible and reachable at every screen size. _(FR-004; Source: acceptance:AWSQA18122-6:4)_
- • Resizing the window moves the layout between the column counts without losing any widget. _(FR-005; Source: acceptance:AWSQA18122-6:5)_

From the Golden Repo:
- GR-004. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-005. **Accessibility.** A keyboard path, an accessible name, and a visible focus ring are not negotiable against visual preference. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-011. **Empty, loading and error states are part of the composition.** A screen designed only in its happy state is unfinished. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Composition)_
- GR-018. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-019. Responsive widget grid, 1 column xs, 2 md, 3 lg Layout glue bound to `space/*` tokens; no Prism grid component exists _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Common page patterns, mapped)_

Related to this feature, not this feature's own source:
- GR-001. **Background.** The Cash Intelligence prototype (cash-analytics) presents a Dashboard composed of seven clickable summary widgets. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- GR-008. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-009. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-012. **Tables are full-bleed within their container, never truncated.** If a table does not fit, remove columns deliberately or let it scroll in its own region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Composition)_
- GR-016. 1 column on mobile (xs); 2 columns on medium screens (md); 3 columns on large screens (lg); The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-002. The reference API describes GET /dashboard/widgets/{widget}, with the widget path parameter limited to seven values (current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage), and states that the page calls the seven widgets in parallel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-007. The reference API's DashboardWidget schema lists three rows for most widgets and five for the Device Usage widget (maxItems 5). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-003. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-010. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • On mobile screens the widgets are arranged in a single column _(Source: acceptance:AWSQA18122-6:1)_
- [FR2] FR-002. • On medium screens the widgets are arranged in two columns _(Source: acceptance:AWSQA18122-6:2)_
  - GR-017. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [FR3] FR-003. • On large screens the widgets are arranged in three columns _(Source: acceptance:AWSQA18122-6:3)_
- [FR4] FR-004. • All seven widgets remain visible and reachable at every screen size _(Source: acceptance:AWSQA18122-6:4)_
  - GR-015. **User story:** As a cash operations user, I can view an at-a-glance dashboard so that I can assess fleet cash status across all views at once. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- [FR5] FR-005. • Resizing the window moves the layout between the column counts without losing any widget _(Source: acceptance:AWSQA18122-6:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-006. "cash operations user" (Dashboard layout) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- GR-013. **Both themes, all four densities.** Nothing overflows, clips, or loses contrast. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Inspect before you deliver)_
- GR-014. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-015 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: settled by GR-011.
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label: > REQ-CI-ARH-006 — ATM Cash Replenish History - Sort Flagged Table)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • On mobile screens the widgets are arranged in a single column
**Verify:** • On mobile screens the widgets are arranged in a single column.

### Scenario 2: [FR-002] • On medium screens the widgets are arranged in two columns
**Verify:** • On medium screens the widgets are arranged in two columns.

### Scenario 3: [FR-003] • On large screens the widgets are arranged in three columns
**Verify:** • On large screens the widgets are arranged in three columns.

### Scenario 4: [FR-004] • All seven widgets remain visible and reachable at every screen size
**Verify:** • All seven widgets remain visible and reachable at every screen size.

### Scenario 5: [FR-005] • Resizing the window moves the layout between the column counts without losing any widget
**Verify:** • Resizing the window moves the layout between the column counts without losing any widget.

```gherkin
Feature: As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device

  Scenario: FR-001 • On mobile screens the widgets are arranged in a single column
    Then • On mobile screens the widgets are arranged in a single column

  Scenario: FR-002 • On medium screens the widgets are arranged in two columns
    Then • On medium screens the widgets are arranged in two columns

  Scenario: FR-003 • On large screens the widgets are arranged in three columns
    Then • On large screens the widgets are arranged in three columns

  Scenario: FR-004 • All seven widgets remain visible and reachable at every screen size
    Then • All seven widgets remain visible and reachable at every screen size

  Scenario: FR-005 • Resizing the window moves the layout between the column counts without losing any widget
    Then • Resizing the window moves the layout between the column counts without losing any widget
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-6:1 | Scenario 1 | Verify that • On mobile screens the widgets are arranged in a single column. |
| FR-002 | acceptance:AWSQA18122-6:2 | Scenario 2 | Verify that • On medium screens the widgets are arranged in two columns. |
| FR-003 | acceptance:AWSQA18122-6:3 | Scenario 3 | Verify that • On large screens the widgets are arranged in three columns. |
| FR-004 | acceptance:AWSQA18122-6:4 | Scenario 4 | Verify that • All seven widgets remain visible and reachable at every screen size. |
| FR-005 | acceptance:AWSQA18122-6:5 | Scenario 5 | Verify that • Resizing the window moves the layout between the column counts without losing any widget. |
| GR-001..GR-019 | 19 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Whether the "cash operations user" label is a distinct role or a descriptive label for Admin/User is not stated (source OQ-012). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- OQ-002. [BLOCKING] Question: Open question source OQ-021: whether WCAG 2.2 AA is the Cash Intelligence accessibility requirement is undecided, which bears on the structural accessibility context at every breakpoint. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-015 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which devices (for example desktop, tablet, phone) count as "any device" for this feature?
- SQ-002. Does Cash Intelligence require WCAG 2.2 Level AA for the dashboard layout, who tests the assembled product, and what may be stated to customers (OQ-021, OQ-005)? This concerns the unspecified accessibility standard for the context in acceptance:AWSQA18122-6:6.
- SQ-003. Confirm whether this unresolved detail is required (acceptance:AWSQA18122-6:6): 6 (structural context): Layout remain accessible and usable at every breakpoint, following the platform accessibility guidance.
- SQ-004. OQ-013 — The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? — REQ-CI-DASH-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-005. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:11625 — feature: As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device
- story:AWSQA18122-6 — story: As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device
- acceptance:AWSQA18122-6:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-6:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-6:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-6:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-6:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 19 verdict(s) logged; changed: 3 statement(s) moved to related; 1 settled decision(s) reopened; 2 suggestion(s) dropped.
