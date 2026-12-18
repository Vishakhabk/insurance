## Functional Acceptance Criteria

Non-normative story context (story:AWSQA18122-59): the story describes checking the acting user's Admin role on every Settings write or activation, passing the acting user as the actor of the platform configuration change, and storing before/after values in the audit log. These are not verified requirements without behavioral acceptance.

**Open Questions**
- [R1] acceptance:AWSQA18122-59:1: • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence _(FR-001)_
- [R2] acceptance:AWSQA18122-59:2: • A Settings write or activation requested by a User or Service Provider is refused and changes nothing _(FR-002)_
- [R3] acceptance:AWSQA18122-59:3: • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user _(FR-003)_
- [R4] acceptance:AWSQA18122-59:4: • An audit log entry with the before and after values is written for every accepted Settings change _(FR-004)_
- [R5] acceptance:AWSQA18122-59:5: • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token _(FR-005)_
- [R6] acceptance:AWSQA18122-59:6: • A user with no stored role is refused access to Settings _(FR-006)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R7] feature:11678 — Feature title: "As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable". Recorded as user-story context only (primary story actor: Admin); it does not establish permissions or verified behavior. Source epic: Role-Based Access and Scoping for Analytics and Settings (11621).
- [R8] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R9] Out of scope per the story: content and layout of individual Settings pages.

All six behavioral acceptance obligations are parented to story:AWSQA18122-59 (story ID 11678) and are covered under Functional Acceptance Criteria:
- [R10] acceptance:AWSQA18122-59:1
- [R11] acceptance:AWSQA18122-59:2
- [R12] acceptance:AWSQA18122-59:3
- [R13] acceptance:AWSQA18122-59:4
- [R14] acceptance:AWSQA18122-59:5
- [R15] acceptance:AWSQA18122-59:6

These are configuration, not backlog source evidence.

## Assumptions

- [R16] These are configuration, not backlog evidence, and no application-type-specific behavior is asserted.
- [R17] No behavior is assumed beyond the supplied source; unresolved details are listed as Open Questions in the sections above.

## Notes

- [R18] Blueprint admits no apiOperations and no entities for this feature.

## Golden Repo Statements

- [R19] GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R20] GR-004. at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- [R21] GR-005. Activation approval is the ABS's choice (TDD:922): **none in R1**; an Admin's activation takes effect at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- [R22] GR-007. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so the platform's `CONFIG_CHANGED` audit names the CI user; ci-service also writes an `audit_log` row with the before/after values. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R23] GR-008. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R24] GR-009. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R25] GR-010. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R26] GR-011. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R27] GR-012. **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R28] GR-013. Parameter history is the platform's configuration versions and its `CONFIG_CHANGED` audit records. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R29] GR-014. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) — **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` — The platform versions, validates against published ranges, previews, activates and audits (`CONFIG_CHANGED`) every change, so CI builds none of that _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- [R30] GR-015. Activation needs no approval work item in R1; an Admin's activation takes effect at once (§16 Q35). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R31] GR-016. Settings — Platform Config Service (settings, rule parameters: preview, activate, audited by the platform); `cfg.*` assignments, recipients and schedules through ci-service's admin writes, audited with before/after JSON — — _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R32] GR-017. The settings activation operation in the OpenAPI contract checks the stored ci_role is admin, passes the acting user as actor to the Config Client, and writes audit_log with before/after values. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- [R33] GR-018. **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config Service (`CONFIG_CHANGED`, with actor and diff). `audit_log` records who and why: every admin write records before/after JSON in its own transaction, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- [R34] GR-019. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R35] GR-020. An Admin can access the Admin section, including Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R36] GR-021. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Related to this feature, not this feature's own source:
- [R37] GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R38] GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R39] GR-006. User access administration (PUT /users/{userId}/access) is a separate user-administration operation, versioned and audited, that also reads audit.audit_log; it is not the Settings change this feature owns. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_

Decision checklist:
- [R40] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Data source: settled by GR-007, GR-009, GR-010, GR-011, GR-012, GR-013, GR-014, GR-017, GR-018, GR-019, GR-021.
- [R42] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R43] Role mapping: settled by GR-003, GR-008, GR-011, GR-019, GR-020.
- [R44] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R47] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R48] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R49] `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R51] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (Introduction)
- [R52] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R53] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security > 13.1 Staff personal data)
- [R54] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security > 13.1 Staff personal data)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Golden Repo questions, conflicts and decisions:
- [R56] Question: The source does not address audit logging; the audit record content, storage and retention for Settings changes are undefined in the source.

Decisions needed before coding (not blocking):
- [R57] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R58] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R59] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which Cash Intelligence service endpoints perform Settings writes and activations, and what are their request, response and error behaviors?
- [R60] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R61] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R62] SQ-001. What data must the audit log record beyond before and after values (for example timestamp or target identifiers)?
- [R63] SQ-002. Are there performance, retention or tamper-resistance expectations for the Settings audit log that must be stated as acceptance criteria?
- [R64] SQ-003. OQ-002 — Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? — REQ-CI-ROLE-004, REQ-CI-PROF-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
