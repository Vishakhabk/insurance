# Feature: Unsupported claims of BRD completeness or production readiness reach release approval
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative context: the feature is part of the source epic "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755).

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 15 verified Golden Repo statement(s) (GR-001 to GR-015).

## Scope

In scope: the five behavioral acceptance obligations acceptance:ASTRA-5766:1 through acceptance:ASTRA-5766:5, which define the content, mitigations, links and breach-flagging behavior of the risk record.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor (context only): gap with a specific downstream handoff rather than described as complete. Residual exposure is reviewed at each readiness decision.

Golden Repo: breaches-alerts-and-user-inputs.md.

From the Golden Repo:
Related to this feature, not this feature's own source:
- GR-006. A User's analytics are scoped to their assigned branches/sites.; A User cannot access the Admin section or Configure. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-002 — Roles - User Access)_

## Feature Development Intent

Deliver the source-backed obligations for Unsupported claims of BRD completeness or production readiness reach release approval.

## UI Design & Interaction Contract

Not specified in the source.

## API Contract

Not specified in the source.

## Business Logic & Rules

The business rules are the behavioral obligations stated once under Functional Requirements (acceptance:ASTRA-5766:1 to acceptance:ASTRA-5766:5). No additional rules are source-backed.

From the Golden Repo:
- GR-009. **GOV-CI-002 BRDs restate, they do not add.** Every functional requirement in a business BRD cites the `REQ-CI-*` row it comes from. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-010. A BRD requirement that cites nothing is rejected in review. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-013. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-014. it has a named owner. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-015. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_

Related to this feature, not this feature's own source:
- GR-007. Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` — Boundaries not defined by the source)_
- GR-011. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • The risk records that a BRD or generated code alone is not evidence of production readiness. _(Source: acceptance:ASTRA-5766:1)_
- [FR2] FR-002. • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims. _(Source: acceptance:ASTRA-5766:2)_
- [FR3] FR-003. • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts. _(Source: acceptance:ASTRA-5766:3)_
- [FR4] FR-004. • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates. _(Source: acceptance:ASTRA-5766:4)_
- [FR5] FR-005. • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation. _(Source: acceptance:ASTRA-5766:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-002. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

Related to this feature, not this feature's own source:
- GR-001. > **Proposed: not yet approved (DEC-012).** A recommendation by the Cash Intelligence architecture owner. It needs the > Lead Product Owner and the Golden Repo Administrator to agree before Astra flows treat it as a rule. Until then, generated > output may follow it but must not cite it as approved. _(related, not this feature's source; Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — Delivery model — how requirements, BRDs, backlog and specs relate)_
- GR-003. **Extend what is listed here; do not plan it again.** A Built item gets no epic or story to create it. A Partial item gets stories only for its named gap. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 9. Rule for generated work)_
- GR-004. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code repository's `TEMPORARY-MEASURES.md`. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_
- GR-005. The code repository baseline document records which parts of Cash Intelligence are already built, partial, or not started. _(related, not this feature's source; Golden Repo approved design, confirm: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Introduction)_
- GR-008. Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it. _(related, not this feature's source; Golden Repo proposed, confirm: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- GR-012. **GOV-CI-004 Specs follow the architecture.** A spec uses the tables, columns, services, units and rules of the architecture and the Flyway changesets in the code repository. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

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
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` (10.3 Rule state, breaches, alerts and service records)
- `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` (5. Ingestion, staging and reconciliation > 5.4 Source changes and format migrations)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (Requirements — Configure)
- `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (Requirements — TCR Usage Health > REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)

## Acceptance Scenarios

### Scenario 1: [FR-001] • The risk records that a BRD or generated code alone is not evidence of production readiness
**Verify:** • The risk records that a BRD or generated code alone is not evidence of production readiness.

### Scenario 2: [FR-002] • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims
**Verify:** • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims.

### Scenario 3: [FR-003] • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts
**Verify:** • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts.

### Scenario 4: [FR-004] • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates
**Verify:** • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates.

### Scenario 5: [FR-005] • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation
**Verify:** • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation.

```gherkin
Feature: Unsupported claims of BRD completeness or production readiness reach release approval

  Scenario: FR-001 • The risk records that a BRD or generated code alone is not evidence of production readiness
    Then • The risk records that a BRD or generated code alone is not evidence of production readiness

  Scenario: FR-002 • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims
    Then • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims

  Scenario: FR-003 • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts
    Then • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts

  Scenario: FR-004 • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates
    Then • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates

  Scenario: FR-005 • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation
    Then • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5766:1 | Scenario 1 | Verify that • The risk records that a BRD or generated code alone is not evidence of production readiness. |
| FR-002 | acceptance:ASTRA-5766:2 | Scenario 2 | Verify that • The risk names agreed acceptance evidence and accountable approval as the mitigation for readiness claims. |
| FR-003 | acceptance:ASTRA-5766:3 | Scenario 3 | Verify that • The risk names gap identification with a specific downstream handoff as the mitigation for unproduced artifacts. |
| FR-004 | acceptance:ASTRA-5766:4 | Scenario 4 | Verify that • The risk is linked to the readiness-gate story and the artifact-gap story it mitigates. |
| FR-005 | acceptance:ASTRA-5766:5 | Scenario 5 | Verify that • Any readiness or completeness statement made without supporting evidence and agreed dispositions is flagged as a breach of the mitigation. |
| GR-001..GR-015 | 15 Golden Repo statements (5 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it). Suggested wording: Which artifacts, evidence, or approval workflow does this feature govern, and which actors are involved? / Who are the accountable approver roles, how is approver authority verified, and what is the fail-closed behavior when it cannot be verified? (The design prompt states the approver roster and authority mapping are not defined in the supplied inputs.)
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it). Suggested wording: The feature description and acceptance criteria are empty. What behavior is required to prevent unsupported claims of BRD completeness or production readiness from reaching release approval?
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. Which application types apply? The job settings list none.
- SQ-002. What are the agreed acceptance-evidence types and the criteria for "agreed" evidence required before a readiness decision?
- SQ-003. What is the structure of a gap record and its linked downstream handoff (owner, target step/work item, information needed, status)?
- SQ-004. What data entities and API operations (if any) back the readiness gate, gap/handoff and decision-record functionality?
- SQ-005. How are "agreed dispositions for open items" recorded, and who agrees them?

## Source References

- feature:430579 — feature: Unsupported claims of BRD completeness or production readiness reach release approval
- story:ASTRA-5766 — story: Unsupported claims of BRD completeness or production readiness reach release approval
- acceptance:ASTRA-5766:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5766:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5766:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5766:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5766:5 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 20 verdict(s) logged; changed: 7 statement(s) moved to related; 1 settled decision(s) reopened; 6 suggestion(s) dropped.
