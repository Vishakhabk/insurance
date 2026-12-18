# Feature: As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances
Status: NEW
Owner: Astra
Last Updated: 2026-12-18

## Summary

This feature is titled: "As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances" (user-story context only, non-normative). It belongs to source epic ASTRA-5780 "Scoped cash and device visibility" (id 430937).

This specification carries 5 behavioral requirement(s) from the backlog acceptance criteria (FR-001 to FR-005) and 31 verified Golden Repo statement(s) (GR-001 to GR-031).

## Scope

In scope (as stated in the story description, non-normative context): TCR device health and maintenance status with downtime threshold; TCR usage health; branch cash positioning against configured thresholds; overview widgets summarising each area with navigation to detail pages.

## Application Type & Platform Context

- User-selected architecture style: monolith.

These values are the job's configured settings, not backlog source evidence.

## Actors and Permissions

- Primary story actor: Operations user.

From the Golden Repo:
- GR-002. **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**. _(Golden Repo requirement: `products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Feature Development Intent

User-story goal (non-normative context): the operations user wants to see TCR/TCD device health and branch cash positioning in order to act on downtime and cash imbalances. No acceptance behavior is attached to it.

## UI Design & Interaction Contract

- • System shows each TCR/TCD device's health and downtime against the configured downtime threshold. _(FR-001; Source: acceptance:ASTRA-5787:1)_
- • System shows TCR usage health for the selected scope and period. _(FR-002; Source: acceptance:ASTRA-5787:2)_
- • System shows each branch's cash position against the configured thresholds. _(FR-003; Source: acceptance:ASTRA-5787:3)_
- • System shows overview widgets that link to their detail pages. _(FR-004; Source: acceptance:ASTRA-5787:4)_

From the Golden Repo:
- GR-001. For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` — Navigation groups)_
- GR-006. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-007. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-008. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-008 — Overview - TCR Device Health Widget)_
- GR-009. Each widget is a single clickable action area. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` — REQ-CI-DASH-002 — Overview - Navigate to Detail Pages)_
- GR-010. TCR device health — `/cash/maintenance/health` — TCR Device Health (page title "TCR/TCD Maintenance Status") — TCR devices only _(Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Overview widgets (seven, per REQ-CI-DASH-001/-002))_
- GR-011. Branch Cash Positioning — Devices not on a scheduled order; overstocked TCRs — No route stated (source OQ-004) _(Golden Repo requirement: `products/cash-intelligence/domain/page-and-widget-catalog.md` — Pages without an Overview widget or stated route)_
- GR-016. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_
- GR-023. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics)_

Related to this feature, not this feature's own source:
- GR-021. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` — REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table)_
- GR-022. The page includes ATM devices only. _(related, not this feature's source; Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` — REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation)_
- GR-024. GET /dashboard/widgets/{widget} serves each dashboard overview widget (including tcr-health and device-usage), computed from the same sources as the detail page. _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

## API Contract

Not specified in the source.

## Business Logic & Rules

Normative business behavior is limited to the numbered requirements below.

From the Golden Repo:
- GR-005. **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold). _(Golden Repo requirement: `products/cash-intelligence/data/configuration-and-rules.md` — 10.2 Rules)_
- GR-012. Needs attention now: down longer than the downtime threshold (default 240 min). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-013. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` — BR-07 TCR health categories (REQ-CI-TDH-001, REQ-CI-SET-001–003))_
- GR-014. Downtime threshold — 240 minutes (4 hours) — TCR Device Health _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` — Default Threshold Settings)_
- GR-015. A branch is flagged only when the spread is at or above the configurable branch cash variance threshold AND the branch has at least one overstocked TCR AND the branch as a whole is not overstocked. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` — REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic)_
- GR-017. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30. _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` — REQ-CI-SET-001 — Configure - TCR Maintenance Downtime Threshold)_
- GR-020. **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than `downtime_threshold_minutes`. _(Golden Repo requirement: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_

Related to this feature, not this feature's own source:
- GR-025. `Thresholds come from the active configuration version (§10.1).` _(related, not this feature's source; Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — Dashboard)_

## Data Model & Validation

From the Golden Repo:
- GR-004. **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch positioning and counted separately ("n days incomplete"). _(Golden Repo requirement: `products/cash-intelligence/data/cash-facts.md` — 7.3 Daily activity (BAP-19, BAP-85, BAP-79, BAP-114))_
- GR-029. The TCR health summary reads health.downtime_episode and ops.device_rule_state, and returns a configVersion with its counts. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Device Health)_
- GR-030. The TCR usage quadrants operation reads cash.device_daily_activity, health.downtime_episode and ref.location_hours, and returns a configVersion. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` — TCR Usage Health)_

## Functional Requirements

- [FR1] FR-001. • System shows each TCR/TCD device's health and downtime against the configured downtime threshold _(Source: acceptance:ASTRA-5787:1)_
  - GR-026. The guidance endpoint map lists GET /tcr-health/summary and /tcr-health/flagged for TCR Device Health, for admin, user and service provider roles. _(Golden Repo approved design, confirm: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR2] FR-002. • System shows TCR usage health for the selected scope and period _(Source: acceptance:ASTRA-5787:2)_
  - GR-028. TCR Usage Health — `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\ — usage` — admin, user, service provider — TUH-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR3] FR-003. • System shows each branch's cash position against the configured thresholds _(Source: acceptance:ASTRA-5787:3)_
  - GR-027. Branch Cash Positioning — `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` — admin, user — BCP-001…006 _(Golden Repo requirement: `products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- [FR4] FR-004. • System shows overview widgets that link to their detail pages _(Source: acceptance:ASTRA-5787:4)_
  - GR-031. `REQ-CI-DASH-002` — Overview — Overview - Navigate to Detail Pages — `req-dashboard.md` _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` — Requirements Index)_
- [FR5] FR-005. • System applies the tenant's configured thresholds and records the configuration version used for each computed figure _(Source: acceptance:ASTRA-5787:5)_

## Non-Functional Requirements

Not specified in the source.

## Applicable Engineering Guidance

- GR-018. A Service Provider sees only devices whose model is in their serviced models (provided by the host system). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_
- GR-019. If a Service Provider has no serviced models, they see no devices (fail-closed). _(Golden Repo requirement: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` — REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping)_

