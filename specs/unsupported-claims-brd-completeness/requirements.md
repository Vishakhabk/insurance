## Functional Acceptance Criteria

Non-normative context only: the feature title is "Unsupported claims of BRD completeness or production readiness reach release approval", and the source epic is "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755). Neither establishes acceptance behavior.

**Open Questions**
- [R1] acceptance:ASTRA-5766:1: • The risk records that a BRD or generated code alone is not evidence of production readiness. _(FR-001)_
- [R2] acceptance:ASTRA-5766:2: • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims. _(FR-002)_
- [R3] acceptance:ASTRA-5766:3: • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts. _(FR-003)_
- [R4] acceptance:ASTRA-5766:4: • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates. _(FR-004)_
- [R5] acceptance:ASTRA-5766:5: • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation. _(FR-005)_

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R6] Source point: feature:430579 (Feature ID 430579, state New, title "Unsupported claims of BRD completeness or production readiness reach release approval").
- [R7] Selection root IDs: [430579]; selected work item IDs: [430566, 430567, 430568, 430579].
- [R8] Source epic: 430568, "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755).
- [R9] Behavioral acceptance source-point IDs: none. Reference-only acceptance source-point IDs: none. Structural context acceptance source-point IDs: none.

- [R10] These are admitted configuration, not backlog source evidence.

- [R11] acceptance:ASTRA-5766:1 — parent story:ASTRA-5766
- [R12] acceptance:ASTRA-5766:2 — parent story:ASTRA-5766
- [R13] acceptance:ASTRA-5766:3 — parent story:ASTRA-5766
- [R14] acceptance:ASTRA-5766:4 — parent story:ASTRA-5766
- [R15] acceptance:ASTRA-5766:5 — parent story:ASTRA-5766

## Assumptions

- [R16] Golden Repo guidance (Cash Intelligence architecture, ingestion, forecasting, alerts) was supplied as untrusted reference data; none of it is asserted here as a requirement for this feature, as no owned source evidence links it to the feature.

## Notes

Non-normative context from the story (not requirement-grade): the story describes a risk that a BRD or generated code may be treated as proof of production readiness, or an artifact treated as existing when never produced, with mitigation via agreed acceptance evidence, accountable approval, and gap/handoff reporting. The design prompt lists gaps (acceptance test evidence, approver roster, API inventory contents, data documentation coverage, dependency classifications, open-item dispositions) as artifacts not produced in the design step; these are reported here as context only and not claimed to exist.

## Golden Repo Statements

- [R17] GR-002. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R18] GR-009. **GOV-CI-002 BRDs restate, they do not add.** Every functional requirement in a business BRD cites the `REQ-CI-*` row it comes from. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R19] GR-010. A BRD requirement that cites nothing is rejected in review. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R20] GR-013. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R21] GR-014. it has a named owner. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R22] GR-015. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_

Related to this feature, not this feature's own source:
- [R23] GR-001. > **Proposed: not yet approved (DEC-012).** A recommendation by the Cash Intelligence architecture owner. It needs the > Lead Product Owner and the Golden Repo Administrator to agree before Astra flows treat it as a rule. Until then, generated > output may follow it but must not cite it as approved. _(related, not this feature's source; Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — Delivery model — how requirements, BRDs, backlog and specs relate)_
- [R24] GR-003. **Extend what is listed here; do not plan it again.** A Built item gets no epic or story to create it. A Partial item gets stories only for its named gap. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 9. Rule for generated work)_
- [R25] GR-004. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code repository's `TEMPORARY-MEASURES.md`. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_
- [R26] GR-005. The code repository baseline document records which parts of Cash Intelligence are already built, partial, or not started. _(related, not this feature's source; Golden Repo approved design, confirm: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Introduction)_
- [R27] GR-006. A User's analytics are scoped to their assigned branches/sites.; A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_
- [R28] GR-007. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- [R29] GR-008. Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it. _(related, not this feature's source; Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- [R30] GR-011. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R31] GR-012. **GOV-CI-004 Specs follow the architecture.** A spec uses the tables, columns, services, units and rules of the architecture and the Flyway changesets in the code repository. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

Decision checklist:
- [R32] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R33] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R34] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R35] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions).
- [R36] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R37] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R38] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R39] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R40] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R41] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R42] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R43] `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- [R44] `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` (5. Ingestion, staging and reconciliation > 5.4 Source changes and format migrations)
- [R45] `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (Requirements — Configure)
- [R46] `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- [R47] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R48] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R49] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

Decisions needed before coding (not blocking):
- [R50] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R51] Decision needed: Data source (no verified Golden Repo statement settles it).
- [R52] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R53] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R54] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R55] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R56] SQ-001. Which approved API contract / OpenAPI source will populate the API inventory, and which owner is responsible?
- [R57] SQ-002. Which release-approval artifacts, evidence types, or checks are meant by "BRD completeness" and "production readiness" claims, and what makes a claim "unsupported"? The owned source gives only the feature title.
- [R58] SQ-003. What behavior is expected when an unsupported claim is detected (for example block, flag, or require evidence), and who acts on it? No behavioral acceptance is supplied.
- [R59] SQ-004. Should the mitigation described in the story narrative be promoted to behavioral acceptance criteria, and if so, with what verification conditions?
