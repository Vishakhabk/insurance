## Functional Acceptance Criteria

The following behavioral acceptance obligations are owned by this feature and are stated once here in their canonical section:

- [R1] acceptance:ASTRA-5789:1: • System exposes responses that conform to the approved OpenAPI contract _(FR-001)_
- [R2] acceptance:ASTRA-5789:2: • System returns money as decimal strings, counts as integers and instants in UTC _(FR-002)_
- [R3] acceptance:ASTRA-5789:3: • System returns the first result when a write is retried with the same idempotency key _(FR-003)_
- [R4] acceptance:ASTRA-5789:4: • System returns errors as problem details with a stable code and the request's correlation identifier _(FR-004)_
- [R5] acceptance:ASTRA-5789:5: • System never accepts scope as a client parameter _(FR-005)_

**Open Questions**

## UI Acceptance Criteria

Non-normative context: the feature is framed as "As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface". This user-story framing establishes no UI acceptance criteria.

## API and Integration Acceptance Criteria

Non-normative story context (story:ASTRA-5789, not an obligation): the story's key-functionality narrative mentions read APIs conforming to the approved OpenAPI contract, money as decimal strings, business dates as local calendar dates, instants as UTC, idempotency keys on writes, and problem-details errors with a stable code and correlation identifier. The approved contract is named in the story as `ci-service-api.openapi.yaml`.

**Open Questions**

## Business Logic and Data Acceptance Criteria

Not specified in the source.

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:430946: source feature "As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface" (state: New; description empty; source epic 430937 "Scoped cash and device visibility", ASTRA-5780).
- [R7] Reference-only acceptance source points: none.
- [R8] Structural context acceptance source points: none.

- [R9] Story out-of-scope statement (non-normative context): changing approved contracts without review.
- [R10] Golden Repo reference named in the story: `ci-service-api.openapi.yaml`. No Golden Repo guidance content is restated here as requirements.

| Source point | Parent | Covered in |
|---|---|---|
| acceptance:ASTRA-5789:1 | story:ASTRA-5789 | Functional Acceptance Criteria |
| acceptance:ASTRA-5789:2 | story:ASTRA-5789 | Functional Acceptance Criteria |
| acceptance:ASTRA-5789:3 | story:ASTRA-5789 | Functional Acceptance Criteria |
| acceptance:ASTRA-5789:4 | story:ASTRA-5789 | Functional Acceptance Criteria |
| acceptance:ASTRA-5789:5 | story:ASTRA-5789 | Functional Acceptance Criteria |

## Assumptions

- [R11] The primary persona named in the story's title is a frontend developer; this does not establish permissions or behaviors.

## Notes

- [R12] Golden Repo guidance was provided as untrusted reference material only and is not restated here; no guidance items are returned.

## Golden Repo Statements

