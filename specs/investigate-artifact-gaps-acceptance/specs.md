# Feature: Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

**Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs** defines the behavior admitted from backlog acceptance evidence for this feature.

This specification carries 6 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005, NFR-001) and 16 verified Golden Repo statement(s) (GR-001 to GR-016).

## Scope

In scope: the six behavioral acceptance obligations (acceptance:ASTRA-5765:1 through acceptance:ASTRA-5765:6), stated under Functional Requirements. No other scope boundaries are source-backed; out-of-scope items are not stated and are not inferred.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): gap with a specific downstream handoff. Existing work covers the readiness gate and the gap-reporting capability; this spike establishes the factual inputs both depend on.

KEY FUNCTIONALITY:
• Inventory the artifacts the Cash Intelligence delivery model expects (for example the API inventory and OpenAPI specifications. No permission matrix is inferred.

## Feature Development Intent

Non-normative user-story context: findings from this spike feed the existing readiness-gate task and the gap-handoff task; the spike produces recommendations only and does not claim any artifact exists.

## UI Design & Interaction Contract

- • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap. _(FR-001; Source: acceptance:ASTRA-5765:1)_
- • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made. _(FR-003; Source: acceptance:ASTRA-5765:4)_
- • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly. _(FR-005; Source: acceptance:ASTRA-5765:6)_

## API Contract

Not specified in the source.

## Business Logic & Rules

The business rules for this feature are the six acceptance obligations stated once under Functional Requirements (acceptance:ASTRA-5765:1 through acceptance:ASTRA-5765:6). No additional rules are source-backed.

From the Golden Repo:
- GR-001. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-002. Astra flows must carry these forward, not resolve them. _(Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap _(Source: acceptance:ASTRA-5765:1)_
- [FR2] FR-002. • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require _(Source: acceptance:ASTRA-5765:3)_
- [FR3] FR-003. • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made _(Source: acceptance:ASTRA-5765:4)_
- [FR4] FR-004. • No artifact is described as existing unless it has actually been produced _(Source: acceptance:ASTRA-5765:5)_
- [FR5] FR-005. • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly _(Source: acceptance:ASTRA-5765:6)_

## Non-Functional Requirements

- NFR-001. • Each identified gap names a specific downstream owner and target step or work item for handoff _(Source: acceptance:ASTRA-5765:2)_

## Applicable Engineering Guidance

- GR-003. Until then, generated > output may follow it but must not cite it as approved. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — Delivery model — how requirements, BRDs, backlog and specs relate)_
- GR-004. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-005. Backlog (Initiative › Feature Release › Epic › Story › Task) — Jira `ACI`, generated by Astra — Generated only from an approved BRD _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-006. Specs — Astra, one per epic or story — Generated from the approved backlog and this repository _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-007. its acceptance criteria are Gherkin scenarios that can be run as tests, including the role and tenant boundaries; that apply; _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-008. it cites its `REQ-CI-*` rows (business stories) or its architecture sections (technical stories); _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-009. every upstream dependency is done, or a named stand-in from §4 is in place; _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-010. it has a named owner. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-011. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-012. **Backlog workflow:** AI Enhance off (content matches the approved BRD), Golden Repo guidance on, acceptance; criteria in Gherkin (Given/When/Then), quality mode Full. These are Chat Settings of each workflow session and are _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 2. Astra settings for this project)_
- GR-013. Golden Repo Administrator — Approves changes to this repository and the Astra file selection _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- GR-015. > **For generated backlogs and specs.** Astra does not read the code repository when it generates a backlog. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Code repository baseline — what is already built)_
- GR-016. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_

