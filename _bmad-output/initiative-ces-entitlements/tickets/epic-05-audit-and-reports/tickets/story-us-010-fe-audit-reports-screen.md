---
id: 2
type: story
refined: true
after: [1, "1.2"]
---

# US-010 [FE]: Audit & Reports Dashboard & Visualization UI

## Summary
Implements the screenshot-aligned Audit & Reports dashboard (`/reports`) in React and MUI v6: preset date/client/account/event filters applied by Search, four count-based KPI cards, a Recharts stacked daily-check chart beside the four-column Audit Trail, localized timestamps (`MMM d, HH:mm`), and "Coming soon" feedback for exports and the Observability Dashboard placeholder.

## Context & User Stories
- **As a** compliance manager or bank administrator,
- **I want to** view operational metrics, daily check trends, and detailed audit records on a dedicated reports dashboard,
- **So that** I can monitor security, analyze transaction acceptance rates, and investigate specific account changes.

## Traces
- **Traces:** US-010 -> EPIC-05 -> PRD-029, PRD-030, PRD-031, PRD-032, PRD-033, PRD-034, PRD-037, NFR-005, NFR-006

## References
- **UX:** `ux/ux-system-ces-entitlements/EXPERIENCE.md#audit-reports`
- **UX:** `ux/ux-system-ces-entitlements/DESIGN.md` (KPI cards, Charts, Result Text)
- **Visual reference:** [Audit & Reports screenshot](../../../../../ux/screenshots/audit%20%26%20reports.png); screenshot-aligned reports rules in DESIGN.md 3.10–3.11 and EXPERIENCE.md section 9 (approved 2026-12-03).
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
- **Then** it provides a Date Range dropdown (`Last 7 days` default, `Today`, `Last 30 days`), single-select Client limited to held clients (all by default), digits-only `Account #` text input, Event Type dropdown (all, Sign in, Sign out, Check, Create, Edit), and a `"Search"` button in the screenshot's order. Search is the PRD's explicit Apply action, not a new search contract.

### AC-095 (-> US-010): Explicit Filter Query Execution
- **Given** modified filter criteria selected by the user,
- **When** the user clicks `"Search"` or submits the filter form with Enter,
- **Then** the frontend dispatches `GET /api/v1/reports` with corresponding query parameters and updates the KPI cards, chart, and audit log table simultaneously.

### AC-096 (-> US-010): Summary KPI Metric Cards Presentation
- **Given** metrics data loaded from the reports API,
- **When** rendered on screen,
- **Then** 4 summary metric tiles are displayed in a responsive grid:
  1. `Checks run` (count)
  2. `Allowed` (count)
  3. `Denied` (count)
  4. `Limit changes` (Create + Edit count).
- Each tile places its number above its label, with green/blue/red/amber outlines and decorative trend icons respectively per DESIGN.md 3.10. Checks run equals Allowed + Denied for the applied scope; no percentage/growth value is implied.

### AC-097 (-> US-010): Stacked Bar Chart Daily Check Volume Visualization
- **Given** daily check time-series data,
- **When** the chart section renders,
- **Then** a Recharts stacked bar chart titled `"Entitlement Checks per day"` is displayed to the left of the Audit Trail, presenting blue segments (`Allowed`) and pink caps (`Denied`) with a below-plot legend, date/count axes and tooltips containing exact date and both counts. Counts have a keyboard/non-pointer alternative. This screenshot-approved presentation overrides the older green/red chart colors only for reports.

### AC-098 (-> US-010): Four-Column Audit Log Table Layout
- **Given** audit log records returned by the query,
- **When** the audit table renders,
- **Then** it presents exactly 4 columns:
  1. `Time`
  2. `User`
  3. `Action`
  4. `Result`.
- The `"Audit Trail"` panel is beside the chart on desktop, with newest events first; narrower screens stack the panels per EXPERIENCE.md 9.6.

### AC-099 (-> US-010): Localized Timestamp Formatting in Audit Table
- **Given** ISO timestamp strings in audit records,
- **When** rendered in the `Time` table column,
- **Then** timestamps are formatted to the user's local timezone as `MMM d, HH:mm` (e.g. `Nov 30, 14:15`).

### AC-100 (-> US-010): Semantic Audit Result Text
- **Given** the `Result` column in the audit table,
- **When** displaying event outcomes,
- **Then** inline text identifies `Allowed` and `Success` in green, `Denied` and `Failed` in red, and `Saved` in neutral text, without status pills. The `Action` column describes the operation (e.g. `Check 1234`, `Edit 4567`, `Sign in (SSO)`); event types remain available in the filter, not an extra table column.

### AC-101 (-> US-010): Export Actions "Coming Soon" Toast Feedback
- **Given** the `"Export CSV"` and `"Export PDF"` action buttons in the reports toolbar,
- **When** the user clicks either export button,
- **Then** a snackbar toast notification appears stating `"Coming soon"` without triggering any file download per PRD-037. CSV is solid green and PDF is green-outline, with download icons, per the screenshot.

### AC-102 (-> US-010): NewRelic Observability Link "Coming Soon" Feedback
- **Given** the full-width blue `"Observability Dashboard"` button below the Audit Trail, with accessible description identifying the NewRelic placeholder,
- **When** clicked by the user,
- **Then** a toast notification appears stating `"Coming soon"` without redirecting away from the dashboard per PRD-037.
