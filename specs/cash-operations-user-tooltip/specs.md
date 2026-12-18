# Feature: As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature specifies a tooltip on the bars of a denomination chart, so that a cash operations user can read the dollar value of each denomination and the bar total. The source evidence is five behavioral acceptance obligations (acceptance:AWSQA18122-26:1 through :5). Requirement-grade statements are in Functional Requirements.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 18 verified Golden Repo statement(s) (GR-001 to GR-018).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Cash operations user.

## Feature Development Intent

User-story context (non-normative): give the cash operations user a tooltip on denomination chart bars showing exact dollar values per denomination and the bar total. No acceptance-backed intent beyond this.

## UI Design & Interaction Contract

- • Hovering over a bar displays a tooltip. _(FR-001; Source: acceptance:AWSQA18122-26:1)_
- • Tooltip lists each denomination's dollar value for that bar. _(FR-002; Source: acceptance:AWSQA18122-26:2)_
- • Tooltip shows a Total equal to the sum of the listed denomination values. _(FR-004; Source: acceptance:AWSQA18122-26:4)_

From the Golden Repo:
- GR-003. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-005. `Popover` / `Hover Card` — `Tooltip` — Nothing focusable may live in a Tooltip: it vanishes on blur _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Choosing between components)_
- GR-006. Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label, Tooltip _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md` — Shipped and matching the Figma contract (9))_
- GR-007. Status is never colour alone. Every tone ships a second signal: an icon, a glyph, a border-weight change, or a check. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- GR-008. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-009. A label, a heading, a button, a message, a tooltip, a description is ordinary language, so only the first word and any proper nouns are capitalised. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism naming and casing)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The guidance API specification lists GET /inventory/denominations (getInventoryDenominations), described as the denomination breakdown of the current level for the chart and tooltip, reading cash.device_inventory_current_line, for roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-012. The service API defines a DenominationBreakdown schema whose lines carry denominationId, label (for example $100), count and amount (Money); this is a guidance schema for a different endpoint (the End of Day denomination table), not a contract admitted for this feature. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

The tooltip Total rule is stated once in Functional Requirements (acceptance:AWSQA18122-26:4). No further source-backed business rules.

From the Golden Repo:
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-010. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-011. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_

## Data Model & Validation

From the Golden Repo:
- GR-004. P4 — **Counts are truth, amounts are derived.** Denomination detail stores counts and a `denomination_id`; amounts are persisted computed columns. Where a source gives amounts (CO tenants with `Cash_Mode = Amount`), counts are amount ÷ face value, rounded, with the residual kept in `amount_residual`; `Bill_Count` tenants already give counts. Money is `DECIMAL(19,4)` — NFR "exact money"; C18; `research/82` S-N4, S-N22 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

## Functional Requirements

- [FR1] FR-001. • Hovering over a bar displays a tooltip _(Source: acceptance:AWSQA18122-26:1)_
  - GR-015. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
  - GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [FR2] FR-002. • Tooltip lists each denomination's dollar value for that bar _(Source: acceptance:AWSQA18122-26:2)_
  - GR-017. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
  - GR-018. The legend shows only denominations present in the current data. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [FR3] FR-003. • Each tooltip entry is colour-matched to its chart segment _(Source: acceptance:AWSQA18122-26:3)_
  - GR-013. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- [FR4] FR-004. • Tooltip shows a Total equal to the sum of the listed denomination values _(Source: acceptance:AWSQA18122-26:4)_
  - GR-014. The tooltip displays a summed Total for that bar. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- [FR5] FR-005. • Tooltip disappears when the pointer leaves the bar _(Source: acceptance:AWSQA18122-26:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-004.
- Display formatting: settled by GR-010, GR-011, GR-013, GR-015, GR-017, GR-004.
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-06 Order recommendation (`REQ-CI-COM-006`, `-007`, `REQ-CI-SET-007`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Hovering over a bar displays a tooltip
**Verify:** • Hovering over a bar displays a tooltip.

### Scenario 2: [FR-002] • Tooltip lists each denomination's dollar value for that bar
**Verify:** • Tooltip lists each denomination's dollar value for that bar.

### Scenario 3: [FR-003] • Each tooltip entry is colour-matched to its chart segment
**Verify:** • Each tooltip entry is colour-matched to its chart segment.

### Scenario 4: [FR-004] • Tooltip shows a Total equal to the sum of the listed denomination values
**Verify:** • Tooltip shows a Total equal to the sum of the listed denomination values.

### Scenario 5: [FR-005] • Tooltip disappears when the pointer leaves the bar
**Verify:** • Tooltip disappears when the pointer leaves the bar.

```gherkin
Feature: As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total

  Scenario: FR-001 • Hovering over a bar displays a tooltip
    Then • Hovering over a bar displays a tooltip

  Scenario: FR-002 • Tooltip lists each denomination's dollar value for that bar
    Then • Tooltip lists each denomination's dollar value for that bar

  Scenario: FR-003 • Each tooltip entry is colour-matched to its chart segment
    Then • Each tooltip entry is colour-matched to its chart segment

  Scenario: FR-004 • Tooltip shows a Total equal to the sum of the listed denomination values
    Then • Tooltip shows a Total equal to the sum of the listed denomination values

  Scenario: FR-005 • Tooltip disappears when the pointer leaves the bar
    Then • Tooltip disappears when the pointer leaves the bar
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-26:1 | Scenario 1 | Verify that • Hovering over a bar displays a tooltip. |
| FR-002 | acceptance:AWSQA18122-26:2 | Scenario 2 | Verify that • Tooltip lists each denomination's dollar value for that bar. |
| FR-003 | acceptance:AWSQA18122-26:3 | Scenario 3 | Verify that • Each tooltip entry is colour-matched to its chart segment. |
| FR-004 | acceptance:AWSQA18122-26:4 | Scenario 4 | Verify that • Tooltip shows a Total equal to the sum of the listed denomination values. |
| FR-005 | acceptance:AWSQA18122-26:5 | Scenario 5 | Verify that • Tooltip disappears when the pointer leaves the bar. |
| GR-001..GR-018 | 18 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Question: Chart library and theme for Cash Intelligence charts is an open question (source OQ-018); tooltip colour-matching depends on the chart series colours. (unverified: quote is not in the cited chunk) _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may view the tooltip, and are there any scoping rules?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which denominations and which chart (and level of drill-down) does the tooltip apply to, and how is it triggered (hover, focus, touch)?
- SQ-002. What loading, error and empty-state behavior applies to the tooltip?
- SQ-003. How is the colour-matching to chart segments conveyed accessibly, given Prism guidance that status is never colour alone?
- SQ-004. Should the tooltip be dismissible by keyboard focus/blur or only pointer hover? The story describes only hover and moving the pointer away.
- SQ-005. Which data source or endpoint supplies the per-denomination dollar amounts and bar total for the tooltip?

Resolved by a verified Golden Repo statement:
- RS-1. What exact content and dollar formatting should the tooltip show per denomination and for the bar total? — resolved by GR-010, GR-011, GR-013, GR-015, GR-017, GR-004: GR-010: Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). GR-011: Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). GR-013: Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart.

## Source References

- feature:11645 — feature: As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total
- story:AWSQA18122-26 — story: As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total
- acceptance:AWSQA18122-26:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-26:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-26:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-26:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-26:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 20 verdict(s) logged; changed: 1 resolved question(s) reopened.
