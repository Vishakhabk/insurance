# Golden Repo guidelines — As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns (feature 11636)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-005. ATM cash replenish history — `/replenish-history` — ATM Cash Replenish History — ATM devices only _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-014. When no ATMs are flagged, the widget displays 'None flagged'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- GR-023. ATM cash replenish history — `/replenish-history` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-001. The guidance API spec defines a replenish-history summary operation (getReplenishSummary) returning flaggedAtms, atms, totalOrders, scheduled, unscheduled, unscheduledCost and configVersion, for roles admin and user. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — ATM Cash Replenish History)_
- GR-007. **Unscheduled cost** (BAP-39) uses the setting `unscheduled_order_cost`. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-008. `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current** exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-012. Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Configuration entities (Settings))_
- GR-017. ATMs with no schedule have all orders counted as unscheduled. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-018. An order is *scheduled* if the ATM's schedule is daily, or if the order's day of week matches the schedule's day. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-021. Unscheduled order cost — $350 — ATM Cash Replenish History _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-022. Unscheduled order threshold — 2 — ATM Cash Replenish History _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-006. ATM Cash Replenish History — `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` — Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates _(`cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-009. `cost_amount` is derived from CO's contract tariff (`ContractRulesDetails.ExecutionRunCost` for the order's contract rule and run type, as CO's own cost report does) and kept for reconciliation; `ContractCashOrderMap.RunCost` is always 0 and is not used. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-010. ATM orders exist only for tenants that run CO; elsewhere these tables are empty. _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-011. source_run_type VARCHAR(12) NULL, -- scheduled | unscheduled (CO RunType) _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.4 Cash orders and replenishments (BAP-18, BAP-20))_
- GR-013. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 1. The widget displays two metrics for the last 90 days:)_
- GR-016. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-01 Scheduled vs unscheduled order classification (REQ-CI-ARH-008))_
- GR-020. A slider sets the unscheduled order threshold, ranging 0 to 15 (flag ATMs with more than N unscheduled orders). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_
- GR-015. Total unscheduled orders × configurable per-order cost (default $350). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-02 Cost of unscheduled orders (REQ-CI-DASH-005, REQ-CI-ARH-003))_
- GR-019. A slider sets the unscheduled order cost, ranging $0 to $1000 in steps of $25. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds)_
- GR-002. `REQ-CI-DASH-005` — Dashboard — Dashboard - ATM Cash Replenish History Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
