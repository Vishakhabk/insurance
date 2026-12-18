## Functional Acceptance Criteria

Non-normative user-story context (not an obligation): the story states the goal that a cash operations user wants the Cash order management widget to list ATMs whose bill acceptor is nearly full so that emptying can be scheduled. The story narrative mentions an 'Acceptor emptying' section, the top three ATMs, days until full or 'Full now', device name and branch, and a 'None urgent' state; these are story narrative only and are not promoted to acceptance criteria.

**Open Questions**
- [R1] acceptance:AWSQA18122-20:1: • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity. _(NFR-001)_
- [R2] acceptance:AWSQA18122-20:2: • Each entry shows device name, branch and either days until full or 'Full now'. _(FR-001)_
- [R3] acceptance:AWSQA18122-20:3: • An ATM already at capacity shows 'Full now'. _(NFR-002)_
- [R4] acceptance:AWSQA18122-20:4: • When no devices qualify, the section displays 'None urgent'. _(FR-002)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] acceptance:AWSQA18122-20:1 — parent story:AWSQA18122-20 (Story ID 11639); behavioral obligation.
- [R6] acceptance:AWSQA18122-20:2 — parent story:AWSQA18122-20 (Story ID 11639); behavioral obligation.
- [R7] acceptance:AWSQA18122-20:3 — parent story:AWSQA18122-20 (Story ID 11639); behavioral obligation.
- [R8] acceptance:AWSQA18122-20:4 — parent story:AWSQA18122-20 (Story ID 11639); behavioral obligation.

## Assumptions

Not specified in the source.

## Notes

Not specified in the source.

## Golden Repo Statements

- [R9] GR-001. The Cash Order Management levels endpoint serves an 'atm-acceptor' panel (path parameter panel enum: atm-cash, branch-cash, atm-acceptor) that lists bill acceptor status rows. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R10] GR-002. Acceptor panel default sort is most urgent first by daysUntilFull; the default is proposed, not named in requirements. _(Golden Repo proposed, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R11] GR-004. No deposit line is written for ATMs, and ATM days-until-full is not computed unless a real source is found (§16 Q16). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- [R12] GR-005. Bill acceptor status (BAP-69) — days until full = (capacity − acceptor notes) ÷ forecast deposit notes/day. **Not computed for ATMs in R1**: acceptor fill has no source (§7.1, §16 Q16) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- [R13] GR-006. device_projection.projected_full_date, days_until_full (ATM) — N — No ATM acceptor-fill source _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R14] GR-008. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R15] GR-009. The summary endpoint returns acceptorsFillingSoon (ATMs projected to fill within the days-until-full threshold), which is null in R1 because there is no acceptor fill source. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R16] GR-010. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R17] GR-014. ATM Bill Acceptor Status: ATMs projected to reach bill acceptor capacity within the days-until-full threshold (default 3 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- [R18] GR-015. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- [R19] GR-016. Bill acceptor days-until-full threshold — 3 days — Cash Order Management _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R20] GR-018. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R21] GR-019. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Related to this feature, not this feature's own source:
- [R22] GR-003. The atm-acceptor panel exposes sortable fields device, region, branch, notes, daysUntilFull; the endpoint reads cash.device_projection and cash.device_inventory_current. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- [R23] GR-007. device_inventory_current_line (ATM acceptor notes) — N — No source: CO records no deposit-bin removal. No line is written _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R24] GR-011. The 'Acceptor emptying' section lists the top 3 ATMs projected to reach bill acceptor capacity, showing days until full (or 'Full now'). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R25] GR-012. Each listed device shows device name, branch, and the relevant metric. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R26] GR-013. When a section has no urgent devices, it displays 'None urgent'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- [R27] GR-017. A slider sets the bill acceptor days-until-full threshold, ranging 1 to 10. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-006 — Settings - Cash Order Thresholds)_
- [R28] GR-020. A table lists ATMs projected to reach bill acceptor capacity within the configurable days-until-full threshold. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-005 — Cash Order Management - ATM Bill Acceptor Status)_

Decision checklist:
- [R29] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R30] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R31] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R33] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R36] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R37] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R38] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R39] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R40] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R41] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label: > REQ-CI-ARH-005 — ATM Cash Replenish History - Flagged ATMs Table)
- [R44] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- [R46] `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` (Domain Model > Device types named in the source)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

Golden Repo questions, conflicts and decisions:
- [R48] [BLOCKING] Conflict: The story requires listing ATMs with days until full, or 'Full now', but and state that ATM acceptor fill has no source and ATM days_until_full is not computed, so the feature's displayed content cannot be produced from the described data.
- [R49] [BLOCKING] Conflict: The widget must show days until full for ATMs, but the api-contract guidance states daysUntilFull stays null for ATMs (open question Q16), so the data the service provides cannot yet produce the figure the widget must display.

Decisions needed before coding (not blocking):
- [R50] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R51] Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Confirm which API or data source supplies bill acceptor capacity and days-until-full for ATMs. Golden Repo guidance (reference only, not an obligation) indicates ATM acceptor fill has no source in release 1 and days-until-full is null for ATMs until that is answered; this conflicts with the story's expectation of listing ATMs by days until full.
- [R52] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R53] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R54] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R55] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What is the required presentation of the ATM list in the Cash order management widget (columns, ordering, empty state, and any navigation or drill-down from a listed ATM)?
- [R56] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: How is the ordering used to select the "top 3" ATMs determined (for example, by fewest days until full)? The acceptance evidence does not specify the ranking criterion.

Suggested questions (unverified, not blocking):
- [R57] SQ-001. What criterion defines a bill acceptor as "nearly full" (threshold value or rule), and what information must the widget show for each listed ATM?
- [R58] SQ-002. Which data fields and calculation determine the bill acceptor fill level, and what freshness is required for that data?
- [R59] SQ-003. Confirm the business rule for determining that an ATM is 'projected to reach bill acceptor capacity', including thresholds and how 'urgent' is defined for the 'None urgent' state.
- [R60] SQ-004. What criterion makes a device "qualify" for the section (for example, a days-until-full threshold)? The acceptance evidence does not specify it.
