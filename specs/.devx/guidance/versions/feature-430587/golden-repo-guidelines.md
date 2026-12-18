# Golden Repo guidelines — As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view (feature 430587)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-008. The scope switcher drills region to branch. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-011. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- GR-012. An empty-state message is shown when no TCRs are in the group for the current scope and period. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- GR-013. Clicking an error badge opens a dialog grouping errors by message with Occurrences, Total Downtime (Min), and Error Descriptions. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)_
- GR-014. The filename follows the pattern 'Meridian Bank TCR-TCD Usage Report {date}.csv'. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report)_
- GR-030. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-009. Service Providers see only the device models they service; all other roles see every device. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-010. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- GR-015. "Imbalanced" when left/right usage differ by more than 30. _(`projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-11 TCR Usage Health quadrants (REQ-CI-TUH-002, -003))_
- GR-016. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_
- GR-017. If a Service Provider has no serviced models, they see no devices (fail-closed). _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-019. **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). _(`products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-005. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-006. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-022. The quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours (a reads line). _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-023. The quadrant detail operation reads cash.device_daily_activity and health.device_error_event (a reads line). _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-024. The device errors operation reads health.device_error_event and ref.error_code (a reads line). _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-028. Periods — `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Guidance describes a quadrants read for TCR Usage Health that takes locationId and a from/to period and returns device counts per quadrant plus configVersion. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-025. The export operation for TCR Usage Health produces either a transactions CSV or a usage report CSV selected by the report parameter. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-027. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-026. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-029. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(`products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/architecture-overview.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/data/device-health.md`
- `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
