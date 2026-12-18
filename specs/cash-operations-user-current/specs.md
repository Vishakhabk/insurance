# Feature: As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 3 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-003) and 18 verified Golden Repo statement(s) (GR-001 to GR-018).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor named in the feature title: a cash operations user. This names the persona only; no permissions or behaviors are established because no behavioral acceptance is owned.
No other source-backed items.

## Feature Development Intent

User-story context (non-normative): the cash operations user wants the Current device inventory widget to show total cash across all devices to see the overall cash position at a glance.

## UI Design & Interaction Contract

Display obligations are stated once in Functional Requirements (acceptance:AWSQA18122-14:1, acceptance:AWSQA18122-14:2, acceptance:AWSQA18122-14:3). No other source-backed UI items.
- • The widget displays the total cash across all devices. _(FR-001; Source: acceptance:AWSQA18122-14:1)_
- • A total that has cents is rounded for display so no decimal digits appear. _(FR-003; Source: acceptance:AWSQA18122-14:3)_

From the Golden Repo:
- GR-009. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_

Related to this feature, not this feature's own source:
- GR-008. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-016. Current device inventory — `/inventory` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The architecture's DashboardWidget schema carries a free-form headline object holding the widget's totals, plus an asOf freshness value and a configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-005. The architecture's AsOf schema gives the freshness (at, basis live | last_eod) of a current value, relevant to a cash total that mixes ATM last-EOD and TCR live inventory. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-017. The inventory summary operation returns totalDevices and totalCash (Money) with asOf and appliedFilters; whether the cards follow the Device Type filter is open (source OQ-016). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-018. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Business Logic & Rules

Rules are stated once in Functional Requirements (acceptance:AWSQA18122-14:1, acceptance:AWSQA18122-14:2, acceptance:AWSQA18122-14:3). No additional source-backed rules.

From the Golden Repo:
- GR-003. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-004. **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_

Related to this feature, not this feature's own source:
- GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-007. Vault minimum (default rule) — $25,000 — Cash Order Management _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-015. Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_

## Data Model & Validation

From the Golden Repo:
- GR-002. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. device_inventory_current.total_amount — D — Σ lines.amount _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-011. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-012. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-013. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

## Functional Requirements

- [FR1] FR-001. • The widget displays the total cash across all devices. _(Source: acceptance:AWSQA18122-14:1)_
- [FR2] FR-002. • The total is formatted as USD with no decimal places. _(Source: acceptance:AWSQA18122-14:2)_
  - GR-014. The widget displays total cash across all devices, formatted as USD with no decimal places. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- [FR3] FR-003. • A total that has cents is rounded for display so no decimal digits appear. _(Source: acceptance:AWSQA18122-14:3)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-002, GR-003, GR-004, GR-010, GR-011, GR-012, GR-013.
- Display formatting: settled by GR-009, GR-014, GR-002.
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget displays the total cash across all devices
**Verify:** • The widget displays the total cash across all devices.

### Scenario 2: [FR-002] • The total is formatted as USD with no decimal places
**Verify:** • The total is formatted as USD with no decimal places.

### Scenario 3: [FR-003] • A total that has cents is rounded for display so no decimal digits appear
**Verify:** • A total that has cents is rounded for display so no decimal digits appear.

```gherkin
Feature: As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance

  Scenario: FR-001 • The widget displays the total cash across all devices
    Then • The widget displays the total cash across all devices

  Scenario: FR-002 • The total is formatted as USD with no decimal places
    Then • The total is formatted as USD with no decimal places

  Scenario: FR-003 • A total that has cents is rounded for display so no decimal digits appear
    Then • A total that has cents is rounded for display so no decimal digits appear
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-14:1 | Scenario 1 | Verify that • The widget displays the total cash across all devices. |
| FR-002 | acceptance:AWSQA18122-14:2 | Scenario 2 | Verify that • The total is formatted as USD with no decimal places. |
| FR-003 | acceptance:AWSQA18122-14:3 | Scenario 3 | Verify that • A total that has cents is rounded for display so no decimal digits appear. |
| GR-001..GR-018 | 18 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: How does branch/site or role scoping apply to the total for the cash operations user?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which device types (ATM, TCR, TCD, coin dispensers) are included in the total cash across all devices?
- SQ-002. Which inventory basis is used for the total (live versus last approved EOD) and how is freshness shown?
- SQ-003. What API operation and response shape supply the widget total, and what are its error and empty-state behaviors? (Data source is settled by GR-002, GR-003, GR-004, GR-010, GR-011, GR-012, GR-013)
- SQ-004. Does the total cover all devices in the institution or only the currently selected scope or filters?
- SQ-005. Which basis applies for the total: TCR live inventory and ATM last end-of-day, as recorded in guidance, or another basis?

Resolved by a verified Golden Repo statement:
- RS-1. Which data entities supply the figure, and how is currency formatting, rounding and zero-device handling defined? — resolved by GR-009, GR-014, GR-002: GR-009: Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). GR-014: The widget displays total cash across all devices, formatted as USD with no decimal places. GR-002: cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4),

## Source References

- feature:11633 — feature: As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance
- story:AWSQA18122-14 — story: As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance
- acceptance:AWSQA18122-14:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-14:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-14:3 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 12 verdict(s) logged; no change.
