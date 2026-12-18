# Feature: [ASTRA-5730] Verify a TEN-A selection change rebuilds only TEN-A's split and leaves TEN-B's device_forecast_denom_current rows unchanged
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

Non-normative context (from story:ASTRA-5751 narrative, not an acceptance obligation): the story describes a tenant-isolation check in which a model selection change for TEN-A, device family ATM, is expected to rebuild only the TEN-A device's split, while TEN-B's device (selection remains model A) keeps its rows with no rebuild.

## Scope

Normative scope is limited to the numbered FR/NFR obligations below; unsupported implementation decisions remain Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

No actor-to-permission mapping is established by backlog acceptance evidence.

## Feature Development Intent

Non-normative user-story context: verify that a model selection change for TEN-A, device family ATM (model A to model B), rebuilds only TEN-A's device split from the newly selected model B, and that TEN-B's device, whose selection stays model A, retains its device_forecast_denom_current rows with no rebuild recorded.

## UI Design & Interaction Contract

Not specified in the source.

## API Contract

Not specified in the source.

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

## Data Model & Validation

- Source-extracted entity: `A`.
- Source-extracted entity: `B`.
- Fields, relationships, storage technology, and validation details remain unspecified unless stated by a numbered requirement.

## Functional Requirements

Not specified in the source.

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

No applicable Golden Repo guidance: the selected Golden Repository does not cover this feature, so no guidance statement is made for it. Decisions the checklist below lists stay with the team.

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: **Decision needed** (no verified Golden Repo statement settles it).
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: **Decision needed** (no verified Golden Repo statement settles it).
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: **Decision needed** (no verified Golden Repo statement settles it).
- Displayed content (which figures, how many rows, in what order): **Decision needed** (no verified Golden Repo statement settles it).

## Acceptance Scenarios

Not specified in the source.

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| — | No admitted normative or selected-guidance provenance | — | — |

## Open Questions

Suggested questions (unverified, not blocking):
- SQ-001. Through what interface or mechanism is a model selection change recorded and the rebuild activity record queried, given no API operations are admitted?
- SQ-002. What are the in-scope and out-of-scope boundaries for this verification (e.g., other tenants, other device families)?
- SQ-003. Which application types apply to this feature, since none were selected in job settings?

## Source References

- feature:430107 — feature: [ASTRA-5730] Verify a TEN-A selection change rebuilds only TEN-A's split and leaves TEN-B's device_forecast_denom_current rows unchanged
- story:ASTRA-5751 — story: [ASTRA-5730] Verify a TEN-A selection change rebuilds only TEN-A's split and leaves TEN-B's device_forecast_denom_current rows unchanged

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- The selected Golden Repository does not cover this feature.
