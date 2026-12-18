# Golden Repo guidelines — As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device (feature 11648)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-005. Breadcrumb drill-down Region → Branch → Device with picker menus and count chips; device level does not drill further. _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-006. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-018. The default view level is regions. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. The device level does not drill down further. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. Current device inventory — `/inventory` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-021. **Field**: associate the label (`for`/`id`), put helper text in `aria-describedby`, set `aria-invalid` on error. The red border is never the only signal. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-022. **Icon Button**: always an `aria-label`; there is no visible text. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-023. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-024. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-011. The inventory items list is sortable by name and cash, defaulting to name. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-001. `REQ-CI-CDI-006` — Current Device Inventory — Current Device Inventory - Search — `req-current-device-inventory.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. Region — name; count of branches — drill-down, breadcrumbs _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-004. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-016. A search box filters the current level's items by name, case-insensitive. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- GR-017. The search input clears automatically when drilling to a different level. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- GR-025. Select this pack, with the Architecture Context Pack (`docs/architecture-context-pack.md`), when a flow produces technical specifications, test cases or work items with acceptance criteria. _(`cash-intelligence-golden-repo/docs/test-harness-context-pack.md` — Test Harness Context Pack)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/docs/test-harness-context-pack.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
