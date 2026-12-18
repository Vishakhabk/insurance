## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-21:1: • The widget displays the total cash overage in USD across flagged devices. _(FR-001)_
- [R2] acceptance:AWSQA18122-21:3: • The widget displays the number of flagged devices. _(FR-003)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**
- [R3] acceptance:AWSQA18122-21:2: • Each device's acceptable-discrepancy rule is applied before its overage is included in the total. _(FR-002)_
- [R4] acceptance:AWSQA18122-21:4: • Days whose source row count or content digest does not match staging are marked incomplete and a backfill is requested. _(FR-004)_

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R5] Blueprint: no apiOperations or entities admitted.

- [R6] acceptance:AWSQA18122-21:1 (parent story:AWSQA18122-21) — Functional Acceptance Criteria
- [R7] acceptance:AWSQA18122-21:2 (parent story:AWSQA18122-21) — Business Logic and Data Acceptance Criteria
- [R8] acceptance:AWSQA18122-21:3 (parent story:AWSQA18122-21) — Functional Acceptance Criteria
- [R9] acceptance:AWSQA18122-21:4 (parent story:AWSQA18122-21) — Business Logic and Data Acceptance Criteria

## Assumptions

Not specified in the source.

## Notes

- [R10] Non-normative: the feature title expresses the user-story goal that an analyst can size the excess cash problem from the Overstock analysis widget. It is context only and carries no verified behavior.
- [R11] The Open Questions raised in the sections above remain unresolved: widget acceptance criteria, widget placement and UI, supplying API operation, and calculation rules for total cash overage and flagged device count.

## Golden Repo Statements

- [R12] GR-001. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R13] GR-002. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R14] GR-003. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- [R15] GR-004. Excluded from Overstock Analysis; the Device Usage widget lists non-coin-dispenser devices. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- [R16] GR-005. Overstock dispense-exceeds count — 10 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R17] GR-006. Overstock average discrepancy — $20,000 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R18] GR-007. Overstock lookback — 90 days — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R19] GR-008. Acceptable discrepancy (default rule) — $5,000 — Overstock Analysis _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R20] GR-012. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R21] GR-013. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R22] GR-014. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R23] GR-015. Overstock Analysis — Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule — Flags, annual cost of excess cash _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R24] GR-018. A difference in a count or a digest is a break: it alarms, marks the days incomplete and requests a backfill (§5.2). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- [R25] GR-019. device_daily_activity.is_complete — D — CI rule: no open reconciliation break, no unresolved quarantined row of the device-day, and every serving feed's lowest `source_watermark_at` past day end + lag _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R26] GR-020. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R27] GR-021. The widget displays total cash overage (USD) across flagged devices, accounting for per-device acceptable-discrepancy rules. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R28] GR-023. When no devices are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R29] GR-024. The acceptable amount is subtracted from a device's average discrepancy before overstock flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-005 — Settings - Acceptable Discrepancy Rules)_
- [R30] GR-025. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md` — REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table)_
- [R31] GR-026. Overstock analysis — `/overstock` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- [R32] GR-009. Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-04 Annual cost of excess cash (REQ-CI-OSA-002, -003))_
- [R33] GR-010. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R34] GR-011. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R35] GR-016. Dashboard — Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` — Widget totals and top 3s _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R36] GR-017. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- [R37] GR-022. The widget shows the flagged device count and the top 3 worst average discrepancies. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- [R38] GR-027. The OpenAPI specification describes GET /overstock/summary returning overstockedDevices, excessCash, annualCostOfExcessCash, incompleteDays and configVersion, excluding incomplete device-days and counting them. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Overstock Analysis)_

Decision checklist:
- [R39] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Display formatting: **Decision needed** (GR-001, GR-002, GR-006, GR-008, GR-021 state part of it; decimals or rounding is not stated).
- [R42] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security).
- [R43] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R44] Empty state: settled by GR-023.
- [R45] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R47] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-09 Branch flagging for uneven cash distribution (`REQ-CI-BCP-004`))
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label:)
- [R54] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R57] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (each line names what it is for: a region or branch (location) or a device)

Golden Repo questions, conflicts and decisions:
- [R58] [BLOCKING] Question: Whether the "analyst" actor is a distinct role or a descriptive label for Admin/User is not stated (source OQ-012).

Decisions needed before coding (not blocking):
- [R59] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R60] Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Where does the widget appear (for example, on the Cash Intelligence Dashboard), and what are its layout, labels, and navigation behavior? The source evidence names the parent epic "Cash Intelligence Dashboard and Widget Navigation" but supplies no widget UI acceptance.
- [R61] Decision needed: Display formatting (GR-001, GR-002, GR-006, GR-008, GR-021 state part of it; decimals or rounding is not stated). Suggested wording: Exactly how is overage computed per flagged device after applying its acceptable discrepancy (formula, rounding, treatment of devices with no discrepancy rule)? (Display formatting is only partly settled by GR-001, GR-002, GR-006, GR-008, GR-021 (decimals or rounding not stated))
- [R62] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R63] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: The data retrieval contract (endpoints, request/response, error behavior) used by the widget to obtain the total cash overage and flagged device count is unspecified.
- [R64] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R65] SQ-001. What are the verifiable acceptance criteria for displaying total cash overage (USD) and flagged device count in the Overstock analysis widget?
- [R66] SQ-002. What criteria define a "flagged" device for the widget count?
- [R67] SQ-003. How should overage figures be presented for days marked incomplete after a feed break, given the story's technical note on source/staging reconciliation? The story note is not behavioral acceptance, so presentation behavior is unconfirmed.
- [R68] SQ-004. Are there performance, freshness or reconciliation (count/digest break) expectations for the widget that should be testable? The story's technical considerations are not behavioral acceptance.
