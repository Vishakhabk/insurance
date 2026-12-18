## Functional Acceptance Criteria

Non-normative user-story context (not a verified behavior): the cash operations user wants selecting the Device usage widget to open the Device usage detail page at `/usage`.

**Open Questions**
- [R1] acceptance:AWSQA18122-13:1: • Selecting the Device usage widget navigates to the detail page at /usage. _(FR-001)_
- [R2] acceptance:AWSQA18122-13:2: • A device's usage for a day is attributed to the location the device had on that business date, not its current location. _(FR-002)_
- [R3] acceptance:AWSQA18122-13:3: • When a device is moved or a coin link changes, the affected historical rollups are recomputed. _(FR-003)_
- [R4] acceptance:AWSQA18122-13:4: • Coin device usage is added to TCR only on pages marked "(+ coins)" and never on coin-excluding pages. _(FR-004)_
- [R5] acceptance:AWSQA18122-13:5: • Branch totals touched by one feed run are rewritten once per location and day, and two writers of the same branch-day do not lose an update. _(FR-005)_
- [R6] acceptance:AWSQA18122-13:6: • A downtime episode deleted while open is shown as closed by source delete with its end time marked approximate. _(FR-006)_
- [R7] acceptance:AWSQA18122-13:7: • An episode still open after later device activity, with no open episode at the next reference sync, is closed as stale; until then it shows as open with a data-quality flag. _(FR-007)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No additional source-backed items beyond the obligations stated in Functional Acceptance Criteria (cited by ID: acceptance:AWSQA18122-13:2, acceptance:AWSQA18122-13:3, acceptance:AWSQA18122-13:5). No blueprint entities were extracted for this feature.

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R8] Source epic context: epic 11620, "Cash Intelligence Dashboard and Widget Navigation" (external ID AWSQA18122-1). This is traceability context only and is not a requirement.
- [R9] Blueprint apiOperations: none. Blueprint entities: none.

- [R10] Reference documentation cited by the story: `page-and-widget-catalog.md`.
- [R11] Blueprint contracts: no API operations and no entities extracted.

All seven obligations trace to parent story story:AWSQA18122-13 (story ID 11632): acceptance:AWSQA18122-13:1 through acceptance:AWSQA18122-13:7.

## Assumptions

- [R12] No behavioral requirements are assumed beyond what the owned source evidence states; the feature title is treated as non-normative narrative context.

## Notes

- [R13] Golden Repo guidance is reference material only and is not restated here as requirements.

## Golden Repo Statements

