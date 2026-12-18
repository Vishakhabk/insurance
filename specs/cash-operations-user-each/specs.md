# Feature: As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature covers drill-through from dashboard widgets to their detail pages for cash operations users. User-story context (non-normative): the user wants each dashboard widget to open its detail page to drill into the underlying figures. Normative behavior is listed under Functional Requirements.

This specification carries 10 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-010) and 29 verified Golden Repo statement(s) (GR-001 to GR-029).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: cash operations user (from the user-story statement only; this does not establish permissions).
- acceptance:AWSQA18122-7:5 governs data visibility by the signed-in user's role and assigned scope; see Functional Requirements. No role matrix is source-backed.

## Feature Development Intent

User-story context (non-normative): the user wants each dashboard widget to open its detail page so that the user can drill into the underlying figures.

## UI Design & Interaction Contract

Interaction obligations are stated once in Functional Requirements (acceptance:AWSQA18122-7:1, :2, :10). Structural context acceptance:AWSQA18122-7:15 is recorded in Source References. No further source-backed UI items.
- • Selecting any part of a widget opens its corresponding detail page. _(FR-001; Source: acceptance:AWSQA18122-7:1)_
- • Selecting the Current device inventory widget opens the detail page at /inventory. _(FR-003; Source: acceptance:AWSQA18122-7:3)_
- • Selecting each of the other six widgets opens its own corresponding detail page. _(FR-004; Source: acceptance:AWSQA18122-7:4)_
- • The destination page shows only data within the signed-in user's role and assigned scope. _(FR-005; Source: acceptance:AWSQA18122-7:5)_
- • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected. _(FR-006; Source: acceptance:AWSQA18122-7:6)_
- • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds. _(FR-007; Source: acceptance:AWSQA18122-7:7)_
- • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table. _(FR-008; Source: acceptance:AWSQA18122-7:8)_
- • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown. _(FR-009; Source: acceptance:AWSQA18122-7:9)_

From the Golden Repo:
- GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

Related to this feature, not this feature's own source:
- GR-003. `REQ-CI-CDI-002` — Current Device Inventory — Current Device Inventory - Drill-Down Navigation — `req-current-device-inventory.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-016. Current device inventory — `/inventory` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-021. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-022. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-026. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-006. `openapi: 3.2.0` _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Introduction)_
- GR-007. The dashboard widget endpoint GET /dashboard/widgets/{widget} returns totals and top lists for the seven widgets: current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage; readable by admin and user roles. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-009. The Current Device Inventory detail page is served by /inventory/summary, /inventory/items and /inventory/denominations, readable by admin and user roles, reading cash.device_inventory_current and related tables. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Current Device Inventory)_

## Business Logic & Rules

Business rules are stated once under Functional Requirements (acceptance:AWSQA18122-7:5, :6, :7, :8, :9). Related structural context: acceptance:AWSQA18122-7:11, :12, :13, :14 (see Source References).

From the Golden Repo:
- GR-001. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-004. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. `Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-011. CI's configuration schema holds every scalar setting below as a typed field with its range, step and default; the Platform Config Service holds each tenant's values and versions. CI's database has **no settings table**. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-014. A query that needs a setting receives the value as a bind parameter; nothing in SQL reads a settings table. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-029. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

Related to this feature, not this feature's own source:
- GR-002. `REQ-CI-DASH-003` — Dashboard — Dashboard - Current Inventory Widget — `req-dashboard.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-010. Only branches with forecasts can be selected (REQ-CI-COM-006). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-024. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-025. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, computed or roll-up-derived columns (`v_device_rollup.rollup_*` is a `COALESCE` and cannot use an index). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Data Model & Validation

No source-backed entities. The blueprint extracted no entities. Settings sourcing is stated in acceptance:AWSQA18122-7:8 (Functional Requirements); structural context acceptance:AWSQA18122-7:13 is in Source References.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-013. The DashboardWidget schema carries widget, headline totals, a top list (max 5 rows) and asOf and configVersion. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- GR-027. Link `cdisp`, `crcyr` (coin) — COIN_DISPENSER — coin — no: rolled into the linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md` — Devices)_
- GR-028. acc.v_user_device_scope, v_user_location_scope, v_user_rollup_scope — D — Views over `user_role`, `user_location_access`, `service_provider_model`, `ref.device`, `ref.location` (§11) _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cfg, ops, acc)_

