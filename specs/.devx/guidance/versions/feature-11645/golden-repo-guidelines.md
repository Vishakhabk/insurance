# Golden Repo guidelines — As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total (feature 11645)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-003. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-005. `Popover` / `Hover Card` — `Tooltip` — Nothing focusable may live in a Tooltip: it vanishes on blur _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Choosing between components)_
- GR-006. Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label, Tooltip _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md` — Shipped and matching the Figma contract (9))_
- GR-007. Status is never colour alone. Every tone ships a second signal: an icon, a glyph, a border-weight change, or a check. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — State and interaction)_
- GR-008. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-009. A label, a heading, a button, a message, a tooltip, a description is ordinary language, so only the first word and any proper nouns are capitalised. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism naming and casing)_
- GR-002. Merging applies to charts, denomination tables, CSV exports and the audit report. _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-12 Coin Dispenser handling (REQ-CI-CDI-005, -007, REQ-CI-HEOD-008, REQ-CI-OSA-001, REQ…)_
- GR-010. Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-011. Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`). _(`cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` — Cash and denominations)_
- GR-004. P4 — **Counts are truth, amounts are derived.** Denomination detail stores counts and a `denomination_id`; amounts are persisted computed columns. Where a source gives amounts (CO tenants with `Cash_Mode = Amount`), counts are amount ÷ face value, rounded, with the residual kept in `amount_residual`; `Bill_Count` tenants already give counts. Money is `DECIMAL(19,4)` — NFR "exact money"; C18; `research/82` S-N4, S-N22 _(`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- GR-015. The view displays a stacked bar chart where each segment represents a denomination in dollar value. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-016. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-017. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01). _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-018. The legend shows only denominations present in the current data. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart)_
- GR-013. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_
- GR-014. The tooltip displays a summed Total for that bar. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md` — REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
