# Feature: As a cash operations user, I want the Device usage widget to open its detail page at /usage so that I can review how devices are used
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative context: the Golden Repo guidance lists `Device usage to /usage` among the Dashboard widget navigation routes, and says each widget is a single clickable action area. These are reference guidance, not owned backlog acceptance.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 31 verified Golden Repo statement(s) (GR-001 to GR-031).

## Scope

In scope: the seven behavioral acceptance obligations (acceptance:AWSQA18122-13:1 through acceptance:AWSQA18122-13:7), stated under Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (named in the feature title): cash operations user. This names the persona only; no permissions or behaviors are established by behavioral acceptance.
No source-backed permission items. Role/permission handling is raised in Open Questions.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-007. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

User-story context (non-normative): as a cash operations user, the intent is for the Device usage widget to open its detail page at /usage so the user can review how devices are used. No behavioral acceptance supports further detail.

## UI Design & Interaction Contract

Interaction behavior is stated in acceptance:AWSQA18122-13:1 (Functional Requirements). Non-normative reference guidance lists the Device usage widget route as `/usage`. No further source-backed UI items.
- • Selecting the Device usage widget navigates to the detail page at /usage. _(FR-001; Source: acceptance:AWSQA18122-13:1)_
- • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages. _(FR-004; Source: acceptance:AWSQA18122-13:4)_
- • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate. _(FR-006; Source: acceptance:AWSQA18122-13:6)_
- • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag. _(FR-007; Source: acceptance:AWSQA18122-13:7)_

From the Golden Repo:
- GR-001. Device usage to /usage _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- GR-002. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-003. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- GR-004. Each listed device shows device name, branch, and transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- GR-011. Device usage — `/usage` — ATM Usage — Widget: non-coin-dispenser devices; page: ATM devices only (see source OQ-003) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-029. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-030. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-031. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- GR-005. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-023. The Device usage dashboard widget lists up to five top rows (DashboardWidget.top maxItems 5), versus three for most other widgets. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-022. GET /dashboard/widgets/{widget} serves the device-usage dashboard widget alongside six other widgets; widgets are computed at request time from the same sources as the detail page. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-027. TCR Usage Health export reads daily device activity by denomination, device error events and the audit log. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_

## Business Logic & Rules

Normative business rules are stated once under Functional Requirements: acceptance:AWSQA18122-13:2, :3, :4, :5, :6 and :7. No additional source-backed rules.

