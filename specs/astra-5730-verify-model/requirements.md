## Functional Acceptance Criteria

Non-normative context: story:ASTRA-5750 is a verification (data check) story describing a model A to model B selection change for tenant TEN-A, device family ATM, and its effect on the current split for DEV-1001. Its test steps are traceability context, not acceptance obligations.

## UI Acceptance Criteria

Not specified in the source.

## API and Integration Acceptance Criteria

Not specified in the source.

## Business Logic and Data Acceptance Criteria

**Open Questions**

## Non-Functional Acceptance Criteria

Not specified in the source.

## Traceability

- [R1] feature:430106 — Feature [ASTRA-5730]: Verify a model A to model B selection change replaces DEV-1001's current split with model B's run rows. Feature-level context only; no acceptance obligations.
- [R2] story:ASTRA-5750 — Story (parent: feature:430106): data check on the rebuild after the selection change for tenant TEN-A, device family ATM. Contains test steps only; no behavioral acceptance:* obligations.

## Assumptions

Not specified in the source.

## Notes

Non-normative notes from story:ASTRA-5750 test steps (not requirements): the story references the table device_forecast_denom_current, the table fcst.device_forecast_denom, run_id 5001 (model A's run) and run_id 6001 (model B's run) for DEV-1001. These are narrative verification details and are not asserted as obligations because no behavioral acceptance points back them.

## Golden Repo Statements

No applicable Golden Repo guidance: the selected Golden Repository does not cover this feature.

Decision checklist:
- [R3] Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- [R4] Data source: **Decision needed** (no verified Golden Repo statement settles it).
- [R5] Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- [R6] Role mapping: **Decision needed** (no verified Golden Repo statement settles it).
- [R7] Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- [R8] Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- [R9] Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- [R10] SQ-001. Confirm whether the rebuilt current split for DEV-1001 is required to be derived solely from model B's successful run, and how "successful run" is determined, since no behavioral acceptance defines it.
- [R11] SQ-002. Confirm whether the one-to-one comparison criteria (forecast dates, denomination ids, dispense and deposit counts) are normative acceptance criteria, since they appear only in story test-step narrative.
