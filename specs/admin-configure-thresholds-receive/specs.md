# Feature: As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature lets an admin configure Cash Intelligence thresholds and receive alerts and exports. The requirement-grade obligations are the six behavioral acceptance items listed under Functional Requirements.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005, NFR-001) and 35 verified Golden Repo statement(s) (GR-001 to GR-035).

## Scope

- Source epic (reference context): ASTRA-5780 "Scoped cash and device visibility".

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: admin (named in the user story; this does not by itself establish permissions).
- The permission behavior supported by acceptance is stated once in Functional Requirements under acceptance:ASTRA-5790:2 and acceptance:ASTRA-5790:6.
- No other actors, delegated actors, or role matrices are source-backed.

From the Golden Repo:
- GR-004. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-005. "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-019. An Admin can access the Admin section, including Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-001 — Roles - Admin Access)_
- GR-022. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_

## Feature Development Intent

User-story context (non-normative): As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules.

## UI Design & Interaction Contract

- • System exports reports and order data to CSV with scope and period metadata. _(FR-003; Source: acceptance:ASTRA-5790:4)_
- • System hides configuration pages from users without the admin role. _(FR-005; Source: acceptance:ASTRA-5790:6)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-001. The Settings API exposes GET /settings returning the tenant's active configuration with ranges and defaults, restricted to the admin role. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- GR-002. POST /settings/preview reports per key how many devices are currently flagged versus would be flagged under a candidate configuration, without activating it. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- GR-018. EOD audit report — Historic EOD Inventory, "Download audit report" — Printable, Kinective-branded, titled `{Client} End of Day Totals Report` — Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals — `REQ-CI-HEOD-007` _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — Export and Report Specifications)_

## Business Logic & Rules

No behavior beyond the acceptance obligations stated once under Functional Requirements (acceptance:ASTRA-5790:1, acceptance:ASTRA-5790:3). Unspecified rule details (threshold values, the rule set evaluated, alert delivery, breach lifecycle) are Open Questions.

From the Golden Repo:
- GR-006. A breach is one device breaking one rule; it opens when the device first breaks the rule and closes once. _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-007. **Reminders** run hourly in ci-service's scheduler, per tenant, and continue until the breach is resolved _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-008. **Alert outbox.** `ops.alert_dispatch` is written in the same transaction as the state change and sent after commit by ci-service's sender, which a commit that wrote dispatch rows signals directly (from ci-ingest, an internal _(Golden Repo requirement: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- GR-010. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-011. The source states: these are the default values that drive the Overview widget calculations, and all values are configurable in Configure. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-013. A configuration change enqueues projection refresh and rule evaluation for the tenant (§10.3). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-014. **Explicit precedence.** Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule) allow one assignment per target; a second fails, and the Settings UI must explain why (no silent "first rule wins"). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-015. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-016. Alert checker runs on page load and every 4 hours. Rules with no recipients are skipped. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-08 Maintenance alerting (REQ-CI-TDH-006, REQ-CI-SET-002))_
- GR-021. Astra flows must carry these forward, not resolve them. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_

Related to this feature, not this feature's own source:
- GR-003. Activating settings checks admin role, writes through the Config Client with the acting user, audits before/after values, and enqueues re-evaluation. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Settings (Admin only))_
- GR-017. Each alert is a Kinective-branded email that is recorded in the alert log and not sent. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` — REQ-CI-TDH-006 — TCR Device Health - Maintenance Alerting)_

## Data Model & Validation

From the Golden Repo:
- GR-012. Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-031. **Configuration:** the tenant's configuration document (settings and rule parameters) with the defaults of `02-requirements/default-threshold-settings.md`, plus a non-default variant for the settings tests. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_
- GR-032. **Operational:** rule state, breaches, alerts and service records from the seed's jobs. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` — 3. What each set fills)_

## Functional Requirements

