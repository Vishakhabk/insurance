## Functional Acceptance Criteria

Non-normative context: the feature title names fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes. This is the feature's goal label only and is not an acceptance obligation.

Non-normative context from story:ASTRA-5777 (user-story narrative, not an obligation): the story intends fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, scheduled jobs, configuration screens and write operations. This narrative is not acceptance support for any specific behavior.

Each behavioral acceptance obligation for this feature is stated once below in its canonical form.

- [R1] acceptance:ASTRA-5777:1: • A request from an Admin, User or Service Provider is limited to the institution, tenant and location its role permits on every page, API, export, job, configuration screen and write. _(FR-001)_
- [R2] acceptance:ASTRA-5777:2: • A Service Provider can view and act only on devices whose models it services; requests for other device models are rejected. _(FR-002)_
- [R3] acceptance:ASTRA-5777:3: • When the caller's role or scope cannot be determined, the system denies the request instead of returning data or applying a change. _(FR-003)_
- [R4] acceptance:ASTRA-5777:4: • An export or scheduled job contains only the rows within the requesting user's scope and never includes data from another tenant. _(FR-004)_
- [R5] acceptance:ASTRA-5777:5: • A write attempted outside the caller's scope or role is rejected and leaves stored data unchanged. _(FR-005)_
- [R6] acceptance:ASTRA-5777:6: • Each tenant's data is held in its own database and object-storage bucket, and a caller authenticated for one tenant cannot read another tenant's data. _(FR-006)_
- [R7] acceptance:ASTRA-5777:7: • Access denials and scope-restricted writes are recorded in the audit trail with who, what, when and which scope applied. _(FR-007)_
- [R8] acceptance:ASTRA-5777:8: • Access-control behaviour is not reported as complete or production-ready until supporting test evidence is available and every open item has an agreed disposition. _(FR-008)_
- [R9] acceptance:ASTRA-5777:9: • The data areas covered by access control (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports and audit) each have the role and scope restrictions applied and none is left unrestricted. _(FR-009)_
- [R10] acceptance:ASTRA-5777:10: • Each identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as already existing, requiring integration or new work, or unverified. _(FR-010)_

**Open Questions**

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R11] feature:430590: feature title only.
- [R12] Source epic context: ASTRA-5757 (Cash Operations, Forecasting, Configuration and Role-Scoped Access), recorded as traceability context only.

- [R13] acceptance:ASTRA-5777:1 through acceptance:ASTRA-5777:10 trace to parent story:ASTRA-5777 (Story ID 430590) and .
- [R14] Each obligation is stated once, with its ID, in Functional Acceptance Criteria.

## Assumptions

Not specified in the source.

## Notes

**Open Questions**

## Golden Repo Statements

- [R15] GR-001. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R16] GR-002. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R17] GR-003. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R18] GR-004. source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- [R19] GR-012. **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an attachment (§11). _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R20] GR-013. Technician name and notes are staff free text: excluded from exports and AI prompts by default (§13.1). _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R21] GR-014. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R22] GR-015. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R23] GR-016. with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R24] GR-017. **service provider → none**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R25] GR-018. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R26] GR-019. **Scoped writes** check the target against the caller's scope view and stamp the session's `user_id`: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R27] GR-020. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R28] GR-021. partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R29] GR-022. **Kinective staff** (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`) get **no FI data by default**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R30] GR-023. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R31] GR-024. Any other combination, a missing claim, or a claim longer than its `acc.app_user` column → deny. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 2. Require userid and usertype, and an entitytype that matches the type: FI for)_
- [R32] GR-025. **Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a tenant, branch and device-model scope is a join every page query makes: _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R33] GR-030. **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R34] GR-032. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R35] GR-033. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R36] GR-034. Tenant — FI users: from the token; an FI user who sends `CI-Tenant` is refused with 403 `tenant_not_granted`, never redirected. Partner users: the `CI-Tenant` header carries the tenant chosen from `GET /session/tenants` (one per session, §16 Q22); it selects among the partner's granted tenants and never widens them. Staff: none (§16 Q26). A frozen tenant is read-only: writes answer 403 `tenant_read_only` _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R37] GR-035. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R38] GR-036. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R39] GR-037. An Admin can access all analytics pages (My institution navigation). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R40] GR-038. An Admin can access the Admin section, including Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R41] GR-039. An Admin's analytics are not restricted by branch/site. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R42] GR-040. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R43] GR-041. A User cannot access the Admin section or Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R44] GR-042. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R45] GR-043. The navigation hides all other analytics pages and the Admin section for a Service Provider. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R46] GR-044. If a Service Provider navigates to any other route, they are redirected to the TCR/TCD Maintenance Status page. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R47] GR-045. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R48] GR-046. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R49] GR-047. All other roles (Admin, User) are not model-scoped and see every device model. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Related to this feature, not this feature's own source:
- [R50] GR-005. ci-service binds the session user to scope views; out-of-scope devices or locations answer 404 like nonexistent ones, and scope is never a client parameter. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R51] GR-006. `A user with neither a CI role ('acc.user_role' row) nor the bootstrap user-administration capability ('acc.user_capability') gets 403 'no_ci_role'; a bootstrap user administrator gets a session with 'ciRole' null and 'canAdministerUsers' true.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R52] GR-007. Partner tenant selection via CI-Tenant selects among granted tenants only; FI users who send it are refused with 403 tenant_not_granted. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R53] GR-008. GET /catalog/{catalog} serves global catalogues readable by all roles including Service Providers; they hold no tenant data. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R54] GR-009. PUT /users/{userId}/access writes role and location access; no role row means no access; enterprise access is Admin-only; bootstrap user admin limited to role and locations. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- [R55] GR-010. Removing or demoting a tenant's last administrator is refused with 409 last_admin. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- [R56] GR-011. Large exports run as background jobs under the requesting user's scope and only the requesting user can read the export job. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Exports (large, background))_
- [R57] GR-026. `description: Not found, or outside the caller's scope (the two are indistinguishable by design).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R58] GR-027. `Logged as an export audit row ('audit.audit_log') with scope and period. Staff free text (technician names, notes) is never exported (§13.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R59] GR-028. `Filtering notifications by scope is access control: Legal review with §11.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R60] GR-029. UserAccessWrite lets an admin set ciRole to admin, user, service_provider or null, where null removes access, with locationIds and an admin-only hasEnterpriseAccess flag. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R61] GR-031. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_

Decision checklist:
- [R62] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R63] Data source: settled by GR-001, GR-014, GR-015, GR-016, GR-019, GR-020, GR-021, GR-022, GR-024, GR-030, GR-032, GR-033, GR-034, GR-035, GR-036.
- [R64] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R65] Role mapping: **Decision needed** (GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047 state part of it, but a BLOCKING question in this category is open).
- [R66] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R67] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R68] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R69] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R70] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R71] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R72] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R73] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R74] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R75] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage)
- [R76] `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- [R77] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

