# Feature: As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-003, NFR-001) and 28 verified Golden Repo statement(s) (GR-001 to GR-028).

## Scope

In scope (story description, non-normative): a TCR device health widget with summary chips for Downtime, Maintenance and Proactive counts, calculated for TCR devices only using configurable thresholds.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: service coordinator (named in the user story; this does not establish permissions or behaviors).

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-005. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): the service coordinator wants the TCR device health widget to show Downtime, Maintenance and Proactive counts so that service workload can be seen at a glance.

## UI Design & Interaction Contract

UI obligation is stated once under Functional Requirements (acceptance:AWSQA18122-23:1). No other source-backed UI items.
- • The widget displays summary chips for Downtime, Maintenance and Proactive counts. _(FR-001; Source: acceptance:AWSQA18122-23:1)_

From the Golden Repo:
- GR-008. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Related to this feature, not this feature's own source:
- GR-028. TCR device health — `/health` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

## API Contract

From the Golden Repo:
- GR-027. The guidance OpenAPI spec defines GET /tcr-health/summary returning deviceDown, preventative, proactive and configVersion counts for TCRs only, reading health.downtime_episode and ops.device_rule_state. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_

Related to this feature, not this feature's own source:
- GR-001. The Golden Repo OpenAPI defines GET /dashboard/widgets/{widget} (operationId getDashboardWidget) as the per-widget dashboard endpoint, with tcr-health among the widget enum values and an admin/user role restriction. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-002. The widget path parameter enum includes tcr-health, which corresponds to the TCR Device Health widget. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-006. The DashboardWidget response schema has required fields widget and configVersion and a free-form headline object holding the widget's totals; the Downtime, Maintenance and Proactive count fields are not specified in the delivered chunk. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Calculation obligations are stated once under Functional Requirements (acceptance:AWSQA18122-23:2, acceptance:AWSQA18122-23:3, acceptance:AWSQA18122-23:4). No additional source-backed rules.

From the Golden Repo:
- GR-004. `REQ-CI-DASH-008` — Dashboard — Dashboard - TCR Device Health Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-009. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-010. preventative_maintenance — `notes_moved_threshold`, optional `device_model_id` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-011. proactive_service — `match_kind` (severity \ — error_code), `severity` (Low/Medium/High as entered, §16 Q9), `occurrences_7d` (≥ 1), `error_code_ids[]` _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-012. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-015. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-018. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-019. Needs preventative maintenance: over the notes-moved threshold of an assigned rule (default 400,000). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-020. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-025. Needs preventative maintenance - devices over the configurable notes-moved threshold _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_

Related to this feature, not this feature's own source:
- GR-003. Dashboard widget thresholds come from the active configuration version. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-007. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_

## Data Model & Validation

From the Golden Repo:
- GR-013. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-014. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_

## Functional Requirements

- [FR1] FR-001. • The widget displays summary chips for Downtime, Maintenance and Proactive counts. _(Source: acceptance:AWSQA18122-23:1)_
  - GR-017. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [FR2] FR-002. • Counts include TCR devices only; ATMs and coin dispensers are excluded. _(Source: acceptance:AWSQA18122-23:2)_
  - GR-026. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs)_
- [FR3] FR-003. • Counts are calculated using the configured thresholds for each category. _(Source: acceptance:AWSQA18122-23:3)_
  - GR-021. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

## Non-Functional Requirements

- NFR-001. • Changing a configured threshold changes the resulting counts. _(Source: acceptance:AWSQA18122-23:4)_
  - GR-022. The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
  - GR-023. The value drives TCR Device Health downtime flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
  - GR-024. Rules drive Device Health proactive service flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-003 — Settings - Proactive Service Threshold Rules)_

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-016. TCD — Appears only in page titles ("TCR/TCD Maintenance Status", "TCR/TCD Usage and Health") and one export filename. Not defined in the source (source OQ-003). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-009, GR-010, GR-011, GR-013, GR-027.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Usage Health).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget displays summary chips for Downtime, Maintenance and Proactive counts
**Verify:** • The widget displays summary chips for Downtime, Maintenance and Proactive counts.

### Scenario 2: [FR-002] • Counts include TCR devices only; ATMs and coin dispensers are excluded
**Verify:** • Counts include TCR devices only; ATMs and coin dispensers are excluded.

### Scenario 3: [FR-003] • Counts are calculated using the configured thresholds for each category
**Verify:** • Counts are calculated using the configured thresholds for each category.

### Scenario 4: [NFR-001] • Changing a configured threshold changes the resulting counts
**Verify:** • Changing a configured threshold changes the resulting counts.

```gherkin
Feature: As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance

  Scenario: FR-001 • The widget displays summary chips for Downtime, Maintenance and Proactive counts
    Then • The widget displays summary chips for Downtime, Maintenance and Proactive counts

  Scenario: FR-002 • Counts include TCR devices only; ATMs and coin dispensers are excluded
    Then • Counts include TCR devices only; ATMs and coin dispensers are excluded

  Scenario: FR-003 • Counts are calculated using the configured thresholds for each category
    Then • Counts are calculated using the configured thresholds for each category

  Scenario: NFR-001 • Changing a configured threshold changes the resulting counts
    Then • Changing a configured threshold changes the resulting counts
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-23:1 | Scenario 1 | Verify that • The widget displays summary chips for Downtime, Maintenance and Proactive counts. |
| FR-002 | acceptance:AWSQA18122-23:2 | Scenario 2 | Verify that • Counts include TCR devices only; ATMs and coin dispensers are excluded. |
| FR-003 | acceptance:AWSQA18122-23:3 | Scenario 3 | Verify that • Counts are calculated using the configured thresholds for each category. |
| NFR-001 | acceptance:AWSQA18122-23:4 | Scenario 4 | Verify that • Changing a configured threshold changes the resulting counts. |
| GR-001..GR-028 | 28 Golden Repo statements (15 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may view the widget, and are counts scoped by branch, site or device model? Not established by owned acceptance.
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What are the widget's display format, empty state, and loading and error states? Not established by owned acceptance.
- SQ-002. Which application types apply to this feature? None were selected in the job settings.
- SQ-003. How is each of the Downtime, Maintenance and Proactive counts defined (which devices/events count toward each chip), given the story only says they use each TCR device's configurable thresholds?
- SQ-004. What are the display and interaction details of the chips (labels, click-through to a detail page, loading, error and empty states)?

## Source References

- feature:11642 — feature: As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance
- story:AWSQA18122-23 — story: As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance
- acceptance:AWSQA18122-23:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-23:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-23:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-23:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 26 verdict(s) logged; changed: 2 statement(s) moved to related; 1 settled decision(s) reopened; 1 resolved question(s) reopened; 1 suggestion(s) dropped.