Related to this feature, not this feature's own source:
- GR-014. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_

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
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` (5. Ingestion, staging and reconciliation > 5.4 Source changes and format migrations)
- `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` (Requirements — Roles & Access Control > REQ-CI-ROLE-002 — Roles - User Access)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)

## Acceptance Scenarios

### Scenario 1: [FR-001] • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap
**Verify:** • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap.

### Scenario 2: [FR-002] • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require
**Verify:** • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require.

### Scenario 3: [FR-003] • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made
**Verify:** • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made.

### Scenario 4: [FR-004] • No artifact is described as existing unless it has actually been produced
**Verify:** • No artifact is described as existing unless it has actually been produced.

### Scenario 5: [FR-005] • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly
**Verify:** • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly.

### Scenario 6: [NFR-001] • Each identified gap names a specific downstream owner and target step or work item for handoff
**Verify:** • Each identified gap names a specific downstream owner and target step or work item for handoff.

```gherkin
Feature: Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs

  Scenario: FR-001 • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap
    Then • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap

  Scenario: FR-002 • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require
    Then • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require

  Scenario: FR-003 • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made
    Then • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made

  Scenario: FR-004 • No artifact is described as existing unless it has actually been produced
    Then • No artifact is described as existing unless it has actually been produced

  Scenario: FR-005 • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly
    Then • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly

  Scenario: NFR-001 • Each identified gap names a specific downstream owner and target step or work item for handoff
    Then • Each identified gap names a specific downstream owner and target step or work item for handoff
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5765:1 | Scenario 1 | Verify that • Investigation output lists every artifact expected by the delivery model that cannot be produced in the current generation step, each marked as a gap. |
| FR-002 | acceptance:ASTRA-5765:3 | Scenario 2 | Verify that • Investigation output states which acceptance evidence types and accountable approver roles the production readiness gate must require. |
| FR-003 | acceptance:ASTRA-5765:4 | Scenario 3 | Verify that • Investigation output lists the dispositions that must be agreed before any completeness or readiness statement is made. |
| FR-004 | acceptance:ASTRA-5765:5 | Scenario 4 | Verify that • No artifact is described as existing unless it has actually been produced. |
| FR-005 | acceptance:ASTRA-5765:6 | Scenario 5 | Verify that • Findings are provided in a form the readiness-gate task and the gap-handoff task can consume directly. |
| NFR-001 | acceptance:ASTRA-5765:2 | Scenario 6 | Verify that • Each identified gap names a specific downstream owner and target step or work item for handoff. |
| GR-001..GR-016 | 16 Golden Repo statements (4 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. [BLOCKING] Question: The backlog project for R1 (BAP vs ACI) and the relation of existing stories to REQ-CI-* rows is unresolved; this affects where gap handoff targets (target step or work item) can point. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: Owner roles and approvers are not stated in the project charter; this affects which downstream owners and accountable approver roles the readiness gate can name. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. [BLOCKING] Question: R1 scope is undecided (source OQ-022); a completeness or readiness statement depends on which rows are in R1, so this is a disposition to agree beforehand. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-004. [BLOCKING] Conflict: source OQ-014 states Jira R1 stories exist in project BAP while the delivery model places the generated backlog in project ACI; handoff target work items cannot be named until one project is confirmed. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which artifacts does the Cash Intelligence delivery model expect, and which cannot be produced in the current generation step? The story asks for this inventory but supplies no authoritative list.
- Decision needed: Display formatting (no verified Golden Repo statement settles it). Suggested wording: What downstream handoffs are to be defined, to which recipients, and in what format?
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: What artifacts are expected to be inspected for gaps when determining production readiness (the feature description is empty)?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What acceptance evidence is required for the production readiness gate, and who defines the gate's pass criteria?
- SQ-002. For each gap, who is the downstream owner and what is the target step or work item? The design prompt proposes owners (for example QA/Test, Governance/Product, API/Architecture, Data, Architecture/Platform); confirm whether these are accepted.
- SQ-003. Which acceptance evidence types and accountable approver roles must the readiness gate recognise? The story does not define them.
- SQ-004. Which dispositions must be agreed before any statement of BRD completeness or production readiness?

## Source References

- feature:430578 — feature: Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs
- story:ASTRA-5765 — story: Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs
- acceptance:ASTRA-5765:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5765:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5765:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5765:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5765:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5765:6 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 26 verdict(s) logged; changed: 7 suggestion(s) dropped.
