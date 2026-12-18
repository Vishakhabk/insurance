# Feature: As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

User-story context (non-normative; not a verified behavior): the Admin persona wants to open every analytics page in My institution and the Admin section without branch or site restriction, in order to oversee cash operations across the institution. Source: story:AWSQA18122-57.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 21 verified Golden Repo statement(s) (GR-001 to GR-021).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Admin (named by the structured user story "As an Admin"). This establishes the persona only; permissions are defined solely by the behavioral acceptance obligations (acceptance:AWSQA18122-57:1 through acceptance:AWSQA18122-57:5) listed under Functional Requirements.
- No other actors, secondary actors or delegated actors are source-backed.

From the Golden Repo:
- GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-005. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-006. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Feature Development Intent

Non-normative user-story context: an Admin wants to open every analytics page in "My institution" and the Admin section without branch or site restriction, in order to oversee cash operations across the whole institution.

## UI Design & Interaction Contract

- • Admin sees every analytics page listed in the My institution navigation. _(FR-001; Source: acceptance:AWSQA18122-57:1)_

From the Golden Repo:
- GR-002. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-013. Settings — — — Admin section; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-021. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_

Related to this feature, not this feature's own source:
- GR-012. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

## API Contract

Not specified in the source.

## Business Logic & Rules

Business rules are the behavioral acceptance obligations stated once under Functional Requirements (acceptance:AWSQA18122-57:1 to acceptance:AWSQA18122-57:5). No additional source-backed rules.

From the Golden Repo:
- GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-007. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-009. partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • Admin sees every analytics page listed in the My institution navigation _(Source: acceptance:AWSQA18122-57:1)_
  - GR-014. An Admin can access all analytics pages (My institution navigation). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [FR2] FR-002. • Admin can open the Admin section and Settings _(Source: acceptance:AWSQA18122-57:2)_
  - GR-015. An Admin can access the Admin section, including Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [FR3] FR-003. • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment _(Source: acceptance:AWSQA18122-57:3)_
  - GR-016. An Admin's analytics are not restricted by branch/site. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
  - GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • Admin drill-down from region to branch to device is not limited to a subset of locations _(Source: acceptance:AWSQA18122-57:4)_
  - GR-017. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [FR5] FR-005. • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token _(Source: acceptance:AWSQA18122-57:5)_
  - GR-018. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-020. `t1-admin` — 1 — Admin, the whole tenant — The default for admin behaviour _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-006, GR-007, GR-008, GR-009, GR-010, GR-018, GR-019.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-003, GR-005, GR-006, GR-010, GR-011, GR-014, GR-015, GR-016, GR-018 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Admin sees every analytics page listed in the My institution navigation
**Verify:** • Admin sees every analytics page listed in the My institution navigation.

### Scenario 2: [FR-002] • Admin can open the Admin section and Settings
**Verify:** • Admin can open the Admin section and Settings.

### Scenario 3: [FR-003] • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment
**Verify:** • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment.

### Scenario 4: [FR-004] • Admin drill-down from region to branch to device is not limited to a subset of locations
**Verify:** • Admin drill-down from region to branch to device is not limited to a subset of locations.

### Scenario 5: [FR-005] • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token
**Verify:** • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token.

```gherkin
Feature: As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution

  Scenario: FR-001 • Admin sees every analytics page listed in the My institution navigation
    Then • Admin sees every analytics page listed in the My institution navigation

  Scenario: FR-002 • Admin can open the Admin section and Settings
    Then • Admin can open the Admin section and Settings

  Scenario: FR-003 • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment
    Then • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment

  Scenario: FR-004 • Admin drill-down from region to branch to device is not limited to a subset of locations
    Then • Admin drill-down from region to branch to device is not limited to a subset of locations

  Scenario: FR-005 • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token
    Then • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-57:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-57:2 | Scenario 2 | Verify that • Admin can open the Admin section and Settings. |
| FR-003 | acceptance:AWSQA18122-57:3 | Scenario 3 | Verify that • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment. |
| FR-004 | acceptance:AWSQA18122-57:4 | Scenario 4 | Verify that • Admin drill-down from region to branch to device is not limited to a subset of locations. |
| FR-005 | acceptance:AWSQA18122-57:5 | Scenario 5 | Verify that • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token. |
| GR-001..GR-021 | 21 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Whether the story actor labels analyst, service coordinator and cash operations user are distinct roles or labels for Admin/User is not stated (source OQ-012). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- OQ-002. [BLOCKING] Question: How roles and assigned branches/sites are provisioned, and which host system provides serviced models, is unresolved (source OQ-002). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-003, GR-005, GR-006, GR-010, GR-011, GR-014, GR-015, GR-016, GR-018 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which APIs and entities, if any, does this feature require?
- SQ-002. Confirm which analytics pages and routes constitute the "My institution" navigation, as the story does not enumerate them.
- SQ-003. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-004. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:11676 — feature: As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution
- story:AWSQA18122-57 — story: As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution
- acceptance:AWSQA18122-57:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-57:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-57:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-57:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-57:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 28 verdict(s) logged, 1 ignored (invalid entry); changed: 1 statement(s) moved to related; 5 suggestion(s) dropped.
