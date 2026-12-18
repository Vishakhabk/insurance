## Functional Acceptance Criteria

Non-normative context (feature title only): a Device Type selector on the Current Device Inventory page so that a cash operations user can focus on ATMs, TCRs or both at every drill level. This is user-story context, not a verified behavior.

**Open Questions**
- [R1] acceptance:AWSQA18122-27:2: • Both is selected by default when the page loads _(FR-002)_
- [R2] acceptance:AWSQA18122-27:3: • Selecting ATMs Only shows only ATM inventory at the current drill level _(FR-003)_
- [R3] acceptance:AWSQA18122-27:4: • Selecting TCRs Only shows only TCR inventory at the current drill level _(FR-004)_
- [R4] acceptance:AWSQA18122-27:5: • The selected device type filter stays applied when the user drills to the region, branch and device levels _(FR-005)_

## UI Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-27:1: • Device Type pill selector shows the options Both, ATMs Only and TCRs Only _(FR-001)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] Selected work item IDs: 11620, 11646. Source epic: 11620, Cash Intelligence Dashboard and Widget Navigation (external ID AWSQA18122-1).

- [R7] Parent story: story:AWSQA18122-27 (Story ID 11646).
- [R8] acceptance:AWSQA18122-27:1 → UI Acceptance Criteria.
- [R9] acceptance:AWSQA18122-27:2, acceptance:AWSQA18122-27:3, acceptance:AWSQA18122-27:4, acceptance:AWSQA18122-27:5 → Functional Acceptance Criteria.

## Assumptions

Not specified in the source.

## Notes

- [R10] Golden Repo guidance was provided as reference material only and is not stated here as requirements.

## Golden Repo Statements

- [R11] GR-001. `REQ-CI-CDI-005` — Current Device Inventory — Current Device Inventory - Filter by Device Type — `req-current-device-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R12] GR-007. device_family VARCHAR(8), -- atm | tcr | coin | vault _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R13] GR-008. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R14] GR-012. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R15] GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R16] GR-014. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R17] GR-015. A Device Type pill selector offers: Both (default), ATMs Only, TCRs Only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- [R18] GR-016. The filter applies at all drill levels. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- [R19] GR-017. Coin Dispensers are always excluded as standalone entries. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- [R20] GR-018. The default view level is regions. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R21] GR-019. The device level does not drill down further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R22] GR-020. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R23] GR-021. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

Related to this feature, not this feature's own source:
- [R24] GR-002. The guidance OpenAPI specification describes GET /inventory/summary for Current Device Inventory, tied to REQ-CI-CDI-001 and REQ-CI-CDI-005, taking a DeviceType parameter and returning totalDevices, totalCash, asOf and appliedFilters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R25] GR-003. The guidance OpenAPI specification describes GET /inventory/items, which lists items of the current drill level (regions, branches/sites or devices) and takes Level, LocationId, DeviceType, Search, Sort, Cursor and Limit parameters, tied to REQ-CI-CDI-005 among others. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R26] GR-004. The guidance OpenAPI specification describes GET /inventory/denominations, which returns the denomination breakdown of the current level for chart and tooltip and takes TenantSelect, LocationId and DeviceType parameters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R27] GR-005. The OpenAPI guidance defines a deviceType query parameter (enum both, atm, tcr; default both) for the Device Type pill; the parameter is guidance reference and no operation path is admitted in the blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R28] GR-006. The level query parameter (region, branch, device; default region) and locationId define the drill levels at which the device type filter would apply. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R29] GR-009. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R30] GR-010. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R31] GR-011. device_family VARCHAR(8), -- atm | tcr | coin _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

Decision checklist:
- [R32] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Data source: settled by GR-007, GR-012, GR-013.
- [R34] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` (Appendix A — Data lineage register > ref).
- [R36] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R38] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R40] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R47] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

Golden Repo questions, conflicts and decisions:
- [R49] [BLOCKING] Question: Open question source OQ-016: whether the Current Device Inventory summary cards follow the Device Type filter is unresolved in the guidance.

Decisions needed before coding (not blocking):
- [R50] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: Does the selected device type persist as the user drills down between levels?
- [R51] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R52] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R53] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R54] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R55] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R56] SQ-001. Which device-type options does the selector offer, and what is its default selection?
- [R57] SQ-002. What is the placement, control type and labelling of the Device Type selector?
- [R58] SQ-003. What behavior is required of the chart and lists when a pill is selected, and what visual or interaction requirements apply to the pill selector? No behavioral acceptance supports these.
- [R59] SQ-004. How should coin dispensers be treated under each Device Type selection? No behavioral acceptance covers this.
- [R60] SQ-005. What business rules define how ATMs, TCRs and any linked or unlinked coin devices are classified under each selector option? No behavioral acceptance supports a definition.
