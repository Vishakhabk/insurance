# Feature: As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Scoped visibility of current cash inventory across region, branch and device for a branch cash analyst. The normative behavior is the six behavioral acceptance obligations listed under Functional Requirements.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 26 verified Golden Repo statement(s) (GR-001 to GR-026).

## Scope

Non-normative narrative context only (story description, not behavioral acceptance): a fleet summary of total devices and total cash in USD, a scope switcher drilling region to branch to device, and inventory figures limited to the signed-in user's authorized data.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the structured user story): branch cash analyst. This does not establish permissions.
- Authorization scoping of figures is stated only in acceptance:ASTRA-5767:3 (see Functional Requirements).
- No other source-backed actors or permissions.

From the Golden Repo:
- GR-023. A User's analytics are scoped to their assigned branches/sites. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-024. A User cannot access the Admin section or Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

User-story context (non-normative): scoped visibility of current cash inventory across region, branch and device so the analyst can understand cash positions at a glance.

## UI Design & Interaction Contract

- • The fleet summary shows the total device count and the total cash in the fleet formatted as USD. _(FR-001; Source: acceptance:ASTRA-5767:1)_
- • Selecting a table row drills into the corresponding device view. _(FR-004; Source: acceptance:ASTRA-5767:4)_
- • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification. _(FR-005; Source: acceptance:ASTRA-5767:5)_

From the Golden Repo:
- GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. Total devices - count of all devices _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- GR-008. Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- GR-018. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-021. At the branches level, a branch picker menu lists the selected region's branches; selecting one drills into its devices. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-022. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_

Related to this feature, not this feature's own source:
- GR-006. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-026. The widget displays total cash across all devices, formatted as USD with no decimal places. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Overview - Current Inventory Widget)_

## API Contract

No admitted blueprint apiOperations were extracted for this feature. The API inventory obligations are stated under Functional Requirements (acceptance:ASTRA-5767:5, acceptance:ASTRA-5767:6).

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-002. The ci-service API expresses freshness of a current value as an AsOf object (at, basis live|last_eod); ATMs show the last approved EOD with its time. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-003. Locations in the API carry a kind of region, branch or site, with device counts per type (atm, tcr, tcd). _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-004. Money amounts are USD decimal strings with up to 4 decimals; the page formats them. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-016. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Business rules are the behavioral obligations under Functional Requirements. No additional source-backed items.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-013. `Scope is never a client parameter. ci-service binds the session's user to the scope views (§11); a device or location outside the caller's scope answers 404, exactly like one that does not exist.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Data Model & Validation

From the Golden Repo:
- GR-001. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-025. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- GR-009. Rows derived from configuration (`cash.device_projection`, `ops.device_rule_state`) record the `config_version` they were computed with, so a page can show and an auditor can trace which version produced a figure. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-014. `Money is a decimal string (USD, up to 4 decimals); counts are integers; business dates are 'YYYY-MM-DD' in the branch's local business day; instants are UTC RFC 3339.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Functional Requirements

- [FR1] FR-001. • The fleet summary shows the total device count and the total cash in the fleet formatted as USD _(Source: acceptance:ASTRA-5767:1)_
  - GR-010. The guidance API contract defines GET /inventory/summary returning totalDevices and totalCash (Money) with asOf and appliedFilters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [FR2] FR-002. • A user can drill from region to branch to device using the scope switcher, with each level showing a count _(Source: acceptance:ASTRA-5767:2)_
  - GR-011. The guidance API contract defines GET /inventory/items listing items of the current drill level (region, branch, device) with cash, with level and locationId parameters. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
  - GR-012. The guidance API contract defines GET /locations returning locations in the caller's scope with device counts by type. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- [FR3] FR-003. • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access _(Source: acceptance:ASTRA-5767:3)_
- [FR4] FR-004. • Selecting a table row drills into the corresponding device view _(Source: acceptance:ASTRA-5767:4)_
- [FR5] FR-005. • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification _(Source: acceptance:ASTRA-5767:5)_
  - GR-015. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR6] FR-006. • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources _(Source: acceptance:ASTRA-5767:6)_
  - GR-017. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-010, GR-011, GR-012, GR-015, GR-017, GR-025.
