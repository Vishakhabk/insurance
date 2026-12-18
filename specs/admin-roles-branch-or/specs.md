# Feature: As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative context from the user story (story:AWSQA18122-60): As an Admin, the goal is for roles and branch or site access to be held and managed in Cash Intelligence so access is controlled consistently regardless of the sign-in provider's role claims.

This specification carries 9 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-009) and 33 verified Golden Repo statement(s) (GR-001 to GR-033).

## Scope

In scope are the nine behavioral acceptance obligations listed under Functional Requirements (acceptance:AWSQA18122-60:1 through acceptance:AWSQA18122-60:9).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (user-story persona only): Admin. This establishes no permissions beyond the cited obligations.
- Actors named in the behavioral obligations: a user with no stored role; an institution user administrator; a bootstrap user administrator. Their behaviors are stated once in Functional Requirements (acceptance:AWSQA18122-60:1 through acceptance:AWSQA18122-60:7).
No role or permission matrix beyond those obligations is source-backed.

From the Golden Repo:
- GR-004. source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo proposed, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- GR-009. `acc.role_mapping` holds only the **bootstrap rule** — a KBOP `FIUser_UserAdmin` may administer CI users (roles and location access) of their own FI, matched exactly on the role name with `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI` (never a prefix, never the `role` claim) — and is the hook for a future KBOP product-role _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-012. The capability is versioned like a role: a revoked capability is not granted again at the next sign-in. It covers roles and location access, not enterprise access or service providers, which stay with the `admin` role. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-019. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-020. PUT /users/{userId}/access (setUserAccess) writes acc.user_role and acc.user_location_access; open to roles admin and bootstrap_user_admin. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- GR-022. Architecture API lists user-administration operations GET /users and PUT /users/{userId}/access, callable by admin and also the bootstrap user admin. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-024. A User cannot access the Admin section or Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-033. `acc` — User cache, CI roles, bootstrap role rule, location access, service providers, scope views — §11 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_

## Feature Development Intent

User-story context (non-normative): As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims.

## UI Design & Interaction Contract

- • A user with no stored role has no access to any analytics page. _(FR-002; Source: acceptance:AWSQA18122-60:2)_
- • The session for a bootstrap user administrator reports no role and shows that user administration is allowed. _(FR-006; Source: acceptance:AWSQA18122-60:6)_

## API Contract

From the Golden Repo:
- GR-013. The session reports `ciRole` null and `canAdministerUsers` true; 403 `no_ci_role` is for a user with neither a role nor the capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_

Related to this feature, not this feature's own source:
- GR-021. GET /session returns a session with ciRole null and canAdministerUsers true for a bootstrap user administrator, and 403 no_ci_role for a user with neither role nor capability. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_

## Business Logic & Rules

The access rules for this feature are stated once, as source-backed obligations, under Functional Requirements (acceptance:AWSQA18122-60:1 through acceptance:AWSQA18122-60:9). No additional business rules are source-backed.

From the Golden Repo:
- GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-005. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-007. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-008. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-010. The bootstrap rule grants exactly that and no more: a **user-administration capability** (`acc.user_role.ci_role` stays NULL, and the session reports `canAdministerUsers`), not the `admin` role, so a KBOP user administrator sees no cash data unless a CI admin also gives them a role. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-014. **The last admin.** A tenant always keeps at least one user who can administer CI users: removing or changing the role of the last `admin`, when no bootstrap user administrator remains either, is refused (409 `last_admin`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-018. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-031. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

Related to this feature, not this feature's own source:
- GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-003. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-023. Roles and access control requirements register REQ-CI-ROLE draws from the Confluence page section Roles & Access Control. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Introduction)_

## Data Model & Validation

