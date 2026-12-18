# Golden Repo guidelines — As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable (feature 11678)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-003. "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-011. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap capability. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- GR-005. Activation approval is the ABS's choice (TDD:922): **none in R1**; an Admin's activation takes effect at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Configuration)_
- GR-007. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so the platform's `CONFIG_CHANGED` audit names the CI user; ci-service also writes an `audit_log` row with the before/after values. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`); `kbop_roles` is an audit snapshot. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-010. **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant` and `service_provider_model`. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-012. **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-013. Parameter history is the platform's configuration versions and its `CONFIG_CHANGED` audit records. _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-015. Activation needs no approval work item in R1; an Admin's activation takes effect at once (§16 Q35). _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-014. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) — **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` — The platform versions, validates against published ranges, previews, activates and audits (`CONFIG_CHANGED`) every change, so CI builds none of that _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-016. Settings — Platform Config Service (settings, rule parameters: preview, activate, audited by the platform); `cfg.*` assignments, recipients and schedules through ci-service's admin writes, audited with before/after JSON — — _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-020. An Admin can access the Admin section, including Settings. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-019. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. The settings activation operation in the OpenAPI contract checks the stored ci_role is admin, passes the acting user as actor to the Config Client, and writes audit_log with before/after values. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- GR-018. **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config Service (`CONFIG_CHANGED`, with actor and diff). `audit_log` records who and why: every admin write records before/after JSON in its own transaction, _(`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-021. `t1-norole` — 1 — No CI role — Refused with 403 `no_ci_role` _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
