# Golden Repo guidelines — As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service (feature 11643)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-006. Needs attention now - devices down longer than the configurable downtime threshold _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-017. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-027. Each widget displays an icon, a title, and a divider above its content. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-001. The architecture's TCR Device Health API exposes GET /tcr-health/flagged (listTcrHealthFlagged), where the device_down tab lists open, unacknowledged downtime episodes; rows (TcrHealthRow) carry downSince and downtimeMinutes, and the default sort is -value. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-002. GET /tcr-health/summary (getTcrHealthSummary) returns tab counts deviceDown, preventative and proactive for TCRs only. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-003. Needs attention now: down longer than the downtime threshold (default 240 min). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-004. The value drives TCR Device Health downtime flagging. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- GR-005. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold)_
- GR-007. Service Providers see only the device models they service; all other roles see every device. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — 2. Three clickable cards act as tabs, each showing a count:)_
- GR-009. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-010. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-011. Logging a *device down* service record acknowledges the open episode, removing the device from the list (BAP-77). _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-012. As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-013. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-014. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-015. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-020. Email is an attribute, never a key, and never written to application logs (log the KBOP user id and the correlation id). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-021. Application logs carry the KBOP user id and correlation id, never email or tokens. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-025. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-028. **No deletes** except devices (`sync_deleted`); an open downtime episode that never closes. _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md` — 2.3 Behaviours the iQ simulator must produce)_
- GR-032. Deletes: S4 sends a delete for every change-tracked table, but iQ drops them except for devices (`sync_deleted`) and open downtime rows, which it saves as closed at its own processing time — Downtime deletes are detected and flagged approximate, with the stale rule as backstop (§8); ask iQ to keep deletes on more tables (they may be visible on Kafka, unverified) _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- GR-016. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-030. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-031. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- GR-022. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_
- GR-023. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
