# Golden Repo guidelines — As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position (feature 11647)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-003. one `row_kind = 'unlinked_coin'` row per branch and date: the sum of coin devices with no link on that date, carrying the data-quality flag. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-004. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-008. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-009. **An unlinked coin device is not listed as a device**, as the requirement says. _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-010. Its cash still counts in branch and region totals and appears as a branch-level "Unlinked coin" line with a data-quality flag; its `unlinked_coin` quarantine row alarms by _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-011. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-012. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-015. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-016. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-017. v_device_rollup.* — D — Device facts + coin linked on each `business_date`; unlinked coin per branch (§7.3a) _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-018. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-021. Coin Dispensers are always excluded as standalone entries. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- GR-019. A Coin Dispenser's inventory is rolled into its linked TCR. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
