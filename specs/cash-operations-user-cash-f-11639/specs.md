# Feature: As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

The Cash order management widget includes an 'Acceptor emptying' section so a cash operations user can see which ATMs are nearing bill acceptor capacity and schedule emptying. User-story context (non-normative): As a cash operations user, I want the widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying. Normative behavior is in Functional Requirements.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-002, NFR-001 to NFR-002) and 20 verified Golden Repo statement(s) (GR-001 to GR-020).

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

Primary story actor named in the feature title: cash operations user. This persona does not establish any permissions or behaviors; no behavioral acceptance supports a permission model. No other source-backed items.

## Feature Development Intent

User-story context (non-normative): list ATMs whose bill acceptor is nearly full in the Cash order management widget so the user can schedule emptying. No behavioral acceptance is attached.

## UI Design & Interaction Contract

UI behavior is limited to the display obligations in Functional Requirements (acceptance:AWSQA18122-20:1 through acceptance:AWSQA18122-20:4). No other UI layout, interaction, loading or error-state requirements are source-backed.
- • Each entry shows device name, branch and either days until full or 'Full now'. _(FR-001; Source: acceptance:AWSQA18122-20:2)_
- • When no devices qualify, the section displays 'None urgent'. _(FR-002; Source: acceptance:AWSQA18122-20:4)_
- • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity. _(NFR-001; Source: acceptance:AWSQA18122-20:1)_
- • An ATM already at capacity shows 'Full now'. _(NFR-002; Source: acceptance:AWSQA18122-20:3)_

From the Golden Repo:
- GR-008. Cash order management — `/forecasting` — Cash Order Management — ATMs and TCRs _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Dashboard widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-010. All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts or motion. _(Golden Repo requirement: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md` — UI layer: Prism 2.0 (release 3.0.0; for Cash Intelligence, the template's vendored copy u…)_
- GR-018. Cash order management — `/forecasting` _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Routes stated (REQ-CI-DASH-002))_
- GR-019. Each widget displays an icon, a title, and a divider above its content. _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — 2. Widgets are arranged in a responsive grid:)_

Related to this feature, not this feature's own source:
- GR-012. Each listed device shows device name, branch, and the relevant metric. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- GR-013. When a section has no urgent devices, it displays 'None urgent'. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_

## API Contract

From the Golden Repo:
- GR-001. The Cash Order Management levels endpoint serves an 'atm-acceptor' panel (path parameter panel enum: atm-cash, branch-cash, atm-acceptor) that lists bill acceptor status rows. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-009. The summary endpoint returns acceptorsFillingSoon (ATMs projected to fill within the days-until-full threshold), which is null in R1 because there is no acceptor fill source. _(Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-002. Acceptor panel default sort is most urgent first by daysUntilFull; the default is proposed, not named in requirements. _(Golden Repo proposed, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-005. Bill acceptor status (BAP-69) — days until full = (capacity − acceptor notes) ÷ forecast deposit notes/day. **Not computed for ATMs in R1**: acceptor fill has no source (§7.1, §16 Q16) _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- GR-014. ATM Bill Acceptor Status: ATMs projected to reach bill acceptor capacity within the days-until-full threshold (default 3 days). _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_
- GR-016. Bill acceptor days-until-full threshold — 3 days — Cash Order Management _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_

Related to this feature, not this feature's own source:
- GR-011. The 'Acceptor emptying' section lists the top 3 ATMs projected to reach bill acceptor capacity, showing days until full (or 'Full now'). _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_
- GR-017. A slider sets the bill acceptor days-until-full threshold, ranging 1 to 10. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-006 — Settings - Cash Order Thresholds)_
- GR-020. A table lists ATMs projected to reach bill acceptor capacity within the configurable days-until-full threshold. _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md` — REQ-CI-COM-005 — Cash Order Management - ATM Bill Acceptor Status)_

## Data Model & Validation

