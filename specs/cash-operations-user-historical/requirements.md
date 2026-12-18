## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:AWSQA18122-8:1: • Selecting the Historical EOD inventory widget on the Dashboard opens the Historical EOD inventory detail page at /historical. _(FR-001)_
- [R2] acceptance:AWSQA18122-8:9: • Opening /historical directly shows the same page that the widget opens. _(FR-009)_
- [R3] acceptance:AWSQA18122-8:3: • No accessibility or conformance claim is made for the widget or page unless Kinective Legal has reviewed it. _(FR-003)_
- [R4] acceptance:AWSQA18122-8:5: • If a needed token or component does not exist in the design system, the work stops for a design-system decision rather than inventing one. _(FR-005)_

## UI Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-8:2: • The widget can be activated with the keyboard as well as a pointer, shows a visible focus indicator, and exposes an accessible name that identifies the Historical EOD inventory page it opens, in line with the WCAG 2.2 Level AA authoring target. _(FR-002)_
- [R6] acceptance:AWSQA18122-8:4: • The widget's colours and spacing come only from semantic design tokens, with the primary colour role named primary, and no primitive token, literal colour or invented token is used. _(FR-004)_

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

- [R7] acceptance:AWSQA18122-8:6: • The widget and the destination page contain no secrets, credentials, uncontrolled production data or personal data of end customers or members. _(FR-006)_
- [R8] acceptance:AWSQA18122-8:7: • The navigation test signs in as a named seeded user using a mock sign-in token and does not use an invented user. _(FR-007)_
- [R9] acceptance:AWSQA18122-8:8: • The navigation test creates its own data, uses a fixed controlled time rather than the real clock, and uses expected values worked out by hand. _(FR-008)_
- [R10] Context (cited by ID only): acceptance:AWSQA18122-8:12, acceptance:AWSQA18122-8:13, acceptance:AWSQA18122-8:14.

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R11] feature:11627 — Feature title: "As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends". State: New. The description is empty.
- [R12] Parent epic context (non-normative): 11620, "Cash Intelligence Dashboard and Widget Navigation" (AWSQA18122-1).

- [R13] Non-normative story context: the story records an out-of-scope note that the content, chart and filters of the Historical EOD inventory detail page itself are excluded.

| Source point | Disposition | Section |
|---|---|---|
| acceptance:AWSQA18122-8:1 | Behavioral | Functional |
| acceptance:AWSQA18122-8:2 | Behavioral | UI |
| acceptance:AWSQA18122-8:3 | Behavioral | Functional |
| acceptance:AWSQA18122-8:4 | Behavioral | UI |
| acceptance:AWSQA18122-8:5 | Behavioral | Functional |
| acceptance:AWSQA18122-8:6 | Behavioral | Business Logic and Data |
| acceptance:AWSQA18122-8:7 | Behavioral | Business Logic and Data |
| acceptance:AWSQA18122-8:8 | Behavioral | Business Logic and Data |
| acceptance:AWSQA18122-8:9 | Behavioral | Functional |
| acceptance:AWSQA18122-8:10 – :14 | Structural context | Cited by ID only in the sections above |
| acceptance:AWSQA18122-8:15 | Structural context (out of scope) | Notes |

Parent story: story:AWSQA18122-8 (Story ID 11627).

## Assumptions

- [R14] These are configuration values, not backlog source evidence.

## Notes

- [R15] acceptance:AWSQA18122-8:15 (structural context, out of scope): OUT OF SCOPE: The content, chart and filters of the Historical EOD inventory detail page itself.
- [R16] Source References (structural context recorded once): acceptance:AWSQA18122-8:10 (widget styling binds to the semantic token layer, never to primitive tokens or literal values, and uses the colour role named primary); acceptance:AWSQA18122-8:11 (WCAG 2.2 Level AA is an authoring target, not a conformance claim; any accessibility or conformance statement is reviewed by Kinective Legal before it is relied on); acceptance:AWSQA18122-8:12 (widget and page content use no secrets, credentials, uncontrolled production data or personal data of end customers or members); acceptance:AWSQA18122-8:13 (automated end-to-end and browser checks sign in as a named seeded user through mock tokens and never invent a user); acceptance:AWSQA18122-8:14 (verification data for the navigation is created within the test, with expected values worked out by hand and time fixed rather than read from the real clock).
- [R17] Source context acceptance:AWSQA18122-8:11: The page and widget are built to WCAG 2.2 Level AA as an authoring target, not a conformance claim; any accessibility or conformance statement is reviewed by Kinective Legal before it is relied on.

## Golden Repo Statements