Decision checklist:
- Backend ownership (build the backend or only consume it): **Decision needed** (no verified Golden Repo statement settles it).
- Data source: settled by GR-002, GR-004, GR-020, GR-026, GR-027, GR-028, GR-029, GR-030.
- Display formatting: **Decision needed** (no verified Golden Repo statement settles it).
- Role mapping: settled by GR-002, GR-003.
- Loading and error states: **Decision needed** (no verified Golden Repo statement settles it).
- Empty state: settled by GR-008.
- Displayed content (which figures, how many rows, in what order): settled by GR-007.

Retrieved for this feature but not used as a statement (read before building):
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices)
- `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` (Requirements — ATM Usage > REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down)
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions)
- `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (Introduction)
- `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` (Glossary)
- `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` (3. Each rule includes alert configuration: > REQ-CI-SET-006 — Configure - Cash Order Thresholds)
- `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` (Cash Intelligence — seed data for development and tests > 3. What each set fills)
- `products/cash-intelligence/domain/page-and-widget-catalog.md` (Page and Widget Catalog > Overview widgets (seven, per `REQ-CI-DASH-001`/`-002`))
- `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (Assumptions, Dependencies and Open Questions > Dependencies)
- `products/cash-intelligence/architecture/open-questions.md` (Cash Intelligence architecture — 16. Open questions > What the architecture says about the business open questions)
- `products/cash-intelligence/architecture/api-contract.md` (2b. ci-service API contract)
- `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` (Navigation and Routes > Common page patterns stated across sections)

## Acceptance Scenarios

### Scenario 1: [FR-001] • System shows each TCR/TCD device's health and downtime against the configured downtime threshold
**Verify:** • System shows each TCR/TCD device's health and downtime against the configured downtime threshold.

### Scenario 2: [FR-002] • System shows TCR usage health for the selected scope and period
**Verify:** • System shows TCR usage health for the selected scope and period.

### Scenario 3: [FR-003] • System shows each branch's cash position against the configured thresholds
**Verify:** • System shows each branch's cash position against the configured thresholds.

### Scenario 4: [FR-004] • System shows overview widgets that link to their detail pages
**Verify:** • System shows overview widgets that link to their detail pages.

### Scenario 5: [FR-005] • System applies the tenant's configured thresholds and records the configuration version used for each computed figure
**Verify:** • System applies the tenant's configured thresholds and records the configuration version used for each computed figure.

```gherkin
Feature: As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances

  Scenario: FR-001 • System shows each TCR/TCD device's health and downtime against the configured downtime threshold
    Then • System shows each TCR/TCD device's health and downtime against the configured downtime threshold

  Scenario: FR-002 • System shows TCR usage health for the selected scope and period
    Then • System shows TCR usage health for the selected scope and period

  Scenario: FR-003 • System shows each branch's cash position against the configured thresholds
    Then • System shows each branch's cash position against the configured thresholds

  Scenario: FR-004 • System shows overview widgets that link to their detail pages
    Then • System shows overview widgets that link to their detail pages

  Scenario: FR-005 • System applies the tenant's configured thresholds and records the configuration version used for each computed figure
    Then • System applies the tenant's configured thresholds and records the configuration version used for each computed figure
```

## Traceability Matrix

