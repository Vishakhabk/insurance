# Feature: As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

The feature title states that a service coordinator wants the TCR device health widget to list the TCR devices with the longest current downtime, to prioritise service.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 34 verified Golden Repo statement(s) (GR-001 to GR-034).

## Scope

In scope: the behavioral acceptance obligations listed under Functional Requirements (acceptance:AWSQA18122-24:1 through acceptance:AWSQA18122-24:7).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor (user-story context only): service coordinator. No permissions or behaviors are established by behavioral acceptance.

From the Golden Repo:
- GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service.

## UI Design & Interaction Contract

- • The widget lists up to the top 3 TCR devices ranked by longest current downtime. _(FR-001; Source: acceptance:AWSQA18122-24:1)_
- • Only TCR devices are listed. _(FR-003; Source: acceptance:AWSQA18122-24:3)_
- • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(FR-004; Source: acceptance:AWSQA18122-24:4)_
- • An episode closed by source delete shows an approximate end time rather than an exact one. _(FR-005; Source: acceptance:AWSQA18122-24:5)_
- • An episode still open pending reconciliation is shown as open with a data-quality flag. _(FR-006; Source: acceptance:AWSQA18122-24:6)_
- • Staff email addresses do not appear in application logs and no other institution's data is displayed. _(FR-007; Source: acceptance:AWSQA18122-24:7)_

From the Golden Repo:
- GR-006. Needs attention now - devices down longer than the configurable downtime threshold _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-017. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-027. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Related to this feature, not this feature's own source:
- GR-026. TCR device health — `/health` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-033. **Change notifications.** After each feed run ci-service pushes a notification (server-sent events; the change signal in §14.2 tells whichever `api` replica holds the session) to sessions whose scope contains a touched device; the page then re-reads through its scoped queries, so a notification carries no data. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-034. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
- GR-001. The architecture's TCR Device Health API exposes GET /tcr-health/flagged (listTcrHealthFlagged), where the device_down tab lists open, unacknowledged downtime episodes; rows (TcrHealthRow) carry downSince and downtimeMinutes, and the default sort is -value. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-002. GET /tcr-health/summary (getTcrHealthSummary) returns tab counts deviceDown, preventative and proactive for TCRs only. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_

Related to this feature, not this feature's own source:
- GR-018. The error details dialog contract (listDeviceErrors) reads health.device_error_event and ref.error_code; it is a related TCR usage health endpoint, not the widget's own operation. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-019. DashboardWidget schema returns listed rows in a top array, three for most widgets. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-003. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-004. The value drives TCR Device Health downtime flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- GR-005. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- GR-007. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-009. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-010. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-011. Logging a *device down* service record acknowledges the open episode, removing the device from the list (BAP-77). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-012. As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-013. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-014. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-015. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-020. Email is an attribute, never a key, and never written to application logs (log the KBOP user id and the correlation id). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-021. Application logs carry the KBOP user id and correlation id, never email or tokens. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-025. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-028. **No deletes** except devices (`sync_deleted`); an open downtime episode that never closes. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md` — 2.3 Behaviours the iQ simulator must produce)_
- GR-032. Deletes: S4 sends a delete for every change-tracked table, but iQ drops them except for devices (`sync_deleted`) and open downtime rows, which it saves as closed at its own processing time — Downtime deletes are detected and flagged approximate, with the stale rule as backstop (§8); ask iQ to keep deletes on more tables (they may be visible on Kafka, unverified) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_

Related to this feature, not this feature's own source:
- GR-024. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- GR-029. *proactive* resets the error baseline (errors after `baseline_at` only); *device down* acknowledges the open downtime episode (§8). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_

## Data Model & Validation

From the Golden Repo:
- GR-016. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-030. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-031. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_

## Functional Requirements

- [FR1] FR-001. • The widget lists up to the top 3 TCR devices ranked by longest current downtime. _(Source: acceptance:AWSQA18122-24:1)_
  - GR-022. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [FR2] FR-002. • Each downtime is formatted in hours and minutes. _(Source: acceptance:AWSQA18122-24:2)_
- [FR3] FR-003. • Only TCR devices are listed. _(Source: acceptance:AWSQA18122-24:3)_
- [FR4] FR-004. • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Source: acceptance:AWSQA18122-24:4)_
  - GR-023. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [FR5] FR-005. • An episode closed by source delete shows an approximate end time rather than an exact one. _(Source: acceptance:AWSQA18122-24:5)_
