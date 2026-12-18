# Feature: As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 25 verified Golden Repo statement(s) (GR-001 to GR-025).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor named in the feature title: cash operations user. This persona does not establish any permission or behavior; none is stated by behavioral acceptance.

From the Golden Repo:
- GR-008. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

Non-normative user-story context from the feature title: As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device.

## UI Design & Interaction Contract

- • Typing in the search box filters the items of the current drill level by name. _(FR-001; Source: acceptance:AWSQA18122-29:1)_
- • Items whose names do not match the search text are hidden at the current drill level. _(FR-003; Source: acceptance:AWSQA18122-29:3)_
- • The search box is cleared automatically when the user drills to a different level. _(FR-004; Source: acceptance:AWSQA18122-29:4)_
- • After the search box is cleared by a level change, all items of the new level are shown. _(FR-005; Source: acceptance:AWSQA18122-29:5)_

From the Golden Repo:
- GR-005. Breadcrumb drill-down Region → Branch → Device with picker menus and count chips; device level does not drill further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-006. Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-018. The default view level is regions. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-019. The device level does not drill down further. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation)_
- GR-020. Current device inventory — `/inventory` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-021. **Field**: associate the label (`for`/`id`), put helper text in `aria-describedby`, set `aria-invalid` on error. The red border is never the only signal. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-022. **Icon Button**: always an `aria-label`; there is no visible text. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md` — Structure and naming, per component)_
- GR-023. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-024. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
- GR-011. The inventory items list is sortable by name and cash, defaulting to name. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

Related to this feature, not this feature's own source:
- GR-009. `description: Case-insensitive name filter over devices, branches and regions at the current level.` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-010. The Current Device Inventory items list is served by GET /inventory/items, which takes level, locationId, deviceType, q (Search), sort, cursor and limit parameters. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_
- GR-012. The drill level query parameter takes region, branch or device, defaulting to region; the device level does not drill further. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-013. locationId identifies the parent location of the current drill level. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

The filtering and clearing rules are stated once in Functional Requirements (acceptance:AWSQA18122-29:1 through acceptance:AWSQA18122-29:5) and are not repeated here.

From the Golden Repo:
- GR-001. `REQ-CI-CDI-006` — Current Device Inventory — Current Device Inventory - Search — `req-current-device-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

Related to this feature, not this feature's own source:
- GR-007. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Data Model & Validation

From the Golden Repo:
- GR-002. Region — name; count of branches — drill-down, breadcrumbs _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-003. Device (common) — name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count — multiple _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-004. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Related to this feature, not this feature's own source:
- GR-014. InventoryItem names carry "(+ coins)" for a TCR with linked coin dispensers, which is the name a search would match against. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-015. GET /inventory/items reads cash.device_inventory_current, cash.v_device_rollup and ref.device_link. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Functional Requirements

- [FR1] FR-001. • Typing in the search box filters the items of the current drill level by name _(Source: acceptance:AWSQA18122-29:1)_
  - GR-016. A search box filters the current level's items by name, case-insensitive. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- [FR2] FR-002. • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised _(Source: acceptance:AWSQA18122-29:2)_
- [FR3] FR-003. • Items whose names do not match the search text are hidden at the current drill level _(Source: acceptance:AWSQA18122-29:3)_
- [FR4] FR-004. • The search box is cleared automatically when the user drills to a different level _(Source: acceptance:AWSQA18122-29:4)_
  - GR-017. The search input clears automatically when drilling to a different level. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-006 — Current Device Inventory - Search)_