| Requirement | Provenance | Scenario | Test Coverage |
| --- | --- | --- | --- |
| FR-001 | acceptance:ASTRA-5787:1 | Scenario 1 | Verify that • System shows each TCR/TCD device's health and downtime against the configured downtime threshold. |
| FR-002 | acceptance:ASTRA-5787:2 | Scenario 2 | Verify authorized in-scope behavior, denied out-of-scope access, and read-only constraints for FR-002. |
| FR-003 | acceptance:ASTRA-5787:3 | Scenario 3 | Verify that • System shows each branch's cash position against the configured thresholds. |
| FR-004 | acceptance:ASTRA-5787:4 | Scenario 4 | Verify that • System shows overview widgets that link to their detail pages. |
| FR-005 | acceptance:ASTRA-5787:5 | Scenario 5 | Verify that • System applies the tenant's configured thresholds and records the configuration version used for each computed figure. |
| GR-001..GR-031 | 31 Golden Repo statements (17 documents) | Not applicable | Engineering conformance check. |

## Open Questions

- OQ-001. Question: Naming of the TCR/TCD device health and usage pages is inconsistent across the source and 'TCD' is never defined. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-002. [BLOCKING] Question: Routes for Branch Cash Positioning and TCR Usage Health are not stated. _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions)_
- OQ-003. Question: Open question: whether the 97% uptime cutoff assumes wall-clock uptime, since uptime is computed clipped to branch location hours. _(Golden Repo: `products/cash-intelligence/data/device-health.md` — 8. Device health (BAP-21, BAP-85))_

Decisions needed before coding (not blocking):
- Decision needed: Backend ownership (build the backend or only consume it) (no verified Golden Repo statement settles it).
- Decision needed: Display formatting (no verified Golden Repo statement settles it).
- Decision needed: Loading and error states (no verified Golden Repo statement settles it).

Suggested questions (unverified, not blocking):
- SQ-001. What behavior defines "branch cash positioning" for this feature? Golden Repo notes the minimum working balance floor for rebalancing is undefined (OQ-008).
- SQ-002. Which routes serve the Branch Cash Positioning and TCR/TCD pages? Golden Repo OQ-004 states these routes are not defined.
- SQ-003. Which names are canonical for the page ("TCR Device Health" vs "TCR/TCD Maintenance Status")? Golden Repo OQ-003 notes inconsistent naming and that "TCD" is undefined.
- SQ-004. Confirm whether thresholds must come from tenant configuration with documented defaults and whether figures must carry the configuration version used (stated only in story technical considerations).
- SQ-005. Which application types (web, mobile, etc.) are in scope? None were selected in job settings.
- SQ-006. OQ-002 — The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's roles claim is kept only as an audit snapshot — Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) — products/cash-intelligence/architecture/identity-and-access.md _(Golden Repo: `products/cash-intelligence/architecture/open-questions.md` — What the architecture says about the business open questions; not selected by the model)_
- SQ-007. OQ-004 — Routes are stated only for the seven widget pages. What are the routes for Branch Cash Positioning, TCR Usage Health, Configure (v30: Settings) and Profile? Version 31 changed the seven widget routes (now under /cash/position and /cash/maintenance) but still states no others, and none for the Alert log (OQ-030). — REQ-CI-DASH-002 _(Golden Repo: `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — Open questions; not selected by the model)_

Resolved by a verified Golden Repo statement:
- RS-1. Which roles (operations user, Service Provider, scoped User) may view these pages, and how is scope applied? No permission evidence is owned. — resolved by GR-002, GR-003: GR-002: **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means nothing). GR-003: Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access; **service provider → none**.

## Source References

- feature:430944 — feature: As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances
- story:ASTRA-5787 — story: As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances
- acceptance:ASTRA-5787:1 — normative backlog acceptance obligation
- acceptance:ASTRA-5787:2 — normative backlog acceptance obligation
- acceptance:ASTRA-5787:3 — normative backlog acceptance obligation
- acceptance:ASTRA-5787:4 — normative backlog acceptance obligation
- acceptance:ASTRA-5787:5 — normative backlog acceptance obligation
- Selected guidance: `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md`
- Selected guidance: `products/cash-intelligence/architecture/identity-and-access.md`
- Selected guidance: `products/cash-intelligence/data/cash-facts.md`
- Selected guidance: `products/cash-intelligence/data/configuration-and-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md`
- Selected guidance: `products/cash-intelligence/domain/page-and-widget-catalog.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md`
- Selected guidance: `products/cash-intelligence/data/device-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md`
- Selected guidance: `products/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- Selected guidance: `products/cash-intelligence/architecture/api-contract.md`
- Selected guidance: `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md`

Generation status:
- Complete: every fragment was generated.
- Golden Repo retrieval: ok.
- Guidance statement(s) removed by the code check: 1.
- Guidance check: 40 verdict(s) logged; changed: 2 blocking item(s) made non-blocking; 5 suggestion(s) dropped.
