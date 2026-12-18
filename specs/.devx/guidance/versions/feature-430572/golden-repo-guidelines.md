# Golden Repo guidelines — As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness (feature 430572)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-003. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-004. **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is right. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-006. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, a page with its browser test and its measured time), its acceptance criteria pass against the seed or ingested data, review comments are resolved, and any change to the architecture or requirements it needed is merged here. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-007. QA does not test on the harness and does not rely on its data. QA verifies the merged, deployed product in a real environment, against the requirements and the acceptance criteria. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` — 6. Rules)_
- GR-001. > **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context. _(`products/cash-intelligence/architecture/identity-and-access.md` — 11. Identity and access (Roles stories, BAP-110, PRD §8))_
- GR-008. Area Product Owner (one or more) Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- GR-009. Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the **data it runs on** (§3, §4) and the **file it goes in**. _(`projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` — 1. The rule)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/identity-and-access.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md`
