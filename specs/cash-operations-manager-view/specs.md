# Feature: As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature lets a cash operations manager view branch cash positioning and cash orders by region and branch, to focus replenishment and ordering decisions. Normative behavior is limited to the six behavioral acceptance obligations (see Functional Requirements).

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 31 verified Golden Repo statement(s) (GR-001 to GR-031).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: cash operations manager (named by the user story; this does not by itself establish permissions).
- Permission-related obligation: acceptance:ASTRA-5770:5 (see Functional Requirements).

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-029. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-030. A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story context (non-normative): the cash operations manager wants to view branch cash positioning and cash orders by region and branch to focus replenishment and ordering decisions. This is intent only, not a verified behavior.

## UI Design & Interaction Contract

- • The branch positioning view lists branches by default. _(FR-001; Source: acceptance:ASTRA-5770:1)_
- • A region picker filters the branch list to the selected region. _(FR-002; Source: acceptance:ASTRA-5770:2)_
- • Clicking a branch row drills into the selected branch. _(FR-003; Source: acceptance:ASTRA-5770:3)_
- • Cash order information is limited to the user's authorized scope. _(FR-005; Source: acceptance:ASTRA-5770:5)_
- • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications. _(FR-006; Source: acceptance:ASTRA-5770:6)_

From the Golden Repo:
- GR-006. The default view lists branches; a region picker filters to a region, and clicking a branch row drills into that branch. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-007. An Interval control offers presets 30, 60, 90, 120, and 180 days, defaulting to 90 days. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-008. Custom Start and End date pickers override the preset and add a 'Custom' option. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-013. A search box filters by device, branch, or region name. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_
- GR-014. Region and branch are selected via the scope switcher, each showing a count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search; `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- GR-015. The default scope is 'All regions'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search)_

Related to this feature, not this feature's own source:
- GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-027. The default view level is regions. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_
- GR-028. The table reacts to the selected scope and search. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search)_

## API Contract

From the Golden Repo:
- GR-017. The guidance API specification defines GET /branch-positioning/summary as the branch positioning summary operation, restricted to admin and user roles and reading device-level facts. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- GR-021. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-023. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-024. `Scope is never a client parameter. ci-service binds the session's user to the scope views (§11); a device or location outside the caller's scope answers 404, exactly like one that does not exist.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Business Logic & Rules

Business rules are limited to the behavioral acceptance obligations (see Functional Requirements). In particular, acceptance:ASTRA-5770:5 constrains cash order information to the user's authorized scope. No flagging, share-spread, rebalancing or ordering rules are source-backed by owned acceptance evidence.

From the Golden Repo:
- GR-002. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-004. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-009. All panels respect the selected scope and interval. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval)_
- GR-010. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-011. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-012. A 'Low-share devices at risk' card shows the number of low-share devices projected to run empty within a week. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_

Related to this feature, not this feature's own source:
- GR-025. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-031. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_

## Data Model & Validation

