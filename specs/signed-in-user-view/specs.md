# Feature: As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

User-story context (non-normative): a signed-in user wants to view Email, Phone and Role as read-only fields on the Profile page to check account details without changing them.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 21 verified Golden Repo statement(s) (GR-001 to GR-021).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor: a signed-in user (per the user-story statement). No permissions, role matrix or secondary actors are established by behavioral acceptance; no source-backed items beyond this.

From the Golden Repo:
- GR-006. Cash order (scheduled / unscheduled); service record (maintenance type, service date, technician name, notes, uploaded file); maintenance alert (initial and recurring reminder); error occurrence (message, date/time, downtime, severity, code); branch vault (total, minimum); user (email, name, phone, role, assigned branches/sites, serviced device models for Service Providers). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Operational records named)_

Related to this feature, not this feature's own source:
- GR-017. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_

## Feature Development Intent

User-story context (non-normative): allow a signed-in user to check their own account details (Email, Phone, Role) on the Profile page without being able to change them.

## UI Design & Interaction Contract

Requirement-grade UI behavior is stated once under Functional Requirements (acceptance:AWSQA18122-69:1 through acceptance:AWSQA18122-69:5). No further source-backed items.
- • Profile page displays the signed-in user's Email in a read-only field. _(FR-001; Source: acceptance:AWSQA18122-69:1)_
- • Profile page displays the signed-in user's Phone in a read-only field. _(FR-002; Source: acceptance:AWSQA18122-69:2)_
- • Profile page displays the signed-in user's Role in a read-only field. _(FR-003; Source: acceptance:AWSQA18122-69:3)_
- • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page. _(FR-004; Source: acceptance:AWSQA18122-69:4)_
- • Phone field is shown empty without an error when the user record holds no phone number. _(FR-005; Source: acceptance:AWSQA18122-69:5)_

From the Golden Repo:
- GR-005. Profile — — — Read-only; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-008. `Read-only` and `Disabled` are not interchangeable. Read-only keeps the value selectable and copyable; Disabled removes interaction entirely. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- GR-013. When no matching user is found, an 'No profile information available' empty state is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-020. Bind the semantic layer, never a primitive. Never invent a token or a component; stop and ask. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-021. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- GR-019. Form label — `Account number` — `Account Number` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Sentence case in practice)_

## API Contract

From the Golden Repo:
- GR-014. The ci-service API exposes a read-only getProfile operation (GET /profile) returning the signed-in user's own account details, readable by the admin and user roles. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-009. CI micro-frontend — KBOP shell — Pages — Through ci-service only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-012. The page looks up the current user by their signed-in email (case-insensitive). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Data Model & Validation

From the Golden Repo:
- GR-007. **Character set** — `utf8mb4` with `utf8mb4_0900_ai_ci` (case-insensitive email lookup works natively) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-016. The profile operation reads acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-018. Personal data note: user name, email and phone, and technician name, are personal-data fields. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

## Functional Requirements

- [FR1] FR-001. • Profile page displays the signed-in user's Email in a read-only field _(Source: acceptance:AWSQA18122-69:1)_
  - GR-010. It shows read-only Email, Phone, Role, and Branches/Sites fields. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [FR2] FR-002. • Profile page displays the signed-in user's Phone in a read-only field _(Source: acceptance:AWSQA18122-69:2)_
- [FR3] FR-003. • Profile page displays the signed-in user's Role in a read-only field _(Source: acceptance:AWSQA18122-69:3)_
- [FR4] FR-004. • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page _(Source: acceptance:AWSQA18122-69:4)_
  - GR-011. The page is fully read-only, with no edit controls. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [FR5] FR-005. • Phone field is shown empty without an error when the user record holds no phone number _(Source: acceptance:AWSQA18122-69:5)_
  - GR-015. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11). 'phone' is a CI-owned optional field (§16 Q25).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-002. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-003. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-004. KBOP tokens carry `user_id`, `user_type`, `entity_id`, `entity_type`, `roles`, `role`, `connection` and `connection_strategy` on both tokens, and `email` and `full_name` on the access token only (namespace `https://kinective.app/`). They carry no phone, branch, serviced-model or product-role claims. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-007, GR-014, GR-016.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Profile page displays the signed-in user's Email in a read-only field
**Verify:** • Profile page displays the signed-in user's Email in a read-only field.

### Scenario 2: [FR-002] • Profile page displays the signed-in user's Phone in a read-only field
**Verify:** • Profile page displays the signed-in user's Phone in a read-only field.

### Scenario 3: [FR-003] • Profile page displays the signed-in user's Role in a read-only field
**Verify:** • Profile page displays the signed-in user's Role in a read-only field.

### Scenario 4: [FR-004] • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page
**Verify:** • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page.

### Scenario 5: [FR-005] • Phone field is shown empty without an error when the user record holds no phone number
**Verify:** • Phone field is shown empty without an error when the user record holds no phone number.

```gherkin
Feature: As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them

  Scenario: FR-001 • Profile page displays the signed-in user's Email in a read-only field
    Then • Profile page displays the signed-in user's Email in a read-only field

  Scenario: FR-002 • Profile page displays the signed-in user's Phone in a read-only field
    Then • Profile page displays the signed-in user's Phone in a read-only field

  Scenario: FR-003 • Profile page displays the signed-in user's Role in a read-only field
    Then • Profile page displays the signed-in user's Role in a read-only field

  Scenario: FR-004 • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page
    Then • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page

  Scenario: FR-005 • Phone field is shown empty without an error when the user record holds no phone number
    Then • Phone field is shown empty without an error when the user record holds no phone number
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-69:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-69:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-69:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-69:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:AWSQA18122-69:5 | Scenario 5 | Verify that • Phone field is shown empty without an error when the user record holds no phone number. |
| GR-001..GR-021 | 21 Golden Repo statements (14 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: REQ-CI-PROF-001 says the page looks up the current user by signed-in email (case-insensitive); the profile API contract says the lookup is by the session's KBOP user id, not by email. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: What loading and error states apply when the profile data cannot be retrieved?
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: How should an empty or missing value (for example, no Phone on record) be displayed on the Profile page?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which data source supplies Email, Phone and Role for the signed-in user (the identity token carries email but no phone claim)? (Data source is settled by GR-007, GR-014, GR-016)
- SQ-002. What should the page show when Phone or another field has no value, or when the user record is not found by email lookup?
- SQ-003. Should the read-only fields use Read-only or Disabled treatment?

Resolved by a verified Golden Repo statement:
- RS-1. Which API operation(s) and entity(ies) serve the Profile page? — resolved by GR-007, GR-014, GR-016: GR-007: **Character set** — `utf8mb4` with `utf8mb4_0900_ai_ci` (case-insensitive email lookup works natively) GR-014: The ci-service API exposes a read-only getProfile operation (GET /profile) returning the signed-in user's own account details, readable by the admin and user roles. GR-016: The profile operation reads acc.app_user, acc.user_role and acc.user_location_access.

## Source References

- feature:11688 — feature: As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them
- story:AWSQA18122-69 — story: As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them
- acceptance:AWSQA18122-69:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-69:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-69:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-69:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-69:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 23 verdict(s) logged; changed: 2 statement(s) moved to related; 1 settled decision(s) reopened.
