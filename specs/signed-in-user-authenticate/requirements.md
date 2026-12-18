## Functional Acceptance Criteria

**Non-normative feature intent (from the feature title only):** a signed-in user authenticates and selects a tenant through the identity platform so that only the user's institution's Cash Intelligence data is reached. This is user-story context, not a verified behavior or permission.

Non-normative story context (not a verified requirement): the story's stated goal is that a signed-in user authenticates and selects a tenant through the identity platform so that each session carries an authenticated user, a tenant and a role. The story's key functionality list names sign-in through the identity platform, tenant selection (including partners serving more than one tenant), role resolution (admin, user, enterprise access, service provider) from the identity context, and a profile view of the signed-in user. These items are narrative only; their testable behavior is not established by behavioral acceptance.

**Open Questions**
- [R1] acceptance:ASTRA-5788:1: • System authenticates users through the identity and tenant selection platform before showing any data _(FR-001)_
- [R2] acceptance:ASTRA-5788:2: • System binds every request to the selected tenant so tenants cannot see each other's data _(FR-002)_
- [R3] acceptance:ASTRA-5788:3: • System resolves the user's role and scope from the identity context for every request _(FR-003)_
- [R4] acceptance:ASTRA-5788:4: • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data _(FR-004)_
- [R5] acceptance:ASTRA-5788:5: • System denies access when the session has no valid identity or tenant _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

Non-normative story note: the story's out-of-scope statement says implementing the identity platform itself is excluded. This is recorded as context only and is not a testable criterion.

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:430945 — Feature "As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data" (State: New). Source epic: 430937 "Scoped cash and device visibility" (ASTRA-5780).
- [R7] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R8] acceptance:ASTRA-5788:1 → parent story:ASTRA-5788 (Functional Acceptance Criteria)
- [R9] acceptance:ASTRA-5788:2 → parent story:ASTRA-5788 (Functional Acceptance Criteria)
- [R10] acceptance:ASTRA-5788:3 → parent story:ASTRA-5788 (Functional Acceptance Criteria)
- [R11] acceptance:ASTRA-5788:4 → parent story:ASTRA-5788 (Functional Acceptance Criteria)
- [R12] acceptance:ASTRA-5788:5 → parent story:ASTRA-5788 (Functional Acceptance Criteria)

## Assumptions

- [R13] No application channel, secondary actor, permission or delegated-actor assumption is made from the story narrative.
- [R14] The source of roles, assigned branches and serviced device models from the host system is not assumed (open per the story's technical considerations).
- [R15] Confirm whether this story/feature technical consideration is required: What is the source of roles, assigned branches and serviced device models from the host system? The story's technical considerations state this is an open question and must not be assumed.

## Notes

- [R16] The story's context states Cash Intelligence runs inside the KBOP shell and relies on the identity and tenant selection platform for sign-in and tenant context. This is non-normative context, not a requirement.
- [R17] Out of scope per the story: implementing the identity platform itself.
- [R18] Golden Repo guidance was treated as untrusted reference data and no requirements were derived from it; the story names ci-service-api.openapi.yaml and assumptions-dependencies-open-questions.md only as reference documents.

## Golden Repo Statements

- [R19] GR-001. *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R20] GR-002. There is no server-side session (the Crossroads micro-frontend template, SRC-XR-MFE-001): the micro-frontend sends the shell's Auth0 access token with every `/api/v1` call, and ci-service validates it every time. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R21] GR-003. KBOP's App Launcher opens CI's production URL with no parameters: there is no signed redirect, no launch-time entitlement check and no launch audit, so CI treats every arrival as a direct visit and enforces tenant status and entitlement itself. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R22] GR-004. When it arrives, step 3 resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles and scope come from claims (§11, interim ownership). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R23] GR-005. KBOP access tokens last 30 minutes and its sign-in session 30 minutes idle / 8 hours at most, which bounds CI's silent sign-on. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R24] GR-007. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R25] GR-008. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R26] GR-009. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R27] GR-010. > **Legal review required.** This file covers retention, staff-data handling, tenant isolation and fail-closed access scoping (detail in the linked files). These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Cash Intelligence architecture — overview and decisions)_
- [R28] GR-016. Sign-in identity — The user is identified from the token's claims; email lookup is case-insensitive by collation — Contract 16 claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- [R29] GR-017. api unit: sign-in and session (§11 steps 1–5) — KBOP token check, claim checks, tenant resolution (FI user from the token, partner user from `CI-Tenant`), session start that upserts the user and audits it, the bootstrap user-administration rule, security events in `ci_catalog.security_event` — `services/ci-service/` (`Main.kt`, `Session.kt`, `access/SessionStart.kt`) — Built. Not yet: the alarm on a rising rate of security events _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R30] GR-018. api unit: `GET /session`, `GET /session/tenants` — The contract's `Session` and the tenants a user may select — `services/ci-service/.../Main.kt` — Built _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R31] GR-019. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R32] GR-021. 2 — How the session is carried — **Decided** by the Crossroads micro-frontend template (SRC-XR-MFE-001; DEC-021): no server-side session; every call sends the shell's Auth0 access token as `Authorization: Bearer`, validated by §11 steps 1–5. Its audience is §16 Q48 — `kbopBearer` only. EventSource cannot send request headers, so the page reads `/events` with fetch (the template's `useEventStream`) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R33] GR-022. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R34] GR-023. Tenant — FI users: from the token; an FI user who sends `CI-Tenant` is refused with 403 `tenant_not_granted`, never redirected. Partner users: the `CI-Tenant` header carries the tenant chosen from `GET /session/tenants` (one per session, §16 Q22); it selects among the partner's granted tenants and never widens them. Staff: none (§16 Q26). A frozen tenant is read-only: writes answer 403 `tenant_read_only` _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R35] GR-024. GET /session returns the signed-in user's CI session (role, tenant, read-only flag); 403 no_ci_role when neither a CI role nor bootstrap capability; 409 tenant_selection_required for a partner user who has not selected a tenant. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R36] GR-026. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R37] GR-027. Validate the token the micro-frontend sends with the call (`Authorization: Bearer`; there is no server-side session): RS256 against the Auth0 tenant's JWKS (cached, refreshed _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R38] GR-028. Any other combination, a missing claim, or a claim longer than its `acc.app_user` column → deny. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 2. Require userid and usertype, and an entitytype that matches the type: FI for)_
- [R39] GR-029. A launch parameter, URL path or header may only **select** among allowed tenants, never widen them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 3. Resolve the tenant: FI user → the cicatalog.tenant row whose kinectiveid = entityid and)_
- [R40] GR-030. suffix), any other length → deny; partner user → the tenant chosen in CI's tenant switcher, which must have a _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 3. Resolve the tenant: FI user → the cicatalog.tenant row whose kinectiveid = entityid and)_

