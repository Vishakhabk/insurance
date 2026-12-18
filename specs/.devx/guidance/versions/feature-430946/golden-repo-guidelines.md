# Golden Repo guidelines — As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface (feature 430946)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. §2b — ci-service API contract (DEC-016); the machine-readable contract is `ci-service-api.openapi.yaml` beside it — `products/cash-intelligence/architecture/api-contract.md` _(`products/cash-intelligence/architecture/architecture-overview.md` — Where each section lives)_
- GR-002. **ci-service** — EKS, two deployment units (`api`, `jobs`; §11) — The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping — Direct, per tenant _(`products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-003. write operations take an idempotency key: `ops_log_service_record` and `ops_add_vault_entry` take a client `request_key`, unique per tenant, so a retried call writes once; _(`products/cash-intelligence/architecture/platform-and-services.md` — 2a. Platform and services)_
- GR-007. api unit: `GET /session`, `GET /session/tenants` The contract's `Session` and the tenants a user may select _(`projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 1. Services and units)_
- GR-004. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-012. The contract between them is written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden repository, so that the frontend can build against a mock generated from it and ci-service can implement against the same file. _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-013. It follows this design (GOV-CI-004): a change to the contract is made in that file first, then in code. _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-014. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-016. Writes — Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-019. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-020. Crossroads Contract 17 — Every string field carries `x-pii` (`true` for personal data: names, emails, phone, technician name, notes, file names). `institutionId` is not an operation parameter: the institution comes from the token, or for a partner user from `CI-Tenant` (§16 Q64) _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-021. Lists — Keyset paging: `cursor` (opaque, from the previous `nextCursor`) and `limit` (default 50, at most 500). `sort` names a field, `-field` for descending; each operation lists its fields and default _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/architecture-overview.md`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/architecture/platform-and-services.md`
- `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
