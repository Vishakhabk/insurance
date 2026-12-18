# Feature: As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 11627 (feature:11627) is titled: "As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends".

This specification carries 9 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-009) and 35 verified Golden Repo statement(s) (GR-001 to GR-035).

## Scope

In scope: the widget-to-page navigation and the widget/page obligations listed under Functional Requirements (acceptance:AWSQA18122-8:1 to :9).

Out of scope (structural context acceptance:AWSQA18122-8:15, recorded in Source References): the content, chart and filters of the Historical EOD inventory detail page itself.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the feature title, "As a cash operations user"): a cash operations user. This names the persona only; it does not establish permissions or behaviors.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-006. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): a cash operations user wants the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so they can drill into end-of-day balance trends. No source-backed development intent beyond this story context.

## UI Design & Interaction Contract

- • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical. _(FR-001; Source: acceptance:AWSQA18122-8:1)_
- • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target. _(FR-002; Source: acceptance:AWSQA18122-8:2)_
- • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it. _(FR-003; Source: acceptance:AWSQA18122-8:3)_
- • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members. _(FR-006; Source: acceptance:AWSQA18122-8:6)_
- • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user. _(FR-007; Source: acceptance:AWSQA18122-8:7)_
- • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand. _(FR-008; Source: acceptance:AWSQA18122-8:8)_
- • Opening /historical directly shows the same page that the widget opens. _(FR-009; Source: acceptance:AWSQA18122-8:9)_

From the Golden Repo:
- GR-001. `REQ-CI-DASH-004` — Dashboard — Dashboard - Historical EOD Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-017. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-022. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-032. `global/03-engineering-architecture/prism-design-rules.md` — global — source-backed, verbatim ai-resources/design.md — Composing or reviewing any screen; the token vocabulary and the component status list _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Where Prism lives in this repository)_
- GR-033. **Bind to the semantic layer, never to a primitive.** `bg/primary/default`, not `color/blue/600`. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- GR-034. **Never invent a token or a component.** If what you need is not in `design.md`, stop and ask. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- GR-035. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- GR-007. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-018. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- GR-024. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

## API Contract

From the Golden Repo:
- GR-004. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-008. The guidance API specification defines GET /dashboard/widgets/{widget} for one dashboard widget, with a path enum that includes historical-eod. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

