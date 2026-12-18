# Feature: As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 11637 is titled: "As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders". The feature source contains only this title and no description, acceptance criteria or behavioral obligations. The user-story wording is non-normative context only; it establishes no verified behavior.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 16 verified Golden Repo statement(s) (GR-001 to GR-016).

## Scope

In scope: the behavior of the top flagged ATMs list in the ATM cash replenish history widget, as defined by acceptance:AWSQA18122-18:1 through acceptance:AWSQA18122-18:4 (see Functional Requirements).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor (from the structured story wording only): a cash operations user. This establishes no permissions; no behavioral acceptance supports a role or permission matrix.
No source-backed permission items.

## Feature Development Intent

User-story context (non-normative): the stated goal is for the user to see which machines drive unscheduled orders by viewing the top 3 flagged ATMs in the ATM cash replenish history widget. This is the feature's intent label only and not a verified behavior.

## UI Design & Interaction Contract

Source-backed UI behavior is limited to the widget list content, count presentation, and empty state, specified once in Functional Requirements (acceptance:AWSQA18122-18:1 through acceptance:AWSQA18122-18:4). No other source-backed UI layout, interaction, or navigation items.
- • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first. _(FR-001; Source: acceptance:AWSQA18122-18:1)_
- • Each entry shows device name, branch and unscheduled order count. _(FR-002; Source: acceptance:AWSQA18122-18:2)_
- • The count is displayed in the alert colour. _(FR-003; Source: acceptance:AWSQA18122-18:3)_
- • When no ATMs are flagged, the widget displays 'None flagged'. _(FR-004; Source: acceptance:AWSQA18122-18:4)_

From the Golden Repo:
- GR-006. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-011. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- GR-016. The widget lists the top 3 devices by cash on hand. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

## API Contract

From the Golden Repo:
- GR-001. The Golden Repo OpenAPI describes a summary-cards operation for ATM Cash Replenish History returning flaggedAtms, atms, totalOrders, scheduled, unscheduled and unscheduledCost, with orders classified against the device's replenish schedule. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-002. The Golden Repo OpenAPI describes a flagged-ATMs list operation (listFlaggedAtms) for ATM Cash Replenish History, defaulting to descending unscheduled order sort; this is reference material, not an admitted blueprint operation. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-003. Each flagged ATM item in the reference OpenAPI carries device, region, scheduleName, scheduledDay, totalOrders, scheduled and unscheduled. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_

Related to this feature, not this feature's own source:
- GR-007. The DashboardWidget schema has widget, headline totals, top rows, asOf and configVersion; no endpoint path for the replenish-history widget is stated in the delivered chunks. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-004. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_

Related to this feature, not this feature's own source:
- GR-005. `REQ-CI-ARH-005` — ATM Cash Replenish History — ATM Cash Replenish History - Flagged ATMs Table — `req-atm-cash-replenish-history.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-012. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- GR-014. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-015. ATMs with no schedule have all orders counted as unscheduled. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_

## Data Model & Validation

From the Golden Repo:
- GR-009. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-010. v_cash_order_classified.ci_schedule_class — D — Current schedule rule's weekday mask vs order weekday _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

## Functional Requirements

- [FR1] FR-001. • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first. _(Source: acceptance:AWSQA18122-18:1)_
- [FR2] FR-002. • Each entry shows device name, branch and unscheduled order count. _(Source: acceptance:AWSQA18122-18:2)_
- [FR3] FR-003. • The count is displayed in the alert colour. _(Source: acceptance:AWSQA18122-18:3)_
- [FR4] FR-004. • When no ATMs are flagged, the widget displays 'None flagged'. _(Source: acceptance:AWSQA18122-18:4)_
  - GR-013. When no ATMs are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-008, GR-009, GR-010.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-013.
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Non-goals and exclusions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` (Domain Model > Device types named in the source)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first
**Verify:** • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first.

### Scenario 2: [FR-002] • Each entry shows device name, branch and unscheduled order count
**Verify:** • Each entry shows device name, branch and unscheduled order count.

### Scenario 3: [FR-003] • The count is displayed in the alert colour
**Verify:** • The count is displayed in the alert colour.

### Scenario 4: [FR-004] • When no ATMs are flagged, the widget displays 'None flagged'
**Verify:** • When no ATMs are flagged, the widget displays 'None flagged'.

```gherkin
Feature: As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders

  Scenario: FR-001 • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first
    Then • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first

  Scenario: FR-002 • Each entry shows device name, branch and unscheduled order count
    Then • Each entry shows device name, branch and unscheduled order count

  Scenario: FR-003 • The count is displayed in the alert colour
    Then • The count is displayed in the alert colour

  Scenario: FR-004 • When no ATMs are flagged, the widget displays 'None flagged'
    Then • When no ATMs are flagged, the widget displays 'None flagged'
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-18:1 | Scenario 1 | Verify that • The widget lists up to the top 3 flagged ATMs ranked by unscheduled order count, highest first. |
| FR-002 | acceptance:AWSQA18122-18:2 | Scenario 2 | Verify that • Each entry shows device name, branch and unscheduled order count. |
| FR-003 | acceptance:AWSQA18122-18:3 | Scenario 3 | Verify that • The count is displayed in the alert colour. |
| FR-004 | acceptance:AWSQA18122-18:4 | Scenario 4 | Verify that • When no ATMs are flagged, the widget displays 'None flagged'. |
| GR-001..GR-016 | 16 Golden Repo statements (8 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may see the widget, and is any branch/site scoping applied?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: What should the widget display when fewer than 3 ATMs are flagged, when no ATMs are flagged, while loading, and on error?

Suggested questions (unverified, not blocking):
- SQ-001. What defines a "flagged" ATM for this widget (for example, an unscheduled-order threshold), and where is that threshold configured?
- SQ-002. Which time period or date range does the widget evaluate?
- SQ-003. Does selecting an ATM or the widget drill into the ATM Cash Replenish History page, and to what destination?
- SQ-004. Which API endpoint(s) supply the widget's data, and what are their request, response and error behaviors? (Data source is settled by GR-008, GR-009, GR-010)
- SQ-005. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

## Source References

- feature:11637 — feature: As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders
- story:AWSQA18122-18 — story: As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders
- acceptance:AWSQA18122-18:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-18:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-18:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-18:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 16 verdict(s) logged; changed: 1 statement(s) moved to related; 1 settled decision(s) reopened; 2 resolved question(s) reopened.
