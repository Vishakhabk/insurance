# Golden Repo guidelines — As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs (feature 11628)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-022. Each widget is a single clickable action area. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-027. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-001. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. `REQ-CI-ARH-001` — ATM Cash Replenish History — ATM Cash Replenish History - Drill-Down Navigation — `req-atm-cash-replenish-history.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-003. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-011. Every page query joins the caller's scope view (§11). _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-013. A user with no `user_role` row gets no rows from any of them. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-029. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- GR-030. **Resolve effective rules once per rule, not per device-day**: count devices per effective schedule first, then expand the few schedules over the dates. ATM Replenish History 90 d went from 4.2 s to 1.0 s. _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-007. The replenish-history summary operation reads cash.v_cash_order_classified and cfg.schedule_calendar (reads: cash.v_cash_order_classified, cfg.schedule_calendar, cash.replenishment). _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-018. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-019. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-025. ATM Cash Replenish History (`ARH`) — `cash_cash_order`, `cash_replenishment` — CO orders and loads — `small` _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 4. Dependencies between the BRDs)_
- GR-026. Cash order — ATM; date / day of week; classification (scheduled / unscheduled); amount — `REQ-CI-ARH-008` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-020. ATM cash replenish history to /replenish-history _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- GR-021. ATM cash replenish history — `/replenish-history` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-023. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-024. P5 — **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant — Crossroads D-22, Contract 13 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-015. Each unit's account has SELECT on the base tables and scope views it reads, and INSERT, UPDATE or DELETE only on the tables its own writes change, granted table by table; no account has DDL, DROP or TRUNCATE (§13). _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-016. **Append-only audit** — INSERT-only grant, rejecting triggers and a hash chain (§13) _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-017. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
