## Functional Acceptance Criteria

User-story context (non-normative): the story's stated goal is that clicking the ATM cash replenish history widget on the Dashboard opens the replenish history detail page at `/replenish-history`. This is recorded as context only, not as a requirement-grade obligation.

**Open Questions**
- [R1] acceptance:AWSQA18122-9:1: • Clicking the ATM cash replenish history widget on the Dashboard navigates the user to /replenish-history _(FR-001)_
- [R2] acceptance:AWSQA18122-9:2: • The replenish history page shows only ATM replenishment data for devices and branches within the signed-in user's assigned scope _(FR-002)_
- [R3] acceptance:AWSQA18122-9:3: • A device or branch outside the user's scope is never listed on the page and answers as not found if requested directly _(FR-003)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

No entities are admitted for this feature. Data scope enforcement for the page is covered by acceptance:AWSQA18122-9:2 and acceptance:AWSQA18122-9:3 in Functional Acceptance Criteria.

**Open Questions**
- [R4] acceptance:AWSQA18122-9:4: The replenish history page reads data only from the signed-in user's own tenant database and never from another tenant _(FR-004)_

## Non-Functional Acceptance Criteria

**Open Questions**
- [R5] acceptance:AWSQA18122-9:5: Audited actions taken from the page are stored in an append-only log that rejects updates and deletes, and detects tampering through a hash chain _(FR-005)_
- [R6] acceptance:AWSQA18122-9:6: Application, ETL and job accounts have no privilege to drop or truncate the tables that hold replenish history or audit records _(FR-006)_

## Traceability

- [R7] feature:11628 — Feature: ATM cash replenish history widget opens its detail page at /replenish-history so that a cash operations user can review replenishment history for their ATMs (title and user-story context only; non-normative, no behavioral acceptance listed).
- [R8] Parent epic context: Cash Intelligence Dashboard and Widget Navigation (AWSQA18122-1).

| Source point | Parent | Section |
|---|---|---|
| acceptance:AWSQA18122-9:1 | story:AWSQA18122-9 | Functional Acceptance Criteria |
| acceptance:AWSQA18122-9:2 | story:AWSQA18122-9 | Functional Acceptance Criteria |
| acceptance:AWSQA18122-9:3 | story:AWSQA18122-9 | Functional Acceptance Criteria |
| acceptance:AWSQA18122-9:4 | story:AWSQA18122-9 | Business Logic and Data Acceptance Criteria |
| acceptance:AWSQA18122-9:5 | story:AWSQA18122-9 | Non-Functional Acceptance Criteria |
| acceptance:AWSQA18122-9:6 | story:AWSQA18122-9 | Non-Functional Acceptance Criteria |

## Assumptions

Not specified in the source.

## Notes

- [R9] Open Questions are recorded under the Functional, UI, and API and Integration sections above.

## Golden Repo Statements

- [R10] GR-001. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R11] GR-002. `REQ-CI-ARH-001` — ATM Cash Replenish History — ATM Cash Replenish History - Drill-Down Navigation — `req-atm-cash-replenish-history.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R12] GR-003. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [R13] GR-007. The replenish-history summary operation reads cash.v_cash_order_classified and cfg.schedule_calendar (reads: cash.v_cash_order_classified, cfg.schedule_calendar, cash.replenishment). _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R14] GR-011. Every page query joins the caller's scope view (§11). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R15] GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R16] GR-013. A user with no `user_role` row gets no rows from any of them. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R17] GR-015. Each unit's account has SELECT on the base tables and scope views it reads, and INSERT, UPDATE or DELETE only on the tables its own writes change, granted table by table; no account has DDL, DROP or TRUNCATE (§13). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R18] GR-016. **Append-only audit** — INSERT-only grant, rejecting triggers and a hash chain (§13) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R19] GR-017. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R20] GR-018. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R21] GR-019. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- [R22] GR-020. ATM cash replenish history to /replenish-history _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- [R23] GR-021. ATM cash replenish history — `/replenish-history` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- [R24] GR-022. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- [R25] GR-023. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [R26] GR-024. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R27] GR-025. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- [R28] GR-026. Cash order — ATM; date / day of week; classification (scheduled / unscheduled); amount — `REQ-CI-ARH-008` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- [R29] GR-027. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R30] GR-029. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- [R31] GR-030. **Resolve effective rules once per rule, not per device-day**: count devices per effective schedule first, then expand the few schedules over the dates. ATM Replenish History 90 d went from 4.2 s to 1.0 s. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

Related to this feature, not this feature's own source:
- [R32] GR-004. The Golden Repo service API describes a GET /replenish-history/summary operation (getReplenishSummary) returning summary cards for ATM Cash Replenish History, restricted to roles admin and user. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R33] GR-005. The Golden Repo service API describes a GET /replenish-history/chart operation (getReplenishChart) returning replenishments versus cash orders per day. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R34] GR-006. The Golden Repo service API describes a GET /replenish-history/flagged operation (listFlaggedAtms) listing ATMs whose unscheduled orders exceed the threshold. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- [R35] GR-008. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R36] GR-009. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- [R37] GR-010. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- [R38] GR-014. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- [R39] GR-028. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R40] GR-031. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated, _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R41] GR-032. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

Decision checklist:
- [R42] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R43] Data source: settled by GR-007, GR-012, GR-013, GR-015, GR-017, GR-018, GR-023, GR-024, GR-025.
- [R44] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R45] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- [R46] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R47] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R48] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R49] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R50] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R51] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R52] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (bound from the token, not an operation parameter (§16 Q64))
- [R53] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Cash Order Management)
- [R54] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R55] `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (13. Cross-cutting: audit and security)
- [R56] `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- [R57] `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Pages without a Dashboard widget or stated route)
- [R58] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Routes stated (`REQ-CI-DASH-002`))
- [R59] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Screens)
- [R60] `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)

Decisions needed before coding (not blocking):
- [R61] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R62] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R63] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R64] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R65] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R66] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R67] SQ-001. Confirm UI behavior details for the widget as a navigation entry (for example, whether the whole widget is clickable, and what happens when the user lacks scope), since no behavioral acceptance covers this.
- [R68] SQ-002. Which API operations serve the replenish history page, and what are their request, response and error behaviors? The owned source evidence names none. (Data source is settled by GR-007, GR-012, GR-013, GR-015, GR-017, GR-018, GR-023, GR-024, GR-025)
- [R69] SQ-003. Confirm whether the scoped-read, append-only audit, and no-DROP/TRUNCATE statements from the story narrative are intended as acceptance obligations for this feature.
- [R70] SQ-004. Confirm whether any performance, security, or audit non-functional acceptance applies to the widget navigation, as none is provided in behavioral acceptance.
- [R71] SQ-005. Confirm the acceptance criteria for the ATM cash replenish history widget opening its detail page at /replenish-history (for example, what the widget shows and what the detail page presents), since no behavioral acceptance is listed for feature:11628.
