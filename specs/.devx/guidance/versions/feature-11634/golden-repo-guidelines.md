# Golden Repo guidelines — As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held (feature 11634)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-010. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-022. Current device inventory — `/inventory` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-023. Each widget displays an icon, a title, and a divider above its content. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-007. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-008. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-012. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-006. cash.device_inventory_current (tenant_id, device_id PK, _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-014. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-015. device_inventory_current.total_amount — D — Σ lines.amount _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-016. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-017. ref.device (device_id INT PK, tenant_id, location_id, _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-024. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-018. The widget lists the top 3 devices by cash on hand. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_
- GR-019. Each listed device shows device name, branch name, and cash amount. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
