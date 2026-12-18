# Feature: Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 430590 (source anchor feature:430590) is titled: "Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes". It belongs to source epic 430570 (ASTRA-5757, "Cash Operations, Forecasting, Configuration and Role-Scoped Access").

This feature specifies fail-closed, role- and scope-restricted access control for the Admin, User and Service Provider roles across pages, APIs, exports, jobs, configuration screens and writes. The normative obligations are the ten behavioral acceptance items listed under Functional Requirements (acceptance:ASTRA-5777:1 through acceptance:ASTRA-5777:10).

This specification carries 10 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-010) and 47 verified Golden Repo statement(s) (GR-001 to GR-047).

## Scope

In scope: the behavioral acceptance obligations acceptance:ASTRA-5777:1 through acceptance:ASTRA-5777:10, as stated once under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Roles named in the feature title (non-normative context): Admin, User, Service Provider. No behavioral acceptance owned here establishes permissions, so no permission matrix is asserted. No source-backed items beyond the role names. Permission details are recorded as Open Questions.

From the Golden Repo:
- GR-003. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-004. source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- GR-012. **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an attachment (§11). _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-018. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-037. An Admin can access all analytics pages (My institution navigation). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-038. An Admin can access the Admin section, including Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-039. An Admin's analytics are not restricted by branch/site. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-040. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-041. A User cannot access the Admin section or Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-047. All other roles (Admin, User) are not model-scoped and see every device model. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Related to this feature, not this feature's own source:
- GR-009. PUT /users/{userId}/access writes role and location access; no role row means no access; enterprise access is Admin-only; bootstrap user admin limited to role and locations. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- GR-011. Large exports run as background jobs under the requesting user's scope and only the requesting user can read the export job. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Exports (large, background))_
- GR-029. UserAccessWrite lets an admin set ciRole to admin, user, service_provider or null, where null removes access, with locationIds and an admin-only hasEnterpriseAccess flag. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Feature Development Intent

Per the feature title, the intent is fail-closed, role- and scope-restricted access across pages, APIs, exports, jobs, configuration and writes. No further source-backed intent is available (empty description).

## UI Design & Interaction Contract

- • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write. _(FR-001; Source: acceptance:ASTRA-5777:1)_
- • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected. _(FR-002; Source: acceptance:ASTRA-5777:2)_
- • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant. _(FR-004; Source: acceptance:ASTRA-5777:4)_

From the Golden Repo:
- GR-002. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_

## API Contract

Blueprint apiOperations: none extracted. No source-backed API operations.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-005. ci-service binds the session user to scope views; out-of-scope devices or locations answer 404 like nonexistent ones, and scope is never a client parameter. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- GR-006. `A user with neither a CI role ('acc.user_role' row) nor the bootstrap user-administration capability ('acc.user_capability') gets 403 'no_ci_role'; a bootstrap user administrator gets a session with 'ciRole' null and 'canAdministerUsers' true.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-007. Partner tenant selection via CI-Tenant selects among granted tenants only; FI users who send it are refused with 403 tenant_not_granted. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-008. GET /catalog/{catalog} serves global catalogues readable by all roles including Service Providers; they hold no tenant data. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-010. Removing or demoting a tenant's last administrator is refused with 409 last_admin. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- GR-026. `description: Not found, or outside the caller's scope (the two are indistinguishable by design).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-027. `Logged as an export audit row ('audit.audit_log') with scope and period. Staff free text (technician names, notes) is never exported (§13.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-028. `Filtering notifications by scope is access control: Legal review with §11.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

The business rules are the behavioral obligations stated once under Functional Requirements (acceptance:ASTRA-5777:1 to acceptance:ASTRA-5777:10). No additional source-backed rules.

