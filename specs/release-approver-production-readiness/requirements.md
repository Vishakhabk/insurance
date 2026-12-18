## Functional Acceptance Criteria

Non-normative context (user-story intent, not a requirement): the title expresses that a release approver wants production readiness decided only on agreed acceptance evidence and accountable approval, so that neither a BRD nor generated code alone is treated as proof of readiness.

**Open Questions**
- [R1] acceptance:ASTRA-5759:1: • System refuses to record a production readiness decision when no agreed acceptance evidence is attached _(FR-001)_
- [R2] acceptance:ASTRA-5759:2: • System refuses to record a production readiness decision when no accountable approver has signed off _(FR-002)_
- [R3] acceptance:ASTRA-5759:3: • System does not treat a completed BRD or generated code as sufficient evidence of production readiness _(FR-003)_
- [R4] acceptance:ASTRA-5759:4: • System blocks any statement that the BRD is complete when supporting evidence or agreed dispositions for open items are missing _(FR-004)_
- [R5] acceptance:ASTRA-5759:5: • System blocks any statement that the system is production-ready when supporting evidence or agreed dispositions are missing _(FR-005)_

## UI Acceptance Criteria

**Open Questions**

## API and Integration Acceptance Criteria

**Open Questions**

## Business Logic and Data Acceptance Criteria

**Open Questions**
- [R6] acceptance:ASTRA-5759:6: • System records the approver identity, decision and date alongside the evidence items used for each readiness decision _(FR-006)_
- [R7] acceptance:ASTRA-5759:7: • System treats a readiness decision as not granted when the approver's authority cannot be verified, consistent with fail-closed access control _(FR-007)_

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R8] feature:430572 — Feature title: "As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness".
- [R9] Source epic context: 430568 "Production Readiness Evidence and Artifact Gap Handoff" (ASTRA-5755).
- [R10] Selected work items: 430566, 430567, 430568, 430572.

- [R11] Behavioral acceptance source-point IDs: none.
- [R12] Reference-only acceptance source-point IDs: none.
- [R13] Structural context acceptance source-point IDs: none.

All seven obligations trace to parent story:ASTRA-5759 (story ID 430572) via behavioral acceptance source points acceptance:ASTRA-5759:1 through acceptance:ASTRA-5759:7. Each obligation is stated once in the sections above.

## Assumptions

- [R14] Confirm whether this story/feature technical consideration is required: How must the fail-closed behavior be specified when the approver's authority or the evidence cannot be established? The story's technical considerations describe it, but they are not behavioral acceptance obligations and are not asserted as requirements.

## Notes

- [R15] The feature description and regeneration feedback in the owned source are empty.

## Golden Repo Statements

- [R16] GR-001. > **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- [R17] GR-003. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R18] GR-004. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- [R19] GR-006. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, a page with its browser test and its measured time), its acceptance criteria pass against the seed or ingested data, review comments are resolved, and any change to the architecture or requirements it needed is merged here. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- [R20] GR-007. QA does not test on the harness and does not rely on its data. QA verifies the merged, deployed product in a real environment, against the requirements and the acceptance criteria. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_
- [R21] GR-008. Area Product Owner (one or more) Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- [R22] GR-009. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_

Related to this feature, not this feature's own source:
- [R23] GR-002. P9 — **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state — Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 _(related, not this feature's source; Golden Repo requirement: `products/cash-intelligence/architecture/architecture-overview.md` — 2. Design principles)_
- [R24] GR-005. **GOV-CI-003 Backlog only from an approved BRD.** The backlog workflow attaches the approved BRD. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

Decision checklist:
- [R25] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R26] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R27] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R28] Role mapping: **Decision needed** (no verified Golden Repo statement settles it). Retrieved but not used as a statement, read before deciding: `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract); `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference).
- [R29] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R30] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R31] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Retrieved for this feature but not used as a statement (read before building):
- [R32] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- [R33] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions)
- [R34] `products/cash-intelligence/architecture/architecture-overview.md` (Cash Intelligence architecture — overview and decisions > Where each section lives)
- [R35] `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` (Cash Intelligence — technical intent: development and test harness > 4. Scope > H1 — core harness)
- [R36] `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` (13. Profile (read-only) > Boundaries not defined by the source)
- [R37] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- [R38] `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (---------------------------------------------------------------- Session and reference)
- [R39] `products/cash-intelligence/architecture/platform-and-services.md` (2a. Platform and services)
- [R40] `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- [R41] `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- [R42] `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Open questions)
- [R43] `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)

Decisions needed before coding (not blocking):
- [R44] Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- [R45] Decision needed: Data source (no verified Golden Repo statement settles it). Suggested wording: Which API operations, if any, are required to record readiness evidence, dispositions, and approver sign-off?
- [R46] Decision needed: Display formatting (no verified Golden Repo statement settles it).
- [R47] Decision needed: Role mapping (no verified Golden Repo statement settles it).
- [R48] Decision needed: Loading and error states (no verified Golden Repo statement settles it).
- [R49] Decision needed: Empty state (no verified Golden Repo statement settles it).
- [R50] Decision needed: Displayed content (which figures, how many rows, in what order) (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R51] SQ-001. What constitutes the "agreed acceptance evidence" and who is the "accountable approval" authority? Neither is defined in the owned source.
- [R52] SQ-002. Which functional acceptance criteria apply to the readiness record, approver sign-off capture, gating of readiness/completeness statements, and blocking of contradictory statements?
- [R53] SQ-003. Should the UI behaviors described in the story's design prompt (for example the Readiness Gate screen, Gate Outcome panel, and blocked-statement alert) be adopted as acceptance criteria? They are design-prompt content, not behavioral acceptance, and are not asserted here.
- [R54] SQ-004. What decision rule, states, or data must record that readiness was decided on acceptance evidence and accountable approval? The owned source does not specify this.
- [R55] SQ-005. DEP-005 — Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) — Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R56] SQ-006. DEP-006 — KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R57] SQ-007. DEP-007 — iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R58] SQ-008. DEP-008 — Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) — Open; accountable role and needed-by date TBC _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R59] SQ-009. DEP-009 — Prism design system: a release that supports React 19 and has the rail-panel Sidebar, with a matching crcommons-mfe-web (DEC-023, Q60); component wave 1 (OQ-019) — Open; accountable role and needed-by date TBC. Code repository TM-07 waits on it _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
- [R60] SQ-010. DEP-010 — Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) — Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (docs/architecture-context-pack.md) _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Dependencies; not selected by the model)_
