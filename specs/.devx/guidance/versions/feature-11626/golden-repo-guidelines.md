# Golden Repo guidelines — As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures (feature 11626)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-001. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-004. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-008. `Thresholds come from the active configuration version (§10.1).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-011. CI's configuration schema holds every scalar setting below as a typed field with its range, step and default; the Platform Config Service holds each tenant's values and versions. CI's database has **no settings table**. _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-012. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-014. A query that needs a setting receives the value as a bind parameter; nothing in SQL reads a settings table. _(`cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md` — 10.1 Scalar settings)_
- GR-029. **Access scope** — Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-015. Each widget is a single clickable action area. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-017. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation)_
- GR-018. Available vault funds = vault total − vault minimum (default rule $25,000); these are deducted from the branch order total and device orders are scaled down proportionally. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-06 Order recommendation (REQ-CI-COM-006, -007, REQ-CI-SET-007))_
- GR-019. Vault cash above the minimum is deducted from order recommendations for those branches. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-007 — Settings - Vault Minimum Rules)_
- GR-020. Config schema (Contract 9) — JSON Schema of one tenant's configuration: every §10.1 setting with type, range and default, and the §10.2 rule parameters — `schemas/config/product.v1.json` — Built. Registration with the Platform Config Service waits for the services SDK (Q62) _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 5. Configuration schema)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
