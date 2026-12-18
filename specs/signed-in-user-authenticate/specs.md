# Feature: As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Parent epic: ASTRA-5780 "Scoped cash and device visibility" (id 430937).

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 30 verified Golden Repo statement(s) (GR-001 to GR-030).

## Scope

Scope is limited to the five behavioral acceptance obligations (acceptance:ASTRA-5788:1 through acceptance:ASTRA-5788:5), covered in Functional Requirements. No other source-backed scope items.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

The story names a signed-in user as primary actor (user-story context only; no permissions are established by the story). acceptance:ASTRA-5788:4 refers to a partner serving multiple tenants; role and scope resolution is covered by acceptance:ASTRA-5788:3 in Functional Requirements. No further source-backed role matrix.

From the Golden Repo:
- GR-016. Sign-in identity — The user is identified from the token's claims; email lookup is case-insensitive by collation — Contract 16 claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

Related to this feature, not this feature's own source:
- GR-011. **User story:** As a signed-in user, I can view my profile so that I can confirm my access. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-012. It shows read-only Email, Phone, Role, and Branches/Sites fields.; Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region.; The page is fully read-only, with no edit controls.; When no matching user is found, an 'No profile information available' empty state is shown. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-015. If a Service Provider has no serviced models, they see no devices (fail-closed).; All other roles (Admin, User) are not model-scoped and see every device model. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-025. GET /session/tenants lists the tenants a partner user may select; FI users get their own tenant only. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_

## Feature Development Intent

Non-normative user-story context: authenticate and select a tenant through the identity platform so that the user reaches only their institution's Cash Intelligence data.

## UI Design & Interaction Contract

- • System authenticates users through the identity and tenant selection platform before showing any data. _(FR-001; Source: acceptance:ASTRA-5788:1)_
- • System binds every request to the selected tenant so tenants cannot see each other's data. _(FR-002; Source: acceptance:ASTRA-5788:2)_
- • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data. _(FR-004; Source: acceptance:ASTRA-5788:4)_

## API Contract

From the Golden Repo:
- GR-018. api unit: `GET /session`, `GET /session/tenants` — The contract's `Session` and the tenants a user may select — `services/ci-service/.../Main.kt` — Built _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-001. *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-002. There is no server-side session (the Crossroads micro-frontend template, SRC-XR-MFE-001): the micro-frontend sends the shell's Auth0 access token with every `/api/v1` call, and ci-service validates it every time. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. KBOP's App Launcher opens CI's production URL with no parameters: there is no signed redirect, no launch-time entitlement check and no launch audit, so CI treats every arrival as a direct visit and enforces tenant status and entitlement itself. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. When it arrives, step 3 resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles and scope come from claims (§11, interim ownership). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-005. KBOP access tokens last 30 minutes and its sign-in session 30 minutes idle / 8 hours at most, which bounds CI's silent sign-on. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-007. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-017. api unit: sign-in and session (§11 steps 1–5) — KBOP token check, claim checks, tenant resolution (FI user from the token, partner user from `CI-Tenant`), session start that upserts the user and audits it, the bootstrap user-administration rule, security events in `ci_catalog.security_event` — `services/ci-service/` (`Main.kt`, `Session.kt`, `access/SessionStart.kt`) — Built. Not yet: the alarm on a rising rate of security events _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-019. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Related to this feature, not this feature's own source:
- GR-006. **Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a tenant, branch and device-model scope is a join every page query makes: _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-013. The page looks up the current user by their signed-in email (case-insensitive). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-014. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-020. **Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • System authenticates users through the identity and tenant selection platform before showing any data _(Source: acceptance:ASTRA-5788:1)_
  - GR-021. 2 — How the session is carried — **Decided** by the Crossroads micro-frontend template (SRC-XR-MFE-001; DEC-021): no server-side session; every call sends the shell's Auth0 access token as `Authorization: Bearer`, validated by §11 steps 1–5. Its audience is §16 Q48 — `kbopBearer` only. EventSource cannot send request headers, so the page reads `/events` with fetch (the template's `useEventStream`) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System binds every request to the selected tenant so tenants cannot see each other's data _(Source: acceptance:ASTRA-5788:2)_
  - GR-022. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-029. A launch parameter, URL path or header may only **select** among allowed tenants, never widen them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 3. Resolve the tenant: FI user → the cicatalog.tenant row whose kinectiveid = entityid and)_
- [FR3] FR-003. • System resolves the user's role and scope from the identity context for every request _(Source: acceptance:ASTRA-5788:3)_
  - GR-026. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [FR4] FR-004. • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data _(Source: acceptance:ASTRA-5788:4)_
  - GR-023. Tenant — FI users: from the token; an FI user who sends `CI-Tenant` is refused with 403 `tenant_not_granted`, never redirected. Partner users: the `CI-Tenant` header carries the tenant chosen from `GET /session/tenants` (one per session, §16 Q22); it selects among the partner's granted tenants and never widens them. Staff: none (§16 Q26). A frozen tenant is read-only: writes answer 403 `tenant_read_only` _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-030. suffix), any other length → deny; partner user → the tenant chosen in CI's tenant switcher, which must have a _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 3. Resolve the tenant: FI user → the cicatalog.tenant row whose kinectiveid = entityid and)_
