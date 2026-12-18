# awsqa181226

> Auto-generated project context for AI-assisted development.
> Last updated: 2026-12-18

**Organization:** https://test-jira-yk.atlassian.net

## Development Methodology

This project follows **Spec-Driven Development (SDD)**.

Every feature has:
- `specs.md` — Full technical specification
- `requirements.md` — Implementation acceptance checklist
- `prompt.md` — Ready-to-use implementation prompt

## Features (33)

- **As a cash operations user, I want a Dashboard with seven summary widgets so that I can see cash operations across all views at a glance** (1 user stories)
- **As a cash operations user, I want the dashboard widgets to rearrange to my screen size so that I can read them on any device** (0 user stories)
- **As a cash operations user, I want each dashboard widget to open its detail page so that I can drill into the underlying figures** (1 user stories)
- **As a cash operations user, I want the Historical EOD inventory widget to open the Historical EOD inventory detail page at /historical so that I can drill into end-of-day balance trends** (1 user stories)
- **As a cash operations user, I want the ATM cash replenish history widget to open its detail page at /replenish-history so that I can review replenishment history for my ATMs** (1 user stories)
- **As a cash operations user, I want the Cash order management widget to open its detail page at /forecasting so that I can manage cash orders** (1 user stories)
- **As an analyst, I want the Overstock analysis widget to open its detail page at /overstock so that I can analyze excess cash** (0 user stories)
- **As a service coordinator, I want the TCR device health widget to open its detail page at /health so that I can review device health and log service records** (1 user stories)
- **As a cash operations user, I want the Device usage widget to open its detail page at /usage so that I can review how devices are used** (1 user stories)
- **As a cash operations user, I want the Current device inventory widget to show total cash across all devices so that I can see overall cash position at a glance** (1 user stories)
- **As a cash operations user, I want the Current device inventory widget to list the top 3 devices by cash on hand so that I can see where most cash is held** (1 user stories)
- **As a cash operations user, I want the Historical EOD inventory widget to chart end-of-day cash by region over the last 10 days so that I can see regional trends** (1 user stories)
- **As a cash operations user, I want the ATM cash replenish history widget to show flagged ATM count and unscheduled order cost for the last 90 days so that I can spot costly replenishment patterns** (1 user stories)
- **As a cash operations user, I want the ATM cash replenish history widget to list the top 3 flagged ATMs so that I can see which machines drive unscheduled orders** (1 user stories)
- **As a cash operations user, I want the Cash order management widget to list ATMs that need loading so that I can order cash before they run empty** (0 user stories)
- **As a cash operations user, I want the Cash order management widget to list ATMs whose bill acceptor is nearly full so that I can schedule emptying** (0 user stories)
- **As an analyst, I want the Overstock analysis widget to show total cash overage and flagged device count so that I can size the excess cash problem** (1 user stories)
- **As an analyst, I want the Overstock analysis widget to list the 3 worst average discrepancies so that I can target the most overstocked devices** (1 user stories)
- **As a service coordinator, I want the TCR device health widget to show Downtime, Maintenance and Proactive counts so that I can see service workload at a glance** (1 user stories)
- **As a service coordinator, I want the TCR device health widget to list the TCR devices with the longest current downtime so that I can prioritise service** (1 user stories)
- **As a cash operations user, I want a denomination stacked bar chart on the Current Device Inventory page so that I can see the dollar breakdown of cash by denomination** (1 user stories)
- **As a cash operations user, I want a tooltip on denomination chart bars so that I can read exact dollar values per denomination and the bar total** (1 user stories)
- **As a cash operations user, I want a Device Type selector on the Current Device Inventory page so that I can focus on ATMs, TCRs or both at every drill level** (0 user stories)
- **As a cash operations user, I want Coin Dispenser inventory rolled into its linked TCR so that I see one entry per TCR with its full cash position** (1 user stories)
- **As a cash operations user, I want to search the Current Device Inventory by name so that I can quickly find a region, branch or device** (1 user stories)
- **As an Admin, I want to open every analytics page in My institution and the Admin section without branch or site restriction so that I can oversee cash operations across the whole institution** (1 user stories)
- **As a User, I want to view all My institution analytics pages scoped to my assigned branches and sites so that I only see cash data for the locations I am responsible for** (1 user stories)
- **As an Admin, I want every Settings change checked against my Admin role and recorded with my identity so that configuration changes are authorised and traceable** (0 user stories)
- **As an Admin, I want roles and branch or site access to be held and managed in Cash Intelligence so that access is controlled consistently regardless of the sign-in provider's role claims** (0 user stories)
- **As a signed-in user, I want to see my initials avatar, name and role chip at the top of my Profile page so that I can confirm which account I am using** (0 user stories)
- **As a signed-in user, I want to view my Email, Phone and Role as read-only fields on my Profile page so that I can check my account details without changing them** (1 user stories)
- **As a signed-in user, I want to see which branches and sites I have access to on my Profile page so that I understand the scope of data I can view** (0 user stories)
- **As a cash operations user, I want a TCR with a linked Coin Dispenser to show '(+ coins)' after its device label so that I can tell at a glance that its figures include coin** (1 user stories)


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

## AI Tool Setup

Run the init script to configure your AI tools automatically:

```bash
bash ./specs/.devx/init.sh
```

If you want execute permissions as well:

```bash
  chmod +x ./specs/.devx/init.sh && ./specs/.devx/init.sh
```

The script lists supported AI tools, lets you choose one, and creates only that tool's config files.
