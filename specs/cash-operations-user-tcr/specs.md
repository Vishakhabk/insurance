# Feature: As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 8 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-008) and 28 verified Golden Repo statement(s) (GR-001 to GR-028).

## Scope

In scope: the eight behavioral acceptance obligations (acceptance:AWSQA18122-76:1 through acceptance:AWSQA18122-76:8), listed under Functional Requirements. Structural context (acceptance:AWSQA18122-76:9 to acceptance:AWSQA18122-76:12) is recorded in Source References.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): cash operations user. No permission matrix is inferred.

## Feature Development Intent

Non-normative user-story context: as a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin.

## UI Design & Interaction Contract

- • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'. _(FR-001; Source: acceptance:AWSQA18122-76:1)_
- • A TCR that has no linked Coin Dispenser displays its device label without any suffix. _(FR-002; Source: acceptance:AWSQA18122-76:2)_
- • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'. _(FR-003; Source: acceptance:AWSQA18122-76:3)_
- • The suffixed label appears identically on every page and export that displays the TCR device label. _(FR-004; Source: acceptance:AWSQA18122-76:4)_
- • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals. _(FR-005; Source: acceptance:AWSQA18122-76:5)_
- • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log. _(FR-008; Source: acceptance:AWSQA18122-76:8)_

From the Golden Repo:
- GR-026. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-027. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Related to this feature, not this feature's own source:
- GR-025. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-028. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-017. The current inventory items endpoint (GET /inventory/items) returns TCR items with coin dispensers rolled in and an 'Unlinked coin' line for unlinked dispensers. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Business Logic & Rules

Label, total, history and export rules are stated once under Functional Requirements (acceptance:AWSQA18122-76:1 to acceptance:AWSQA18122-76:8). Structural context acceptance:AWSQA18122-76:9, acceptance:AWSQA18122-76:10, acceptance:AWSQA18122-76:11 and acceptance:AWSQA18122-76:12 is recorded in Source References.

From the Golden Repo:
- GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-004. Coin Dispenser — A device linked to a TCR; never shown standalone; merged into linked TCR totals; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- GR-005. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-006. Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-007. Rollup rows are rewritten once per feed run for the touched (location, day) pairs, not once per device-day, to avoid write contention on branch rows. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-011. **Exports stream** raw lines in primary-key order through a server-side cursor; the API pivots denominations into columns and merges coin. Never `GROUP BY` the whole export in SQL: the enterprise 90-day CSV's first row went from _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-012. Very large exports run as background jobs, under the requesting user's scope, that write a file to the tenant's bucket; the export is logged by `audit_log_export`, and the file's retention needs Legal review. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-021. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-022. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_

Related to this feature, not this feature's own source:
- GR-014. A Coin Dispenser's inventory is rolled into its linked TCR. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- GR-020. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

## Data Model & Validation

From the Golden Repo:
- GR-009. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', origin VARCHAR(20), -- hub_cluster | workstation | comm_mode | physical_id | manual effective_from DATETIME(3), effective_to NULL, set_by NULL) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-010. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-013. device_family VARCHAR(8), -- atm | tcr | coin linked BOOLEAN NOT NULL DEFAULT 1, -- coin rows: 0 = unlinked coin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-018. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-023. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-024. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_

Related to this feature, not this feature's own source:
- GR-003. The InventoryItem schema's name field carries "(+ coins)" for a TCR with linked coin dispensers. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-008. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

## Functional Requirements

- [FR1] FR-001. • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'. _(Source: acceptance:AWSQA18122-76:1)_
  - GR-015. TCR device labels are suffixed with '(+ coins)'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [FR2] FR-002. • A TCR that has no linked Coin Dispenser displays its device label without any suffix. _(Source: acceptance:AWSQA18122-76:2)_
- [FR3] FR-003. • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'. _(Source: acceptance:AWSQA18122-76:3)_
- [FR4] FR-004. • The suffixed label appears identically on every page and export that displays the TCR device label. _(Source: acceptance:AWSQA18122-76:4)_
  - GR-016. This merging applies to the chart, denomination table, CSV export, and audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging)_
