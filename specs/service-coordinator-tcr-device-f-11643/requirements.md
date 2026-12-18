## Functional Acceptance Criteria

Non-normative user-story context (not an acceptance obligation): a service coordinator wants the TCR device health widget to list the TCR devices with the longest current downtime so that service can be prioritised.

**Open Questions**
Confirm the testable criteria for the widget (for example, how many devices are listed, how ties are ordered, what is shown when no device is in extended downtime, and how downtime is formatted).
- [R1] acceptance:AWSQA18122-24:1: • The widget lists up to the top 3 TCR devices ranked by longest current downtime. _(FR-001)_
- [R2] acceptance:AWSQA18122-24:3: • Only TCR devices are listed. _(FR-003)_
- [R3] acceptance:AWSQA18122-24:4: • When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(FR-004)_

## UI Acceptance Criteria

No further source-backed UI items.

**Open Questions**
- [R4] acceptance:AWSQA18122-24:2: • Each downtime is formatted in hours and minutes. _(FR-002)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-24:5: • An episode closed by source delete shows an approximate end time rather than an exact one. _(FR-005)_
- [R6] acceptance:AWSQA18122-24:6: • An episode still open pending reconciliation is shown as open with a data-quality flag. _(FR-006)_

## Non-Functional Acceptance Criteria

**Open Questions**
- [R7] acceptance:AWSQA18122-24:7: • Staff email addresses do not appear in application logs and no other institution's data is displayed. _(FR-007)_

## Traceability

All requirements above trace to parent story `story:AWSQA18122-24` (story ID 11643). Covered behavioral acceptance IDs: acceptance:AWSQA18122-24:1 through acceptance:AWSQA18122-24:7. Each is stated once in the section above that fits it.

## Assumptions

- [R8] Confirm whether this story/feature technical consideration is required: No source-backed items. The story's technical considerations are not requirement-grade evidence, so the following are listed as Open Questions only:

## Notes

Not specified in the source.

## Golden Repo Statements

- [R9] GR-001. The architecture's TCR Device Health API exposes GET /tcr-health/flagged (listTcrHealthFlagged), where the device_down tab lists open, unacknowledged downtime episodes; rows (TcrHealthRow) carry downSince and downtimeMinutes, and the default sort is -value. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- [R10] GR-002. GET /tcr-health/summary (getTcrHealthSummary) returns tab counts deviceDown, preventative and proactive for TCRs only. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- [R11] GR-003. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R12] GR-004. The value drives TCR Device Health downtime flagging. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- [R13] GR-005. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- [R14] GR-006. Needs attention now - devices down longer than the configurable downtime threshold _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- [R15] GR-007. Service Providers see only the device models they service; all other roles see every device. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- [R16] GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R17] GR-009. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- [R18] GR-010. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R19] GR-011. Logging a *device down* service record acknowledges the open episode, removing the device from the list (BAP-77). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R20] GR-012. As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R21] GR-013. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R22] GR-014. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R23] GR-015. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R24] GR-016. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R25] GR-017. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R26] GR-020. Email is an attribute, never a key, and never written to application logs (log the KBOP user id and the correlation id). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R27] GR-021. Application logs carry the KBOP user id and correlation id, never email or tokens. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- [R28] GR-022. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [R29] GR-023. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [R30] GR-025. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R31] GR-027. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R32] GR-028. **No deletes** except devices (`sync_deleted`); an open downtime episode that never closes. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md` — 2.3 Behaviours the iQ simulator must produce)_
- [R33] GR-030. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R34] GR-031. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- [R35] GR-032. Deletes: S4 sends a delete for every change-tracked table, but iQ drops them except for devices (`sync_deleted`) and open downtime rows, which it saves as closed at its own processing time — Downtime deletes are detected and flagged approximate, with the stale rule as backstop (§8); ask iQ to keep deletes on more tables (they may be visible on Kafka, unverified) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_

