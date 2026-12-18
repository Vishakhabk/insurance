# Feature: As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 430586 (non-normative context, from the feature title): As an Admin, User or Service Provider, the persona wants every page, API, export, job, configuration screen and write restricted to their institution, tenant, location and serviced device models so they only see and change what their role permits.

This specification carries 9 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-009) and 54 verified Golden Repo statement(s) (GR-001 to GR-054).

## Scope

In scope: the obligations acceptance:ASTRA-5773:1 through acceptance:ASTRA-5773:9 (see Functional Requirements).

Out of scope: see acceptance:ASTRA-5773:13 (recorded in Source References).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actors (from the user story only): Admin, User, Service Provider. Their specific permitted pages and actions are governed by acceptance:ASTRA-5773:1 (see Functional Requirements); no further permission detail is source-backed here.

From the Golden Repo:
- GR-002. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-018. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-019. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-020. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-024. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-029. All other roles (Admin, User) are not model-scoped and see every device model. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-031. A User cannot access the Admin section or Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-032. An Admin's analytics are not restricted by branch/site. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-033. Every page query joins the caller's scope view (§11). Service Provider users have device scope only and no rollup scope. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-037. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-044. Sign-in identity — The user is identified from the token's claims; email lookup is case-insensitive by collation — Contract 16 claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-045. User — email; name; avatar initials; phone; role (Admin / User / Service Provider); assigned branches/sites; enterprise access; serviced device models (Service Provider) — `REQ-CI-ROLE-*`, `REQ-CI-PROF-001` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-048. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-051. Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models gets no device or location rows and only the global catalogues (§11). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 4. Acceptance)_

## Feature Development Intent

User-story context (non-normative): restrict every page, API, export, job, configuration screen and write to the actor's institution, tenant, location and serviced device models, so each role only sees and changes what its role permits. No acceptance-backed obligations accompany this intent.

## UI Design & Interaction Contract

- • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions. _(FR-001; Source: acceptance:ASTRA-5773:1)_
- • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user. _(FR-002; Source: acceptance:ASTRA-5773:2)_
- • System limits Service Provider users to devices of the models they service on pages, APIs and exports. _(FR-003; Source: acceptance:ASTRA-5773:3)_
- • System shows an export only the rows the requesting user could view on the corresponding page. _(FR-006; Source: acceptance:ASTRA-5773:6)_

From the Golden Repo:
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_

## API Contract

From the Golden Repo:
- GR-034. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-036. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-038. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-009. Guidance API spec lists user administration operations (listUsers, setUserAccess, getServicedModels, setServicedModels); these are not in the admitted blueprint apiOperations. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- GR-010. Out-of-scope resources return the same response as not-found. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-011. Exports are audit logged with scope and period and exclude staff free text. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-012. Live-update event notifications are filtered to the caller's scope and need Legal review. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Scope-enforcement rules are stated once in Functional Requirements (acceptance:ASTRA-5773:2 to acceptance:ASTRA-5773:6, acceptance:ASTRA-5773:9). No additional rules are source-backed here.