From the Golden Repo:
- GR-001. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-013. Technician name and notes are staff free text: excluded from exports and AI prompts by default (§13.1). _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-014. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-015. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-017. **service provider → none**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-019. **Scoped writes** check the target against the caller's scope view and stamp the session's `user_id`: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-020. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-021. partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-022. **Kinective staff** (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`) get **no FI data by default**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-023. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-024. Any other combination, a missing claim, or a claim longer than its `acc.app_user` column → deny. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 2. Require userid and usertype, and an entitytype that matches the type: FI for)_
- GR-025. **Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a tenant, branch and device-model scope is a join every page query makes: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-030. **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-042. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-043. The navigation hides all other analytics pages and the Admin section for a Service Provider. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-044. If a Service Provider navigates to any other route, they are redirected to the TCR/TCD Maintenance Status page. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-045. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-046. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

## Data Model & Validation

Blueprint entities: none extracted. No source-backed items.

## Functional Requirements

- [FR1] FR-001. • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write. _(Source: acceptance:ASTRA-5777:1)_
  - GR-032. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected. _(Source: acceptance:ASTRA-5777:2)_
  - GR-033. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change. _(Source: acceptance:ASTRA-5777:3)_
- [FR4] FR-004. • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant. _(Source: acceptance:ASTRA-5777:4)_
  - GR-035. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR5] FR-005. • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged. _(Source: acceptance:ASTRA-5777:5)_
- [FR6] FR-006. • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data. _(Source: acceptance:ASTRA-5777:6)_
  - GR-034. Tenant — FI users: from the token; an FI user who sends `CI-Tenant` is refused with 403 `tenant_not_granted`, never redirected. Partner users: the `CI-Tenant` header carries the tenant chosen from `GET /session/tenants` (one per session, §16 Q22); it selects among the partner's granted tenants and never widens them. Staff: none (§16 Q26). A frozen tenant is read-only: writes answer 403 `tenant_read_only` _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-036. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [FR7] FR-007. • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied. _(Source: acceptance:ASTRA-5777:7)_
- [FR8] FR-008. • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition. _(Source: acceptance:ASTRA-5777:8)_
- [FR9] FR-009. • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted. _(Source: acceptance:ASTRA-5777:9)_
- [FR10] FR-010. • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified. _(Source: acceptance:ASTRA-5777:10)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-031. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-014, GR-015, GR-016, GR-019, GR-020, GR-021, GR-022, GR-024, GR-030, GR-032, GR-033, GR-034, GR-035, GR-036.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

## Acceptance Scenarios

### Scenario 1: [FR-001] • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write
**Verify:** • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write.

### Scenario 2: [FR-002] • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected
**Verify:** • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected.

### Scenario 3: [FR-003] • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change
**Verify:** • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change.

### Scenario 4: [FR-004] • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant
**Verify:** • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant.

### Scenario 5: [FR-005] • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged
**Verify:** • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged.

### Scenario 6: [FR-006] • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data
**Verify:** • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data.

### Scenario 7: [FR-007] • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied
**Verify:** • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied.

### Scenario 8: [FR-008] • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition
**Verify:** • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition.

### Scenario 9: [FR-009] • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted
**Verify:** • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted.

### Scenario 10: [FR-010] • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified
**Verify:** • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified.

```gherkin
Feature: Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes

  Scenario: FR-001 • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write
    Then • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write

  Scenario: FR-002 • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected
    Then • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected

  Scenario: FR-003 • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change
    Then • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change

  Scenario: FR-004 • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant
    Then • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant

  Scenario: FR-005 • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged
    Then • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged

  Scenario: FR-006 • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data
    Then • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data

  Scenario: FR-007 • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied
    Then • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied

  Scenario: FR-008 • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition
    Then • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition

  Scenario: FR-009 • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted
    Then • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted

  Scenario: FR-010 • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified
    Then • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5777:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:ASTRA-5777:2 | Scenario 2 | Verify that • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected. |
| FR-003 | acceptance:ASTRA-5777:3 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5777:4 | Scenario 4 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-004. |
| FR-005 | acceptance:ASTRA-5777:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| FR-006 | acceptance:ASTRA-5777:6 | Scenario 6 | Verify that • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data. |
| FR-007 | acceptance:ASTRA-5777:7 | Scenario 7 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-007. |
| FR-008 | acceptance:ASTRA-5777:8 | Scenario 8 | Verify that • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition. |
| FR-009 | acceptance:ASTRA-5777:9 | Scenario 9 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-009. |
| FR-010 | acceptance:ASTRA-5777:10 | Scenario 10 | Verify that • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified. |
| GR-001..GR-047 | 47 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open architecture question: the source of serviced device models and how service providers are modelled (Q2), and the KBOP claim timeline (Q1), remain open. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-002. [BLOCKING] Question: Provider scope is by device model in the requirement but per device in the Link data; this is unsettled. _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- OQ-003. [BLOCKING] Question: source OQ-002 is open: the source of a Service Provider's serviced device models and the provisioning of roles and assigned branches/sites are unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: source OQ-005 is open: no non-functional requirements (security beyond RBAC, audit logging, etc.) are stated in the source. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: Source uses two names for the same Service Provider-accessible pages (source OQ-003 in the guidance repo); confirm canonical page names for access-control enforcement. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Requirements — Roles & Access Control)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: For each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations: does the dependency already exist, need integration or new work, or remain unverified?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which specific pages, API endpoints (METHOD /path), exports, scheduled jobs, configuration screens and write operations are covered by this access-control work?
- SQ-002. What audit-logging or evidence requirements apply to access decisions and writes?
- SQ-003. What test evidence constitutes the release-evidence boundary, and what is an agreed disposition for open items?
- SQ-004. Confirm whether this unresolved detail is required: Non-normative story context: access-control behaviour not be described as complete or production-ready until supporting test evidence exists and open items…
- SQ-005. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-006. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. What permissions does each of Admin, User and Service Provider hold for each surface (pages, APIs, exports, jobs, configuration, writes)? — resolved by GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047: GR-003: "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). GR-004: source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` GR-012: **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an attachment (§11).

## Source References

- feature:430590 — feature: Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes
- story:ASTRA-5777 — story: Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes
- acceptance:ASTRA-5777:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:7 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:8 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:9 — normative backlog acceptance obligation
- acceptance:ASTRA-5777:10 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/open-questions.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `products/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 47 verdict(s) logged; changed: 1 statement(s) moved to related; 4 suggestion(s) dropped.
