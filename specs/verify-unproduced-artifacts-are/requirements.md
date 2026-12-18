## Functional Acceptance Criteria

**Open Questions**
- [R1] acceptance:ASTRA-5762:1: • An artifact that cannot be produced in the current step appears as an explicit gap with the reason recorded _(FR-001)_
- [R2] acceptance:ASTRA-5762:2: • Each gap has a linked downstream handoff naming the work required _(FR-002)_
- [R3] acceptance:ASTRA-5762:3: • Generated summaries do not list a gap artifact as existing _(FR-003)_
- [R4] acceptance:ASTRA-5762:4: • Gaps and their handoffs are visible to reviewers alongside the generated output _(FR-004)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

Not specified in the source.

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R5] feature:430575 — Feature "Verify unproduced artifacts are reported as gaps with specific downstream handoffs" (state: New). Selected work item IDs: 430566, 430567, 430568, 430575. Source epic: 430568 "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755).

- [R6] acceptance:ASTRA-5762:1, acceptance:ASTRA-5762:2, acceptance:ASTRA-5762:3, acceptance:ASTRA-5762:4 trace to parent story:ASTRA-5762 (story ID 430575) and , "Verify unproduced artifacts are reported as gaps with specific downstream handoffs".

## Assumptions

Not specified in the source.

## Notes

- [R7] Narrative from the story description and design prompt is non-normative context and is not promoted to requirements.
- [R8] Reference-only and structural-context acceptance points: none for this feature.

## Golden Repo Statements

- [R9] GR-001. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code repository's `TEMPORARY-MEASURES.md`. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_
- [R10] GR-003. States: **Built** — it works and has its tests. **Partial** — some of it is built; the gap is named. **Not started** — nothing is built yet (at most a folder with a README). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Code repository baseline — what is already built)_
- [R11] GR-005. A gap found while reviewing is recorded in `02-requirements/assumptions-dependencies-open-questions.md`, not answered in the BRD. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R12] GR-006. Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- [R13] GR-007. The gaps stay open until their owners accept the proposals (see the open-questions register). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

Related to this feature, not this feature's own source:
- [R14] GR-002. Partner tenant switcher — Lets a partner user choose an institution — — — Not started (TM-13) _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 3. Frontend)_
- [R15] GR-004. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

Decision checklist:
- [R16] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R17] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R18] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R19] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- [R20] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R21] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R22] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R23] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R24] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R25] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R26] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R27] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R28] `products/cash-intelligence/architecture/identity-and-access.md` (11. Identity and access (Roles stories, BAP-110, PRD §8))
- [R29] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R30] `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- [R31] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R32] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R33] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Decisions needed before coding (not blocking):
- [R34] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R35] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R36] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R37] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R38] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R39] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R40] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R41] SQ-001. Which artifacts are considered "unproduced" for this feature, and what defines an artifact as unproduced?
- [R42] SQ-002. What form must a reported gap take (fields, wording, severity), and where must it be reported?
- [R43] SQ-003. What counts as a "specific downstream handoff" and which downstream consumers or work items does each gap hand off to?
- [R44] SQ-004. Which behavioral acceptance criteria apply to reporting unproduced artifacts as gaps with a specific downstream handoff? None are supplied for story:ASTRA-5762.
- [R45] SQ-005. Confirm whether the gap and handoff fields shown in the design prompt (Artifact Missing, Reason Not Produced In This Step, Status; Downstream Owner, Target Step or Work Item, Information Needed, Status) are required or illustrative.
- [R46] SQ-006. Are any API or integration behaviors required to surface gaps and handoffs to reviewers?
