# Golden Repo guidelines — As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records (feature 11631)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-019. When no devices are flagged, an empty-state message is shown. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
- GR-020. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs)_
- GR-025. TCR device health (page title TCR/TCD Maintenance Status, source OQ-003) — `/health` — Activity log — Date picker range, Segment Group status filters, Data table of events — legacy — source OQ-017 _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-028. TCR device health — `/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-029. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-030. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-034. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-008. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-010. like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-017. After submission, the device is removed from the flagged lists. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- GR-021. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-033. Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced — Status comes from downtime rows and journals; ask for both _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- GR-011. health.downtime_episode (episode_id BIGINT PK, tenant_id, device_id, _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-012. journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(`cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-027. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-031. Device down now — Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` — By every run that reads a downtime row _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-032. Every current row carries `as_of` (source event time) and `source_version`. The UI shows `as_of`. _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — 4. Freshness options)_
- GR-013. TCR device health to /health _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- GR-014. TCR device health — `/health` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-022. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-023. If a Service Provider has no serviced models, they see no devices (fail-closed). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-024. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-015. Clicking a table row opens a service record dialog for that device. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- GR-016. Submitting requires a service date. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-005 — TCR Device Health - Log Service Record)_
- GR-018. A sortable, paginated table shows the flagged devices for the active tab. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table)_
- GR-026. Service record — device; maintenance type (Device down / Preventative / Proactive service); service date; technician name; service notes; uploaded file — `REQ-CI-TDH-005` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
