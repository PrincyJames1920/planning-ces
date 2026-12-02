---
title: 'US-004 [FE]: Entitlements directory screen'
type: feature
ticket: '2'
created: '2026-12-02'
status: built
baseline_revision: '6e7840ae40bdd3666b993dea8596aae161348934'
route: full
route_source: pinned
risk: medium
review: thorough
review_source: pinned
lenses_ran:
  - blind-hunter
  - edge-case-hunter
  - verification-gap
  - intent-alignment
review_loop_iteration: 0
context:
  - ux/ux-system-ces-entitlements/DESIGN.md
  - ux/ux-system-ces-entitlements/EXPERIENCE.md
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - docs/governance.md
  - _bmad-output/initiative-ces-entitlements/tickets/epic-02-entitlement-directory-and-search/tickets/story-us-004-fe-entitlements-screen.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The `/entitlements` route in `../frontend-ces` currently renders a static placeholder, leaving bank operators unable to view, search, filter, sort, page, or trigger Edit/Check actions on client entitlements.

**Approach:** Implement the `/entitlements` directory screen in `../frontend-ces` on branch `feature/US-004-entitlements-directory` using TanStack Query + `httpClient.ts` against the US-003 API (`/api/v1/entitlements`, `/api/v1/ref/clients`), a 9-column sortable MUI table, `FilterPopover` (`EXPERIENCE.md #filter-panel`), numbered pager, `formatCurrency` (`AD-3`), and the `CheckEntitlementModal` shell + pre-fill (`src/features/entitlement-check/`), with Vitest + RTL + MSW tests proving `AC-032`..`AC-041` at >= 80% coverage.

## Boundaries & Constraints

**Always:**
- All code lives in `../frontend-ces` on branch `feature/US-004-entitlements-directory` created from `main` (`6e7840a`); commits start with `US-004:`. Do not modify `../backend-ces` or create `frontend/` in `planning-ces`.
- Reuse US-002's `httpRequest` (`src/shared/api/httpClient.ts`), `AuthProvider`, `AppShell`, `cesTheme` / `CES_TOKENS`, and Vitest + MSW test harness; no `fetch`/`axios` in JSX components (`ARCH-13`); TanStack Query for server state (`ARCH-12`).
- Exact US-003 API contract: `GET /api/v1/entitlements?search&client&channel&paymentType&sort=<field>,asc|desc&page&size` (0-based `page`, `size=10`), `GET /api/v1/ref/clients`; allowed sort fields: `client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`, `deploymentId`.
- Currency formatting (`AD-3`, `UI-04`): US dollars with thousands separators, omitting zero cents (`"$25,000"`, `"$25,000.50"`).
- Check modal (`AC-041`): modal shell + pre-fill only in `src/features/entitlement-check/`; pre-fills `Account #` and `Payment Type` from the clicked row (not hard-coded `"RTP"`), `Amount` blank & focused; clicking `"Check"` shows `"Check simulation available in EPIC-04"` with zero backend requests.
- Every `AC-032`..`AC-041` proven by Vitest + RTL + MSW tests naming the AC id and `US-004` (`TEST-05`, `TEST-08`); `npm run lint && npm run typecheck && npm test` green with coverage >= 80% (`TEST-07`).

**Never:**
- Do not implement Create/Edit Entitlement forms (`EPIC-03`) — `/entitlements/new` and `/entitlements/:id/edit` remain `PlaceholderView` routes.
- Do not call `POST /api/v1/entitlements/check` or implement decision evaluation (`EPIC-04 / US-008`).
- Never display `"Showing 1-N of M"` pager text (`EXPERIENCE.md` 5.1).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| AC-032 Header & Create | Authenticated visit to `/entitlements` | `"Entitlements"` heading + `"+ Create Entitlement"` button -> navigates to `/entitlements/new` | N/A |
| AC-033 Search | Type `"1234"` in `"Search account or client"`, press `Enter` or click search icon | Calls `GET /api/v1/entitlements?search=1234&...` (`page` resets to `0`) | API error renders inline `Alert` |
| AC-034 Filter popover | Open filter popover (`GET /api/v1/ref/clients`) | Client, Channel (filtered by selected Client), Payment Type (`All`, `RTP`) dropdowns + `Clear Filters` & `Apply` | N/A |
| AC-035 / AC-036 Table | Seeded entitlements loaded | 9 columns (`Client`, `Account`, `Channel`, `Product Eligibility`, `Payment Type`, `Per Transaction Limit`, `Day Limit`, `Deploy`, `Actions`); USD formatting; deployment badge or `"—"` | Loading skeleton/indicator while fetching |
| AC-037 Two-state sort | Click any of the 8 sortable column headers | Toggles `asc` <-> `desc` via `sort=<field>,<dir>` (default `client,asc`), `page` resets to `0`, no 3rd unsorted state | N/A |
| AC-038 Pager | Multi-page response (`totalPages > 1`) | Numbered `[<] [1] [2] [>]` pager without `"Showing ..."` text | N/A |
| AC-039 Empty state | Query returns `content: []` | Centered `"No entitlements found"` + `"Clear all filters"` button resetting search & filters | N/A |
| AC-040 Row Edit | Click Edit icon on row `1234-RTP` | Navigates to `/entitlements/1234-RTP/edit` | N/A |
| AC-041 Check modal | Click Check icon on row, then click `"Check"` | Opens `CheckEntitlementModal` over `/entitlements` pre-filled with row's `accountNumber` & `paymentType`, `Amount` blank; `"Check"` shows `"Check simulation available in EPIC-04"` with 0 backend calls | `Escape` or `"✕"` closes modal |

