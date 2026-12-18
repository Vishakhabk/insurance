# Golden Repo guidelines — As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for (feature 11677)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-006. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. acc.v_user_device_scope (user_id, device_id) -- devices the user may see _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-004. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-005. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-007. A user with no `user_role` row gets no rows from any of them. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. No scope rows means no data. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-027. Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 4. Acceptance)_
- GR-012. Page queries join the views `acc.v_user_device_scope`, `acc.v_user_location_scope` and `acc.v_user_rollup_scope`, derived from these tables, on the caller's `user_id` (§11). _(`cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- GR-013. acc_app_user ||--o{ acc_user_location_access : "branch scope" _(`cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- GR-018. A User can access all analytics pages (My institution navigation). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-019. A User's analytics are scoped to their assigned branches/sites. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-022. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-026. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-023. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-025. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_
- GR-020. A User cannot access the Admin section or Settings. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-024. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-001. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`
