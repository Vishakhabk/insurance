# Feature: As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is titled: "As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view".

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 23 verified Golden Repo statement(s) (GR-001 to GR-023).

## Scope

In scope: presentation of the Branches/Sites field on the Profile page as defined by acceptance:AWSQA18122-70:1 through acceptance:AWSQA18122-70:5.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (named by the feature title only): a signed-in user. This does not establish any permission or behavior.

From the Golden Repo:
- GR-007. The Golden Repo service API describes GET /profile (operationId getProfile) as the signed-in user's read-only account details, reading acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-009. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-022. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-023. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Related to this feature, not this feature's own source:
- GR-018. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_
- GR-020. User — email; name; avatar initials; phone; role (Admin / User / Service Provider); assigned branches/sites; enterprise access; serviced device models (Service Provider) — `REQ-CI-ROLE-*`, `REQ-CI-PROF-001` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

## Feature Development Intent

Non-normative user-story context: a signed-in user wants to see which branches and sites they have access to on their Profile page in order to understand the scope of data they can view. No behavioral acceptance supports further detail.

## UI Design & Interaction Contract

- • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access. _(FR-001; Source: acceptance:AWSQA18122-70:1)_
- • Branches/Sites field does not list individual branch chips when the user has enterprise access. _(FR-002; Source: acceptance:AWSQA18122-70:2)_
- • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access. _(FR-003; Source: acceptance:AWSQA18122-70:3)_
- • Each branch chip shows the region the branch belongs to. _(FR-004; Source: acceptance:AWSQA18122-70:4)_
- • User cannot edit the Branches/Sites field from the Profile page. _(FR-005; Source: acceptance:AWSQA18122-70:5)_

From the Golden Repo:
- GR-013. Profile — — — Read-only; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-017. When no matching user is found, an 'No profile information available' empty state is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## API Contract

From the Golden Repo:
- GR-019. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-006. GET /locations returns the locations (regions, branches and sites) in the caller's scope; it is described as serving breadcrumb pickers and labels, and nothing in the chunk ties it to the Profile page. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_

## Business Logic & Rules

Reference guidance (not an owned obligation): see Applicable Engineering Guidance in the Open Questions notes below.

From the Golden Repo:
- GR-003. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-008. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-012. D-B2 — §11 — An assigned region grants its branches and sites — §11 says "assigned branches/sites"; regions are assigned in practice _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` — DDL deviations register)_

Related to this feature, not this feature's own source:
- GR-001. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-016. It shows read-only Email, Phone, Role, and Branches/Sites fields. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Data Model & Validation

From the Golden Repo:
- GR-011. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_
- GR-021. Branch / Site — name; region; geolocation (implied by map marker); vault total; vault minimum; forecast availability; cash share discrepancy; flags — `REQ-CI-AUSE-003`, `REQ-CI-COM-006`, `REQ-CI-BCP-003` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

## Functional Requirements

- [FR1] FR-001. • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access _(Source: acceptance:AWSQA18122-70:1)_
  - GR-014. Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [FR2] FR-002. • Branches/Sites field does not list individual branch chips when the user has enterprise access _(Source: acceptance:AWSQA18122-70:2)_
- [FR3] FR-003. • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access _(Source: acceptance:AWSQA18122-70:3)_
- [FR4] FR-004. • Each branch chip shows the region the branch belongs to _(Source: acceptance:AWSQA18122-70:4)_
- [FR5] FR-005. • User cannot edit the Branches/Sites field from the Profile page _(Source: acceptance:AWSQA18122-70:5)_
  - GR-015. The page is fully read-only, with no edit controls. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-005. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-007, GR-019.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-007, GR-009, GR-010, GR-014, GR-022, GR-023 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` (UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy until the DEC-023 switch))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Branch Cash Positioning)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` (1. The page displays two summary cards: > REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Dashboard widgets (seven, per `REQ-CI-DASH-001`/`-002`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access
**Verify:** • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access.

### Scenario 2: [FR-002] • Branches/Sites field does not list individual branch chips when the user has enterprise access
**Verify:** • Branches/Sites field does not list individual branch chips when the user has enterprise access.

### Scenario 3: [FR-003] • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access
**Verify:** • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access.

### Scenario 4: [FR-004] • Each branch chip shows the region the branch belongs to
**Verify:** • Each branch chip shows the region the branch belongs to.

### Scenario 5: [FR-005] • User cannot edit the Branches/Sites field from the Profile page
**Verify:** • User cannot edit the Branches/Sites field from the Profile page.

```gherkin
Feature: As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view

  Scenario: FR-001 • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access
    Then • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access

  Scenario: FR-002 • Branches/Sites field does not list individual branch chips when the user has enterprise access
    Then • Branches/Sites field does not list individual branch chips when the user has enterprise access

  Scenario: FR-003 • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access
    Then • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access

  Scenario: FR-004 • Each branch chip shows the region the branch belongs to
    Then • Each branch chip shows the region the branch belongs to

  Scenario: FR-005 • User cannot edit the Branches/Sites field from the Profile page
    Then • User cannot edit the Branches/Sites field from the Profile page
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-70:1 | Scenario 1 | Verify that • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access. |
| FR-002 | acceptance:AWSQA18122-70:2 | Scenario 2 | Verify that • Branches/Sites field does not list individual branch chips when the user has enterprise access. |
| FR-003 | acceptance:AWSQA18122-70:3 | Scenario 3 | Verify that • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access. |
| FR-004 | acceptance:AWSQA18122-70:4 | Scenario 4 | Verify that • Each branch chip shows the region the branch belongs to. |
| FR-005 | acceptance:AWSQA18122-70:5 | Scenario 5 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-005. |
| GR-001..GR-023 | 23 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Conflict: Guidance on the existing /profile read and scope views describes access via assigned branches/sites or enterprise access, while the backlog story is the only source for how chips (including region labels) are rendered; no guidance chunk states the chip display format, so display is governed by the backlog story alone. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- OQ-002. [BLOCKING] Question: What is 'enterprise access' on the Profile page, and how does it relate to the Admin role? (source OQ-007) _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001); `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: Open question source OQ-002: how roles and assigned branches/sites are provisioned is not stated. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: Open question source OQ-027: whether a Service Provider may open Profile. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Conflict: Requirement REQ-CI-PROF-001 looks up the profile by signed-in email, while the architecture API looks up GET /profile by the session's KBOP user id, not by email. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details; `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-007, GR-009, GR-010, GR-014, GR-022, GR-023 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: How should the Profile page present a user who has no branch/site restriction or no assigned branches/sites (empty-state behavior)?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What is the expected loading, error and empty-state behavior of the Branches/Sites field when the user has no assigned branches and no enterprise access?
- SQ-002. Confirm whether an assigned region (rather than an individual branch) should render as its own chip or expand to its branches.

Resolved by a verified Golden Repo statement:
- RS-1. Which data defines "branches and sites I have access to" on the Profile page (for example the user's assigned branch/site scope), and how is it retrieved? No API operation or entity is named by the source. — resolved by GR-007, GR-019: GR-007: The Golden Repo service API describes GET /profile (operationId getProfile) as the signed-in user's read-only account details, reading acc.app_user, acc.user_role and acc.user_location_access. GR-019: Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001

## Source References

- feature:11689 — feature: As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view
- story:AWSQA18122-70 — story: As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view
- acceptance:AWSQA18122-70:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-70:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-70:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-70:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-70:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 27 verdict(s) logged; changed: 1 statement(s) moved to related; 1 blocking item(s) made non-blocking; 3 suggestion(s) dropped.
