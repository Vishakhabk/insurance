# Feature: As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature title (non-normative context): "As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable".

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 21 verified Golden Repo statement(s) (GR-001 to GR-021).

## Scope

In scope: the behavioral acceptance obligations acceptance:AWSQA18122-59:1 through acceptance:AWSQA18122-59:6, stated under Functional Requirements. No other scope boundaries are source-backed.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor: Admin (from the user story "As an Admin"). Permission obligations are stated under Functional Requirements (acceptance:AWSQA18122-59:1, acceptance:AWSQA18122-59:2, acceptance:AWSQA18122-59:6).

From the Golden Repo:
- GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Feature Development Intent

User-story context (non-normative): "As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable."

## UI Design & Interaction Contract

Not specified in the source.

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-006. User access administration (PUT /users/{userId}/access) is a separate user-administration operation, versioned and audited, that also reads audit.audit_log; it is not the Settings change this feature owns. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_

## Business Logic & Rules

Business rules are the obligations in Functional Requirements; none are restated here (acceptance:AWSQA18122-59:1 through acceptance:AWSQA18122-59:6).

From the Golden Repo:
- GR-004. at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- GR-005. Activation approval is the ABS's choice (TDD:922): **none in R1**; an Admin's activation takes effect at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- GR-007. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so the platform's `CONFIG_CHANGED` audit names the CI user; ci-service also writes an `audit_log` row with the before/after values. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-010. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-012. **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-013. Parameter history is the platform's configuration versions and its `CONFIG_CHANGED` audit records. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-015. Activation needs no approval work item in R1; an Admin's activation takes effect at once (§16 Q35). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_

## Data Model & Validation

From the Golden Repo:
- GR-014. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) — **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` — The platform versions, validates against published ranges, previews, activates and audits (`CONFIG_CHANGED`) every change, so CI builds none of that _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-016. Settings — Platform Config Service (settings, rule parameters: preview, activate, audited by the platform); `cfg.*` assignments, recipients and schedules through ci-service's admin writes, audited with before/after JSON — — _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence _(Source: acceptance:AWSQA18122-59:1)_
  - GR-020. An Admin can access the Admin section, including Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [FR2] FR-002. • A Settings write or activation requested by a User or Service Provider is refused and changes nothing _(Source: acceptance:AWSQA18122-59:2)_
  - GR-019. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user _(Source: acceptance:AWSQA18122-59:3)_
  - GR-017. The settings activation operation in the OpenAPI contract checks the stored ci_role is admin, passes the acting user as actor to the Config Client, and writes audit_log with before/after values. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- [FR4] FR-004. • An audit log entry with the before and after values is written for every accepted Settings change _(Source: acceptance:AWSQA18122-59:4)_
  - GR-018. **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config Service (`CONFIG_CHANGED`, with actor and diff). `audit_log` records who and why: every admin write records before/after JSON in its own transaction, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- [FR5] FR-005. • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token _(Source: acceptance:AWSQA18122-59:5)_
- [FR6] FR-006. • A user with no stored role is refused access to Settings _(Source: acceptance:AWSQA18122-59:6)_
  - GR-021. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-002. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-007, GR-009, GR-010, GR-011, GR-012, GR-013, GR-014, GR-017, GR-018, GR-019, GR-021.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-003, GR-008, GR-011, GR-019, GR-020.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security > 13.1 Staff personal data)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security > 13.1 Staff personal data)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence
**Verify:** • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence.

### Scenario 2: [FR-002] • A Settings write or activation requested by a User or Service Provider is refused and changes nothing
**Verify:** • A Settings write or activation requested by a User or Service Provider is refused and changes nothing.

### Scenario 3: [FR-003] • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user
**Verify:** • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user.

### Scenario 4: [FR-004] • An audit log entry with the before and after values is written for every accepted Settings change
**Verify:** • An audit log entry with the before and after values is written for every accepted Settings change.

### Scenario 5: [FR-005] • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token
**Verify:** • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token.

### Scenario 6: [FR-006] • A user with no stored role is refused access to Settings
**Verify:** • A user with no stored role is refused access to Settings.

```gherkin
Feature: As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable

  Scenario: FR-001 • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence
    Then • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence

  Scenario: FR-002 • A Settings write or activation requested by a User or Service Provider is refused and changes nothing
    Then • A Settings write or activation requested by a User or Service Provider is refused and changes nothing

  Scenario: FR-003 • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user
    Then • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user

  Scenario: FR-004 • An audit log entry with the before and after values is written for every accepted Settings change
    Then • An audit log entry with the before and after values is written for every accepted Settings change

  Scenario: FR-005 • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token
    Then • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token

  Scenario: FR-006 • A user with no stored role is refused access to Settings
    Then • A user with no stored role is refused access to Settings
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-59:1 | Scenario 1 | Verify that • A Settings write or activation is accepted only when the acting user holds the Admin role in Cash Intelligence. |
| FR-002 | acceptance:AWSQA18122-59:2 | Scenario 2 | Verify that • A Settings write or activation requested by a User or Service Provider is refused and changes nothing. |
| FR-003 | acceptance:AWSQA18122-59:3 | Scenario 3 | Verify that • The acting user is passed as the actor of the platform configuration change so the platform audit record names that user. |
| FR-004 | acceptance:AWSQA18122-59:4 | Scenario 4 | Verify all required detail, before/after, and grouping outcomes stated by FR-004. |
| FR-005 | acceptance:AWSQA18122-59:5 | Scenario 5 | Verify that • Authorisation uses the role stored in Cash Intelligence and ignores the role claim carried in the sign-in token. |
| FR-006 | acceptance:AWSQA18122-59:6 | Scenario 6 | Verify that • A user with no stored role is refused access to Settings. |
| GR-001..GR-021 | 21 Golden Repo statements (11 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Question: The source does not address audit logging; the audit record content, storage and retention for Settings changes are undefined in the source. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which Settings endpoints (METHOD /path) implement these obligations?
- SQ-002. OQ-002 — Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? — REQ-CI-ROLE-004, REQ-CI-PROF-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:11678 — feature: As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable
- story:AWSQA18122-59 — story: As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable
- acceptance:AWSQA18122-59:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-59:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-59:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-59:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-59:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-59:6 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 4.
- Guidance check: 26 verdict(s) logged; changed: 1 blocking item(s) made non-blocking; 5 suggestion(s) dropped.
