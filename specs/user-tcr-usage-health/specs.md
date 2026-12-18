# Feature: As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature provides TCR usage health views. A user selects a scope and date range and sees device uptime/utilization classifications, quadrant details, imbalances and errors, can export the displayed results, and sees only devices permitted by their access. Normative obligations are stated once under Functional Requirements.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 30 verified Golden Repo statement(s) (GR-001 to GR-030).

## Scope

In scope: the behavioral acceptance obligations acceptance:ASTRA-5774:1 through acceptance:ASTRA-5774:6 (see Functional Requirements).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: "user" (named in the structured user story). This does not by itself establish permissions.
- Permission scoping is stated only by acceptance:ASTRA-5774:6 (see Functional Requirements).
No further source-backed actors or role matrices.

## Feature Development Intent

Non-normative user-story context from the title: a user wants TCR usage health views with scope and date selection so that uptime, utilization, imbalances and errors can be seen for permitted devices.

## UI Design & Interaction Contract

- • System lets the user select a scope and a date range for the TCR usage health view. _(FR-001; Source: acceptance:ASTRA-5774:1)_
- • System classifies each device's uptime and utilization and shows the classification in the view. _(FR-002; Source: acceptance:ASTRA-5774:2)_
- • System shows quadrant details that group devices by their uptime and utilization classifications. _(FR-003; Source: acceptance:ASTRA-5774:3)_
- • System shows device imbalances and errors for the selected scope and date range. _(FR-004; Source: acceptance:ASTRA-5774:4)_
- • System exports the displayed TCR usage health results. _(FR-005; Source: acceptance:ASTRA-5774:5)_
- • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models. _(FR-006; Source: acceptance:ASTRA-5774:6)_

From the Golden Repo:
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-008. The scope switcher drills region to branch. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-011. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- GR-012. An empty-state message is shown when no TCRs are in the group for the current scope and period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- GR-013. Clicking an error badge opens a dialog grouping errors by message with Occurrences, Total Downtime (Min), and Error Descriptions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)_
- GR-014. The filename follows the pattern 'Meridian Bank TCR-TCD Usage Report {date}.csv'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)_

## API Contract

From the Golden Repo:
- GR-030. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-010. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- GR-015. "Imbalanced" when left/right usage differ by more than 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-11 TCR Usage Health quadrants (REQ-CI-TUH-002, -003))_
- GR-016. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-017. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-019. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_

## Data Model & Validation

From the Golden Repo:
- GR-005. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-006. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-022. The quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-023. The quadrant detail operation reads cash.device_daily_activity and health.device_error_event (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-024. The device errors operation reads health.device_error_event and ref.error_code (a reads line). _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_

Related to this feature, not this feature's own source:
- GR-004. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-018. TCR Usage Health — `device_daily_activity`, `device_error_event` — Uptime %, utilization quadrant, imbalance _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • System lets the user select a scope and a date range for the TCR usage health view _(Source: acceptance:ASTRA-5774:1)_
  - GR-028. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System classifies each device's uptime and utilization and shows the classification in the view _(Source: acceptance:ASTRA-5774:2)_
- [FR3] FR-003. • System shows quadrant details that group devices by their uptime and utilization classifications _(Source: acceptance:ASTRA-5774:3)_
  - GR-021. Guidance describes a quadrants read for TCR Usage Health that takes locationId and a from/to period and returns device counts per quadrant plus configVersion. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [FR4] FR-004. • System shows device imbalances and errors for the selected scope and date range _(Source: acceptance:ASTRA-5774:4)_
- [FR5] FR-005. • System exports the displayed TCR usage health results _(Source: acceptance:ASTRA-5774:5)_
  - GR-025. The export operation for TCR Usage Health produces either a transactions CSV or a usage report CSV selected by the report parameter. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
  - GR-027. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR6] FR-006. • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models _(Source: acceptance:ASTRA-5774:6)_
  - GR-026. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-029. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-020. `source_refs:; "SRC-CONF-CIR-001 §TCR Usage Health"` _(related, not this feature's source; Golden Repo approved design, confirm: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — Introduction)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-002, GR-003, GR-005, GR-006, GR-019, GR-022, GR-023, GR-024, GR-026, GR-027, GR-029, GR-030.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-012.
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `products/cash-intelligence/data/data-processing-flow.md` (3.2 Data processing flow)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index)
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis > REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)
- `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` (1. The widget displays two metrics for the last 90 days: > REQ-CI-DASH-009 — Overview - Device Usage Widget)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System lets the user select a scope and a date range for the TCR usage health view
**Verify:** • System lets the user select a scope and a date range for the TCR usage health view.

