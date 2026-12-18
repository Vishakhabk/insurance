# Feature: As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 3 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-003) and 24 verified Golden Repo statement(s) (GR-001 to GR-024).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (from the structured user story): cash operations user. This establishes no permissions or behaviors.
- No source-backed permission items. Role scoping is recorded as an Open Question.

## Feature Development Intent

User-story context (non-normative): the cash operations user wants the Current device inventory widget to list the top 3 devices by cash on hand to see where most cash is held.

## UI Design & Interaction Contract

- • The widget lists exactly the top 3 devices ranked by cash on hand, highest first. _(FR-001; Source: acceptance:AWSQA18122-15:1)_
- • Each listed device shows its device name, branch name and cash amount. _(FR-002; Source: acceptance:AWSQA18122-15:2)_

From the Golden Repo:
- GR-010. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-022. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-023. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Related to this feature, not this feature's own source:
- GR-003. An inventory item name for a TCR with linked coin dispensers carries the '(+ coins)' suffix. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-011. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-020. The widget displays total cash across all devices, formatted as USD with no decimal places. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The OpenAPI DashboardWidget schema carries a 'top' array of listed rows (three for most widgets) with headline, asOf and configVersion; no endpoint path for the Current device inventory widget is named in the delivered chunk. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-021. The ci-service OpenAPI defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget) with widget enum value current-inventory, roles admin and user, returning a DashboardWidget; widget totals and top-3 lists are computed at request time. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

## Business Logic & Rules

Ranking, per-device fields and currency formatting are stated once in Functional Requirements; no additional source-backed rules.

From the Golden Repo:
- GR-007. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-008. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-012. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

Related to this feature, not this feature's own source:
- GR-013. Coin Dispenser — Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

## Data Model & Validation

From the Golden Repo:
- GR-006. cash.device_inventory_current (tenant_id, device_id PK, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-014. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-015. device_inventory_current.total_amount — D — Σ lines.amount _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-016. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-017. ref.device (device_id INT PK, tenant_id, location_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-024. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-002. InventoryItem schema has kind (region, branch, site, device, unlinked_coin), name, cash (Money) and asOf (AsOf); a device item also carries a DeviceRef. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-004. Cash amounts are USD decimal strings with up to 4 decimals; the page formats them. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-005. Current inventory freshness is expressed as an AsOf with basis live or last_eod; ATMs show last approved EOD with its time. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Functional Requirements

- [FR1] FR-001. • The widget lists exactly the top 3 devices ranked by cash on hand, highest first. _(Source: acceptance:AWSQA18122-15:1)_
  - GR-018. The widget lists the top 3 devices by cash on hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [FR2] FR-002. • Each listed device shows its device name, branch name and cash amount. _(Source: acceptance:AWSQA18122-15:2)_
  - GR-019. Each listed device shows device name, branch name, and cash amount. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [FR3] FR-003. • Cash amounts are formatted as USD. _(Source: acceptance:AWSQA18122-15:3)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-009. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-006, GR-007, GR-012, GR-014, GR-015, GR-016, GR-017.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): settled by GR-018.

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
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget lists exactly the top 3 devices ranked by cash on hand, highest first
**Verify:** • The widget lists exactly the top 3 devices ranked by cash on hand, highest first.

### Scenario 2: [FR-002] • Each listed device shows its device name, branch name and cash amount
**Verify:** • Each listed device shows its device name, branch name and cash amount.

### Scenario 3: [FR-003] • Cash amounts are formatted as USD
**Verify:** • Cash amounts are formatted as USD.

```gherkin
Feature: As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held

  Scenario: FR-001 • The widget lists exactly the top 3 devices ranked by cash on hand, highest first
    Then • The widget lists exactly the top 3 devices ranked by cash on hand, highest first

  Scenario: FR-002 • Each listed device shows its device name, branch name and cash amount
    Then • Each listed device shows its device name, branch name and cash amount

  Scenario: FR-003 • Cash amounts are formatted as USD
    Then • Cash amounts are formatted as USD
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-15:1 | Scenario 1 | Verify that • The widget lists exactly the top 3 devices ranked by cash on hand, highest first. |
| FR-002 | acceptance:AWSQA18122-15:2 | Scenario 2 | Verify that • Each listed device shows its device name, branch name and cash amount. |
| FR-003 | acceptance:AWSQA18122-15:3 | Scenario 3 | Verify that • Cash amounts are formatted as USD. |
| GR-001..GR-024 | 24 Golden Repo statements (13 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: What role/branch scoping applies to the devices listed for Admin, User and Service Provider roles?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What does the widget show when fewer than 3 devices exist, when data is loading, or on error? (Displayed content is settled by GR-018)
- SQ-002. Does selecting a device row navigate anywhere, and to which route?
- SQ-003. What freshness/as-of indicator must the widget display for current inventory?
- SQ-004. Does the top-3 ranking include both ATMs and TCRs, and should a linked Coin Dispenser's cash be included in its TCR's amount? (GR-018 settle this category but do not mention "ranking")
- SQ-005. How are the top 3 devices ranked (by total current cash), how are ties broken, and are ATMs, TCRs, and coin dispensers all included?
- SQ-006. How is "cash on hand" defined for ranking (for example, current inventory total versus last end-of-day for ATMs), and how are ties between devices handled?

Resolved by a verified Golden Repo statement:
- RS-1. Which data source defines "cash on hand" per device, and which entities does the widget read? — resolved by GR-006, GR-007, GR-012, GR-014, GR-015, GR-016, GR-017: GR-006: cash.device_inventory_current (tenant_id, device_id PK, GR-007: **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. GR-012: **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts:

## Source References

- feature:11634 — feature: As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held
- story:AWSQA18122-15 — story: As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held
- acceptance:AWSQA18122-15:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-15:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-15:3 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 21 verdict(s) logged; changed: 1 settled decision(s) reopened; 2 resolved question(s) reopened; 1 suggestion(s) dropped.