</frozen-after-approval>

## Code Map

- `../frontend-ces/src/shared/utils/formatters.ts` -- `formatCurrency(amount)` (`AD-3`, `UI-04`)
- `../frontend-ces/src/features/entitlements/types/entitlement.types.ts` -- `EntitlementResponse`, `PagedEntitlementResponse`, `ClientResponse`, `EntitlementSearchParams`, `EntitlementSortField`
- `../frontend-ces/src/features/entitlements/api/entitlementsApi.ts` -- `getEntitlements(params)` and `getClients()` via `httpRequest`
- `../frontend-ces/src/features/entitlements/hooks/useEntitlements.ts` -- TanStack Query hooks (`useEntitlementsQuery`, `useClientsQuery`)
- `../frontend-ces/src/features/entitlements/components/FilterPopover.tsx` -- `320px` filter popover (`Client`, `Channel`, `Payment Type`, `Clear Filters`, `Apply`)
- `../frontend-ces/src/features/entitlements/components/EntitlementTable.tsx` -- 9-column sortable table, eligibility chips, deployment badge/`"—"`, Edit & Check row actions, empty state
- `../frontend-ces/src/features/entitlements/components/DirectoryPagination.tsx` -- Numbered MUI `Pagination` without `"Showing ..."` text
- `../frontend-ces/src/features/entitlements/components/EntitlementsDirectoryView.tsx` -- Directory header, search bar, filter trigger, table, pager, and `CheckEntitlementModal` state
- `../frontend-ces/src/features/entitlement-check/components/CheckEntitlementModal.tsx` -- Reusable `400px` modal shell pre-filled from clicked row (`accountNumber`, `paymentType`, blank `Amount`, EPIC-04 placeholder notice)
- `../frontend-ces/src/app/App.tsx` -- Replace `/entitlements` placeholder with `<EntitlementsDirectoryView />`
- `../frontend-ces/src/test/handlers.ts` & feature `*.test.tsx` -- MSW handlers for `/api/v1/entitlements` & `/api/v1/ref/clients` + Vitest tests (`AC-032`..`AC-041`)

## Tasks & Acceptance

**Execution:**
- [x] `../frontend-ces/` (git) -- Create branch `feature/US-004-entitlements-directory` from clean `main` (`6e7840a`) -- Isolates US-004 work per `PR-01` / `AD-17`.
- [x] `../frontend-ces/src/shared/utils/formatters.ts` & `src/features/entitlements/{types,api,hooks}/` -- Implement `formatCurrency`, US-003 DTO types, `entitlementsApi`, and TanStack Query hooks -- Establishes typed API access and `AD-3` formatting.
- [x] `../frontend-ces/src/features/entitlement-check/components/CheckEntitlementModal.tsx` -- Build accessible `400px` modal shell pre-filled with row's `accountNumber` and `paymentType` and EPIC-04 placeholder notice -- Satisfies `AC-041` without crossing into `EPIC-04`.
- [x] `../frontend-ces/src/features/entitlements/components/` & `src/app/App.tsx` -- Build `FilterPopover`, `EntitlementTable`, `DirectoryPagination`, `EntitlementsDirectoryView`, and wire `/entitlements` in `App.tsx` -- Satisfies `AC-032`..`AC-040`.
- [x] `../frontend-ces/src/test/handlers.ts`, `src/shared/utils/formatters.test.ts`, `EntitlementsDirectoryView.test.tsx`, `CheckEntitlementModal.test.tsx` -- Add MSW handlers and Vitest + RTL tests covering `AC-032`..`AC-041` (`TEST-08`) with >= 80% coverage (`TEST-07`) -- Proves all ACs and quality gates.

**Acceptance Criteria:**
- Given `../frontend-ces` on branch `feature/US-004-entitlements-directory`, when `npm run lint`, `npm run typecheck`, and `npm test` run, then all pass with zero errors and >= 80% coverage.
- Given the US-003 backend running on `:8080` and `npm run dev` on `:5173`, signing in lands on `/entitlements` showing the seeded 9-column directory, working search/filter/sort/pager, Edit navigation, and Check modal pre-fill.

## Implementation Notes

## Plan Change Log

