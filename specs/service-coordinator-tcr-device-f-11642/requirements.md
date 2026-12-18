## Functional Acceptance Criteria

Non-normative user-story context: as a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance.

Non-normative story context (not an obligation): the story states a desired state in which the TCR device health widget shows summary chips for Downtime, Maintenance and Proactive counts, with counts calculated for TCR devices only using their configurable thresholds.

**Open Questions**
- [R1] acceptance:AWSQA18122-23:1: • The widget displays summary chips for Downtime, Maintenance and Proactive counts. _(FR-001)_
- [R2] acceptance:AWSQA18122-23:2: • Counts include TCR devices only; ATMs and coin dispensers are excluded. _(FR-002)_
- [R3] acceptance:AWSQA18122-23:3: • Counts are calculated using the configured thresholds for each category. _(FR-003)_
- [R4] acceptance:AWSQA18122-23:4: • Changing a configured threshold changes the resulting counts. _(NFR-001)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No additional source-backed items beyond the obligations recorded under Functional Acceptance Criteria (acceptance:AWSQA18122-23:2, acceptance:AWSQA18122-23:3, acceptance:AWSQA18122-23:4).

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] feature:11642 — Feature: As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance. Source epic: Cash Intelligence Dashboard and Widget Navigation (epic 11620, external ID AWSQA18122-1).
- [R6] Behavioral acceptance source-point IDs: none.
- [R7] Reference-only acceptance source-point IDs: none.
- [R8] Structural context acceptance source-point IDs: none.

- [R9] acceptance:AWSQA18122-23:1 — parent story:AWSQA18122-23 (story ID 11642) — behavioral obligation.
- [R10] acceptance:AWSQA18122-23:2 — parent story:AWSQA18122-23 (story ID 11642) — behavioral obligation.
- [R11] acceptance:AWSQA18122-23:3 — parent story:AWSQA18122-23 (story ID 11642) — behavioral obligation.
- [R12] acceptance:AWSQA18122-23:4 — parent story:AWSQA18122-23 (story ID 11642) — behavioral obligation.

## Assumptions

- [R13] No assumptions are made about behavior beyond the owned source evidence.

## Notes

- [R14] Golden Repo guidance is reference material only and is not restated here as requirements.

## Golden Repo Statements

- [R15] GR-004. `REQ-CI-DASH-008` — Dashboard — Dashboard - TCR Device Health Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R16] GR-008. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R17] GR-009. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R18] GR-010. preventative_maintenance — `notes_moved_threshold`, optional `device_model_id` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R19] GR-011. proactive_service — `match_kind` (severity \ — error_code), `severity` (Low/Medium/High as entered, §16 Q9), `occurrences_7d` (≥ 1), `error_code_ids[]` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R20] GR-012. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R21] GR-013. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R22] GR-014. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- [R23] GR-015. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R24] GR-017. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [R25] GR-018. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R26] GR-019. Needs preventative maintenance: over the notes-moved threshold of an assigned rule (default 400,000). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R27] GR-020. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R28] GR-021. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R29] GR-022. The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R30] GR-023. The value drives TCR Device Health downtime flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- [R31] GR-024. Rules drive Device Health proactive service flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-003 — Settings - Proactive Service Threshold Rules)_
- [R32] GR-025. Needs preventative maintenance - devices over the configurable notes-moved threshold _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- [R33] GR-026. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs)_
- [R34] GR-027. The guidance OpenAPI spec defines GET /tcr-health/summary returning deviceDown, preventative, proactive and configVersion counts for TCRs only, reading health.downtime_episode and ops.device_rule_state. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_

Related to this feature, not this feature's own source:
- [R35] GR-001. The Golden Repo OpenAPI defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget) as the per-widget dashboard endpoint, with tcr-health among the widget enum values and an admin/user role restriction. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R36] GR-002. The widget path parameter enum includes tcr-health, which corresponds to the TCR Device Health widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R37] GR-003. Dashboard widget thresholds come from the active configuration version. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R38] GR-005. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R39] GR-006. The DashboardWidget response schema has required fields widget and configVersion and a free-form headline object holding the widget's totals; the Downtime, Maintenance and Proactive count fields are not specified in the delivered chunk. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R40] GR-007. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R41] GR-016. TCD — Appears only in page titles ("TCR/TCD Maintenance Status", "TCR/TCD Usage and Health") and one export filename. Not defined in the source (source OQ-003). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_
- [R42] GR-028. TCR device health — `/health` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Decision checklist:
- [R43] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R44] Data source: settled by GR-009, GR-010, GR-011, GR-013, GR-027.
- [R45] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Usage Health).
- [R47] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R49] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Introduction)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health)
- [R54] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)
- [R58] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

Decisions needed before coding (not blocking):
- [R60] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R61] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R62] Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Is "service coordinator" a distinct role, and how does it map to the Admin / User / Service Provider roles?
- [R63] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R64] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R65] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R66] SQ-001. What exactly is counted for each of Downtime, Maintenance and Proactive, and how is each count derived?
- [R67] SQ-002. How are the Downtime, Maintenance and Proactive counts each defined (which device states or rules count toward each chip)? The story does not specify this in acceptance criteria.
- [R68] SQ-003. Which configurable thresholds drive each count, and what happens when a threshold is not configured?
- [R69] SQ-004. How should the Downtime, Maintenance and Proactive counts be laid out and labelled in the TCR device health widget?
- [R70] SQ-005. What are the chip labels, ordering, visual treatment and click-through behavior of the summary chips?
- [R71] SQ-006. Which endpoint(s) supply the Downtime, Maintenance and Proactive counts, and what are their request, response and error behaviors? (Data source is settled by GR-009, GR-010, GR-011, GR-013, GR-027)
- [R72] SQ-007. What data and thresholds determine whether a device falls into Downtime, Maintenance or Proactive?
- [R73] SQ-008. What are the exact calculation rules for each count, including treatment of TCR-only scoping, acknowledged or open downtime episodes, and threshold comparison semantics?
