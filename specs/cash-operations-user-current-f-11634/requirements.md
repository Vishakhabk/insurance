## Functional Acceptance Criteria

Non-normative story context (not an acceptance obligation): the story describes a Current device inventory widget that lists the three devices with the highest cash on hand, each entry showing device name, branch name and cash amount.

- [R1] acceptance:AWSQA18122-15:1: • The widget lists exactly the top 3 devices ranked by cash on hand, highest first. _(FR-001)_
- [R2] acceptance:AWSQA18122-15:2: • Each listed device shows its device name, branch name and cash amount. _(FR-002)_
- [R3] acceptance:AWSQA18122-15:3: • Cash amounts are formatted as USD. _(FR-003)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R4] feature:11634 — Feature "As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held" (state: New). Source epic: 11620 "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1).

- [R5] acceptance:AWSQA18122-15:1 → parent story:AWSQA18122-15 (story ID 11634)
- [R6] acceptance:AWSQA18122-15:2 → parent story:AWSQA18122-15 (story ID 11634)
- [R7] acceptance:AWSQA18122-15:3 → parent story:AWSQA18122-15 (story ID 11634)

## Assumptions

- [R8] No application channel is inferred from narrative.

## Notes

- [R9] Non-normative context: the feature title expresses an intent for a top-3-by-cash-on-hand listing in the Current device inventory widget.
- [R10] Golden Repo guidance was reviewed as reference material only and is not stated here as requirements.

## Golden Repo Statements

- [R11] GR-006. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R12] GR-007. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R13] GR-008. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R14] GR-010. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- [R15] GR-012. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R16] GR-014. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R17] GR-015. device_inventory_current.total_amount — D — Σ lines.amount _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R18] GR-016. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R19] GR-017. ref.device (device_id INT PK, tenant_id, location_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- [R20] GR-018. The widget lists the top 3 devices by cash on hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [R21] GR-019. Each listed device shows device name, branch name, and cash amount. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [R22] GR-022. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R23] GR-023. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R24] GR-024. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R25] GR-001. The OpenAPI DashboardWidget schema carries a 'top' array of listed rows (three for most widgets) with headline, asOf and configVersion; no endpoint path for the Current device inventory widget is named in the delivered chunk. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R26] GR-002. InventoryItem schema has kind (region, branch, site, device, unlinked_coin), name, cash (Money) and asOf (AsOf); a device item also carries a DeviceRef. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R27] GR-003. An inventory item name for a TCR with linked coin dispensers carries the '(+ coins)' suffix. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R28] GR-004. Cash amounts are USD decimal strings with up to 4 decimals; the page formats them. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R29] GR-005. Current inventory freshness is expressed as an AsOf with basis live or last_eod; ATMs show last approved EOD with its time. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R30] GR-009. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R31] GR-011. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R32] GR-013. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R33] GR-020. The widget displays total cash across all devices, formatted as USD with no decimal places. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [R34] GR-021. The ci-service OpenAPI defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget) with widget enum value current-inventory, roles admin and user, returning a DashboardWidget; widget totals and top-3 lists are computed at request time. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

Decision checklist:
- [R35] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Data source: settled by GR-006, GR-007, GR-012, GR-014, GR-015, GR-016, GR-017.
- [R37] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R38] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory).
- [R39] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Displayed content (which figures, how many rows, in what order): settled by GR-018.

Retrieved for this feature but not used as a statement (read before building):
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R43] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- [R52] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

Decisions needed before coding (not blocking):
- [R53] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R54] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R55] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R56] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R57] Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R58] SQ-001. Confirm the UI acceptance criteria for the widget entries (device name, branch name and cash amount), including cash amount formatting and empty or loading states.
- [R59] SQ-002. Confirm how "cash on hand" is defined for ranking (for example, treatment of linked coin devices and ATM versus TCR basis), as no behavioral acceptance addresses it.

Open questions resolved by a verified Golden Repo statement:
- [R60] RS-1. Which API operation, if any, supplies the Current device inventory widget data? — resolved by GR-006, GR-007, GR-012, GR-014, GR-015, GR-016, GR-017: GR-006: cash.device_inventory_current (tenant_id, device_id PK, GR-007: **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. GR-012: **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts:
