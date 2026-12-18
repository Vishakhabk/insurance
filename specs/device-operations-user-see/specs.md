# Feature: As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative user-story context: a device operations user wants to see TCR device health and usage with uptime and utilization classifications so that imbalances and errors can be found. The story description (not behavioral acceptance) mentions scope and date selection, classifications, quadrant details, imbalance and error listings, and export of displayed results.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 21 verified Golden Repo statement(s) (GR-001 to GR-021).

## Scope

In scope: the behavioral obligations acceptance:ASTRA-5771:1 through acceptance:ASTRA-5771:5, stated once under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the user-story statement only): a device operations user. This names a persona only; it does not establish permissions.
- The authorized-scope qualifier of acceptance:ASTRA-5771:3 is stated once in Functional Requirements.

From the Golden Repo:
- GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

Related to this feature, not this feature's own source:
- GR-015. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story context (non-normative): see the TCR device health and usage with uptime and utilization classifications so that imbalances and errors can be found.

## UI Design & Interaction Contract

- • Users can select scope and date range for TCR health and usage views. _(FR-001; Source: acceptance:ASTRA-5771:1)_
- • Devices are classified by uptime and utilization and shown in a quadrant view with details. _(FR-002; Source: acceptance:ASTRA-5771:2)_
- • Imbalances and errors are listed for devices within the user's authorized scope. _(FR-003; Source: acceptance:ASTRA-5771:3)_
- • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications. _(FR-005; Source: acceptance:ASTRA-5771:5)_

From the Golden Repo:
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. The page includes TCR devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-009. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-013. Selecting a quadrant reveals the detail table for that group. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_

## API Contract

- Blueprint apiOperations: none extracted.
- acceptance:ASTRA-5771:5 is stated once in Functional Requirements; the specific METHOD /path names are not admitted in the blueprint.
- Endpoint paths, request/response/error behavior and authentication are not source-backed. See Open Questions.

From the Golden Repo:
- GR-016. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. GET /tcr-usage/quadrants returns device counts per uptime/utilization quadrant for TCRs only, taking location and From/To date parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-018. GET /tcr-usage/devices returns the quadrant detail table, requiring a quadrant query parameter, with location, date range, sort and paging parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-019. GET /tcr-usage/export exports either the transactions CSV or the usage report CSV, selected by the report parameter, with location and date range parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-021. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-020. Scope is bound server-side to the session user; out-of-scope devices or locations answer 404. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-006. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-007. Load/unload is replenishment, not usage. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-010. The gauge, table, and exports respect the current scope and period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-012. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_

Related to this feature, not this feature's own source:
- GR-005. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_

## Data Model & Validation

From the Golden Repo:
- GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-014. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_

## Functional Requirements

- [FR1] FR-001. • Users can select scope and date range for TCR health and usage views _(Source: acceptance:ASTRA-5771:1)_
- [FR2] FR-002. • Devices are classified by uptime and utilization and shown in a quadrant view with details _(Source: acceptance:ASTRA-5771:2)_
- [FR3] FR-003. • Imbalances and errors are listed for devices within the user's authorized scope _(Source: acceptance:ASTRA-5771:3)_
- [FR4] FR-004. • Users can export the TCR health and usage results _(Source: acceptance:ASTRA-5771:4)_
- [FR5] FR-005. • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications _(Source: acceptance:ASTRA-5771:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-011. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-002, GR-003, GR-004, GR-006, GR-016, GR-017, GR-018, GR-019, GR-021.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-002.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Users can select scope and date range for TCR health and usage views
**Verify:** • Users can select scope and date range for TCR health and usage views.

### Scenario 2: [FR-002] • Devices are classified by uptime and utilization and shown in a quadrant view with details
**Verify:** • Devices are classified by uptime and utilization and shown in a quadrant view with details.

### Scenario 3: [FR-003] • Imbalances and errors are listed for devices within the user's authorized scope
**Verify:** • Imbalances and errors are listed for devices within the user's authorized scope.

### Scenario 4: [FR-004] • Users can export the TCR health and usage results
**Verify:** • Users can export the TCR health and usage results.

### Scenario 5: [FR-005] • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications
**Verify:** • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications.

```gherkin
Feature: As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors

  Scenario: FR-001 • Users can select scope and date range for TCR health and usage views
    Then • Users can select scope and date range for TCR health and usage views

  Scenario: FR-002 • Devices are classified by uptime and utilization and shown in a quadrant view with details
    Then • Devices are classified by uptime and utilization and shown in a quadrant view with details

  Scenario: FR-003 • Imbalances and errors are listed for devices within the user's authorized scope
    Then • Imbalances and errors are listed for devices within the user's authorized scope

  Scenario: FR-004 • Users can export the TCR health and usage results
    Then • Users can export the TCR health and usage results

  Scenario: FR-005 • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications
    Then • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5771:1 | Scenario 1 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-001. |
| FR-002 | acceptance:ASTRA-5771:2 | Scenario 2 | Verify that • Devices are classified by uptime and utilization and shown in a quadrant view with details. |
| FR-003 | acceptance:ASTRA-5771:3 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5771:4 | Scenario 4 | Verify that • Users can export the TCR health and usage results. |
| FR-005 | acceptance:ASTRA-5771:5 | Scenario 5 | Verify that • The API inventory lists the TCR health, usage and export endpoints with links to their approved OpenAPI specifications. |
| GR-001..GR-021 | 21 Golden Repo statements (8 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Ranges for uptime/utilization classification thresholds and rule parameters are not stated in the guidance (architecture Q47). _(Golden Repo: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- OQ-002. [BLOCKING] Question: How service providers are scoped to TCR/TCD device models remains open (Q2), affecting which devices a Service Provider sees in health and usage views. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-003. [BLOCKING] Conflict: Service-provider scoping conflict: requirements scope providers by device model while Link links them per device (Q2). _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…; `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-004. [BLOCKING] Question: Open question recorded in guidance: whether the 97% uptime cutoff assumes wall-clock uptime, since downtime is clipped to branch hours (stricter than wall-clock). _(Golden Repo: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which "errors" must be surfaced (error sources, severities, time window), and how are they associated with a device?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which uptime classifications (categories and the rule/thresholds that assign a device to each) must be shown for TCR devices?
- SQ-002. Which utilization classifications (categories and thresholds) must be shown, and how are "imbalances" defined?
- SQ-003. Which page, widget, or screen presents this information, and what filters, sorting, and empty/loading/error states are required?
- SQ-004. What freshness and performance targets apply to the displayed health and usage data?
- SQ-005. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. What device scope applies to this view (TCR only, or TCR/TCD), and how are roles/branch scope applied to a device operations user? — resolved by GR-002: GR-002: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing).
- RS-2. Which API operations and data entities back this feature? — resolved by GR-002, GR-003, GR-004, GR-006, GR-016, GR-017, GR-018, GR-019, GR-021: GR-002: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). GR-003: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. GR-004: **TCR transaction count** = distinct `transaction_id` over **customer** rows only.

## Source References

- feature:430584 — feature: As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors
- story:ASTRA-5771 — story: As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors
- acceptance:ASTRA-5771:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5771:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5771:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5771:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5771:5 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- Selected guidance: `products/cash-intelligence/data/device-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 26 verdict(s) logged; no change.