### Scenario 2: [FR-002] • System classifies each device's uptime and utilization and shows the classification in the view
**Verify:** • System classifies each device's uptime and utilization and shows the classification in the view.

### Scenario 3: [FR-003] • System shows quadrant details that group devices by their uptime and utilization classifications
**Verify:** • System shows quadrant details that group devices by their uptime and utilization classifications.

### Scenario 4: [FR-004] • System shows device imbalances and errors for the selected scope and date range
**Verify:** • System shows device imbalances and errors for the selected scope and date range.

### Scenario 5: [FR-005] • System exports the displayed TCR usage health results
**Verify:** • System exports the displayed TCR usage health results.

### Scenario 6: [FR-006] • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models
**Verify:** • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models.

```gherkin
Feature: As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view

  Scenario: FR-001 • System lets the user select a scope and a date range for the TCR usage health view
    Then • System lets the user select a scope and a date range for the TCR usage health view

  Scenario: FR-002 • System classifies each device's uptime and utilization and shows the classification in the view
    Then • System classifies each device's uptime and utilization and shows the classification in the view

  Scenario: FR-003 • System shows quadrant details that group devices by their uptime and utilization classifications
    Then • System shows quadrant details that group devices by their uptime and utilization classifications

  Scenario: FR-004 • System shows device imbalances and errors for the selected scope and date range
    Then • System shows device imbalances and errors for the selected scope and date range

  Scenario: FR-005 • System exports the displayed TCR usage health results
    Then • System exports the displayed TCR usage health results

  Scenario: FR-006 • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models
    Then • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5774:1 | Scenario 1 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-001. |
| FR-002 | acceptance:ASTRA-5774:2 | Scenario 2 | Verify that • System classifies each device's uptime and utilization and shows the classification in the view. |
| FR-003 | acceptance:ASTRA-5774:3 | Scenario 3 | Verify that • System shows quadrant details that group devices by their uptime and utilization classifications. |
| FR-004 | acceptance:ASTRA-5774:4 | Scenario 4 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-004. |
| FR-005 | acceptance:ASTRA-5774:5 | Scenario 5 | Verify that • System exports the displayed TCR usage health results. |
| FR-006 | acceptance:ASTRA-5774:6 | Scenario 6 | Verify that • System shows and exports only the devices permitted by the user's role, institution, tenant, location and serviced device models. |
| GR-001..GR-030 | 30 Golden Repo statements (11 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: source OQ-003: canonical page name for TCR usage health is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: source OQ-029: whether the scope carries over to TCR-only pages is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: Whether the 97% uptime cutoff assumes wall-clock uptime is open (§16 Q19), since uptime is clipped to branch hours. _(Golden Repo: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85); `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What is the default date period, and does the date selection follow a Period pill or a configurable lookback?
- SQ-002. Which scope options are offered, does a chosen scope carry across pages, and how does scope behave for a user scoped to assigned branches or a Service Provider?
- SQ-003. Are incomplete device-days (is_complete = 0) excluded from or marked in these views?
- SQ-004. Which behavioral acceptance criteria define the scope selector (region/branch levels) and the permitted date range/presets?

## Source References

- feature:430587 — feature: As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view
- story:ASTRA-5774 — story: As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view
- acceptance:ASTRA-5774:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5774:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5774:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5774:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5774:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5774:6 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/data/device-health.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 38 verdict(s) logged; changed: 6 suggestion(s) dropped.
