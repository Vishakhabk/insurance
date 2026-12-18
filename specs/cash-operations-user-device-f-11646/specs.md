# Feature: As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This specification fragment covers feature:11646: a Device Type selector on the Current Device Inventory page so that a cash operations user can focus on ATMs, TCRs or both at every drill level. The selector's behavior is therefore not detailed here, and all behavioral decisions are recorded as Open Questions.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 21 verified Golden Repo statement(s) (GR-001 to GR-021).

## Scope

In scope: the Device Type pill selector on the Current Device Inventory page and the persistence of its selection across region, branch and device drill levels, as defined by the behavioral acceptance obligations listed in Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Cash operations user.

## Feature Development Intent

Non-normative user-story context taken from the feature title: a cash operations user wants a Device Type selector on the Current Device Inventory page so that they can focus on ATMs, TCRs or both at every drill level. No behavioral acceptance is attached to this feature, so this intent is not decomposed into verified requirements.

## UI Design & Interaction Contract

- • Device Type pill selector shows the options Both, ATMs Only and TCRs Only. _(FR-001; Source: acceptance:AWSQA18122-27:1)_
- • Both is selected by default when the page loads. _(FR-002; Source: acceptance:AWSQA18122-27:2)_
- • Selecting ATMs Only shows only ATM inventory at the current drill level. _(FR-003; Source: acceptance:AWSQA18122-27:3)_
- • Selecting TCRs Only shows only TCR inventory at the current drill level. _(FR-004; Source: acceptance:AWSQA18122-27:4)_
- • The selected device type filter stays applied when the user drills to the region, branch and device levels. _(FR-005; Source: acceptance:AWSQA18122-27:5)_

From the Golden Repo:
- GR-014. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-019. The device level does not drill down further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-021. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-002. The guidance OpenAPI specification describes GET /inventory/summary for Current Device Inventory, tied to REQ-CI-CDI-001 and REQ-CI-CDI-005, taking a DeviceType parameter and returning totalDevices, totalCash, asOf and appliedFilters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-003. The guidance OpenAPI specification describes GET /inventory/items, which lists items of the current drill level (regions, branches/sites or devices) and takes Level, LocationId, DeviceType, Search, Sort, Cursor and Limit parameters, tied to REQ-CI-CDI-005 among others. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-004. The guidance OpenAPI specification describes GET /inventory/denominations, which returns the denomination breakdown of the current level for chart and tooltip and takes TenantSelect, LocationId and DeviceType parameters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-005. The OpenAPI guidance defines a deviceType query parameter (enum both, atm, tcr; default both) for the Device Type pill; the parameter is guidance reference and no operation path is admitted in the blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-006. The level query parameter (region, branch, device; default region) and locationId define the drill levels at which the device type filter would apply. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-001. `REQ-CI-CDI-005` — Current Device Inventory — Current Device Inventory - Filter by Device Type — `req-current-device-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-017. Coin Dispensers are always excluded as standalone entries. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_

Related to this feature, not this feature's own source:
- GR-009. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- GR-010. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

## Data Model & Validation

From the Golden Repo:
- GR-007. device_family VARCHAR(8), -- atm | tcr | coin | vault _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-012. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_

Related to this feature, not this feature's own source:
- GR-011. device_family VARCHAR(8), -- atm | tcr | coin _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

## Functional Requirements

- [FR1] FR-001. • Device Type pill selector shows the options Both, ATMs Only and TCRs Only _(Source: acceptance:AWSQA18122-27:1)_
  - GR-015. A Device Type pill selector offers: Both (default), ATMs Only, TCRs Only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- [FR2] FR-002. • Both is selected by default when the page loads _(Source: acceptance:AWSQA18122-27:2)_
- [FR3] FR-003. • Selecting ATMs Only shows only ATM inventory at the current drill level _(Source: acceptance:AWSQA18122-27:3)_
- [FR4] FR-004. • Selecting TCRs Only shows only TCR inventory at the current drill level _(Source: acceptance:AWSQA18122-27:4)_
- [FR5] FR-005. • The selected device type filter stays applied when the user drills to the region, branch and device levels _(Source: acceptance:AWSQA18122-27:5)_
  - GR-016. The filter applies at all drill levels. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
  - GR-018. The default view level is regions. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-007, GR-012, GR-013.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` (Appendix A — Data lineage register > ref).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • Device Type pill selector shows the options Both, ATMs Only and TCRs Only
