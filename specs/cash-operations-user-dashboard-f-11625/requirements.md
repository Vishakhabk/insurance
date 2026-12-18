## Functional Acceptance Criteria

**Non-normative context (user-story goal, not an acceptance criterion):** a cash operations user wants dashboard widgets to rearrange to the user's screen size so that they can be read on any device.

Each behavioral acceptance obligation below is stated once, with its source-point ID and the exact obligation text.

- [R1] acceptance:AWSQA18122-6:1: • On mobile screens the widgets are arranged in a single column _(FR-001)_
- [R2] acceptance:AWSQA18122-6:2: • On medium screens the widgets are arranged in two columns _(FR-002)_
- [R3] acceptance:AWSQA18122-6:3: • On large screens the widgets are arranged in three columns _(FR-003)_
- [R4] acceptance:AWSQA18122-6:4: • All seven widgets remain visible and reachable at every screen size _(FR-004)_
- [R5] acceptance:AWSQA18122-6:5: • Resizing the window moves the layout between the column counts without losing any widget _(FR-005)_

**Open Questions**

## UI Acceptance Criteria

Non-normative story context (story:AWSQA18122-6): the cash operations user wants the seven dashboard widgets arranged in a responsive grid that adapts to screen size so the dashboard can be read on any device.

No additional source-backed items beyond the layout obligations stated once under Functional Acceptance Criteria (acceptance:AWSQA18122-6:1 through acceptance:AWSQA18122-6:5). Accessibility context for these layouts is recorded once under Traceability / Source References (acceptance:AWSQA18122-6:6).

**Open Questions**

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

Not specified in the source.

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R6] feature:11625 — Feature: "As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device." Parent epic: 11620 (Cash Intelligence Dashboard and Widget Navigation, AWSQA18122-1). The feature has an empty description and no behavioral acceptance:* obligations; it is covered here as source context only.
- [R7] Behavioral acceptance source-point IDs: none.
- [R8] Reference-only acceptance source-point IDs: none.
- [R9] Structural context acceptance source-point IDs: none.

Owned source points: acceptance:AWSQA18122-6:1, acceptance:AWSQA18122-6:2, acceptance:AWSQA18122-6:3, acceptance:AWSQA18122-6:4, acceptance:AWSQA18122-6:5, acceptance:AWSQA18122-6:6. Parent story: story:AWSQA18122-6.

Source References:

## Assumptions

- [R10] No behavior beyond the feature title is assumed; all unresolved details are recorded as Open Questions.
- [R11] Confirm whether this story/feature technical consideration is required: No source-backed items. The story's technical considerations (layout accessible and usable at every breakpoint, following platform accessibility guidance) are not behavioral acceptance obligations and are not asserted here as requirements.

## Notes

- [R12] Non-normative context: the feature's narrative describes a cash operations user wanting dashboard widgets to rearrange to screen size so they can be read on any device. This is context only; the normative obligations are the behavioral acceptance items under Functional Acceptance Criteria.
- [R13] Source context acceptance:AWSQA18122-6:6: Layout must remain accessible and usable at every breakpoint, following the platform accessibility guidance.

## Golden Repo Statements

- [R14] GR-004. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- [R15] GR-005. **Accessibility.** A keyboard path, an accessible name, and a visible focus ring are not negotiable against visual preference. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- [R16] GR-006. "cash operations user" (Dashboard layout) _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- [R17] GR-011. **Empty, loading and error states are part of the composition.** A screen designed only in its happy state is unfinished. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Composition)_
- [R18] GR-013. **Both themes, all four densities.** Nothing overflows, clips, or loses contrast. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Inspect before you deliver)_
- [R19] GR-014. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- [R20] GR-015. **User story:** As a cash operations user, I can view an at-a-glance dashboard so that I can assess fleet cash status across all views at once. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- [R21] GR-017. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- [R22] GR-018. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- [R23] GR-019. Responsive widget grid, 1 column xs, 2 md, 3 lg Layout glue bound to `space/*` tokens; no Prism grid component exists _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Common page patterns, mapped)_

Related to this feature, not this feature's own source:
- [R24] GR-001. **Background.** The Cash Intelligence prototype (cash-analytics) presents a Dashboard composed of seven clickable summary widgets. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` — Business Context)_
- [R25] GR-002. The reference API describes GET /dashboard/widgets/{widget}, with the widget path parameter limited to seven values (current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage), and states that the page calls the seven widgets in parallel. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_
- [R26] GR-003. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R27] GR-007. The reference API's DashboardWidget schema lists three rows for most widgets and five for the Device Usage widget (maxItems 5). _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Live updates)_
- [R28] GR-008. Current device inventory — `/inventory` — Current Device Inventory — ATMs and TCRs; Coin Dispensers rolled into linked TCR _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- [R29] GR-009. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- [R30] GR-010. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md` — 15. MySQL implementation patterns (decision B))_
- [R31] GR-012. **Tables are full-bleed within their container, never truncated.** If a table does not fit, remove columns deliberately or let it scroll in its own region. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Composition)_
- [R32] GR-016. 1 column on mobile (xs); 2 columns on medium screens (md); 3 columns on large screens (lg); The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Decision checklist:
- [R33] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Role mapping: **Decision needed** (GR-015 state part of it, but a BLOCKING question in this category is open).
- [R37] Loading and error states: settled by GR-011.
- [R38] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R39] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R40] `cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md` (14. Physical design, volumes and retention)
- [R41] `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- [R42] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- [R43] `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- [R44] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- [R45] `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R46] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (Default Threshold Settings)
- [R47] `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label: > REQ-CI-ARH-006 — ATM Cash Replenish History - Sort Flagged Table)
- [R48] `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)

Golden Repo questions, conflicts and decisions:
- [R49] [BLOCKING] Question: Whether the "cash operations user" label is a distinct role or a descriptive label for Admin/User is not stated (source OQ-012).
- [R50] [BLOCKING] Question: Open question source OQ-021: whether WCAG 2.2 AA is the Cash Intelligence accessibility requirement is undecided, which bears on the structural accessibility context at every breakpoint.

Decisions needed before coding (not blocking):
- [R51] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R52] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R53] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R54] Decision needed: Role mapping (GR-015 state part of it, but a BLOCKING question in this category is open).
- [R55] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R56] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R57] SQ-001. What specific rearrangement behavior is required (for example, breakpoints, column counts, widget ordering or stacking, and which widgets are affected)?
- [R58] SQ-002. The story's Key Functionality bullets (1 column on mobile screens, 2 columns on medium screens, 3 columns on large screens) are not listed as behavioral acceptance obligations. Confirm whether they are intended as normative acceptance criteria.
- [R59] SQ-003. Which screen sizes and devices must the dashboard layout support, and what measurable behavior defines "readable"?
- [R60] SQ-004. Confirm the intended behavior when the grid does not divide evenly (for example, seven widgets in 2 or 3 columns) — widget ordering and placement are not specified.
- [R61] SQ-005. Are there accessibility or browser/device support targets for the responsive dashboard layout?
- [R62] SQ-006. Confirm whether the accessibility and usability statement in the story's technical considerations is a normative requirement, and which platform accessibility guidance and conformance level apply.
- [R63] SQ-007. OQ-013 — The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? — REQ-CI-DASH-001 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
- [R64] SQ-008. OQ-017 — Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; 03-design-architecture/prism-ui-layer-map.md is a proposal awaiting the Lead Product Owner and the product design owner. — REQ-CI-DASH-001/002, every page area; ARC-KIN-CI-004 _(Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_
