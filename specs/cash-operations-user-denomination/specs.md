# Feature: As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 29 verified Golden Repo statement(s) (GR-001 to GR-029).

## Scope

In scope are the seven behavioral acceptance obligations (acceptance:AWSQA18122-25:1 through acceptance:AWSQA18122-25:7), stated under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the user-story title only): "cash operations user". This names the persona only and does not establish permissions or behaviors.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-004. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): the cash operations user wants to see the dollar breakdown of cash by denomination via a stacked bar chart on the Current Device Inventory page.

## UI Design & Interaction Contract

UI behavior is limited to the acceptance obligations stated once under Functional Requirements (acceptance:AWSQA18122-25:1 through acceptance:AWSQA18122-25:7); they are not restated here.
- • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars. _(FR-001; Source: acceptance:AWSQA18122-25:1)_
- • Legend shows only denominations that have a non-zero presence in the current data. _(FR-004; Source: acceptance:AWSQA18122-25:4)_
- • Clicking a bar does not drill down or change the current level. _(FR-005; Source: acceptance:AWSQA18122-25:5)_
- • Caption reads 'Use the navigation above to drill down' at region and branch levels. _(FR-006; Source: acceptance:AWSQA18122-25:6)_
- • Caption reads 'Each bar shows denomination breakdown for a device' at device level. _(FR-007; Source: acceptance:AWSQA18122-25:7)_

From the Golden Repo:
- GR-006. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-017. Drill-down is performed using the breadcrumb navigation: clicking a breadcrumb link or its down-arrow opens a picker menu. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- GR-023. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-028. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-029. `bg/secondary/default` and `bg/tertiary/default` and are for accents, tags, charts and marketing surfaces. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Emphasis words are not colour words)_

Related to this feature, not this feature's own source:
- GR-021. Current device inventory — `/inventory` — Catalog — Breadcrumb, Segment Group (device type pill), Select and Date picker (period), Data table, Pagination, Empty state — Data table legacy; Table bar not published — source OQ-016, source OQ-017, source OQ-019 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-007. The Golden Repo OpenAPI describes GET /inventory/denominations (getInventoryDenominations) as the denomination breakdown of the current level for the Current Device Inventory chart and tooltip, filtered by tenant, location and device type. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Business Logic & Rules

Reference guidance: ATM current inventory is the last approved EOD (`basis = 'last_eod'`), per the Golden Repo cash facts.

From the Golden Repo:
- GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-026. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_

Related to this feature, not this feature's own source:
- GR-024. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-025. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

## Data Model & Validation