## Functional Requirements

- [FR1] FR-001. • Selecting any part of a widget opens its corresponding detail page _(Source: acceptance:AWSQA18122-7:1)_
- [FR2] FR-002. • Each widget exposes exactly one action area rather than multiple separate links _(Source: acceptance:AWSQA18122-7:2)_
  - GR-015. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [FR3] FR-003. • Selecting the Current device inventory widget opens the detail page at /inventory _(Source: acceptance:AWSQA18122-7:3)_
- [FR4] FR-004. • Selecting each of the other six widgets opens its own corresponding detail page _(Source: acceptance:AWSQA18122-7:4)_
- [FR5] FR-005. • The destination page shows only data within the signed-in user's role and assigned scope _(Source: acceptance:AWSQA18122-7:5)_
- [FR6] FR-006. • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected _(Source: acceptance:AWSQA18122-7:6)_
  - GR-017. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation)_
- [FR7] FR-007. • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds _(Source: acceptance:AWSQA18122-7:7)_
  - GR-018. Available vault funds = vault total − vault minimum (default rule $25,000); these are deducted from the branch order total and device orders are scaled down proportionally. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-06 Order recommendation (REQ-CI-COM-006, -007, REQ-CI-SET-007))_
  - GR-019. Vault cash above the minimum is deducted from order recommendations for those branches. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-007 — Settings - Vault Minimum Rules)_
- [FR8] FR-008. • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table _(Source: acceptance:AWSQA18122-7:8)_
  - GR-020. Config schema (Contract 9) — JSON Schema of one tenant's configuration: every §10.1 setting with type, range and default, and the §10.2 rule parameters — `schemas/config/product.v1.json` — Built. Registration with the Platform Config Service waits for the services SDK (Q62) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 5. Configuration schema)_
- [FR9] FR-009. • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown _(Source: acceptance:AWSQA18122-7:9)_
- [FR10] FR-010. • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element _(Source: acceptance:AWSQA18122-7:10)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-011, GR-012, GR-029.
- Display formatting: **Decision needed** (GR-018 state part of it; decimals or rounding is not stated).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Overstock Analysis)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` (Conceptual Data Dictionary)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Selecting any part of a widget opens its corresponding detail page
**Verify:** • Selecting any part of a widget opens its corresponding detail page.

### Scenario 2: [FR-002] • Each widget exposes exactly one action area rather than multiple separate links
**Verify:** • Each widget exposes exactly one action area rather than multiple separate links.

### Scenario 3: [FR-003] • Selecting the Current device inventory widget opens the detail page at /inventory
**Verify:** • Selecting the Current device inventory widget opens the detail page at /inventory.

### Scenario 4: [FR-004] • Selecting each of the other six widgets opens its own corresponding detail page
**Verify:** • Selecting each of the other six widgets opens its own corresponding detail page.

### Scenario 5: [FR-005] • The destination page shows only data within the signed-in user's role and assigned scope
**Verify:** • The destination page shows only data within the signed-in user's role and assigned scope.

### Scenario 6: [FR-006] • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected
**Verify:** • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected.

### Scenario 7: [FR-007] • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds
**Verify:** • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds.

### Scenario 8: [FR-008] • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table
**Verify:** • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table.

### Scenario 9: [FR-009] • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown
**Verify:** • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown.

### Scenario 10: [FR-010] • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element
**Verify:** • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element.

```gherkin
Feature: As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures

  Scenario: FR-001 • Selecting any part of a widget opens its corresponding detail page
    Then • Selecting any part of a widget opens its corresponding detail page

  Scenario: FR-002 • Each widget exposes exactly one action area rather than multiple separate links
    Then • Each widget exposes exactly one action area rather than multiple separate links

  Scenario: FR-003 • Selecting the Current device inventory widget opens the detail page at /inventory
    Then • Selecting the Current device inventory widget opens the detail page at /inventory

  Scenario: FR-004 • Selecting each of the other six widgets opens its own corresponding detail page
    Then • Selecting each of the other six widgets opens its own corresponding detail page

  Scenario: FR-005 • The destination page shows only data within the signed-in user's role and assigned scope
    Then • The destination page shows only data within the signed-in user's role and assigned scope

  Scenario: FR-006 • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected
    Then • On a destination page that offers branch selection for cash order recommendations, branches without forecasts cannot be selected

  Scenario: FR-007 • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds
    Then • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds

  Scenario: FR-008 • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table
    Then • Settings values shown or applied on the destination page come from the configuration service's active version for the tenant, not from a product-side settings table

  Scenario: FR-009 • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown
    Then • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown

  Scenario: FR-010 • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element
    Then • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-7:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-7:2 | Scenario 2 | Verify that • Each widget exposes exactly one action area rather than multiple separate links. |
