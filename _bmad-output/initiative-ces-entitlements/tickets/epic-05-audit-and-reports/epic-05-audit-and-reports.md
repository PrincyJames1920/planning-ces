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

## Stories
- **US-009 [BE]:** Audit Log Synthesizer & Reports Query Service
- **US-010 [FE]:** Audit & Reports Dashboard & Visualization UI