- [R18] GR-001. `REQ-CI-DASH-004` — Dashboard — Dashboard - Historical EOD Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R19] GR-002. `REQ-CI-HEOD-002` — Historic EOD Inventory — Historic EOD Inventory - Drill-Down Navigation — `req-historic-eod-inventory.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R20] GR-004. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R21] GR-008. The guidance API specification defines GET /dashboard/widgets/{widget} for one dashboard widget, with a path enum that includes historical-eod. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R22] GR-009. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R23] GR-010. `Thresholds come from the active configuration version (§10.1).` _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R24] GR-014. Historical EOD inventory to /historical _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R25] GR-015. Historical EOD inventory — `/historical` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R26] GR-016. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R27] GR-017. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- [R28] GR-019. Name the user in the test; never invent one. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- [R29] GR-020. - Repeatable: loading a seed twice gives the same data; a reset returns to the seeded state. Every set has a fixed reference date stored with it; history is generated relative to that date, never to today, and the test clock starts there. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 1. Rules)_
- [R30] GR-021. **Synthetic data only.** No production, bank or personal data in fixtures, seeds, scenarios, logs or screenshots. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_
- [R31] GR-022. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R32] GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R33] GR-027. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R34] GR-031. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- [R35] GR-032. `global/03-engineering-architecture/prism-design-rules.md` — global — source-backed, verbatim ai-resources/design.md — Composing or reviewing any screen; the token vocabulary and the component status list _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Where Prism lives in this repository)_
- [R36] GR-033. **Bind to the semantic layer, never to a primitive.** `bg/primary/default`, not `color/blue/600`. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- [R37] GR-034. **Never invent a token or a component.** If what you need is not in `design.md`, stop and ask. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- [R38] GR-035. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Related to this feature, not this feature's own source:
- [R39] GR-003. Historic EOD Inventory — `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\ — audit-report` — admin, user — HEOD-001…008 _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R40] GR-005. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R41] GR-006. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R42] GR-007. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R43] GR-011. The DashboardWidget response schema requires widget and configVersion and carries headline totals, top rows and asOf. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R44] GR-012. The Historic EOD Inventory API tag defines /eod/denominations and /eod/export operations used by the detail page; the detail page content is out of scope for this story. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — each line names what it is for: a region or branch (location) or a device)_
- [R45] GR-013. **TCR EOD** for business date *d* = the **latest** `cfm_start_inventory` row whose branch-local time is at or after _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.2 Snapshots — EOD and SOD (BAP-17, BAP-29..36, BAP-83))_
- [R46] GR-018. The widget displays a line chart of end-of-day cash totals per region over the last 10 days. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-004 — Dashboard - Historical EOD Widget)_
- [R47] GR-024. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R48] GR-025. Filter a device drill by the device's own `location_id` (a coin sits in its TCR's branch); join aggregates on `device_id`. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R49] GR-026. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, computed or roll-up-derived columns (`v_device_rollup.rollup_*` is a `COALESCE` and cannot use an index). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R50] GR-028. cash_inventory_snapshot { int device_id PK date business_date PK varchar snapshot_kind PK } _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md` — 3.1 Schema map)_
- [R51] GR-029. device_daily_activity.sod/eod_amount — D — `inventory_snapshot` totals _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- [R52] GR-030. location_daily_activity.*, location_daily_denom.* — D — Σ device facts per location as of each `business_date`; coin as its own family with `linked` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

Decision checklist:
- [R53] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Display formatting: **Decision needed** (GR-031 state part of it; decimals or rounding is not stated).
- [R56] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)); `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory).
- [R57] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R58] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R59] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R60] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R61] `cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md` (Context Handling Baseline)
- [R62] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R63] `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` (Prism design.md > Priority order)
- [R64] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R65] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R66] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R67] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R68] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Current Device Inventory)

Golden Repo questions, conflicts and decisions:
- [R69] [BLOCKING] Question: Golden Repo source OQ-021: is WCAG 2.2 AA the Cash Intelligence requirement, who tests the assembled product, and what may be stated to customers (Kinective Legal review applies).

Decisions needed before coding (not blocking):
- [R70] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R71] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R72] Decision needed: Display formatting (GR-031 state part of it; decimals or rounding is not stated).
- [R73] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R74] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R75] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R76] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R77] SQ-001. Confirm whether both pointer and keyboard activation of the widget are in scope as acceptance criteria. The story's interaction flow mentions both, but it is narrative context and not a behavioral obligation.
- [R78] SQ-002. Context (cited by ID only): acceptance:AWSQA18122-8:10, acceptance:AWSQA18122-8:11.
- [R79] SQ-003. Confirm whether WCAG 2.2 Level AA as an authoring target, review of any accessibility or conformance statement by Kinective Legal, the exclusion of secrets and personal data, and the test-data and fixed-time practices should become acceptance criteria. The story mentions these only in technical considerations, which are not owned behavioral evidence.
- [R80] SQ-004. The feature title states that the Historical EOD inventory widget should open the Historical EOD inventory detail page at /historical. Confirm the intended acceptance criteria.
- [R81] SQ-005. Confirm whether any API call is required for the navigation to /historical or whether the navigation is purely client-side routing.
- [R82] SQ-006. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R83] SQ-007. OQ-005 — No non-functional requirements (performance, availability, security beyond RBAC, audit logging, accessibility, browser support, data retention) are stated. — Whole source _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R84] SQ-008. OQ-019 — Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every @kinective package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? — Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; global/03-engineering-architecture/prism-availability.md _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
