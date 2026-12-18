## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-58:1: • User sees every analytics page listed in the My institution navigation _(FR-001)_
- [R2] acceptance:AWSQA18122-58:2: • Analytics totals, lists and drill-downs for a User include only devices in the branches and sites assigned to that User _(FR-002)_
- [R3] acceptance:AWSQA18122-58:3: • Data from branches and sites that are not assigned to the User never appears in any analytics page, count chip or export _(FR-003)_
- [R4] acceptance:AWSQA18122-58:4: • Admin section and Settings do not appear in the navigation for a User _(FR-004)_
- [R5] acceptance:AWSQA18122-58:5: • A User who opens an Admin or Settings address directly is denied access and sees no administrative content _(FR-005)_
- [R6] acceptance:AWSQA18122-58:6: • A User with no assigned branches or sites sees no device or cash data _(FR-006)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R7] `feature:11677` — Feature: "As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for".
  - Parent epic (reference context): 11621 "Role-Based Access and Scoping for Analytics and Settings" (AWSQA18122-2).
  - Feature state: New.

- [R8] Parent story: story:AWSQA18122-58 (Story ID 11677)
- [R9] Behavioral obligations covered: acceptance:AWSQA18122-58:1, acceptance:AWSQA18122-58:2, acceptance:AWSQA18122-58:3, acceptance:AWSQA18122-58:4, acceptance:AWSQA18122-58:5, acceptance:AWSQA18122-58:6
- [R10] Reference-only and structural-context acceptance points: none.

## Assumptions

Not specified in the source.

## Notes

- [R11] Unresolved details are recorded as Open Questions under the relevant headings.

## Golden Repo Statements

- [R12] GR-001. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R13] GR-003. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R14] GR-004. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R15] GR-005. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R16] GR-006. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-007. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R18] GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R19] GR-009. No scope rows means no data. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R20] GR-010. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R21] GR-011. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R22] GR-012. Page queries join the views `acc.v_user_device_scope`, `acc.v_user_location_scope` and `acc.v_user_rollup_scope`, derived from these tables, on the caller's `user_id` (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- [R23] GR-013. acc_app_user ||--o{ acc_user_location_access : "branch scope" _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- [R24] GR-018. A User can access all analytics pages (My institution navigation). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R25] GR-019. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R26] GR-020. A User cannot access the Admin section or Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R27] GR-022. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R28] GR-023. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R29] GR-024. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R30] GR-025. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_
- [R31] GR-026. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R32] GR-027. Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 4. Acceptance)_

Related to this feature, not this feature's own source:
- [R33] GR-002. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R34] GR-014. PUT /users/{userId}/access sets a user's role and branch/site access; no role row means no access. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — User administration)_
- [R35] GR-015. GET /locations returns locations in the caller's scope, reading acc.v_user_location_scope and ref.location. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R36] GR-016. `A user with neither a CI role ('acc.user_role' row) nor the bootstrap user-administration capability ('acc.user_capability') gets 403 'no_ci_role'; a bootstrap user administrator gets a session with 'ciRole' null and 'canAdministerUsers' true.` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R37] GR-017. Branch Cash Positioning endpoints (GET /branch-positioning/summary, /branch-positioning/branches, /branch-positioning/branches/{locationId}) are available to admin and user roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Branch Cash Positioning)_
- [R38] GR-021. An Admin's analytics are not restricted by branch/site. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R39] GR-028. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R40] GR-029. Branch Cash Positioning — Devices not on a scheduled order; overstocked TCRs — No route stated (source OQ-004) _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- [R41] GR-030. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- [R42] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R43] Data source: settled by GR-004, GR-007, GR-008, GR-011, GR-012, GR-013, GR-022, GR-023, GR-024.
- [R44] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Role mapping: settled by GR-006, GR-010, GR-011, GR-018, GR-019, GR-020, GR-024, GR-026.
- [R46] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R49] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R54] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` (Requirements — Profile > REQ-CI-PROF-001 — Profile - View Own Account Details)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- [R57] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

Golden Repo questions, conflicts and decisions:
- [R60] [BLOCKING] Question: What is enterprise access, and how does it relate to a User's branch/site scope?
- [R61] [BLOCKING] Question: Routes for Settings and Profile are not stated (source OQ-004).

Decisions needed before coding (not blocking):
- [R62] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R63] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R64] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R65] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What should a User see when they have no assigned branches or sites? The source evidence does not define the empty or no-scope behavior. / Should a User with no assigned branches or sites see no data, or is another outcome intended? The source evidence does not specify the behavior.
- [R66] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R67] SQ-001. How are a User's assigned branches and sites determined and supplied to the application? The source evidence does not say.
- [R68] SQ-002. Confirm the expected behavior for a User with no assigned branches or sites; the story narrative states this but no behavioral acceptance supports it.
- [R69] SQ-003. Confirm the business-logic and data criteria for filtering analytics (figures, lists, drill-downs) to assigned branches and sites; none are supplied as behavioral acceptance.

Open questions resolved by a verified Golden Repo statement:
- [R70] RS-1. Which acceptance behaviors apply to branch/site scoping for the User role? — resolved by GR-006, GR-010, GR-011, GR-018, GR-019, GR-020, GR-024, GR-026: GR-006: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; GR-010: A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). GR-011: acc.v_user_device_scope (user_id, device_id) -- devices the user may see
- [R71] RS-2. Which API operations, if any, enforce branch/site scoping for the analytics pages? The source evidence names none. — resolved by GR-004, GR-007, GR-008, GR-011, GR-012, GR-013, GR-022, GR-023, GR-024: GR-004: P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 GR-007: A user with no `user_role` row gets no rows from any of them. GR-008: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location
