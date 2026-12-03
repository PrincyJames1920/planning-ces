---
title: 'US-010 [FE] Audit & Reports dashboard & visualization UI'
type: feature
ticket: 'story-us-010-fe-audit-reports-screen'
created: '2026-12-03'
status: in-progress
baseline_revision: 'efcb69474b5a323c6240bb258917ab2ab912016a'
route: full
route_source: pinned
risk: medium
review: thorough
review_source: pinned
lenses_ran: []
review_loop_iteration: 0
context:
  - 'ux/ux-system-ces-entitlements/DESIGN.md'
  - 'ux/ux-system-ces-entitlements/EXPERIENCE.md'
  - 'ux/screenshots/audit & reports.png'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `/reports` is still a placeholder. Auditors and admins cannot see check volume, allow/deny outcomes, limit changes, or the audit trail.

**Approach:** Build the screenshot-aligned dashboard under `src/features/reports/` on the shared `httpClient`. Filters are applied only by Search, with one `GET /api/v1/reports` per apply. Tiles, chart, and table all come from that one response. Recharts 2.15.1 is the only new dependency.

## Boundaries & Constraints

**Always:** Styling comes from `theme.ts` tokens only, with no hex in components. Client filter sends the client NAME (audit `clientId` stores names, e.g. `"Qualia"` in `audit-seed.json:51`). Omit empty params. Export and Observability only show "Coming soon" through the existing AppShell Snackbar. Local time format `MMM d, HH:mm`. Do not change `Sidebar.tsx`, `TopBar.tsx`, or `BrandWordmark.tsx`. Do not change global `palette.success` / `palette.error` or shared table styles. Commits start with `US-010:`.

**Never:** No second HTTP client, no second toast system, no fetch on filter change, no `from`/`to` params, no rate or `activeEntitlements` on screen, no export download, no navigation from Observability. Do not touch the US-006 form work. No BankUnited logo.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Mount | Defaults: `dateRange=7d`, no client/account/eventType | One GET with `dateRange=7d&page=0&size=20`; skeletons, then tiles, chart, table | Error Alert + Retry |
| Search with Client=Qualia, Event=CHECK | Filters changed | One GET with `client=Qualia&eventType=CHECK&dateRange=7d&page=0&size=20` | 400 shows server detail |
| Filter change, no Search | Date/Client/Account/Event edited | No request sent | n/a |
| Empty range | `dailyChecks` all zero, `auditLog` empty | Zero-filled bars, "No checks in this period", "No audit events found" | n/a |
| Server 500 | Any apply | Error Alert with detail; Retry re-runs last applied filters | Stale data not shown as fresh |
| 401 | Session expired | Existing session-expiry handling | Existing handler |

</frozen-after-approval>

## Code Map

