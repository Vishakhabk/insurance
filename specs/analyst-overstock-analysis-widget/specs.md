# Feature: As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature covers the Overstock analysis widget on the Dashboard opening its detail page at /overstock, and the data-basis and exclusion rules of the overstock analysis page. Behavioral obligations are stated once in Functional Requirements: acceptance:AWSQA18122-11:1, acceptance:AWSQA18122-11:2, acceptance:AWSQA18122-11:3.

This specification carries 3 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-003) and 20 verified Golden Repo statement(s) (GR-001 to GR-020).

## Scope

In scope are the behavioral obligations acceptance:AWSQA18122-11:1, acceptance:AWSQA18122-11:2 and acceptance:AWSQA18122-11:3, stated in Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (named in the feature title as user-story context only): analyst.
No source-backed permission items. Permissions are not established by acceptance criteria. Role and permission mapping for the analyst persona is recorded as an Open Question.

## Feature Development Intent

User-story context (non-normative): the analyst opens the Overstock analysis detail page at `/overstock` from the Overstock analysis widget in order to analyze excess cash.

## UI Design & Interaction Contract

- • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock. _(FR-001; Source: acceptance:AWSQA18122-11:1)_
- • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups. _(FR-002; Source: acceptance:AWSQA18122-11:2)_

From the Golden Repo:
- GR-001. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-007. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-018. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_

Related to this feature, not this feature's own source:
- GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-011. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

## API Contract

From the Golden Repo:
- GR-003. The architecture API specification exposes a dashboard widget endpoint with an overstock widget value in its enum, serving widget totals and top-3 lists. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

Related to this feature, not this feature's own source:
- GR-004. The architecture API specification defines Overstock Analysis detail-page endpoints /overstock/summary, /overstock/chart and /overstock/flagged. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-008. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-017. Overstock lookback — 90 days — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

Related to this feature, not this feature's own source:
- GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-010. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- GR-015. Excluded from Overstock Analysis; the Device Usage widget lists non-coin-dispenser devices. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-020. Overstock flagging mirrors the Overstock Analysis rule (acceptable discrepancy subtracted before comparison). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)_

## Data Model & Validation

From the Golden Repo:
- GR-009. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock _(Source: acceptance:AWSQA18122-11:1)_
  - GR-012. Overstock analysis to /overstock _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
  - GR-013. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
  - GR-014. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [FR2] FR-002. • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups _(Source: acceptance:AWSQA18122-11:2)_
  - GR-019. Overstock Analysis (`OSA`) — `cash_device_daily_activity`, `cash_inventory_snapshot` — iQ journals, CO positions, EJ — `small` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [FR3] FR-003. • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support _(Source: acceptance:AWSQA18122-11:3)_
  - GR-016. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-019.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-018.
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Screens)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock
**Verify:** • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock.

### Scenario 2: [FR-002] • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups
**Verify:** • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups.

### Scenario 3: [FR-003] • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support
**Verify:** • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support.

```gherkin
Feature: As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash

  Scenario: FR-001 • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock
    Then • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock

  Scenario: FR-002 • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups
    Then • The overstock analysis page calculates its figures from device-level data and does not read the pre-aggregated location rollups

  Scenario: FR-003 • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support
    Then • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-11:1 | Scenario 1 | Verify that • Clicking the Overstock analysis widget on the Dashboard navigates the user to /overstock. |
| FR-002 | acceptance:AWSQA18122-11:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-11:3 | Scenario 3 | Verify that • Coin dispensers and scheduled-replenishment devices are excluded from the overstock analysis results, which rollups cannot support. |
| GR-001..GR-020 | 20 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles or permissions may use the widget and the `/overstock` page, and does the analyst persona map to an existing role?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Does this feature depend on any API operation or entity? (GR-019 settle this category but do not mention "depend")
- SQ-002. What must the `/overstock` detail page display and support (content, filters, states) for the analyst to analyze excess cash?
- SQ-003. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. What exactly triggers navigation from the Overstock analysis widget to `/overstock` (for example, click on the whole widget, a title link, or a dedicated control)? — resolved by GR-007, GR-012, GR-013: GR-007: Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded GR-012: Overstock analysis to /overstock GR-013: Overstock analysis — `/overstock`
- RS-2. Confirm the intended click-through behavior details of the widget (for example, whether the whole widget or a specific element is the click target, and any state or filter carried to /overstock); the story states only that clicking the widget opens /overstock. — resolved by GR-007, GR-012, GR-013: GR-007: Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded GR-012: Overstock analysis to /overstock GR-013: Overstock analysis — `/overstock`

## Source References

- feature:11630 — feature: As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash
- story:AWSQA18122-11 — story: As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash
- acceptance:AWSQA18122-11:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-11:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-11:3 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 25 verdict(s) logged; changed: 1 statement(s) moved to related; 2 resolved question(s) reopened; 5 suggestion(s) dropped.