From the Golden Repo:
- GR-001. cash.cash_order (cash_order_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-003. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-016. `stg.cm_order`, `stg.cm_order_detail` — `CashOrders`, `CashOrderDetails` ∪ their `*History`; `CashOrderRequests.IsEmergency` — `(source_instance_id, CashOrderId)`; `(source_instance_id, CashOrderDetailsId)` — Dedupe on id preferring live; orders are archived daily. `IsEmergency` is captured on first sight (requests are purged daily and their history omits it). Per-terminal state is `CashOrderDetails.TermStatus` _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- GR-026. The branch positioning summary reads cash.device_daily_activity and cash.device_projection; the branches list reads the same two tables. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_

## Functional Requirements

- [FR1] FR-001. • The branch positioning view lists branches by default _(Source: acceptance:ASTRA-5770:1)_
  - GR-018. The guidance API specification defines GET /branch-positioning/branches as the branches table operation with share spread and flag, accepting locationId, From/To interval, sort, cursor and limit parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [FR2] FR-002. • A region picker filters the branch list to the selected region _(Source: acceptance:ASTRA-5770:2)_
- [FR3] FR-003. • Clicking a branch row drills into the selected branch _(Source: acceptance:ASTRA-5770:3)_
  - GR-019. The guidance API specification defines GET /branch-positioning/branches/{locationId} as the per-device positioning drill-down for one branch. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [FR4] FR-004. • Users can choose an interval to focus the positioning analysis _(Source: acceptance:ASTRA-5770:4)_
  - GR-020. The branch positioning operations accept From and To query parameters, which define the interval for the positioning analysis. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [FR5] FR-005. • Cash order information is limited to the user's authorized scope _(Source: acceptance:ASTRA-5770:5)_
- [FR6] FR-006. • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications _(Source: acceptance:ASTRA-5770:6)_
  - GR-022. Cash Order Management — `GET /cash-orders/summary`, `/cash-orders/levels/{panel}`; `POST /cash-orders/recommendations`, `/recommendations/export` — admin, user — COM-001…008 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-002, GR-003, GR-004, GR-006, GR-016, GR-017, GR-018, GR-019, GR-021, GR-022, GR-026.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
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
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The branch positioning view lists branches by default
**Verify:** • The branch positioning view lists branches by default.

### Scenario 2: [FR-002] • A region picker filters the branch list to the selected region
**Verify:** • A region picker filters the branch list to the selected region.

### Scenario 3: [FR-003] • Clicking a branch row drills into the selected branch
**Verify:** • Clicking a branch row drills into the selected branch.

### Scenario 4: [FR-004] • Users can choose an interval to focus the positioning analysis
**Verify:** • Users can choose an interval to focus the positioning analysis.

### Scenario 5: [FR-005] • Cash order information is limited to the user's authorized scope
**Verify:** • Cash order information is limited to the user's authorized scope.

### Scenario 6: [FR-006] • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications
**Verify:** • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications.

```gherkin
Feature: As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions

  Scenario: FR-001 • The branch positioning view lists branches by default
    Then • The branch positioning view lists branches by default

  Scenario: FR-002 • A region picker filters the branch list to the selected region
    Then • A region picker filters the branch list to the selected region

  Scenario: FR-003 • Clicking a branch row drills into the selected branch
    Then • Clicking a branch row drills into the selected branch

  Scenario: FR-004 • Users can choose an interval to focus the positioning analysis
    Then • Users can choose an interval to focus the positioning analysis

  Scenario: FR-005 • Cash order information is limited to the user's authorized scope
    Then • Cash order information is limited to the user's authorized scope

  Scenario: FR-006 • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications
    Then • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5770:1 | Scenario 1 | Verify that • The branch positioning view lists branches by default. |
| FR-002 | acceptance:ASTRA-5770:2 | Scenario 2 | Verify that • A region picker filters the branch list to the selected region. |
| FR-003 | acceptance:ASTRA-5770:3 | Scenario 3 | Verify that • Clicking a branch row drills into the selected branch. |
| FR-004 | acceptance:ASTRA-5770:4 | Scenario 4 | Verify that • Users can choose an interval to focus the positioning analysis. |
| FR-005 | acceptance:ASTRA-5770:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| FR-006 | acceptance:ASTRA-5770:6 | Scenario 6 | Verify that • The API inventory lists the branch positioning and cash order endpoints with links to their approved OpenAPI specifications. |
| GR-001..GR-031 | 31 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: What "interval" values or format may users choose for acceptance:ASTRA-5770:4 (for example date range versus preset period), and what is the default interval?
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which role(s) may view this data, and how is access scoped (no permissions are source-backed)? / What defines the "authorized scope" for cash order information in acceptance:ASTRA-5770:5 (which roles, branches or regions), and how is out-of-scope data handled in the response?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: What does "drills into the selected branch" display for acceptance:ASTRA-5770:3 (per-device positioning, cash orders, or both)?

Suggested questions (unverified, not blocking):
- SQ-001. What behavioral acceptance criteria define "branch cash positioning" and "cash orders" views for this feature?
- SQ-002. How is data grouped and filtered by region and branch, and how are regions and branches defined?
- SQ-003. Which exact endpoints (METHOD /path) constitute the "branch positioning and cash order endpoints" listed in the API inventory for acceptance:ASTRA-5770:6, and where is the API inventory maintained?
- SQ-004. Which application type(s) apply (none selected in job settings)?
- SQ-005. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

## Source References

- feature:430583 — feature: As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions
- story:ASTRA-5770 — story: As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions
- acceptance:ASTRA-5770:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5770:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5770:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5770:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5770:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5770:6 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- Selected guidance: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 23 verdict(s) logged; no change.