From the Golden Repo:
- GR-006. Rules, rule assignments, recipients, schedules, CI roles, service records, devices and locations are **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-011. The capability is stored as a row of `acc.user_capability (tenant_id, user_id, capability = 'administer_users', granted_by NULL, granted_at)`, separate from `acc.user_role`, so a bootstrap user has no `user_role` row. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-015. acc.user_role (tenant_id, user_id, ci_role VARCHAR(16), -- admin | user | service_provider granted_by INT NULL, granted_at DATETIME(3), PRIMARY KEY (tenant_id, user_id), valid_from, valid_to) -- versioned (history table) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-016. acc.user_location_access (tenant_id, user_id, location_id, source VARCHAR(16), -- ci_admin (R1) | kbop_claim (future) granted_by INT NULL, granted_at, PRIMARY KEY (tenant_id, user_id, location_id)) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-017. kbop_roles JSON NULL, -- snapshot at last login; audit only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-025. acc.user_role.* — U — CI admin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-026. acc.user_location_access, service_provider_model — U — CI admin (CI is the master in R1) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-027. acc.user_capability.* — U — Bootstrap rule (`role_mapping`, KBOP `FIUser_UserAdmin`); versioned, so a revoked capability is not granted again _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-028. acc.role_mapping.* — C / U — Bootstrap rule; future product-role mappings _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-029. acc.app_user.host_subject, auth0_sub, user_type, kbop_entity_type, kbop_entity_id, kbop_roles, email — S — KBOP token claims (`user_id`, `sub`, `user_type`, `entity_type`, `entity_id`, `roles`, `email`); `user_id` is a KBOP UUID, `entity_id` a Salesforce Account ID (FI) or a partner UUID _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-030. acc.v_user_device_scope, v_user_location_scope, v_user_rollup_scope — D — Views over `user_role`, `user_location_access`, `service_provider_model`, `ref.device`, `ref.location` (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_
- GR-032. acc_app_user ||--o| acc_user_role : "CI role" _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_

## Functional Requirements

- [FR1] FR-001. • A user with neither a stored role nor the administration capability is refused with a no-role error _(Source: acceptance:AWSQA18122-60:1)_
- [FR2] FR-002. • A user with no stored role has no access to any analytics page _(Source: acceptance:AWSQA18122-60:2)_
- [FR3] FR-003. • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only _(Source: acceptance:AWSQA18122-60:3)_
- [FR4] FR-004. • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role _(Source: acceptance:AWSQA18122-60:4)_
- [FR5] FR-005. • A bootstrap user administrator cannot change enterprise access or service providers _(Source: acceptance:AWSQA18122-60:5)_
- [FR6] FR-006. • The session for a bootstrap user administrator reports no role and shows that user administration is allowed _(Source: acceptance:AWSQA18122-60:6)_
- [FR7] FR-007. • A revoked administration capability is not granted again at the next sign-in _(Source: acceptance:AWSQA18122-60:7)_
- [FR8] FR-008. • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log _(Source: acceptance:AWSQA18122-60:8)_
- [FR9] FR-009. • The role claim of the sign-in token is never used to decide access _(Source: acceptance:AWSQA18122-60:9)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-005, GR-007, GR-008, GR-009, GR-010, GR-011, GR-013, GR-014, GR-015, GR-016, GR-017, GR-018, GR-019, GR-020, GR-022, GR-025, GR-026, GR-027, GR-028, GR-029, GR-030, GR-031, GR-032.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))

## Acceptance Scenarios

### Scenario 1: [FR-001] • A user with neither a stored role nor the administration capability is refused with a no-role error
**Verify:** • A user with neither a stored role nor the administration capability is refused with a no-role error.

### Scenario 2: [FR-002] • A user with no stored role has no access to any analytics page
**Verify:** • A user with no stored role has no access to any analytics page.

### Scenario 3: [FR-003] • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only
**Verify:** • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only.

### Scenario 4: [FR-004] • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role
**Verify:** • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role.

### Scenario 5: [FR-005] • A bootstrap user administrator cannot change enterprise access or service providers
**Verify:** • A bootstrap user administrator cannot change enterprise access or service providers.

### Scenario 6: [FR-006] • The session for a bootstrap user administrator reports no role and shows that user administration is allowed
**Verify:** • The session for a bootstrap user administrator reports no role and shows that user administration is allowed.

### Scenario 7: [FR-007] • A revoked administration capability is not granted again at the next sign-in
**Verify:** • A revoked administration capability is not granted again at the next sign-in.

### Scenario 8: [FR-008] • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log
**Verify:** • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log.

### Scenario 9: [FR-009] • The role claim of the sign-in token is never used to decide access
**Verify:** • The role claim of the sign-in token is never used to decide access.

