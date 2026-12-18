# Feature: As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 25 verified Golden Repo statement(s) (GR-001 to GR-025).

## Scope

In scope: the four behavioral acceptance obligations (acceptance:AWSQA18122-28:1 through :4) concerning Coin Dispenser handling in the Current Device Inventory (drill levels, TCR inventory totals, denomination chart, device counts).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

The title names a "cash operations user" as the primary story actor only. No permissions or behaviors are established by acceptance evidence. No source-backed items beyond that persona.

## Feature Development Intent

User-story context (non-normative): the user wants a Coin Dispenser's inventory rolled into its linked TCR so that one entry per TCR shows its full cash position. No behavioral acceptance supports further detail.

## UI Design & Interaction Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-013. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- GR-014. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-020. TCR device labels are suffixed with '(+ coins)'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The InventoryItem schema in the CI service API states that a TCR with linked coin dispensers carries "(+ coins)" in its name, and that an unlinked coin dispenser is a separate item kind (unlinked_coin) with a dataQualityFlag. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-022. The inventory items operation (GET /inventory/items) returns drill-level items with coin dispensers rolled into their linked TCR and unlinked coin dispenser cash shown as a flagged "Unlinked coin" line of its branch. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-023. GET /inventory/denominations returns the denomination breakdown of the current level for the chart and tooltip, reading cash.device_inventory_current_line. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Business Logic & Rules

The business rules for this feature are the behavioral acceptance obligations stated once under Functional Requirements (acceptance:AWSQA18122-28:1, :2, :3, :4). No additional source-backed rules.

From the Golden Repo:
- GR-003. one `row_kind = 'unlinked_coin'` row per branch and date: the sum of coin devices with no link on that date, carrying the data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-004. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-008. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-009. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-010. Its cash still counts in branch and region totals and appears as a branch-level "Unlinked coin" line with a data-quality flag; its `unlinked_coin` quarantine row alarms by _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-011. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-012. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_

Related to this feature, not this feature's own source:
- GR-002. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-007. `REQ-CI-CDI-007` — Current Device Inventory — Current Device Inventory - TCR Coin Dispenser Aggregation — `req-current-device-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-025. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_

## Data Model & Validation

From the Golden Repo:
- GR-015. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-016. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-017. v_device_rollup.* — D — Device facts + coin linked on each `business_date`; unlinked coin per branch (§7.3a) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

Related to this feature, not this feature's own source:
- GR-005. cash.location_daily_activity (tenant_id, location_id, business_date, device_family VARCHAR(8), -- atm | tcr | coin linked BOOLEAN NOT NULL DEFAULT 1, -- coin rows: 0 = unlinked coin _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-006. **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-024. The inventory items operation reads cash.device_inventory_current, cash.v_device_rollup and ref.device_link. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Functional Requirements

- [FR1] FR-001. • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory _(Source: acceptance:AWSQA18122-28:1)_
  - GR-018. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
  - GR-021. Coin Dispensers are always excluded as standalone entries. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- [FR2] FR-002. • The linked TCR's inventory total includes the Coin Dispenser's inventory _(Source: acceptance:AWSQA18122-28:2)_
  - GR-019. A Coin Dispenser's inventory is rolled into its linked TCR. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [FR3] FR-003. • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR _(Source: acceptance:AWSQA18122-28:3)_
- [FR4] FR-004. • Device counts at each drill level do not count a Coin Dispenser as a device _(Source: acceptance:AWSQA18122-28:4)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-003, GR-004, GR-008, GR-010, GR-011, GR-012, GR-015, GR-016, GR-017.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory
**Verify:** • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory.

### Scenario 2: [FR-002] • The linked TCR's inventory total includes the Coin Dispenser's inventory
**Verify:** • The linked TCR's inventory total includes the Coin Dispenser's inventory.

### Scenario 3: [FR-003] • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR
**Verify:** • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR.

### Scenario 4: [FR-004] • Device counts at each drill level do not count a Coin Dispenser as a device
**Verify:** • Device counts at each drill level do not count a Coin Dispenser as a device.

```gherkin
Feature: As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position

  Scenario: FR-001 • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory
    Then • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory

  Scenario: FR-002 • The linked TCR's inventory total includes the Coin Dispenser's inventory
    Then • The linked TCR's inventory total includes the Coin Dispenser's inventory

  Scenario: FR-003 • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR
    Then • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR

  Scenario: FR-004 • Device counts at each drill level do not count a Coin Dispenser as a device
    Then • Device counts at each drill level do not count a Coin Dispenser as a device
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-28:1 | Scenario 1 | Verify that • No Coin Dispenser appears as a separate or standalone entry at any drill level of the Current Device Inventory. |
| FR-002 | acceptance:AWSQA18122-28:2 | Scenario 2 | Verify that • The linked TCR's inventory total includes the Coin Dispenser's inventory. |
| FR-003 | acceptance:AWSQA18122-28:3 | Scenario 3 | Verify that • Coin denominations held in a Coin Dispenser appear in the denomination chart of its linked TCR. |
| FR-004 | acceptance:AWSQA18122-28:4 | Scenario 4 | Verify that • Device counts at each drill level do not count a Coin Dispenser as a device. |
| GR-001..GR-025 | 25 Golden Repo statements (9 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question source OQ-016: whether the inventory summary cards (total devices, total cash) follow the Device Type filter is unresolved; relevant to how device counts exclude Coin Dispensers. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which role(s) constitute the "cash operations user", and do Service Provider sessions see the coin roll-up?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which tables or entities does the feature's operation read, and are they at the granularity the displayed full cash position needs?
- SQ-002. Should the TCR entry label carry "(+ coins)" on this feature's screens?

Resolved by a verified Golden Repo statement:
- RS-1. How should an unlinked Coin Dispenser be presented (separate `unlinked_coin` entry with data-quality flag, as the guidance describes) for this feature? — resolved by GR-003, GR-010: GR-003: one `row_kind = 'unlinked_coin'` row per branch and date: the sum of coin devices with no link on that date, carrying the data-quality flag. GR-010: Its cash still counts in branch and region totals and appears as a branch-level "Unlinked coin" line with a data-quality flag; its `unlinked_coin` quarantine row alarms by

## Source References

- feature:11647 — feature: As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position
- story:AWSQA18122-28 — story: As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position
- acceptance:AWSQA18122-28:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-28:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-28:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-28:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 22 verdict(s) logged; changed: 2 statement(s) moved to related; 4 suggestion(s) dropped.