From the Golden Repo:
- GR-003. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-004. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-005. The bootstrap rule grants exactly that and no more: a **user-administration capability** (`acc.user_role.ci_role` stays NULL, and the session reports `canAdministerUsers`), not the `admin` role, so a KBOP user administrator sees no cash data unless a CI admin also gives them a role. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-006. **The last admin.** A tenant always keeps at least one user who can administer CI users: removing or changing the role of the last `admin`, when no bootstrap user administrator remains either, is refused (409 `last_admin`). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-007. **Kinective staff** (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`) get **no FI data by default**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-014. **Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a tenant, branch and device-model scope is a join every page query makes: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-015. There is no server-side session (the Crossroads micro-frontend template, SRC-XR-MFE-001): the micro-frontend sends the shell's Auth0 access token with every `/api/v1` call, and ci-service validates it every time. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-017. No scope rows means no data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-021. **Scoped writes** check the target against the caller's scope view and stamp the session's `user_id`: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-022. Every write goes through ci-service's one write layer, which commits the change and its `audit_log` row (before/after JSON) in one transaction. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-023. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so the platform's `CONFIG_CHANGED` audit names the CI user; ci-service also writes an `audit_log` row with the _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-025. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, `ref.denomination`, the generic rows of `ref.error_code` and `fcst.model` hold no tenant data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-026. The views check provider status on every request, so a deactivated provider loses access at its users' next request; no session holds scope. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-028. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-030. If a Service Provider navigates to any other route, they are redirected to the TCR/TCD Maintenance Status page. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-035. Rule identity, device and location **assignments**, alert **recipients**, replenish **schedules** and their calendar (§10.2) — CI's database (`cfg.*`) — Device-level data that changes when devices move, thousands of rows per tenant, and recipient email addresses, which the platform's configuration store must not hold (it is free of personal data) _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-039. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-041. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-042. The gauge, table, and exports respect the current scope and period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_

## Data Model & Validation

No entities are admitted in the blueprint. The data areas to which scoping applies are defined by acceptance:ASTRA-5773:9 (see Functional Requirements). No further data model or validation detail is source-backed.

From the Golden Repo:
- GR-008. `acc.service_provider` is a global catalogue (ids allocated centrally, copied into every tenant database), and the partner → tenant grants live in the control-plane catalogue (`ci_catalog.service_provider_tenant`, §14.1), because they are read before a tenant database is chosen. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-040. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- GR-046. Personal data note: user name, email and phone, and technician name, are personal-data fields. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-049. Scope views and read views — `acc_v_user_device_scope`, `acc_v_user_location_scope`, `acc_v_user_rollup_scope`; device rollup, effective rule and cash order views — `db/tenant/V1_80__views.sql` — Built _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 4. Database (Flyway, MySQL 8.4))_
- GR-050. Grants — Every unit role's grants, table by table, matching `tests/db/expected_grants.txt` — `db/tenant/V1_85__grants.sql` — Built _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 4. Database (Flyway, MySQL 8.4))_

## Functional Requirements

- [FR1] FR-001. • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions _(Source: acceptance:ASTRA-5773:1)_
- [FR2] FR-002. • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user _(Source: acceptance:ASTRA-5773:2)_
- [FR3] FR-003. • System limits Service Provider users to devices of the models they service on pages, APIs and exports _(Source: acceptance:ASTRA-5773:3)_
- [FR4] FR-004. • System applies the same scope restrictions to configuration reads and to every write operation _(Source: acceptance:ASTRA-5773:4)_
- [FR5] FR-005. • System denies access and returns no data when the user's identity, tenant or scope cannot be determined or verified _(Source: acceptance:ASTRA-5773:5)_
- [FR6] FR-006. • System shows an export only the rows the requesting user could view on the corresponding page _(Source: acceptance:ASTRA-5773:6)_
- [FR7] FR-007. • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified _(Source: acceptance:ASTRA-5773:7)_
- [FR8] FR-008. • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim _(Source: acceptance:ASTRA-5773:8)_
- [FR9] FR-009. • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied _(Source: acceptance:ASTRA-5773:9)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-013. > **Legal review required.** This file covers retention, staff-data handling, tenant isolation and fail-closed access scoping (detail in the linked files). These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Cash Intelligence architecture — overview and decisions)_
- GR-027. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-043. Host system — Provides a Service Provider's serviced device models. — `REQ-CI-ROLE-004` — System not identified (source OQ-002) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-047. api unit: sign-in and session (§11 steps 1–5) — KBOP token check, claim checks, tenant resolution (FI user from the token, partner user from `CI-Tenant`), session start that upserts the user and audits it, the bootstrap user-administration rule, security events in `ci_catalog.security_event` — `services/ci-service/` (`Main.kt`, `Session.kt`, `access/SessionStart.kt`) — Built. Not yet: the alarm on a rising rate of security events _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-052. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-053. `t2-admin` (and the other `t2-` users) — 2 — As above — Tenant isolation: tenant 1's token never reaches tenant 2 _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-054. It does not use production, bank or personal data anywhere, including screenshots and logs. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 7. What a spec does not do)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-003, GR-004, GR-005, GR-006, GR-007, GR-008, GR-016, GR-018, GR-020, GR-021, GR-022, GR-023, GR-025, GR-036, GR-037, GR-038, GR-039, GR-040, GR-047, GR-048, GR-049, GR-050, GR-052.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-002, GR-018, GR-019, GR-020, GR-024, GR-029, GR-031, GR-032, GR-033, GR-037, GR-044, GR-045, GR-048, GR-051 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Introduction)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without an Overview widget or stated route)
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions
**Verify:** • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions.

### Scenario 2: [FR-002] • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user
**Verify:** • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user.

### Scenario 3: [FR-003] • System limits Service Provider users to devices of the models they service on pages, APIs and exports
**Verify:** • System limits Service Provider users to devices of the models they service on pages, APIs and exports.

### Scenario 4: [FR-004] • System applies the same scope restrictions to configuration reads and to every write operation
**Verify:** • System applies the same scope restrictions to configuration reads and to every write operation.

### Scenario 5: [FR-005] • System denies access and returns no data when the user's identity, tenant or scope cannot be determined or verified
**Verify:** • System denies access and returns no data when the user's identity, tenant or scope cannot be determined or verified.

### Scenario 6: [FR-006] • System shows an export only the rows the requesting user could view on the corresponding page
**Verify:** • System shows an export only the rows the requesting user could view on the corresponding page.

### Scenario 7: [FR-007] • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified
**Verify:** • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified.

### Scenario 8: [FR-008] • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim
**Verify:** • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim.

### Scenario 9: [FR-009] • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied
**Verify:** • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied.

```gherkin
Feature: As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits

  Scenario: FR-001 • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions
    Then • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions

  Scenario: FR-002 • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user
    Then • System limits every page, API response, export and scheduled job to the institution, tenant and location assigned to the requesting user

  Scenario: FR-003 • System limits Service Provider users to devices of the models they service on pages, APIs and exports
    Then • System limits Service Provider users to devices of the models they service on pages, APIs and exports

  Scenario: FR-004 • System applies the same scope restrictions to configuration reads and to every write operation
    Then • System applies the same scope restrictions to configuration reads and to every write operation

  Scenario: FR-005 • System denies access and returns no data when the user's identity, tenant or scope cannot be determined or verified
    Then • System denies access and returns no data when the user's identity, tenant or scope cannot be determined or verified

  Scenario: FR-006 • System shows an export only the rows the requesting user could view on the corresponding page
    Then • System shows an export only the rows the requesting user could view on the corresponding page

  Scenario: FR-007 • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified
    Then • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified

  Scenario: FR-008 • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim
    Then • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim

  Scenario: FR-009 • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied
    Then • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5773:1 | Scenario 1 | Verify that • System provides Admin, User and Service Provider roles, each with its own permitted pages and actions. |
| FR-002 | acceptance:ASTRA-5773:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:ASTRA-5773:3 | Scenario 3 | Verify that • System limits Service Provider users to devices of the models they service on pages, APIs and exports. |
| FR-004 | acceptance:ASTRA-5773:4 | Scenario 4 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-004. |
| FR-005 | acceptance:ASTRA-5773:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| FR-006 | acceptance:ASTRA-5773:6 | Scenario 6 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-006. |
| FR-007 | acceptance:ASTRA-5773:7 | Scenario 7 | Verify that • System records, for each of the identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations dependencies, whether it already exists, requires integration or new work, or remains unverified. |
| FR-008 | acceptance:ASTRA-5773:8 | Scenario 8 | Verify that • System does not describe the BRD as complete or the solution as production-ready unless supporting evidence and agreed dispositions exist for the claim. |
| FR-009 | acceptance:ASTRA-5773:9 | Scenario 9 | Verify that • System covers the applicable data areas (staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit) when scoping is applied. |
| GR-001..GR-054 | 54 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The requirement scopes Service Providers by device model (serviced models), while Link links providers to devices per device (cfm_device.service_provider_id); the guidance flags this scope mismatch as unsettled (§16 Q2). _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping; `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…; `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- OQ-002. [BLOCKING] Question: source OQ-002: the source of Service Provider serviced device models and the provisioning of roles and assigned branches/sites are unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: Open question Q2 on serviced device models remains unresolved in the architecture touchpoints. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: How are delivery dependencies (identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment, operations) classified as existing, needing integration, new work or unverified, and where is that recorded?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-002, GR-018, GR-019, GR-020, GR-024, GR-029, GR-031, GR-032, GR-033, GR-037, GR-044, GR-045, GR-048, GR-051 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which behavioral acceptance criteria define the scope restriction by institution, tenant, location and serviced device model for each page, API, export, job, configuration screen and write? None are supplied for this feature.
- SQ-002. Confirm whether this unresolved detail is required (acceptance:ASTRA-5773:11): The same scope rules be enforced in the service layer so a page, an API call, an export and a background job return the same data for the same user.
- SQ-003. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-004. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-005. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-006. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-007. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-008. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. What is the permission matrix for Admin, User and Service Provider? No acceptance supplies it. — resolved by GR-003, GR-004, GR-005, GR-006, GR-007, GR-008, GR-016, GR-018, GR-020, GR-021, GR-022, GR-023, GR-025, GR-036, GR-037, GR-038, GR-039, GR-040, GR-047, GR-048, GR-049, GR-050, GR-052, GR-002, GR-019, GR-024, GR-029, GR-031, GR-032, GR-033, GR-044, GR-045, GR-051: GR-003: **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. GR-004: Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. GR-005: The bootstrap rule grants exactly that and no more: a **user-administration capability** (`acc.user_role.ci_role` stays NULL, and the session reports `canAdministerUsers`), not the `admin` role, so a KBOP user administrator sees no cash data unless a CI admin also gives them a role.

## Source References

- feature:430586 — feature: As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits
- story:ASTRA-5773 — story: As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits
- acceptance:ASTRA-5773:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:7 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:8 — normative backlog acceptance obligation
- acceptance:ASTRA-5773:9 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: not run (the checking call failed or was rejected); the specification is kept as assembled.
