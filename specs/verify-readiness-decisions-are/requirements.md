## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:ASTRA-5761:1: • Attempting to record readiness with no evidence is rejected and reported as a gap _(FR-001)_
- [R2] acceptance:ASTRA-5761:2: • Attempting to record readiness with evidence but no accountable approver is rejected _(FR-002)_
- [R3] acceptance:ASTRA-5761:3: • Recording readiness with agreed evidence, dispositions and a named approver succeeds and stores approver, decision and date _(FR-003)_
- [R4] acceptance:ASTRA-5761:4: • A BRD-complete statement is blocked when evidence or dispositions are missing _(FR-004)_
- [R5] acceptance:ASTRA-5761:5: • A readiness decision with an unverifiable approver authority is treated as not granted _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] feature:430574 — Feature "Verify readiness decisions are gated on agreed evidence and accountable approval" (State: New). Source epic: ASTRA-5755 "Production Readiness Evidence and Artifact Gap Handoff" (work item 430568). Selected work item IDs: 430566, 430567, 430568, 430574.
Reference-only acceptance source points: none. Structural context acceptance source points: none.

- [R7] Non-normative story context: the story title and description state an intent to verify that no production readiness or BRD completeness claim is made without agreed acceptance evidence, agreed dispositions and an accountable approver, and that the gate fails closed. This is narrative context only and is not treated as an acceptance obligation.

- [R8] acceptance:ASTRA-5761:1 — parent story:ASTRA-5761 (Story ID 430574), behavioral obligation
- [R9] acceptance:ASTRA-5761:2 — parent story:ASTRA-5761 (Story ID 430574), behavioral obligation
- [R10] acceptance:ASTRA-5761:3 — parent story:ASTRA-5761 (Story ID 430574), behavioral obligation
- [R11] acceptance:ASTRA-5761:4 — parent story:ASTRA-5761 (Story ID 430574), behavioral obligation
- [R12] acceptance:ASTRA-5761:5 — parent story:ASTRA-5761 (Story ID 430574), behavioral obligation

## Assumptions

Not specified in the source.

## Notes

- [R13] The feature description and regeneration feedback in the source are empty; only the feature title is available as narrative context (non-normative).
- [R14] Golden Repo guidance supplied for this job concerns Cash Intelligence architecture and is reference material only; it establishes no requirements for this feature and is not restated here.

## Golden Repo Statements

- [R15] GR-001. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R16] GR-002. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R17] GR-003. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- [R18] GR-004. Area Product Owner (one or more) Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. With no area owner, the Lead Product Owner covers the area _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- [R19] GR-005. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_

Decision checklist:
- [R20] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R21] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R22] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R23] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions).
- [R24] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R25] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R26] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R27] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R28] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R29] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R30] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R31] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R32] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Settings (Admin only))
- [R33] `products/cash-intelligence/architecture/identity-and-access.md` (11. Identity and access (Roles stories, BAP-110, PRD §8))
- [R34] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R35] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R36] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Decisions needed before coding (not blocking):
- [R37] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R38] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R39] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R40] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R41] Decision needed: Loading and error states (no verified Golden Repo statement settles it). Suggested wording: Which endpoints or integrations, if any, record readiness decisions, and what are their request, response and error behaviors?
- [R42] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R43] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R44] SQ-001. What evidence is "agreed" for a readiness decision, and who agrees it?
- [R45] SQ-002. Who is the accountable approver of a readiness decision, and what happens when approval is missing or evidence is incomplete?
- [R46] SQ-003. Which conditions must be met before a Ready Recorded outcome is allowed? This is not stated as a behavioral acceptance obligation.
- [R47] SQ-004. Is the Design Prompt screen description intended to be normative UI acceptance? It is not listed as a behavioral acceptance obligation.
- [R48] SQ-005. How is approver authority verified, and what is the approver roster? The story context treats this as an unproduced artifact rather than a defined obligation.
- [R49] SQ-006. How is an approver's authority verified, and what constitutes "unverifiable" authority?
- [R50] SQ-007. What constitutes "agreed evidence" and "dispositions", and who agrees them?
- [R51] SQ-008. What is the "BRD-complete statement", and where is it produced or surfaced?