```gherkin
Feature: As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims

  Scenario: FR-001 • A user with neither a stored role nor the administration capability is refused with a no-role error
    Then • A user with neither a stored role nor the administration capability is refused with a no-role error

  Scenario: FR-002 • A user with no stored role has no access to any analytics page
    Then • A user with no stored role has no access to any analytics page

  Scenario: FR-003 • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only
    Then • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only

  Scenario: FR-004 • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role
    Then • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role

  Scenario: FR-005 • A bootstrap user administrator cannot change enterprise access or service providers
    Then • A bootstrap user administrator cannot change enterprise access or service providers

  Scenario: FR-006 • The session for a bootstrap user administrator reports no role and shows that user administration is allowed
    Then • The session for a bootstrap user administrator reports no role and shows that user administration is allowed

  Scenario: FR-007 • A revoked administration capability is not granted again at the next sign-in
    Then • A revoked administration capability is not granted again at the next sign-in

  Scenario: FR-008 • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log
    Then • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log

  Scenario: FR-009 • The role claim of the sign-in token is never used to decide access
    Then • The role claim of the sign-in token is never used to decide access
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-60:1 | Scenario 1 | Verify that • A user with neither a stored role nor the administration capability is refused with a no-role error. |
| FR-002 | acceptance:AWSQA18122-60:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-60:3 | Scenario 3 | Verify that • An institution user administrator matched exactly on role name, user type and entity type can set roles and branch or site access for users of their own institution only. |
| FR-004 | acceptance:AWSQA18122-60:4 | Scenario 4 | Verify that • A bootstrap user administrator sees no cash data unless an Admin also assigns that user a role. |
| FR-005 | acceptance:AWSQA18122-60:5 | Scenario 5 | Verify that • A bootstrap user administrator cannot change enterprise access or service providers. |
| FR-006 | acceptance:AWSQA18122-60:6 | Scenario 6 | Verify that • The session for a bootstrap user administrator reports no role and shows that user administration is allowed. |
| FR-007 | acceptance:AWSQA18122-60:7 | Scenario 7 | Verify that • A revoked administration capability is not granted again at the next sign-in. |
| FR-008 | acceptance:AWSQA18122-60:8 | Scenario 8 | Verify that • Changes to roles, branch or site access and the administration capability are versioned and recorded in the audit log. |
| FR-009 | acceptance:AWSQA18122-60:9 | Scenario 9 | Verify that • The role claim of the sign-in token is never used to decide access. |
| GR-001..GR-033 | 33 Golden Repo statements (11 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Question: How roles and assigned branches/sites are provisioned and which host system provides serviced device models is still open. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-002. [BLOCKING] Question: What is 'enterprise access' on the Profile page and how does it relate to the Admin role? The bootstrap user administrator acceptance says such a user cannot change enterprise access, so the term is relied on but not defined in the guidance. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_
- OQ-003. Question: Does Cash Intelligence own user-administration screens in R1, or does the host system (source OQ-002)? _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. Conflict: source OQ-023 states no requirement row asks for user-administration operations and that the architecture's GET /users and PUT /users/{userId}/access have no matching requirement, while the architecture assigns those operations to ROLE-001, -002, -004. This backlog's acceptance requires roles and branch or site access to be managed in Cash Intelligence, so the backlog wins. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How are service providers and their serviced device models sourced and modelled (Q2)? What is the timeline for sign-in provider claims (Q1)?
- SQ-002. Confirm how revocation of the administration capability is performed and observed (the story states it is versioned and not re-granted at next sign-in, but gives no acceptance detail).

Resolved by a verified Golden Repo statement:
- RS-1. What is the expected behavior when a user has no role or no branch/site assignments? — resolved by GR-004, GR-009, GR-012, GR-019, GR-020, GR-022, GR-024, GR-033: GR-004: source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` GR-009: `acc.role_mapping` holds only the **bootstrap rule** — a KBOP `FIUser_UserAdmin` may administer CI users (roles and location access) of their own FI, matched exactly on the role name with `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI` (never a prefix, never the `role` claim) — and is the hook for a future KBOP product-role GR-012: The capability is versioned like a role: a revoked capability is not granted again at the next sign-in. It covers roles and location access, not enterprise access or service providers, which stay with the `admin` role.

## Source References

- feature:11679 — feature: As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims
- story:AWSQA18122-60 — story: As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims
- acceptance:AWSQA18122-60:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:7 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:8 — normative backlog acceptance obligation
- acceptance:AWSQA18122-60:9 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 3.
- Guidance check: 35 verdict(s) logged; changed: 3 blocking item(s) made non-blocking; 1 suggestion(s) dropped.
