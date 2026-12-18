## Functional Acceptance Criteria

Non-normative story context (user-story goal, not a verified behavior): the Admin persona wants to open every analytics page in My institution and the Admin section without branch or site restriction so that cash operations can be overseen across the whole institution.

**Open Questions**
- [R1] acceptance:AWSQA18122-57:1: • Admin sees every analytics page listed in the My institution navigation _(FR-001)_
- [R2] acceptance:AWSQA18122-57:2: • Admin can open the Admin section and Settings _(FR-002)_
- [R3] acceptance:AWSQA18122-57:3: • Analytics for an Admin include all branches and sites of the institution regardless of any branch or site assignment _(FR-003)_
- [R4] acceptance:AWSQA18122-57:4: • Admin drill-down from region to branch to device is not limited to a subset of locations _(FR-004)_
- [R5] acceptance:AWSQA18122-57:5: • Access is granted from the role held by Cash Intelligence and not from the role claim of the sign-in token _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:11676 — Feature title: "As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution". Source epic: 11621 "Role-Based Access and Scoping for Analytics and Settings" (AWSQA18122-2).

- [R7] Blueprint apiOperations: none. Blueprint entities: none.

- [R8] Parent story: story:AWSQA18122-57 (Story ID 11676)
- [R9] Covered behavioral acceptance source points: acceptance:AWSQA18122-57:1, acceptance:AWSQA18122-57:2, acceptance:AWSQA18122-57:3, acceptance:AWSQA18122-57:4, acceptance:AWSQA18122-57:5
- [R10] Reference-only and structural-context acceptance points: none.

## Assumptions

- [R11] The primary story actor named in the feature title is the Admin. This identifies the story persona only and does not establish permissions or behaviors.
- [R12] Golden Repo guidance on identity and access was supplied as reference material only; it is not used here to state requirements.

## Notes

- [R13] Open Questions: see the Open Questions listed under Functional Acceptance Criteria; acceptance behavior for this feature must be supplied before requirement-grade criteria can be written.

## Golden Repo Statements

- [R14] GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R15] GR-002. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R16] GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R17] GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R18] GR-005. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R19] GR-006. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R20] GR-007. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R21] GR-008. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R22] GR-009. partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R23] GR-010. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R24] GR-011. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R25] GR-013. Settings — — — Admin section; no route stated _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- [R26] GR-014. An Admin can access all analytics pages (My institution navigation). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R27] GR-015. An Admin can access the Admin section, including Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R28] GR-016. An Admin's analytics are not restricted by branch/site. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R29] GR-017. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R30] GR-018. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R32] GR-021. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_

Related to this feature, not this feature's own source:
- [R33] GR-012. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R34] GR-020. `t1-admin` — 1 — Admin, the whole tenant — The default for admin behaviour _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Decision checklist:
- [R35] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Data source: settled by GR-006, GR-007, GR-008, GR-009, GR-010, GR-018, GR-019.
- [R37] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R38] Role mapping: **Decision needed** (GR-003, GR-005, GR-006, GR-010, GR-011, GR-014, GR-015, GR-016, GR-018 state part of it, but a BLOCKING question in this category is open).
- [R39] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R42] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R43] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Introduction)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R49] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- User administration)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

Golden Repo questions, conflicts and decisions:
- [R52] [BLOCKING] Question: Whether the story actor labels analyst, service coordinator and cash operations user are distinct roles or labels for Admin/User is not stated (source OQ-012).
- [R53] [BLOCKING] Question: How roles and assigned branches/sites are provisioned, and which host system provides serviced models, is unresolved (source OQ-002).

Decisions needed before coding (not blocking):
- [R54] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R55] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R56] Decision needed: Role mapping (GR-003, GR-005, GR-006, GR-010, GR-011, GR-014, GR-015, GR-016, GR-018 state part of it, but a BLOCKING question in this category is open).
- [R57] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R58] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R59] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R60] SQ-001. Confirm which API operations, request/response behavior, and error behavior (if any) are required to deliver the Admin access obligations; none are specified in the owned source evidence. (Data source is settled by GR-006, GR-007, GR-008, GR-009, GR-010, GR-018, GR-019)
- [R61] SQ-002. How should the out-of-scope boundary (Service Provider access and model-based device scoping) be reflected in acceptance, given it is stated only in narrative?
- [R62] SQ-003. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R63] SQ-004. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R64] RS-1. What acceptance behavior defines "open every analytics page ... without branch or site restriction" for the Admin role (for example, which pages are included and what unrestricted scope means for data shown)? — resolved by GR-003, GR-005, GR-006, GR-010, GR-011, GR-014, GR-015, GR-016, GR-018: GR-003: "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). GR-005: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. GR-006: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means