From the Golden Repo:
- GR-012. Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-013. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-014. A rollup writer first locks the touched `ref.location` rows in ascending `location_id` order, so two writers of one branch-day (a feed run and a queued rollup) serialise instead of losing an update. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-017. Where no EJ feed exists, `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as least used. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-018. A Link downtime row **deleted while open**: S4 sends the delete, and iQ saves it as a close with `downend` set to iQ's own processing time and `downlength` computed from it (`S4TableConverterDowntimeHandler`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-019. As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- GR-025. P3 — **Explicit business date, assigned once per source with that source's own rule.** Link: UTC timestamp → branch IANA zone, then the EOD cutoff (before 09:00 local → previous day). CO: UTC − fixed `TermOffset` minutes (CO's own inverse, no DST); EJ auto-loads: the stored local date. Never re-derive one source's date with another's rule — `research/60` headline 2–3, C4 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

Related to this feature, not this feature's own source:
- GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-008. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-009. Bottom 5% and Top 5% of devices by total transactions in scope/window; Dashboard widget shows the 5 least-used devices over the last 90 days. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-13 Usage outliers (REQ-CI-AUSE-006, REQ-CI-DASH-009))_
- GR-010. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-015. `coin`, `atm`), ATM Usage map and line chart (`atm`, including the date dialog's deposit/dispense split). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- GR-026. P11 — **Derived values are computed at request time**, except rule/alert state, device projections and the optional dashboard 90-day aggregate (§15), which are materialized and **refreshed on any input change, including configuration changes** — Keeps Settings instantly effective; G4 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

## Data Model & Validation

From the Golden Repo:
- GR-016. ATM Usage — `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo — Heat-map buckets, top/bottom 5% _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-020. cash.location_daily_activity (tenant_id, location_id, business_date, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_

Related to this feature, not this feature's own source:
- GR-024. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

## Functional Requirements

- [FR1] FR-001. • Selecting the Device usage widget navigates to the detail page at /usage. _(Source: acceptance:AWSQA18122-13:1)_
  - GR-021. Device usage — `/usage` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [FR2] FR-002. • A device's usage for a day is attributed to the location the device had on that business date, not its current location. _(Source: acceptance:AWSQA18122-13:2)_
- [FR3] FR-003. • When a device is moved or a coin link changes, the affected historical rollups are recomputed. _(Source: acceptance:AWSQA18122-13:3)_
- [FR4] FR-004. • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages. _(Source: acceptance:AWSQA18122-13:4)_
- [FR5] FR-005. • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update. _(Source: acceptance:AWSQA18122-13:5)_
- [FR6] FR-006. • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate. _(Source: acceptance:AWSQA18122-13:6)_
- [FR7] FR-007. • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag. _(Source: acceptance:AWSQA18122-13:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Related to this feature, not this feature's own source:
- GR-028. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-012, GR-013, GR-014, GR-016, GR-017, GR-019, GR-020.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` (5. Audit session creation and validation failures in `audit.audit_log` once the tenant is resolved. There is no).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Settings - Cash Order Thresholds)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` (Appendix A — Data lineage register > cash)
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` (4. Core tables:)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • Selecting the Device usage widget navigates to the detail page at /usage
**Verify:** • Selecting the Device usage widget navigates to the detail page at /usage.

### Scenario 2: [FR-002] • A device's usage for a day is attributed to the location the device had on that business date, not its current location
**Verify:** • A device's usage for a day is attributed to the location the device had on that business date, not its current location.

### Scenario 3: [FR-003] • When a device is moved or a coin link changes, the affected historical rollups are recomputed
**Verify:** • When a device is moved or a coin link changes, the affected historical rollups are recomputed.

### Scenario 4: [FR-004] • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages
**Verify:** • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages.

### Scenario 5: [FR-005] • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update
**Verify:** • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update.

### Scenario 6: [FR-006] • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate
**Verify:** • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate.

### Scenario 7: [FR-007] • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag
**Verify:** • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag.

```gherkin
Feature: As a cash operations user, I want the Device usage widget to open its detail page at /usage so that I can review how devices are used

  Scenario: FR-001 • Selecting the Device usage widget navigates to the detail page at /usage
    Then • Selecting the Device usage widget navigates to the detail page at /usage

  Scenario: FR-002 • A device's usage for a day is attributed to the location the device had on that business date, not its current location
    Then • A device's usage for a day is attributed to the location the device had on that business date, not its current location

  Scenario: FR-003 • When a device is moved or a coin link changes, the affected historical rollups are recomputed
    Then • When a device is moved or a coin link changes, the affected historical rollups are recomputed

  Scenario: FR-004 • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages
    Then • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages

  Scenario: FR-005 • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update
    Then • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update

  Scenario: FR-006 • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate
    Then • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate

  Scenario: FR-007 • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag
    Then • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-13:1 | Scenario 1 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-001. |
| FR-002 | acceptance:AWSQA18122-13:2 | Scenario 2 | Verify that • A device's usage for a day is attributed to the location the device had on that business date, not its current location. |
| FR-003 | acceptance:AWSQA18122-13:3 | Scenario 3 | Verify that • When a device is moved or a coin link changes, the affected historical rollups are recomputed. |
| FR-004 | acceptance:AWSQA18122-13:4 | Scenario 4 | Verify that • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages. |
| FR-005 | acceptance:AWSQA18122-13:5 | Scenario 5 | Verify that • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update. |
| FR-006 | acceptance:AWSQA18122-13:6 | Scenario 6 | Verify that • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate. |
| FR-007 | acceptance:AWSQA18122-13:7 | Scenario 7 | Verify that • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag. |
| GR-001..GR-031 | 31 Golden Repo statements (14 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The catalog states the Device usage widget scope as non-coin-dispenser devices but the detail page scope as ATM devices only (referencing source OQ-003), and the domain model says TCD is undefined; the widget and page device scopes therefore differ and are unresolved. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002); `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Device types named in the source)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Confirm which roles may reach /usage and how restricted roles are handled; the role/route restrictions in guidance are not part of owned acceptance. / Confirm permissions and access scope for the cash operations user on /usage.
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Confirm application types for this feature; none were selected in job settings.
- SQ-002. Which entities or data structures hold device usage, rollups and downtime episodes?
- SQ-003. Confirm whether the /usage detail page content (for example regional/branch drill-down, map, low/high usage tables) is in scope for this feature or belongs to another feature.

## Source References

- feature:11632 — feature: As a cash operations user, I want the Device usage widget to open its detail page at /usage so that I can review how devices are used
- story:AWSQA18122-13 — story: As a cash operations user, I want the Device usage widget to open its detail page at /usage so that I can review how devices are used
- acceptance:AWSQA18122-13:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:6 — normative backlog acceptance obligation
- acceptance:AWSQA18122-13:7 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 32 verdict(s) logged; changed: 6 statement(s) moved to related; 1 settled decision(s) reopened; 3 resolved question(s) reopened; 1 suggestion(s) dropped.
