# Feature: As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 22 verified Golden Repo statement(s) (GR-001 to GR-022).

## Scope

Scope is limited to the five behavioral acceptance obligations (acceptance:ASTRA-5789:1 through acceptance:ASTRA-5789:5), stated under Functional Requirements. No further in-scope or out-of-scope items are source-backed.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

The feature title names a frontend developer as the primary story actor. No permissions or behaviors are established for that actor by behavioral acceptance. No other source-backed items.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-008. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-017. `The replay lookup runs after the session, role and scope checks (a caller who has lost access gets 401, 403 or 404, never a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded returns its result, not 409 'config_version_conflict'.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Feature Development Intent

User-story context (non-normative): the frontend developer wants approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface. The Description and Regeneration feedback of the feature are empty.

## UI Design & Interaction Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-010. A UI spec's states table (loading, empty, error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 6. Frontend work)_

## API Contract

No API operations or entities were extracted into the blueprint (apiOperations and entities are empty); none are listed here. The behavioral obligations governing the API surface are stated once under Functional Requirements (acceptance:ASTRA-5789:1 to acceptance:ASTRA-5789:5).

From the Golden Repo:
- GR-001. §2b — ci-service API contract (DEC-016); the machine-readable contract is `ci-service-api.openapi.yaml` beside it — `products/cash-intelligence/architecture/api-contract.md` _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- GR-002. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-003. write operations take an idempotency key: `ops_log_service_record` and `ops_add_vault_entry` take a client `request_key`, unique per tenant, so a retried call writes once; _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-007. api unit: `GET /session`, `GET /session/tenants` The contract's `Session` and the tenants a user may select _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_

Related to this feature, not this feature's own source:
- GR-006. No ingress topic and no Data Triage step is used in R1. - **Endpoint.** `POST /connector/v1/batches`: one batch per call. `GET /connector/v1/health` needs a token and answers the connector's registration status, for the installer and for monitoring. - **Authentication.** OAuth 2.0 client credentials, one client per installed connector (per bank), issued by the platform's identity provider with the ingestion audience. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.5 CO connector batch interface)_
- GR-018. The Problem schema requires type, title, status, code and correlationId. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-004. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

Related to this feature, not this feature's own source:
- GR-005. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Data Model & Validation

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-015. The Money schema is a string with a decimal pattern of up to 15 integer digits and up to 4 decimals. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_

## Functional Requirements

- [FR1] FR-001. • System exposes responses that conform to the approved OpenAPI contract _(Source: acceptance:ASTRA-5789:1)_
  - GR-012. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the same file. _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-013. It follows this design (GOV-CI-004): a change to the contract is made in that file first, then in code. _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System returns money as decimal strings, counts as integers and instants in UTC _(Source: acceptance:ASTRA-5789:2)_
  - GR-014. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • System returns the first result when a write is retried with the same idempotency key _(Source: acceptance:ASTRA-5789:3)_
  - GR-016. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • System returns errors as problem details with a stable code and the request's correlation identifier _(Source: acceptance:ASTRA-5789:4)_
- [FR5] FR-005. • System never accepts scope as a client parameter _(Source: acceptance:ASTRA-5789:5)_
  - GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
  - GR-020. Crossroads Contract 17 — Every string field carries `x-pii` (`true` for personal data: names, emails, phone, technician name, notes, file names). `institutionId` is not an operation parameter: the institution comes from the token, or for a partner user from `CI-Tenant` (§16 Q64) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-021. Lists — Keyset paging: `cursor` (opaque, from the previous `nextCursor`) and `limit` (default 50, at most 500). `sort` names a field, `-field` for descending; each operation lists its fields and default _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- GR-009. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- GR-011. `ci-service` starts as two units (`api`, `jobs`); `api` is the Crossroads micro-frontend template's server half (`crcommons-mfe-server`, DEC-021), serving the frontend bundle and `/api/v1`, with CI's §11 checks on top of the library's. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- GR-022. `openapi: 3.2.0` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Introduction)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: settled by GR-014.
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): settled by GR-021.

Retrieved for this feature but not used as a statement (read before building):
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Exports (large, background))
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source > Architecture for each touchpoint)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))

## Acceptance Scenarios

### Scenario 1: [FR-001] • System exposes responses that conform to the approved OpenAPI contract
**Verify:** • System exposes responses that conform to the approved OpenAPI contract.

### Scenario 2: [FR-002] • System returns money as decimal strings, counts as integers and instants in UTC
**Verify:** • System returns money as decimal strings, counts as integers and instants in UTC.

### Scenario 3: [FR-003] • System returns the first result when a write is retried with the same idempotency key
**Verify:** • System returns the first result when a write is retried with the same idempotency key.

### Scenario 4: [FR-004] • System returns errors as problem details with a stable code and the request's correlation identifier
**Verify:** • System returns errors as problem details with a stable code and the request's correlation identifier.

### Scenario 5: [FR-005] • System never accepts scope as a client parameter
**Verify:** • System never accepts scope as a client parameter.

```gherkin
Feature: As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface

  Scenario: FR-001 • System exposes responses that conform to the approved OpenAPI contract
    Then • System exposes responses that conform to the approved OpenAPI contract

  Scenario: FR-002 • System returns money as decimal strings, counts as integers and instants in UTC
    Then • System returns money as decimal strings, counts as integers and instants in UTC

  Scenario: FR-003 • System returns the first result when a write is retried with the same idempotency key
    Then • System returns the first result when a write is retried with the same idempotency key

  Scenario: FR-004 • System returns errors as problem details with a stable code and the request's correlation identifier
    Then • System returns errors as problem details with a stable code and the request's correlation identifier

  Scenario: FR-005 • System never accepts scope as a client parameter
    Then • System never accepts scope as a client parameter
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5789:1 | Scenario 1 | Verify that • System exposes responses that conform to the approved OpenAPI contract. |
| FR-002 | acceptance:ASTRA-5789:2 | Scenario 2 | Verify that • System returns money as decimal strings, counts as integers and instants in UTC. |
| FR-003 | acceptance:ASTRA-5789:3 | Scenario 3 | Verify that • System returns the first result when a write is retried with the same idempotency key. |
| FR-004 | acceptance:ASTRA-5789:4 | Scenario 4 | Verify that • System returns errors as problem details with a stable code and the request's correlation identifier. |
| FR-005 | acceptance:ASTRA-5789:5 | Scenario 5 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-005. |
| GR-001..GR-022 | 22 Golden Repo statements (10 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Conflict: The Dashboard naming in the API (architecture/api-contract.md and ci-service-api.openapi.yaml) still describes version 30 behaviour (Dashboard) while the requirements (v31) call the page Overview, so the approved API/OpenAPI contract is not yet aligned with the baseline requirements. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: source OQ-023: the architecture API contains user-administration operations (GET /users, PUT /users/{userId}/access) that no requirement row asks for; it is open whether CI owns these in R1 or the host system does. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: source OQ-027: Profile is for any signed-in user, but the architecture's API excludes Service Providers from it; it is open whether a Service Provider may open Profile. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Question: source OQ-014: it is unresolved which Jira project holds the R1 backlog and how existing stories relate to REQ-CI-* rows. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which write operations must accept an idempotency key, what is the key's header or field name, and what retention applies when a retry returns the first result?
- Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Q48: how do the micro-frontend's calls from the KBOP shell reach ci-service (route and token audience)?
- SQ-002. What is the review and approval process for changing approved contracts, given that the story lists changing them without review as out of scope?
- SQ-003. Which application types apply? None were selected in the job settings.
- SQ-004. Which concrete API operations (METHOD /path) and entities does the approved Cash Intelligence API/OpenAPI contract for this feature comprise?
- SQ-005. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. Which fields are money values (decimal strings), business dates (local calendar dates) and instants (UTC), and what formats apply? — resolved by GR-014, GR-021: GR-014: Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 GR-021: Lists — Keyset paging: `cursor` (opaque, from the previous `nextCursor`) and `limit` (default 50, at most 500). `sort` names a field, `-field` for descending; each operation lists its fields and default

## Source References

- feature:430946 — feature: As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface
- story:ASTRA-5789 — story: As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface
- acceptance:ASTRA-5789:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5789:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5789:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5789:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5789:5 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `products/cash-intelligence/architecture/platform-and-services.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 32 verdict(s) logged; changed: 6 statement(s) moved to related; 3 settled decision(s) reopened; 2 resolved question(s) reopened; 3 wrong citation(s) dropped.
