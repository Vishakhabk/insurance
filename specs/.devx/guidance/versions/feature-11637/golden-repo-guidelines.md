# Golden Repo guidelines — As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders (feature 11637)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-006. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-011. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-001. The Golden Repo OpenAPI describes a summary-cards operation for ATM Cash Replenish History returning flaggedAtms, atms, totalOrders, scheduled, unscheduled and unscheduledCost, with orders classified against the device's replenish schedule. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-002. The Golden Repo OpenAPI describes a flagged-ATMs list operation (listFlaggedAtms) for ATM Cash Replenish History, defaulting to descending unscheduled order sort; this is reference material, not an admitted blueprint operation. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-003. Each flagged ATM item in the reference OpenAPI carries device, region, scheduleName, scheduledDay, totalOrders, scheduled and unscheduled. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-004. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-009. `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded by a revision (keeps the latest in each `parent_cash_order_id` chain). _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-010. v_cash_order_classified.ci_schedule_class — D — Current schedule rule's weekday mask vs order weekday _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-013. When no ATMs are flagged, the widget displays 'None flagged'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
