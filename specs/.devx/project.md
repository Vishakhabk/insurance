# Astra

> Auto-generated project context for AI-assisted development.
> Last updated: 2026-12-21

**Organization:** https://kinective-io.atlassian.net

## Development Methodology

This project follows **Spec-Driven Development (SDD)**.

Every feature has:
- `specs.md` — Full technical specification
- `requirements.md` — Implementation acceptance checklist
- `prompt.md` — Ready-to-use implementation prompt

## Features (32)

- **Verify readiness decisions are gated on agreed evidence and accountable approval** (0 user stories)
- **Verify unproduced artifacts are reported as gaps with specific downstream handoffs** (0 user stories)
- **Investigate artifact gaps and acceptance evidence needed for the production readiness gate and define downstream handoffs** (0 user stories)
- **Unsupported claims of BRD completeness or production readiness reach release approval** (1 user stories)
- **As a branch cash analyst, I want scoped visibility of current cash inventory across region, branch and device so that I can understand cash positions at a glance** (1 user stories)
- **As a branch cash analyst, I want to review historical end-of-day balances and replenishment history so that I can understand past cash movement by device** (1 user stories)
- **As a cash operations analyst, I want to analyze ATM usage and overstock by scope so that I can target cash reduction and reallocation** (0 user stories)
- **As a cash operations manager, I want to view branch cash positioning and cash orders by region and branch so that I can focus replenishment and ordering decisions** (0 user stories)
- **As a device operations user, I want to see TCR device health and usage with uptime and utilization classifications so that I can find imbalances and errors** (1 user stories)
- **As an Admin, User or Service Provider, I want every page, API, export, job, configuration screen and write restricted to my institution, tenant, location and serviced device models so that I only see and change what my role permits** (0 user stories)
- **As a user, I want TCR usage health views with scope and date selection so that I can see uptime, utilization, imbalances and errors for the devices I am allowed to view** (1 user stories)
- **Assess existing, integration and new-work dependencies and source-supported integrations for Cash Intelligence** (1 user stories)
- **Unsupported completeness or production-readiness claims and unverified Cash Intelligence dependencies and integrations** (0 user stories)
- **Enforce fail-closed, role- and scope-restricted access control for Admin, User and Service Provider across pages, APIs, exports, jobs, configuration and writes** (0 user stories)
- **As a platform operator, I want Cash Intelligence to ingest source data from Cash Optimizer/EJ and iQ so that every page is built on current, trustworthy data** (0 user stories)
- **As a user, I want to see cash and device data scoped to my region, branch or device so that I only see what I am entitled to** (0 user stories)
- **As a cash manager, I want to review historical end-of-day balances and replenishment so that I can understand cash movement over time** (1 user stories)
- **As an analyst, I want to analyse ATM usage and overstock so that I can spot hotspots, outliers and excess cash** (1 user stories)
- **As an operations user, I want to see TCR/TCD device health and branch cash positioning so that I can act on downtime and cash imbalances** (1 user stories)
- **As a signed-in user, I want to authenticate and select my tenant through the identity platform so that I reach only my institution's Cash Intelligence data** (0 user stories)
- **As a frontend developer, I want approved API and OpenAPI contracts for Cash Intelligence so that the user interface and services integrate against a stable interface** (0 user stories)
- **As an admin, I want to configure thresholds and receive alerts and exports so that Cash Intelligence reflects my institution's rules** (0 user stories)
- **As a product owner, I want all 84 canonical requirements and their acceptance criteria delivered as the functional baseline so that nothing in the approved scope is dropped** (0 user stories)
- **As a cash manager, I want a current device inventory with cash and device summaries at region, branch and device level so that I can see where cash and devices stand right now** (1 user stories)
- **As a cash manager, I want denomination charts with tooltips for the current inventory so that I can see how cash is split by denomination** (0 user stories)
- **As an operations user, I want to filter and search the current device inventory so that I can quickly find the devices I need to act on** (0 user stories)
- **As a cash manager, I want linked coin dispensers shown together with their parent devices so that I see the complete cash position of a device** (0 user stories)
- **As a cash manager, I want to review genuine historical end-of-day inventory trends and details for a selected date range so that I can understand how cash and devices stood at each close of business** (1 user stories)
- **As a cash manager, I want a denomination breakdown of historical end-of-day inventory so that I can see how cash was split by denomination on each date** (0 user stories)
- **As an operations user, I want to filter and search historical end-of-day inventory so that I can focus on the devices and locations I need to review** (1 user stories)
- **As a cash manager, I want to export historical end-of-day data as CSV and a printable report so that I can analyse and audit it outside the application** (1 user stories)
- **As a cash manager, I want to scope the ATM cash replenish history by region, branch or device and choose a date range so that I can focus on the ATMs and period I am responsible for** (1 user stories)

## Getting Started

1. Read this file for project context
2. Check `specs/.devx/workflow.md` for the development workflow
3. Review `specs/.devx/instruction.md` for architecture and multi-repo rules
4. Pick a feature from `specs/.devx/features.json`
5. Open the feature's `prompt.md` and use it with your AI assistant
6. Follow the spec and requirements to implement

## Project Structure

```
specs/
  .devx/
    project.md          ← You are here
    workflow.md          ← Development workflow
    features.json        ← Feature index (machine-readable)
    tracker.json         ← Code-generation execution status
    generation.json      ← Last generation metadata
    architecture.md      ← System architecture
    init.sh              ← Setup AI tool configs
  <feature-slug>/
    specs.md             ← Technical specification
    requirements.md      ← Implementation acceptance checklist
    prompt.md            ← Implementation prompt
```

## Prerequisites

The generated DevX command, tracking validator, and MCP server require Node.js:

- Node.js 20.19+, 22.12+, or 24+
- Bash
- npm (or the package manager selected by `init.sh`)

## AI Tool Setup

Run `bash specs/.devx/init.sh` after installing Node.js. The generated scripts
fail fast with the same version check if the prerequisite is missing or too old.

Run the init script to configure your AI tools automatically:

```bash
bash ./specs/.devx/init.sh
```

If you want execute permissions as well:

```bash
  chmod +x ./specs/.devx/init.sh && ./specs/.devx/init.sh
```

The script lists supported AI tools, lets you choose one, and creates only that tool's config files.
