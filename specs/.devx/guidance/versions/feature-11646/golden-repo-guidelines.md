# Golden Repo guidelines — As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level (feature 11646)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-014. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-019. The device level does not drill down further. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. Current device inventory — `/inventory` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-021. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-001. `REQ-CI-CDI-005` — Current Device Inventory — Current Device Inventory - Filter by Device Type — `req-current-device-inventory.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. **An unlinked coin device is not listed as a device**, as the requirement says. _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-013. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows its date. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-017. Coin Dispensers are always excluded as standalone entries. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- GR-007. device_family VARCHAR(8), -- atm | tcr | coin | vault _(`cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-012. cash.device_inventory_current (tenant_id, device_id PK, _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-015. A Device Type pill selector offers: Both (default), ATMs Only, TCRs Only. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- GR-016. The filter applies at all drill levels. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type)_
- GR-018. The default view level is regions. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
