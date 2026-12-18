## Functional Acceptance Criteria

User-story context (non-normative): a cash operations user wants a tooltip on denomination chart bars to read exact dollar values per denomination and the bar total.

Each criterion below preserves the full original wording of its behavioral acceptance obligation (parent story: story:AWSQA18122-26).

- [R1] acceptance:AWSQA18122-26:1: • Hovering over a bar displays a tooltip _(FR-001)_
- [R2] acceptance:AWSQA18122-26:2: • Tooltip lists each denomination's dollar value for that bar _(FR-002)_
- [R3] acceptance:AWSQA18122-26:3: • Each tooltip entry is colour-matched to its chart segment _(FR-003)_
- [R4] acceptance:AWSQA18122-26:4: • Tooltip shows a Total equal to the sum of the listed denomination values _(FR-004)_
- [R5] acceptance:AWSQA18122-26:5: • Tooltip disappears when the pointer leaves the bar _(FR-005)_

**Open Questions**
Confirm the acceptance criteria for the denomination chart bar tooltip (what is shown on hover, which data is shown, and when it is dismissed).

## UI Acceptance Criteria

Non-normative story context (story:AWSQA18122-26; not a requirement): the story narrative describes hovering over a denomination chart bar to see a tooltip with each denomination's dollar value, colour-matched to the chart segment, plus a summed Total for the bar, dismissed by moving the pointer away. This narrative is not behavioral acceptance and is not asserted as a verified UI requirement.

**Open Questions**

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

All five owned behavioral obligations trace to parent story:AWSQA18122-26 (Story ID 11645):

- [R6] acceptance:AWSQA18122-26:1 — stated under Functional Acceptance Criteria
- [R7] acceptance:AWSQA18122-26:2 — stated under Functional Acceptance Criteria
- [R8] acceptance:AWSQA18122-26:3 — stated under Functional Acceptance Criteria
- [R9] acceptance:AWSQA18122-26:4 — stated under Functional Acceptance Criteria
- [R10] acceptance:AWSQA18122-26:5 — stated under Functional Acceptance Criteria

## Assumptions

Not specified in the source.

## Notes

- [R11] Golden Repo guidance was provided as reference material only and is not restated here as requirements.

## Golden Repo Statements

- [R12] GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R13] GR-003. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- [R14] GR-004. P4 — **Counts are truth, amounts are derived.** Denomination detail stores counts and a `denomination_id`; amounts are persisted computed columns. Where a source gives amounts (CO tenants with `Cash_Mode = Amount`), counts are amount ÷ face value, rounded, with the residual kept in `amount_residual`; `Bill_Count` tenants already give counts. Money is `DECIMAL(19,4)` — NFR "exact money"; C18; `research/82` S-N4, S-N22 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R15] GR-005. `Popover` / `Hover Card` — `Tooltip` — Nothing focusable may live in a Tooltip: it vanishes on blur _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Choosing between components)_
- [R16] GR-006. Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label, Tooltip _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md` — Shipped and matching the Figma contract (9))_
- [R17] GR-007. Status is never colour alone. Every tone ships a second signal: an icon, a glyph, a border-weight change, or a check. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- [R18] GR-008. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R19] GR-009. A label, a heading, a button, a message, a tooltip, a description is ordinary language, so only the first word and any proper nouns are capitalised. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism naming and casing)_
- [R20] GR-010. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R21] GR-011. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R22] GR-013. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- [R23] GR-014. The tooltip displays a summed Total for that bar. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- [R24] GR-015. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R25] GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R26] GR-017. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R27] GR-018. The legend shows only denominations present in the current data. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_

Related to this feature, not this feature's own source:
- [R28] GR-001. The guidance API specification lists GET /inventory/denominations (getInventoryDenominations), described as the denomination breakdown of the current level for the chart and tooltip, reading cash.device_inventory_current_line, for roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R29] GR-012. The service API defines a DenominationBreakdown schema whose lines carry denominationId, label (for example $100), count and amount (Money); this is a guidance schema for a different endpoint (the End of Day denomination table), not a contract admitted for this feature. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

Decision checklist:
- [R30] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R31] Data source: settled by GR-004.
- [R32] Display formatting: settled by GR-010, GR-011, GR-013, GR-015, GR-017, GR-004.
- [R33] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R34] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R38] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R45] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-06 Order recommendation (`REQ-CI-COM-006`, `-007`, `REQ-CI-SET-007`))
- [R47] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Golden Repo questions, conflicts and decisions:
- [R49] Question: Chart library and theme for Cash Intelligence charts is an open question (source OQ-018); tooltip colour-matching depends on the chart series colours. (unverified: quote is not in the cited chunk)

Decisions needed before coding (not blocking):
- [R50] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R51] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R52] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R53] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R54] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R55] SQ-001. Which denomination chart(s) or page(s) does this tooltip apply to?
- [R56] SQ-002. Confirm how the bar Total is computed and whether it must equal the sum of the displayed per-denomination amounts, since no behavioral acceptance is supplied.
- [R57] SQ-003. Confirm the tooltip's exact content, ordering of denominations, colour-matching rules, currency formatting, and dismissal behavior, since no behavioral acceptance is supplied.

Open questions resolved by a verified Golden Repo statement:
- [R58] RS-1. Which interaction triggers the tooltip (hover, focus, tap), and what exact content and formatting does it show beyond the per-denomination dollar values and the bar total named in the title? — resolved by GR-010, GR-011, GR-013, GR-015, GR-017, GR-004: GR-010: Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). GR-011: Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). GR-013: Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart.
