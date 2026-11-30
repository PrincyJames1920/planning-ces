---
id: 2
type: story
refined: true
after: [1, "1.2"]
---

# US-010 [FE]: Audit & Reports Dashboard & Visualization UI

## Summary
Implements the Audit & Reports dashboard screen (`/reports`) in React and MUI v6. Integrates interactive filter controls (date range, client, account, event type), 4 summary KPI metric cards, a Recharts stacked bar chart visualization ("Entitlement checks per day"), a 4-column audit event log table with localized timestamp formatting (`MMM d, HH:mm`), and "Coming soon" toasts for export placeholders and NewRelic link.

## Context & User Stories
- **As a** compliance manager or bank administrator,
- **I want to** view operational metrics, daily check trends, and detailed audit records on a dedicated reports dashboard,
- **So that** I can monitor security, analyze transaction acceptance rates, and investigate specific account changes.

## Traces
- **Traces:** US-010 -> EPIC-05 -> PRD-029, PRD-030, PRD-031, PRD-032, PRD-033, PRD-034, PRD-037, NFR-005, NFR-006

## References
- **UX:** `ux/ux-system-ces-entitlements/EXPERIENCE.md#audit-reports`
- **UX:** `ux/ux-system-ces-entitlements/DESIGN.md` (KPI cards, Charts, Badges)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-4` (Reports Route)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-8` (Reports API Integration)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-029` through `PRD-034`, `PRD-037`, `NFR-005`, `NFR-006`
- **Governance:** `docs/governance.md#frontend-conventions`

---

## Acceptance Criteria

### AC-093 (-> US-010): Reports Route Navigation & Header
- **Given** an authenticated user navigating to `/reports`,
- **When** the page loads,
- **Then** the left sidebar highlights `"Audit & Reports"` as the active route and the page title displays `"Audit & Reports"`.

### AC-094 (-> US-010): Comprehensive Filter Bar Controls
- **Given** the filter bar area at the top of the reports page,
- **When** the dashboard renders,
- **Then** it provides interactive controls for Date Range (`From` / `To`), Client multi-select, Account Number text search, and Event Type dropdown selector.

### AC-095 (-> US-010): Reactive Filter Query Execution
- **Given** modified filter criteria selected by the user,
- **When** the user applies the filters,
- **Then** the frontend dispatches `GET /api/v1/reports` with corresponding query parameters and updates the KPI cards, chart, and audit log table simultaneously.

### AC-096 (-> US-010): Summary KPI Metric Cards Presentation
- **Given** metrics data loaded from the reports API,
- **When** rendered on screen,
- **Then** 4 summary metric tiles are displayed in a responsive grid:
  1. `Total Checks`
  2. `Allowed Rate` (percentage)
  3. `Denied Rate` (percentage)
  4. `Active Entitlements`.

### AC-097 (-> US-010): Stacked Bar Chart Daily Check Volume Visualization
- **Given** daily check time-series data,
- **When** the chart section renders,
- **Then** a Recharts stacked bar chart titled `"Entitlement checks per day"` is displayed, presenting daily bars composed of green segments (`Allowed`) and red segments (`Denied`) with interactive hover tooltips.

### AC-098 (-> US-010): Four-Column Audit Log Table Layout
- **Given** audit log records returned by the query,
- **When** the audit table renders,
- **Then** it presents exactly 4 columns:
  1. `Timestamp`
  2. `Actor`
  3. `Event Type`
  4. `Details`.

### AC-099 (-> US-010): Localized Timestamp Formatting in Audit Table
- **Given** ISO timestamp strings in audit records,
- **When** rendered in the `Timestamp` table column,
- **Then** timestamps are formatted to the user's local timezone as `MMM d, HH:mm` (e.g. `Nov 30, 14:15`).

### AC-100 (-> US-010): Semantic Event Type Status Badges
- **Given** the `Event Type` column in the audit table,
- **When** displaying event types,
- **Then** records render semantic color-coded chips for `SIGN_IN`, `SIGN_OUT`, `CHECK`, `CREATE`, and `EDIT`.

### AC-101 (-> US-010): Export Actions "Coming Soon" Toast Feedback
- **Given** the `"Export CSV"` and `"Export PDF"` action buttons in the reports toolbar,
- **When** the user clicks either export button,
- **Then** a snackbar toast notification appears stating `"Coming soon"` without triggering any file download per PRD-037.

### AC-102 (-> US-010): NewRelic Observability Link "Coming Soon" Feedback
- **Given** the `"View in New Relic"` link or button on the reports screen,
- **When** clicked by the user,
- **Then** a toast notification appears stating `"Coming soon"` without redirecting away from the dashboard per PRD-037.