- Display formatting: settled by GR-008, GR-001.
- Role mapping: settled by GR-023, GR-024.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` (Introduction)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The fleet summary shows the total device count and the total cash in the fleet formatted as USD
**Verify:** • The fleet summary shows the total device count and the total cash in the fleet formatted as USD.

### Scenario 2: [FR-002] • A user can drill from region to branch to device using the scope switcher, with each level showing a count
**Verify:** • A user can drill from region to branch to device using the scope switcher, with each level showing a count.

### Scenario 3: [FR-003] • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access
**Verify:** • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access.

### Scenario 4: [FR-004] • Selecting a table row drills into the corresponding device view
**Verify:** • Selecting a table row drills into the corresponding device view.

### Scenario 5: [FR-005] • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification
**Verify:** • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification.

### Scenario 6: [FR-006] • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources
**Verify:** • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources.

```gherkin
Feature: As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance

  Scenario: FR-001 • The fleet summary shows the total device count and the total cash in the fleet formatted as USD
    Then • The fleet summary shows the total device count and the total cash in the fleet formatted as USD

  Scenario: FR-002 • A user can drill from region to branch to device using the scope switcher, with each level showing a count
    Then • A user can drill from region to branch to device using the scope switcher, with each level showing a count

  Scenario: FR-003 • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access
    Then • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access

  Scenario: FR-004 • Selecting a table row drills into the corresponding device view
    Then • Selecting a table row drills into the corresponding device view

  Scenario: FR-005 • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification
    Then • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification

  Scenario: FR-006 • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources
    Then • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5767:1 | Scenario 1 | Verify that • The fleet summary shows the total device count and the total cash in the fleet formatted as USD. |
| FR-002 | acceptance:ASTRA-5767:2 | Scenario 2 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-002. |
| FR-003 | acceptance:ASTRA-5767:3 | Scenario 3 | Verify that • Inventory figures include only the regions, branches and devices the signed-in user is authorized to access. |
| FR-004 | acceptance:ASTRA-5767:4 | Scenario 4 | Verify that • Selecting a table row drills into the corresponding device view. |
| FR-005 | acceptance:ASTRA-5767:5 | Scenario 5 | Verify that • The API inventory lists the scoped inventory endpoint and links to its approved OpenAPI specification. |
| FR-006 | acceptance:ASTRA-5767:6 | Scenario 6 | Verify that • The API inventory and linked specifications are provided for the applicable areas including session and tenant access, reference data, dashboard, inventory, historical EOD, replenishment, ATM usage, cash orders, overstock, branch positioning, TCR health and usage, settings, profile, exports and events, using the approved API and OpenAPI sources. |
| GR-001..GR-026 | 26 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: How region/branch scope is derived for a user is open (host system for assigned branches unidentified; Q1, Q2, source OQ-002). _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which ci-service API endpoint(s) serve the fleet summary and scoped inventory, and what are their request, response and error behaviors?
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What behavioral acceptance criteria define "scoped visibility of current cash inventory" (what is displayed, at which levels of region/branch/device)?
- SQ-002. What freshness/performance expectations apply to "at a glance" viewing?
- SQ-003. Which regions, branches and devices does an authorized user see, and how is the access scope resolved and enforced? Story narrative only states figures reflect authorized data.
- SQ-004. What behavior applies when scope cannot be determined (for example fail-closed or an access-denied state)? The design prompt describes this but it is not backed by a behavioral acceptance obligation for this story.
- SQ-005. What are the loading, empty and error states for the fleet summary and inventory views?
- SQ-006. What are the exact scope switcher and drill-down behaviors, and do counts appear at each level?
- SQ-007. DEP-003 — Host system providing roles, assigned branches/sites and serviced device models — Unidentified (OQ-002) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-008. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-009. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (docs/architecture-context-pack.md) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-010. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-011. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-012. Roles & Access Control, Profile (ROLE, PROF) — acc_*, scope views — CI admin and KBOP token (§11) — Mock token issuer; roles seed _(Golden Repo: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs; not selected by the model)_

## Source References

- feature:430580 — feature: As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance
- story:ASTRA-5767 — story: As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance
- acceptance:ASTRA-5767:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5767:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5767:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5767:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5767:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5767:6 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 23 verdict(s) logged; changed: 2 statement(s) moved to related.
