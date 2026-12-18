# Feature: Verify readiness decisions are gated on agreed evidence and accountable approval
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature gates readiness decisions on agreed evidence and accountable approval. The behavior is defined entirely by the five behavioral acceptance obligations listed under Functional Requirements. No further narrative context is asserted as verified fact.

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 5 verified Golden Repo statement(s) (GR-001 to GR-005).

## Scope

In scope: the behavioral obligations acceptance:ASTRA-5761:1 through acceptance:ASTRA-5761:5, as stated in Functional Requirements.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): Gap in Gaps and Handoffs. (3) The Readiness Gate can only reach Ready Recorded when every Epic A artifact it covers has evidence. No permission matrix is inferred.

## Feature Development Intent

Non-normative story context: the story intends to verify that production-readiness or BRD-completeness statements are only made when agreed acceptance evidence, agreed dispositions and an accountable approver exist, and that the gate fails closed. This is user-story context, not a verified behavior.

## UI Design & Interaction Contract

Not specified in the source.

## API Contract

Not specified in the source.

## Business Logic & Rules

Business rules are defined by the obligations stated once in Functional Requirements (acceptance:ASTRA-5761:1 through acceptance:ASTRA-5761:5). No additional source-backed rules.

From the Golden Repo:
- GR-001. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-002. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-005. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • Attempting to record readiness with no evidence is rejected and reported as a gap _(Source: acceptance:ASTRA-5761:1)_
- [FR2] FR-002. • Attempting to record readiness with evidence but no accountable approver is rejected _(Source: acceptance:ASTRA-5761:2)_
- [FR3] FR-003. • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date _(Source: acceptance:ASTRA-5761:3)_
- [FR4] FR-004. • A BRD-complete statement is blocked when evidence or dispositions are missing _(Source: acceptance:ASTRA-5761:4)_
- [FR5] FR-005. • A readiness decision with an unverifiable approver authority is treated as not granted _(Source: acceptance:ASTRA-5761:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-003. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- GR-004. Area Product Owner (one or more) Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. With no area owner, the Lead Product Owner covers the area _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- `products/cash-intelligence/architecture/identity-and-access.md` (11. Identity and access (Roles stories, BAP-110, PRD §8))
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Attempting to record readiness with no evidence is rejected and reported as a gap
**Verify:** • Attempting to record readiness with no evidence is rejected and reported as a gap.

### Scenario 2: [FR-002] • Attempting to record readiness with evidence but no accountable approver is rejected
**Verify:** • Attempting to record readiness with evidence but no accountable approver is rejected.

### Scenario 3: [FR-003] • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date
**Verify:** • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date.

### Scenario 4: [FR-004] • A BRD-complete statement is blocked when evidence or dispositions are missing
**Verify:** • A BRD-complete statement is blocked when evidence or dispositions are missing.

### Scenario 5: [FR-005] • A readiness decision with an unverifiable approver authority is treated as not granted
**Verify:** • A readiness decision with an unverifiable approver authority is treated as not granted.

```gherkin
Feature: Verify readiness decisions are gated on agreed evidence and accountable approval

  Scenario: FR-001 • Attempting to record readiness with no evidence is rejected and reported as a gap
    Then • Attempting to record readiness with no evidence is rejected and reported as a gap

  Scenario: FR-002 • Attempting to record readiness with evidence but no accountable approver is rejected
    Then • Attempting to record readiness with evidence but no accountable approver is rejected

  Scenario: FR-003 • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date
    Then • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date

  Scenario: FR-004 • A BRD-complete statement is blocked when evidence or dispositions are missing
    Then • A BRD-complete statement is blocked when evidence or dispositions are missing

  Scenario: FR-005 • A readiness decision with an unverifiable approver authority is treated as not granted
    Then • A readiness decision with an unverifiable approver authority is treated as not granted
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5761:1 | Scenario 1 | Verify that • Attempting to record readiness with no evidence is rejected and reported as a gap. |
| FR-002 | acceptance:ASTRA-5761:2 | Scenario 2 | Verify that • Attempting to record readiness with evidence but no accountable approver is rejected. |
| FR-003 | acceptance:ASTRA-5761:3 | Scenario 3 | Verify that • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date. |
| FR-004 | acceptance:ASTRA-5761:4 | Scenario 4 | Verify that • A BRD-complete statement is blocked when evidence or dispositions are missing. |
| FR-005 | acceptance:ASTRA-5761:5 | Scenario 5 | Verify that • A readiness decision with an unverifiable approver authority is treated as not granted. |
| GR-001..GR-005 | 5 Golden Repo statements (1 document) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it). Suggested wording: What are the agreed dispositions for open items, and who owns them?
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Who are the accountable approver roles, and how is approver authority verified (fail-closed)? / Which roles may access the Delivery Governance / Readiness Gate screens?
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What agreed acceptance evidence types qualify for the readiness gate, and who agrees them?
- SQ-002. What entities and fields store approver, decision and date, and what validation applies?
- SQ-003. What exact conditions render the gate outcome as NOT READY versus READY RECORDED?
- SQ-004. What application types apply to this feature (none were selected in job settings)?
- SQ-005. What counts as "agreed evidence" and "dispositions", and how is approver authority verified? The acceptance text leaves the verification mechanism unspecified.

## Source References

- feature:430574 — feature: Verify readiness decisions are gated on agreed evidence and accountable approval
- story:ASTRA-5761 — story: Verify readiness decisions are gated on agreed evidence and accountable approval
- acceptance:ASTRA-5761:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5761:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5761:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5761:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5761:5 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 11 verdict(s) logged; changed: 6 suggestion(s) dropped.
