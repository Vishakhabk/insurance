# Feature: As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Covered obligations: acceptance:ASTRA-5784:1 through acceptance:ASTRA-5784:6.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 36 verified Golden Repo statement(s) (GR-001 to GR-036).

## Scope

In scope: the six behavioral acceptance obligations (acceptance:ASTRA-5784:1 to acceptance:ASTRA-5784:6), restated in Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: "a user" (from the structured user story).
- Behavioral acceptance also refers to "a service provider" (see acceptance:ASTRA-5784:6, stated under Functional Requirements).

From the Golden Repo:
- GR-001. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-002. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-005. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-006. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. All other roles (Admin, User) are not model-scoped and see every device model. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-020. Every page query joins the caller's scope view (§11). Service Provider users have device scope only and no rollup scope. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-027. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-028. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-034. Roles & Access Control, Profile (`ROLE`, `PROF`) — `acc_*`, scope views — CI admin and KBOP token (§11) — Mock token issuer; `roles` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- GR-017. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story context (non-normative): a user wants to see cash and device data scoped to their region, branch or device so that they only see what they are entitled to.

## UI Design & Interaction Contract

- • System shows the default view at region level and lets the user drill to branch and then device. _(FR-001; Source: acceptance:ASTRA-5784:1)_
- • System limits all panels to the user's role and assigned branches or serviced device models. _(FR-002; Source: acceptance:ASTRA-5784:2)_
- • System recalculates every panel on the page when the selected scope changes. _(FR-004; Source: acceptance:ASTRA-5784:4)_
- • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources. _(FR-005; Source: acceptance:ASTRA-5784:5)_
- • System shows a service provider with no assigned device models no device or location rows. _(FR-006; Source: acceptance:ASTRA-5784:6)_

From the Golden Repo:
- GR-009. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-018. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-036. A UI spec's states table (loading, empty, error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 6. Frontend work)_

## API Contract

From the Golden Repo:
- GR-026. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-010. The ci-service API drill-level query parameter `level` takes region, branch or device (default region), with `locationId` as the parent location. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-011. Tenant selection by header applies only to partner users and never widens granted tenants; FI users take tenant from the token. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Business rules are the behavioral obligations stated once under Functional Requirements (acceptance:ASTRA-5784:1 to acceptance:ASTRA-5784:6). No additional source-backed rules.

From the Golden Repo:
- GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. No scope rows means no data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-007. **No connection state.** Scope is a bind parameter, not a session variable or a per-connection table, so any connection pool or proxy works and read replicas can serve page reads (§16 Q36). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, `ref.denomination`, the generic rows of `ref.error_code` and `fcst.model` hold no tenant data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-013. See `personas-and-roles.md`. Service Provider model scoping is fail-closed. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-14 Role scoping (REQ-CI-ROLE-001–004))_
- GR-014. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-015. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Related to this feature, not this feature's own source:
- GR-012. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Data Model & Validation

From the Golden Repo:
- GR-032. **Access:** CI users, roles, branch assignments, service-provider model grants. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-033. **Reference:** locations (region → branch), devices, device models and bin profiles, denominations, error catalogue. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_

## Functional Requirements

- [FR1] FR-001. • System shows the default view at region level and lets the user drill to branch and then device _(Source: acceptance:ASTRA-5784:1)_
  - GR-023. Drill-down and filters — `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System limits all panels to the user's role and assigned branches or serviced device models _(Source: acceptance:ASTRA-5784:2)_
- [FR3] FR-003. • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist _(Source: acceptance:ASTRA-5784:3)_
  - GR-021. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • System recalculates every panel on the page when the selected scope changes _(Source: acceptance:ASTRA-5784:4)_
- [FR5] FR-005. • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources _(Source: acceptance:ASTRA-5784:5)_
  - GR-024. Link/S4, through iQ — TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) — `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS — Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
  - GR-025. ESQ Cash Optimizer (CO) — ATM, CDM, recycler — `CashManagementDB` database per bank or cohort, on-prem — A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [FR6] FR-006. • System shows a service provider with no assigned device models no device or location rows _(Source: acceptance:ASTRA-5784:6)_
  - GR-022. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-030. `t1-sp` — 1 — Service provider with two device models — Service-provider pages; no inventory _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-031. `t1-sp-none` — 1 — Service provider with no models — A provider who sees nothing _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-035. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_

