# Feature: As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative user-story context: as a release approver, the goal is for production readiness to be decided only on agreed acceptance evidence and accountable approval, so that neither a BRD nor generated code alone is treated as proof of readiness.

This specification carries 7 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-007) and 9 verified Golden Repo statement(s) (GR-001 to GR-009).

## Scope

In scope: the seven behavioral acceptance obligations (acceptance:ASTRA-5759:1 to acceptance:ASTRA-5759:7) concerning recording, refusing and blocking readiness decisions and statements, and recording the approver identity, decision, date and evidence items.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: release approver (named by the user story "As a release approver, I want ..."). This names the persona only and does not establish permissions.
No further source-backed actor or permission items. The approver authority obligation is stated once in Functional Requirements (acceptance:ASTRA-5759:7).

## Feature Development Intent

User-story context (non-normative): production readiness should be decided on agreed acceptance evidence and accountable approval, and neither a BRD nor generated code alone should be treated as proof of readiness.

## UI Design & Interaction Contract

Not specified in the source.

## API Contract

Not specified in the source.

## Business Logic & Rules

Business rules are stated once, in Functional Requirements, as acceptance:ASTRA-5759:1 to acceptance:ASTRA-5759:7. No additional source-backed rules.

From the Golden Repo:
- GR-003. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-004. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-006. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, a page with its browser test and its measured time), its acceptance criteria pass against the seed or ingested data, review comments are resolved, and any change to the architecture or requirements it needed is merged here. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-007. QA does not test on the harness and does not rely on its data. QA verifies the merged, deployed product in a real environment, against the requirements and the acceptance criteria. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_

Related to this feature, not this feature's own source:
- GR-005. **GOV-CI-003 Backlog only from an approved BRD.** The backlog workflow attaches the approved BRD. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

## Data Model & Validation

Not specified in the source.

## Functional Requirements

- [FR1] FR-001. • System refuses to record a production readiness decision when no agreed acceptance evidence is attached _(Source: acceptance:ASTRA-5759:1)_
- [FR2] FR-002. • System refuses to record a production readiness decision when no accountable approver has signed off _(Source: acceptance:ASTRA-5759:2)_
- [FR3] FR-003. • System does not treat a completed BRD or generated code as sufficient evidence of production readiness _(Source: acceptance:ASTRA-5759:3)_
- [FR4] FR-004. • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing _(Source: acceptance:ASTRA-5759:4)_
- [FR5] FR-005. • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing _(Source: acceptance:ASTRA-5759:5)_
- [FR6] FR-006. • System records the approver identity, decision and date alongside the evidence items used for each readiness decision _(Source: acceptance:ASTRA-5759:6)_
- [FR7] FR-007. • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control _(Source: acceptance:ASTRA-5759:7)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-001. > **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-008. Area Product Owner (one or more) Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- GR-009. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_

Related to this feature, not this feature's own source:
- GR-002. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_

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
- `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System refuses to record a production readiness decision when no agreed acceptance evidence is attached
**Verify:** • System refuses to record a production readiness decision when no agreed acceptance evidence is attached.

### Scenario 2: [FR-002] • System refuses to record a production readiness decision when no accountable approver has signed off
**Verify:** • System refuses to record a production readiness decision when no accountable approver has signed off.

### Scenario 3: [FR-003] • System does not treat a completed BRD or generated code as sufficient evidence of production readiness
**Verify:** • System does not treat a completed BRD or generated code as sufficient evidence of production readiness.

### Scenario 4: [FR-004] • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing
**Verify:** • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing.

### Scenario 5: [FR-005] • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing
**Verify:** • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing.

### Scenario 6: [FR-006] • System records the approver identity, decision and date alongside the evidence items used for each readiness decision
**Verify:** • System records the approver identity, decision and date alongside the evidence items used for each readiness decision.

### Scenario 7: [FR-007] • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control
**Verify:** • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control.

```gherkin
Feature: As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness

  Scenario: FR-001 • System refuses to record a production readiness decision when no agreed acceptance evidence is attached
    Then • System refuses to record a production readiness decision when no agreed acceptance evidence is attached

  Scenario: FR-002 • System refuses to record a production readiness decision when no accountable approver has signed off
    Then • System refuses to record a production readiness decision when no accountable approver has signed off

  Scenario: FR-003 • System does not treat a completed BRD or generated code as sufficient evidence of production readiness
    Then • System does not treat a completed BRD or generated code as sufficient evidence of production readiness

  Scenario: FR-004 • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing
    Then • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing

  Scenario: FR-005 • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing
    Then • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing

  Scenario: FR-006 • System records the approver identity, decision and date alongside the evidence items used for each readiness decision
    Then • System records the approver identity, decision and date alongside the evidence items used for each readiness decision

  Scenario: FR-007 • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control
    Then • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5759:1 | Scenario 1 | Verify that • System refuses to record a production readiness decision when no agreed acceptance evidence is attached. |
| FR-002 | acceptance:ASTRA-5759:2 | Scenario 2 | Verify that • System refuses to record a production readiness decision when no accountable approver has signed off. |
| FR-003 | acceptance:ASTRA-5759:3 | Scenario 3 | Verify that • System does not treat a completed BRD or generated code as sufficient evidence of production readiness. |
| FR-004 | acceptance:ASTRA-5759:4 | Scenario 4 | Verify that • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing. |
| FR-005 | acceptance:ASTRA-5759:5 | Scenario 5 | Verify that • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing. |
| FR-006 | acceptance:ASTRA-5759:6 | Scenario 6 | Verify that • System records the approver identity, decision and date alongside the evidence items used for each readiness decision. |
| FR-007 | acceptance:ASTRA-5759:7 | Scenario 7 | Verify that • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control. |
| GR-001..GR-009 | 9 Golden Repo statements (5 documents) | Not applicable | Engineering conformance check. |

## Open Questions

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations and entities, if any, are required for the readiness record?
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Role mapping (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- Decision needed: Empty state (no verified Golden Repo statement settles it).
- Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What agreed acceptance evidence is required for a production-readiness decision, and who agrees it?
- SQ-002. What constitutes accountable approval (who approves, what is recorded)?
- SQ-003. What behavior is expected when only a BRD or only generated code is presented as evidence of readiness?
- SQ-004. Which application types apply to this feature (none were selected in job settings)?
- SQ-005. Which behavioral acceptance criteria define the readiness record, named accountable approver sign-off, and blocking of unsupported readiness statements? The story provides none, so no normative requirement is stated.
- SQ-006. Confirm whether the fail-closed behavior described in the story's technical considerations (no readiness claim when approver authority or evidence cannot be established) is required.
- SQ-007. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-008. DEP-006 — KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-009. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-010. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-011. DEP-009 — Prism design system: a release that supports React 19 and has the rail-panel Sidebar, with a matching crcommons-mfe-web (DEC-023, Q60); component wave 1 (OQ-019) — Open; accountable role and needed-by date TBC. Code repository TM-07 waits on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- SQ-012. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (docs/architecture-context-pack.md) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_

## Source References

- feature:430572 — feature: As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness
- story:ASTRA-5759 — story: As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness
- acceptance:ASTRA-5759:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:5 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:6 — normative backlog acceptance obligation
- acceptance:ASTRA-5759:7 — normative backlog acceptance obligation
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/architecture/architecture-overview.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance-only fallback call(s) used: 1.
- Guidance check: 8 verdict(s) logged; changed: 1 statement(s) moved to related.
