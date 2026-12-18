# Feature: As an analyst, I want the Overstock analysis widget to show total cash overage and flagged device count so that I can size the excess cash problem
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 11640 (non-normative user-story context): an analyst wants the Overstock analysis widget to show total cash overage and flagged device count so that the excess cash problem can be sized.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 27 verified Golden Repo statement(s) (GR-001 to GR-027).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): analyst. No permission matrix is inferred.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-011. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): size the excess cash problem by presenting total cash overage and flagged device count in the Overstock analysis widget. No acceptance-backed intent beyond this.

## UI Design & Interaction Contract

- • The widget displays the total cash overage in USD across flagged devices. _(FR-001; Source: acceptance:AWSQA18122-21:1)_
- • The widget displays the number of flagged devices. _(FR-003; Source: acceptance:AWSQA18122-21:3)_
- • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested. _(FR-004; Source: acceptance:AWSQA18122-21:4)_

From the Golden Repo:
- GR-014. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-020. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-023. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-026. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- GR-016. Dashboard — Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` — Widget totals and top 3s _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-022. The widget shows the flagged device count and the top 3 worst average discrepancies. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-027. The OpenAPI specification describes GET /overstock/summary returning overstockedDevices, excessCash, annualCostOfExcessCash, incompleteDays and configVersion, excluding incomplete device-days and counting them. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

## Business Logic & Rules

The rules are those stated in Functional Requirements: acceptable-discrepancy handling per device occurs before overage inclusion (acceptance:AWSQA18122-21:2), and mismatched days are marked incomplete with a backfill requested (acceptance:AWSQA18122-21:4). No other source-backed rules.

From the Golden Repo:
- GR-001. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-002. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-003. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-004. Excluded from Overstock Analysis; the Device Usage widget lists non-coin-dispenser devices. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-005. Overstock dispense-exceeds count — 10 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-006. Overstock average discrepancy — $20,000 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-007. Overstock lookback — 90 days — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-008. Acceptable discrepancy (default rule) — $5,000 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-018. A difference in a count or a digest is a break: it alarms, marks the days incomplete and requests a backfill (§5.2). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_

Related to this feature, not this feature's own source:
- GR-009. Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-04 Annual cost of excess cash (REQ-CI-OSA-002, -003))_
- GR-017. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_

## Data Model & Validation

No entities were extracted for this feature (blueprint entities is empty). No source-backed items beyond the day-level completeness check in acceptance:AWSQA18122-21:4.

From the Golden Repo:
- GR-012. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-013. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-015. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-019. device_daily_activity.is_complete — D — CI rule: no open reconciliation break, no unresolved quarantined row of the device-day, and every serving feed's lowest `source_watermark_at` past day end + lag _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

## Functional Requirements

- [FR1] FR-001. • The widget displays the total cash overage in USD across flagged devices. _(Source: acceptance:AWSQA18122-21:1)_
  - GR-021. The widget displays total cash overage (USD) across flagged devices, accounting for per-device acceptable-discrepancy rules. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [FR2] FR-002. • Each device's acceptable-discrepancy rule is applied before its overage is included in the total. _(Source: acceptance:AWSQA18122-21:2)_
  - GR-024. The acceptable amount is subtracted from a device's average discrepancy before overstock flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-005 — Settings - Acceptable Discrepancy Rules)_
  - GR-025. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- [FR3] FR-003. • The widget displays the number of flagged devices. _(Source: acceptance:AWSQA18122-21:3)_
- [FR4] FR-004. • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested. _(Source: acceptance:AWSQA18122-21:4)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-010. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (GR-001, GR-002, GR-006, GR-008, GR-021 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-023.
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label:)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget displays the total cash overage in USD across flagged devices
**Verify:** • The widget displays the total cash overage in USD across flagged devices.

### Scenario 2: [FR-002] • Each device's acceptable-discrepancy rule is applied before its overage is included in the total
**Verify:** • Each device's acceptable-discrepancy rule is applied before its overage is included in the total.

### Scenario 3: [FR-003] • The widget displays the number of flagged devices
**Verify:** • The widget displays the number of flagged devices.

### Scenario 4: [FR-004] • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested
**Verify:** • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested.

```gherkin
Feature: As an analyst, I want the Overstock analysis widget to show total cash overage and flagged device count so that I can size the excess cash problem

  Scenario: FR-001 • The widget displays the total cash overage in USD across flagged devices
    Then • The widget displays the total cash overage in USD across flagged devices

  Scenario: FR-002 • Each device's acceptable-discrepancy rule is applied before its overage is included in the total
    Then • Each device's acceptable-discrepancy rule is applied before its overage is included in the total

  Scenario: FR-003 • The widget displays the number of flagged devices
    Then • The widget displays the number of flagged devices

  Scenario: FR-004 • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested
    Then • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-21:1 | Scenario 1 | Verify that • The widget displays the total cash overage in USD across flagged devices. |
| FR-002 | acceptance:AWSQA18122-21:2 | Scenario 2 | Verify that • Each device's acceptable-discrepancy rule is applied before its overage is included in the total. |
| FR-003 | acceptance:AWSQA18122-21:3 | Scenario 3 | Verify that • The widget displays the number of flagged devices. |
| FR-004 | acceptance:AWSQA18122-21:4 | Scenario 4 | Verify that • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested. |
| GR-001..GR-027 | 27 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Whether the "analyst" actor is a distinct role or a descriptive label for Admin/User is not stated (source OQ-012). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which data source or API operation provides the total cash overage and flagged device count for the widget?
- Decision needed: Display formatting (GR-001, GR-002, GR-006, GR-008, GR-021 state part of it; decimals or rounding is not stated). Suggested wording: How is total cash overage computed after applying each device's acceptable discrepancy, and how is rounding/currency formatting (USD) handled? (Display formatting is only partly settled by GR-001, GR-002, GR-006, GR-008, GR-021 (decimals or rounding not stated))
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. How is "total cash overage" defined for the widget (for example, sum of effective average discrepancy over flagged devices versus another measure)?
- SQ-002. What are the display format, empty state, and loading/error states of the widget? (Display formatting is only partly settled by GR-001, GR-002, GR-006, GR-008, GR-021 (decimals or rounding not stated); Empty state is settled by GR-023)
- SQ-003. Where does the widget navigate when clicked, if anywhere?

## Source References

- feature:11640 — feature: As an analyst, I want the Overstock analysis widget to show total cash overage and flagged device count so that I can size the excess cash problem
- story:AWSQA18122-21 — story: As an analyst, I want the Overstock analysis widget to show total cash overage and flagged device count so that I can size the excess cash problem
- acceptance:AWSQA18122-21:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-21:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-21:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-21:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 28 verdict(s) logged; changed: 1 statement(s) moved to related; 1 settled decision(s) reopened; 1 resolved question(s) reopened; 3 suggestion(s) dropped.