Related to this feature, not this feature's own source:
- GR-029. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: settled by GR-036.
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- `products/cash-intelligence/data/device-health.md` (8. Device health (BAP-21, BAP-85))
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis > REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without an Overview widget or stated route)
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System shows the default view at region level and lets the user drill to branch and then device
**Verify:** • System shows the default view at region level and lets the user drill to branch and then device.

### Scenario 2: [FR-002] • System limits all panels to the user's role and assigned branches or serviced device models
**Verify:** • System limits all panels to the user's role and assigned branches or serviced device models.

### Scenario 3: [FR-003] • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist
**Verify:** • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist.

### Scenario 4: [FR-004] • System recalculates every panel on the page when the selected scope changes
**Verify:** • System recalculates every panel on the page when the selected scope changes.

### Scenario 5: [FR-005] • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources
**Verify:** • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources.

### Scenario 6: [FR-006] • System shows a service provider with no assigned device models no device or location rows
**Verify:** • System shows a service provider with no assigned device models no device or location rows.

```gherkin
Feature: As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to

  Scenario: FR-001 • System shows the default view at region level and lets the user drill to branch and then device
    Then • System shows the default view at region level and lets the user drill to branch and then device

  Scenario: FR-002 • System limits all panels to the user's role and assigned branches or serviced device models
    Then • System limits all panels to the user's role and assigned branches or serviced device models

  Scenario: FR-003 • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist
    Then • System answers a request for a device or location outside the user's scope as not found, identical to one that does not exist

  Scenario: FR-004 • System recalculates every panel on the page when the selected scope changes
    Then • System recalculates every panel on the page when the selected scope changes

  Scenario: FR-005 • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources
    Then • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources

  Scenario: FR-006 • System shows a service provider with no assigned device models no device or location rows
    Then • System shows a service provider with no assigned device models no device or location rows
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5784:1 | Scenario 1 | Verify that • System shows the default view at region level and lets the user drill to branch and then device. |
| FR-002 | acceptance:ASTRA-5784:2 | Scenario 2 | Verify that • System limits all panels to the user's role and assigned branches or serviced device models. |
| FR-003 | acceptance:ASTRA-5784:3 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5784:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:ASTRA-5784:5 | Scenario 5 | Verify that • System builds scoped views from data ingested from Cash Optimizer/EJ and iQ sources. |
| FR-006 | acceptance:ASTRA-5784:6 | Scenario 6 | Verify that • System shows a service provider with no assigned device models no device or location rows. |
| GR-001..GR-036 | 36 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question: service provider scope is defined by device model in the requirement but linked per device in Link (§16 Q2); the scoping basis for providers is unresolved. _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- OQ-002. Conflict: Service provider scope is specified by model in the requirement while the Link source links providers per device; the guidance itself flags this as a mismatch. _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- OQ-003. Question: Architecture open questions (Q1–Q63) are recorded outside the delivered chunks; some may bear on scope enforcement and identity claims. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Architecture questions)_
- OQ-004. [BLOCKING] Question: source OQ-002: which host system provides a Service Provider's serviced device models and how roles and assigned branches/sites are provisioned. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: source OQ-029: whether carried scope applies to every page with a scope switcher and how it behaves on single-device-type pages, Branch Cash Positioning and branch-scoped Users. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Confirm the precise "not found" behavior for out-of-scope devices or locations (response form, status, error content); the story states it only as narrative. (GR-036 settle this category but do not mention "precise")
- SQ-002. Confirm which application types apply; none are user-selected.
- SQ-003. Confirm whether the story's technical consideration about ingesting source data from Cash Optimizer/EJ and iQ is a requirement of this feature or background context only.
- SQ-004. Does a selected scope carry across pages, and how does it interact with pages limited to one device type?

Resolved by a verified Golden Repo statement:
- RS-1. Confirm the exact role, branch-assignment and service-provider device-model rules that determine a user's scope; the story states them only as narrative. — resolved by GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034: GR-001: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). GR-002: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. GR-005: Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too).
- RS-2. Which roles besides "user" and "service provider" exist for this feature, and what permissions does each have? — resolved by GR-001, GR-002, GR-005, GR-006, GR-016, GR-020, GR-027, GR-028, GR-034: GR-001: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). GR-002: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. GR-005: Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too).

## Source References

- feature:430941 — feature: As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to
- story:ASTRA-5784 — story: As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to
- acceptance:ASTRA-5784:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5784:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5784:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5784:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5784:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5784:6 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 49 verdict(s) logged; changed: 2 statement(s) moved to related; 1 blocking item(s) made non-blocking; 1 settled decision(s) reopened; 6 suggestion(s) dropped; 2 wrong citation(s) dropped.