- [FR5] FR-005. • After the search box is cleared by a level change, all items of the new level are shown _(Source: acceptance:AWSQA18122-29:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-025. Select this pack, with the Architecture Context Pack (`docs/architecture-context-pack.md`), when a flow produces technical specifications, test cases or work items with acceptance criteria. _(Golden Repo requirement: `cash-intelligence-golden-repo/docs/test-harness-context-pack.md` — Test Harness Context Pack)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-004.
- Display formatting: **Decision needed** (GR-003 state part of it; decimals or rounding is not stated).
- Role mapping: settled by GR-008.
- Loading and error states: settled by GR-021.
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-08 Maintenance alerting (`REQ-CI-TDH-006`, `REQ-CI-SET-002`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Dashboard widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Typing in the search box filters the items of the current drill level by name
**Verify:** • Typing in the search box filters the items of the current drill level by name.

### Scenario 2: [FR-002] • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised
**Verify:** • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised.

### Scenario 3: [FR-003] • Items whose names do not match the search text are hidden at the current drill level
**Verify:** • Items whose names do not match the search text are hidden at the current drill level.

### Scenario 4: [FR-004] • The search box is cleared automatically when the user drills to a different level
**Verify:** • The search box is cleared automatically when the user drills to a different level.

### Scenario 5: [FR-005] • After the search box is cleared by a level change, all items of the new level are shown
**Verify:** • After the search box is cleared by a level change, all items of the new level are shown.

```gherkin
Feature: As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device

  Scenario: FR-001 • Typing in the search box filters the items of the current drill level by name
    Then • Typing in the search box filters the items of the current drill level by name

  Scenario: FR-002 • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised
    Then • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised

  Scenario: FR-003 • Items whose names do not match the search text are hidden at the current drill level
    Then • Items whose names do not match the search text are hidden at the current drill level

  Scenario: FR-004 • The search box is cleared automatically when the user drills to a different level
    Then • The search box is cleared automatically when the user drills to a different level

  Scenario: FR-005 • After the search box is cleared by a level change, all items of the new level are shown
    Then • After the search box is cleared by a level change, all items of the new level are shown
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-29:1 | Scenario 1 | Verify that • Typing in the search box filters the items of the current drill level by name. |
| FR-002 | acceptance:AWSQA18122-29:2 | Scenario 2 | Verify that • Matching ignores letter case, so a lowercase query finds an item whose name is capitalised. |
| FR-003 | acceptance:AWSQA18122-29:3 | Scenario 3 | Verify that • Items whose names do not match the search text are hidden at the current drill level. |
| FR-004 | acceptance:AWSQA18122-29:4 | Scenario 4 | Verify that • The search box is cleared automatically when the user drills to a different level. |
| FR-005 | acceptance:AWSQA18122-29:5 | Scenario 5 | Verify that • After the search box is cleared by a level change, all items of the new level are shown. |
| GR-001..GR-025 | 25 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-003 state part of it; decimals or rounding is not stated).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What is shown when no name matches (empty-state behavior) and how is a failed search handled? / Confirm UI details of the search box (placement, placeholder, empty-result state, minimum characters, debounce).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What are the matching rules for the name search (case sensitivity, partial vs exact match, minimum characters) and when is the search applied (as the user types or on submit)?
- SQ-002. Which kinds of entries can the search return and in what form: regions, branches and devices, and how are matches shown in the inventory view (filtering, highlighting, expansion of the Region → Branch → Device hierarchy)?
- SQ-003. Which API operation or data source supplies the search results? (GR-004 settle this category but do not mention "operation")
- SQ-004. Confirm whether the search matches the decorated name including the "(+ coins)" suffix for a TCR with linked coin dispensers.
- SQ-005. Confirm Guidance reference context (not owned requirements): the Golden Repo OpenAPI describes GET /inventory/items with a `q` search parameter (case-insensitive name filter over devices, branches and regions at the current level). Whether this feature requires that operation.

Resolved by a verified Golden Repo statement:
- RS-1. Does the search interact with the existing Device Type filter (Both, ATMs Only, TCRs Only) and with branch/site scoping for the User role? — resolved by GR-008: GR-008: **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed).

## Source References

- feature:11648 — feature: As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device
- story:AWSQA18122-29 — story: As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device
- acceptance:AWSQA18122-29:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-29:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-29:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-29:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-29:5 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- Selected guidance: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/docs/test-harness-context-pack.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: not run (the checking call failed or was rejected); the specification is kept as assembled.
