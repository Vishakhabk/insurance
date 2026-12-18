# Feature: Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is a spike (story ASTRA-5775) that assesses the dependencies and integrations Cash Intelligence relies on before delivery of cash operations, forecasting, configuration and role-scoped access work. Non-normative story context: each dependency area is to be classified as existing, requiring integration or new work, or unverified, and each source-supported integration is to be identified with its source.

This specification carries 9 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-009) and 64 verified Golden Repo statement(s) (GR-001 to GR-064).

## Scope

Non-normative story context (not behavioral acceptance):
- Dependency areas named in the story: identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations.
- Integrations named in the story: identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ data, iQ data, storage, email and any other integrations the sources describe.
- Data areas named in the story: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit.
- Role and scope enforcement dependencies for Admin, User and Service Provider roles across institution, tenant, location and serviced device model, including fail-closed access behaviour.
- Story-stated out of scope: implementing any integration or dependency, and producing the production readiness decision itself.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

No actor-to-permission mapping is established by backlog acceptance evidence.

From the Golden Repo:
- GR-001. DEP-003 — Host system providing roles, assigned branches/sites and serviced device models — Unidentified (source OQ-002) _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-016. A User or Service Provider token can never reach a Config Client write (requirement: Users cannot access Settings). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-063. > Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — Requirements — Roles & Access Control)_

Related to this feature, not this feature's own source:
- GR-009. source OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — `products/cash-intelligence/architecture/identity-and-access.md` _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_

## Feature Development Intent

Non-normative context from the feature title only: assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence. No acceptance-backed intent beyond the title is provided.

## UI Design & Interaction Contract

- • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it. _(FR-003; Source: acceptance:ASTRA-5775:3)_
- • Data areas not applicable to the delivery are listed with the reason they are excluded. _(FR-006; Source: acceptance:ASTRA-5775:6)_
- • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined. _(FR-007; Source: acceptance:ASTRA-5775:7)_
- • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution. _(FR-009; Source: acceptance:ASTRA-5775:9)_

## API Contract

Not specified in the source.

## Business Logic & Rules

The business rules for this feature are the behavioral obligations stated once under Functional Requirements (acceptance:ASTRA-5775:1 through acceptance:ASTRA-5775:9). No additional source-backed rules.

From the Golden Repo:
- GR-013. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-014. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-015. **service provider → none**. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Data Model & Validation

No entities are admitted by the blueprint. The data areas the findings must cover are stated once in acceptance:ASTRA-5775:5 and acceptance:ASTRA-5775:6 under Functional Requirements.

From the Golden Repo:
- GR-024. Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its denomination beyond tolerance) go to `ingest.quarantine`. _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_

## Functional Requirements

- [FR1] FR-001. • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified _(Source: acceptance:ASTRA-5775:1)_
  - GR-031. The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-036. A — **Standalone data, platform services from Crossroads** — CI has its own ingestion, read model and breach alerting; hosting, identity, product configuration and tenancy follow Crossroads (§2a) — CI reads the source systems itself and shares no tables with other products. No cash data and no breach state goes onto Crossroads topics or Orkes _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
  - GR-037. B — **MySQL 8**, decided; hosting open (AWS or Oracle Cloud) — Portable MySQL 8.0/8.4 features only; implementation patterns (versioning, filtered uniqueness, analytics) in §15 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
  - GR-039. H — **One database and one object-storage bucket per tenant** (Crossroads D-22) — No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
- [FR2] FR-002. • A dependency with no supporting evidence is recorded as unverified and is not reported as existing _(Source: acceptance:ASTRA-5775:2)_
- [FR3] FR-003. • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it _(Source: acceptance:ASTRA-5775:3)_
  - GR-030. Session and reference — `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` — all — ROLE-001…003 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-035. Source-system behaviour (Link/S4, S4DataSync, iQ, Cash Optimizer, KBOP) was verified in code, and the schema was built and tested on MySQL 8; those records are in `SRC-CI-RES-001`, cited as `research/nn`. _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Provenance)_
  - GR-038. D — **CI owns the configuration shape; the Crossroads Platform Config Service stores it** — Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Decisions)_
  - GR-041. One request goes beyond that constraint and needs the Link/S4 and iQ teams' agreement: syncing the reference tables iQ lacks (§4). _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [FR4] FR-004. • An integration that no source supports is not added to the findings _(Source: acceptance:ASTRA-5775:4)_
