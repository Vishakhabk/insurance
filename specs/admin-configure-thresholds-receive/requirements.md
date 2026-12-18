## Functional Acceptance Criteria

Non-normative user-story context: the primary persona is an admin who wants to configure thresholds, receive alerts and obtain exports. This context does not establish verified behavior, permissions or scope.

**Open Questions**
- [R1] acceptance:ASTRA-5790:1: • System applies documented default thresholds until an admin saves tenant-specific values _(FR-001)_
- [R2] acceptance:ASTRA-5790:2: • System lets only admins change configuration and records the new configuration version _(FR-002)_
- [R3] acceptance:ASTRA-5790:3: • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed _(NFR-001)_
- [R4] acceptance:ASTRA-5790:4: • System exports reports and order data to CSV with scope and period metadata _(FR-003)_
- [R5] acceptance:ASTRA-5790:5: • System produces an audit report of configuration and operational changes _(FR-004)_
- [R6] acceptance:ASTRA-5790:6: • System hides configuration pages from users without the admin role _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R7] feature:430947 — "As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules" (State: New). Source epic context: 430937 "Scoped cash and device visibility" (ASTRA-5780).
- [R8] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R9] Blueprint contracts: no apiOperations and no entities admitted for this feature.
- [R10] Structural context and reference-only acceptance IDs: none.

- [R11] acceptance:ASTRA-5790:1 – acceptance:ASTRA-5790:6 → parent story:ASTRA-5790 (Story ID 430947), .
- [R12] Each behavioral obligation is stated once, in Functional Acceptance Criteria.

## Assumptions

- [R13] No assumptions are made about behavior beyond the owned source point.

## Notes

- [R14] Golden Repo guidance (for example, the Settings and alert-dispatch design) is reference material and is not used here to add requirements.
- [R15] Open Questions for this feature:
  - Which thresholds, alerts and exports are in scope?
  - What acceptance behavior defines done for this feature?

## Golden Repo Statements

- [R16] GR-004. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-005. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- [R18] GR-006. A breach is one device breaking one rule; it opens when the device first breaks the rule and closes once. _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R19] GR-007. **Reminders** run hourly in ci-service's scheduler, per tenant, and continue until the breach is resolved _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R20] GR-008. **Alert outbox.** `ops.alert_dispatch` is written in the same transaction as the state change and sent after commit by ci-service's sender, which a commit that wrote dispatch rows signals directly (from ci-ingest, an internal _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- [R21] GR-010. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R22] GR-011. The source states: these are the default values that drive the Overview widget calculations, and all values are configurable in Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- [R23] GR-012. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- [R24] GR-013. A configuration change enqueues projection refresh and rule evaluation for the tenant (§10.3). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- [R25] GR-014. **Explicit precedence.** Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule) allow one assignment per target; a second fails, and the Settings UI must explain why (no silent "first rule wins"). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R26] GR-015. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- [R27] GR-016. Alert checker runs on page load and every 4 hours. Rules with no recipients are skipped. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-08 Maintenance alerting (REQ-CI-TDH-006, REQ-CI-SET-002))_
- [R28] GR-019. An Admin can access the Admin section, including Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- [R29] GR-021. Astra flows must carry these forward, not resolve them. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- [R30] GR-022. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R31] GR-023. `REQ-CI-SET-001` — Configure — Configure - TCR Maintenance Downtime Threshold — `req-settings.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R32] GR-024. `REQ-CI-HEOD-007` — Historic EOD Inventory — Historic EOD Inventory - Download Audit Report — `req-historic-eod-inventory.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R33] GR-025. `REQ-CI-ROLE-001` — Roles & Access Control — Roles - Admin Access — `req-roles-and-access-control.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R34] GR-026. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R35] GR-027. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R36] GR-028. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R37] GR-029. #: I; Decision: **Breach alerting stays in CI** _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R38] GR-030. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R39] GR-031. **Configuration:** the tenant's configuration document (settings and rule parameters) with the defaults of `02-requirements/default-threshold-settings.md`, plus a non-default variant for the settings tests. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- [R40] GR-032. **Operational:** rule state, breaches, alerts and service records from the seed's jobs. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- [R41] GR-033. H1 needs reads only: writing a configuration version and activating it (rule creation's "one rule, two stores, one write", §10.2, and the Settings pages) is added to the interface and the local adapter with the first feature that writes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- [R42] GR-034. **Email and time.** Mailpit to capture outgoing email; a clock the tests control. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- [R43] GR-035. **Configuration stand-in.** The local adapter of CI's configuration interface (DEC-022): it reads `dev/config`, validates each document against `schemas/config/product.v1.json` and notifies subscribers when a document changes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_

Related to this feature, not this feature's own source:
- [R44] GR-001. The Settings API exposes GET /settings returning the tenant's active configuration with ranges and defaults, restricted to the admin role. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- [R45] GR-002. POST /settings/preview reports per key how many devices are currently flagged versus would be flagged under a candidate configuration, without activating it. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- [R46] GR-003. Activating settings checks admin role, writes through the Config Client with the acting user, audits before/after values, and enqueues re-evaluation. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- [R47] GR-009. Version 31 of the source states two limits: nothing in the Overview AI summary places an order (`REQ-CI-DASH-001`), and there is no order pipeline, so a recommended order is only exported (`REQ-CI-COM-008`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Non-goals and exclusions)_
- [R48] GR-017. Each alert is a Kinective-branded email that is recorded in the alert log and not sent. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-006 — TCR Device Health - Maintenance Alerting)_
- [R49] GR-018. EOD audit report — Historic EOD Inventory, "Download audit report" — Printable, Kinective-branded, titled `{Client} End of Day Totals Report` — Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals — `REQ-CI-HEOD-007` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_
- [R50] GR-020. The navigation hides all other analytics pages and the Admin section for a Service Provider. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_

Decision checklist:
- [R51] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R52] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Role mapping: settled by GR-004, GR-005, GR-019, GR-022, GR-025, GR-026, GR-027.
- [R55] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R56] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R57] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R58] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R59] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R60] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R61] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R62] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))
- [R63] `products/cash-intelligence/architecture/open-questions.md` (Introduction)
- [R64] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R65] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- [R66] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R67] `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

