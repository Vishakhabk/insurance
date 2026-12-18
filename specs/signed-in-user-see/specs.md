# Feature: As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 12 verified Golden Repo statement(s) (GR-001 to GR-012).

## Scope

In scope (behavioral acceptance):
- acacceptance:AWSQA18122-68:1 through acceptance:AWSQA18122-68:5 as stated under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the structured user story title only): a signed-in user.
No other source-backed items.

From the Golden Repo:
- GR-011. The ci-service OpenAPI contract defines GET /profile (getProfile) as the signed-in user's own read-only account details, roles admin and user, reading acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_

Related to this feature, not this feature's own source:
- GR-010. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_

## Feature Development Intent

User-story context (non-normative): the signed-in user wants to see an initials avatar, name and role chip at the top of the Profile page in order to confirm which account is being used. This intent is not backed by behavioral acceptance criteria.

## UI Design & Interaction Contract

- • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case. _(FR-001; Source: acceptance:AWSQA18122-68:1)_
- • Profile page shows an avatar containing the initials of the signed-in user's name. _(FR-002; Source: acceptance:AWSQA18122-68:2)_
- • Profile page shows the signed-in user's name next to the avatar. _(FR-003; Source: acceptance:AWSQA18122-68:3)_
- • Profile page shows a role chip with the user's role beside the name. _(FR-004; Source: acceptance:AWSQA18122-68:4)_
- • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles. _(FR-005; Source: acceptance:AWSQA18122-68:5)_

From the Golden Repo:
- GR-004. **Avatar**: the person's name is the alternative text. An avatar is never decorative. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-006. Sentence case everywhere except proper nouns and component names. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Copy)_
- GR-007. Tone tokens (`bg/danger/default`, `bg/warning/default`, `bg/success/default`, `bg/info/default`) encode **state**, never rank. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Emphasis, not hue)_

Related to this feature, not this feature's own source:
- GR-005. The Overline text style is small and letter-spaced but **not** forced to uppercase. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Sentence case in practice)_

## API Contract

From the Golden Repo:
- GR-012. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Lookup and display rules are stated once under Functional Requirements (acceptance:AWSQA18122-68:1 and acceptance:AWSQA18122-68:5). No other source-backed items.

From the Golden Repo:
- GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case _(Source: acceptance:AWSQA18122-68:1)_
  - GR-009. The page looks up the current user by their signed-in email (case-insensitive). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [FR2] FR-002. • Profile page shows an avatar containing the initials of the signed-in user's name _(Source: acceptance:AWSQA18122-68:2)_
- [FR3] FR-003. • Profile page shows the signed-in user's name next to the avatar _(Source: acceptance:AWSQA18122-68:3)_
- [FR4] FR-004. • Profile page shows a role chip with the user's role beside the name _(Source: acceptance:AWSQA18122-68:4)_
- [FR5] FR-005. • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles _(Source: acceptance:AWSQA18122-68:5)_
  - GR-008. It displays the user's avatar (initials), name, and role chip (Admin emphasized). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-003. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-011, GR-012.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` (UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy until the DEC-023 switch))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 7. Acceptance)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case
**Verify:** • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case.

### Scenario 2: [FR-002] • Profile page shows an avatar containing the initials of the signed-in user's name
**Verify:** • Profile page shows an avatar containing the initials of the signed-in user's name.

### Scenario 3: [FR-003] • Profile page shows the signed-in user's name next to the avatar
**Verify:** • Profile page shows the signed-in user's name next to the avatar.

### Scenario 4: [FR-004] • Profile page shows a role chip with the user's role beside the name
**Verify:** • Profile page shows a role chip with the user's role beside the name.

### Scenario 5: [FR-005] • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles
**Verify:** • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles.

```gherkin
Feature: As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using

  Scenario: FR-001 • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case
    Then • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case

  Scenario: FR-002 • Profile page shows an avatar containing the initials of the signed-in user's name
    Then • Profile page shows an avatar containing the initials of the signed-in user's name

  Scenario: FR-003 • Profile page shows the signed-in user's name next to the avatar
    Then • Profile page shows the signed-in user's name next to the avatar

  Scenario: FR-004 • Profile page shows a role chip with the user's role beside the name
    Then • Profile page shows a role chip with the user's role beside the name

  Scenario: FR-005 • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles
    Then • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-68:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-68:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-68:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-68:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:AWSQA18122-68:5 | Scenario 5 | Verify that • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles. |
| GR-001..GR-012 | 12 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The backlog acceptance says the profile record is found by session email that differs from stored email only by letter case, while the OpenAPI contract states the profile is looked up by the session's KBOP user id, not by email, since email is an attribute and never a key. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile; `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details; `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: What is the source of the name and role shown, and which role values may the role chip display?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How are the initials of the avatar derived from the user's name (for example, first and last name, single-word names)?

Resolved by a verified Golden Repo statement:
- RS-1. Which API operation or data source does the Profile page use to load the signed-in user's record? email). — resolved by GR-011, GR-012: GR-011: The ci-service OpenAPI contract defines GET /profile (getProfile) as the signed-in user's own read-only account details, roles admin and user, reading acc.app_user, acc.user_role and acc.user_location_access. GR-012: Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001

## Source References

- feature:11687 — feature: As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using
- story:AWSQA18122-68 — story: As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using
- acceptance:AWSQA18122-68:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-68:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-68:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-68:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-68:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 16 verdict(s) logged; changed: 3 statement(s) moved to related; 1 settled decision(s) reopened; 1 suggestion(s) dropped.
