# Feature: As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature lets a user click the TCR device health widget on the Dashboard to open the device health detail page at /health, where devices in the user's scope are reviewed and service records are logged from a device row. Behavioral obligations are stated once under Functional Requirements; this section does not restate them.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 34 verified Golden Repo statement(s) (GR-001 to GR-034).

## Scope

In scope: the behavioral acceptance obligations acceptance:AWSQA18122-12:1 through acceptance:AWSQA18122-12:7, as stated under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: service coordinator (named by the user story only; no permissions are established by behavioral acceptance).

## Feature Development Intent

User-story context (non-normative): as a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records.

## UI Design & Interaction Contract

- • Clicking the TCR device health widget on the Dashboard navigates the user to /health. _(FR-001; Source: acceptance:AWSQA18122-12:1)_
- • The device health page lists only devices within the signed-in user's assigned scope. _(FR-002; Source: acceptance:AWSQA18122-12:2)_
- • Device-level tables and exports on the page are built from device facts and never from branch or region rollups. _(FR-003; Source: acceptance:AWSQA18122-12:3)_
- • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag. _(FR-004; Source: acceptance:AWSQA18122-12:4)_
- • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure. _(FR-005; Source: acceptance:AWSQA18122-12:5)_
- • Clicking a device row on the page opens the service record dialog for that device. _(FR-006; Source: acceptance:AWSQA18122-12:6)_
- • Direct database access to the page's data is not available to people in production; users reach the data only through the product. _(FR-007; Source: acceptance:AWSQA18122-12:7)_

From the Golden Repo:
- GR-019. When no devices are flagged, an empty-state message is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
- GR-020. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs)_
- GR-025. TCR device health (page title TCR/TCD Maintenance Status, source OQ-003) — `/health` — Activity log — Date picker range, Segment Group status filters, Data table of events — legacy — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-028. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-030. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The dashboard widget endpoint serves each widget by path parameter; the tcr-health widget is one of the enumerated values (current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage), restricted to roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-002. The TCR Device Health detail page is backed by /tcr-health/summary (tab counts for device down, preventative and proactive) and /tcr-health/flagged (flagged TCRs for one tab); both are open to admin, user and service_provider roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-003. Logging a service record is POST /devices/{deviceId}/service-records, restricted to devices in the caller's scope. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-017. After submission, the device is removed from the flagged lists. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- GR-021. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-033. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_

Related to this feature, not this feature's own source:
- GR-004. Selecting a card highlights it and drives the table contents. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-007. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_

## Data Model & Validation

From the Golden Repo:
- GR-011. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-012. journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-027. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-031. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-032. Every current row carries `as_of` (source event time) and `source_version`. The UI shows `as_of`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_

Related to this feature, not this feature's own source:
- GR-009. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

## Functional Requirements

- [FR1] FR-001. • Clicking the TCR device health widget on the Dashboard navigates the user to /health _(Source: acceptance:AWSQA18122-12:1)_
  - GR-013. TCR device health to /health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
  - GR-014. TCR device health — `/health` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [FR2] FR-002. • The device health page lists only devices within the signed-in user's assigned scope _(Source: acceptance:AWSQA18122-12:2)_
  - GR-022. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
  - GR-023. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
  - GR-024. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • Device-level tables and exports on the page are built from device facts and never from branch or region rollups _(Source: acceptance:AWSQA18122-12:3)_
- [FR4] FR-004. • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag _(Source: acceptance:AWSQA18122-12:4)_
- [FR5] FR-005. • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure _(Source: acceptance:AWSQA18122-12:5)_
- [FR6] FR-006. • Clicking a device row on the page opens the service record dialog for that device _(Source: acceptance:AWSQA18122-12:6)_
  - GR-015. Clicking a table row opens a service record dialog for that device. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
  - GR-016. Submitting requires a service date. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
  - GR-018. A sortable, paginated table shows the flagged devices for the active tab. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
  - GR-026. Service record — device; maintenance type (Device down / Preventative / Proactive service); service date; technician name; service notes; uploaded file — `REQ-CI-TDH-005` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [FR7] FR-007. • Direct database access to the page's data is not available to people in production; users reach the data only through the product _(Source: acceptance:AWSQA18122-12:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-005. Service Providers see only the device models they service; all other roles see every device. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-006. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Usage Health).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-019.
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Clicking the TCR device health widget on the Dashboard navigates the user to /health
**Verify:** • Clicking the TCR device health widget on the Dashboard navigates the user to /health.