Golden Repo questions, conflicts and decisions:
- [R68] [BLOCKING] Question: Email sending from ci-service is pending a Crossroads ruling (Q35), so the alert delivery path is open.
- [R69] [BLOCKING] Question: Alert email sender and which time zone counts as client local time remain open (Q13, Q35b, Q42).
- [R70] [BLOCKING] Conflict: Requirements state maintenance alerts are logged and not sent, while architecture touchpoints describe a CI jobs service that sends alerts after commit and the story says the system raises alerts; whether sending is in scope is open (source OQ-030).
- [R71] [BLOCKING] Question: Open question source OQ-024: which thresholds (branch cash variance threshold, branch rebalance target days) are configurable in R1 and on which Configure section.
- [R72] [BLOCKING] Question: Open question source OQ-010: how alert emails are sent and how client local time is determined for reminder timing.
- [R73] [BLOCKING] Question: Open question source OQ-026: whether the alert requirement is the outcome (prompt first alert, reminders at configured time) rather than the page-load/4-hour mechanism.
- [R74] [BLOCKING] Question: Open question source OQ-001: whether export filenames use the signed-in institution's name rather than a fixed sample name; audit report title uses placeholder {Client}.
- [R75] [BLOCKING] Question: Open question source OQ-005: no non-functional requirements are stated, including audit logging and data retention.

Decisions needed before coding (not blocking):
- [R76] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R77] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R78] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R79] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R80] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R81] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R82] SQ-001. Which API operations, if any, are in scope for threshold configuration, alerts and exports, and what are their request, response and error behaviors?
- [R83] SQ-002. Which documented defaults and tenant-override semantics apply to each configurable threshold, and what ranges apply where no range is published?
- [R84] SQ-003. What rule-evaluation, breach and alert-generation behavior is required, given that the story states it only as narrative?
- [R85] SQ-004. Where are the "documented default thresholds" documented, and what are their values?
- [R86] SQ-005. What does the "new configuration version" record contain?
- [R87] SQ-006. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R88] SQ-007. OQ-018 — Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (chart/1–chart/8) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? — Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R89] SQ-008. OQ-019 — Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every @kinective package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? — Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; global/03-engineering-architecture/prism-availability.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R90] SQ-009. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R91] SQ-010. OQ-026 — REQ-CI-TDH-006 says the alert checker "runs on page load and every 4 hours", while reminders go "at the configured time of day". A page-load checker is a prototype mechanism; the architecture uses a background sweep. Is the requirement the outcome (first alert promptly, reminders at the configured time) rather than the mechanism, and how promptly is "immediately"? — REQ-CI-TDH-006; architecture §10.3 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R92] SQ-011. OQ-028 — Version 31 adds an AI summary to the Overview: it compares idle cash with the devices about to run out and recommends a cash rebalance that a person approves, and nothing in it places an order. What data and method produce the comparison and the recommendation? Where, by whom and how is the recommended rebalance approved, and what happens after approval? No requirement row describes the approval step. How does it relate to the Branch Cash Positioning rebalancing recommendation? Is it in R1 (OQ-022)? What may be stated to customers about AI-generated recommendations? Kinective Legal review applies. — REQ-CI-DASH-001 AC 5; REQ-CI-BCP-006 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
