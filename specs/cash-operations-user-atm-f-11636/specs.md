# Feature: As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 23 verified Golden Repo statement(s) (GR-001 to GR-023).

## Scope

In scope: the two widget metrics covered by acceptance:AWSQA18122-17:1 through acceptance:AWSQA18122-17:4. No other source-backed scope items.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): cash operations user. No permission matrix is inferred.

## Feature Development Intent

Non-normative user-story context: as a cash operations user, to see flagged ATM count and unscheduled order cost for the last 90 days so as to spot costly replenishment patterns.

## UI Design & Interaction Contract

- • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days. _(FR-001; Source: acceptance:AWSQA18122-17:1)_
- • The widget displays the cost of unscheduled orders for the last 90 days. _(FR-002; Source: acceptance:AWSQA18122-17:2)_
- • The cost equals total unscheduled orders multiplied by the configured per-order cost. _(FR-003; Source: acceptance:AWSQA18122-17:3)_
- • Changing the configured per-order cost changes the displayed cost. _(FR-004; Source: acceptance:AWSQA18122-17:4)_

From the Golden Repo:
- GR-005. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-014. When no ATMs are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- GR-023. ATM cash replenish history — `/replenish-history` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

## API Contract

From the Golden Repo:
- GR-001. The guidance API spec defines a replenish-history summary operation (getReplenishSummary) returning flaggedAtms, atms, totalOrders, scheduled, unscheduled, unscheduledCost and configVersion, for roles admin and user. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_

Related to this feature, not this feature's own source:
- GR-003. The guidance API spec defines a DashboardWidget schema with widget, headline totals, top rows, asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-007. **Unscheduled cost** (BAP-39) uses the setting `unscheduled_order_cost`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-012. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- GR-017. ATMs with no schedule have all orders counted as unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-018. An order is *scheduled* if the ATM's schedule is daily, or if the order's day of week matches the schedule's day. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-021. Unscheduled order cost — $350 — ATM Cash Replenish History _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-022. Unscheduled order threshold — 2 — ATM Cash Replenish History _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

## Data Model & Validation

From the Golden Repo:
- GR-006. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-009. `cost_amount` is derived from CO's contract tariff (`ContractRulesDetails.ExecutionRunCost` for the order's contract rule and run type, as CO's own cost report does) and kept for reconciliation; `ContractCashOrderMap.RunCost` is always 0 and is not used. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-010. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-011. source_run_type VARCHAR(12) NULL, -- scheduled | unscheduled (CO RunType) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_

## Functional Requirements

- [FR1] FR-001. • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days. _(Source: acceptance:AWSQA18122-17:1)_
  - GR-013. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
  - GR-016. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
  - GR-020. A slider sets the unscheduled order threshold, ranging 0 to 15 (flag ATMs with more than N unscheduled orders). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_
- [FR2] FR-002. • The widget displays the cost of unscheduled orders for the last 90 days. _(Source: acceptance:AWSQA18122-17:2)_
- [FR3] FR-003. • The cost equals total unscheduled orders multiplied by the configured per-order cost. _(Source: acceptance:AWSQA18122-17:3)_
  - GR-015. Total unscheduled orders × configurable per-order cost (default $350). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-02 Cost of unscheduled orders (REQ-CI-DASH-005, REQ-CI-ARH-003))_
- [FR4] FR-004. • Changing the configured per-order cost changes the displayed cost. _(Source: acceptance:AWSQA18122-17:4)_
  - GR-019. A slider sets the unscheduled order cost, ranging $0 to $1000 in steps of $25. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-002. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-006, GR-007, GR-008, GR-009, GR-011.
- Display formatting: **Decision needed** (GR-015, GR-019, GR-021 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-014.
- Displayed content (which figures, how many rows, in what order): settled by GR-013.

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label:)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days
**Verify:** • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days.

### Scenario 2: [FR-002] • The widget displays the cost of unscheduled orders for the last 90 days
**Verify:** • The widget displays the cost of unscheduled orders for the last 90 days.

### Scenario 3: [FR-003] • The cost equals total unscheduled orders multiplied by the configured per-order cost
**Verify:** • The cost equals total unscheduled orders multiplied by the configured per-order cost.

### Scenario 4: [FR-004] • Changing the configured per-order cost changes the displayed cost
**Verify:** • Changing the configured per-order cost changes the displayed cost.

```gherkin
Feature: As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns

  Scenario: FR-001 • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days
    Then • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days

  Scenario: FR-002 • The widget displays the cost of unscheduled orders for the last 90 days
    Then • The widget displays the cost of unscheduled orders for the last 90 days

  Scenario: FR-003 • The cost equals total unscheduled orders multiplied by the configured per-order cost
    Then • The cost equals total unscheduled orders multiplied by the configured per-order cost

  Scenario: FR-004 • Changing the configured per-order cost changes the displayed cost
    Then • Changing the configured per-order cost changes the displayed cost
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-17:1 | Scenario 1 | Verify that • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days. |
| FR-002 | acceptance:AWSQA18122-17:2 | Scenario 2 | Verify that • The widget displays the cost of unscheduled orders for the last 90 days. |
| FR-003 | acceptance:AWSQA18122-17:3 | Scenario 3 | Verify that • The cost equals total unscheduled orders multiplied by the configured per-order cost. |
| FR-004 | acceptance:AWSQA18122-17:4 | Scenario 4 | Verify that • Changing the configured per-order cost changes the displayed cost. |
| GR-001..GR-023 | 23 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Conflict: The story defines cost as total unscheduled orders multiplied by a configurable per-order cost, while the guidance also stores a per-order cost_amount derived from the CO contract tariff (ExecutionRunCost); the guidance says displayed unscheduled cost uses the unscheduled_order_cost setting and cost_amount is kept for reconciliation. The classification of 'unscheduled' is also ambiguous: the cash_order.source_run_type (CO RunType) versus the query-time ci_schedule_class from the device's current schedule rule. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-015, GR-019, GR-021 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may view the ATM cash replenish history widget, and is branch/site scoping applied?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Is the 90-day window fixed, rolling, or tied to a selectable date range on the widget?
- SQ-002. Which API operation(s) and data entities supply the widget values? (GR-006, GR-007, GR-008, GR-009, GR-011 settle this category but do not mention "operation")
- SQ-003. What are the loading, error and empty-state behaviors, and how are the figures displayed (formatting, currency)? (Display formatting is only partly settled by GR-015, GR-019, GR-021 (decimals or rounding not stated); Empty state is settled by GR-014)

## Source References

- feature:11636 — feature: As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns
- story:AWSQA18122-17 — story: As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns
- acceptance:AWSQA18122-17:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-17:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-17:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-17:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 3.
- Guidance check: 28 verdict(s) logged; changed: 1 blocking item(s) made non-blocking; 3 suggestion(s) dropped.
