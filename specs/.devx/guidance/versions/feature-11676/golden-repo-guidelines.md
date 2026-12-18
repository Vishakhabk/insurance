# Golden Repo guidelines — As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution (feature 11676)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-005. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-006. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-002. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-013. Settings — — — Admin section; no route stated _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-021. Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`), _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Shell, every signed-in screen)_
- GR-001. **Admin** — All analytics pages ("My institution" navigation) and the Admin section including Settings. — Not restricted by branch/site; not model-scoped. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-007. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-008. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-009. partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-014. An Admin can access all analytics pages (My institution navigation). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-015. An Admin can access the Admin section, including Settings. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-016. An Admin's analytics are not restricted by branch/site. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-018. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
