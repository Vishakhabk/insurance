## Functional Acceptance Criteria

Non-normative context (from the feature title only, not a verified requirement): the analyst-facing goal is for the Overstock analysis widget to list the 3 worst average discrepancies in order to target the most overstocked devices.

Non-normative story context (not an obligation): the story's stated goal is that the Overstock analysis widget lists the three devices with the worst average discrepancy, or states that none are flagged, with each entry showing device name, branch and average discrepancy in the warning colour.

**Open Questions**
- [R1] acceptance:AWSQA18122-22:1: • The widget lists up to the top 3 devices ranked by worst average discrepancy. _(FR-001)_
- [R2] acceptance:AWSQA18122-22:2: • Each entry shows device name, branch and average discrepancy. _(FR-002)_
- [R3] acceptance:AWSQA18122-22:4: • When no devices are flagged, the widget displays 'None flagged'. _(FR-004)_
- [R4] acceptance:AWSQA18122-22:5: • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears. _(FR-005)_

## UI Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-22:3: • The average discrepancy is displayed in the warning colour. _(FR-003)_
- [R6] acceptance:AWSQA18122-22:6: • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system. _(FR-006)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R7] Parent epic context: 11620 "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1).

- [R8] acceptance:AWSQA18122-22:1 → Functional Acceptance Criteria
- [R9] acceptance:AWSQA18122-22:2 → Functional Acceptance Criteria
- [R10] acceptance:AWSQA18122-22:3 → UI Acceptance Criteria
- [R11] acceptance:AWSQA18122-22:4 → Functional Acceptance Criteria
- [R12] acceptance:AWSQA18122-22:5 → Functional Acceptance Criteria
- [R13] acceptance:AWSQA18122-22:6 → UI Acceptance Criteria

## Assumptions

- [R14] Confirm whether this story/feature technical consideration is required: No source-backed items. Per-institution data isolation, absence of personal staff data on the Crossroads platform, and Prism design/accessibility conformance appear only in the story's technical considerations, which are not behavioral acceptance:* obligations, so they are not asserted here as requirements.

## Notes

- [R15] The feature title and persona ("As an analyst") are non-normative narrative context and do not establish permissions or verified behavior.
- [R16] Blueprint apiOperations and entities are empty; no API or entity names are introduced.

## Golden Repo Statements

- [R17] GR-001. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R18] GR-002. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R19] GR-004. Threshold settings — downtime threshold (min); dispense-exceeds count; average discrepancy threshold ($); overstock lookback (days); days-until-empty; bill-acceptor days-until-full; unscheduled order threshold; unscheduled order cost ($) — `req-settings.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R20] GR-006. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R21] GR-008. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R22] GR-012. Scope per §11; InnoDB data-at-rest encryption (or the managed service's); TLS in transit; no secrets in this schema. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- [R23] GR-015. Every screen specified or built for Cash Intelligence therefore uses Prism components and `--prism-*` tokens; styling outside Prism is a defect to report, not a choice. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Why Prism is the UI layer)_
- [R24] GR-016. **Read the bindings, do not guess them.** If the frame binds a Prism token, use that token. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Working from a product Figma file)_
- [R25] GR-017. The widget shows the flagged device count and the top 3 worst average discrepancies. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R26] GR-018. Each listed device shows device name, branch, and average discrepancy in a warning color. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R27] GR-019. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R28] GR-020. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R29] GR-021. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R30] GR-022. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R31] GR-024. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R32] GR-025. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R33] GR-026. One primary action per view; labels are verb phrases; icon-only controls have an accessible name. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R34] GR-027. Sample data is fictional; never real member names, account numbers or other end-customer data. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R35] GR-028. Fixing by role, never by value: a finding is resolved by choosing the semantic token or the Prism component, not by matching the pixel or adding a suppression — Agent instructions — SRC-PRISM-UI-001 ai-resources/design.md §Working from a product Figma file _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — What the pattern provides)_

Related to this feature, not this feature's own source:
- [R36] GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R37] GR-005. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R38] GR-007. Service Provider page restriction, navigation hiding and route redirect (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_
- [R39] GR-009. The guidance API specification defines a flagged devices table operation, GET /overstock/flagged (listOverstockedDevices), with device, daysDispenseExceeded, daysAnalyzed, avgDiscrepancy, lowestDiscrepancy and highestDiscrepancy per item, default sort -avgDiscrepancy. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R40] GR-010. The flagged devices operation reads cash.device_daily_activity and cfg.rule_assignment; items carry device (DeviceRef incl. branch), avgDiscrepancy as Money. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- [R41] GR-011. The DashboardWidget schema carries a 'top' array of listed rows, three for most widgets, plus headline, asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R42] GR-013. None of it goes onto Crossroads: CI publishes no events and runs no journeys in R1, and the platform configuration holds only thresholds, cadences and amounts. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13.1 Staff personal data)_
- [R43] GR-014. CI holds no bank-customer data. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Personal data)_
- [R44] GR-023. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_

Decision checklist:
- [R45] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Display formatting: **Decision needed** (GR-020, GR-021 state part of it; decimals or rounding is not stated).
- [R48] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`)); `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups).
- [R49] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Empty state: settled by GR-006, GR-019.
- [R51] Displayed content (which figures, how many rows, in what order): settled by GR-017.

Retrieved for this feature but not used as a statement (read before building):
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R53] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R54] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R60] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- [R62] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R63] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

Golden Repo questions, conflicts and decisions:
- [R64] [BLOCKING] Question: Golden Repo source OQ-025: whether overstock flagging uses the page Period pill or the configurable lookback (90 days) is unresolved; relevant to which devices the widget lists.
- [R65] [BLOCKING] Question: Golden Repo source OQ-005: non-functional requirements are not stated in the source.

Decisions needed before coding (not blocking):
- [R66] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R67] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R68] Decision needed: Display formatting (GR-020, GR-021 state part of it; decimals or rounding is not stated).
- [R69] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R70] Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R71] SQ-001. Which scope applies when the widget lists its 3 entries (all devices, or filtered by branch/site or device type)?
- [R72] SQ-002. How should ties and fewer than 3 qualifying devices be handled?
- [R73] SQ-003. What fields are shown for each listed device?
- [R74] SQ-004. Confirm which Prism semantic tokens and components define the "warning colour" and the entry layout, because the story's technical considerations are not behavioral acceptance.
- [R75] SQ-005. Should the widget list link or navigate to the Overstock analysis page?
- [R76] SQ-006. Which API operation(s) supply the Overstock analysis widget data, and what are their request, response and error behaviors? None are specified in the owned source evidence.
- [R77] SQ-007. Confirm whether the data-isolation, no-personal-staff-data and Prism accessibility/naming/casing statements in the story's technical considerations are to be treated as acceptance criteria for this widget.

Open questions resolved by a verified Golden Repo statement:
- [R78] RS-1. How is average discrepancy calculated and ranked, and which data attributes feed it? — resolved by GR-017: GR-017: The widget shows the flagged device count and the top 3 worst average discrepancies.