- [FR5] FR-005. • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals. _(Source: acceptance:AWSQA18122-76:5)_
- [FR6] FR-006. • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR. _(Source: acceptance:AWSQA18122-76:6)_
- [FR7] FR-007. • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date. _(Source: acceptance:AWSQA18122-76:7)_
- [FR8] FR-008. • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log. _(Source: acceptance:AWSQA18122-76:8)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-019. The filename follows the pattern 'Meridian Bank TCR Deposit-Dispense {date}.csv'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-005, GR-006, GR-009, GR-010, GR-012, GR-013, GR-021, GR-023, GR-024.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`))
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Architecture questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

## Acceptance Scenarios

### Scenario 1: [FR-001] • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'
**Verify:** • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'.

### Scenario 2: [FR-002] • A TCR that has no linked Coin Dispenser displays its device label without any suffix
**Verify:** • A TCR that has no linked Coin Dispenser displays its device label without any suffix.

### Scenario 3: [FR-003] • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'
**Verify:** • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'.

### Scenario 4: [FR-004] • The suffixed label appears identically on every page and export that displays the TCR device label
**Verify:** • The suffixed label appears identically on every page and export that displays the TCR device label.

### Scenario 5: [FR-005] • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals
**Verify:** • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals.

### Scenario 6: [FR-006] • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR
**Verify:** • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR.

### Scenario 7: [FR-007] • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date
**Verify:** • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date.

### Scenario 8: [FR-008] • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log
**Verify:** • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log.

```gherkin
Feature: As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin

  Scenario: FR-001 • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'
    Then • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'

  Scenario: FR-002 • A TCR that has no linked Coin Dispenser displays its device label without any suffix
    Then • A TCR that has no linked Coin Dispenser displays its device label without any suffix

  Scenario: FR-003 • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'
    Then • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'

  Scenario: FR-004 • The suffixed label appears identically on every page and export that displays the TCR device label
    Then • The suffixed label appears identically on every page and export that displays the TCR device label

  Scenario: FR-005 • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals
    Then • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals

  Scenario: FR-006 • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR
    Then • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR

  Scenario: FR-007 • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date
    Then • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date

  Scenario: FR-008 • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log
    Then • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-76:1 | Scenario 1 | Verify that • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'. |
| FR-002 | acceptance:AWSQA18122-76:2 | Scenario 2 | Verify that • A TCR that has no linked Coin Dispenser displays its device label without any suffix. |
| FR-003 | acceptance:AWSQA18122-76:3 | Scenario 3 | Verify that • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'. |
| FR-004 | acceptance:AWSQA18122-76:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:AWSQA18122-76:5 | Scenario 5 | Verify that • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals. |
| FR-006 | acceptance:AWSQA18122-76:6 | Scenario 6 | Verify that • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR. |
| FR-007 | acceptance:AWSQA18122-76:7 | Scenario 7 | Verify that • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date. |
| FR-008 | acceptance:AWSQA18122-76:8 | Scenario 8 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-008. |
| GR-001..GR-028 | 28 Golden Repo statements (13 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Confirm how a coin-link change affects the label on historical pages (current link state versus link state as of the displayed date).
- SQ-002. Confirm whether this unresolved detail is required (acceptance:AWSQA18122-76:9): 9 (structural context): Branch-level and site-level sums attribute each device-day to the device's location as of that business date, so a device move or a…
- SQ-003. Confirm whether this unresolved detail is required (acceptance:AWSQA18122-76:11): 11 (structural context): Any export that carries the device label stream rows in primary-key order and not group the whole export in SQL.
- SQ-004. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. No API operations or entities were extracted: which endpoint(s) or views deliver the TCR device label, and does the suffix originate in the backend or the UI? — resolved by GR-005, GR-006, GR-009, GR-010, GR-012, GR-013, GR-021, GR-023, GR-024: GR-005: Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. GR-006: Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. GR-009: ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', origin VARCHAR(20), -- hub_cluster | workstation | comm_mode | physical_id | manual effective_from DATETIME(3), effective_to NULL, set_by NULL)

## Source References

- feature:11695 — feature: As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin
- story:AWSQA18122-76 — story: As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin
- acceptance:AWSQA18122-76:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:7 — normative backlog acceptance obligation
- acceptance:AWSQA18122-76:8 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 21 verdict(s) logged; changed: 1 statement(s) moved to related.
