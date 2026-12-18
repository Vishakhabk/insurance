# Golden Repo guidelines — As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends (feature 11627)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. `REQ-CI-DASH-004` — Dashboard — Dashboard - Historical EOD Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-017. Each widget displays an icon, a title, and a divider above its content. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-022. Historical EOD inventory — `/historical` — Historic EOD Inventory — ATMs and TCRs; Coin Dispensers merged into linked TCR _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-023. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(`cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-032. `global/03-engineering-architecture/prism-design-rules.md` — global — source-backed, verbatim ai-resources/design.md — Composing or reviewing any screen; the token vocabulary and the component status list _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Where Prism lives in this repository)_
- GR-033. **Bind to the semantic layer, never to a primitive.** `bg/primary/default`, not `color/blue/600`. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- GR-034. **Never invent a token or a component.** If what you need is not in `design.md`, stop and ask. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md` — The two rules that matter most)_
- GR-035. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-004. Dashboard — `GET /dashboard/widgets/{widget}` (seven widgets) — admin, user — DASH-001…009 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-008. The guidance API specification defines GET /dashboard/widgets/{widget} for one dashboard widget, with a path enum that includes historical-eod. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-009. `Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-010. `Thresholds come from the active configuration version (§10.1).` _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- GR-027. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(`cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- GR-031. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-014. Historical EOD inventory to /historical _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
- GR-016. Each widget is a single clickable action area. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_
- GR-021. **Synthetic data only.** No production, bank or personal data in fixtures, seeds, scenarios, logs or screenshots. _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_
- GR-019. Name the user in the test; never invent one. _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 3. Who signs in: the seeded users)_
- GR-020. - Repeatable: loading a seed twice gives the same data; a reset returns to the seeded state. Every set has a fixed reference date stored with it; history is generated relative to that date, never to today, and the test clock starts there. _(`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md` — 1. Rules)_
- GR-015. Historical EOD inventory — `/historical` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-002. `REQ-CI-HEOD-002` — Historic EOD Inventory — Historic EOD Inventory - Drill-Down Navigation — `req-historic-eod-inventory.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
