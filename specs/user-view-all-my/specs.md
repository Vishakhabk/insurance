# Feature: As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 11677 (user-story context, non-normative): a User wants to view all "My institution" analytics pages scoped to their assigned branches and sites, so that they only see cash data for the locations they are responsible for.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 30 verified Golden Repo statement(s) (GR-001 to GR-030).

## Scope

Scope is defined by the six behavioral acceptance obligations listed under Functional Requirements (acceptance:AWSQA18122-58:1 through acceptance:AWSQA18122-58:6). No other in-scope or out-of-scope boundaries are source-backed.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: User (named by the story title as the persona viewing the analytics pages). This establishes the persona only; no permissions or behaviors are asserted from the story text.

From the Golden Repo:
- GR-006. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

Related to this feature, not this feature's own source:
- GR-021. An Admin's analytics are not restricted by branch/site. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_

## Feature Development Intent

User-story context (non-normative): the intent is for a User to see only cash data for the branches and sites they are responsible for across the "My institution" analytics pages. No behavioral acceptance backs further detail.

## UI Design & Interaction Contract

- • User sees every analytics page listed in the My institution navigation. _(FR-001; Source: acceptance:AWSQA18122-58:1)_
- • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User. _(FR-002; Source: acceptance:AWSQA18122-58:2)_
- • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export. _(FR-003; Source: acceptance:AWSQA18122-58:3)_
- • Admin section and Settings do not appear in the navigation for a User. _(FR-004; Source: acceptance:AWSQA18122-58:4)_

From the Golden Repo:
- GR-003. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_

Related to this feature, not this feature's own source:
- GR-028. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-029. Branch Cash Positioning — Devices not on a scheduled order; overstocked TCRs — No route stated (source OQ-004) _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-030. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-014. PUT /users/{userId}/access sets a user's role and branch/site access; no role row means no access. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- GR-015. GET /locations returns locations in the caller's scope, reading acc.v_user_location_scope and ref.location. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-016. `A user with neither a CI role ('acc.user_role' row) nor the bootstrap user-administration capability ('acc.user_capability') gets 403 'no_ci_role'; a bootstrap user administrator gets a session with 'ciRole' null and 'canAdministerUsers' true.` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-017. Branch Cash Positioning endpoints (GET /branch-positioning/summary, /branch-positioning/branches, /branch-positioning/branches/{locationId}) are available to admin and user roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_

## Business Logic & Rules

Business rules are the acceptance obligations in Functional Requirements; see acceptance:AWSQA18122-58:2, acceptance:AWSQA18122-58:3 and acceptance:AWSQA18122-58:6 for scoping rules.

From the Golden Repo:
- GR-004. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-005. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-007. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. No scope rows means no data. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-027. Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 4. Acceptance)_

Related to this feature, not this feature's own source:
- GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Data Model & Validation

From the Golden Repo:
- GR-012. Page queries join the views `acc.v_user_device_scope`, `acc.v_user_location_scope` and `acc.v_user_rollup_scope`, derived from these tables, on the caller's `user_id` (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- GR-013. acc_app_user ||--o{ acc_user_location_access : "branch scope" _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_

## Functional Requirements

- [FR1] FR-001. • User sees every analytics page listed in the My institution navigation _(Source: acceptance:AWSQA18122-58:1)_
  - GR-018. A User can access all analytics pages (My institution navigation). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [FR2] FR-002. • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User _(Source: acceptance:AWSQA18122-58:2)_
  - GR-019. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
  - GR-022. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-026. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [FR3] FR-003. • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export _(Source: acceptance:AWSQA18122-58:3)_
  - GR-023. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • Admin section and Settings do not appear in the navigation for a User _(Source: acceptance:AWSQA18122-58:4)_
  - GR-025. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_
- [FR5] FR-005. • A User who opens an Admin or Settings address directly is denied access and sees no administrative content _(Source: acceptance:AWSQA18122-58:5)_
  - GR-020. A User cannot access the Admin section or Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
  - GR-024. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR6] FR-006. • A User with no assigned branches or sites sees no device or cash data _(Source: acceptance:AWSQA18122-58:6)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-001. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-004, GR-007, GR-008, GR-011, GR-012, GR-013, GR-022, GR-023, GR-024.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-006, GR-010, GR-011, GR-018, GR-019, GR-020, GR-024, GR-026.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` (Requirements — Profile > REQ-CI-PROF-001 — Profile - View Own Account Details)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

## Acceptance Scenarios

### Scenario 1: [FR-001] • User sees every analytics page listed in the My institution navigation
**Verify:** • User sees every analytics page listed in the My institution navigation.

### Scenario 2: [FR-002] • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User
**Verify:** • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User.

### Scenario 3: [FR-003] • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export
**Verify:** • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export.

### Scenario 4: [FR-004] • Admin section and Settings do not appear in the navigation for a User
**Verify:** • Admin section and Settings do not appear in the navigation for a User.

### Scenario 5: [FR-005] • A User who opens an Admin or Settings address directly is denied access and sees no administrative content
**Verify:** • A User who opens an Admin or Settings address directly is denied access and sees no administrative content.

### Scenario 6: [FR-006] • A User with no assigned branches or sites sees no device or cash data
**Verify:** • A User with no assigned branches or sites sees no device or cash data.

```gherkin
Feature: As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for

  Scenario: FR-001 • User sees every analytics page listed in the My institution navigation
    Then • User sees every analytics page listed in the My institution navigation

  Scenario: FR-002 • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User
    Then • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User

  Scenario: FR-003 • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export
    Then • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export

  Scenario: FR-004 • Admin section and Settings do not appear in the navigation for a User
    Then • Admin section and Settings do not appear in the navigation for a User

  Scenario: FR-005 • A User who opens an Admin or Settings address directly is denied access and sees no administrative content
    Then • A User who opens an Admin or Settings address directly is denied access and sees no administrative content

  Scenario: FR-006 • A User with no assigned branches or sites sees no device or cash data
    Then • A User with no assigned branches or sites sees no device or cash data
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-58:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-58:2 | Scenario 2 | Verify that • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User. |
| FR-003 | acceptance:AWSQA18122-58:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-58:4 | Scenario 4 | Verify that • Admin section and Settings do not appear in the navigation for a User. |
| FR-005 | acceptance:AWSQA18122-58:5 | Scenario 5 | Verify that • A User who opens an Admin or Settings address directly is denied access and sees no administrative content. |
| FR-006 | acceptance:AWSQA18122-58:6 | Scenario 6 | Verify that • A User with no assigned branches or sites sees no device or cash data. |
| GR-001..GR-030 | 30 Golden Repo statements (14 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: What is enterprise access, and how does it relate to a User's branch/site scope? _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_
- OQ-002. [BLOCKING] Question: Routes for Settings and Profile are not stated (source OQ-004). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How is a User's assignment to branches and sites defined and maintained, and what should a User with no assigned branches or sites see?
- SQ-002. What exactly is displayed to a User with no assigned branches or sites (story narrative only)?
- SQ-003. Should an assigned region grant its branches and sites to a User (guidance notes this in the DDL deviations register)?
- SQ-004. Does enterprise access (all branches / sites) apply to Users in this feature, given the guidance on scope views?
- SQ-005. How is "enterprise access" defined relative to a User's assigned branches/sites (OQ-007)?

## Source References

- feature:11677 — feature: As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for
- story:AWSQA18122-58 — story: As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for
- acceptance:AWSQA18122-58:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-58:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-58:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-58:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-58:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-58:6 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 32 verdict(s) logged; changed: 3 statement(s) moved to related; 4 suggestion(s) dropped.
