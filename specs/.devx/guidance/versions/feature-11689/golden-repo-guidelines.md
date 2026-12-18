# Golden Repo guidelines — As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view (feature 11689)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-007. The Golden Repo service API describes GET /profile (operationId getProfile) as the signed-in user's read-only account details, reading acc.app_user, acc.user_role and acc.user_location_access. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-009. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. Locations: the locations of visible devices and the user's assigned branches/sites, each with its **ancestor regions** (so a page can label a device's region for a service provider too). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-022. `t1-enterprise` — 1 — User with enterprise access — A user who sees the whole tenant _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-023. `t1-scoped` — 1 — User with assigned branches — Scope: sees only those branches' devices and locations _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-013. Profile — — — Read-only; no route stated _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-017. When no matching user is found, an 'No profile information available' empty state is shown. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-019. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-003. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-004. Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-008. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-012. D-B2 — §11 — An assigned region grants its branches and sites — §11 says "assigned branches/sites"; regions are assigned in practice _(`cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` — DDL deviations register)_
- GR-011. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_
- GR-021. Branch / Site — name; region; geolocation (implied by map marker); vault total; vault minimum; forecast availability; cash share discrepancy; flags — `REQ-CI-AUSE-003`, `REQ-CI-COM-006`, `REQ-CI-BCP-003` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-014. Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-015. The page is fully read-only, with no edit controls. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
