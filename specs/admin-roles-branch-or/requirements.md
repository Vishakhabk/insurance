## Functional Acceptance Criteria

Non-normative story context (goal only, not a verified behavior): the Admin wants roles and branch or site access held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims.

**Open Questions**
- [R1] acceptance:AWSQA18122-60:1: • A user with neither a stored role nor the administration capability is refused with a no-role error _(FR-001)_
- [R2] acceptance:AWSQA18122-60:2: • A user with no stored role has no access to any analytics page _(FR-002)_
- [R3] acceptance:AWSQA18122-60:3: • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only _(FR-003)_
- [R4] acceptance:AWSQA18122-60:4: • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role _(FR-004)_
- [R5] acceptance:AWSQA18122-60:5: • A bootstrap user administrator cannot change enterprise access or service providers _(FR-005)_
- [R6] acceptance:AWSQA18122-60:6: • The session for a bootstrap user administrator reports no role and shows that user administration is allowed _(FR-006)_
- [R7] acceptance:AWSQA18122-60:7: • A revoked administration capability is not granted again at the next sign-in _(FR-007)_
- [R8] acceptance:AWSQA18122-60:8: • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log _(FR-008)_
- [R9] acceptance:AWSQA18122-60:9: • The role claim of the sign-in token is never used to decide access _(FR-009)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R10] feature:11679 — Feature title: "As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims".
- [R11] Parent epic context (non-normative): "Role-Based Access and Scoping for Analytics and Settings" (AWSQA18122-2).

All nine behavioral acceptance obligations trace to parent story AWSQA18122-60 (story ID 11679): acceptance:AWSQA18122-60:1 through acceptance:AWSQA18122-60:9. Each is covered once under Functional Acceptance Criteria.

## Assumptions

Not specified in the source.

## Notes

- [R12] The primary persona named in the feature title is Admin; this establishes the story actor only and does not establish permissions or behaviors.
- [R13] Golden Repo guidance was provided as reference material only; none of it is stated here as an obligation, and no guidance items are returned.
- [R14] Open Questions are recorded in the sections above.

## Golden Repo Statements

- [R15] GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R16] GR-004. source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo proposed, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- [R17] GR-005. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R18] GR-006. Rules, rule assignments, recipients, schedules, CI roles, service records, devices and locations are **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- [R19] GR-007. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R20] GR-008. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R21] GR-009. `acc.role_mapping` holds only the **bootstrap rule** — a KBOP `FIUser_UserAdmin` may administer CI users (roles and location access) of their own FI, matched exactly on the role name with `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI` (never a prefix, never the `role` claim) — and is the hook for a future KBOP product-role _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R22] GR-010. The bootstrap rule grants exactly that and no more: a **user-administration capability** (`acc.user_role.ci_role` stays NULL, and the session reports `canAdministerUsers`), not the `admin` role, so a KBOP user administrator sees no cash data unless a CI admin also gives them a role. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R23] GR-011. The capability is stored as a row of `acc.user_capability (tenant_id, user_id, capability = 'administer_users', granted_by NULL, granted_at)`, separate from `acc.user_role`, so a bootstrap user has no `user_role` row. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R24] GR-012. The capability is versioned like a role: a revoked capability is not granted again at the next sign-in. It covers roles and location access, not enterprise access or service providers, which stay with the `admin` role. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R25] GR-013. The session reports `ciRole` null and `canAdministerUsers` true; 403 `no_ci_role` is for a user with neither a role nor the capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R26] GR-014. **The last admin.** A tenant always keeps at least one user who can administer CI users: removing or changing the role of the last `admin`, when no bootstrap user administrator remains either, is refused (409 `last_admin`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R27] GR-015. acc.user_role (tenant_id, user_id, ci_role VARCHAR(16), -- admin | user | service_provider granted_by INT NULL, granted_at DATETIME(3), PRIMARY KEY (tenant_id, user_id), valid_from, valid_to) -- versioned (history table) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R28] GR-016. acc.user_location_access (tenant_id, user_id, location_id, source VARCHAR(16), -- ci_admin (R1) | kbop_claim (future) granted_by INT NULL, granted_at, PRIMARY KEY (tenant_id, user_id, location_id)) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R29] GR-017. kbop_roles JSON NULL, -- snapshot at last login; audit only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R30] GR-018. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R31] GR-019. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R32] GR-020. PUT /users/{userId}/access (setUserAccess) writes acc.user_role and acc.user_location_access; open to roles admin and bootstrap_user_admin. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- [R33] GR-022. Architecture API lists user-administration operations GET /users and PUT /users/{userId}/access, callable by admin and also the bootstrap user admin. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R34] GR-024. A User cannot access the Admin section or Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R35] GR-025. acc.user_role.* — U — CI admin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R36] GR-026. acc.user_location_access, service_provider_model — U — CI admin (CI is the master in R1) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R37] GR-027. acc.user_capability.* — U — Bootstrap rule (`role_mapping`, KBOP `FIUser_UserAdmin`); versioned, so a revoked capability is not granted again _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R38] GR-028. acc.role_mapping.* — C / U — Bootstrap rule; future product-role mappings _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R39] GR-029. acc.app_user.host_subject, auth0_sub, user_type, kbop_entity_type, kbop_entity_id, kbop_roles, email — S — KBOP token claims (`user_id`, `sub`, `user_type`, `entity_type`, `entity_id`, `roles`, `email`); `user_id` is a KBOP UUID, `entity_id` a Salesforce Account ID (FI) or a partner UUID _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R40] GR-030. acc.v_user_device_scope, v_user_location_scope, v_user_rollup_scope — D — Views over `user_role`, `user_location_access`, `service_provider_model`, `ref.device`, `ref.location` (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- [R41] GR-031. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R42] GR-032. acc_app_user ||--o| acc_user_role : "CI role" _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- [R43] GR-033. `acc` — User cache, CI roles, bootstrap role rule, location access, service providers, scope views — §11 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_

