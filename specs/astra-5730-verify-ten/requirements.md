## Functional Acceptance Criteria

**Open Questions**

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R1] feature:430107 — Feature container for the tenant-isolation verification (no description or acceptance content provided).

Non-normative context from the story narrative: a selection change for TEN-A, device family ATM, is intended to rebuild the TEN-A device's split from newly selected model B, while TEN-B's device (selection remains model A) keeps its rows with no rebuild.

## Assumptions

- [R2] These are configuration, not backlog source evidence.
- [R3] No behavioral acceptance obligations are assumed beyond those explicitly supplied (none).

## Notes

Open Questions (consolidated):
- [R4] Confirm which behaviors from the story's test steps (TEN-A selection change from model A to model B for device family ATM, DEV-1001 rebuild completion, TEN-B DEV-2001 rows unchanged) are to be treated as normative acceptance obligations, since none are supplied as behavioral acceptance:* points.
- [R5] Confirm what blueprint entities `A` and `B` represent and whether they require data-model definitions.
- [R6] Confirm the expected rebuild semantics for `device_forecast_denom_current` (e.g., the relationship between run_id values 5001/6001 for TEN-A DEV-1001 and 5101/6101 for TEN-B DEV-2001) beyond the story's test steps.

## Golden Repo Statements

No applicable Golden Repo guidance: the selected Golden Repository does not cover this feature.

Decision checklist:
- [R7] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R8] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R9] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R10] Role mapping: **Decision needed** (no verified Golden Repo statement settles it).
- [R11] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R12] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R13] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R14] SQ-001. Confirm which behaviors from the story's test steps (TEN-A selection change from model A to model B for device family ATM, DEV-1001 rebuild completion, TEN-B DEV-2001 rows unchanged) are to be treated as normative acceptance obligations, since none are supplied as behavioral acceptance:* points.
- [R15] SQ-002. Confirm the expected rebuild semantics for `device_forecast_denom_current` (e.g., the relationship between run_id values 5001/6001 for TEN-A DEV-1001 and 5101/6101 for TEN-B DEV-2001) beyond the story's test steps.
