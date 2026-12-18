# Feature: As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Source-backed behavior is limited to the three behavioral acceptance obligations (acceptance:AWSQA18122-19:1, :2, :3), stated once in Functional Requirements.

This specification carries 3 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-003) and 18 verified Golden Repo statement(s) (GR-001 to GR-018).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor named in the feature title: a cash operations user. This names the persona only; it establishes no permissions or behaviors.
No other source-backed actors or permission rules.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-003. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

Non-normative user-story context from the title: the cash operations user wants the Cash order management widget to list ATMs that need loading so that cash can be ordered before they run empty.

## UI Design & Interaction Contract

- • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order. _(FR-001; Source: acceptance:AWSQA18122-19:1)_
- • Each entry shows device name, branch and the relevant metric. _(FR-002; Source: acceptance:AWSQA18122-19:2)_
- • When no devices qualify, the section displays 'None urgent'. _(FR-003; Source: acceptance:AWSQA18122-19:3)_

From the Golden Repo:
- GR-004. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-016. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- GR-015. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now". _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_

## API Contract

From the Golden Repo:
- GR-005. The guidance API spec defines GET /cash-orders/levels/{panel} (atm-cash, branch-cash, atm-acceptor) returning CashLevelRow items, with the ATM cash panel sortable by device, branch, cash, daysUntilEmpty and nextScheduledOrder, defaulting to most urgent first by daysUntilEmpty. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-006. GET /cash-orders/summary reads days-until-empty from the materialized projection cash.device_projection. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-007. Cash Order Management — ATM cash level (BAP-67) days until empty before next scheduled order _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- GR-014. ATM Cash Level Status: ATMs projected to run empty before their next scheduled order; no configuration. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- GR-018. ATM Cash Level Status requires no configuration; ATMs are flagged when projected empty before their next scheduled order. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-006 — Settings - Cash Order Thresholds)_

Related to this feature, not this feature's own source:
- GR-017. A sortable, paginated table lists ATMs projected to run empty before their next scheduled order. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-003 — Cash Order Management - ATM Cash Level Status)_

## Data Model & Validation

From the Golden Repo:
- GR-009. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. Days until empty — `cash.device_projection` — Refresh queued for the touched devices after each run _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_

Related to this feature, not this feature's own source:
- GR-008. CashLevelRow carries device, branch, cash, daysUntilEmpty and a nullable nextScheduledOrder (date, scheduleName) for the ATM cash panel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Functional Requirements

- [FR1] FR-001. • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order. _(Source: acceptance:AWSQA18122-19:1)_
  - GR-011. The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [FR2] FR-002. • Each entry shows device name, branch and the relevant metric. _(Source: acceptance:AWSQA18122-19:2)_
  - GR-012. Each listed device shows device name, branch, and the relevant metric. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [FR3] FR-003. • When no devices qualify, the section displays 'None urgent'. _(Source: acceptance:AWSQA18122-19:3)_
  - GR-013. When a section has no urgent devices, it displays 'None urgent'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-001. `REQ-CI-DASH-006` — Dashboard — Dashboard - Cash Order Management Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-005, GR-006, GR-009, GR-010.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Cash Replenish History).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): settled by GR-011.

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order
**Verify:** • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order.

### Scenario 2: [FR-002] • Each entry shows device name, branch and the relevant metric
**Verify:** • Each entry shows device name, branch and the relevant metric.

### Scenario 3: [FR-003] • When no devices qualify, the section displays 'None urgent'
**Verify:** • When no devices qualify, the section displays 'None urgent'.

```gherkin
Feature: As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty

  Scenario: FR-001 • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order
    Then • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order

  Scenario: FR-002 • Each entry shows device name, branch and the relevant metric
    Then • Each entry shows device name, branch and the relevant metric

  Scenario: FR-003 • When no devices qualify, the section displays 'None urgent'
    Then • When no devices qualify, the section displays 'None urgent'
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-19:1 | Scenario 1 | Verify that • The 'Need loading' section lists up to the top 3 ATMs projected to run empty before their next scheduled order. |
| FR-002 | acceptance:AWSQA18122-19:2 | Scenario 2 | Verify that • Each entry shows device name, branch and the relevant metric. |
| FR-003 | acceptance:AWSQA18122-19:3 | Scenario 3 | Verify that • When no devices qualify, the section displays 'None urgent'. |
| GR-001..GR-018 | 18 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: Which 'relevant metric' is shown per entry alongside device name and branch, and in what units or format?
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles and branch/site scoping apply to the widget?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Confirm the selection rule: is the 'Need loading' list limited to the top three ATMs projected to run empty before their next scheduled order, as stated in the story narrative? (Displayed content is settled by GR-011)
- SQ-002. What navigation or ordering action, if any, does the widget provide from a listed ATM?
- SQ-003. What empty, loading and error states apply?
- SQ-004. How are ATMs ranked and ties broken, and which scope (all ATMs in tenant or filtered by location) applies to the widget? (GR-011 settle this category but do not mention "ranked")

## Source References

- feature:11638 — feature: As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty
- story:AWSQA18122-19 — story: As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty
- acceptance:AWSQA18122-19:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-19:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-19:3 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 23 verdict(s) logged; changed: 2 statement(s) moved to related; 2 settled decision(s) reopened; 4 suggestion(s) dropped.