Related to this feature, not this feature's own source:
- [R36] GR-018. The error details dialog contract (listDeviceErrors) reads health.device_error_event and ref.error_code; it is a related TCR usage health endpoint, not the widget's own operation. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R37] GR-019. DashboardWidget schema returns listed rows in a top array, three for most widgets. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R38] GR-024. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- [R39] GR-026. TCR device health — `/health` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R40] GR-029. *proactive* resets the error baseline (errors after `baseline_at` only); *device down* acknowledges the open downtime episode (§8). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R41] GR-033. **Change notifications.** After each feed run ci-service pushes a notification (server-sent events; the change signal in §14.2 tells whichever `api` replica holds the session) to sessions whose scope contains a touched device; the page then re-reads through its scoped queries, so a notification carries no data. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- [R42] GR-034. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- [R43] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R44] Data source: settled by GR-001, GR-002, GR-010, GR-012, GR-013, GR-014, GR-016, GR-030, GR-031.
- [R45] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Role mapping: **Decision needed** (GR-008 state part of it, but a BLOCKING question in this category is open).
- [R47] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Empty state: settled by GR-023.
- [R49] Displayed content (which figures, how many rows, in what order): settled by GR-022.

Retrieved for this feature but not used as a statement (read before building):
- [R50] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)
- [R52] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Introduction)
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- [R54] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)
- [R55] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV)
- [R58] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R59] `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R60] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

Golden Repo questions, conflicts and decisions:
- [R61] [BLOCKING] Conflict: The roles/access chunk (cba32996774 and c304353bd78) says Service Providers are model-scoped while other roles see every device, whereas states User scope is branch/site-scoped; the backlog (feature:11643) states neither, so the widget's role-scoping is unconfirmed.
- [R62] Question: Open question: Product must provide a freshness target for TCR device data; the PRD has none, which affects how current the downtime ranking is.

Decisions needed before coding (not blocking):
- [R63] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R64] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R65] Decision needed: Role mapping (GR-008 state part of it, but a BLOCKING question in this category is open).
- [R66] Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R67] SQ-001. Is the downtime measured against the configurable downtime threshold, or is the widget independent of it?
- [R68] SQ-002. Widget layout, empty state, loading state and navigation behavior (for example, link-through to TCR device health) are not specified by any behavioral acceptance. (Empty state is settled by GR-023)
- [R69] SQ-003. Confirm the widget's display requirements (row contents, empty-state wording, downtime format) because no behavioral acceptance covers them. (Empty state is settled by GR-023)
- [R70] SQ-004. Confirm how the Link downtime feed referenced in the story's technical considerations feeds the widget; this is a non-normative note, not an acceptance obligation.
- [R71] SQ-005. Confirm required handling of downtime episodes deleted while open and of episodes left open after later device activity (stale closure and data-quality flag), as mentioned in the technical considerations.
- [R72] SQ-006. Confirm required identity handling for staff (platform user id keyed, email as attribute only, email excluded from application logs) and institution data isolation, as mentioned in the technical considerations.
- [R73] SQ-007. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_

Open questions resolved by a verified Golden Repo statement:
- [R74] RS-1. Which TCR devices are listed, how many, and by what ordering/tie-break rule defines "longest current downtime"? — resolved by GR-022: GR-022: The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes.
- [R75] RS-2. Which fields are shown for each listed device? — resolved by GR-022: GR-022: The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes.
- [R76] RS-3. Confirm which endpoint supplies the widget's device list. — resolved by GR-001, GR-002, GR-010, GR-012, GR-013, GR-014, GR-016, GR-030, GR-031: GR-001: The architecture's TCR Device Health API exposes GET /tcr-health/flagged (listTcrHealthFlagged), where the device_down tab lists open, unacknowledged downtime episodes; rows (TcrHealthRow) carry downSince and downtimeMinutes, and the default sort is -value. GR-002: GET /tcr-health/summary (getTcrHealthSummary) returns tab counts deviceDown, preventative and proactive for TCRs only. GR-010: **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`.
- [R77] RS-4. How is current downtime computed and ranked, and how are devices outside the viewer's scope handled? Not specified by any behavioral acceptance. — resolved by GR-022: GR-022: The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes.
