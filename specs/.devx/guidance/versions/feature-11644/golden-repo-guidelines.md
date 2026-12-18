# Golden Repo guidelines — As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination (feature 11644)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-006. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-017. Drill-down is performed using the breadcrumb navigation: clicking a breadcrumb link or its down-arrow opens a picker menu. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- GR-023. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-028. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-029. `bg/secondary/default` and `bg/tertiary/default` and are for accents, tags, charts and marketing surfaces. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Emphasis words are not colour words)_
- GR-001. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-026. `Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Organisational hierarchy)_
- GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-008. The denomination breakdown operation reads cash.device_inventory_current_line. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-009. cash.device_inventory_current_line (tenant_id, device_id, bin_role, denomination_id, note_count INT, face_value DECIMAL(9,2), amount GENERATED ALWAYS AS (note_count * face_value) STORED, _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-010. A DenominationBreakdown response carries lines with denominationId, label, count and amount. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- GR-012. media_type VARCHAR(8), -- note | coin | unsorted _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Denominations and error catalog)_
- GR-022. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-027. cash_device_inventory_current ||--o{ cash_device_inventory_current_line : lines _(`cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- GR-014. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-015. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-018. Y-axis abbreviated in thousands (k); tooltips currency-formatted. _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
