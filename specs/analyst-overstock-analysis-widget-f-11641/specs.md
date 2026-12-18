# Feature: As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

The user-story goal is non-normative context only; no verified behavior is established by the supplied evidence.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 28 verified Golden Repo statement(s) (GR-001 to GR-028).

## Scope

In scope: the six behavioral acceptance obligations acceptance:AWSQA18122-22:1 through acceptance:AWSQA18122-22:6 (device listing, entry content, warning colour, empty state, institution isolation, design-system conformance).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: analyst (named in the feature title's user-story statement). This establishes no permissions or behaviors.

## Feature Development Intent

User-story context (non-normative): the analyst wants the Overstock analysis widget to list the 3 worst average discrepancies in order to target the most overstocked devices.

## UI Design & Interaction Contract

- Display, colour, empty-state and design-token/accessibility obligations are stated once in Functional Requirements: acceptance:AWSQA18122-22:2, acceptance:AWSQA18122-22:3, acceptance:AWSQA18122-22:4, acceptance:AWSQA18122-22:6.
- • The widget lists up to the top 3 devices ranked by worst average discrepancy. _(FR-001; Source: acceptance:AWSQA18122-22:1)_
- • Each entry shows device name, branch and average discrepancy. _(FR-002; Source: acceptance:AWSQA18122-22:2)_
- • The average discrepancy is displayed in the warning colour. _(FR-003; Source: acceptance:AWSQA18122-22:3)_
- • When no devices are flagged, the widget displays 'None flagged'. _(FR-004; Source: acceptance:AWSQA18122-22:4)_
- • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears. _(FR-005; Source: acceptance:AWSQA18122-22:5)_

From the Golden Repo:
- GR-001. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-006. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-008. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-015. Every screen specified or built for Cash Intelligence therefore uses Prism components and `--prism-*` tokens; styling outside Prism is a defect to report, not a choice. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Why Prism is the UI layer)_
- GR-016. **Read the bindings, do not guess them.** If the frame binds a Prism token, use that token. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Working from a product Figma file)_
- GR-024. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-025. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-026. One primary action per view; labels are verb phrases; icon-only controls have an accessible name. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-027. Sample data is fictional; never real member names, account numbers or other end-customer data. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-028. Fixing by role, never by value: a finding is resolved by choosing the semantic token or the Prism component, not by matching the pixel or adding a suppression — Agent instructions — SRC-PRISM-UI-001 ai-resources/design.md §Working from a product Figma file _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — What the pattern provides)_

Related to this feature, not this feature's own source:
- GR-005. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-009. The guidance API specification defines a flagged devices table operation, GET /overstock/flagged (listOverstockedDevices), with device, daysDispenseExceeded, daysAnalyzed, avgDiscrepancy, lowestDiscrepancy and highestDiscrepancy per item, default sort -avgDiscrepancy. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_
- GR-011. The DashboardWidget schema carries a 'top' array of listed rows, three for most widgets, plus headline, asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

- Ranking and listing rule is stated once in Functional Requirements (acceptance:AWSQA18122-22:1).

From the Golden Repo:
- GR-004. Threshold settings — downtime threshold (min); dispense-exceeds count; average discrepancy threshold ($); overstock lookback (days); days-until-empty; bill-acceptor days-until-full; unscheduled order threshold; unscheduled order cost ($) — `req-settings.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-012. Scope per §11; InnoDB data-at-rest encryption (or the managed service's); TLS in transit; no secrets in this schema. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-020. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-021. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-022. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_

Related to this feature, not this feature's own source:
- GR-013. None of it goes onto Crossroads: CI publishes no events and runs no journeys in R1, and the platform configuration holds only thresholds, cadences and amounts. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13.1 Staff personal data)_
- GR-014. CI holds no bank-customer data. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md` — Personal data)_
- GR-023. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_

## Data Model & Validation

Institution-scoping of displayed data is stated once in Functional Requirements (acceptance:AWSQA18122-22:5).

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-010. The flagged devices operation reads cash.device_daily_activity and cfg.rule_assignment; items carry device (DeviceRef incl. branch), avgDiscrepancy as Money. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

## Functional Requirements

- [FR1] FR-001. • The widget lists up to the top 3 devices ranked by worst average discrepancy. _(Source: acceptance:AWSQA18122-22:1)_
  - GR-017. The widget shows the flagged device count and the top 3 worst average discrepancies. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [FR2] FR-002. • Each entry shows device name, branch and average discrepancy. _(Source: acceptance:AWSQA18122-22:2)_
  - GR-018. Each listed device shows device name, branch, and average discrepancy in a warning color. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [FR3] FR-003. • The average discrepancy is displayed in the warning colour. _(Source: acceptance:AWSQA18122-22:3)_
