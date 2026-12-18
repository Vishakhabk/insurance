# Feature: As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature lets a cash operations analyst analyze ATM usage and overstock by scope in order to target cash reduction and reallocation. The behavior is defined by the six behavioral acceptance obligations listed under Functional Requirements.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 38 verified Golden Repo statement(s) (GR-001 to GR-038).

## Scope

In scope are the behavioral obligations acceptance:ASTRA-5769:1 through acceptance:ASTRA-5769:6, stated once under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: cash operations analyst (named in the user story). This names the persona only; it does not establish permissions beyond what behavioral acceptance states.
- Authorization-scope behavior is covered by the normative obligation in Functional Requirements (see acceptance:ASTRA-5769:5).
No further source-backed actor or permission items.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-032. A User's analytics are scoped to their assigned branches/sites. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-033. A User can access all analytics pages (My institution navigation). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

Non-normative user-story context: the cash operations analyst wants to analyze ATM usage and overstock by scope in order to target cash reduction and reallocation. No behavioral acceptance supports further detail.

## UI Design & Interaction Contract

UI behaviors are stated once under Functional Requirements (acceptance:ASTRA-5769:1 through acceptance:ASTRA-5769:4). No additional source-backed UI items (layout, chart types, labels) are specified.
- • The ATM usage view includes ATM devices only and defaults to the regions view. _(FR-001; Source: acceptance:ASTRA-5769:1)_
- • Region and branch are selected through the scope switcher, each showing a count. _(FR-002; Source: acceptance:ASTRA-5769:2)_
- • Clicking an overstock table row drills into that device. _(FR-004; Source: acceptance:ASTRA-5769:4)_
- • Only data within the user's authorized scope is displayed. _(FR-005; Source: acceptance:ASTRA-5769:5)_
- • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications. _(FR-006; Source: acceptance:ASTRA-5769:6)_

From the Golden Repo:
- GR-001. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. The page includes ATM devices only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-008. The default view level is regions. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-009. Region and branch are selected via the scope switcher, each showing a count. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-010. The device level does not drill down further. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-011. All panels react to the selected scope. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-012. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-013. Columns are: Device, Type, Branch/Site, and Total Txns. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)_
- GR-025. A Device Type pill offers Both, ATMs Only, TCRs Only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-026. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-035. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-036. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-037. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

Related to this feature, not this feature's own source:
- GR-002. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-024. The scope switcher drills region to branch to device; clicking a table row drills to that device. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-038. Scope switcher drill-down Region → Branch → Device: shows the parent, the siblings and the next level, each with a count; device level does not drill further. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

## API Contract

The obligation about the API inventory is stated once under Functional Requirements (acceptance:ASTRA-5769:6).

From the Golden Repo:
- GR-016. The Golden Repo OpenAPI describes GET /overstock/summary, GET /overstock/chart and GET /overstock/flagged for Overstock Analysis, restricted to admin and user roles. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

## Business Logic & Rules

Business rules are stated once under Functional Requirements as acceptance:ASTRA-5769:1 through acceptance:ASTRA-5769:5. No additional source-backed rules.

From the Golden Repo:
- GR-014. Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. Both rates default to 5% on screen, minimum 0, step 0.25. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-04 Annual cost of excess cash (REQ-CI-OSA-002, -003))_
- GR-015. The cost-of-funds and insurance rates are only the **initial values** of the Overstock page inputs; an analyst's changes on that page are a what-if, not saved _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-017. Overstock summary uses device-level daily SOD and dispensed facts, excludes coin dispensers, and excludes and counts incomplete device-days. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-023. `REQ-CI-AUSE-001` — ATM Usage — ATM Usage - Drill-Down Navigation — `req-atm-usage.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-027. The chart and table respect the current scope, device type, and date range. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-028. Coin Dispensers are excluded from the analysis. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters)_
- GR-029. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-030. A 'Total Avg Discrepancy (Flagged)' card shows the summed average discrepancy (USD). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_
- GR-031. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics)_

Related to this feature, not this feature's own source:
- GR-022. Scope is bound server-side to the session user; out-of-scope devices or locations return 404. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_

## Data Model & Validation

