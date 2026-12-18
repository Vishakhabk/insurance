## Functional Acceptance Criteria

Non-normative context: the feature title expresses the user-story goal of seeing cash and device data scoped to the user's region, branch or device, limited to what the user is entitled to. This is story context only and is not an acceptance obligation.

**Open Questions**
- [R1] acceptance:ASTRA-5784:1: • System shows the default view at region level and lets the user drill to branch and then device _(FR-001)_
- [R2] acceptance:ASTRA-5784:2: • System limits all panels to the user's role and assigned branches or serviced device models _(FR-002)_
- [R3] acceptance:ASTRA-5784:3: • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist _(FR-003)_
- [R4] acceptance:ASTRA-5784:4: • System recalculates every panel on the page when the selected scope changes _(FR-004)_
- [R5] acceptance:ASTRA-5784:6: • System shows a service provider with no assigned device models no device or location rows _(FR-006)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

Integration obligation (stated once here):
- [R6] acceptance:ASTRA-5784:5: • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources _(FR-005)_

**Open Questions**

## Business Logic and Data Acceptance Criteria

No additional source-backed items. The scoping and not-found rules are stated once under Functional Acceptance Criteria (acceptance:ASTRA-5784:2, acceptance:ASTRA-5784:3, acceptance:ASTRA-5784:6) and the data-source rule once under API and Integration Acceptance Criteria (acceptance:ASTRA-5784:5). No entities were extracted into the blueprint.

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R7] Source epic context: ASTRA-5780 "Scoped cash and device visibility" (id 430937).

| Source point | Parent | Covered in |
|---|---|---|
| acceptance:ASTRA-5784:1 | story:ASTRA-5784 | Functional Acceptance Criteria |
| acceptance:ASTRA-5784:2 | story:ASTRA-5784 | Functional Acceptance Criteria |
| acceptance:ASTRA-5784:3 | story:ASTRA-5784 | Functional Acceptance Criteria |
| acceptance:ASTRA-5784:4 | story:ASTRA-5784 | Functional Acceptance Criteria |
| acceptance:ASTRA-5784:5 | story:ASTRA-5784 | API and Integration Acceptance Criteria |
| acceptance:ASTRA-5784:6 | story:ASTRA-5784 | Functional Acceptance Criteria |

## Assumptions

- [R8] No other assumptions are source-backed.

## Notes

Not specified in the source.

## Golden Repo Statements

- [R9] GR-001. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R10] GR-002. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R11] GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R12] GR-004. No scope rows means no data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R13] GR-005. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R14] GR-006. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R15] GR-007. **No connection state.** Scope is a bind parameter, not a session variable or a per-connection table, so any connection pool or proxy works and read replicas can serve page reads (§16 Q36). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R16] GR-008. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, `ref.denomination`, the generic rows of `ref.error_code` and `fcst.model` hold no tenant data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-009. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R18] GR-013. See `personas-and-roles.md`. Service Provider model scoping is fail-closed. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-14 Role scoping (REQ-CI-ROLE-001–004))_
- [R19] GR-014. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R20] GR-015. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R21] GR-016. All other roles (Admin, User) are not model-scoped and see every device model. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R22] GR-018. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R23] GR-019. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R24] GR-020. Every page query joins the caller's scope view (§11). Service Provider users have device scope only and no rollup scope. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R25] GR-021. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R26] GR-022. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R27] GR-023. Drill-down and filters — `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R28] GR-024. Link/S4, through iQ — TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) — `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS — Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R29] GR-025. ESQ Cash Optimizer (CO) — ATM, CDM, recycler — `CashManagementDB` database per bank or cohort, on-prem — A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [R30] GR-026. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R31] GR-027. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R32] GR-028. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R33] GR-030. `t1-sp` — 1 — Service provider with two device models — Service-provider pages; no inventory _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R34] GR-031. `t1-sp-none` — 1 — Service provider with no models — A provider who sees nothing _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R35] GR-032. **Access:** CI users, roles, branch assignments, service-provider model grants. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- [R36] GR-033. **Reference:** locations (region → branch), devices, device models and bin profiles, denominations, error catalogue. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- [R37] GR-034. Roles & Access Control, Profile (`ROLE`, `PROF`) — `acc_*`, scope views — CI admin and KBOP token (§11) — Mock token issuer; `roles` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [R38] GR-035. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_
- [R39] GR-036. A UI spec's states table (loading, empty, error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 6. Frontend work)_

Related to this feature, not this feature's own source:
- [R40] GR-010. The ci-service API drill-level query parameter `level` takes region, branch or device (default region), with `locationId` as the parent location. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R41] GR-011. Tenant selection by header applies only to partner users and never widens granted tenants; FI users take tenant from the token. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R42] GR-012. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R43] GR-017. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R44] GR-029. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Decision checklist:
- [R45] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Role mapping: **Decision needed** (GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034 state part of it, but a BLOCKING question in this category is open).
- [R49] Loading and error states: settled by GR-036.
- [R50] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R52] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R53] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R54] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R55] `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- [R56] `products/cash-intelligence/data/device-health.md` (8. Device health (BAP-21, BAP-85))
- [R57] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)
- [R58] `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis > REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)
- [R59] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R60] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R61] `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)
- [R62] `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without an Overview widget or stated route)
- [R63] `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

Golden Repo questions, conflicts and decisions:
- [R64] [BLOCKING] Question: Open question: service provider scope is defined by device model in the requirement but linked per device in Link (§16 Q2); the scoping basis for providers is unresolved.
- [R65] Conflict: Service provider scope is specified by model in the requirement while the Link source links providers per device; the guidance itself flags this as a mismatch.
- [R66] Question: Architecture open questions (Q1–Q63) are recorded outside the delivered chunks; some may bear on scope enforcement and identity claims.
- [R67] [BLOCKING] Question: source OQ-002: which host system provides a Service Provider's serviced device models and how roles and assigned branches/sites are provisioned.
- [R68] [BLOCKING] Question: source OQ-029: whether carried scope applies to every page with a scope switcher and how it behaves on single-device-type pages, Branch Cash Positioning and branch-scoped Users.

Decisions needed before coding (not blocking):
- [R69] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R70] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R71] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R72] Decision needed: Role mapping (GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034 state part of it, but a BLOCKING question in this category is open).
- [R73] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R74] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R75] SQ-001. What are the behavioral acceptance criteria for this feature? None are supplied in the owned source evidence.
- [R76] SQ-002. Which scope dimensions (region, branch, device) are in scope for this feature, and how is entitlement determined? The feature title names them but no acceptance behavior is supplied.
- [R77] SQ-003. Confirm which API operations, if any, are required to deliver scoped cash and device data, and their request, response and error behavior. (Loading and error states is settled by GR-036)
- [R78] SQ-004. Confirm the integration expectations for ingested source data (Cash Optimizer/EJ and iQ) mentioned only as a technical consideration in the story.
- [R79] SQ-005. Confirm the expected behavior when a device or location is out of the caller's scope (the story narrative says it behaves as not found) and whether this is a required, testable obligation.
- [R80] SQ-006. Confirm whether scope may ever be influenced by a client parameter (the story narrative says it must not).

Open questions resolved by a verified Golden Repo statement:
- [R81] RS-1. Confirm the acceptance behavior for server-side scope enforcement by role, branch assignment and service-provider device models, which the story describes only as narrative. — resolved by GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034: GR-001: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). GR-002: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. GR-005: Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too).