- [FR1] FR-001. • System applies documented default thresholds until an admin saves tenant-specific values _(Source: acceptance:ASTRA-5790:1)_
  - GR-023. `REQ-CI-SET-001` — Configure — Configure - TCR Maintenance Downtime Threshold — `req-settings.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [FR2] FR-002. • System lets only admins change configuration and records the new configuration version _(Source: acceptance:ASTRA-5790:2)_
  - GR-026. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-027. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-030. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [FR3] FR-003. • System exports reports and order data to CSV with scope and period metadata _(Source: acceptance:ASTRA-5790:4)_
  - GR-028. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • System produces an audit report of configuration and operational changes _(Source: acceptance:ASTRA-5790:5)_
  - GR-024. `REQ-CI-HEOD-007` — Historic EOD Inventory — Historic EOD Inventory - Download Audit Report — `req-historic-eod-inventory.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [FR5] FR-005. • System hides configuration pages from users without the admin role _(Source: acceptance:ASTRA-5790:6)_
  - GR-025. `REQ-CI-ROLE-001` — Roles & Access Control — Roles - Admin Access — `req-roles-and-access-control.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

## Non-Functional Requirements

- NFR-001. • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed _(Source: acceptance:ASTRA-5790:3)_
  - GR-029. #: I; Decision: **Breach alerting stays in CI** _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_

## Applicable Engineering Guidance

- GR-033. H1 needs reads only: writing a configuration version and activating it (rule creation's "one rule, two stores, one write", §10.2, and the Settings pages) is added to the interface and the local adapter with the first feature that writes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-034. **Email and time.** Mailpit to capture outgoing email; a clock the tests control. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-035. **Configuration stand-in.** The local adapter of CI's configuration interface (DEC-022): it reads `dev/config`, validates each document against `schemas/config/product.v1.json` and notifies subscribers when a document changes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_

Related to this feature, not this feature's own source:
- GR-009. Version 31 of the source states two limits: nothing in the Overview AI summary places an order (`REQ-CI-DASH-001`), and there is no order pipeline, so a recommended order is only exported (`REQ-CI-COM-008`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Non-goals and exclusions)_
- GR-020. The navigation hides all other analytics pages and the Admin section for a Service Provider. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-003 — Roles - Service Provider Access)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-004, GR-005, GR-019, GR-022, GR-025, GR-026, GR-027.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))
- `products/cash-intelligence/architecture/open-questions.md` (Introduction)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System applies documented default thresholds until an admin saves tenant-specific values
**Verify:** • System applies documented default thresholds until an admin saves tenant-specific values.

### Scenario 2: [FR-002] • System lets only admins change configuration and records the new configuration version
**Verify:** • System lets only admins change configuration and records the new configuration version.

### Scenario 3: [FR-003] • System exports reports and order data to CSV with scope and period metadata
**Verify:** • System exports reports and order data to CSV with scope and period metadata.

### Scenario 4: [FR-004] • System produces an audit report of configuration and operational changes
**Verify:** • System produces an audit report of configuration and operational changes.

### Scenario 5: [FR-005] • System hides configuration pages from users without the admin role
**Verify:** • System hides configuration pages from users without the admin role.

### Scenario 6: [NFR-001] • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed
**Verify:** • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed.

```gherkin
Feature: As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules

  Scenario: FR-001 • System applies documented default thresholds until an admin saves tenant-specific values
    Then • System applies documented default thresholds until an admin saves tenant-specific values

  Scenario: FR-002 • System lets only admins change configuration and records the new configuration version
    Then • System lets only admins change configuration and records the new configuration version

  Scenario: FR-003 • System exports reports and order data to CSV with scope and period metadata
    Then • System exports reports and order data to CSV with scope and period metadata

  Scenario: FR-004 • System produces an audit report of configuration and operational changes
    Then • System produces an audit report of configuration and operational changes

  Scenario: FR-005 • System hides configuration pages from users without the admin role
    Then • System hides configuration pages from users without the admin role

  Scenario: NFR-001 • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed
    Then • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5790:1 | Scenario 1 | Verify that • System applies documented default thresholds until an admin saves tenant-specific values. |