From the Golden Repo:
- GR-003. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-004. cash.inventory_snapshot (tenant_id, device_id, business_date DATE, _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- GR-018. The overstock summary operation reads cash.device_daily_activity and cash.inventory_snapshot. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

## Functional Requirements

- [FR1] FR-001. • The ATM usage view includes ATM devices only and defaults to the regions view _(Source: acceptance:ASTRA-5769:1)_
- [FR2] FR-002. • Region and branch are selected through the scope switcher, each showing a count _(Source: acceptance:ASTRA-5769:2)_
- [FR3] FR-003. • Overstock analysis can be scoped by region, branch and device and filtered by type and date range _(Source: acceptance:ASTRA-5769:3)_
- [FR4] FR-004. • Clicking an overstock table row drills into that device _(Source: acceptance:ASTRA-5769:4)_
- [FR5] FR-005. • Only data within the user's authorized scope is displayed _(Source: acceptance:ASTRA-5769:5)_
- [FR6] FR-006. • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications _(Source: acceptance:ASTRA-5769:6)_
  - GR-019. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-020. ATM Usage — `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` — admin, user — AUSE-001…007 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-021. Overstock Analysis — `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` — admin, user — OSA-001…005 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-005. This is a navigation aid; the requirements themselves are in `projects/.../02-requirements/`. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Page and Widget Catalog)_
- GR-006. Identity and access architecture governs roles and scoping for CI. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/identity-and-access.md` — Introduction)_
- GR-034. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-003, GR-004, GR-016, GR-018, GR-019, GR-020, GR-021.
- Display formatting: **Decision needed** (GR-030, GR-037 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-036.
- Displayed content (which figures, how many rows, in what order): settled by GR-012.

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The ATM usage view includes ATM devices only and defaults to the regions view
**Verify:** • The ATM usage view includes ATM devices only and defaults to the regions view.

### Scenario 2: [FR-002] • Region and branch are selected through the scope switcher, each showing a count
**Verify:** • Region and branch are selected through the scope switcher, each showing a count.

### Scenario 3: [FR-003] • Overstock analysis can be scoped by region, branch and device and filtered by type and date range
**Verify:** • Overstock analysis can be scoped by region, branch and device and filtered by type and date range.

### Scenario 4: [FR-004] • Clicking an overstock table row drills into that device
**Verify:** • Clicking an overstock table row drills into that device.

### Scenario 5: [FR-005] • Only data within the user's authorized scope is displayed
**Verify:** • Only data within the user's authorized scope is displayed.

### Scenario 6: [FR-006] • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications
**Verify:** • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications.

```gherkin
Feature: As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation

  Scenario: FR-001 • The ATM usage view includes ATM devices only and defaults to the regions view
    Then • The ATM usage view includes ATM devices only and defaults to the regions view

  Scenario: FR-002 • Region and branch are selected through the scope switcher, each showing a count
    Then • Region and branch are selected through the scope switcher, each showing a count

  Scenario: FR-003 • Overstock analysis can be scoped by region, branch and device and filtered by type and date range
    Then • Overstock analysis can be scoped by region, branch and device and filtered by type and date range

  Scenario: FR-004 • Clicking an overstock table row drills into that device
    Then • Clicking an overstock table row drills into that device

  Scenario: FR-005 • Only data within the user's authorized scope is displayed
    Then • Only data within the user's authorized scope is displayed

  Scenario: FR-006 • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications
    Then • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5769:1 | Scenario 1 | Verify that • The ATM usage view includes ATM devices only and defaults to the regions view. |
| FR-002 | acceptance:ASTRA-5769:2 | Scenario 2 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-002. |
| FR-003 | acceptance:ASTRA-5769:3 | Scenario 3 | Verify that • Overstock analysis can be scoped by region, branch and device and filtered by type and date range. |
| FR-004 | acceptance:ASTRA-5769:4 | Scenario 4 | Verify that • Clicking an overstock table row drills into that device. |
| FR-005 | acceptance:ASTRA-5769:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| FR-006 | acceptance:ASTRA-5769:6 | Scenario 6 | Verify that • The API inventory lists the ATM usage and overstock endpoints with links to their approved OpenAPI specifications. |
| GR-001..GR-038 | 38 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question in guidance: whether overstock_lookback_days or the page date period drives the overstock flag. _(Golden Repo: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- OQ-002. Conflict: Guidance describes locations being selected via a location filter parameter (LocationId) and states scope is never a client parameter, whereas the backlog requires analysis scoped by region, branch and device through a scope switcher; guidance does not describe scope-switcher counts or a device scope parameter, so the mapping between UI scoping and API LocationId is unconfirmed. (unverified: quote is not in the cited chunk) _(Golden Repo: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-030, GR-037 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may use this analysis, and does the Service Provider navigation restriction apply? / Which roles may access the ATM usage and overstock pages?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which concrete METHOD /path operations constitute the "ATM usage and overstock endpoints" listed in the API inventory, and where are their approved OpenAPI specifications located?
- SQ-002. What freshness target applies to the analysis page (architecture Q5 is open)?
- SQ-003. What is the usage metric and the overstock definition/threshold to be displayed?

## Source References

- feature:430582 — feature: As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation
- story:ASTRA-5769 — story: As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation
- acceptance:ASTRA-5769:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5769:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5769:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5769:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5769:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5769:6 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 38 verdict(s) logged; changed: 2 statement(s) moved to related; 3 suggestion(s) dropped.
