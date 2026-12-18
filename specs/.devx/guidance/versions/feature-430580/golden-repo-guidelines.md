# Golden Repo guidelines — As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance (feature 430580)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-023. A User's analytics are scoped to their assigned branches/sites. _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-024. A User cannot access the Admin section or Configure. _(`projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- GR-005. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(`projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-007. Total devices - count of all devices _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- GR-008. Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — 1. The page displays two summary cards:)_
- GR-018. The default view level is regions. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. Drill-down is performed using the scope switcher, which shows the parent, the siblings and the next level, each with a count. The chosen scope carries across pages. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. At the regions level, a region picker menu lists all regions; selecting one drills into its branches. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-021. At the branches level, a branch picker menu lists the selected region's branches; selecting one drills into its devices. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-022. The device level does not drill down further. _(`projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-001. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(`products/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-025. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-010. The guidance API contract defines GET /inventory/summary returning totalDevices and totalCash (Money) with asOf and appliedFilters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-011. The guidance API contract defines GET /inventory/items listing items of the current drill level (region, branch, device) with cash, with level and locationId parameters. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-012. The guidance API contract defines GET /locations returning locations in the caller's scope with device counts by type. _(approved design, confirm; `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Session and reference)_
- GR-015. Current Device Inventory — `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` — admin, user — CDI-001…007 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-017. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `products/cash-intelligence/data/cash-facts.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
