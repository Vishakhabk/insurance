# Golden Repo guidelines — As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using (feature 11687)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-011. The ci-service OpenAPI contract defines GET /profile (getProfile) as the signed-in user's own read-only account details, roles admin and user, reading acc.app_user, acc.user_role and acc.user_location_access. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Profile)_
- GR-004. **Avatar**: the person's name is the alternative text. An avatar is never decorative. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-006. Sentence case everywhere except proper nouns and component names. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Copy)_
- GR-007. Tone tokens (`bg/danger/default`, `bg/warning/default`, `bg/success/default`, `bg/info/default`) encode **state**, never rank. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Emphasis, not hue)_
- GR-012. Profile — `GET /profile` (by the session's KBOP user id, not by email) — admin, user — PROF-001 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-001. Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- GR-009. The page looks up the current user by their signed-in email (case-insensitive). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_
- GR-008. It displays the user's avatar (initials), name, and role chip (Admin emphasized). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md` — REQ-CI-PROF-001 — Profile - View Own Account Details)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
