# Feature: As a cash operations user, I want the Cash order management widget to open its detail page at /forecasting so that I can manage cash orders
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature covers navigation from the Cash order management widget on the Dashboard to its detail page at /forecasting. The normative obligation is stated once under Functional Requirements.

This specification carries 1 behavioral requirement(s) from the backlog acceptance criteria (FR-001) and 14 verified Golden Repo statement(s) (GR-001 to GR-014).

## Scope

In scope: the single behavioral obligation listed in Functional Requirements (acceptance:AWSQA18122-10:1).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Cash operations user.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-005. **Service Provider** — Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. — Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_

## Feature Development Intent

Non-normative user-story context from the title: the Cash order management widget should open its detail page at /forecasting so that the user can manage cash orders. No behavioral acceptance supports further intent.

## UI Design & Interaction Contract

The only source-backed UI interaction is the widget click navigation, stated once in Functional Requirements (acceptance:AWSQA18122-10:1).
- • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting. _(FR-001; Source: acceptance:AWSQA18122-10:1)_

From the Golden Repo:
- GR-008. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_

Related to this feature, not this feature's own source:
- GR-010. The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_
- GR-011. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_

## API Contract

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-007. The Golden Repo OpenAPI describes a POST /cash-orders/recommendations operation (createOrderRecommendation) for Cash Order Management; this is an order-recommendation operation, not a navigation operation for the widget route, and is not in the blueprint. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-001. `REQ-CI-DASH-002` — Dashboard — Dashboard - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-002. `REQ-CI-DASH-006` — Dashboard — Dashboard - Cash Order Management Widget — `req-dashboard.md` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-009. The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page. _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` — Cash Intelligence — Product Overview)_

Related to this feature, not this feature's own source:
- GR-003. `REQ-CI-COM-002` — Cash Order Management — Cash Order Management - Drill-Down & Search — `req-cash-order-management.md` _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- GR-004. **User** — All analytics pages. Cannot access the Admin section or Settings. — Analytics scoped to assigned branches/sites; not model-scoped. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — Access-control roles (source-backed, REQ-CI-ROLE-001–004))_
- GR-006. "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting _(Source: acceptance:AWSQA18122-10:1)_
  - GR-012. Cash order management to /forecasting _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widget navigation routes are:)_
  - GR-013. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
  - GR-014. Each widget is a single clickable action area. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Introduction)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-13 Usage outliers (`REQ-CI-AUSE-006`, `REQ-CI-DASH-009`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting
**Verify:** • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting.

```gherkin
Feature: As a cash operations user, I want the Cash order management widget to open its detail page at /forecasting so that I can manage cash orders

  Scenario: FR-001 • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting
    Then • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-10:1 | Scenario 1 | Verify that • Clicking the Cash order management widget on the Dashboard navigates the user to /forecasting. |
| GR-001..GR-014 | 14 Golden Repo statements (8 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations and entities, if any, does the detail page rely on?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may use the widget and detail page? The title names only a "cash operations user"; confirm the role mapping (Admin, User, Service Provider) and branch/site scoping.
- Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Does the Cash order management widget's click behavior have any detail beyond navigating to /forecasting (for example, loading states or error handling)? The owned acceptance does not specify any.
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Should the widget navigate on click of the whole widget surface, or only on a specific control within it (e.g., a title or link)?
- SQ-002. Should navigation to /forecasting open in the same browser tab or a new tab?
- SQ-003. What should happen if /forecasting fails to load or the user lacks access?

## Source References

- feature:11629 — feature: As a cash operations user, I want the Cash order management widget to open its detail page at /forecasting so that I can manage cash orders
- story:AWSQA18122-10 — story: As a cash operations user, I want the Cash order management widget to open its detail page at /forecasting so that I can manage cash orders
- acceptance:AWSQA18122-10:1 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 16 verdict(s) logged; changed: 3 statement(s) moved to related; 3 resolved question(s) reopened; 3 suggestion(s) dropped.
