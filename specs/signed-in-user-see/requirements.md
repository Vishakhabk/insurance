## Functional Acceptance Criteria

The owned source (`feature:11687`) contains no behavioral `acceptance:*` obligations, so no normative functional criteria are asserted here. The feature title is recorded as non-normative user-story context only: a signed-in user wants to see an initials avatar, name and role chip at the top of the Profile page so that they can confirm which account they are using.

**Open Questions**
- [R1] acceptance:AWSQA18122-68:1: • Profile page finds the signed-in user's record when the session email differs from the stored email only by letter case _(FR-001)_
- [R2] acceptance:AWSQA18122-68:2: • Profile page shows an avatar containing the initials of the signed-in user's name _(FR-002)_
- [R3] acceptance:AWSQA18122-68:3: • Profile page shows the signed-in user's name next to the avatar _(FR-003)_
- [R4] acceptance:AWSQA18122-68:4: • Profile page shows a role chip with the user's role beside the name _(FR-004)_
- [R5] acceptance:AWSQA18122-68:5: • Role chip is visually emphasised when the user's role is Admin and is shown in the standard style for other roles _(FR-005)_

## UI Acceptance Criteria

No UI requirements are asserted.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] `feature:11687` — Feature: "As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using". Parent epic: 11622 "User Profile Page" (AWSQA18122-3). Feature state: New.

- [R7] Story-context narrative (non-normative): the story describes a case-insensitive email lookup of the signed-in user, an initials avatar, a name display and a role chip with stronger emphasis for Admin. These are not treated as verified requirements here.

- [R8] Parent story: story:AWSQA18122-68 (Story ID 11687).
- [R9] acceptance:AWSQA18122-68:1 — case-insensitive record lookup (Functional Acceptance Criteria).
- [R10] acceptance:AWSQA18122-68:2 — initials avatar (Functional Acceptance Criteria).
- [R11] acceptance:AWSQA18122-68:3 — name shown next to the avatar (Functional Acceptance Criteria).
- [R12] acceptance:AWSQA18122-68:4 — role chip beside the name (Functional Acceptance Criteria).
- [R13] acceptance:AWSQA18122-68:5 — Admin role chip emphasis versus standard style (Functional Acceptance Criteria).

## Assumptions

- [R14] These are user-selected configuration, not backlog source evidence.
- [R15] Primary story actor: a signed-in user (as named in the user story). This does not establish permissions.

## Notes

- [R16] Non-normative: the feature narrative states the user-story goal (confirming which account is in use). It is not treated as a verified behavior, permission or acceptance criterion.

## Golden Repo Statements

- [R17] GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R18] GR-004. **Avatar**: the person's name is the alternative text. An avatar is never decorative. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- [R19] GR-006. Sentence case everywhere except proper nouns and component names. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Copy)_
- [R20] GR-007. Tone tokens (`bg/danger/default`, `bg/warning/default`, `bg/success/default`, `bg/info/default`) encode **state**, never rank. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Emphasis, not hue)_
- [R21] GR-008. It displays the user's avatar (initials), name, and role chip (Admin emphasized). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R22] GR-009. The page looks up the current user by their signed-in email (case-insensitive). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R23] GR-011. The ci-service OpenAPI contract defines GET /profile (getProfile) as the signed-in user's own read-only account details, roles admin and user, reading acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R24] GR-012. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R25] GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R26] GR-003. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R27] GR-005. The Overline text style is small and letter-spaced but **not** forced to uppercase. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Sentence case in practice)_
- [R28] GR-010. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_

Decision checklist:
- [R29] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R30] Data source: settled by GR-011, GR-012.
- [R31] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- [R33] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R36] `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- [R38] `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` (UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy until the DEC-023 switch))
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 7. Acceptance)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)
- [R44] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R46] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)

Golden Repo questions, conflicts and decisions:
- [R48] [BLOCKING] Conflict: The backlog acceptance says the profile record is found by session email that differs from stored email only by letter case, while the OpenAPI contract states the profile is looked up by the session's KBOP user id, not by email, since email is an attribute and never a key.

Decisions needed before coding (not blocking):
- [R49] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R50] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R51] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which role values can appear in the role chip, and how is the role value sourced? / Which entity/field holds the user's name and role, and the set of roles besides Admin, is not specified in behavioral acceptance.
- [R52] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R53] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R54] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R55] SQ-001. What source or rule determines how initials are derived from the user's name (for example, number of letters, handling of single-word names)?
- [R56] SQ-002. Which data source or endpoint supplies the signed-in user's name and role for the Profile page header? (Data source is settled by GR-011, GR-012)