| FR-003 | acceptance:AWSQA18122-7:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-7:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:AWSQA18122-7:5 | Scenario 5 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-005. |
| FR-006 | acceptance:AWSQA18122-7:6 | Scenario 6 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-006. |
| FR-007 | acceptance:AWSQA18122-7:7 | Scenario 7 | Verify that • Cash order recommendations use the active configuration version values, including a default vault minimum of $25,000 that is deducted from the available vault funds. |
| FR-008 | acceptance:AWSQA18122-7:8 | Scenario 8 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-008. |
| FR-009 | acceptance:AWSQA18122-7:9 | Scenario 9 | Verify that • Device pages show hub mode derived from the device's hub cluster when cluster data is available; otherwise a device connected by TCP/IP or Serial Converter shows device-driven mode and one connected by N.O.R.M* shows unknown. |
| FR-010 | acceptance:AWSQA18122-7:10 | Scenario 10 | Verify that • A widget can be focused and activated using the keyboard alone and is announced as a single actionable element. |
| GR-001..GR-029 | 29 Golden Repo statements (17 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: source OQ-004: Routes stated only for the seven widget pages; routes for Branch Cash Positioning, TCR Usage Health, Settings and Profile are unresolved. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: source OQ-021: Whether WCAG 2.2 AA is the Cash Intelligence accessibility requirement and who tests the assembled product is unresolved. _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Conflict: The Device usage widget is routed to /usage, while the detail page named ATM Usage is ATM-only and the widget covers non-coin-dispenser devices; the destination may not match the widget's content (source OQ-003). _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (GR-018 state part of it; decimals or rounding is not stated).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may open each detail page? Golden Repo guidance describes role-based navigation and branch/site scoping for Users, but the backlog does not state its applicability to this feature.
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What interaction opens the detail page from a widget (click on the whole widget, a title link, a control), and what is the keyboard and accessibility behavior?
- SQ-002. Which backend endpoints and entities serve each destination page?
- SQ-003. Is WCAG 2.2 AA the accessibility conformance target for widget operation, and who verifies it (OQ-005, OQ-021)?
- SQ-004. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-005. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-006. OQ-002 — Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? — REQ-CI-ROLE-004, REQ-CI-PROF-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-007. OQ-013 — The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? — REQ-CI-DASH-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-008. OQ-016 — Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? REQ-CI-CDI-005 says the filter applies at all drill levels; the cards are not a drill level, and REQ-CI-CDI-001 says "all devices". Raised by Astra's backlog generation, 2026-11-12. — REQ-CI-CDI-001, REQ-CI-CDI-005 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-009. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

## Source References

- feature:11626 — feature: As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures
- story:AWSQA18122-7 — story: As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures
- acceptance:AWSQA18122-7:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:7 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:8 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:9 — normative backlog acceptance obligation
- acceptance:AWSQA18122-7:10 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 25 verdict(s) logged; changed: 4 statement(s) moved to related; 4 suggestion(s) dropped.
