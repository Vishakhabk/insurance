## Functional Acceptance Criteria

The following behavioral acceptance obligations are requirement-grade and are stated here exactly once:

- [R1] acceptance:AWSQA18122-12:1: • Clicking the TCR device health widget on the Dashboard navigates the user to /health _(FR-001)_
- [R2] acceptance:AWSQA18122-12:2: • The device health page lists only devices within the signed-in user's assigned scope _(FR-002)_
- [R3] acceptance:AWSQA18122-12:3: • Device-level tables and exports on the page are built from device facts and never from branch or region rollups _(FR-003)_
- [R4] acceptance:AWSQA18122-12:4: • A downtime episode closed because its source row was deleted is shown with an approximate end time and a data-quality flag _(FR-004)_
- [R5] acceptance:AWSQA18122-12:5: • A downtime episode that is still open is shown as open with a data-quality flag until the source confirms its closure _(FR-005)_
- [R6] acceptance:AWSQA18122-12:6: • Clicking a device row on the page opens the service record dialog for that device _(FR-006)_
- [R7] acceptance:AWSQA18122-12:7: • Direct database access to the page's data is not available to people in production; users reach the data only through the product _(FR-007)_

**Open Questions**

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No additional source-backed items beyond the obligations stated once under Functional Acceptance Criteria (data scoping and sourcing: acceptance:AWSQA18122-12:2 and acceptance:AWSQA18122-12:3; downtime episode handling: acceptance:AWSQA18122-12:4 and acceptance:AWSQA18122-12:5).

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R8] acceptance:AWSQA18122-12:1
- [R9] acceptance:AWSQA18122-12:2
- [R10] acceptance:AWSQA18122-12:3
- [R11] acceptance:AWSQA18122-12:4
- [R12] acceptance:AWSQA18122-12:5
- [R13] acceptance:AWSQA18122-12:6
- [R14] acceptance:AWSQA18122-12:7

## Assumptions

- [R15] The primary persona named in the feature title is a service coordinator; this is recorded as story context only and does not establish permissions or behaviors.

## Notes

- [R16] Non-normative story context: the feature title expresses an intent for the TCR device health widget to open its detail page at /health so a service coordinator can review device health and log service records. This is not an acceptance obligation.

## Golden Repo Statements

- [R17] GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R18] GR-010. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R19] GR-011. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R20] GR-012. journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R21] GR-013. TCR device health to /health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R22] GR-014. TCR device health — `/health` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R23] GR-015. Clicking a table row opens a service record dialog for that device. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- [R24] GR-016. Submitting requires a service date. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- [R25] GR-017. After submission, the device is removed from the flagged lists. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- [R26] GR-018. A sortable, paginated table shows the flagged devices for the active tab. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
- [R27] GR-019. When no devices are flagged, an empty-state message is shown. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
- [R28] GR-020. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs)_
- [R29] GR-021. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- [R30] GR-022. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R31] GR-023. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- [R32] GR-024. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R33] GR-025. TCR device health (page title TCR/TCD Maintenance Status, source OQ-003) — `/health` — Activity log — Date picker range, Segment Group status filters, Data table of events — legacy — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- [R34] GR-026. Service record — device; maintenance type (Device down / Preventative / Proactive service); service date; technician name; service notes; uploaded file — `REQ-CI-TDH-005` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R35] GR-027. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R36] GR-028. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R37] GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R38] GR-030. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R39] GR-031. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R40] GR-032. Every current row carries `as_of` (source event time) and `source_version`. The UI shows `as_of`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- [R41] GR-033. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- [R42] GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- [R43] GR-001. The dashboard widget endpoint serves each widget by path parameter; the tcr-health widget is one of the enumerated values (current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage), restricted to roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R44] GR-002. The TCR Device Health detail page is backed by /tcr-health/summary (tab counts for device down, preventative and proactive) and /tcr-health/flagged (flagged TCRs for one tab); both are open to admin, user and service_provider roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- [R45] GR-003. Logging a service record is POST /devices/{deviceId}/service-records, restricted to devices in the caller's scope. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- [R46] GR-004. Selecting a card highlights it and drives the table contents. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- [R47] GR-005. Service Providers see only the device models they service; all other roles see every device. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- [R48] GR-006. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R49] GR-007. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R50] GR-009. **Never:** Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level tables and exports, and any Service Provider session (rollups mix families and models; §11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

Decision checklist:
- [R51] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R52] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- TCR Usage Health).
- [R55] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R56] Empty state: settled by GR-019.
- [R57] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups)
- [R60] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R62] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R63] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R64] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R65] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (Requirements — ATM Cash Replenish History > REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation)
- [R66] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R67] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- [R68] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- [R69] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

Golden Repo questions, conflicts and decisions:
- [R70] [BLOCKING] Conflict: The dashboard widget endpoint (including the tcr-health widget) is restricted to roles admin and user, while the Service Provider role has access to the TCR/TCD Maintenance Status and Usage and Health pages but its role set is not allowed on the dashboard widget; the owned feature statement names a service coordinator, whose mapping to Admin, User or Service Provider is not stated.
- [R71] Question: The glossary records that TCD is undefined (source OQ-003), which matters for the page title of /health. (unverified: quote is not in the cited chunk)

Decisions needed before coding (not blocking):
- [R72] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R73] Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Confirm which API operations (if any) the /health detail page relies on for reviewing device health and logging service records.
- [R74] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R75] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R76] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R77] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R78] SQ-001. Confirm the verified rules for per-user device scope, device-fact vs. branch-rollup sourcing, and closed-by-deleted-source-row downtime episodes (approximate end time with data-quality flag) versus still-open episodes. These appear only in the story narrative and are not supplied as behavioral acceptance.
- [R79] SQ-002. How is the approximate end time for a downtime episode closed due to source-row deletion determined?
- [R80] SQ-003. What is the form or content of the data-quality flag shown on downtime episodes?
- [R81] SQ-004. Confirm the acceptance behavior for navigating from the TCR device health widget to the /health detail page (for example, trigger element, same-tab vs new-tab, and what the detail page must display on arrival), since no behavioral acceptance is supplied for this feature.