- [FR6] FR-006. • An episode still open pending reconciliation is shown as open with a data-quality flag. _(Source: acceptance:AWSQA18122-24:6)_
- [FR7] FR-007. • Staff email addresses do not appear in application logs and no other institution's data is displayed. _(Source: acceptance:AWSQA18122-24:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-001, GR-002, GR-010, GR-012, GR-013, GR-014, GR-016, GR-030, GR-031.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-008 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-023.
- Displayed content (which figures, how many rows, in what order): settled by GR-022.

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The widget lists up to the top 3 TCR devices ranked by longest current downtime
**Verify:** • The widget lists up to the top 3 TCR devices ranked by longest current downtime.

### Scenario 2: [FR-002] • Each downtime is formatted in hours and minutes
**Verify:** • Each downtime is formatted in hours and minutes.

### Scenario 3: [FR-003] • Only TCR devices are listed
**Verify:** • Only TCR devices are listed.

### Scenario 4: [FR-004] • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'
**Verify:** • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'.

### Scenario 5: [FR-005] • An episode closed by source delete shows an approximate end time rather than an exact one
**Verify:** • An episode closed by source delete shows an approximate end time rather than an exact one.

### Scenario 6: [FR-006] • An episode still open pending reconciliation is shown as open with a data-quality flag
**Verify:** • An episode still open pending reconciliation is shown as open with a data-quality flag.

### Scenario 7: [FR-007] • Staff email addresses do not appear in application logs and no other institution's data is displayed
**Verify:** • Staff email addresses do not appear in application logs and no other institution's data is displayed.

```gherkin
Feature: As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service

  Scenario: FR-001 • The widget lists up to the top 3 TCR devices ranked by longest current downtime
    Then • The widget lists up to the top 3 TCR devices ranked by longest current downtime

  Scenario: FR-002 • Each downtime is formatted in hours and minutes
    Then • Each downtime is formatted in hours and minutes

  Scenario: FR-003 • Only TCR devices are listed
    Then • Only TCR devices are listed

  Scenario: FR-004 • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'
    Then • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'

  Scenario: FR-005 • An episode closed by source delete shows an approximate end time rather than an exact one
    Then • An episode closed by source delete shows an approximate end time rather than an exact one

  Scenario: FR-006 • An episode still open pending reconciliation is shown as open with a data-quality flag
    Then • An episode still open pending reconciliation is shown as open with a data-quality flag

  Scenario: FR-007 • Staff email addresses do not appear in application logs and no other institution's data is displayed
    Then • Staff email addresses do not appear in application logs and no other institution's data is displayed
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-24:1 | Scenario 1 | Verify that • The widget lists up to the top 3 TCR devices ranked by longest current downtime. |
| FR-002 | acceptance:AWSQA18122-24:2 | Scenario 2 | Verify that • Each downtime is formatted in hours and minutes. |
| FR-003 | acceptance:AWSQA18122-24:3 | Scenario 3 | Verify that • Only TCR devices are listed. |
| FR-004 | acceptance:AWSQA18122-24:4 | Scenario 4 | Verify that • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'. |
| FR-005 | acceptance:AWSQA18122-24:5 | Scenario 5 | Verify that • An episode closed by source delete shows an approximate end time rather than an exact one. |
| FR-006 | acceptance:AWSQA18122-24:6 | Scenario 6 | Verify that • An episode still open pending reconciliation is shown as open with a data-quality flag. |
| FR-007 | acceptance:AWSQA18122-24:7 | Scenario 7 | Verify that • Staff email addresses do not appear in application logs and no other institution's data is displayed. |
| GR-001..GR-034 | 34 Golden Repo statements (16 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The roles/access chunk (cba32996774 and c304353bd78) says Service Providers are model-scoped while other roles see every device, whereas states User scope is branch/site-scoped; the backlog (feature:11643) states neither, so the widget's role-scoping is unconfirmed. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold; `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- OQ-002. Question: Open question: Product must provide a freshness target for TCR device data; the PRD has none, which affects how current the downtime ranking is. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-008 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Does the widget list only devices currently down (open downtime episodes), and is the downtime threshold applied as a filter?
- SQ-002. What navigation, if any, occurs when a listed device is selected?
- SQ-003. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. Which API operations feed the widget (for example GET /tcr-health/flagged), and what request/response/error behavior is required? — resolved by GR-001: GR-001: The architecture's TCR Device Health API exposes GET /tcr-health/flagged (listTcrHealthFlagged), where the device_down tab lists open, unacknowledged downtime episodes; rows (TcrHealthRow) carry downSince and downtimeMinutes, and the default sort is -value.

## Source References

- feature:11643 — feature: As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service
- story:AWSQA18122-24 — story: As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service
- acceptance:AWSQA18122-24:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-24:7 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/breaches-alerts-and-user-inputs.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 39 verdict(s) logged; changed: 3 statement(s) moved to related; 1 blocking item(s) made non-blocking; 4 suggestion(s) dropped.
