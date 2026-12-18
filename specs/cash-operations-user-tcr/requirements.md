## Functional Acceptance Criteria

**Open Questions**
Confirm the testable acceptance criteria, including whether the suffix applies to a kiosk TCR (Kiosk+Serve, Genix) with a linked kiosk coin dispenser, and how a coin-link removal or creation updates the label.
- [R1] acceptance:AWSQA18122-76:1: • A TCR that has a linked Coin Dispenser displays its device label followed by the suffix '(+ coins)'. _(FR-001)_
- [R2] acceptance:AWSQA18122-76:2: • A TCR that has no linked Coin Dispenser displays its device label without any suffix. _(FR-002)_
- [R3] acceptance:AWSQA18122-76:3: • When a coin link is removed from a TCR, its label no longer shows '(+ coins)'; when a coin link is added, the label shows '(+ coins)'. _(FR-003)_
- [R4] acceptance:AWSQA18122-76:6: • A kiosk recycler with a linked kiosk coin dispenser is labelled with '(+ coins)' in the same way as any other TCR. _(FR-006)_

## UI Acceptance Criteria

Non-normative context: the feature title expresses the intent that a TCR with a linked Coin Dispenser shows '(+ coins)' after its device label so a cash operations user can tell at a glance that its figures include coin.

**Open Questions**
- [R5] acceptance:AWSQA18122-76:4: • The suffixed label appears identically on every page and export that displays the TCR device label. _(FR-004)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**
- [R6] acceptance:AWSQA18122-76:5: • Pages that show a '(+ coins)' label include the linked coin amounts in that TCR's totals, and pages that exclude coin never add coin to TCR totals. _(FR-005)_
- [R7] acceptance:AWSQA18122-76:7: • A device move or a coin-link change updates the label and the branch and site totals for the affected business dates, attributing each device-day to the device's location as of that date. _(FR-007)_

## Non-Functional Acceptance Criteria

**Open Questions**
- [R8] acceptance:AWSQA18122-76:8: • An export containing device labels streams its rows in primary-key order and is not grouped as a whole in SQL; very large exports run as background jobs under the requesting user's access scope and are recorded in the audit log. _(FR-008)_

## Traceability

- [R9] feature:11695 — Feature: "As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin" (State: New). Source epic: 11623 "TCR Device Labelling for Linked Coin Dispensers" (AWSQA18122-4).
- [R10] Reference-only and structural-context acceptance source points: none.

## Assumptions

- [R11] Story out-of-scope statements (showing a Coin Dispenser as its own standalone entry; changing how coin links are created or maintained at the source) are recorded as non-normative story context.
- [R12] Confirm whether this story/feature technical consideration is required: No source-backed items. The story's technical considerations (rollup rewrite per feed run, streaming exports in primary-key order, background jobs and audit logging for very large exports) are non-normative context, not behavioral acceptance obligations.

## Notes

- [R13] Source context acceptance:AWSQA18122-76:9: Branch-level and site-level sums attribute each device-day to the device's location as of that business date, so a device move or a coin-link change must be reflected in the affected history.
- [R14] Source context acceptance:AWSQA18122-76:10: Branch and site rollups are rewritten once per feed run for the touched location and day pairs, not once per device-day.
- [R15] Source context acceptance:AWSQA18122-76:11: Any export that carries the device label must stream rows in primary-key order and must not group the whole export in SQL.
- [R16] Source context acceptance:AWSQA18122-76:12: Very large exports run as background jobs under the requesting user's scope and are audit logged.

## Golden Repo Statements

- [R17] GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R18] GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R19] GR-004. Coin Dispenser — A device linked to a TCR; never shown standalone; merged into linked TCR totals; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- [R20] GR-005. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R21] GR-006. Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R22] GR-007. Rollup rows are rewritten once per feed run for the touched (location, day) pairs, not once per device-day, to avoid write contention on branch rows. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R23] GR-009. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', origin VARCHAR(20), -- hub_cluster | workstation | comm_mode | physical_id | manual effective_from DATETIME(3), effective_to NULL, set_by NULL) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R24] GR-010. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R25] GR-011. **Exports stream** raw lines in primary-key order through a server-side cursor; the API pivots denominations into columns and merges coin. Never `GROUP BY` the whole export in SQL: the enterprise 90-day CSV's first row went from _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R26] GR-012. Very large exports run as background jobs, under the requesting user's scope, that write a file to the tenant's bucket; the export is logged by `audit_log_export`, and the file's retention needs Legal review. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R27] GR-013. device_family VARCHAR(8), -- atm | tcr | coin linked BOOLEAN NOT NULL DEFAULT 1, -- coin rows: 0 = unlinked coin _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R28] GR-015. TCR device labels are suffixed with '(+ coins)'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [R29] GR-016. This merging applies to the chart, denomination table, CSV export, and audit report. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging)_
- [R30] GR-018. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R31] GR-021. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R32] GR-022. **An unlinked coin device is not listed as a device**, as the requirement says. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R33] GR-023. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R34] GR-024. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R35] GR-026. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R36] GR-027. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Related to this feature, not this feature's own source:
- [R37] GR-003. The InventoryItem schema's name field carries "(+ coins)" for a TCR with linked coin dispensers. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R38] GR-008. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R39] GR-014. A Coin Dispenser's inventory is rolled into its linked TCR. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- [R40] GR-017. The current inventory items endpoint (GET /inventory/items) returns TCR items with coin dispensers rolled in and an 'Unlinked coin' line for unlinked dispensers. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R41] GR-019. The filename follows the pattern 'Meridian Bank TCR Deposit-Dispense {date}.csv'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)_
- [R42] GR-020. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R43] GR-025. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R44] GR-028. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- [R45] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Data source: settled by GR-005, GR-006, GR-009, GR-010, GR-012, GR-013, GR-021, GR-023, GR-024.
- [R47] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R49] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`))
- [R54] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Architecture questions)
- [R60] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- [R62] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

Decisions needed before coding (not blocking):
- [R63] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R64] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R65] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R66] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R67] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R68] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R69] SQ-001. Confirm whether any API or integration behavior is required for this feature; none is source-backed.
- [R70] SQ-002. Structural context acceptance:AWSQA18122-76:9 and acceptance:AWSQA18122-76:10 apply to this logic; their text is recorded once in Source References.
- [R71] SQ-003. Confirm whether the export, streaming, background-job and audit-logging considerations are in scope as testable requirements for this story.
- [R72] SQ-004. Structural context acceptance:AWSQA18122-76:11 and acceptance:AWSQA18122-76:12 relate to this criterion; their text is recorded once in Source References.
- [R73] SQ-005. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
