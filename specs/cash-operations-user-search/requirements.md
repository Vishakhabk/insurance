## Functional Acceptance Criteria

Non-normative context (feature title, not an obligation): a cash operations user wants to search the Current Device Inventory by name in order to find a region, branch or device.

**Open Questions**
- [R1] acceptance:AWSQA18122-29:1: • Typing in the search box filters the items of the current drill level by name _(FR-001)_
- [R2] acceptance:AWSQA18122-29:2: • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised _(FR-002)_
- [R3] acceptance:AWSQA18122-29:3: • Items whose names do not match the search text are hidden at the current drill level _(FR-003)_
- [R4] acceptance:AWSQA18122-29:4: • The search box is cleared automatically when the user drills to a different level _(FR-004)_
- [R5] acceptance:AWSQA18122-29:5: • After the search box is cleared by a level change, all items of the new level are shown _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R6] feature:11648 — Feature "As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device" (state: New). Parent epic: 11620 "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1).

- [R7] Behavioral acceptance obligations covered, each stated once under Functional Acceptance Criteria: acceptance:AWSQA18122-29:1, acceptance:AWSQA18122-29:2, acceptance:AWSQA18122-29:3, acceptance:AWSQA18122-29:4, acceptance:AWSQA18122-29:5.

## Assumptions

Not specified in the source.

## Notes

- [R8] Open Question: The owned acceptance does not state which item attributes are matched beyond "name" at each drill level (region, branch, device), or whether matching is substring or prefix based. Confirm the matching behavior.
- [R9] Open Question: The owned acceptance does not state the behavior when the search text matches no items at the current drill level (for example, whether an empty-state message is shown). Confirm the expected behavior.

## Golden Repo Statements

- [R10] GR-001. `REQ-CI-CDI-006` — Current Device Inventory — Current Device Inventory - Search — `req-current-device-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R11] GR-002. Region — name; count of branches — drill-down, breadcrumbs _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R12] GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R13] GR-004. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [R14] GR-005. Breadcrumb drill-down Region → Branch → Device with picker menus and count chips; device level does not drill further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R15] GR-006. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R16] GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R17] GR-011. The inventory items list is sortable by name and cash, defaulting to name. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R18] GR-016. A search box filters the current level's items by name, case-insensitive. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- [R19] GR-017. The search input clears automatically when drilling to a different level. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- [R20] GR-018. The default view level is regions. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R21] GR-019. The device level does not drill down further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- [R22] GR-020. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R23] GR-021. **Field**: associate the label (`for`/`id`), put helper text in `aria-describedby`, set `aria-invalid` on error. The red border is never the only signal. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- [R24] GR-022. **Icon Button**: always an `aria-label`; there is no visible text. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- [R25] GR-023. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R26] GR-024. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R27] GR-025. Select this pack, with the Architecture Context Pack (`docs/architecture-context-pack.md`), when a flow produces technical specifications, test cases or work items with acceptance criteria. _(Golden Repo requirement: `cash-intelligence-golden-repo/docs/test-harness-context-pack.md` — Test Harness Context Pack)_

Related to this feature, not this feature's own source:
- [R28] GR-007. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R29] GR-009. `description: Case-insensitive name filter over devices, branches and regions at the current level.` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R30] GR-010. The Current Device Inventory items list is served by GET /inventory/items, which takes level, locationId, deviceType, q (Search), sort, cursor and limit parameters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- [R31] GR-012. The drill level query parameter takes region, branch or device, defaulting to region; the device level does not drill further. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R32] GR-013. locationId identifies the parent location of the current drill level. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R33] GR-014. InventoryItem names carry "(+ coins)" for a TCR with linked coin dispensers, which is the name a search would match against. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R34] GR-015. GET /inventory/items reads cash.device_inventory_current, cash.v_device_rollup and ref.device_link. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

Decision checklist:
- [R35] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Data source: settled by GR-004.
- [R37] Display formatting: **Decision needed** (GR-003 state part of it; decimals or rounding is not stated).
- [R38] Role mapping: settled by GR-008.
- [R39] Loading and error states: settled by GR-021.
- [R40] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R43] `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- [R44] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R48] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-08 Maintenance alerting (`REQ-CI-TDH-006`, `REQ-CI-SET-002`))
- [R49] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R51] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- [R52] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Dashboard widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- [R53] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

Decisions needed before coding (not blocking):
- [R54] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R55] Decision needed: Display formatting (GR-003 state part of it; decimals or rounding is not stated).
- [R56] Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: Confirm the intended UI behavior (placement, placeholder text, clear control, empty-result messaging) of the search box; none is specified in a behavioral acceptance obligation.
- [R57] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R58] SQ-001. Which searchable levels (region, branch, device) and which match semantics (e.g. partial vs exact, case sensitivity) apply?
- [R59] SQ-002. The story narrative describes a name search over the Current Device Inventory (case-insensitive filtering, current drill level only, search box cleared on level change).
- [R60] SQ-003. No performance, accessibility or other non-functional targets for search are stated in the owned source evidence.

Open questions resolved by a verified Golden Repo statement:
- [R61] RS-1. Confirm which API operation(s), if any, serve the Current Device Inventory name search, including request, response and error behavior; none are specified in the owned source evidence. — resolved by GR-004, GR-021: GR-004: Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed GR-021: **Field**: associate the label (`for`/`id`), put helper text in `aria-describedby`, set `aria-invalid` on error. The red border is never the only signal.
