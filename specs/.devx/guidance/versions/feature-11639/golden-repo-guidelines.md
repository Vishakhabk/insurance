# Golden Repo guidelines — As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying (feature 11639)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-008. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-010. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-018. Cash order management — `/forecasting` _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-019. Each widget displays an icon, a title, and a divider above its content. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_
- GR-001. The Cash Order Management levels endpoint serves an 'atm-acceptor' panel (path parameter panel enum: atm-cash, branch-cash, atm-acceptor) that lists bill acceptor status rows. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-009. The summary endpoint returns acceptorsFillingSoon (ATMs projected to fill within the days-until-full threshold), which is null in R1 because there is no acceptor fill source. _(approved design, confirm; `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-002. Acceptor panel default sort is most urgent first by daysUntilFull; the default is proposed, not named in requirements. _(`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-005. Bill acceptor status (BAP-69) — days until full = (capacity − acceptor notes) ÷ forecast deposit notes/day. **Not computed for ATMs in R1**: acceptor fill has no source (§7.1, §16 Q16) _(`cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- GR-014. ATM Bill Acceptor Status: ATMs projected to reach bill acceptor capacity within the days-until-full threshold (default 3 days). _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- GR-016. Bill acceptor days-until-full threshold — 3 days — Cash Order Management _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-004. No deposit line is written for ATMs, and ATM days-until-full is not computed unless a real source is found (§16 Q16). _(`cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-006. device_projection.projected_full_date, days_until_full (ATM) — N — No ATM acceptor-fill source _(`cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_
- GR-015. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now". _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