### Scenario 2: [FR-002] • The device health page lists only devices within the signed-in user's assigned scope
**Verify:** • The device health page lists only devices within the signed-in user's assigned scope.

### Scenario 3: [FR-003] • Device-level tables and exports on the page are built from device facts and never from branch or region rollups
**Verify:** • Device-level tables and exports on the page are built from device facts and never from branch or region rollups.

### Scenario 4: [FR-004] • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag
**Verify:** • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag.

### Scenario 5: [FR-005] • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure
**Verify:** • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure.

### Scenario 6: [FR-006] • Clicking a device row on the page opens the service record dialog for that device
**Verify:** • Clicking a device row on the page opens the service record dialog for that device.

### Scenario 7: [FR-007] • Direct database access to the page's data is not available to people in production; users reach the data only through the product
**Verify:** • Direct database access to the page's data is not available to people in production; users reach the data only through the product.

```gherkin
Feature: As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records

  Scenario: FR-001 • Clicking the TCR device health widget on the Dashboard navigates the user to /health
    Then • Clicking the TCR device health widget on the Dashboard navigates the user to /health

  Scenario: FR-002 • The device health page lists only devices within the signed-in user's assigned scope
    Then • The device health page lists only devices within the signed-in user's assigned scope

  Scenario: FR-003 • Device-level tables and exports on the page are built from device facts and never from branch or region rollups
    Then • Device-level tables and exports on the page are built from device facts and never from branch or region rollups

  Scenario: FR-004 • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag
    Then • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag

  Scenario: FR-005 • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure
    Then • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure

  Scenario: FR-006 • Clicking a device row on the page opens the service record dialog for that device
    Then • Clicking a device row on the page opens the service record dialog for that device

  Scenario: FR-007 • Direct database access to the page's data is not available to people in production; users reach the data only through the product
    Then • Direct database access to the page's data is not available to people in production; users reach the data only through the product
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-12:1 | Scenario 1 | Verify that • Clicking the TCR device health widget on the Dashboard navigates the user to /health. |
| FR-002 | acceptance:AWSQA18122-12:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-12:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-12:4 | Scenario 4 | Verify that • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag. |
| FR-005 | acceptance:AWSQA18122-12:5 | Scenario 5 | Verify that • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure. |
| FR-006 | acceptance:AWSQA18122-12:6 | Scenario 6 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-006. |
| FR-007 | acceptance:AWSQA18122-12:7 | Scenario 7 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-007. |
| GR-001..GR-034 | 34 Golden Repo statements (17 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The dashboard widget endpoint (including the tcr-health widget) is restricted to roles admin and user, while the Service Provider role has access to the TCR/TCD Maintenance Status and Usage and Health pages but its role set is not allowed on the dashboard widget; the owned feature statement names a service coordinator, whose mapping to Admin, User or Service Provider is not stated. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard; `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- OQ-002. Question: The glossary records that TCD is undefined (source OQ-003), which matters for the page title of /health. (unverified: quote is not in the cited chunk) _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` — Source Intake Status)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations and data entities back the /health device health detail page?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Confirm the exact mapping of the story-described downtime-episode display (approximate end time with a data-quality flag, open episodes shown as open) to acceptance criteria.
- SQ-002. What behavior does the widget click perform beyond navigating to /health (for example whether the widget count or selected tab carries over to the detail page)?

## Source References

- feature:11631 — feature: As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records
- story:AWSQA18122-12 — story: As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records
- acceptance:AWSQA18122-12:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-12:7 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 34 verdict(s) logged; changed: 1 settled decision(s) reopened; 2 resolved question(s) reopened; 3 suggestion(s) dropped.