Related to this feature, not this feature's own source:
- [R44] GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R45] GR-003. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R46] GR-021. GET /session returns a session with ciRole null and canAdministerUsers true for a bootstrap user administrator, and 403 no_ci_role for a user with neither role nor capability. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R47] GR-023. Roles and access control requirements register REQ-CI-ROLE draws from the Confluence page section Roles & Access Control. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Introduction)_

Decision checklist:
- [R48] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Data source: settled by GR-005, GR-007, GR-008, GR-009, GR-010, GR-011, GR-013, GR-014, GR-015, GR-016, GR-017, GR-018, GR-019, GR-020, GR-022, GR-025, GR-026, GR-027, GR-028, GR-029, GR-030, GR-031, GR-032.
- [R50] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Role mapping: **Decision needed** (GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033 state part of it, but a BLOCKING question in this category is open).
- [R52] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R55] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- [R57] `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R58] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R59] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R60] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (Introduction)
- [R61] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R62] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R63] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))

Golden Repo questions, conflicts and decisions:
- [R64] Question: How roles and assigned branches/sites are provisioned and which host system provides serviced device models is still open.
- [R65] [BLOCKING] Question: What is 'enterprise access' on the Profile page and how does it relate to the Admin role? The bootstrap user administrator acceptance says such a user cannot change enterprise access, so the term is relied on but not defined in the guidance.
- [R66] Question: Does Cash Intelligence own user-administration screens in R1, or does the host system (source OQ-002)?
- [R67] Conflict: source OQ-023 states no requirement row asks for user-administration operations and that the architecture's GET /users and PUT /users/{userId}/access have no matching requirement, while the architecture assigns those operations to ROLE-001, -002, -004. This backlog's acceptance requires roles and branch or site access to be managed in Cash Intelligence, so the backlog wins.

Decisions needed before coding (not blocking):
- [R68] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R69] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R70] Decision needed: Role mapping (GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033 state part of it, but a BLOCKING question in this category is open).
- [R71] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R72] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R73] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Open questions resolved by a verified Golden Repo statement:
- [R74] RS-1. Which entities and data rules govern role and branch/site access assignments? — resolved by GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033: GR-004: source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` GR-009: `acc.role_mapping` holds only the **bootstrap rule** — a KBOP `FIUser_UserAdmin` may administer CI users (roles and location access) of their own FI, matched exactly on the role name with `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI` (never a prefix, never the `role` claim) — and is the hook for a future KBOP product-role GR-012: The capability is versioned like a role: a revoked capability is not granted again at the next sign-in. It covers roles and location access, not enterprise access or service providers, which stay with the `admin` role.