Related to this feature, not this feature's own source:
- GR-003. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-012. The Historic EOD Inventory API tag defines /eod/denominations and /eod/export operations used by the detail page; the detail page content is out of scope for this story. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-009. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-010. `Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-027. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-031. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_

Related to this feature, not this feature's own source:
- GR-025. Filter a device drill by the device's own `location_id` (a coin sits in its TCR's branch); join aggregates on `device_id`. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-026. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, computed or roll-up-derived columns (`v_device_rollup.rollup_*` is a `COALESCE` and cannot use an index). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Data Model & Validation

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-011. The DashboardWidget response schema requires widget and configVersion and carries headline totals, top rows and asOf. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-013. **TCR EOD** for business date *d* = the **latest** `cfm_start_inventory` row whose branch-local time is at or after _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-028. cash_inventory_snapshot { int device_id PK date business_date PK varchar snapshot_kind PK } _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- GR-029. device_daily_activity.sod/eod_amount — D — `inventory_snapshot` totals _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-030. location_daily_activity.*, location_daily_denom.* — D — Σ device facts per location as of each `business_date`; coin as its own family with `linked` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

## Functional Requirements

- [FR1] FR-001. • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical. _(Source: acceptance:AWSQA18122-8:1)_
  - GR-014. Historical EOD inventory to /historical _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
  - GR-016. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [FR2] FR-002. • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target. _(Source: acceptance:AWSQA18122-8:2)_
- [FR3] FR-003. • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it. _(Source: acceptance:AWSQA18122-8:3)_
- [FR4] FR-004. • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used. _(Source: acceptance:AWSQA18122-8:4)_
- [FR5] FR-005. • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one. _(Source: acceptance:AWSQA18122-8:5)_
- [FR6] FR-006. • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members. _(Source: acceptance:AWSQA18122-8:6)_
  - GR-021. **Synthetic data only.** No production, bank or personal data in fixtures, seeds, scenarios, logs or screenshots. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_
- [FR7] FR-007. • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user. _(Source: acceptance:AWSQA18122-8:7)_
  - GR-019. Name the user in the test; never invent one. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [FR8] FR-008. • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand. _(Source: acceptance:AWSQA18122-8:8)_
  - GR-020. - Repeatable: loading a seed twice gives the same data; a reset returns to the seeded state. Every set has a fixed reference date stored with it; history is generated relative to that date, never to today, and the test clock starts there. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 1. Rules)_
- [FR9] FR-009. • Opening /historical directly shows the same page that the widget opens. _(Source: acceptance:AWSQA18122-8:9)_
  - GR-015. Historical EOD inventory — `/historical` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-002. `REQ-CI-HEOD-002` — Historic EOD Inventory — Historic EOD Inventory - Drill-Down Navigation — `req-historic-eod-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (GR-031 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical
**Verify:** • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical.

### Scenario 2: [FR-002] • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target
**Verify:** • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target.

### Scenario 3: [FR-003] • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it
**Verify:** • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it.

### Scenario 4: [FR-004] • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used
**Verify:** • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used.

### Scenario 5: [FR-005] • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one
**Verify:** • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one.

### Scenario 6: [FR-006] • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members
**Verify:** • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members.

### Scenario 7: [FR-007] • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user
**Verify:** • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user.

### Scenario 8: [FR-008] • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand
**Verify:** • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand.

### Scenario 9: [FR-009] • Opening /historical directly shows the same page that the widget opens
**Verify:** • Opening /historical directly shows the same page that the widget opens.

```gherkin
Feature: As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends

  Scenario: FR-001 • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical
    Then • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical

  Scenario: FR-002 • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target
    Then • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target

  Scenario: FR-003 • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it
    Then • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it

  Scenario: FR-004 • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used
    Then • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used

  Scenario: FR-005 • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one
    Then • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one

  Scenario: FR-006 • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members
    Then • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members

  Scenario: FR-007 • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user
    Then • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user

  Scenario: FR-008 • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand
    Then • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand

  Scenario: FR-009 • Opening /historical directly shows the same page that the widget opens
    Then • Opening /historical directly shows the same page that the widget opens
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-8:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-8:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-8:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-8:4 | Scenario 4 | Verify that • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used. |
| FR-005 | acceptance:AWSQA18122-8:5 | Scenario 5 | Verify that • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one. |
| FR-006 | acceptance:AWSQA18122-8:6 | Scenario 6 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-006. |
| FR-007 | acceptance:AWSQA18122-8:7 | Scenario 7 | Verify that • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user. |
| FR-008 | acceptance:AWSQA18122-8:8 | Scenario 8 | Verify that • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand. |
| FR-009 | acceptance:AWSQA18122-8:9 | Scenario 9 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-009. |
| GR-001..GR-035 | 35 Golden Repo statements (19 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Golden Repo source OQ-021: is WCAG 2.2 AA the Cash Intelligence requirement, who tests the assembled product, and what may be stated to customers (Kinective Legal review applies). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations and entities back the widget and the /historical page?
- Decision needed: Display formatting (GR-031 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which behavioral acceptance criteria apply to the widget-to-/historical navigation? None were supplied for story:AWSQA18122-8.
- SQ-002. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-003. OQ-005 — No non-functional requirements (performance, availability, security beyond RBAC, audit logging, accessibility, browser support, data retention) are stated. — Whole source _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-004. OQ-019 — Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every @kinective package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? — Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; global/03-engineering-architecture/prism-availability.md _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:11627 — feature: As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends
- story:AWSQA18122-8 — story: As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends
- acceptance:AWSQA18122-8:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:7 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:8 — normative backlog acceptance obligation
- acceptance:AWSQA18122-8:9 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 42 verdict(s) logged; changed: 7 statement(s) moved to related; 3 settled decision(s) reopened; 3 resolved question(s) reopened; 6 suggestion(s) dropped; 1 suggested wording(s) dropped.
