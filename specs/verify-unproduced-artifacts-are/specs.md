# Feature: Verify unproduced artifacts are reported as gaps with specific downstream handoffs
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Feature 430575, titled "Verify unproduced artifacts are reported as gaps with specific downstream handoffs", belongs to epic ASTRA-5755 ("Production Readiness Evidence and Artifact Gap Handoff"). No source-backed behavioral items.

This specification carries 4 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-004) and 7 verified Golden Repo statement(s) (GR-001 to GR-007).

## Scope

In scope: the four behavioral acceptance obligations acceptance:ASTRA-5762:1 through acceptance:ASTRA-5762:4 (gap reporting with reason, linked downstream handoff, summaries not listing gap artifacts as existing, reviewer visibility of gaps and handoffs).

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): Gap in Gaps and Handoffs. (3) The Readiness Gate can only reach Ready Recorded when every Epic A artifact it covers has evidence. No permission matrix is inferred.

## Feature Development Intent

Non-normative user-story context for story:ASTRA-5762: artifacts that cannot be produced in the current step are reported as gaps with specific downstream handoffs and are not claimed to exist. This context is not a verified behavior.

## UI Design & Interaction Contract

- • Generated summaries do not list a gap artifact as existing. _(FR-003; Source: acceptance:ASTRA-5762:3)_
- • Gaps and their handoffs are visible to reviewers alongside the generated output. _(FR-004; Source: acceptance:ASTRA-5762:4)_

## API Contract

Not specified in the source.

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-005. A gap found while reviewing is recorded in `02-requirements/assumptions-dependencies-open-questions.md`, not answered in the BRD. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

Related to this feature, not this feature's own source:
- GR-004. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded _(Source: acceptance:ASTRA-5762:1)_
- [FR2] FR-002. • Each gap has a linked downstream handoff naming the work required _(Source: acceptance:ASTRA-5762:2)_
- [FR3] FR-003. • Generated summaries do not list a gap artifact as existing _(Source: acceptance:ASTRA-5762:3)_
- [FR4] FR-004. • Gaps and their handoffs are visible to reviewers alongside the generated output _(Source: acceptance:ASTRA-5762:4)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-001. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code repository's `TEMPORARY-MEASURES.md`. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_
- GR-003. States: **Built** — it works and has its tests. **Partial** — some of it is built; the gap is named. **Not started** — nothing is built yet (at most a folder with a README). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Code repository baseline — what is already built)_
- GR-006. Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- GR-007. The gaps stay open until their owners accept the proposals (see the open-questions register). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

Related to this feature, not this feature's own source:
- GR-002. Partner tenant switcher — Lets a partner user choose an institution — — — Not started (TM-13) _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 3. Frontend)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/identity-and-access.md` (11. Identity and access (Roles stories, BAP-110, PRD §8))
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded
**Verify:** • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded.

### Scenario 2: [FR-002] • Each gap has a linked downstream handoff naming the work required
**Verify:** • Each gap has a linked downstream handoff naming the work required.

### Scenario 3: [FR-003] • Generated summaries do not list a gap artifact as existing
**Verify:** • Generated summaries do not list a gap artifact as existing.

### Scenario 4: [FR-004] • Gaps and their handoffs are visible to reviewers alongside the generated output
**Verify:** • Gaps and their handoffs are visible to reviewers alongside the generated output.

```gherkin
Feature: Verify unproduced artifacts are reported as gaps with specific downstream handoffs

  Scenario: FR-001 • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded
    Then • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded

  Scenario: FR-002 • Each gap has a linked downstream handoff naming the work required
    Then • Each gap has a linked downstream handoff naming the work required

  Scenario: FR-003 • Generated summaries do not list a gap artifact as existing
    Then • Generated summaries do not list a gap artifact as existing

  Scenario: FR-004 • Gaps and their handoffs are visible to reviewers alongside the generated output
    Then • Gaps and their handoffs are visible to reviewers alongside the generated output
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5762:1 | Scenario 1 | Verify that • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded. |
| FR-002 | acceptance:ASTRA-5762:2 | Scenario 2 | Verify that • Each gap has a linked downstream handoff naming the work required. |
| FR-003 | acceptance:ASTRA-5762:3 | Scenario 3 | Verify that • Generated summaries do not list a gap artifact as existing. |
| FR-004 | acceptance:ASTRA-5762:4 | Scenario 4 | Verify that • Gaps and their handoffs are visible to reviewers alongside the generated output. |
| GR-001..GR-007 | 7 Golden Repo statements (4 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: What constitutes a "gap report" (format, content, destination) for an unproduced artifact?
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What does "unproduced artifacts" refer to (which artifacts, produced by what process), and what verification is expected?
- SQ-002. What are the "specific downstream handoffs" for each gap, who receives them, and how are they specified?
- SQ-003. Which application types apply to this feature? Job settings list none selected.
- SQ-004. What delivery order applies? Job settings list it as unspecified.

## Source References

- feature:430575 — feature: Verify unproduced artifacts are reported as gaps with specific downstream handoffs
- story:ASTRA-5762 — story: Verify unproduced artifacts are reported as gaps with specific downstream handoffs
- acceptance:ASTRA-5762:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5762:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5762:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5762:4 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance check: 11 verdict(s) logged; changed: 2 statement(s) moved to related; 4 suggestion(s) dropped.
