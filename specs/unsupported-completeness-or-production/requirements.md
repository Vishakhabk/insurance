## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:ASTRA-5776:1: • A completeness or production-readiness claim is accepted only when it references supporting evidence and an agreed disposition; a claim without both is rejected. _(FR-001)_
- [R2] acceptance:ASTRA-5776:2: • Every identity, tenancy, ingestion, reconciliation, configuration, forecasting, job, audit, storage, deployment and operations dependency is recorded as existing, requiring integration, requiring new work, or unverified. _(FR-002)_
- [R3] acceptance:ASTRA-5776:3: • Any dependency left unverified is shown as an open item in the readiness view and prevents a production-ready statement for the affected area. _(FR-003)_
- [R4] acceptance:ASTRA-5776:7: • TCR usage health views, with scope and date selection, uptime and utilization classifications, quadrant details, imbalances, errors and exports, are listed as readiness evidence still required before a production-ready statement. _(FR-007)_

## UI Acceptance Criteria

The readiness view is named only in acceptance:ASTRA-5776:3 (stated once under Functional Acceptance Criteria). No other UI behavior is source-backed. See Notes for open questions.

## API and Integration Acceptance Criteria

The feature title refers to unverified Cash Intelligence dependencies and integrations. No owned source evidence states the required behavior of any dependency or integration.

The source names these integrations as affected: identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email. It specifies no integration behavior for them.

- [R5] acceptance:ASTRA-5776:4: • Source-supported integrations (identity, tenant selection, platform configuration, ingestion, Cash Optimizer/EJ, iQ data, storage and email) are each listed with a verification status. _(FR-004)_

No API operations were extracted for this feature; request, response, error and authentication behavior is not source-backed. See Notes for open questions.

**Open Questions**

## Business Logic and Data Acceptance Criteria

- [R6] acceptance:ASTRA-5776:5: • The data areas covered by the risk assessment include staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit, and any applicable area not assessed is flagged as a coverage gap. _(FR-005)_
- [R7] acceptance:ASTRA-5776:6: • Role-scoped access, including Admin, User and Service Provider restrictions by institution, tenant, location and serviced device model, is assessed across pages, APIs, exports, jobs, configuration and writes, and access that cannot be shown to deny by default is flagged as a readiness gap. _(FR-006)_

No data entities were extracted for this feature.

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R8] feature:430589 — "Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations" (State: New). Its source epic is ASTRA-5757 "Cash Operations, Forecasting, Configuration and Role-Scoped Access" (epic id 430570). Selected work item IDs: 430566, 430567, 430570, 430589.

- [R9] Affected dependencies named in the source: identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations.
- [R10] Affected capabilities named in the source: cash operations, forecasting, configuration, role-scoped access, TCR usage health and exports.
- [R11] Golden Repo references named by the source (reference only, not requirement text): req-atm-usage.md, req-branch-cash-positioning.md, req-overstock-analysis.md, req-roles-and-access-control.md, req-settings.md.

| Source point | Parent | Requirement section |
|---|---|---|
| acceptance:ASTRA-5776:1 | story:ASTRA-5776 | Functional Acceptance Criteria |
| acceptance:ASTRA-5776:2 | story:ASTRA-5776 | Functional Acceptance Criteria |
| acceptance:ASTRA-5776:3 | story:ASTRA-5776 | Functional Acceptance Criteria |
| acceptance:ASTRA-5776:4 | story:ASTRA-5776 | API and Integration Acceptance Criteria |
| acceptance:ASTRA-5776:5 | story:ASTRA-5776 | Business Logic and Data Acceptance Criteria |
| acceptance:ASTRA-5776:6 | story:ASTRA-5776 | Business Logic and Data Acceptance Criteria |
| acceptance:ASTRA-5776:7 | story:ASTRA-5776 | Functional Acceptance Criteria |

## Assumptions

- [R12] No other assumptions are asserted. Golden Repo guidance was supplied as reference context only; no requirement is derived from it here.
- [R13] No source-backed assumptions beyond the above.
- [R14] These are admitted configuration, not backlog source evidence.
- [R15] Blueprint lists no admitted API operations or entities for this feature.

## Notes

**Open Questions**

## Golden Repo Statements

