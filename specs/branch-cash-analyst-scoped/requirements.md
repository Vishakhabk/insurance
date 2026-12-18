## Functional Acceptance Criteria

Non-normative user-story context (not a requirement): a branch cash analyst wants scoped visibility of current cash inventory across region, branch and device in order to understand cash positions at a glance.

**Open Questions**
- [R1] acceptance:ASTRA-5767:1: • The fleet summary shows the total device count and the total cash in the fleet formatted as USD _(FR-001)_
- [R2] acceptance:ASTRA-5767:2: • A user can drill from region to branch to device using the scope switcher, with each level showing a count _(FR-002)_
- [R3] acceptance:ASTRA-5767:3: • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access _(FR-003)_
- [R4] acceptance:ASTRA-5767:4: • Selecting a table row drills into the corresponding device view _(FR-004)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

No blueprint apiOperations were extracted for this feature; no specific METHOD /path is asserted here.

**Open Questions**
- [R5] acceptance:ASTRA-5767:5: • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification _(FR-005)_
- [R6] acceptance:ASTRA-5767:6: • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources _(FR-006)_

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R7] feature:430580 — Feature "As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance" (state: New). Source epic: ASTRA-5756 "Scoped Cash Visibility and TCR Device Health Insight" (work item 430569). Selected work item IDs: 430566, 430567, 430569, 430580.
- [R8] Reference-only acceptance source points: none.
- [R9] Structural context acceptance source points: none.

- [R10] Behavioral acceptance source-point IDs: none.
- [R11] Reference-only acceptance source-point IDs: none.
- [R12] Structural context acceptance source-point IDs: none.
- [R13] Blueprint apiOperations: none. Blueprint entities: none.

- [R14] Parent story: story:ASTRA-5767
- [R15] Covered behavioral acceptance IDs: acceptance:ASTRA-5767:1, acceptance:ASTRA-5767:2, acceptance:ASTRA-5767:3, acceptance:ASTRA-5767:4, acceptance:ASTRA-5767:5, acceptance:ASTRA-5767:6

## Assumptions

- [R16] No behavior beyond the feature title and the user-story goal is assumed.

## Notes

- [R17] No Golden Repo guidance is restated as a requirement here; guidance is reference material for the specs artifact only.

## Golden Repo Statements

- [R18] GR-001. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R19] GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R20] GR-007. Total devices - count of all devices _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- [R21] GR-008. Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- [R22] GR-010. The guidance API contract defines GET /inventory/summary returning totalDevices and totalCash (Money) with asOf and appliedFilters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R23] GR-011. The guidance API contract defines GET /inventory/items listing items of the current drill level (region, branch, device) with cash, with level and locationId parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R24] GR-012. The guidance API contract defines GET /locations returning locations in the caller's scope with device counts by type. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [R25] GR-015. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R26] GR-017. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R27] GR-018. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R28] GR-019. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R29] GR-020. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R30] GR-021. At the branches level, a branch picker menu lists the selected region's branches; selecting one drills into its devices. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R31] GR-022. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R32] GR-023. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R33] GR-024. A User cannot access the Admin section or Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R34] GR-025. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- [R35] GR-002. The ci-service API expresses freshness of a current value as an AsOf object (at, basis live|last_eod); ATMs show the last approved EOD with its time. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R36] GR-003. Locations in the API carry a kind of region, branch or site, with device counts per type (atm, tcr, tcd). _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R37] GR-004. Money amounts are USD decimal strings with up to 4 decimals; the page formats them. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R38] GR-006. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R39] GR-009. Rows derived from configuration (`cash.device_projection`, `ops.device_rule_state`) record the `config_version` they were computed with, so a page can show and an auditor can trace which version produced a figure. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R40] GR-013. `Scope is never a client parameter. ci-service binds the session's user to the scope views (§11); a device or location outside the caller's scope answers 404, exactly like one that does not exist.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R41] GR-014. `Money is a decimal string (USD, up to 4 decimals); counts are integers; business dates are 'YYYY-MM-DD' in the branch's local business day; instants are UTC RFC 3339.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R42] GR-016. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R43] GR-026. The widget displays total cash across all devices, formatted as USD with no decimal places. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Overview - Current Inventory Widget)_

Decision checklist:
- [R44] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Data source: settled by GR-001, GR-010, GR-011, GR-012, GR-015, GR-017, GR-025.
- [R46] Display formatting: settled by GR-008, GR-001.
- [R47] Role mapping: settled by GR-023, GR-024.
- [R48] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R51] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R52] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R53] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R54] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R55] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R56] `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` (Introduction)
- [R57] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R58] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)

Golden Repo questions, conflicts and decisions:
- [R59] [BLOCKING] Question: How region/branch scope is derived for a user is open (host system for assigned branches unidentified; Q1, Q2, source OQ-002).

Decisions needed before coding (not blocking):
- [R60] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R61] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R62] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R63] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R64] SQ-001. What exact scoping rule determines which regions, branches and devices a branch cash analyst may see?
- [R65] SQ-002. Which behavioral acceptance criteria apply to the fleet summary, scope switcher drill-down, and scoped inventory figures for this story? None are listed as owned obligations.
- [R66] SQ-003. What presentation (layout, widgets, drill-down between region, branch and device) is expected for "at a glance" cash position visibility?
- [R67] SQ-004. Should the design-prompt screen descriptions (Dashboard, Current Inventory, Device Detail, Access Denied) be promoted to acceptance criteria? They are design prompt narrative, not behavioral acceptance.
- [R68] SQ-005. Which ci-service endpoint(s) serve scoped current inventory and the fleet summary?
- [R69] SQ-006. What defines "current" cash inventory (freshness basis, as-of time) for this feature?
- [R70] SQ-007. How is the user's authorized region/branch/device scope resolved and applied to inventory totals?
- [R71] SQ-008. Are there non-functional targets (freshness, performance, access control behavior) for this feature? None are stated in the owned source point.
- [R72] SQ-009. Are there performance, availability, accessibility, or security acceptance criteria for this story? None are provided.
- [R73] SQ-010. DEP-003 — Host system providing roles, assigned branches/sites and serviced device models — Unidentified (OQ-002) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R74] SQ-011. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R75] SQ-012. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (docs/architecture-context-pack.md) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R76] SQ-013. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R77] SQ-014. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R78] SQ-015. Roles & Access Control, Profile (ROLE, PROF) — acc_*, scope views — CI admin and KBOP token (§11) — Mock token issuer; roles seed _(Golden Repo: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R79] RS-1. Confirm whether currency formatting (USD, no decimals) and total-device/total-cash computation rules are required for this story; they are not stated as acceptance criteria here. — resolved by GR-008, GR-001: GR-008: Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals GR-001: cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4),
