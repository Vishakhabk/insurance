## Functional Acceptance Criteria

**Non-normative story context (not a requirement):** the feature title states the intended goal as "As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination." This statement is a user-story goal only and is not verified behavior. Its details are not asserted as testable criteria here.

Non-normative story context for `story:AWSQA18122-25` (user-story narrative only, not an obligation): a cash operations user wants a denomination stacked bar chart on the Current Device Inventory page to see the dollar breakdown of cash by denomination.

**Open Questions**
- [R1] acceptance:AWSQA18122-25:1: • Chart renders one stacked bar per item of the current drill level, with one segment per denomination valued in dollars _(FR-001)_
- [R2] acceptance:AWSQA18122-25:2: • Segments support notes of $100, $50, $20, $10, $5 and $1 and coins of $0.25, $0.10, $0.05 and $0.01 _(FR-002)_
- [R3] acceptance:AWSQA18122-25:4: • Legend shows only denominations that have a non-zero presence in the current data _(FR-004)_
- [R4] acceptance:AWSQA18122-25:5: • Clicking a bar does not drill down or change the current level _(FR-005)_

## UI Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-25:3: • Y-axis labels are abbreviated in thousands using the k suffix _(FR-003)_
- [R6] acceptance:AWSQA18122-25:6: • Caption reads 'Use the navigation above to drill down' at region and branch levels _(FR-006)_
- [R7] acceptance:AWSQA18122-25:7: • Caption reads 'Each bar shows denomination breakdown for a device' at device level _(FR-007)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R8] `feature:11644` — Feature "As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination" (State: New). Covered as the sole owned source point; contributes goal context only and no behavioral obligations.
- [R9] Behavioral acceptance source-point IDs: none. Reference-only acceptance IDs: none. Structural-context acceptance IDs: none.

- [R10] Parent story: story:AWSQA18122-25 (Story ID 11644).
- [R11] Behavioral obligations covered: acceptance:AWSQA18122-25:1 through acceptance:AWSQA18122-25:7.
- [R12] Reference-only and structural-context acceptance points: none.

## Assumptions

## Notes

All chart behavior is therefore left as Open Questions rather than invented requirements.
- [R13] Golden Repo guidance (for example, the conceptual data dictionary and the coin-dispenser merging rule) is reference material only and is not treated as a requirement for this feature.
- [R14] No API operations or entities were extracted for this feature; none are listed.

## Golden Repo Statements

- [R15] GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R16] GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R17] GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R18] GR-006. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- [R19] GR-008. The denomination breakdown operation reads cash.device_inventory_current_line. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R20] GR-009. cash.device_inventory_current_line (tenant_id, device_id, bin_role, denomination_id, note_count INT, face_value DECIMAL(9,2), amount GENERATED ALWAYS AS (note_count * face_value) STORED, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R21] GR-010. A DenominationBreakdown response carries lines with denominationId, label, count and amount. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R22] GR-012. media_type VARCHAR(8), -- note | coin | unsorted _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Denominations and error catalog)_
- [R23] GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R24] GR-014. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R25] GR-015. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R26] GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- [R27] GR-017. Drill-down is performed using the breadcrumb navigation: clicking a breadcrumb link or its down-arrow opens a picker menu. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R28] GR-018. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R29] GR-019. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- [R30] GR-022. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R31] GR-023. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R32] GR-026. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_
- [R33] GR-027. cash_device_inventory_current ||--o{ cash_device_inventory_current_line : lines _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- [R34] GR-028. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R35] GR-029. `bg/secondary/default` and `bg/tertiary/default` and are for accents, tags, charts and marketing surfaces. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Emphasis words are not colour words)_

Related to this feature, not this feature's own source:
- [R36] GR-004. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R37] GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R38] GR-007. The Golden Repo OpenAPI describes GET /inventory/denominations (getInventoryDenominations) as the denomination breakdown of the current level for the Current Device Inventory chart and tooltip, filtered by tenant, location and device type. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R39] GR-011. DenominationBreakdown lines have label (for example $100), count (null for unsorted rows) and amount (Money). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R40] GR-020. A Coin Dispenser's inventory is rolled into its linked TCR. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [R41] GR-021. Current device inventory — `/inventory` — Catalog — Breadcrumb, Segment Group (device type pill), Select and Date picker (period), Data table, Pagination, Empty state — Data table legacy; Table bar not published — source OQ-016, source OQ-017, source OQ-019 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- [R42] GR-024. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R43] GR-025. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

Decision checklist:
- [R44] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Data source: settled by GR-008, GR-009, GR-012, GR-013, GR-027.
- [R46] Display formatting: settled by GR-003, GR-014, GR-015, GR-018, GR-019, GR-022, GR-023, GR-009.
- [R47] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- ATM Usage).
- [R48] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Choosing between components).
- [R49] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R52] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R54] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R59] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R60] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-06 Order recommendation (`REQ-CI-COM-006`, `-007`, `REQ-CI-SET-007`))
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R62] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

Golden Repo questions, conflicts and decisions:
- [R63] [BLOCKING] Question: Open question source OQ-012: whether "cash operations user" is a distinct role or a label for Admin/User is not stated.
- [R64] [BLOCKING] Question: Which chart library and theme does Cash Intelligence use for the denomination stacked bar chart, and who owns the theme (source OQ-018)?
- [R65] [BLOCKING] Question: Open question source OQ-016: whether Current Device Inventory summary cards follow the Device Type filter; this may also affect whether the chart follows the filter.

Decisions needed before coding (not blocking):
- [R66] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R67] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R68] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R69] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R70] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R71] SQ-001. What does the stacked bar chart stack and group by (for example, per device, per branch/site, per region, or fleet-wide), and what is the dollar-value basis for each denomination segment?
- [R72] SQ-002. Which denominations are shown (the conceptual data dictionary lists $100 through $0.01 for devices; the source for this feature does not state which are in scope)?
- [R73] SQ-003. Should coin-dispenser inventory be merged into the linked TCR in this chart? (Golden Repo business rule BR-12 states merging for charts generally, but the feature source does not state it for this chart.)
- [R74] SQ-004. Which behaviors described in the story narrative (denomination segments, k-abbreviated Y-axis, present-only legend, display-only bars, drill-level captions) should be promoted to acceptance criteria? They are not currently backed by behavioral acceptance.
- [R75] SQ-005. Where on the Current Device Inventory page is the chart placed, and what are its titles, axis labels, legend, tooltip, and colour conventions? No behavioral acceptance evidence defines these.
- [R76] SQ-006. Are accessibility behaviors (keyboard path, accessible name, text alternative for the chart) required beyond the general Prism design guidance?
- [R77] SQ-007. Confirm which data source feeds the chart and which endpoint it should call. No endpoint mapping is supported by behavioral acceptance. (GR-008, GR-009, GR-012, GR-013, GR-027 settle this category but do not mention "supported")
- [R78] SQ-008. How is the dollar value per denomination computed (denomination face value multiplied by note count) and over what data scope (all devices, user-scoped branches/sites)?
- [R79] SQ-009. How should role-based scoping apply to the chart (for example, branch/site scoping for the User role and device-model scoping for Service Provider)?
- [R80] SQ-010. OQ-016 — Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? REQ-CI-CDI-005 says the filter applies at all drill levels; the cards are not a drill level, and REQ-CI-CDI-001 says "all devices". Raised by Astra's backlog generation, 2026-11-12. — REQ-CI-CDI-001, REQ-CI-CDI-005 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R81] SQ-011. OQ-018 — Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (chart/1–chart/8) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? — Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
