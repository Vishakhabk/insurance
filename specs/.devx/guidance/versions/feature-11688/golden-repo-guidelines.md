# Golden Repo guidelines — As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them (feature 11688)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-006. Cash order (scheduled / unscheduled); service record (maintenance type, service date, technician name, notes, uploaded file); maintenance alert (initial and recurring reminder); error occurrence (message, date/time, downtime, severity, code); branch vault (total, minimum); user (email, name, phone, role, assigned branches/sites, serviced device models for Service Providers). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Operational records named)_
- GR-005. Profile — — — Read-only; no route stated _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without a Dashboard widget or stated route)_
- GR-008. `Read-only` and `Disabled` are not interchangeable. Read-only keeps the value selectable and copyable; Disabled removes interaction entirely. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- GR-013. When no matching user is found, an 'No profile information available' empty state is shown. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-020. Bind the semantic layer, never a primitive. Never invent a token or a component; stop and ask. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-021. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-014. The ci-service API exposes a read-only getProfile operation (GET /profile) returning the signed-in user's own account details, readable by the admin and user roles. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-009. CI micro-frontend — KBOP shell — Pages — Through ci-service only _(`cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-012. The page looks up the current user by their signed-in email (case-insensitive). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-007. **Character set** — `utf8mb4` with `utf8mb4_0900_ai_ci` (case-insensitive email lookup works natively) _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-016. The profile operation reads acc.app_user, acc.user_role and acc.user_location_access. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-018. Personal data note: user name, email and phone, and technician name, are personal-data fields. _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-010. It shows read-only Email, Phone, Role, and Branches/Sites fields. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-011. The page is fully read-only, with no edit controls. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-015. `Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11). 'phone' is a CI-owned optional field (§16 Q25).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
