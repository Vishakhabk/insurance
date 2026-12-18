# Golden Repo guidelines — As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin (feature 11695)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-026. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-027. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-004. Coin Dispenser — A device linked to a TCR; never shown standalone; merged into linked TCR totals; TCR label suffixed "(+ coins)". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` — Glossary)_
- GR-005. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-006. Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-007. Rollup rows are rewritten once per feed run for the touched (location, day) pairs, not once per device-day, to avoid write contention on branch rows. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-011. **Exports stream** raw lines in primary-key order through a server-side cursor; the API pivots denominations into columns and merges coin. Never `GROUP BY` the whole export in SQL: the enterprise 90-day CSV's first row went from _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-012. Very large exports run as background jobs, under the requesting user's scope, that write a file to the tenant's bucket; the export is logged by `audit_log_export`, and the file's retention needs Legal review. _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-021. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-022. **An unlinked coin device is not listed as a device**, as the requirement says. _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-009. ref.device_link (tenant_id, parent_device_id, child_device_id, link_type VARCHAR(12) DEFAULT 'coin_rollup', origin VARCHAR(20), -- hub_cluster | workstation | comm_mode | physical_id | manual effective_from DATETIME(3), effective_to NULL, set_by NULL) _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-010. ref.device_type (device_type_code VARCHAR(16) PK, -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-013. device_family VARCHAR(8), -- atm | tcr | coin linked BOOLEAN NOT NULL DEFAULT 1, -- coin rows: 0 = unlinked coin _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-018. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-023. Ingestion derives it in priority order — same hub cluster (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER` — and an admin can override. _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-024. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-015. TCR device labels are suffixed with '(+ coins)'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation)_
- GR-016. This merging applies to the chart, denomination table, CSV export, and audit report. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
