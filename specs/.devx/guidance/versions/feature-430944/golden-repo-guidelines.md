# Golden Repo guidelines — As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances (feature 430944)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-006. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(`projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-007. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(`projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-008. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(`projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-009. Each widget is a single clickable action area. _(`projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Overview - Navigate to Detail Pages)_
- GR-010. TCR device health — `/cash/maintenance/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(`products/cash-intelligence/domain/page-and-widget-catalog.md` — Overview widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-011. Branch Cash Positioning — Devices not on a scheduled order; overstocked TCRs — No route stated (source OQ-004) _(`products/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without an Overview widget or stated route)_
- GR-016. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-023. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-005. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(`products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-012. Needs attention now: down longer than the downtime threshold (default 240 min). _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-013. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-014. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(`projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-015. A branch is flagged only when the spread is at or above the configurable branch cash variance threshold AND the branch has at least one overstocked TCR AND the branch as a whole is not overstocked. _(`projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)_
- GR-017. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(`projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Configure - TCR Maintenance Downtime Threshold)_
- GR-020. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(`products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-004. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-029. The TCR health summary reads health.downtime_episode and ops.device_rule_state, and returns a configVersion with its counts. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-030. The TCR usage quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours, and returns a configVersion. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-026. The guidance endpoint map lists GET /tcr-health/summary and /tcr-health/flagged for TCR Device Health, for admin, user and service provider roles. _(approved design, confirm; `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-028. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-027. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-031. `REQ-CI-DASH-002` — Overview — Overview - Navigate to Detail Pages — `req-dashboard.md` _(`projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-018. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-019. If a Service Provider has no serviced models, they see no devices (fail-closed). _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/data/configuration-and-rules.md`
- `products/cash-intelligence/data/device-health.md`
- `products/cash-intelligence/domain/page-and-widget-catalog.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md`
- `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
