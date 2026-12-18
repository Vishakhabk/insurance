# Architecture — Astra

> Auto-generated architecture overview. Update this file as the system evolves.

## Feature Map

### [ASTRA-5730] Verify a model A to model B selection change replaces DEV-1001's current split with model B's run rows
- 1 user stories
- Stories: [ASTRA-5730] Verify a model A to model B selection change replaces DEV-1001's current split with model B's run rows

### [ASTRA-5730] Verify a TEN-A selection change rebuilds only TEN-A's split and leaves TEN-B's device_forecast_denom_current rows unchanged
- 1 user stories
- Stories: [ASTRA-5730] Verify a TEN-A selection change rebuilds only TEN-A's split and leaves TEN-B's device_forecast_denom_current rows unchanged

### E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display
- 1 user stories
- Stories: E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display

### As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness
- 1 user stories
- Stories: As a release approver, I want production readiness decided only on agreed acceptance evidence and accountable approval so that neither a BRD nor generated code alone is treated as proof of readiness

### As a delivery lead, I want every artifact that cannot be produced in the current generation step identified as a gap with a specific downstream handoff so that nothing is claimed to exist that does not
- 1 user stories
- Stories: As a delivery lead, I want every artifact that cannot be produced in the current generation step identified as a gap with a specific downstream handoff so that nothing is claimed to exist that does not

### Verify readiness decisions are gated on agreed evidence and accountable approval
- 1 user stories
- Stories: Verify readiness decisions are gated on agreed evidence and accountable approval

### Verify unproduced artifacts are reported as gaps with specific downstream handoffs
- 1 user stories
- Stories: Verify unproduced artifacts are reported as gaps with specific downstream handoffs

### Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs
- 1 user stories
- Stories: Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs

### Unsupported claims of BRD completeness or production readiness reach release approval
- 1 user stories
- Stories: Unsupported claims of BRD completeness or production readiness reach release approval

### As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance
- 1 user stories
- Stories: As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance

### As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device
- 1 user stories
- Stories: As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device

### As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation
- 1 user stories
- Stories: As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation

### As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions
- 1 user stories
- Stories: As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions

### As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors
- 1 user stories
- Stories: As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors

### As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits
- 1 user stories
- Stories: As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits

### As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view
- 1 user stories
- Stories: As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view

### Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence
- 1 user stories
- Stories: Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence

### Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations
- 1 user stories
- Stories: Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations

### Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes
- 1 user stories
- Stories: Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes

### As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data
- 1 user stories
- Stories: As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data

### As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to
- 1 user stories
- Stories: As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to

### As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time
- 1 user stories
- Stories: As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time

### As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash
- 1 user stories
- Stories: As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash

### As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances
- 1 user stories
- Stories: As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances

### As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data
- 1 user stories
- Stories: As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data

### As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface
- 1 user stories
- Stories: As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface

### As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules
- 1 user stories
- Stories: As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules

## Guidelines

- Follow the specs in each feature folder for implementation details
- Each feature should be independently deployable where possible
- Shared logic should be extracted into common modules
- Follow the project's established patterns and conventions


## Data Models

> Document key data models here as they are implemented.

## API Contracts

> Document API endpoints here as they are implemented.

## Integration Points

> Document external integrations and dependencies here.