- [FR5] FR-005. • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit _(Source: acceptance:ASTRA-5775:5)_
  - GR-040. CI itself writes only: service records, breach and alert state, user-entered vault balances, rule assignments and recipients, CI roles and access scope (until host claims carry them, §11), and its own forecasts. _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 1. What CI is, in data terms)_
- [FR6] FR-006. • Data areas not applicable to the delivery are listed with the reason they are excluded _(Source: acceptance:ASTRA-5775:6)_
- [FR7] FR-007. • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined _(Source: acceptance:ASTRA-5775:7)_
  - GR-032. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-033. Roles — Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-034. Exports — `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (source OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-042. `REQ-CI-ROLE-003` — Roles & Access Control — Roles - Service Provider Access — `req-roles-and-access-control.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [FR8] FR-008. • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited _(Source: acceptance:ASTRA-5775:8)_
- [FR9] FR-009. • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution _(Source: acceptance:ASTRA-5775:9)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-002. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-003. DEP-006 — KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-004. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-005. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-006. DEP-009 — Prism design system: a release that supports React 19 and has the rail-panel Sidebar, with a matching `crcommons-mfe-web` (DEC-023, Q60); component wave 1 (source OQ-019) — Open; accountable role and needed-by date TBC. Code repository TM-07 waits on it _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-007. DEP-001 — Cash Intelligence prototype (`cash-analytics`) as a possible future source — Excluded from this draft by instruction _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies)_
- GR-010. Version 31 of the source states two limits: nothing in the Overview AI summary places an order (`REQ-CI-DASH-001`), and there is no order pipeline, so a recommended order is only exported (`REQ-CI-COM-008`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Non-goals and exclusions)_
- GR-011. CI is an ABS (Agentic Banking Solution) built on the **Crossroads Foundation** platform (§2a). _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Cash Intelligence architecture — overview and decisions)_
- GR-012. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-017. CI is built on **Crossroads Foundation**, Kinective's shared platform for ABSs _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-018. Tenancy and storage — One MySQL database and one S3 bucket per tenant, one credential per tenant per service; provisioning and the Flyway fleet runner are platform-owned (§14.1) _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-019. Host and identity — A React child micro-frontend of the KBOP shell on Prism React (Crossroads D-23), built from the Crossroads ABS micro-frontend template (SRC-XR-MFE-001): a web component the shell mounts, whose bundle, `config.json` and `nav.json` ci-service's `api` unit serves under `/mfe/ci/` through the template's server library (`crcommons-mfe-server`, §2b); Auth0 tokens issued through KBOP and sent with every `/api/v1` call (§11). _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-020. Product configuration — The Platform Config Service holds every tenant's settings and rule parameters against CI's schema (§10) _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-021. **ci-ingest** — EKS, continuous — Reads iQ and receives CO/EJ extracts; stages, normalizes, writes current state and history into each tenant's database; reconciles; runs the rule evaluator on every change — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-022. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-023. LINK -- "S4DataSync" --> IQ _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-025. Settings — Platform Config Service (settings, rule parameters: preview, activate, audited by the platform); `cfg.*` assignments, recipients and schedules through ci-service's admin writes, audited with before/after JSON — — _(Golden Repo requirement: `products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-027. An allowlisted field missing or retyped stops the feed for that source instance only. _(Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.4 Source changes and format migrations)_
- GR-028. **Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- GR-029. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-043. Host system — Provides a Service Provider's serviced device models. — `REQ-CI-ROLE-004` — System not identified (source OQ-002) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-044. Sign-in identity — The current user is looked up by their signed-in email (case-insensitive). — `REQ-CI-PROF-001` — Authentication mechanism not stated _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-045. Email alerting — Version 31: each maintenance alert is a Kinective-branded email for the rule's recipients (who need not be existing users), recorded in the alert log on first breach and on a cadence, and **not sent**; checker runs on page load and every 4 hours. Whether sending is ever in scope: source OQ-030. — `REQ-CI-TDH-006`, `REQ-CI-SET-002` — Delivery mechanism not stated (source OQ-010) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-046. Geographic map — A geographic heat map with circle markers per branch and auto-fit bounds. — `REQ-CI-AUSE-003` — Map provider and branch geocoordinates source not stated _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-047. File upload — Service record dialog accepts pdf, doc, docx, jpg, png. — `REQ-CI-TDH-005` — Storage not stated _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-048. Device, transaction, order and error data — Inventory, EOD/SOD, deposits/dispenses, replenish orders, TCR errors with severity/code, uptime — all assumed to arrive from somewhere. — whole source — Data sources not stated (source OQ-006) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-049. **Source-backed.** This is not an integration catalog; the source names no systems, contracts, protocols or data feeds. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — External Touchpoints Stated in Source)_
- GR-050. Host system — KBOP shell hosts CI as a React micro-frontend; Auth0 tokens issued through KBOP — Serviced device models (Q2) — `products/cash-intelligence/architecture/identity-and-access.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-051. Device, transaction, order and error data TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source iQ feed agreement (Q3); ATM transaction counts (Q4) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-052. Email alerting — Breach state and an alert outbox in CI's database; CI's `jobs` service sends after commit and reminds until resolved; a sweep re-evaluates every 4 hours — Email sender (Q13, Q35b); alert time zone (Q42) — `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-053. Geographic map — Branch coordinates from Cash Optimizer terminals, else geocoded from the address, else entered by an Admin — Geocoding service — `products/cash-intelligence/data/reference-data.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-054. File upload — Service-record files in the tenant's own object-storage bucket, malware-scanned; the database holds metadata only — — — `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_
- GR-055. ci-ingest: staging, recompute, EOD capture — Stage Link journal rows, recompute device-day facts, error events, reconciliation controls and rollups, nightly EOD capture, close stale downtime episodes — `services/ci-ingest/.../staging/` — Partial: reached only through `ci-ingest job...` (`dev/ci.sh ingest`); no iQ feed readers, no CO batch-to-staging, no EOD schedule, no reconciliation sweep (TM-16, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-056. ci-ingest: CO batch interface (§5.5) — `POST /connector/v1/batches` and `GET /connector/v1/health`: token check, connector registration, tenant from the token only, shape check, idempotent storage in `ingest_connector_run` and `ingest_connector_batch` — `services/ci-ingest/.../ConnectorRoute.kt`, `ConnectorBatches.kt` — Built (transport only; stored batches are not staged, TM-08) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-057. Configuration interface — `ConfigSource` with its local file adapter (`FileConfigSource`), validating each document against the config schema and keeping the last good version — `services/common/.../config/` — Partial: the Crossroads services SDK adapter is not built (TM-06, Q62) _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-058. Current Device Inventory (`CDI`) — `cash_device_inventory_current`, `ref_device`, `ref_location` — iQ live inventory (TCR), CO balances (ATM), reference sync — `small` seed _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-059. Settings (`SET`) — configuration document, `cfg_rule*` — Platform Config Service (§10) — File-backed Config Client _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-060. With it, developers and coding agents can build and test every part of CI on their own machines and in CI pipelines, without access to any bank, iQ, Cash Optimizer, KBOP or Crossroads environment, and with synthetic data only. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 1. Why)_
- GR-061. **iQ:** Mongo with an iQ simulator writing the `s4_sync_cfm_*` documents, and one Kafka node with several; partitions carrying the `s4-sync-table` messages. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H2 — source stand-ins)_
- GR-062. **Identity stand-in.** The template server library's development token mode to run the app, and a mock token issuer with its own JWKS for the security tests: valid tokens per role (admin, user, service provider) and _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-064. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Related to this feature, not this feature's own source:
- GR-008. source OQ-006 — Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector — Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) — `products/cash-intelligence/architecture/platform-and-services.md`, `products/cash-intelligence/architecture/crossroads-platform-fit.md`, `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` _(related, not this feature's source; Golden Repo proposed, confirm: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- GR-026. Ingestion, staging and reconciliation integration design is documented in the approved architecture (INT-KIN-CI-002). _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — Introduction)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-005, GR-012, GR-013, GR-014, GR-015, GR-030, GR-032, GR-033, GR-034, GR-039, GR-056, GR-058, GR-059.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (GR-001, GR-016, GR-033, GR-040, GR-042, GR-063 state part of it, but a BLOCKING question in this category is open).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-003 — Roles - Service Provider Access)
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning)
- `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` (Requirements — Overstock Analysis)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (Requirements — Configure)
- `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` (Requirements — Branch Cash Positioning > REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified
**Verify:** • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified.

### Scenario 2: [FR-002] • A dependency with no supporting evidence is recorded as unverified and is not reported as existing
**Verify:** • A dependency with no supporting evidence is recorded as unverified and is not reported as existing.

### Scenario 3: [FR-003] • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it
**Verify:** • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it.

### Scenario 4: [FR-004] • An integration that no source supports is not added to the findings
**Verify:** • An integration that no source supports is not added to the findings.

### Scenario 5: [FR-005] • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit
**Verify:** • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit.

### Scenario 6: [FR-006] • Data areas not applicable to the delivery are listed with the reason they are excluded
**Verify:** • Data areas not applicable to the delivery are listed with the reason they are excluded.

### Scenario 7: [FR-007] • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined
**Verify:** • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined.

### Scenario 8: [FR-008] • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited
**Verify:** • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited.

### Scenario 9: [FR-009] • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution
**Verify:** • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution.

```gherkin
Feature: Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence

  Scenario: FR-001 • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified
    Then • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified

  Scenario: FR-002 • A dependency with no supporting evidence is recorded as unverified and is not reported as existing
    Then • A dependency with no supporting evidence is recorded as unverified and is not reported as existing

  Scenario: FR-003 • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it
    Then • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it

  Scenario: FR-004 • An integration that no source supports is not added to the findings
    Then • An integration that no source supports is not added to the findings

  Scenario: FR-005 • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit
    Then • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit

  Scenario: FR-006 • Data areas not applicable to the delivery are listed with the reason they are excluded
    Then • Data areas not applicable to the delivery are listed with the reason they are excluded

  Scenario: FR-007 • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined
    Then • The findings state how role and scope restrictions for Admin, User and Service Provider apply to pages, APIs, exports, jobs, configuration and writes, and that access fails closed when scope cannot be determined

  Scenario: FR-008 • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited
    Then • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited

  Scenario: FR-009 • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution
    Then • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5775:1 | Scenario 1 | Verify that • Each of identity, tenancy, ingestion, reconciliation, configuration, forecasting, jobs, audit, storage, deployment and operations is recorded as already existing, requiring integration or new work, or unverified. |
| FR-002 | acceptance:ASTRA-5775:2 | Scenario 2 | Verify that • A dependency with no supporting evidence is recorded as unverified and is not reported as existing. |
| FR-003 | acceptance:ASTRA-5775:3 | Scenario 3 | Verify that • Each identified integration (identity, tenant selection, platform configuration, ingestion, Cash Optimizer and EJ, iQ data, storage, email, others) cites the source that supports it. |
| FR-004 | acceptance:ASTRA-5775:4 | Scenario 4 | Verify that • An integration that no source supports is not added to the findings. |
| FR-005 | acceptance:ASTRA-5775:5 | Scenario 5 | Verify that • The findings cover the applicable data areas: staging, reference, inventory, snapshots, activity, orders, health, forecasts, configuration, operations, exports and audit. |
| FR-006 | acceptance:ASTRA-5775:6 | Scenario 6 | Verify that • Data areas not applicable to the delivery are listed with the reason they are excluded. |
| FR-007 | acceptance:ASTRA-5775:7 | Scenario 7 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-007. |
| FR-008 | acceptance:ASTRA-5775:8 | Scenario 8 | Verify that • The findings do not claim the requirements document is complete or the system production-ready unless supporting evidence and agreed dispositions are cited. |
| FR-009 | acceptance:ASTRA-5775:9 | Scenario 9 | Verify that • Open dependencies and unverified items are listed with an owner or downstream handoff for resolution. |
| GR-001..GR-064 | 64 Golden Repo statements (16 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: Open question: the source of serviced device models, how service providers are modelled (Q2) and the claim timeline (Q1) remain open. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-002. [BLOCKING] Question: Open questions: database hosting (Q21), iQ feed agreement (Q3) and Crossroads rulings (Q35, Q36, Q43) remain open. _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-003. [BLOCKING] Question: Open question: alert email sender and Crossroads ruling (Q13, Q35b) and which time zone is client local time (Q42). _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions)_
- OQ-004. [BLOCKING] Question: Open question (architecture §16 Q2): providers are scoped by model in the requirement while Link links them per device; this affects the Service Provider scope dependency. _(Golden Repo: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…; `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-005. [BLOCKING] Question: Hosting between AWS and Oracle Cloud for the database remains an open question (§16 Q21). _(Golden Repo: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- OQ-006. [BLOCKING] Question: Open question: what Crossroads must still confirm for the Ingress Gateway route to ci-ingest (§16 Q43). _(Golden Repo: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- OQ-007. [BLOCKING] Question: source OQ-005: no non-functional requirements are stated in the source requirements. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-008. [BLOCKING] Question: source OQ-006: technology stack, hosting, data sources and ingestion are not stated in the requirements, which bears on ingestion and storage dependency status. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-009. [BLOCKING] Question: source OQ-023: whether Cash Intelligence or the host owns user administration screens in R1 is unresolved. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-010. [BLOCKING] Question: source OQ-015: owner roles are not stated in the project charter, which bears on assigning owners to open dependencies. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-011. [BLOCKING] Question: source OQ-022: which requirement rows are in R1 is unresolved, affecting which data areas apply to the delivery. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-012. [BLOCKING] Question: source OQ-030: whether alert email sending is in R1 is unresolved, affecting the email integration dependency status. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (GR-001, GR-016, GR-033, GR-040, GR-042, GR-063 state part of it, but a BLOCKING question in this category is open).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: No API operations or entities are admitted by the blueprint; are any required, and if so what are their request, response and error behaviors?
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: The feature description and regeneration feedback are empty; what behavioral acceptance criteria apply?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which existing dependencies, integration dependencies and new-work dependencies are in scope for the assessment named in the feature title, and what deliverable is expected?
- SQ-002. Which integrations are source-supported for Cash Intelligence, given the feature has no description or acceptance criteria?
- SQ-003. No application types are selected in the job settings; which application types apply to this feature?
- SQ-004. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-005. OQ-005 — Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) — Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere — products/cash-intelligence/integrations/freshness-options.md, products/cash-intelligence/data/physical-design-volumes-and-retention.md, products/cash-intelligence/architecture/deployment-and-scaling.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-006. OQ-009 — Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs — Usage convention (Q32) — products/cash-intelligence/data/forecasting.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-007. Historic EOD Inventory (HEOD) — cash_inventory_snapshot — iQ start inventory, CO balances, EOD job — small seed _(Golden Repo: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs; not selected by the model)_
- SQ-008. Overstock Analysis (OSA) — cash_device_daily_activity, cash_inventory_snapshot — iQ journals, CO positions, EJ — small _(Golden Repo: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs; not selected by the model)_
- SQ-009. TCR Device Health, TCR Usage & Health (TDH, TUH) — health_*, ops_* rule state and service records, cash_device_daily_activity — iQ journals and downtime, rule sweep — small _(Golden Repo: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs; not selected by the model)_

## Source References

- feature:430588 — feature: Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence
- story:ASTRA-5775 — story: Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence
- acceptance:ASTRA-5775:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:7 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:8 — normative backlog acceptance obligation
- acceptance:ASTRA-5775:9 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- Selected guidance: `products/cash-intelligence/architecture/open-questions.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `products/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-context.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: not run (the checking call failed or was rejected); the specification is kept as assembled.
