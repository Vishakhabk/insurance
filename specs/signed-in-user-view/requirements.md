## Functional Acceptance Criteria

Non-normative user-story context (not a verified behavior): a signed-in user wants to view Email, Phone and Role as read-only fields on the Profile page to check account details without changing them.

**Open Questions**
- [R1] acceptance:AWSQA18122-69:1: • Profile page displays the signed-in user's Email in a read-only field _(FR-001)_
- [R2] acceptance:AWSQA18122-69:2: • Profile page displays the signed-in user's Phone in a read-only field _(FR-002)_
- [R3] acceptance:AWSQA18122-69:3: • Profile page displays the signed-in user's Role in a read-only field _(FR-003)_
- [R4] acceptance:AWSQA18122-69:4: • User cannot edit or submit changes to the Email, Phone or Role fields from the Profile page _(FR-004)_
- [R5] acceptance:AWSQA18122-69:5: • Phone field is shown empty without an error when the user record holds no phone number _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] Story description (non-normative): states a read-only Email, Phone and Role display on the Profile page, with editing or saving profile data and the Branches/Sites field out of scope per the story text. These are narrative statements, not obligations.
- [R7] Golden Repo reference noted by the story: ci-service-api.openapi.yaml. Reference only; no operations are admitted by the blueprint.

- [R8] acceptance:AWSQA18122-69:1 — behavioral obligation, parent story:AWSQA18122-69 (story ID 11688)
- [R9] acceptance:AWSQA18122-69:2 — behavioral obligation, parent story:AWSQA18122-69 (story ID 11688)
- [R10] acceptance:AWSQA18122-69:3 — behavioral obligation, parent story:AWSQA18122-69 (story ID 11688)
- [R11] acceptance:AWSQA18122-69:4 — behavioral obligation, parent story:AWSQA18122-69 (story ID 11688)
- [R12] acceptance:AWSQA18122-69:5 — behavioral obligation, parent story:AWSQA18122-69 (story ID 11688)

## Assumptions

Not specified in the source.

## Notes

Not specified in the source.

## Golden Repo Statements

- [R13] GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R14] GR-005. Profile — — — Read-only; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- [R15] GR-006. Cash order (scheduled / unscheduled); service record (maintenance type, service date, technician name, notes, uploaded file); maintenance alert (initial and recurring reminder); error occurrence (message, date/time, downtime, severity, code); branch vault (total, minimum); user (email, name, phone, role, assigned branches/sites, serviced device models for Service Providers). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Operational records named)_
- [R16] GR-007. **Character set** — `utf8mb4` with `utf8mb4_0900_ai_ci` (case-insensitive email lookup works natively) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R17] GR-008. `Read-only` and `Disabled` are not interchangeable. Read-only keeps the value selectable and copyable; Disabled removes interaction entirely. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- [R18] GR-009. CI micro-frontend — KBOP shell — Pages — Through ci-service only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- [R19] GR-010. It shows read-only Email, Phone, Role, and Branches/Sites fields. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R20] GR-011. The page is fully read-only, with no edit controls. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R21] GR-012. The page looks up the current user by their signed-in email (case-insensitive). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R22] GR-013. When no matching user is found, an 'No profile information available' empty state is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R23] GR-014. The ci-service API exposes a read-only getProfile operation (GET /profile) returning the signed-in user's own account details, readable by the admin and user roles. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R24] GR-015. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11). 'phone' is a CI-owned optional field (§16 Q25).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R25] GR-016. The profile operation reads acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R26] GR-018. Personal data note: user name, email and phone, and technician name, are personal-data fields. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R27] GR-020. Bind the semantic layer, never a primitive. Never invent a token or a component; stop and ask. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R28] GR-021. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- [R29] GR-002. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R30] GR-003. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R31] GR-004. KBOP tokens carry `user_id`, `user_type`, `entity_id`, `entity_type`, `roles`, `role`, `connection` and `connection_strategy` on both tokens, and `email` and `full_name` on the access token only (namespace `https://kinective.app/`). They carry no phone, branch, serviced-model or product-role claims. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R32] GR-017. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_
- [R33] GR-019. Form label — `Account number` — `Account Number` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Sentence case in practice)_

Decision checklist:
- [R34] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Data source: settled by GR-007, GR-014, GR-016.
- [R36] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- [R38] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R39] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R41] `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- [R42] `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- [R43] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R44] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R45] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- [R46] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R47] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R48] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R49] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

Golden Repo questions, conflicts and decisions:
- [R53] [BLOCKING] Conflict: REQ-CI-PROF-001 says the page looks up the current user by signed-in email (case-insensitive); the profile API contract says the lookup is by the session's KBOP user id, not by email.

Decisions needed before coding (not blocking):
- [R54] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R55] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R56] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which exact behaviors must be verified for displaying Email, Phone and Role (for example, behavior when a value is missing) is not specified; behavioral acceptance criteria are needed.
- [R57] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R58] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: Are there presentation requirements for the read-only fields (labels, ordering, empty-value display, whether values must remain selectable or copyable)?
- [R59] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R60] SQ-001. What should the Profile page display when the user record has no Phone value, or when no user record is found by the case-insensitive email lookup?
- [R61] SQ-002. Which API operation(s) supply the signed-in user's Email, Phone and Role to the Profile page? (Data source is settled by GR-007, GR-014, GR-016)
- [R62] SQ-003. Confirm whether population of the fields from the user record found by case-insensitive email lookup is a required behavior.
