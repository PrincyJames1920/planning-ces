---
type: epic
title: "EPIC-04: Check entitlement (decision engine + popup)"
parent: initiative-ces-entitlements
status: in-progress
refined: true
after: []
covers:
  - PRD-023
  - PRD-024
  - PRD-025
  - PRD-026
  - PRD-027
  - PRD-028
  - NFR-003
  - NFR-007
---

# EPIC-04: Check entitlement (decision engine + popup)

## Summary
Delivers the core real-time entitlement evaluation engine (`POST /api/v1/entitlements/check`) and the user-facing Check Entitlement modal popup. Evaluates transaction requests against pure deterministic domain rules (Rules 1-6), references static aggregated daily usage, generates synchronous check audit records with correlation tracking, guarantees sub-second response times (< 1000 ms), and maintains non-mutating idempotent behavior.

## Traces
- **Traces:** EPIC-04 -> PRD-023, PRD-024, PRD-025, PRD-026, PRD-027, PRD-028, NFR-003, NFR-007

## Decisions
- **Decision: 2026-11-30** - Check Entitlement is a modal popup component mounted in the app shell, accessible from both the directory table rows and the edit screen. The old `/edit?check=1` route is deprecated per AD-4.
- **Decision: 2026-11-30** - Decision engine reason codes are strictly standardized to `NO_ENTITLEMENT`, `NOT_ELIGIBLE`, `EXCEEDS_PER_TXN_LIMIT`, `EXCEEDS_DAILY_LIMIT`, `ALLOWED`, and `SYSTEM_ERROR` per AD-1.
- **Decision: 2026-11-30** - Checking an entitlement is strictly non-mutating: checks evaluate against static seed usage (`usage.json`) and do not advance daily aggregate usage counters per PRD-025.

## Stories
- **US-007 [BE]:** Entitlement Decision Engine & Check Audit Service
- **US-008 [FE]:** Check Entitlement Modal Popup Component
