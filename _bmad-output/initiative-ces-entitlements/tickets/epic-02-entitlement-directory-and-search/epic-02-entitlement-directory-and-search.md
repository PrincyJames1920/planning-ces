---
type: epic
title: "EPIC-02: Entitlement directory and search"
parent: initiative-ces-entitlements
status: in-progress
refined: true
covers:
  - PRD-010
  - PRD-011
  - PRD-012
  - PRD-013
  - PRD-014
  - PRD-015
  - PRD-036
  - NFR-004
after: []
---

# EPIC-02: Entitlement directory and search

Traces: PRD-010..PRD-015, PRD-036, NFR-004

## Description

EPIC-02 delivers the core entitlement catalog directory and search capabilities across backend and frontend. On the backend, it implements in-memory repository loading of the baseline seed catalog (`entitlements.json`), multi-tenant client scope filtering based on authenticated user context, full search and filtering (`search`, `client`, `channel`, `paymentType`), server-side column sorting (`sort=<field>,asc|desc` before pagination per `PRD-036`), numbered pagination, single entitlement lookup by composite slug `{accountNumber}-{paymentType}`, and reference data endpoints (`/api/v1/ref/clients`, `/api/v1/ref/deployments`). On the frontend, it delivers the `/entitlements` directory screen featuring top action button `+ Create Entitlement`, search input executing on Enter, filter panel popover, sortable 9-column table headers with two-state toggle, numbered pager, row Edit navigation, and row Check icon opening the simulation modal popup directly over the list view.

## Outcome

Bank operators can inspect, search, filter, and sort client account entitlements across their assigned organizations with sub-500ms responsiveness, seamlessly transitioning to editing or pre-flight check simulation.

## Requirements

- **R1 (PRD-010, PRD-012, AD-5, AD-10):** Seed data bootstrap and multi-tenant client scope enforcement restricting directory access to user-held client organizations (Qualia, SoftPro).
- **R2 (PRD-011, PRD-036, NFR-004):** Text search (Account # or Client) combined conjunctively with dropdown filters (Client, Channel, Payment Type), and server-side single-column sorting (ascending/descending toggle) evaluated before pagination.
- **R3 (PRD-013, AD-3):** Numbered pagination with fixed page size of 10 rows, omission of "Showing 1-N of M" status text, empty state handling ("No entitlements found"), and standard US dollar currency formatting without zero cents.
- **R4 (PRD-014, PRD-015, AD-4):** Single entitlement resolution by composite slug `{accountNumber}-{paymentType}` and row action triggers: Edit pencil icon navigating to `/entitlements/:id/edit` and Check circle-check icon opening the modal simulation popup over the current list.
- **R5 (PRD-011, PRD-017, API-01):** Reference data endpoints delivering client organizations, associated channels, and recognized deployment IDs (`D1234`, `D5678`).

## Constraints

- Server-side sorting allows only valid fields: `client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`, `deploymentId`; unknown fields return HTTP 400 ProblemDetail (`PRD-036`).
- Default sorting order is `client,asc` then `accountNumber,asc`.
- Free-text searches and directory queries do NOT generate audit records (`NFR-006`, `ARCH-16`).
- Resource identifier format strictly adheres to composite slug `{accountNumber}-{paymentType}` (`AD-4`).

## Done when

1. `GET /api/v1/entitlements` returns seeded rows for Qualia (1234, 4567) and SoftPro (8901), scoped to authenticated user's held clients.
2. Server-side sorting correctly reorders records ascending and descending across all allowed columns before paging is applied.
3. `/entitlements` UI renders 9 columns with formatted currency values, sort arrows, and numbered pager.
4. Entering an account number in search and pressing Enter instantly filters table rows; filter popover applies conjunctive criteria.
5. Clicking row Edit icon navigates to edit view; clicking row Check icon opens modal simulation popup pre-filled with account and payment type without page navigation.

## Boundaries

- Must not change: Free-text searches are explicitly not audited.
- Touch point: `backend/src/main/java/com/bank/ces/entitlements/api/controller/EntitlementController.java`
- Touch point: `frontend/src/features/entitlements/` — Directory view, table, filter panel components.

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-010..PRD-015, PRD-036, NFR-004)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-3, AD-4, AD-10, AD-13, Section 7 API Table)
- design — ux/ux-system-ces-entitlements/DESIGN.md (Tables, Badges, Typography)
- design — ux/ux-system-ces-entitlements/EXPERIENCE.md (#entitlements-list, #filter-panel)
- governance — docs/governance.md (API-01, API-04, API-08, UI-01..04, TEST-04)

## Notes

- Decision: Row 1234 Day Limit is $250,000 per PRD-012; design mock-up $25,000 is rejected as a typo.
- Decision: Numbered pager removes "Showing 1-N of M" text per approved UX design.