Golden Repo questions, conflicts and decisions:
- [R78] [BLOCKING] Question: Open architecture question: the source of serviced device models and how service providers are modelled (Q2), and the KBOP claim timeline (Q1), remain open.
- [R79] [BLOCKING] Question: Provider scope is by device model in the requirement but per device in the Link data; this is unsettled.
- [R80] [BLOCKING] Question: source OQ-002 is open: the source of a Service Provider's serviced device models and the provisioning of roles and assigned branches/sites are unresolved.
- [R81] [BLOCKING] Question: source OQ-005 is open: no non-functional requirements (security beyond RBAC, audit logging, etc.) are stated in the source.
- [R82] [BLOCKING] Question: Source uses two names for the same Service Provider-accessible pages (source OQ-003 in the guidance repo); confirm canonical page names for access-control enforcement.

Decisions needed before coding (not blocking):
- [R83] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: For each dependency area (identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment, operations), what is the agreed classification (already exists, needs integration, new work, unverified)?
- [R84] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R85] Decision needed: Role mapping (GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047 state part of it, but a BLOCKING question in this category is open).
- [R86] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R87] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R88] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R89] SQ-001. Which API operations, request/response/error behaviors and token/session behaviors are in scope for this feature? (Data source is settled by GR-001, GR-014, GR-015, GR-016, GR-019, GR-020, GR-021, GR-022, GR-024, GR-030, GR-032, GR-033, GR-034, GR-035, GR-036)
- [R90] SQ-002. Which data areas carrying scoped data (staging, reference, inventory, snapshots, activity, orders, device health, forecasts, configuration, operations, exports, audit) require verified restriction, and what acceptance defines "not left unrestricted"? Story narrative names these areas but no behavioral acceptance does.
- [R91] SQ-003. What security, auditing and availability targets apply? None are stated in the owned source evidence.
- [R92] SQ-004. What retention period applies to audit-trail records of access denials and scope-restricted writes (not specified by the owned acceptance)?
- [R93] SQ-005. Is the unresolved disposition of open items referenced in acceptance:ASTRA-5777:8 tracked in a named register, and who agrees each disposition (not specified by the owned acceptance)?
- [R94] SQ-006. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R95] SQ-007. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R96] RS-1. Which behavioral acceptance criteria will define the enforcement of role and scope restrictions (institution, tenant, location, serviced-device-model) per entry point (pages, APIs, exports, jobs, configuration, writes)? None are supplied for this feature. — resolved by GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047: GR-003: "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). GR-004: source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` GR-012: **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an attachment (§11).
- [R97] RS-2. Which specific API operations, if any, must carry the role and scope restrictions beyond those already listed in acceptance:ASTRA-5777:1 (not specified by the owned acceptance)? — resolved by GR-003, GR-004, GR-012, GR-018, GR-033, GR-034, GR-037, GR-038, GR-039, GR-040, GR-041, GR-047: GR-003: "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). GR-004: source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` GR-012: **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an attachment (§11).
- [R98] RS-3. What test evidence and open-item disposition criteria must exist before access-control behavior may be described as complete or production-ready? The story narrative states a release-evidence boundary but supplies no behavioral acceptance defining it. — resolved by GR-001, GR-014, GR-015, GR-016, GR-019, GR-020, GR-021, GR-022, GR-024, GR-030, GR-032, GR-033, GR-034, GR-035, GR-036: GR-001: P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 GR-014: A user with no `user_role` row gets no rows from any of them. GR-015: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location
