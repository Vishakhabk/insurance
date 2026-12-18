## Functional Acceptance Criteria

Non-normative story context (not an obligation): the story's stated desired state is that the Current device inventory widget displays the total cash across all devices as a single headline value.

**Open Questions**
- [R1] acceptance:AWSQA18122-14:1: • The widget displays the total cash across all devices. _(FR-001)_
- [R2] acceptance:AWSQA18122-14:2: • The total is formatted as USD with no decimal places. _(FR-002)_
- [R3] acceptance:AWSQA18122-14:3: • A total that has cents is rounded for display so no decimal digits appear. _(FR-003)_

## UI Acceptance Criteria

Non-normative story context (not an obligation): the story's key functionality notes that the total is formatted as USD with no decimal places.

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R4] feature:11633 — "As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance" (feature title/user story). Parent epic: 11620, Cash Intelligence Dashboard and Widget Navigation (AWSQA18122-1). Selected work items: 11620, 11633.
Reference-only acceptance source points: none. Structural context acceptance source points: none.

- [R5] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R6] acceptance:AWSQA18122-14:1, acceptance:AWSQA18122-14:2 and acceptance:AWSQA18122-14:3 trace to parent story:AWSQA18122-14 (story ID 11633).

## Assumptions

- [R7] The primary story persona is a cash operations user; this establishes no permissions or behaviors beyond the story statement.

## Notes

- [R8] Non-normative user-story context: the cash operations user wants an at-a-glance overall cash position on the Current device inventory widget. This is narrative context only and is not an acceptance obligation.
- [R9] None are listed.

## Golden Repo Statements

- [R10] GR-002. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R11] GR-003. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R12] GR-004. **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R13] GR-009. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R14] GR-010. device_inventory_current.total_amount — D — Σ lines.amount _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R15] GR-011. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R16] GR-012. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R17] GR-013. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R18] GR-014. The widget displays total cash across all devices, formatted as USD with no decimal places. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

Related to this feature, not this feature's own source:
- [R19] GR-001. The architecture's DashboardWidget schema carries a free-form headline object holding the widget's totals, plus an asOf freshness value and a configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R20] GR-005. The architecture's AsOf schema gives the freshness (at, basis live | last_eod) of a current value, relevant to a cash total that mixes ATM last-EOD and TCR live inventory. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R21] GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R22] GR-007. Vault minimum (default rule) — $25,000 — Cash Order Management _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R23] GR-008. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R24] GR-015. Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- [R25] GR-016. Current device inventory — `/inventory` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R26] GR-017. The inventory summary operation returns totalDevices and totalCash (Money) with asOf and appliedFilters; whether the cards follow the Device Type filter is open (source OQ-016). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R27] GR-018. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Decision checklist:
- [R28] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R29] Data source: settled by GR-002, GR-003, GR-004, GR-010, GR-011, GR-012, GR-013.
- [R30] Display formatting: settled by GR-009, GR-014, GR-002.
- [R31] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security).
- [R32] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R35] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R36] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R37] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R38] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R43] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

Decisions needed before coding (not blocking):
- [R45] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R46] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: What exactly must the "total cash across all devices" value include (for example ATMs, TCRs, coin dispensers, which bin roles) and how is it scoped (all devices vs. the user's assigned branches/sites)? This is not specified by the owned source.
- [R47] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R48] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R49] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R50] SQ-001. Is the "total cash across all devices" the current inventory total or another measure, and what is its as-of/freshness behavior?
- [R51] SQ-002. What should the widget show when no device data is available (empty, zero, or an error/placeholder state)?
- [R52] SQ-003. Which endpoint or data source supplies the total cash value to the widget? (GR-002, GR-003, GR-004, GR-010, GR-011, GR-012, GR-013 settle this category but do not mention "widget")
- [R53] SQ-004. How is the total aggregated across devices, and how are unlinked or partially available devices handled?

Open questions resolved by a verified Golden Repo statement:
- [R54] RS-1. Confirm that the USD, no-decimal-places formatting is a required acceptance criterion; it is stated only in the story's key functionality narrative, not in a behavioral acceptance obligation. — resolved by GR-009, GR-014, GR-002: GR-009: Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). GR-014: The widget displays total cash across all devices, formatted as USD with no decimal places. GR-002: cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4),
- [R55] RS-2. How is the total across all devices calculated (summing current inventory per device, rounding of the USD value to whole dollars, handling of devices with missing or stale data)? — resolved by GR-009, GR-014, GR-002: GR-009: Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). GR-014: The widget displays total cash across all devices, formatted as USD with no decimal places. GR-002: cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4),