- [R14] GR-001. Device usage to /usage _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R15] GR-002. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R16] GR-003. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- [R17] GR-004. Each listed device shows device name, branch, and transaction count. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-009 — Dashboard - Device Usage Widget)_
- [R18] GR-011. Device usage — `/usage` — ATM Usage — Widget: non-coin-dispenser devices; page: ATM devices only (see source OQ-003) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R19] GR-012. Each device-day is attributed to the device's location **as of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the rollup recompute for the affected history. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R20] GR-013. Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin): "(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R21] GR-014. A rollup writer first locks the touched `ref.location` rows in ascending `location_id` order, so two writers of one branch-day (a feed run and a queued rollup) serialise instead of losing an update. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R22] GR-016. ATM Usage — `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo — Heat-map buckets, top/bottom 5% _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R23] GR-017. Where no EJ feed exists, `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as least used. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- [R24] GR-018. A Link downtime row **deleted while open**: S4 sends the delete, and iQ saves it as a close with `downend` set to iQ's own processing time and `downlength` computed from it (`S4TableConverterDowntimeHandler`). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R25] GR-019. As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until then it is shown as open with a data-quality flag. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_
- [R26] GR-020. cash.location_daily_activity (tenant_id, location_id, business_date, _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R27] GR-021. Device usage — `/usage` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R28] GR-025. P3 — **Explicit business date, assigned once per source with that source's own rule.** Link: UTC timestamp → branch IANA zone, then the EOD cutoff (before 09:00 local → previous day). CO: UTC − fixed `TermOffset` minutes (CO's own inverse, no DST); EJ auto-loads: the stored local date. Never re-derive one source's date with another's rule — `research/60` headline 2–3, C4 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R29] GR-029. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R30] GR-030. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R31] GR-031. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- [R32] GR-005. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R33] GR-006. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R34] GR-007. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R35] GR-008. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R36] GR-009. Bottom 5% and Top 5% of devices by total transactions in scope/window; Dashboard widget shows the 5 least-used devices over the last 90 days. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-13 Usage outliers (REQ-CI-AUSE-006, REQ-CI-DASH-009))_
- [R37] GR-010. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R38] GR-015. `coin`, `atm`), ATM Usage map and line chart (`atm`, including the date dialog's deposit/dispense split). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.3a Location rollups (fleet-wide pages))_
- [R39] GR-022. GET /dashboard/widgets/{widget} serves the device-usage dashboard widget alongside six other widgets; widgets are computed at request time from the same sources as the detail page. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R40] GR-023. The Device usage dashboard widget lists up to five top rows (DashboardWidget.top maxItems 5), versus three for most other widgets. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R41] GR-024. TCR (specific) — notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser — `REQ-CI-TDH-*`, `REQ-CI-TUH-*` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R42] GR-026. P11 — **Derived values are computed at request time**, except rule/alert state, device projections and the optional dashboard 90-day aggregate (§15), which are materialized and **refreshed on any input change, including configuration changes** — Keeps Settings instantly effective; G4 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R43] GR-027. TCR Usage Health export reads daily device activity by denomination, device error events and the audit log. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R44] GR-028. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

Decision checklist:
- [R45] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R46] Data source: settled by GR-012, GR-013, GR-014, GR-016, GR-017, GR-019, GR-020.
- [R47] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` (5. Audit session creation and validation failures in `audit.audit_log` once the tenant is resolved. There is no).
- [R49] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R50] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R51] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R52] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- [R53] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Introduction)
- [R54] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog)
- [R55] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R56] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Settings - Cash Order Thresholds)
- [R57] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- [R58] `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` (Appendix A — Data lineage register > cash)
- [R59] `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` (4. Core tables:)
- [R60] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R61] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

Golden Repo questions, conflicts and decisions:
- [R62] [BLOCKING] Conflict: The catalog states the Device usage widget scope as non-coin-dispenser devices but the detail page scope as ATM devices only (referencing source OQ-003), and the domain model says TCD is undefined; the widget and page device scopes therefore differ and are unresolved.

Decisions needed before coding (not blocking):
- [R63] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R64] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R65] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R66] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R67] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R68] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R69] SQ-001. Confirm the intended behavior when the Device usage widget is activated (for example, whether a click, keyboard activation, or both navigates to /usage), since no behavioral acceptance is supplied for this feature.
- [R70] SQ-002. Confirm the observable acceptance criteria for opening `/usage` from the Device usage widget (for example, whether selection navigates in the same view and what the destination page must display on arrival). No behavioral acceptance is supplied.
- [R71] SQ-003. Confirm the intended device scope of the Device usage widget and the `/usage` page; narrative context and guidance catalog entries differ (widget vs. page device scope) and are not backed by behavioral acceptance.

Open questions resolved by a verified Golden Repo statement:
- [R72] RS-1. Confirm which data requests, if any, the /usage detail page depends on, since no endpoint mappings are supplied. — resolved by GR-001, GR-011, GR-021: GR-001: Device usage to /usage GR-011: Device usage — `/usage` — ATM Usage — Widget: non-coin-dispenser devices; page: ATM devices only (see source OQ-003) GR-021: Device usage — `/usage`
- [R73] RS-2. Confirm whether any role- or scope-based access restrictions apply to reaching /usage from the Device usage widget, since no behavioral acceptance is supplied. — resolved by GR-001, GR-011, GR-021: GR-001: Device usage to /usage GR-011: Device usage — `/usage` — ATM Usage — Widget: non-coin-dispenser devices; page: ATM devices only (see source OQ-003) GR-021: Device usage — `/usage`