- `Frontend-ces/src/app/App.tsx:41-43` -- `/reports` route using `PlaceholderView`; replace with `ReportsDashboardView`.
- `Frontend-ces/src/shared/components/layout/AppShell.tsx` -- owns `comingSoonOpen` Snackbar, triggered by `TopBar.onShowComingSoon`. Expose `showComingSoon` through `<Outlet context>` so reports reuses it. Do not add a second toast.
- `Frontend-ces/src/shared/theme/theme.ts` -- `CES_TOKENS` and `cesTheme`. Add `reports` tokens (`checks`, `allowed`, `denied`, `changes`, `chartAllowed` #0994DC, `chartDenied` #FF2563, tile backgrounds).
- `Frontend-ces/src/shared/utils/formatters.ts` -- add `formatAuditTimestamp(iso)` returning `MMM d, HH:mm` local time.
- `Frontend-ces/src/shared/api/httpClient.ts` -- `httpRequest`, `ProblemDetailError`. Reused as is.
- `Frontend-ces/src/features/entitlements/api/entitlementsApi.ts:45` -- `getClients()`. Reuse for the Client dropdown; do not duplicate.
- `Frontend-ces/src/test/handlers.ts` -- MSW handlers and `mockClients`. Add `GET /api/v1/reports`.
- `Frontend-ces/src/test/setup.ts` -- add a `ResizeObserver` stub for Recharts.
- `Frontend-ces/src/test/renderWithProviders.tsx` -- use with `initialEntries: ['/reports']`.
- `backend-ces/.../api/controller/ReportController.java` -- params `dateRange`, `client`, `account`, `eventType`, `page`, `size`.
- `backend-ces/.../application/service/GetReportsUseCase.java:91` -- client filter is `equalsIgnoreCase(event.clientId())`.
- `backend-ces/.../application/dto/ReportResponse.java` -- response shape used by types.

## Tasks & Acceptance

**Execution:**
- [ ] `Frontend-ces/package.json` -- add `recharts@2.15.1` (exact pin) -- only new dependency
- [ ] `Frontend-ces/src/shared/theme/theme.ts` -- add reports tokens -- consumed by components, no hex in components
- [ ] `Frontend-ces/src/shared/utils/formatters.ts` (+ test) -- `formatAuditTimestamp` -- AC-099
- [ ] `Frontend-ces/src/shared/components/layout/AppShell.tsx` -- Outlet context exposing `showComingSoon` -- AC-101, AC-102
- [ ] `Frontend-ces/src/app/App.tsx` -- replace `/reports` placeholder -- AC-093
- [ ] `src/features/reports/types/reports.types.ts` -- `ReportResponse`, `ReportQuery`, `DailyCheck`, `AuditLogEntry` mirroring backend -- contract
- [ ] `src/features/reports/api/reportsApi.ts` -- `getReports(query)`, omits empty params, `httpRequest` -- AC-095
- [ ] `src/features/reports/hooks/useReportsQuery.ts` -- load on mount, apply on Search, load more, retry last applied -- AC-094, AC-095
- [ ] `src/features/reports/components/ReportsFilterBar.tsx` -- Date Range, Client, Account #, Event Type, Search; labelled; Enter submits -- AC-094
- [ ] `src/features/reports/components/KpiTiles.tsx` -- four tiles, mapping per spec -- AC-096
- [ ] `src/features/reports/components/DailyChecksChart.tsx` -- Recharts stacked bar, tooltip, hidden data table, legend -- AC-097
- [ ] `src/features/reports/components/AuditTrailTable.tsx` -- 4 columns, Result colour text, Load more -- AC-098, AC-100
- [ ] `src/features/reports/components/ReportsDashboardView.tsx` -- header, export and observability buttons, composition, states, responsive -- AC-093, AC-101, AC-102
- [ ] `src/test/handlers.ts`, `src/test/setup.ts` -- MSW reports handler (real `ReportResponse` shape, 400, 500, empty) and ResizeObserver stub
- [ ] Tests named with AC ids in `src/features/reports/**/*.test.tsx` -- AC-093..AC-102

**Acceptance Criteria:**
- Given `/reports`, when the page loads, then the sidebar highlights "Audit & Reports" and the title reads "Audit & Reports" (AC-093)
- Given the filter bar, when it renders, then Date Range (Last 7 days, Today, Last 30 days), Client (all + held clients), digits-only Account #, Event Type (all, Sign in, Sign out, Check, Create, Edit), and Search appear in that order (AC-094)
- Given changed filters, when Search or Enter is used, then one GET with the exact query string is sent and tiles, chart, and table update together; changing filters alone sends nothing (AC-095)
- Given metrics, when rendered, then four tiles show Checks run, Allowed, Denied, Limit changes with the tile colours (AC-096)
- Given dailyChecks, when rendered, then a stacked bar chart titled "Entitlement Checks per day" shows Allowed and Denied with tooltips and a text alternative (AC-097)
- Given auditLog, when rendered, then the table has exactly Time, User, Action, Result columns, newest first (AC-098)
- Given an ISO timestamp, when rendered, then Time shows local `MMM d, HH:mm` (AC-099)
- Given a Result value, when rendered, then Allowed/Success are green, Denied/Failed red, Saved neutral, all as text (AC-100)
- Given Export CSV or Export PDF, when clicked, then only a "Coming soon" toast appears and no download starts (AC-101)
- Given the Observability button, when clicked, then only a "Coming soon" toast appears; the button carries the accessible description "NewRelic observability dashboard placeholder" (AC-102)

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Design Notes

- **Explicit apply:** `useReportsQuery` holds `draftFilters` (form) and `appliedFilters`. Only `apply()` copies draft to applied and fetches. Retry re-runs `appliedFilters`.
- **Load more:** rows append from `page+1` while `rows.length < auditLogTotalElements`. Page size stays 20.
- **Chart:** X labels use the real `date` values; Y domain comes from data (zero baseline). Hidden table gives the same numbers.
- **Coming soon:** `ReportsDashboardView` calls `showComingSoon` from `useOutletContext`, which AppShell provides. Keeps one toast system.
- **Consolidate:** the existing `formatCurrency` stays as is; the timestamp formatter is a new export in the same file.

## Screenshot deviations (approved in DESIGN.md 3.11; listed for review)

1. Sidebar keeps the "CES Entitlements" wordmark and existing sidebar. No BankUnited logo, no solid-blue sidebar.
2. Tile labels use darker AA-safe text colours (Checks run, Allowed, Denied, Limit changes), not the screenshot's lighter tints.
3. Account # is a digits-only TEXT input, not the dropdown the screenshot shows.
4. Time shows `MMM d, HH:mm` (local), not time-only `HH:mm`.
5. X-axis shows real dates from the range, not fixed Mon..Sun.
6. Trend arrows are decorative; no percentages.
7. Filters apply only on Search (or Enter). The screenshot shows no apply rule; the spec requires explicit apply.
8. Audit Trail gets "Load more" when more rows exist. The screenshot shows no paging control.
9. Result is inline coloured text, not pills.
10. Export and Observability show only "Coming soon" toasts (PRD-037).

Matched from the screenshot: header title with small context line, Export CSV solid green and Export PDF green-outline (36px, 4px radius), filter strip with glyph button and 36px fields, Search blue outline, four outlined tiles with number above label, stacked chart with Allowed blue and Denied pink, legend below, Audit Trail table, full-width blue Observability button.

## Verification

**Commands:**
- `npm.cmd run lint` -- expected: exit 0
- `npm.cmd run typecheck` -- expected: exit 0
- `npm.cmd test` -- expected: all tests green (existing US-002/US-004/US-006 and new AC-093..AC-102), coverage >= 80%

**Manual checks (if no CLI):**
- Backend on :8080 and `npm.cmd run dev` on :5173: `/reports` shows the default 7-day dashboard, Search sends one request, export and observability show "Coming soon" only.