- [R16] GR-001. > **Open questions of the approved architecture (DEC-006, DEC-013).** Generated output carries these forward and never > answers them. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — Cash Intelligence architecture — 16. Open questions)_
- [R17] GR-002. DEP-003 — Host system providing roles, assigned branches/sites and serviced device models — Unidentified (source OQ-002) _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- [R18] GR-003. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- [R19] GR-004. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- [R20] GR-005. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- [R21] GR-006. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; source OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (`docs/architecture-context-pack.md`) _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- [R22] GR-007. source OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — `products/cash-intelligence/integrations/freshness-options.md`, `products/cash-intelligence/data/physical-design-volumes-and-retention.md`, `products/cash-intelligence/architecture/deployment-and-scaling.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- [R23] GR-008. source OQ-010 — Alerts go through an outbox and are sent by CI's `jobs` service after commit; reminders until resolved — Email sender and Crossroads ruling (Q13, Q35b); which time zone is "client local time" (Q42) — `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- [R24] GR-009. KBOP's tokens carry none of these today, and Crossroads' shell and identity increment is planned for 2026-12-16 to 2027-02-28. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R25] GR-010. Version 31 of the source states two limits: nothing in the Overview AI summary places an order (`REQ-CI-DASH-001`), and there is no order pipeline, so a recommended order is only exported (`REQ-CI-COM-008`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Non-goals and exclusions)_
- [R26] GR-011. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R27] GR-013. This is the production guarantee that no figure on a page is made up: every daily total is tied back to source rows by an independent calculation where one exists, and by a stated cross-check where it cannot. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- [R28] GR-014. A break alarms, and the day is marked `is_complete = 0` until explained. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.3 Reconciliation controls (decision G))_
- [R29] GR-015. When the day's rows are staged again it is recomputed and reconciled. - **Recompute only complete days.** A touched `(device, business_date)` is recomputed only if all of that day's source rows are still in staging; otherwise the change is logged, the day counted in `days_skipped_partial` and a backfill requested (above). - **Rollups on every feed path.** iQ (TCR), Cash Optimizer and EJ runs each end with the location-rollup step for the (branch or site, business_date) pairs they touched (§7.3a). _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.2 Staging)_
- [R30] GR-016. > Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Requirements — Roles & Access Control)_
- [R31] GR-017. Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its denomination beyond tolerance) go to `ingest.quarantine`. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R32] GR-018. A — **Standalone data, platform services from Crossroads** — CI has its own ingestion, read model and breach alerting; hosting, identity, product configuration and tenancy follow Crossroads (§2a) — CI reads the source systems itself and shares no tables with other products. No cash data and no breach state goes onto Crossroads topics or Orkes _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R33] GR-019. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R34] GR-020. E — **Forecasting is pluggable; CI stores all forecasts with history** — Model registry + run vintages; R1 loads CO forecasts for ATMs and computes a baseline for TCRs (§9) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R35] GR-021. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [R36] GR-022. > **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R37] GR-025. ci-service exposes TCR Usage Health endpoints for quadrant counts, quadrant device detail, and per-device error details, which correspond to the usage health views listed as readiness evidence. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_
- [R38] GR-026. What depends on the shell or on Crossroads is kept to four seams (below), each tied to an open question, so their answers change the base URL and the session hand-off, not the endpoints. _(Golden Repo proposed, confirm: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R39] GR-027. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R40] GR-029. Device, transaction, order and error data TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source iQ feed agreement (Q3); ATM transaction counts (Q4) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- [R41] GR-030. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R42] GR-031. ci-ingest: staging, recompute, EOD capture — Stage Link journal rows, recompute device-day facts, error events, reconciliation controls and rollups, nightly EOD capture, close stale downtime episodes — `services/ci-ingest/.../staging/` — Partial: reached only through `ci-ingest job...` (`dev/ci.sh ingest`); no iQ feed readers, no CO batch-to-staging, no EOD schedule, no reconciliation sweep (TM-16, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R43] GR-032. Configuration interface — `ConfigSource` with its local file adapter (`FileConfigSource`), validating each document against the config schema and keeping the last good version — `services/common/.../config/` — Partial: the Crossroads services SDK adapter is not built (TM-06, Q62) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R44] GR-033. Maintenance unit — Audit chain verification, audit archive and its verification, offboarding steps 1, 3, 6–7, re-onboarding from the archived head, month partitions; run as `ci-service maint <step>` — `services/ci-service/.../maint/` — Partial: no CronJob; the archive is a database stand-in, not the tenant's S3 bucket (TM-10) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R45] GR-035. **Cash Optimizer:** a CO database with the allowlisted tables, a CO simulator (daily imports, approvals that change; rows, EJ loads) and the real CO connector reading it. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H2 — source stand-ins)_
- [R46] GR-036. **Identity stand-in.** The template server library's development token mode to run the app, and a mock token; issuer with its own JWKS for the security tests: valid tokens per role (admin, user, service provider) and _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_