From the Golden Repo:
- GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-008. The denomination breakdown operation reads cash.device_inventory_current_line. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-009. cash.device_inventory_current_line (tenant_id, device_id, bin_role, denomination_id, note_count INT, face_value DECIMAL(9,2), amount GENERATED ALWAYS AS (note_count * face_value) STORED, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. A DenominationBreakdown response carries lines with denominationId, label, count and amount. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-012. media_type VARCHAR(8), -- note | coin | unsorted _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Denominations and error catalog)_
- GR-022. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-027. cash_device_inventory_current ||--o{ cash_device_inventory_current_line : lines _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_

Related to this feature, not this feature's own source:
- GR-011. DenominationBreakdown lines have label (for example $100), count (null for unsorted rows) and amount (Money). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-020. A Coin Dispenser's inventory is rolled into its linked TCR. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_

## Functional Requirements

- [FR1] FR-001. • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars _(Source: acceptance:AWSQA18122-25:1)_
  - GR-014. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [FR2] FR-002. • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01 _(Source: acceptance:AWSQA18122-25:2)_
  - GR-015. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [FR3] FR-003. • Y-axis labels are abbreviated in thousands using the k suffix _(Source: acceptance:AWSQA18122-25:3)_
  - GR-018. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [FR4] FR-004. • Legend shows only denominations that have a non-zero presence in the current data _(Source: acceptance:AWSQA18122-25:4)_
- [FR5] FR-005. • Clicking a bar does not drill down or change the current level _(Source: acceptance:AWSQA18122-25:5)_
  - GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [FR6] FR-006. • Caption reads 'Use the navigation above to drill down' at region and branch levels _(Source: acceptance:AWSQA18122-25:6)_
- [FR7] FR-007. • Caption reads 'Each bar shows denomination breakdown for a device' at device level _(Source: acceptance:AWSQA18122-25:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-008, GR-009, GR-012, GR-013, GR-027.
- Display formatting: settled by GR-003, GR-014, GR-015, GR-018, GR-019, GR-022, GR-023, GR-009.
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Choosing between components).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-06 Order recommendation (`REQ-CI-COM-006`, `-007`, `REQ-CI-SET-007`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars
**Verify:** • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars.

### Scenario 2: [FR-002] • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01
**Verify:** • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01.

### Scenario 3: [FR-003] • Y-axis labels are abbreviated in thousands using the k suffix
**Verify:** • Y-axis labels are abbreviated in thousands using the k suffix.

### Scenario 4: [FR-004] • Legend shows only denominations that have a non-zero presence in the current data
**Verify:** • Legend shows only denominations that have a non-zero presence in the current data.

### Scenario 5: [FR-005] • Clicking a bar does not drill down or change the current level
**Verify:** • Clicking a bar does not drill down or change the current level.

### Scenario 6: [FR-006] • Caption reads 'Use the navigation above to drill down' at region and branch levels
**Verify:** • Caption reads 'Use the navigation above to drill down' at region and branch levels.

### Scenario 7: [FR-007] • Caption reads 'Each bar shows denomination breakdown for a device' at device level
**Verify:** • Caption reads 'Each bar shows denomination breakdown for a device' at device level.

```gherkin
Feature: As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination

  Scenario: FR-001 • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars
    Then • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars

  Scenario: FR-002 • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01
    Then • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01

  Scenario: FR-003 • Y-axis labels are abbreviated in thousands using the k suffix
    Then • Y-axis labels are abbreviated in thousands using the k suffix

  Scenario: FR-004 • Legend shows only denominations that have a non-zero presence in the current data
    Then • Legend shows only denominations that have a non-zero presence in the current data

  Scenario: FR-005 • Clicking a bar does not drill down or change the current level
    Then • Clicking a bar does not drill down or change the current level

  Scenario: FR-006 • Caption reads 'Use the navigation above to drill down' at region and branch levels
    Then • Caption reads 'Use the navigation above to drill down' at region and branch levels

  Scenario: FR-007 • Caption reads 'Each bar shows denomination breakdown for a device' at device level
    Then • Caption reads 'Each bar shows denomination breakdown for a device' at device level
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-25:1 | Scenario 1 | Verify that • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars. |
| FR-002 | acceptance:AWSQA18122-25:2 | Scenario 2 | Verify that • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01. |
| FR-003 | acceptance:AWSQA18122-25:3 | Scenario 3 | Verify that • Y-axis labels are abbreviated in thousands using the k suffix. |
| FR-004 | acceptance:AWSQA18122-25:4 | Scenario 4 | Verify that • Legend shows only denominations that have a non-zero presence in the current data. |
| FR-005 | acceptance:AWSQA18122-25:5 | Scenario 5 | Verify that • Clicking a bar does not drill down or change the current level. |
| FR-006 | acceptance:AWSQA18122-25:6 | Scenario 6 | Verify that • Caption reads 'Use the navigation above to drill down' at region and branch levels. |
| FR-007 | acceptance:AWSQA18122-25:7 | Scenario 7 | Verify that • Caption reads 'Each bar shows denomination breakdown for a device' at device level. |
| GR-001..GR-029 | 29 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question source OQ-012: whether "cash operations user" is a distinct role or a label for Admin/User is not stated. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- OQ-002. [BLOCKING] Question: Which chart library and theme does Cash Intelligence use for the denomination stacked bar chart, and who owns the theme (source OQ-018)? _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: Open question source OQ-016: whether Current Device Inventory summary cards follow the Device Type filter; this may also affect whether the chart follows the filter. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What loading, error, and empty states apply to the chart?
- SQ-002. OQ-016 — Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? REQ-CI-CDI-005 says the filter applies at all drill levels; the cards are not a drill level, and REQ-CI-CDI-001 says "all devices". Raised by Astra's backlog generation, 2026-11-12. — REQ-CI-CDI-001, REQ-CI-CDI-005 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-003. OQ-018 — Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (chart/1–chart/8) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? — Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. Which data source or API operation supplies the per-denomination dollar breakdown for the Current Device Inventory page? — resolved by GR-008, GR-009, GR-012, GR-013, GR-027: GR-008: The denomination breakdown operation reads cash.device_inventory_current_line. GR-009: cash.device_inventory_current_line (tenant_id, device_id, bin_role, denomination_id, note_count INT, face_value DECIMAL(9,2), amount GENERATED ALWAYS AS (note_count * face_value) STORED, GR-012: media_type VARCHAR(8), -- note | coin | unsorted

## Source References

- feature:11644 — feature: As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination
- story:AWSQA18122-25 — story: As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination
- acceptance:AWSQA18122-25:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-25:7 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 32 verdict(s) logged; changed: 1 statement(s) moved to related; 4 suggestion(s) dropped.