- [FR5] FR-005. • System denies access when the session has no valid identity or tenant _(Source: acceptance:ASTRA-5788:5)_
  - GR-024. GET /session returns the signed-in user's CI session (role, tenant, read-only flag); 403 no_ci_role when neither a CI role nor bootstrap capability; 409 tenant_selection_required for a partner user who has not selected a tenant. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
  - GR-027. Validate the token the micro-frontend sends with the call (`Authorization: Bearer`; there is no server-side session): RS256 against the Auth0 tenant's JWKS (cached, refreshed _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
  - GR-028. Any other combination, a missing claim, or a claim longer than its `acc.app_user` column → deny. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 2. Require userid and usertype, and an entitytype that matches the type: FI for)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-010. > **Legal review required.** This file covers retention, staff-data handling, tenant isolation and fail-closed access scoping (detail in the linked files). These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Cash Intelligence architecture — overview and decisions)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-004, GR-007, GR-008, GR-017, GR-018, GR-019, GR-022, GR-023, GR-024, GR-028.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-016, GR-023, GR-024 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Profile)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Architecture questions)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))

## Acceptance Scenarios

### Scenario 1: [FR-001] • System authenticates users through the identity and tenant selection platform before showing any data
**Verify:** • System authenticates users through the identity and tenant selection platform before showing any data.

### Scenario 2: [FR-002] • System binds every request to the selected tenant so tenants cannot see each other's data
**Verify:** • System binds every request to the selected tenant so tenants cannot see each other's data.

### Scenario 3: [FR-003] • System resolves the user's role and scope from the identity context for every request
**Verify:** • System resolves the user's role and scope from the identity context for every request.

### Scenario 4: [FR-004] • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data
**Verify:** • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data.

### Scenario 5: [FR-005] • System denies access when the session has no valid identity or tenant
**Verify:** • System denies access when the session has no valid identity or tenant.

```gherkin
Feature: As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data

  Scenario: FR-001 • System authenticates users through the identity and tenant selection platform before showing any data
    Then • System authenticates users through the identity and tenant selection platform before showing any data

  Scenario: FR-002 • System binds every request to the selected tenant so tenants cannot see each other's data
    Then • System binds every request to the selected tenant so tenants cannot see each other's data

  Scenario: FR-003 • System resolves the user's role and scope from the identity context for every request
    Then • System resolves the user's role and scope from the identity context for every request

  Scenario: FR-004 • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data
    Then • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data

  Scenario: FR-005 • System denies access when the session has no valid identity or tenant
    Then • System denies access when the session has no valid identity or tenant
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5788:1 | Scenario 1 | Verify that • System authenticates users through the identity and tenant selection platform before showing any data. |
| FR-002 | acceptance:ASTRA-5788:2 | Scenario 2 | Verify that • System binds every request to the selected tenant so tenants cannot see each other's data. |
| FR-003 | acceptance:ASTRA-5788:3 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5788:4 | Scenario 4 | Verify that • System lets a partner serving multiple tenants switch tenant and shows only the selected tenant's data. |
| FR-005 | acceptance:ASTRA-5788:5 | Scenario 5 | Verify that • System denies access when the session has no valid identity or tenant. |
| GR-001..GR-030 | 30 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question source OQ-002 / Q1: the claim timeline for roles, branch scope and provider scope in KBOP tokens remains open. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-002. [BLOCKING] Question: source OQ-002: which host system provides serviced device models and how roles and assigned branches/sites are provisioned is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- OQ-003. [BLOCKING] Question: source OQ-023: whether CI or the host owns user-administration screens for granting roles, branches and device models is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: KBOP-team questions (e.g. Q33 browser token for audience https://kbop-api) remain open. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — Questions for the KBOP team)_
- OQ-005. Question: The requirements do not state the authentication mechanism for sign-in identity. _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-016, GR-023, GR-024 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: What are the request, response, and error behaviors for denial of access when the session has no valid identity or tenant (acceptance:ASTRA-5788:5) beyond what the obligation states?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which identity platform and flow performs authentication and tenant selection, and is tenant selection an explicit user step or resolved from token claims?
- SQ-002. What roles, permissions and scope rules apply, and who provisions roles and assigned branches/sites (guidance OQ-002/Q1: KBOP tokens carry no product-role, branch or provider claims)?
- SQ-003. DEP-006 — KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-004. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. Which API operations (METHOD /path) and entities implement identity authentication, tenant selection, and session handling for this feature? — resolved by GR-001, GR-004, GR-007, GR-008, GR-017, GR-018, GR-019, GR-022, GR-023, GR-024, GR-028: GR-001: *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms. GR-004: When it arrives, step 3 resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles and scope come from claims (§11, interim ownership). GR-007: **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location

## Source References

- feature:430945 — feature: As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data
- story:ASTRA-5788 — story: As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data
- acceptance:ASTRA-5788:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5788:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5788:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5788:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5788:5 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 33 verdict(s) logged; changed: 1 blocking item(s) made non-blocking; 1 resolved question(s) reopened; 3 suggestion(s) dropped.