From the Golden Repo:
- GR-004. No deposit line is written for ATMs, and ATM days-until-full is not computed unless a real source is found (§16 Q16). _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58))_
- GR-006. device_projection.projected_full_date, days_until_full (ATM) — N — No ATM acceptor-fill source _(Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

Related to this feature, not this feature's own source:
- GR-003. The atm-acceptor panel exposes sortable fields device, region, branch, notes, daysUntilFull; the endpoint reads cash.device_projection and cash.device_inventory_current. _(related, not this feature's source; Golden Repo approved design, confirm: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management)_
- GR-007. device_inventory_current_line (ATM acceptor notes) — N — No source: CO records no deposit-bin removal. No line is written _(related, not this feature's source; Golden Repo requirement: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash)_

## Functional Requirements

- [FR1] FR-001. • Each entry shows device name, branch and either days until full or 'Full now'. _(Source: acceptance:AWSQA18122-20:2)_
- [FR2] FR-002. • When no devices qualify, the section displays 'None urgent'. _(Source: acceptance:AWSQA18122-20:4)_

## Non-Functional Requirements

- NFR-001. • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity. _(Source: acceptance:AWSQA18122-20:1)_
- NFR-002. • An ATM already at capacity shows 'Full now'. _(Source: acceptance:AWSQA18122-20:3)_
  - GR-015. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now". _(Golden Repo requirement: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` — BR-05 Cash Order Management flagging (REQ-CI-COM-001, -003, -004, -005, REQ-CI-SET-006))_

## Applicable Engineering Guidance

Verified Golden Repo statements for this feature are listed in the sections they belong to.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md` (Requirements Index); `cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` (Access-Control and Security-Relevant Requirements (extract)).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `cash-intelligence-golden-repo/astra.yaml` (Human-readable context-selection convention only. Current Astra does not execute this file.)
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (Project Charter (draft))
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md` (Source Intake Status)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md` (Business Context)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Personas and Roles > Profile attributes (source-backed, `REQ-CI-PROF-001`))
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` (1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label: > REQ-CI-ARH-005 — ATM Cash Replenish History - Flagged ATMs Table)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` (Prism UI-Layer Map — Cash Intelligence Screens > Worked example: ATM cash replenish history)
- `cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md` (Domain Model > Device types named in the source)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` (Business Rules > BR-10 Cash rebalancing recommendation (`REQ-CI-BCP-006`))

## Acceptance Scenarios

### Scenario 1: [FR-001] • Each entry shows device name, branch and either days until full or 'Full now'
**Verify:** • Each entry shows device name, branch and either days until full or 'Full now'.

### Scenario 2: [FR-002] • When no devices qualify, the section displays 'None urgent'
**Verify:** • When no devices qualify, the section displays 'None urgent'.

### Scenario 3: [NFR-001] • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity
**Verify:** • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity.

### Scenario 4: [NFR-002] • An ATM already at capacity shows 'Full now'
**Verify:** • An ATM already at capacity shows 'Full now'.

```gherkin
Feature: As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying

  Scenario: FR-001 • Each entry shows device name, branch and either days until full or 'Full now'
    Then • Each entry shows device name, branch and either days until full or 'Full now'

  Scenario: FR-002 • When no devices qualify, the section displays 'None urgent'
    Then • When no devices qualify, the section displays 'None urgent'

  Scenario: NFR-001 • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity
    Then • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity

  Scenario: NFR-002 • An ATM already at capacity shows 'Full now'
    Then • An ATM already at capacity shows 'Full now'
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:AWSQA18122-20:2 | Scenario 1 | Verify that • Each entry shows device name, branch and either days until full or 'Full now'. |
| FR-002 | acceptance:AWSQA18122-20:4 | Scenario 2 | Verify that • When no devices qualify, the section displays 'None urgent'. |
| NFR-001 | acceptance:AWSQA18122-20:1 | Scenario 3 | Verify that • The 'Acceptor emptying' section lists up to the top 3 ATMs projected to reach bill acceptor capacity. |
| NFR-002 | acceptance:AWSQA18122-20:3 | Scenario 4 | Verify that • An ATM already at capacity shows 'Full now'. |
| GR-001..GR-020 | 20 Golden Repo statements (12 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Conflict: The story requires listing ATMs with days until full, or 'Full now', but and state that ATM acceptor fill has no source and ATM days_until_full is not computed, so the feature's displayed content cannot be produced from the described data. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Cash Order Management; `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md` — cash; `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` — 7.1 Current inventory (BAP-16, BAP-58); `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md` — 9.2 What reads forecasts)_
- OQ-002. [BLOCKING] Conflict: The widget must show days until full for ATMs, but the api-contract guidance states daysUntilFull stays null for ATMs (open question Q16), so the data the service provides cannot yet produce the figure the widget must display. _(Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract; `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations and entities provide this list?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which roles may see this list, and is any scoping (for example by branch or site) required?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: Confirm the exact 'None urgent' empty-state behavior and whether it is required.
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it). Suggested wording: What data and which fields are shown for each listed ATM, and how is the list ordered and scoped? / Confirm that the section lists exactly the top three ATMs and the ordering rule among them.

Suggested questions (unverified, not blocking):
- SQ-001. Confirm the urgency threshold that determines which ATMs are 'nearly full' and what qualifies an ATM as 'Full now' versus listed with days until full.
- SQ-002. What loading, empty and error behaviors apply to the list?
- SQ-003. What is the source of ATM bill acceptor fill / notes data? Guidance states ATM acceptor fill has no source in R1 and ATM days-until-full is not computed, which conflicts with the story narrative of showing days until full or 'Full now' per ATM.

## Source References

- feature:11639 — feature: As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying
- story:AWSQA18122-20 — story: As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying
- acceptance:AWSQA18122-20:1 — normative backlog acceptance obligation
- acceptance:AWSQA18122-20:2 — normative backlog acceptance obligation
- acceptance:AWSQA18122-20:3 — normative backlog acceptance obligation
- acceptance:AWSQA18122-20:4 — normative backlog acceptance obligation
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md`
- Selected guidance: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 17 verdict(s) logged; changed: 1 settled decision(s) reopened; 1 suggestion(s) dropped.
