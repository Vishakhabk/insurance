# Golden Repo guidelines — Unsupported claims of BRD completeness or production readiness reach release approval (feature 430579)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-009. **GOV-CI-002 BRDs restate, they do not add.** Every functional requirement in a business BRD cites the `REQ-CI-*` row it comes from. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-010. A BRD requirement that cites nothing is rejected in review. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-013. A story is done when its code is merged with all automated tests passing, including its own tests at the levels of `harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test, _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-014. it has a named owner. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 5. Definition of Ready and story format)_
- GR-015. Lead Product Owner (one) — Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 6. Roles)_
- GR-002. BRD — Astra — A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
