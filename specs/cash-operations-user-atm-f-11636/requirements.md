## Functional Acceptance Criteria

Non-normative context: the feature title expresses a goal of showing flagged ATM count and unscheduled order cost for the last 90 days on the ATM cash replenish history widget, for a cash operations user. This is user-story context only, not a verified requirement.

Non-normative story context (not an obligation): the story's stated goal is that the ATM cash replenish history widget shows, for the last 90 days, the count of flagged ATMs and the unscheduled order cost.

- [R1] acceptance:AWSQA18122-17:1: • The widget displays the count of ATMs exceeding the unscheduled order threshold over the last 90 days. _(FR-001)_
- [R2] acceptance:AWSQA18122-17:2: • The widget displays the cost of unscheduled orders for the last 90 days. _(FR-002)_
- [R3] acceptance:AWSQA18122-17:3: • The cost equals total unscheduled orders multiplied by the configured per-order cost. _(FR-003)_
- [R4] acceptance:AWSQA18122-17:4: • Changing the configured per-order cost changes the displayed cost. _(FR-004)_

**Open Questions**

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] feature:11636 — Feature title: ATM cash replenish history widget shows flagged ATM count and unscheduled order cost for the last 90 days.
- [R6] Parent epic context (non-normative): 11620 Cash Intelligence Dashboard and Widget Navigation.

- [R7] acceptance:AWSQA18122-17:1 — parent story:AWSQA18122-17 (story ID 11636) — behavioral obligation; covered under Functional Acceptance Criteria.
- [R8] acceptance:AWSQA18122-17:2 — parent story:AWSQA18122-17 (story ID 11636) — behavioral obligation; covered under Functional Acceptance Criteria.
- [R9] acceptance:AWSQA18122-17:3 — parent story:AWSQA18122-17 (story ID 11636) — behavioral obligation; covered under Functional Acceptance Criteria.
- [R10] acceptance:AWSQA18122-17:4 — parent story:AWSQA18122-17 (story ID 11636) — behavioral obligation; covered under Functional Acceptance Criteria.

## Assumptions

- [R11] No assumptions are made about behavior beyond the owned source.

## Notes

- [R12] None are listed.

## Golden Repo Statements

- [R13] GR-001. The guidance API spec defines a replenish-history summary operation (getReplenishSummary) returning flaggedAtms, atms, totalOrders, scheduled, unscheduled, unscheduledCost and configVersion, for roles admin and user. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R14] GR-002. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R15] GR-005. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R16] GR-006. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R17] GR-007. **Unscheduled cost** (BAP-39) uses the setting `unscheduled_order_cost`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R18] GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R19] GR-009. `cost_amount` is derived from CO's contract tariff (`ContractRulesDetails.ExecutionRunCost` for the order's contract rule and run type, as CO's own cost report does) and kept for reconciliation; `ContractCashOrderMap.RunCost` is always 0 and is not used. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R20] GR-010. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R21] GR-011. source_run_type VARCHAR(12) NULL, -- scheduled | unscheduled (CO RunType) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R22] GR-012. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- [R23] GR-013. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- [R24] GR-014. When no ATMs are flagged, the widget displays 'None flagged'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- [R25] GR-015. Total unscheduled orders × configurable per-order cost (default $350). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-02 Cost of unscheduled orders (REQ-CI-DASH-005, REQ-CI-ARH-003))_
- [R26] GR-016. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- [R27] GR-017. ATMs with no schedule have all orders counted as unscheduled. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- [R28] GR-018. An order is *scheduled* if the ATM's schedule is daily, or if the order's day of week matches the schedule's day. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- [R29] GR-019. A slider sets the unscheduled order cost, ranging $0 to $1000 in steps of $25. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_
- [R30] GR-020. A slider sets the unscheduled order threshold, ranging 0 to 15 (flag ATMs with more than N unscheduled orders). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_
- [R31] GR-021. Unscheduled order cost — $350 — ATM Cash Replenish History _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R32] GR-022. Unscheduled order threshold — 2 — ATM Cash Replenish History _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R33] GR-023. ATM cash replenish history — `/replenish-history` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Related to this feature, not this feature's own source:
- [R34] GR-003. The guidance API spec defines a DashboardWidget schema with widget, headline totals, top rows, asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R35] GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- [R36] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Data source: settled by GR-006, GR-007, GR-008, GR-009, GR-011.
- [R38] Display formatting: **Decision needed** (GR-015, GR-019, GR-021 state part of it; decimals or rounding is not stated).
- [R39] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis).
- [R40] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Empty state: settled by GR-014.
- [R42] Displayed content (which figures, how many rows, in what order): settled by GR-013.

Retrieved for this feature but not used as a statement (read before building):
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R44] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Actor wording used in user stories (source-backed))
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label:)
- [R51] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

Golden Repo questions, conflicts and decisions:
- [R53] Conflict: The story defines cost as total unscheduled orders multiplied by a configurable per-order cost, while the guidance also stores a per-order cost_amount derived from the CO contract tariff (ExecutionRunCost); the guidance says displayed unscheduled cost uses the unscheduled_order_cost setting and cost_amount is kept for reconciliation. The classification of 'unscheduled' is also ambiguous: the cash_order.source_run_type (CO RunType) versus the query-time ci_schedule_class from the device's current schedule rule.

Decisions needed before coding (not blocking):
- [R54] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R55] Decision needed: Display formatting (GR-015, GR-019, GR-021 state part of it; decimals or rounding is not stated).
- [R56] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R57] Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R58] SQ-001. Which exact values and labels must the widget display for flagged ATM count and unscheduled order cost, and how is each calculated?
- [R59] SQ-002. Is the 90-day window a fixed rolling period or configurable, and what is its anchor date?
- [R60] SQ-003. Behavioral acceptance criteria for this story have not been supplied. Confirm the acceptance criteria for the flagged ATM count and unscheduled order cost display.
- [R61] SQ-004. What criteria cause an ATM to be flagged, and how is an order classified as unscheduled and its cost determined? Not defined by owned acceptance.
- [R62] SQ-005. Story narrative states the flagged count is the number of ATMs exceeding the configured unscheduled order threshold.
- [R63] SQ-006. Story narrative states the figures cover the last 90 days.
- [R64] SQ-007. Confirm the exact comparison for "exceeding" the unscheduled order threshold (strictly greater than vs. greater than or equal to) and the threshold's default value and scope (per ATM, per window).
- [R65] SQ-008. Confirm how the last-90-days window is anchored (calendar days ending today vs. another boundary) and in which time zone.
- [R66] SQ-009. Where and how are the unscheduled order threshold and the per-order cost configured, and what are their valid ranges and defaults? The owned acceptance text refers only to a "configured" threshold and per-order cost.
- [R67] SQ-010. How is an order classified as unscheduled for purposes of the 90-day count? The owned acceptance text does not define classification.

Open questions resolved by a verified Golden Repo statement:
- [R68] RS-1. Which endpoint or data source supplies the flagged ATM count and unscheduled order cost to the widget? — resolved by GR-006, GR-007, GR-008, GR-009, GR-011: GR-006: ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates GR-007: **Unscheduled cost** (BAP-39) uses the setting `unscheduled_order_cost`. GR-008: `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled.