- [R13] GR-001. §2b — ci-service API contract (DEC-016); the machine-readable contract is `ci-service-api.openapi.yaml` beside it — `products/cash-intelligence/architecture/api-contract.md` _(Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- [R14] GR-002. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- [R15] GR-003. write operations take an idempotency key: `ops_log_service_record` and `ops_add_vault_entry` take a client `request_key`, unique per tenant, so a retried call writes once; _(Golden Repo requirement: `products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- [R16] GR-004. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-007. api unit: `GET /session`, `GET /session/tenants` The contract's `Session` and the tenants a user may select _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R18] GR-012. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the same file. _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R19] GR-013. It follows this design (GOV-CI-004): a change to the contract is made in that file first, then in code. _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R20] GR-014. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R21] GR-016. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R22] GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R23] GR-020. Crossroads Contract 17 — Every string field carries `x-pii` (`true` for personal data: names, emails, phone, technician name, notes, file names). `institutionId` is not an operation parameter: the institution comes from the token, or for a partner user from `CI-Tenant` (§16 Q64) _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R24] GR-021. Lists — Keyset paging: `cursor` (opaque, from the previous `nextCursor`) and `limit` (default 50, at most 500). `sort` names a field, `-field` for descending; each operation lists its fields and default _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

Related to this feature, not this feature's own source:
- [R25] GR-005. **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'` before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R26] GR-006. No ingress topic and no Data Triage step is used in R1. - **Endpoint.** `POST /connector/v1/batches`: one batch per call. `GET /connector/v1/health` needs a token and answers the connector's registration status, for the installer and for monitoring. - **Authentication.** OAuth 2.0 client credentials, one client per installed connector (per bank), issued by the platform's identity provider with the ingestion audience. _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` — 5.5 CO connector batch interface)_
- [R27] GR-008. api unit: write use cases — User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row — `services/ci-service/.../access/`, `config/`, `ops/` — Partial: tested at integration level, but no API endpoint calls them yet (TM-16) _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- [R28] GR-009. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78))_
- [R29] GR-010. A UI spec's states table (loading, empty, error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 6. Frontend work)_
- [R30] GR-011. `ci-service` starts as two units (`api`, `jobs`); `api` is the Crossroads micro-frontend template's server half (`crcommons-mfe-server`, DEC-021), serving the frontend bundle and `/api/v1`, with CI's §11 checks on top of the library's. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — H1 — core harness)_
- [R31] GR-015. The Money schema is a string with a decimal pattern of up to 15 integer digits and up to 4 decimals. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R32] GR-017. `The replay lookup runs after the session, role and scope checks (a caller who has lost access gets 401, 403 or 404, never a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded returns its result, not 409 'config_version_conflict'.` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R33] GR-018. The Problem schema requires type, title, status, code and correlationId. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R34] GR-022. `openapi: 3.2.0` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Introduction)_

Decision checklist:
- [R35] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Display formatting: settled by GR-014.
- [R38] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Navigation groups).
- [R39] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R40] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R41] Displayed content (which figures, how many rows, in what order): settled by GR-021.

Retrieved for this feature but not used as a statement (read before building):
- [R42] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R43] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R44] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R45] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R46] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Live updates)
- [R47] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Exports (large, background))
- [R48] `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source > Architecture for each touchpoint)
- [R49] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- [R50] `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` (External Touchpoints Stated in Source)
- [R51] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Assumptions (planning only — not requirements))

Golden Repo questions, conflicts and decisions:
- [R52] Conflict: The Dashboard naming in the API (architecture/api-contract.md and ci-service-api.openapi.yaml) still describes version 30 behaviour (Dashboard) while the requirements (v31) call the page Overview, so the approved API/OpenAPI contract is not yet aligned with the baseline requirements.
- [R53] [BLOCKING] Question: source OQ-023: the architecture API contains user-administration operations (GET /users, PUT /users/{userId}/access) that no requirement row asks for; it is open whether CI owns these in R1 or the host system does.
- [R54] [BLOCKING] Question: source OQ-027: Profile is for any signed-in user, but the architecture's API excludes Service Providers from it; it is open whether a Service Provider may open Profile.
- [R55] [BLOCKING] Question: source OQ-014: it is unresolved which Jira project holds the R1 backlog and how existing stories relate to REQ-CI-* rows.

Decisions needed before coding (not blocking):
- [R56] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R57] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R58] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R59] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R60] Decision needed: Empty state (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R61] SQ-001. What functional behavior must the approved API and OpenAPI contracts for Cash Intelligence satisfy?
- [R62] SQ-002. Which Cash Intelligence read endpoints, if any, must be covered by the approved OpenAPI contract for this feature?
- [R63] SQ-003. What does "approved" mean here: who approves the contracts, and by what criteria or gate?
- [R64] SQ-004. What does "stable interface" require (for example, versioning or backward-compatibility rules)? No source evidence defines it.
- [R65] SQ-005. Which write operations accept an idempotency key, and how is the key supplied and scoped? The story does not specify this.
- [R66] SQ-006. Obligations acceptance:ASTRA-5789:1 through acceptance:ASTRA-5789:5 (stated under Functional Acceptance Criteria) govern the API surface of this feature.
- [R67] SQ-007. DEP-012 — Owners of the approved-design and proposed files to align them with version 31 (DEC-032): the architecture owner for alert delivery by email (products/cash-intelligence/data/breaches-alerts-and-user-inputs.md, data-processing-flow.md, architecture/crossroads-platform-fit.md, audit-and-security.md, architecture Q13) and the Dashboard naming in the API (architecture/api-contract.md, ci-service-api.openapi.yaml); the product design owner for the routes and the Breadcrumb components in 03-design-architecture/prism-ui-layer-map.md; the Lead Product Owner for the delivery model; the Golden Repo Administrator for the stand-alone product brief in simplified/ (Dashboard, Settings and alert emails in simplified/requirements.md). Until then those files describe version 30 behaviour where the two differ, and the req-*.md files win. — Open; accountable roles as named, needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
