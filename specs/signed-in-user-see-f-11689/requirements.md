## Functional Acceptance Criteria

Non-normative story context (not an obligation): the story describes a read-only Branches/Sites field on the Profile page, an 'All branches / sites' chip for users with enterprise access, and one chip per assigned branch (labelled with branch and region) for users without enterprise access.

**Open Questions**
- [R1] acceptance:AWSQA18122-70:1: • Branches/Sites field shows a single 'All branches / sites' chip when the user has enterprise access _(FR-001)_
- [R2] acceptance:AWSQA18122-70:2: • Branches/Sites field does not list individual branch chips when the user has enterprise access _(FR-002)_
- [R3] acceptance:AWSQA18122-70:3: • Branches/Sites field shows one chip for each assigned branch when the user does not have enterprise access _(FR-003)_
- [R4] acceptance:AWSQA18122-70:4: • Each branch chip shows the region the branch belongs to _(FR-004)_
- [R5] acceptance:AWSQA18122-70:5: • User cannot edit the Branches/Sites field from the Profile page _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

Story-stated out of scope (non-normative context): changing a user's branch assignments or enterprise access, and defining how enterprise access is granted.

- [R6] acceptance:AWSQA18122-70:1 — parent story:AWSQA18122-70 (story ID 11689)
- [R7] acceptance:AWSQA18122-70:2 — parent story:AWSQA18122-70 (story ID 11689)
- [R8] acceptance:AWSQA18122-70:3 — parent story:AWSQA18122-70 (story ID 11689)
- [R9] acceptance:AWSQA18122-70:4 — parent story:AWSQA18122-70 (story ID 11689)
- [R10] acceptance:AWSQA18122-70:5 — parent story:AWSQA18122-70 (story ID 11689)

## Assumptions

No other assumptions are made. The feature title's user-story goal is preserved as non-normative context and is not treated as a verified behavior, permission, or actor definition.

## Notes

## Golden Repo Statements

- [R11] GR-003. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R12] GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R13] GR-007. The Golden Repo service API describes GET /profile (operationId getProfile) as the signed-in user's read-only account details, reading acc.app_user, acc.user_role and acc.user_location_access. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R14] GR-008. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- [R15] GR-009. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R16] GR-010. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-011. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_
- [R18] GR-012. D-B2 — §11 — An assigned region grants its branches and sites — §11 says "assigned branches/sites"; regions are assigned in practice _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` — DDL deviations register)_
- [R19] GR-013. Profile — — — Read-only; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- [R20] GR-014. Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R21] GR-015. The page is fully read-only, with no edit controls. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R22] GR-017. When no matching user is found, an 'No profile information available' empty state is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R23] GR-019. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R24] GR-021. Branch / Site — name; region; geolocation (implied by map marker); vault total; vault minimum; forecast availability; cash share discrepancy; flags — `REQ-CI-AUSE-003`, `REQ-CI-COM-006`, `REQ-CI-BCP-003` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R25] GR-022. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R26] GR-023. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Related to this feature, not this feature's own source:
- [R27] GR-001. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R28] GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R29] GR-005. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R30] GR-006. GET /locations returns the locations (regions, branches and sites) in the caller's scope; it is described as serving breadcrumb pickers and labels, and nothing in the chunk ties it to the Profile page. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R31] GR-016. It shows read-only Email, Phone, Role, and Branches/Sites fields. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R32] GR-018. A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Profile attributes (source-backed, REQ-CI-PROF-001))_
- [R33] GR-020. User — email; name; avatar initials; phone; role (Admin / User / Service Provider); assigned branches/sites; enterprise access; serviced device models (Service Provider) — `REQ-CI-ROLE-*`, `REQ-CI-PROF-001` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

Decision checklist:
- [R34] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Data source: settled by GR-007, GR-019.
- [R36] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Role mapping: **Decision needed** (GR-007, GR-009, GR-010, GR-014, GR-022, GR-023 state part of it, but a BLOCKING question in this category is open).
- [R38] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R39] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R41] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R42] `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` (UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy until the DEC-023 switch))
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Requirements — Historic EOD Inventory > REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation)
- [R47] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Branch Cash Positioning)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` (1. The page displays two summary cards: > REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)
- [R49] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- [R52] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Dashboard widgets (seven, per `REQ-CI-DASH-001`/`-002`))

Golden Repo questions, conflicts and decisions:
- [R53] Conflict: Guidance on the existing /profile read and scope views describes access via assigned branches/sites or enterprise access, while the backlog story is the only source for how chips (including region labels) are rendered; no guidance chunk states the chip display format, so display is governed by the backlog story alone.
- [R54] [BLOCKING] Question: What is 'enterprise access' on the Profile page, and how does it relate to the Admin role? (source OQ-007)
- [R55] [BLOCKING] Question: Open question source OQ-002: how roles and assigned branches/sites are provisioned is not stated.
- [R56] [BLOCKING] Question: Open question source OQ-027: whether a Service Provider may open Profile.
- [R57] [BLOCKING] Conflict: Requirement REQ-CI-PROF-001 looks up the profile by signed-in email, while the architecture API looks up GET /profile by the session's KBOP user id, not by email.

Decisions needed before coding (not blocking):
- [R58] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R59] Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: Chip label format for a branch and its region (e.g., ordering, separator) is not specified by behavioral acceptance.
- [R60] Decision needed: Role mapping (GR-007, GR-009, GR-010, GR-014, GR-022, GR-023 state part of it, but a BLOCKING question in this category is open).
- [R61] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R62] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What is the layout, labeling, and empty-state behavior of the branch/site access display on the Profile page? Not specified.
- [R63] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R64] SQ-001. Acceptance criteria for the Branches/Sites field have not been provided as behavioral acceptance; confirm the intended testable criteria for the read-only field, the 'All branches / sites' chip, and the per-branch chips.
- [R65] SQ-002. Behavior for a user with no assigned branches and no enterprise access is not specified.
- [R66] SQ-003. Chip ordering and handling of many chips (wrapping/overflow) is not specified.
- [R67] SQ-004. Confirm how enterprise access and branch-to-region relationships are determined for display; the story states that defining how enterprise access is granted and changing assignments are out of scope.
