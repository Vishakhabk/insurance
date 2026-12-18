# Golden Repo guidelines — Verify unproduced artifacts are reported as gaps with specific downstream handoffs (feature 430575)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-005. A gap found while reviewing is recorded in `02-requirements/assumptions-dependencies-open-questions.md`, not answered in the BRD. _(`projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` — 1. One source, one direction)_
- GR-001. Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and `/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code repository's `TEMPORARY-MEASURES.md`. _(`projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — 8. Not started)_
- GR-003. States: **Built** — it works and has its tests. **Partial** — some of it is built; the gap is named. **Not started** — nothing is built yet (at most a folder with a README). _(`projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` — Code repository baseline — what is already built)_
- GR-006. Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it. _(`projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Assumptions, Dependencies and Open Questions)_
- GR-007. The gaps stay open until their owners accept the proposals (see the open-questions register). _(`projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` — Architecture for each touchpoint)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`
- `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md`
- `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`
