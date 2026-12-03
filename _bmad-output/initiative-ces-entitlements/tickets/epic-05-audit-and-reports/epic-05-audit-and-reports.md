---
type: epic
title: "EPIC-05: Audit and reports"
parent: initiative-ces-entitlements
status: in-progress
refined: true
after: []
covers:
  - PRD-029
  - PRD-030
  - PRD-031
  - PRD-032
  - PRD-033
  - PRD-034
  - NFR-005
  - NFR-006
---

# EPIC-05: Audit and reports

## Summary
Delivers the consolidated reporting and audit inspection capability (`GET /api/v1/reports`) and the Audit & Reports user interface (`/reports`). Aggregates 30-day relative synthetic operational audit logs with canonical seed events, calculates summary KPI metrics, generates daily check volume breakdowns for visualization, enforces client authorization scoping and own-login session isolation, preserves append-only immutability, and provides user feedback on export placeholders.

## Traces
- **Traces:** EPIC-05 -> PRD-029, PRD-030, PRD-031, PRD-032, PRD-033, PRD-034, NFR-005, NFR-006

## Decisions
- **Decision: 2026-11-30** - Reports data is served via a single unified endpoint `GET /api/v1/reports` combining summary metrics, daily check time-series buckets, and filtered audit log events per AD-8.
- **Decision: 2026-11-30** - Relative audit log synthesizer generates 30 days of synthetic event history calculated relative to `now()` on backend boot, including 4 canonical records on the current calendar day per PRD-029.
- **Decision: 2026-11-30** - Audit logs are strictly append-only and immutable; no modification or deletion endpoints exist per AD-6.
- **Decision: 2026-11-30** - Export CSV/PDF and NewRelic links are interactive placeholders displaying a "Coming soon" toast notification per PRD-037.
- **Decision: 2026-12-01** - US-010 replan: filter bar starts with no auto-filled values (Client, Account #, Event Type show placeholders; Date Range stays "Last 7 days"), filter labels are visually hidden so they never overlap input text, and filter controls follow the DESIGN.md 3.4 input style. The chart and Audit Trail load on mount with no filters, per EXPERIENCE 9.1. This is a contained conformance fix to US-010 AC-094..AC-095, with no re-slice, no companion change, and no state change.
- **Decision: 2026-12-02** - US-010 replan 2: filter fields keep inline placeholders with no visible labels above them, as the approved screenshot and DESIGN.md 3.11 show (the user chose this over visible labels). The Entitlement Checks chart Y-axis gets a fixed 40px width so tick labels stay inside the card. The Audit Trail gets a sticky-header inline scroll region, and it shares the chart's 280px body height. Export CSV and Export PDF drop the MUI shadow and use 500 weight to match the screenshot. Contained change to US-010 presentation only, with no re-slice, no companion change, and no state change.
- **Decision: 2026-12-03** - US-010 replan 3: the dashboard grid uses `minmax(0, 1fr)` columns and its children may shrink (`minWidth: 0`), so the chart and Audit Trail stay inside their columns with no horizontal or vertical overflow. The chart top margin is 16px so the top Y-axis tick isn't clipped. Contained presentation change, with no re-slice, no companion change, and no state change.

## Stories
- **US-009 [BE]:** Audit Log Synthesizer & Reports Query Service
- **US-010 [FE]:** Audit & Reports Dashboard & Visualization UI