## Review Triage Log

- **Pass 1 (`thorough`: `blind-hunter`, `edge-case-hunter`, `verification-gap`, `intent-alignment`):** 0 high, 5 medium, 5 low, 5 false, 2 low-reject.
  - `medium` | `patch` | `EntitlementsDirectoryView.tsx`: Renders `"No entitlements found"` empty table simultaneously with API error `Alert` when `isError && !data`. Patched to suppress table/pager on error and show Retry.
  - `medium` | `patch` | `FilterPopover.tsx`: `Clear Filters` calls `onClear()` while leaving popover open, mutating parent state before `Apply`/dismiss. Patched to close popover on `Clear Filters` (and guard out-of-range Select values).
  - `medium` | `patch` | `EntitlementsDirectoryView.test.tsx`: `AC-034` did not assert `channel` & `paymentType` query params; `AC-039` did not apply a popover filter before `"Clear all filters"`. Patched.
  - `medium` | `patch` | `CheckEntitlementModal.test.tsx`: Reopening modal with different props after submit was untested. Patched.
  - `low` | `patch` | `EntitlementsDirectoryView.tsx`: Reading `filterButtonRef.current` in render, `page={data?.number ?? page}` lag during `keepPreviousData`, and ignored `useClientsQuery()` error. Patched.
  - `low` | `patch` | `formatters.ts`, `DirectoryPagination.tsx`, `EntitlementTable.tsx`: `-0` formatting (`-$0`), out-of-range `page` clamp, and empty `productEligibility` fallback/key. Patched.
  - `false` | `reject` | `CheckEntitlementModal` submit validation (`EPIC-04` scope), `FilterPopover` `"All"`/`"RTP"` (`EXPERIENCE.md` §6.1), empty-state `"Clear all filters"` (`EXPERIENCE.md` §5.2), `App.tsx` route tests (covered in US-002).
  - `low` | `reject` | URL query param state, `AbortSignal`/`staleTime`, MUI `PaperProps`/`InputProps`.

## Design Notes

- **Scope Trim (`CODE-09`):** Drop `getDeployments()` and `DeploymentResponse` from US-004 (unused here; EPIC-03 adds them when creating/editing deployments).
- **Conjunctive Search + Filters & Page Reset:** `search` and filter dropdowns (`client`, `channel`, `paymentType`) combine conjunctively — searching preserves applied filters and applying/clearing filters preserves `search` text (only `"Clear all filters"` in the empty state resets both). Reset `page` to `0` on `Apply`, `Clear Filters`, search submit, and sort changes.
- **Held Clients Scope in Filter (`PRD-010`, `AC-034`):** Limit Filter `Client` dropdown options to the signed-in user's `heldClients` from `AuthProvider` (filtering `/api/v1/ref/clients` by `user.heldClients`); add an `AC-034` test with a user holding only `["Qualia"]`. (`/ref/clients` returning all clients is a backend follow-up outside this story.)
- **TanStack Query Continuity:** Configure `useEntitlementsQuery` with `placeholderData: keepPreviousData` so paging and sorting do not flash an empty table.
- **Check Modal Focus Management (`UI-01`, `AC-041`):** `CheckEntitlementModal` traps focus while open (MUI `Dialog`) and returns focus to the triggering Check icon button on close (tested in `AC-041`).
- **PRD Precedence for `AC-034` and `AC-039` (`docs/governance.md`):**
  - `AC-034`: Story text mentions multi-select client checkboxes, whereas `PRD-011`, `EXPERIENCE.md #filter-panel`, and the US-003 backend contract specify single-value **Client**, **Channel**, and **Payment Type** (`All`, `RTP`) dropdowns with **Clear Filters** and **Apply** (where `Channel` options dynamically follow the selected `Client`). Implemented per `PRD-011` / `EXPERIENCE.md`, and `AC-034` tests assert the dropdown + cascading channel + Apply/Clear behavior.
  - `AC-039`: Story text mentions `"No entitlements found matching your search"`, whereas `PRD-013` / `EXPERIENCE.md` §5.2 specify `"No entitlements found"` with a `"Clear all filters"` action. Implemented per `PRD-013` / `EXPERIENCE.md`, and `AC-039` tests assert `"No entitlements found"` and `"Clear all filters"`.
- **Check Modal Boundary (`AC-041` vs. `EPIC-04 / US-008`):** `CheckEntitlementModal` accepts `accountNumber` and `paymentType` from the clicked row (no hard-coded `"RTP"`), renders `Account #`, `Payment Type` (read-only), and `Amount` (blank, auto-focused), and on `"Check"` click displays `"Check simulation available in EPIC-04"` without issuing any network call.

## Verification

**Commands:**
- `npm run lint && npm run typecheck && npm test` (in `D:\BankUnited-CES\frontend-ces`) -- expected: exit 0, zero lint/TS errors, all `AC-032`..`AC-041` tests pass, coverage >= 80%.
