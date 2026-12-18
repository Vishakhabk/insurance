## Functional Acceptance Criteria

Non-normative user-story context (title only, not an acceptance obligation): as a cash operations user, the goal is to see Coin Dispenser inventory rolled into its linked TCR so that there is one entry per TCR with its full cash position.

Non-normative user-story context (story:AWSQA18122-28): the cash operations user wants Coin Dispenser inventory rolled into its linked TCR so that one entry per TCR shows its full cash position. The story's key functionality statements (no standalone Coin Dispenser entry at any drill level; linked TCR inventory includes the Coin Dispenser's inventory) are narrative, not behavioral acceptance, and are therefore not asserted here as testable criteria.

**Open Questions**
- [R1] acceptance:AWSQA18122-28:1: • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory _(FR-001)_
- [R2] acceptance:AWSQA18122-28:2: • The linked TCR's inventory total includes the Coin Dispenser's inventory _(FR-002)_
- [R3] acceptance:AWSQA18122-28:3: • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR _(FR-003)_
- [R4] acceptance:AWSQA18122-28:4: • Device counts at each drill level do not count a Coin Dispenser as a device _(FR-004)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] feature:11647 — feature title only (no behavioral acceptance:* obligations, no reference-only or structural-context acceptance points are assigned).
- [R6] Selected work items: epic 11620 ("Cash Intelligence Dashboard and Widget Navigation", external ID AWSQA18122-1) and feature 11647.

- [R7] acceptance:AWSQA18122-28:1 — parent story:AWSQA18122-28 (story ID 11647)
- [R8] acceptance:AWSQA18122-28:2 — parent story:AWSQA18122-28 (story ID 11647)
- [R9] acceptance:AWSQA18122-28:3 — parent story:AWSQA18122-28 (story ID 11647)
- [R10] acceptance:AWSQA18122-28:4 — parent story:AWSQA18122-28 (story ID 11647)

## Assumptions

- [R11] These are user-selected configuration, not backlog source evidence.
- [R12] No requirement is inferred from the feature title beyond the non-normative story context above.

## Notes

Not specified in the source.

## Golden Repo Statements

- [R13] GR-003. one `row_kind = 'unlinked_coin'` row per branch and date: the sum of coin devices with no link on that date, carrying the data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R14] GR-004. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R15] GR-008. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R16] GR-009. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R17] GR-010. Its cash still counts in branch and region totals and appears as a branch-level "Unlinked coin" line with a data-quality flag; its `unlinked_coin` quarantine row alarms by _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R18] GR-011. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R19] GR-012. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R20] GR-015. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R21] GR-016. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R22] GR-017. v_device_rollup.* — D — Device facts + coin linked on each `business_date`; unlinked coin per branch (§7.3a) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R23] GR-018. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R24] GR-019. A Coin Dispenser's inventory is rolled into its linked TCR. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [R25] GR-021. Coin Dispensers are always excluded as standalone entries. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_

Related to this feature, not this feature's own source:
- [R26] GR-001. The InventoryItem schema in the CI service API states that a TCR with linked coin dispensers carries "(+ coins)" in its name, and that an unlinked coin dispenser is a separate item kind (unlinked_coin) with a dataQualityFlag. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R27] GR-002. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R28] GR-005. cash.location_daily_activity (tenant_id, location_id, business_date, device_family VARCHAR(8), -- atm | tcr | coin linked BOOLEAN NOT NULL DEFAULT 1, -- coin rows: 0 = unlinked coin _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R29] GR-006. **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R30] GR-007. `REQ-CI-CDI-007` — Current Device Inventory — Current Device Inventory - TCR Coin Dispenser Aggregation — `req-current-device-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R31] GR-013. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R32] GR-014. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R33] GR-020. TCR device labels are suffixed with '(+ coins)'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [R34] GR-022. The inventory items operation (GET /inventory/items) returns drill-level items with coin dispensers rolled into their linked TCR and unlinked coin dispenser cash shown as a flagged "Unlinked coin" line of its branch. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R35] GR-023. GET /inventory/denominations returns the denomination breakdown of the current level for the chart and tooltip, reading cash.device_inventory_current_line. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R36] GR-024. The inventory items operation reads cash.device_inventory_current, cash.v_device_rollup and ref.device_link. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R37] GR-025. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_

Decision checklist:
- [R38] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R39] Data source: settled by GR-003, GR-004, GR-008, GR-010, GR-011, GR-012, GR-015, GR-016, GR-017.
- [R40] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`)).
- [R42] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R43] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R44] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R46] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R53] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

Golden Repo questions, conflicts and decisions:
- [R54] [BLOCKING] Question: Open question source OQ-016: whether the inventory summary cards (total devices, total cash) follow the Device Type filter is unresolved; relevant to how device counts exclude Coin Dispensers.

Decisions needed before coding (not blocking):
- [R55] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R56] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R57] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R58] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R59] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R60] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R61] SQ-001. What observable acceptance criteria apply to the Coin Dispenser-to-TCR roll-up (for example, how the combined entry is presented and how a Coin Dispenser with no linked TCR is shown)? No behavioral acceptance is supplied for this feature.
- [R62] SQ-002. How should a Coin Dispenser with no linked TCR be handled in the inventory view? The story does not address this case.
