# Golden Repo guidelines — As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices (feature 11641)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. Overstock analysis — `/overstock` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-006. - Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged. _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-008. Overstock analysis — `/overstock` — Overstock Analysis — ATMs and TCRs; Coin Dispensers excluded _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-015. Every screen specified or built for Cash Intelligence therefore uses Prism components and `--prism-*` tokens; styling outside Prism is a defect to report, not a choice. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md` — Why Prism is the UI layer)_
- GR-016. **Read the bindings, do not guess them.** If the frame binds a Prism token, use that token. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Working from a product Figma file)_
- GR-024. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-025. Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>, <textarea> or <table>; never write data-scope or data-part attributes by hand. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-026. One primary action per view; labels are verb phrases; icon-only controls have an accessible name. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-027. Sample data is fictional; never real member names, account numbers or other end-customer data. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-028. Fixing by role, never by value: a finding is resolved by choosing the semantic token or the Prism component, not by matching the pixel or adding a suppression — Agent instructions — SRC-PRISM-UI-001 ai-resources/design.md §Working from a product Figma file _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — What the pattern provides)_
- GR-004. Threshold settings — downtime threshold (min); dispense-exceeds count; average discrepancy threshold ($); overstock lookback (days); days-until-empty; bill-acceptor days-until-full; unscheduled order threshold; unscheduled order cost ($) — `req-settings.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` — Conceptual Data Dictionary)_
- GR-012. Scope per §11; InnoDB data-at-rest encryption (or the managed service's); TLS in transit; no secrets in this schema. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — 13. Cross-cutting: audit and security)_
- GR-020. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-021. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-022. Coin Dispensers are excluded (`REQ-CI-OSA-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-03 Overstock flagging (REQ-CI-OSA-005, REQ-CI-SET-005))_
- GR-017. The widget shows the flagged device count and the top 3 worst average discrepancies. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-018. Each listed device shows device name, branch, and average discrepancy in a warning color. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-019. When no devices are flagged, the widget displays 'None flagged'. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget)_
- GR-002. `REQ-CI-DASH-007` — Dashboard — Dashboard - Overstock Analysis Widget — `req-dashboard.md` _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
