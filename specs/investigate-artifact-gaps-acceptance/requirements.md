## Functional Acceptance Criteria

Non-normative context: the feature title is "Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs" (feature:430578), under source epic 430568 "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755). The title describes an investigation and handoff-definition intent only; it does not establish verified behavior.

Each criterion below is a behavioral acceptance obligation, reproduced once with its source ID.

- [R1] acceptance:ASTRA-5765:1: • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap _(FR-001)_
- [R2] acceptance:ASTRA-5765:2: • Each identified gap names a specific downstream owner and target step or work item for handoff _(NFR-001)_
- [R3] acceptance:ASTRA-5765:3: • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require _(FR-002)_
- [R4] acceptance:ASTRA-5765:4: • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made _(FR-003)_
- [R5] acceptance:ASTRA-5765:5: • No artifact is described as existing unless it has actually been produced _(FR-004)_
- [R6] acceptance:ASTRA-5765:6: • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly _(FR-005)_

**Open Questions**

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

**Open Questions**

## Traceability

- [R7] feature:430578: Feature "Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs" (state: New). Selection root ID: 430578. Selected work item IDs: 430566, 430567, 430568, 430578. Source epic: 430568, "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755).
- [R8] Reference-only and structural-context acceptance source points: none.
- [R9] Blueprint contracts: no apiOperations and no entities extracted for this feature.

- [R10] Non-normative story context (not requirements): the spike inventories expected delivery-model artifacts, identifies gaps that cannot be produced in the current generation step, proposes a downstream owner/target step/information needed per gap, and identifies evidence types, approver roles and dispositions. It produces recommendations only and does not claim any artifact exists. Producing the missing artifacts and approving production readiness are out of scope.
- [R11] Findings are intended to feed the existing readiness-gate task and gap-handoff task.

| Source point | Parent | Covered in |
|---|---|---|
| acceptance:ASTRA-5765:1 | story:ASTRA-5765 | Functional Acceptance Criteria |
| acceptance:ASTRA-5765:2 | story:ASTRA-5765 | Functional Acceptance Criteria |
| acceptance:ASTRA-5765:3 | story:ASTRA-5765 | Functional Acceptance Criteria |
| acceptance:ASTRA-5765:4 | story:ASTRA-5765 | Functional Acceptance Criteria |
| acceptance:ASTRA-5765:5 | story:ASTRA-5765 | Functional Acceptance Criteria |
| acceptance:ASTRA-5765:6 | story:ASTRA-5765 | Functional Acceptance Criteria |

## Assumptions

- [R12] These are admitted configuration, not backlog source evidence.
- [R13] No blueprint apiOperations or entities were extracted for this feature; none are asserted.

## Notes

Non-normative notes:
- [R14] Golden Repo guidance for Cash Intelligence was supplied as reference data. It is not source-point evidence for this feature and is not used to derive any requirement here.

**Open Questions**

## Golden Repo Statements

- [R15] GR-001. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R16] GR-002. Astra flows must carry these forward, not resolve them. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- [R17] GR-003. Until then, generated > output may follow it but must not cite it as approved. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — Delivery model — how requirements, BRDs, backlog and specs relate)_
- [R18] GR-004. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R19] GR-005. Backlog (Initiative › Feature Release › Epic › Story › Task) — Jira `ACI`, generated by Astra — Generated only from an approved BRD _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R20] GR-006. Specs — Astra, one per epic or story — Generated from the approved backlog and this repository _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R21] GR-007. its acceptance criteria are Gherkin scenarios that can be run as tests, including the role and tenant boundaries; that apply; _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R22] GR-008. it cites its `REQ-CI-*` rows (business stories) or its architecture sections (technical stories); _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R23] GR-009. every upstream dependency is done, or a named stand-in from §4 is in place; _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R24] GR-010. it has a named owner. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R25] GR-011. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R26] GR-012. **Backlog workflow:** AI Enhance off (content matches the approved BRD), Golden Repo guidance on, acceptance; criteria in Gherkin (Given/When/Then), quality mode Full. These are Chat Settings of each workflow session and are _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 2. Astra settings for this project)_
- [R27] GR-013. Golden Repo Administrator — Approves changes to this repository and the Astra file selection _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- [R28] GR-015. > **For generated backlogs and specs.** Astra does not read the code repository when it generates a backlog. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Code repository baseline — what is already built)_
- [R29] GR-016. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_

Related to this feature, not this feature's own source:
- [R30] GR-014. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_

Decision checklist:
- [R31] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R32] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- [R35] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R36] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R38] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R39] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R40] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R41] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R42] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R43] `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- [R44] `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` (5. Ingestion, staging and reconciliation > 5.4 Source changes and format migrations)
- [R45] `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-002 — Roles - User Access)
- [R46] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R47] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

Golden Repo questions, conflicts and decisions:
- [R48] [BLOCKING] Question: The backlog project for R1 (BAP vs ACI) and the relation of existing stories to REQ-CI-* rows is unresolved; this affects where gap handoff targets (target step or work item) can point.
- [R49] [BLOCKING] Question: Owner roles and approvers are not stated in the project charter; this affects which downstream owners and accountable approver roles the readiness gate can name.
- [R50] [BLOCKING] Question: R1 scope is undecided (source OQ-022); a completeness or readiness statement depends on which rows are in R1, so this is a disposition to agree beforehand.
- [R51] [BLOCKING] Conflict: source OQ-014 states Jira R1 stories exist in project BAP while the delivery model places the generated backlog in project ACI; handoff target work items cannot be named until one project is confirmed.

Decisions needed before coding (not blocking):
- [R52] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R53] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R54] Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: The format of the findings consumed by the readiness-gate task and the gap-handoff task (see acceptance:ASTRA-5765:6) is not specified beyond "consume directly"; the concrete schema or document form is undecided. / What downstream handoffs (recipients, content, format) should be defined? The owned source evidence does not specify them.
- [R55] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R56] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R57] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R58] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R59] SQ-001. Confirm whether the Design Prompt screens (Gaps & Handoffs, Readiness Gate, Risks & Spike Findings) are in scope for this spike or belong to the existing readiness-gate and gap-handoff tasks; design-prompt narrative is not treated as normative acceptance.
- [R60] SQ-002. Which non-functional acceptance evidence (if any) does the production readiness gate require for this feature? The owned source evidence does not specify it.
- [R61] SQ-003. Which artifacts are considered to have gaps relative to the production readiness gate? The owned source evidence does not enumerate them.
- [R62] SQ-004. Should behavioral acceptance criteria be authored for feature:430578 so that this requirements artifact can state normative obligations? None are currently present.
