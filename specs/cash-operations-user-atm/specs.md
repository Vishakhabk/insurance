# Feature: As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature covers navigation from the ATM cash replenish history widget on the Dashboard to the /replenish-history page, and the scope, tenant-isolation, audit and privilege constraints that apply to that page. Normative obligations are stated once in Functional Requirements.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-006) and 32 verified Golden Repo statement(s) (GR-001 to GR-032).

## Scope

In scope: the six behavioral acceptance obligations listed under Functional Requirements (acceptance:AWSQA18122-9:1 through acceptance:AWSQA18122-9:6).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Cash operations user.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-009. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-014. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Feature Development Intent

Non-normative user-story context (feature:11628): as a cash operations user, the ATM cash replenish history widget should open its detail page at /replenish-history so that replenishment history for the user's ATMs can be reviewed.

## UI Design & Interaction Contract

Navigation behavior is stated in Functional Requirements (acceptance:AWSQA18122-9:1). No further source-backed UI items.
- • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history. _(FR-001; Source: acceptance:AWSQA18122-9:1)_
- • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope. _(FR-002; Source: acceptance:AWSQA18122-9:2)_
- • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly. _(FR-003; Source: acceptance:AWSQA18122-9:3)_
- • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant. _(FR-004; Source: acceptance:AWSQA18122-9:4)_
- • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain. _(FR-005; Source: acceptance:AWSQA18122-9:5)_
- • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records. _(FR-006; Source: acceptance:AWSQA18122-9:6)_

From the Golden Repo:
- GR-022. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-027. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Related to this feature, not this feature's own source:
- GR-010. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-028. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-032. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-004. The Golden Repo service API describes a GET /replenish-history/summary operation (getReplenishSummary) returning summary cards for ATM Cash Replenish History, restricted to roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-005. The Golden Repo service API describes a GET /replenish-history/chart operation (getReplenishChart) returning replenishments versus cash orders per day. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-006. The Golden Repo service API describes a GET /replenish-history/flagged operation (listFlaggedAtms) listing ATMs whose unscheduled orders exceed the threshold. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_

## Business Logic & Rules

Business rules are stated once in Functional Requirements (acceptance:AWSQA18122-9:2 through acceptance:AWSQA18122-9:6). No additional source-backed rules.

From the Golden Repo:
- GR-001. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. `REQ-CI-ARH-001` — ATM Cash Replenish History — ATM Cash Replenish History - Drill-Down Navigation — `req-atm-cash-replenish-history.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-003. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-011. Every page query joins the caller's scope view (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-013. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-029. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- GR-030. **Resolve effective rules once per rule, not per device-day**: count devices per effective schedule first, then expand the few schedules over the dates. ATM Replenish History 90 d went from 4.2 s to 1.0 s. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Data Model & Validation

No entities are admitted by the blueprint. No source-backed items beyond the obligations in Functional Requirements (see acceptance:AWSQA18122-9:4 and acceptance:AWSQA18122-9:6).

From the Golden Repo:
- GR-007. The replenish-history summary operation reads cash.v_cash_order_classified and cfg.schedule_calendar (reads: cash.v_cash_order_classified, cfg.schedule_calendar, cash.replenishment). _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-018. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-019. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-025. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-026. Cash order — ATM; date / day of week; classification (scheduled / unscheduled); amount — `REQ-CI-ARH-008` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_

Related to this feature, not this feature's own source:
- GR-031. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Functional Requirements

- [FR1] FR-001. • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history _(Source: acceptance:AWSQA18122-9:1)_
  - GR-020. ATM cash replenish history to /replenish-history _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
  - GR-021. ATM cash replenish history — `/replenish-history` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [FR2] FR-002. • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope _(Source: acceptance:AWSQA18122-9:2)_
- [FR3] FR-003. • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly _(Source: acceptance:AWSQA18122-9:3)_
  - GR-023. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant _(Source: acceptance:AWSQA18122-9:4)_
  - GR-024. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [FR5] FR-005. • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain _(Source: acceptance:AWSQA18122-9:5)_
- [FR6] FR-006. • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records _(Source: acceptance:AWSQA18122-9:6)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-015. Each unit's account has SELECT on the base tables and scope views it reads, and INSERT, UPDATE or DELETE only on the tables its own writes change, granted table by table; no account has DDL, DROP or TRUNCATE (§13). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. **Append-only audit** — INSERT-only grant, rejecting triggers and a hash chain (§13) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-017. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

Related to this feature, not this feature's own source:
- GR-008. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-007, GR-012, GR-013, GR-015, GR-017, GR-018, GR-023, GR-024, GR-025.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Screens)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history
**Verify:** • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history.

### Scenario 2: [FR-002] • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope
**Verify:** • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope.

### Scenario 3: [FR-003] • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly
**Verify:** • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly.

### Scenario 4: [FR-004] • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant
**Verify:** • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant.

### Scenario 5: [FR-005] • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain
**Verify:** • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain.

### Scenario 6: [FR-006] • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records
**Verify:** • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records.

```gherkin
Feature: As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs

  Scenario: FR-001 • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history
    Then • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history

  Scenario: FR-002 • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope
    Then • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope

  Scenario: FR-003 • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly
    Then • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly

  Scenario: FR-004 • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant
    Then • The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant

  Scenario: FR-005 • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain
    Then • Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain

  Scenario: FR-006 • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records
    Then • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-9:1 | Scenario 1 | Verify that • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history. |
| FR-002 | acceptance:AWSQA18122-9:2 | Scenario 2 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-002. |
| FR-003 | acceptance:AWSQA18122-9:3 | Scenario 3 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-003. |
| FR-004 | acceptance:AWSQA18122-9:4 | Scenario 4 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-004. |
| FR-005 | acceptance:AWSQA18122-9:5 | Scenario 5 | Verify page boundaries, navigation, stable ordering, and complete result coverage for FR-005. |
| FR-006 | acceptance:AWSQA18122-9:6 | Scenario 6 | Verify that • Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records. |
| GR-001..GR-032 | 32 Golden Repo statements (17 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which role(s) may use the replenish history widget navigation and the /replenish-history page, and is the page scoped to the user's assigned ATMs?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What should happen if the widget has no data or the page fails to load?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What exactly triggers navigation from the widget (whole widget, a link, a row) and does it open in the same view or a new one?
- SQ-002. Confirm whether the story's narrative statements about tenant database scoping, user device/branch scoping, append-only audit and non-droppable history are required acceptance behavior for this feature; they appear only in the story description.
- SQ-003. Confirm which API operation(s), if any, back the /replenish-history page; no endpoint mapping or request/response/error behavior is provided.

## Source References

- feature:11628 — feature: As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs
- story:AWSQA18122-9 — story: As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs
- acceptance:AWSQA18122-9:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-9:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-9:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-9:4 — normative backlog acceptance obligation
- acceptance:AWSQA18122-9:5 — normative backlog acceptance obligation
- acceptance:AWSQA18122-9:6 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 2.
- Guidance check: 31 verdict(s) logged; changed: 2 statement(s) moved to related; 2 resolved question(s) reopened; 4 suggestion(s) dropped.