- [FR4] FR-004. • When no devices are flagged, the widget displays 'None flagged'. _(Source: acceptance:AWSQA18122-22:4)_
  - GR-019. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [FR5] FR-005. • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears. _(Source: acceptance:AWSQA18122-22:5)_
- [FR6] FR-006. • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system. _(Source: acceptance:AWSQA18122-22:6)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-002. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- GR-007. Service Provider page restriction, navigation hiding and route redirect (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` — Access-Control and Security-Relevant Requirements (extract))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (GR-020, GR-021 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Access-control roles (source-backed, `REQ-CI-ROLE-001`–`004`)); `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-006, GR-019.
- Displayed content (which figures, how many rows, in what order): settled by GR-017.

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
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Common page patterns, mapped)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget lists up to the top 3 devices ranked by worst average discrepancy
**Verify:** • The widget lists up to the top 3 devices ranked by worst average discrepancy.

### Scenario 2: [FR-002] • Each entry shows device name, branch and average discrepancy
**Verify:** • Each entry shows device name, branch and average discrepancy.

### Scenario 3: [FR-003] • The average discrepancy is displayed in the warning colour
**Verify:** • The average discrepancy is displayed in the warning colour.

### Scenario 4: [FR-004] • When no devices are flagged, the widget displays 'None flagged'
**Verify:** • When no devices are flagged, the widget displays 'None flagged'.

### Scenario 5: [FR-005] • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears
**Verify:** • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears.

### Scenario 6: [FR-006] • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system
**Verify:** • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system.

```gherkin
Feature: As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices

  Scenario: FR-001 • The widget lists up to the top 3 devices ranked by worst average discrepancy
    Then • The widget lists up to the top 3 devices ranked by worst average discrepancy

  Scenario: FR-002 • Each entry shows device name, branch and average discrepancy
    Then • Each entry shows device name, branch and average discrepancy

  Scenario: FR-003 • The average discrepancy is displayed in the warning colour
    Then • The average discrepancy is displayed in the warning colour

  Scenario: FR-004 • When no devices are flagged, the widget displays 'None flagged'
    Then • When no devices are flagged, the widget displays 'None flagged'

  Scenario: FR-005 • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears
    Then • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears

  Scenario: FR-006 • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system
    Then • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-22:1 | Scenario 1 | Verify that • The widget lists up to the top 3 devices ranked by worst average discrepancy. |
| FR-002 | acceptance:AWSQA18122-22:2 | Scenario 2 | Verify that • Each entry shows device name, branch and average discrepancy. |
| FR-003 | acceptance:AWSQA18122-22:3 | Scenario 3 | Verify that • The average discrepancy is displayed in the warning colour. |
| FR-004 | acceptance:AWSQA18122-22:4 | Scenario 4 | Verify that • When no devices are flagged, the widget displays 'None flagged'. |
| FR-005 | acceptance:AWSQA18122-22:5 | Scenario 5 | Verify that • Only data belonging to the signed-in institution is shown; no other institution's data or benchmark appears. |
| FR-006 | acceptance:AWSQA18122-22:6 | Scenario 6 | Verify that • The widget uses semantic design tokens and meets the accessibility rules of the Prism design system. |
| GR-001..GR-028 | 28 Golden Repo statements (14 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Golden Repo source OQ-025: whether overstock flagging uses the page Period pill or the configurable lookback (90 days) is unresolved; relevant to which devices the widget lists. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: Golden Repo source OQ-005: non-functional requirements are not stated in the source. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which data source or API provides the widget's data, given that no API operations or entities were extracted?
- Decision needed: Display formatting (GR-020, GR-021 state part of it; decimals or rounding is not stated). Suggested wording: What fields does each of the 3 listed entries show (device name, branch, discrepancy value, formatting)? (Display formatting is only partly settled by GR-020, GR-021 (decimals or rounding not stated))
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may see the widget, and how are branch/site or other scoping rules applied?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How is "average discrepancy" defined and computed per device, and over what period or lookback?
- SQ-002. What does "worst" mean (highest absolute discrepancy, highest positive overstock, or another ordering), and how are ties handled?
- SQ-003. Which devices are included (ATMs, TCRs, or both), and does a Device Type filter apply to the widget?
- SQ-004. Does the widget link or navigate to a detail page when interacted with?

## Source References

- feature:11641 — feature: As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices
- story:AWSQA18122-22 — story: As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices
- acceptance:AWSQA18122-22:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-22:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-22:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-22:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-22:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-22:6 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 33 verdict(s) logged, 1 ignored (invalid entry); changed: 3 statement(s) moved to related; 7 suggestion(s) dropped.