**Verify:** • Device Type pill selector shows the options Both, ATMs Only and TCRs Only.

### Scenario 2: [FR-002] • Both is selected by default when the page loads
**Verify:** • Both is selected by default when the page loads.

### Scenario 3: [FR-003] • Selecting ATMs Only shows only ATM inventory at the current drill level
**Verify:** • Selecting ATMs Only shows only ATM inventory at the current drill level.

### Scenario 4: [FR-004] • Selecting TCRs Only shows only TCR inventory at the current drill level
**Verify:** • Selecting TCRs Only shows only TCR inventory at the current drill level.

### Scenario 5: [FR-005] • The selected device type filter stays applied when the user drills to the region, branch and device levels
**Verify:** • The selected device type filter stays applied when the user drills to the region, branch and device levels.

```gherkin
Feature: As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level

  Scenario: FR-001 • Device Type pill selector shows the options Both, ATMs Only and TCRs Only
    Then • Device Type pill selector shows the options Both, ATMs Only and TCRs Only

  Scenario: FR-002 • Both is selected by default when the page loads
    Then • Both is selected by default when the page loads

  Scenario: FR-003 • Selecting ATMs Only shows only ATM inventory at the current drill level
    Then • Selecting ATMs Only shows only ATM inventory at the current drill level

  Scenario: FR-004 • Selecting TCRs Only shows only TCR inventory at the current drill level
    Then • Selecting TCRs Only shows only TCR inventory at the current drill level

  Scenario: FR-005 • The selected device type filter stays applied when the user drills to the region, branch and device levels
    Then • The selected device type filter stays applied when the user drills to the region, branch and device levels
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-27:1 | Scenario 1 | Verify that • Device Type pill selector shows the options Both, ATMs Only and TCRs Only. |
| FR-002 | acceptance:AWSQA18122-27:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-27:3 | Scenario 3 | Verify that • Selecting ATMs Only shows only ATM inventory at the current drill level. |
| FR-004 | acceptance:AWSQA18122-27:4 | Scenario 4 | Verify that • Selecting TCRs Only shows only TCR inventory at the current drill level. |
| FR-005 | acceptance:AWSQA18122-27:5 | Scenario 5 | Verify that • The selected device type filter stays applied when the user drills to the region, branch and device levels. |
| GR-001..GR-021 | 21 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question source OQ-016: whether the Current Device Inventory summary cards follow the Device Type filter is unresolved in the guidance. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory; `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: Does the Device Type selection apply to the summary cards as well as to the drill-down list and denomination breakdown at every drill level, and does the selection persist when drilling between levels?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may use the selector, and are any permissions or scoping rules specific to it?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Where on the Current Device Inventory page is the selector placed, and how is it labeled?
- SQ-002. Under TCRs Only, should coin dispensers linked to a TCR continue to roll into that TCR ("(+ coins)"), and how should unlinked coin cash be treated under ATMs Only and TCRs Only?
- SQ-003. Is TCD to be included under the TCRs Only option? The guidance records the TCD definition as unresolved (OQ-003).
- SQ-004. Which API operation serves the Current Device Inventory page, and is the `deviceType` query parameter the intended mechanism for the Device Type filter?

## Source References

- feature:11646 — feature: As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level
- story:AWSQA18122-27 — story: As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level
- acceptance:AWSQA18122-27:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-27:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-27:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-27:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-27:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 22 verdict(s) logged; changed: 1 statement(s) moved to related; 1 resolved question(s) reopened; 5 suggestion(s) dropped.
