# Golden Repo guidelines — As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device (feature 11625)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-004. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make a layout work. Change the layout. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-005. **Accessibility.** A keyboard path, an accessible name, and a visible focus ring are not negotiable against visual preference. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Priority order)_
- GR-011. **Empty, loading and error states are part of the composition.** A screen designed only in its happy state is unfinished. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Composition)_
- GR-018. Dashboard — not stated (source OQ-004) — Dashboard — Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) — Card, Page heading legacy; chart library and theme open (source OQ-018) — source OQ-017 _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Screens)_
- GR-019. Responsive widget grid, 1 column xs, 2 md, 3 lg Layout glue bound to `space/*` tokens; no Prism grid component exists _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` — Common page patterns, mapped)_
- GR-017. Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`). _(`cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Common page patterns stated across sections)_
- GR-015. **User story:** As a cash operations user, I can view an at-a-glance dashboard so that I can assess fleet cash status across all views at once. _(`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-001 — Dashboard - View Summary Layout)_
- GR-006. "cash operations user" (Dashboard layout) _(`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Actor wording used in user stories (source-backed))_
- GR-013. **Both themes, all four densities.** Nothing overflows, clips, or loses contrast. _(`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md` — Inspect before you deliver)_
- GR-014. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(`cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md`
- `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