| FR-002 | acceptance:ASTRA-5790:2 | Scenario 2 | Verify that • System lets only admins change configuration and records the new configuration version. |
| FR-003 | acceptance:ASTRA-5790:4 | Scenario 3 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-003. |
| FR-004 | acceptance:ASTRA-5790:5 | Scenario 4 | Verify that • System produces an audit report of configuration and operational changes. |
| FR-005 | acceptance:ASTRA-5790:6 | Scenario 5 | Verify that • System hides configuration pages from users without the admin role. |
| NFR-001 | acceptance:ASTRA-5790:3 | Scenario 6 | Verify that • System evaluates rules against the configured thresholds and raises a breach and alert when a threshold is crossed. |
| GR-001..GR-035 | 35 Golden Repo statements (18 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Email sending from ci-service is pending a Crossroads ruling (Q35), so the alert delivery path is open. _(Golden Repo: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` — 10.3 Rule state, breaches, alerts and service records)_
- OQ-002. [BLOCKING] Question: Alert email sender and which time zone counts as client local time remain open (Q13, Q35b, Q42). _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-003. [BLOCKING] Conflict: Requirements state maintenance alerts are logged and not sent, while architecture touchpoints describe a CI jobs service that sends alerts after commit and the story says the system raises alerts; whether sending is in scope is open (source OQ-030). _(Golden Repo: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source; `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-08 Maintenance alerting (REQ-CI-TDH-006, REQ-CI-SET-002); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: Open question source OQ-024: which thresholds (branch cash variance threshold, branch rebalance target days) are configurable in R1 and on which Configure section. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: Open question source OQ-010: how alert emails are sent and how client local time is determined for reminder timing. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-006. [BLOCKING] Question: Open question source OQ-026: whether the alert requirement is the outcome (prompt first alert, reminders at configured time) rather than the page-load/4-hour mechanism. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-007. [BLOCKING] Question: Open question source OQ-001: whether export filenames use the signed-in institution's name rather than a fixed sample name; audit report title uses placeholder {Client}. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-008. [BLOCKING] Question: Open question source OQ-005: no non-functional requirements are stated, including audit logging and data retention. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which ci-service API operations (METHOD /path) implement threshold configuration, rule evaluation outputs, cash order actions, and exports for this story?
- SQ-002. What are the testable acceptance criteria for configuring thresholds with documented defaults and tenant overrides?
- SQ-003. What are the testable acceptance criteria for rule evaluation producing breaches and alerts, including whether alerts are logged only or also sent?
- SQ-004. Which exports and audit report are in scope for this story and what are their acceptance criteria?
- SQ-005. What published ranges apply to settings and rule parameters not covered by the Settings stories?
- SQ-006. How are alerts delivered (in-app log, email, both), who receives them, and how is "client local time" determined for reminder timing? (Guidance OQ-010, OQ-030.)
- SQ-007. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-008. OQ-018 — Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (chart/1–chart/8) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? — Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-009. OQ-019 — Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every @kinective package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? — Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; global/03-engineering-architecture/prism-availability.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-010. OQ-025 — Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) — REQ-CI-OSA-002, -005; REQ-CI-TUH-002; default-threshold-settings.md _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-011. OQ-026 — REQ-CI-TDH-006 says the alert checker "runs on page load and every 4 hours", while reminders go "at the configured time of day". A page-load checker is a prototype mechanism; the architecture uses a background sweep. Is the requirement the outcome (first alert promptly, reminders at the configured time) rather than the mechanism, and how promptly is "immediately"? — REQ-CI-TDH-006; architecture §10.3 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- SQ-012. OQ-028 — Version 31 adds an AI summary to the Overview: it compares idle cash with the devices about to run out and recommends a cash rebalance that a person approves, and nothing in it places an order. What data and method produce the comparison and the recommendation? Where, by whom and how is the recommended rebalance approved, and what happens after approval? No requirement row describes the approval step. How does it relate to the Branch Cash Positioning rebalancing recommendation? Is it in R1 (OQ-022)? What may be stated to customers about AI-generated recommendations? Kinective Legal review applies. — REQ-CI-DASH-001 AC 5; REQ-CI-BCP-006 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. What roles may access configuration pages (role-based access)? — resolved by GR-004, GR-005, GR-019, GR-022, GR-025, GR-026, GR-027: GR-004: A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). GR-005: "Admin" section — contains Configure (called Settings until source version 31); Admin only (`REQ-CI-ROLE-001/002`). GR-019: An Admin can access the Admin section, including Configure.

## Source References

- feature:430947 — feature: As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules
- story:ASTRA-5790 — story: As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules
- acceptance:ASTRA-5790:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5790:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5790:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5790:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5790:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5790:6 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 3.
- Guidance check: 41 verdict(s) logged, 1 ignored (invalid entry); changed: 1 statement(s) moved to related; 2 settled decision(s) reopened.
