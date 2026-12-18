# Golden Repo guidelines — As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance (feature 11633)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-009. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-003. **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-004. **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-002. cash.device_inventory_current (tenant_id, device_id PK, as_of DATETIME(3), source_system, source_version VARCHAR(64), basis VARCHAR(12), -- live | last_eod total_amount DECIMAL(19,4), _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. device_inventory_current.total_amount — D — Σ lines.amount _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-011. device_inventory_current.basis — D — `live` (TCR) / `last_eod` (ATM) _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-012. Current Inventory — `cash.device_inventory_current(_line)` — Replaced by every run that changes the device; the prior version moves to `_hist` _(`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` — Real-time behaviour)_
- GR-013. **Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current inventory, snapshots and daily facts: _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-014. The widget displays total cash across all devices, formatted as USD with no decimal places. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-003 — Dashboard - Current Inventory Widget)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
