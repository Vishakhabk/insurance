# Feature: As a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative context from the feature title (a user story, not behavioral acceptance): as a cash operations user, the Historical EOD inventory widget should chart end-of-day cash by region over the last 10 days so that regional trends are visible.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 20 verified Golden Repo statement(s) (GR-001 to GR-020).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor (named only in the feature title, not an acceptance-backed permission): cash operations user.
No source-backed permissions or access rules.

## Feature Development Intent

User-story context (non-normative): see the chart of end-of-day cash by region over the last 10 days in the Historical EOD inventory widget to understand regional trends.

## UI Design & Interaction Contract

UI behavior is limited to the obligations under Functional Requirements (acceptance:AWSQA18122-16:1 through acceptance:AWSQA18122-16:4). No other source-backed items.
- • The widget displays a line chart covering the last 10 days of end-of-day cash totals. _(FR-001; Source: acceptance:AWSQA18122-16:1)_
- • The chart shows one line per region. _(FR-002; Source: acceptance:AWSQA18122-16:2)_
- • Hovering over a point shows a tooltip with the value formatted as currency. _(FR-004; Source: acceptance:AWSQA18122-16:4)_

From the Golden Repo:
- GR-012. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-013. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-017. Historical EOD inventory — `/historical` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- GR-020. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-003. The Golden Repo OpenAPI defines a DashboardWidget schema (widget, headline, top, asOf, configVersion) covering the dashboard widgets REQ-CI-DASH-003 to 009, which includes the Historical EOD widget; no operation path for it is delivered. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-018. A guidance API specification defines a dashboard widget endpoint whose widget path parameter includes the value historical-eod; the page calls the seven widgets in parallel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-019. A guidance API specification defines an EOD trend endpoint returning one series per region, branch or device of the current drill level with date, total, devices and reportingDevices points; it belongs to the Historic EOD Inventory page rather than the dashboard widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Historic EOD Inventory)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-001. `REQ-CI-DASH-004` — Dashboard — Dashboard - Historical EOD Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-007. **Which pages may read the rollups:** Dashboard EOD trend, Historic EOD chart at region and branch level (`tcr` + `coin`, `atm`), ATM Usage map and line chart (`atm`, including the date dialog's deposit/dispense split). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-008. Region and enterprise totals sum branch rows (≤ a few hundred per day). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-009. "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-010. tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

Related to this feature, not this feature's own source:
- GR-002. `REQ-CI-HEOD-001` — Historic EOD Inventory — Historic EOD Inventory - View EOD Trend Chart — `req-historic-eod-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Data Model & Validation

From the Golden Repo:
- GR-006. cash.location_daily_activity (tenant_id, location_id, business_date, device_family VARCHAR(8), -- atm | tcr | coin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-011. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, snapshot_kind VARCHAR(8), -- eod | sod (one row per kind per day) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_

Related to this feature, not this feature's own source:
- GR-004. The OpenAPI DailySeries schema holds named series of dated money points, with an optional region (LocationRef) per series; it is a candidate shape for a per-region daily series but the chunk does not tie it to the Historical EOD widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Functional Requirements

- [FR1] FR-001. • The widget displays a line chart covering the last 10 days of end-of-day cash totals. _(Source: acceptance:AWSQA18122-16:1)_
  - GR-015. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [FR2] FR-002. • The chart shows one line per region. _(Source: acceptance:AWSQA18122-16:2)_
- [FR3] FR-003. • The Y-axis values are abbreviated in thousands (k). _(Source: acceptance:AWSQA18122-16:3)_
  - GR-016. Tooltip values are currency-formatted; the Y-axis is abbreviated in thousands (k). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [FR4] FR-004. • Hovering over a point shows a tooltip with the value formatted as currency. _(Source: acceptance:AWSQA18122-16:4)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-014. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-006, GR-011.
- Display formatting: **Decision needed** (GR-013, GR-016 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-006 — Historic EOD Inventory - Export to CSV)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-007 — Historic EOD Inventory - Download Audit Report)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-005 — Historic EOD Inventory - Denomination Breakdown Table)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-003 — Historic EOD Inventory - Select Date Range)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget displays a line chart covering the last 10 days of end-of-day cash totals
**Verify:** • The widget displays a line chart covering the last 10 days of end-of-day cash totals.

### Scenario 2: [FR-002] • The chart shows one line per region
**Verify:** • The chart shows one line per region.

### Scenario 3: [FR-003] • The Y-axis values are abbreviated in thousands (k)
**Verify:** • The Y-axis values are abbreviated in thousands (k).

### Scenario 4: [FR-004] • Hovering over a point shows a tooltip with the value formatted as currency
**Verify:** • Hovering over a point shows a tooltip with the value formatted as currency.

```gherkin
Feature: As a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends

  Scenario: FR-001 • The widget displays a line chart covering the last 10 days of end-of-day cash totals
    Then • The widget displays a line chart covering the last 10 days of end-of-day cash totals

  Scenario: FR-002 • The chart shows one line per region
    Then • The chart shows one line per region

  Scenario: FR-003 • The Y-axis values are abbreviated in thousands (k)
    Then • The Y-axis values are abbreviated in thousands (k)

  Scenario: FR-004 • Hovering over a point shows a tooltip with the value formatted as currency
    Then • Hovering over a point shows a tooltip with the value formatted as currency
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-16:1 | Scenario 1 | Verify that • The widget displays a line chart covering the last 10 days of end-of-day cash totals. |
| FR-002 | acceptance:AWSQA18122-16:2 | Scenario 2 | Verify that • The chart shows one line per region. |
| FR-003 | acceptance:AWSQA18122-16:3 | Scenario 3 | Verify that • The Y-axis values are abbreviated in thousands (k). |
| FR-004 | acceptance:AWSQA18122-16:4 | Scenario 4 | Verify that • Hovering over a point shows a tooltip with the value formatted as currency. |
| GR-001..GR-020 | 20 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-013, GR-016 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: How does the widget behave for each user role, including branch/site scoping and Service Provider access?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which API operation(s) supply the end-of-day cash by region data for the Historical EOD widget? (GR-006, GR-011 settle this category but do not mention "operation")
- SQ-002. Is the "last 10 days" window fixed at 10 calendar days, 10 business days, or user-selectable?
- SQ-003. What chart type, region grouping, value formatting and empty/loading/error states does the widget use? (Display formatting is only partly settled by GR-013, GR-016 (decimals or rounding not stated))
- SQ-004. How is the "last 10 days" window defined (calendar days vs business dates, inclusive of today or not)?
- SQ-005. Which regions are charted, and how are ATM, TCR and coin-dispenser totals combined per region?
- SQ-006. What are the exact Y-axis abbreviation (k) and tooltip currency-format requirements, and what are the loading, empty and error states of the widget? (Display formatting is only partly settled by GR-013, GR-016 (decimals or rounding not stated))

## Source References

- feature:11635 — feature: As a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends
- story:AWSQA18122-16 — story: As a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends
- acceptance:AWSQA18122-16:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-16:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-16:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-16:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 15 verdict(s) logged; changed: 1 suggestion(s) dropped.