Related to this feature, not this feature's own source:
- [R47] GR-012. **Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. These remain open (see `02-requirements/assumptions-dependencies-open-questions.md`). _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- [R48] GR-023. The ci-service API answers 404 for a device or location outside the caller's scope, matching the deny-by-default assessment of role-scoped access. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R49] GR-024. The route from the KBOP shell to ci-service is an open question, an unverified integration dependency. _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — bound from the token, not an operation parameter (§16 Q64))_
- [R50] GR-028. The access-token audience is an open question, an unverified identity dependency. _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R51] GR-034. Dashboard (`DASH`) — the tables of the areas below — as below — `small` seed _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_

Decision checklist:
- [R52] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R53] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R54] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R55] Role mapping: settled by GR-002, GR-016, GR-030.
- [R56] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R57] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R58] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R59] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R60] `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- [R61] `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage)
- [R62] `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)
- [R63] `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis)
- [R64] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- [R65] `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning)
- [R66] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (Requirements — Configure)

Golden Repo questions, conflicts and decisions:
- [R67] [BLOCKING] Question: Legal and Security have not yet accepted that the api account can write tables directly, protected by the write layer, grants, history triggers and anchored audit head (Q65).
- [R68] [BLOCKING] Question: No non-functional requirements are stated in the source, which bears on what evidence a production-readiness claim can reference.
- [R69] [BLOCKING] Question: Technology stack, hosting, data sources and ingestion are not stated, so the verification status of these dependencies cannot be derived from the requirements alone.
- [R70] [BLOCKING] Question: Whether Cash Intelligence or the host owns user administration is open, affecting identity and access dependency status.
- [R71] [BLOCKING] Question: The host system that provides a Service Provider's serviced device models is not identified (source OQ-002); this is an unverified Cash Intelligence dependency.
- [R72] [BLOCKING] Question: The sources of device, transaction, order and error data are not stated in the source (source OQ-006); the dependency is assumed, not verified.
- [R73] Question: The map provider and the source of branch geocoordinates are not stated, so the geographic map dependency is unverified.
- [R74] [BLOCKING] Question: Design guidance leaves open the serviced device models (Q2), the Contract 16 claim timeline (Q1), the iQ feed agreement (Q3), ATM transaction counts (Q4), the email sender (Q13, Q35b), the alert time zone (Q42) and the geocoding service; these integrations remain unconfirmed.
- [R75] Question: Open question named in GR-001: > **Open questions of the approved architecture (DEC-006, DEC-013).** Generated output carries these forward and never > answers them.
- [R76] Question: Open question named in GR-024: The route from the KBOP shell to ci-service is an open question, an unverified integration dependency.
- [R77] Question: Open question named in GR-026: What depends on the shell or on Crossroads is kept to four seams (below), each tied to an open question, so their answers change the base URL and the session hand-off, not the endpoints.
- [R78] Question: Open question named in GR-028: The access-token audience is an open question, an unverified identity dependency.

Decisions needed before coding (not blocking):
- [R79] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R80] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R81] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R82] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R83] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R84] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R85] SQ-001. What completeness or production-readiness claims are considered unsupported, and which behavioral acceptance criteria are expected to verify or refute them?
- [R86] SQ-002. What testable acceptance criteria define "supporting evidence" and "agreed dispositions" for declaring the BRD complete or Cash Intelligence production-ready? The source gives only a mitigation direction.
- [R87] SQ-003. For each named integration, which disposition applies (existing, requiring integration or new work, or unverified), and who decides it?
- [R88] SQ-004. How is coverage of each data area to be confirmed before release decisions rely on it?
- [R89] SQ-005. What evidence is needed to confirm access-control behavior, deployment and operations readiness for each affected dependency?
- [R90] SQ-006. What are the criteria for assigning each dependency status (existing, requiring integration, requiring new work, unverified) and for assigning an integration verification status? The status values for integrations in acceptance:ASTRA-5776:4 are not enumerated.
- [R91] SQ-007. Which specific API operations, if any, serve readiness recording or reporting?
- [R92] SQ-008. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R93] SQ-009. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R94] SQ-010. OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — products/cash-intelligence/architecture/platform-and-services.md, products/cash-intelligence/architecture/crossroads-platform-fit.md, products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- [R95] SQ-011. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