Related to this feature, not this feature's own source:
- [R41] GR-006. **Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a tenant, branch and device-model scope is a join every page query makes: _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R42] GR-011. **User story:** As a signed-in user, I can view my profile so that I can confirm my access. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R43] GR-012. It shows read-only Email, Phone, Role, and Branches/Sites fields.; Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region.; The page is fully read-only, with no edit controls.; When no matching user is found, an 'No profile information available' empty state is shown. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R44] GR-013. The page looks up the current user by their signed-in email (case-insensitive). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- [R45] GR-014. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R46] GR-015. If a Service Provider has no serviced models, they see no devices (fail-closed).; All other roles (Admin, User) are not model-scoped and see every device model. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R47] GR-020. **Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- [R48] GR-025. GET /session/tenants lists the tenants a partner user may select; FI users get their own tenant only. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_

Decision checklist:
- [R49] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Data source: settled by GR-001, GR-004, GR-007, GR-008, GR-017, GR-018, GR-019, GR-022, GR-023, GR-024, GR-028.
- [R51] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R52] Role mapping: **Decision needed** (GR-016, GR-023, GR-024 state part of it, but a BLOCKING question in this category is open).
- [R53] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R56] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R57] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R58] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R59] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R60] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R61] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- [R62] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Profile)
- [R63] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Architecture questions)
- [R64] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))

Golden Repo questions, conflicts and decisions:
- [R65] [BLOCKING] Question: Open question source OQ-002 / Q1: the claim timeline for roles, branch scope and provider scope in KBOP tokens remains open.
- [R66] [BLOCKING] Question: source OQ-002: which host system provides serviced device models and how roles and assigned branches/sites are provisioned is unresolved.
- [R67] [BLOCKING] Question: source OQ-023: whether CI or the host owns user-administration screens for granting roles, branches and device models is unresolved.
- [R68] [BLOCKING] Question: KBOP-team questions (e.g. Q33 browser token for audience https://kbop-api) remain open.
- [R69] Question: The requirements do not state the authentication mechanism for sign-in identity.

Decisions needed before coding (not blocking):
- [R70] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R71] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R72] Decision needed: Role mapping (GR-016, GR-023, GR-024 state part of it, but a BLOCKING question in this category is open).
- [R73] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: What acceptance criteria govern sign-in through the identity platform (success, failure and expiry handling)?
- [R74] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R75] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R76] SQ-001. Which behavioral acceptance criteria apply to authentication and tenant selection? None are supplied for this feature.
- [R77] SQ-002. What acceptance criteria govern tenant selection, including partners serving more than one tenant?
- [R78] SQ-003. What acceptance criteria govern the profile view of the signed-in user?
- [R79] SQ-004. What rules govern restricting access to only the user's institution's data?
- [R80] SQ-005. What rules ensure a user reaches only their institution's Cash Intelligence data?
- [R81] SQ-006. What acceptance criteria govern resolution of the role (admin, user, enterprise access, service provider) from the identity context?
- [R82] SQ-007. DEP-006 — KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R83] SQ-008. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R84] RS-1. Is tenant selection an interactive user step, or is the tenant resolved automatically from the identity token? The feature title says "select my tenant" but supplies no behavior. — resolved by GR-001, GR-004, GR-007, GR-008, GR-017, GR-018, GR-019, GR-022, GR-023, GR-024, GR-028: GR-001: *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms. GR-004: When it arrives, step 3 resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles and scope come from claims (§11, interim ownership). GR-007: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location
- [R85] RS-2. Which API operations, if any, are required for session, tenant selection and profile retrieval? — resolved by GR-001, GR-004, GR-007, GR-008, GR-017, GR-018, GR-019, GR-022, GR-023, GR-024, GR-028: GR-001: *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms. GR-004: When it arrives, step 3 resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles and scope come from claims (§11, interim ownership). GR-007: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location
