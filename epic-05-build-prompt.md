# EPIC-05 frontend build prompt — US-010 [FE] Audit & Reports

US-009 [BE] (GET /api/v1/reports) is merged to backend-ces main. EPIC-01..04 frontends are merged to Frontend-ces main.
Before running: commit the planning-ces changes to the US-010 story, DESIGN.md, EXPERIENCE.md and
mockup-audit-reports.html (the screenshot-aligned reports rules approved 2026-12-03), so the build reads a committed spec.

```
/bmad-build route: full, review: thorough

Build story US-010 [FE] "Audit & Reports dashboard & visualization UI"
— story file: _bmad-output/initiative-ces-entitlements/tickets/epic-05-audit-and-reports/tickets/story-us-010-fe-audit-reports-screen.md

- Write ALL code in the sibling repo ../frontend-ces (D:\Data\official\Bank_United\Frontend-ces), on a new branch
  feature/US-010-audit-reports-dashboard cut from the latest main, which already contains US-002, US-004, US-006
  and US-008 (AD-17). Nothing goes into planning-ces except the build plan.
- Use the story file as the spec and read its References: ux/ux-system-ces-entitlements/EXPERIENCE.md
  #audit-reports (sections 9, 9.1 to 9.6), DESIGN.md 3.10 Summary Tiles, 3.11 Audit & Reports Dashboard Composition
  and section 4 (MUI theme mapping), ux/ux-system-ces-entitlements/mockup-audit-reports.html (visual demo only),
  the arch spine (AD-4, AD-8, AD-10, section 5.2 pins, section 7 API Endpoints, section 8 row 4.6),
  prds/prd-CES-Entitlements-2026-11-30/prd.md PRD-029..PRD-034, PRD-037, NFR-005, NFR-006, and docs/governance.md
  (UI-01..UI-05, ARCH-10..ARCH-13, TEST-05..TEST-08).
- Same stack and theme as EPIC-01..04: Node.js 22.14 LTS, Vite + React 18 + TypeScript (strict) + MUI v6.4.2.
  Add Recharts 2.15.1, exactly as pinned in spine 5.2; it is the only new dependency. Add the reports-only tokens
  (color.reports.checks / allowed / denied / changes, chartAllowed #0994DC, chartDenied #FF2563, and the tile
  backgrounds) to src/shared/theme/theme.ts and consume them from there. No hex values in components, and don't
  change global palette.success / palette.error or the shared table styles (DESIGN.md 3.11 "Theme mapping").

UI DESIGN — match the Figma screenshot exactly:
- ux/screenshots/audit & reports.png -> /reports
  Open the image before planning and reproduce it pixel-close inside the existing AppShell. Don't change
  Sidebar.tsx, TopBar.tsx or BrandWordmark.tsx; the sidebar already highlights "Audit & Reports" on /reports.
  * Header: title "Audit & Reports", with a smaller context line "Audit & Reports" under it. On the right: solid
    green "Export CSV" and green-outline "Export PDF", both with download icons, 36px high, 4px radius.
  * One white dashboard panel under the header (16px padding, 4px radius, no heavy shadow) holds everything below.
  * Filter strip on a pale band, one row on desktop: filter glyph button, "Last 7 days" dropdown, "Client"
    dropdown, "Account #" input, "Event Type" dropdown, then a blue-outline "Search" button. Fields 36px high.
  * KPI row: four equal outlined tiles, number first (18px bold) and label under it (12px medium), with a small
    rising-trend arrow top-right:
      Checks run (green) | Allowed (blue on #F0FAFF) | Denied (red on #FFF8F9) | Limit changes (amber)
  * Lower area, two equal columns:
      left:  heading "Entitlement Checks per day", then a bordered card with a Recharts stacked bar chart (blue
             Allowed segments, pink Denied caps on top, grid lines, count Y-axis, day X-axis, legend under the
             plot: Allowed then Denied)
      right: heading "Audit Trail", then a bordered table with columns Time | User | Action | Result (12px headers,
             13px body, alternate-row tint), and directly under it a full-width blue "Observability Dashboard"
             button with a rising-trend icon.
  * Take spacing, sizes, colours and radii from the screenshot. Where a value can't be read, use DESIGN.md 3.10/3.11.
- Intentional deviations from the screenshot (DESIGN.md 3.11): keep the CES AppShell and the "CES Entitlements"
  wordmark (no BankUnited logo, no solid-blue sidebar); use the darker AA-safe text colours for tile labels;
  Account # is a digits-only TEXT input, not the dropdown the screenshot shows; Time cells use local
  "MMM d, HH:mm", not time-only; X-axis labels use the real dates in the range, not fixed Mon..Sun; the trend
  arrows are decorative and show no percentages. List these and any other deviation in the plan before writing code.

BEHAVIOUR:
- Route: replace the PlaceholderView for /reports in src/app/App.tsx with the new screen. Build it under
  src/features/reports/ (spine section 8): components (ReportsDashboardView, ReportsFilterBar, KpiTiles,
  DailyChecksChart, AuditTrailTable), api/reportsApi.ts on the existing shared/api/httpClient.ts, hooks and types.
  Don't add a second HTTP client.
- The US-009 backend is merged to backend-ces main and runs on http://localhost:8080. Read ReportController,
  application/dto/ReportQuery, ReportResponse and application/service/GetReportsUseCase in
  ../backend-ces/src/main/java/com/bank/ces/entitlements/ to confirm the exact contract. As merged:
  GET /api/v1/reports?dateRange=&client=&account=&eventType=&page=&size=
    dateRange: "today" | "7d" | "30d" (default 7d)    <- "Today" / "Last 7 days" / "Last 30 days"
    client:    client NAME, e.g. "Qualia"; omit for all held clients. Options come from the user's heldClients
               (GET /api/v1/ref/clients clientName), single-select, first option "Client" = all.
    account:   digits only; omit when blank.
    eventType: SIGN_IN | SIGN_OUT | CHECK | CREATE | EDIT; omit for all  <- "Sign in", "Sign out", "Check",
               "Create", "Edit"
    page/size: audit log paging (size 1..100, default 20)
  Response {metrics{totalChecks, allowed, denied, allowedRate, deniedRate, limitChanges, activeEntitlements},
            dailyChecks[{date, allowedCount, deniedCount}],
            auditLog[{id, timestamp, user, action, result, clientId, accountNumber, eventType}],
            auditLogTotalElements}
  Tiles map: Checks run = totalChecks, Allowed = allowed, Denied = denied, Limit changes = limitChanges. Ignore
  the rate and activeEntitlements fields on screen. The Action column shows the server's "action" string
  ("Check 1234", "Edit 4567", "Sign in (SSO)"); don't rebuild it. Omit empty params rather than sending "".
- Explicit apply (EXPERIENCE 9.1): load once on mount with the defaults. After that, changing a filter does NOT
  fetch; only Search (or Enter in the filter form) sends one GET /api/v1/reports, and tiles, chart and table are
  replaced together from that one response. Disable Search while a request is in flight.
- Audit Trail: newest first, as returned. Show the first page (size 20). If auditLogTotalElements > the rows shown,
  add paging or "Load more" inside the panel, styled to match the table. The table container scrolls if needed,
  never the page.
- Result column is inline text, not chips: Allowed / Success in green, Denied / Failed in red, Saved neutral.
- Time: format the ISO timestamp in the user's local timezone as "MMM d, HH:mm" (e.g. "Nov 30, 14:15"). Reuse or
  extend shared/utils/formatters.ts.
- Chart: one bar per day in dailyChecks, Allowed stacked under Denied, zero baseline, Y scale from the data.
  Tooltips show the full date and both counts. Bars are keyboard-focusable, and a visually hidden data table or
  summary gives the same numbers to screen readers (EXPERIENCE 9.3). Days without checks show 0, and an empty range
  shows "No checks in this period".
- States (EXPERIENCE 9.6): skeletons and a polite "Loading reports" status on first load (never fake zeros); busy
  regions while applying; "No audit events found" for an empty table; an error Alert with the server detail and a
  Retry that re-runs the last applied filters; 401 goes through the existing session-expiry handling.
- Export CSV, Export PDF and Observability Dashboard only show a "Coming soon" toast; no download, no navigation
  (PRD-037). Reuse the Snackbar already in AppShell.tsx. Observability gets the accessible description "NewRelic
  observability dashboard placeholder".
- Responsive (EXPERIENCE 9.6): below 1000px wrap the filters, use two KPI columns and stack the chart above the
  Audit Trail; below 600px use one KPI column. No page-level horizontal scroll.
- Accessibility: every filter has an accessible name (labels stay associated even though the screenshot shows
  placeholders), tab order is Date Range -> Client -> Account # -> Event Type -> Search, and toasts use a polite
  live region.

TESTS AND DELIVERY:
- Every AC-093..AC-102 of US-010 is proven by a Vitest + React Testing Library test whose name contains the AC id
  (TEST-05, TEST-08). Use MSW for API mocks (add handlers in src/test/handlers.ts) with the real ReportResponse
  shape, including empty results, a 400 VALIDATION_ERROR and a 500 error. Assert the exact query string sent on
  Search, and that changing filters without Search sends nothing. Use src/test/renderWithProviders.tsx. Recharts
  may need a ResizeObserver stub in src/test/setup.ts. Keep all existing tests green. Coverage >= 80% (TEST-07).
- Commits in frontend-ces start with "US-010:" (PR-02).
- Show me the plan, including the screenshot deviation list, and wait for my approval before writing code.
- When done: run npm run lint, npm run typecheck and npm test in frontend-ces, start the backend (backend-ces main)
  on :8080 and npm run dev, sign in, and show me at http://localhost:5173/reports a screenshot of each of these,
  side by side with the Figma screenshot:
  1. the default "Last 7 days" dashboard with tiles, chart and Audit Trail
  2. the chart tooltip on one day
  3. Client = Qualia + Event Type = Check after Search, with tiles, chart and table all changed
  4. Event Type = Edit, showing Limit changes with no check bars and the "No checks in this period" message
  5. an account number with no events, showing the empty states
  6. the "Coming soon" toast from Export CSV and from Observability Dashboard
  7. the layout at about 900px wide (stacked) and at about 500px wide (one KPI column)
  Also show that a check done in the Check modal, or a Save on the Edit form, appears in the Audit Trail after
  pressing Search.
```
