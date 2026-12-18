# Golden Repo guidelines — As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to (feature 430941)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-002. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. A user with no `user_role` row gets no rows from any of them. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-005. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-006. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. All other roles (Admin, User) are not model-scoped and see every device model. _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-020. Every page query joins the caller's scope view (§11). Service Provider users have device scope only and no rollup scope. _(`products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-027. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-028. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-034. Roles & Access Control, Profile (`ROLE`, `PROF`) — `acc_*`, scope views — CI admin and KBOP token (§11) — Mock token issuer; `roles` seed _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-009. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-018. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. The device level does not drill down further. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-036. A UI spec's states table (loading, empty, error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 6. Frontend work)_
- GR-026. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. No scope rows means no data. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-007. **No connection state.** Scope is a bind parameter, not a session variable or a per-connection table, so any connection pool or proxy works and read replicas can serve page reads (§16 Q36). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`, `ref.denomination`, the generic rows of `ref.error_code` and `fcst.model` hold no tenant data. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-013. See `personas-and-roles.md`. Service Provider model scoping is fail-closed. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-14 Role scoping (REQ-CI-ROLE-001–004))_
- GR-014. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-015. If a Service Provider has no serviced models, they see no devices (fail-closed). _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-032. **Access:** CI users, roles, branch assignments, service-provider model grants. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-033. **Reference:** locations (region → branch), devices, device models and bin profiles, denominations, error catalogue. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-023. Drill-down and filters — `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-024. Link/S4, through iQ — TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) — `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS — Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) _(`products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-025. ESQ Cash Optimizer (CO) — ATM, CDM, recycler — `CashManagementDB` database per bank or cohort, on-prem — A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) _(`products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- GR-022. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(`products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-030. `t1-sp` — 1 — Service provider with two device models — Service-provider pages; no inventory _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-031. `t1-sp-none` — 1 — Service provider with no models — A provider who sees nothing _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-035. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/architecture-overview.md`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/data-processing-flow.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
