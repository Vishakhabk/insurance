# Golden Repo guidelines — As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors (feature 430584)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. The page includes TCR devices only. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-009. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-013. Selecting a quadrant reveals the detail table for that group. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- GR-016. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. GET /tcr-usage/quadrants returns device counts per uptime/utilization quadrant for TCRs only, taking location and From/To date parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-018. GET /tcr-usage/devices returns the quadrant detail table, requiring a quadrant query parameter, with location, date range, sort and paging parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-019. GET /tcr-usage/export exports either the transactions CSV or the usage report CSV, selected by the report parameter, with location and date range parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- GR-021. Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves (`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`). _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-006. `error_count_total` includes severity 0 (unknown), so error totals are not lost. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-007. Load/unload is replenishment, not usage. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-010. The gauge, table, and exports respect the current scope and period. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_
- GR-012. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below). _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge)_
- GR-003. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location rollups (`cash.location_daily_*`) `v_user_rollup_scope`. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-004. **TCR transaction count** = distinct `transaction_id` over **customer** rows only. _(`products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-014. Where the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a". _(`products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-011. Service Providers see only the device models they service; all other roles see every device. _(`projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/cash-facts.md`
- `products/cash-intelligence/data/device-health.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
