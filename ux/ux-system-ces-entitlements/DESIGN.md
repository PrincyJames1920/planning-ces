# Design System: CES Entitlements (UX System)

**Document Type:** UX System Design Specification (`DESIGN.md`)  
**Status:** Final  
**Updated:** 2026-12-03 — Audit & Reports screenshot alignment

**Visual reference:** [Audit & Reports screenshot](../screenshots/audit%20%26%20reports.png)
**Target Platform:** Desktop Web Application (Modern Google Chrome, Microsoft Edge)  
**Implementation Stack:** React 18+ / TypeScript / Material UI (MUI v6) per Architecture AD-13  
**Design Authority:** Sally, Lead UX Designer  
**Scope:** Single Source of Truth for Design Tokens, UI Components, MUI Theme Generation, and WCAG 2.1 AA Accessibility Standards for Central Entitlement Service (CES).

---

## 1. Executive Summary & Design Principles

The CES Entitlements user interface balances high-density administrative productivity, precision financial risk control, and rapid operational clarity. It takes the approved visual design language—featuring a calm ice-blue sidebar, crisp white card surfaces, distinctive accent buttons, and structured data tables—and translates it into an accessible, deterministic component system.

### Core Principles
1. **Design Wins for Layout, Labels, and Look; PRD Wins for Rules & Data:** The visual hierarchy, screen real estate, sidebar navigation, and component aesthetics directly preserve the approved designs. Data structures, validation formulas, fail-closed evaluation rules, and compliance messages are strictly anchored in `prd.md`.
2. **Accessible by Default (WCAG 2.1 AA):** High visual craft must never compromise accessibility. Color is never used as the sole conveyor of meaning (`UI-02`). All text and interactive controls satisfy or exceed standard contrast minimums (4.5:1 for body copy; 3.0:1 for large typography and graphical UI components).
3. **Fail-Closed Cognitive Clarity:** Decision simulation states (`ALLOWED` vs. `DENIED`) pair unambiguous semantic background badges, distinctive vector icons, and exact policy rationale strings (`PRD-025`) to eliminate any risk of misinterpretation.
4. **Deterministic Token Mapping (Architecture AD-13):** Every design token maps 1:1 to MUI v6 theme variables (`palette`, `typography`, `shape`, `shadows`, and `components`), ensuring zero divergence between design specifications and implementation code.

---

## 2. Foundational Design Tokens

### 2.1 Color Palette

```
  PRIMARY BRAND         SIDEBAR & APP SHELL       SURFACES & BACKGROUNDS
  ┌──────────────┐      ┌──────────────┐         ┌──────────────┐
  │ Primary Main │      │ Sidebar Bg   │         │ Page Canvas  │
  │   #006EA8    │      │   #EDF9FF    │         │   #F2F6FA    │
  └──────────────┘      └──────────────┘         └──────────────┘
  ┌──────────────┐      ┌──────────────┐         ┌──────────────┐
  │ Primary Light│      │ Active Nav   │         │ Card Surface │
  │   #0994DC    │      │   #E0F2FE    │         │   #FFFFFF    │
  └──────────────┘      └──────────────┘         └──────────────┘
```

#### Color Token Definitions

| Token Name | Hex Code | Purpose / Context | Source / Design Anchor |
| :--- | :--- | :--- | :--- |
| `color.brand.primary` | `#006EA8` | Primary accessible brand blue (buttons, active tabs, links). **WCAG fix from `#0994DC`** | Derived from `#0994DC` for 5.5:1 contrast |
| `color.brand.primaryLight` | `#0994DC` | Bright cyan/azure accent (borders, chip highlights, icon accents) | Approved List & Login screenshots |
| `color.brand.primaryDark` | `#004F7A` | Primary button hover / pressed state | Dark cerulean hover state |
| `color.brand.primarySubtle` | `#E0F2FE` | Selected row tint, active navigation item fill, focus rings | Sidebar selection & table row highlight |
| `color.sidebar.background` | `#EDF9FF` | Left navigation sidebar background | Approved Screen 2 / App Shell |
| `color.sidebar.border` | `#D4EDFC` | Divider between sidebar and main viewport canvas | App Shell vertical boundary |
| `color.canvas.background` | `#F2F6FA` | Global application viewport canvas behind cards | Approved Screen 1, 2, 3 background |
| `color.surface.card` | `#FFFFFF` | Primary content cards, data tables, modal dialogs | White elevated card surfaces |
| `color.surface.subtle` | `#F8FAFC` | Table header background, alternating row zebra striping | High density table readability |
| `color.text.primary` | `#1E293B` | Deep slate: titles, table data, field labels, modal headers | Contrast ratio 14.6:1 against `#FFFFFF` |
| `color.text.secondary` | `#64748B` | Medium slate: table column headers, helper text, breadcrumbs | Contrast ratio 4.76:1 against `#FFFFFF` |
| `color.text.muted` | `#94A3B8` | Input placeholders, inactive icons, disabled state text | Non-essential helper cues |
| `color.border.default` | `#CBD5E1` | Input field borders, card borders, table dividers | Clean boundary definition |
| `color.border.subtle` | `#E2E8F0` | Subtle horizontal dividers, list item separators | Low visual weight separation |
| `color.action.signIn` | `#536577` | Dark slate "Sign In" fallback button on `/login` | Approved Login Screen (`#536577`) |
| `color.action.signInHover` | `#3E4D5B` | Hover state for dark "Sign In" button | 8.2:1 contrast against white text |
| `color.action.checkGreen` | `#0B7A07` | Green "Check" action button on Edit screen. **WCAG fix from `#058F01`** | Accessible emerald (5.52:1 vs white) |
| `color.action.checkHover` | `#085F05` | Hover state for green "Check" button | Dark emerald press state |
| `color.decision.allowedBg` | `#F0FDF4` | Background for `ALLOWED` simulation badge / banner | Soft mint container (`#F0FDF4`) |
| `color.decision.allowedBorder`| `#BBF7D0`| Border for `ALLOWED` simulation badge | Light green bounding rule |
| `color.decision.allowedText` | `#15803D` | Text & icon for `ALLOWED` decision result | Deep accessible forest green (5.02:1) |
| `color.decision.deniedBg` | `#FEF2F2` | Background for `DENIED` simulation badge / banner | Soft rose container (`#FEF2F2`) |
| `color.decision.deniedBorder` | `#FECACA` | Border for `DENIED` simulation badge | Light red bounding rule |
| `color.decision.deniedText` | `#B91C1C` | Text & icon for `DENIED` decision result & errors | Deep crimson red (5.91:1) |
| `color.status.disabled` | `#F1F5F9` | Disabled button background, read-only field fill | Inactive container fill |
| `color.overlay.backdrop` | `rgba(15, 23, 42, 0.55)` | Modal dialog backdrop dimming layer | Backdrop behind Check Entitlement popup |

---

### 2.2 Typography

The typography scale utilizes the system font stack led by **Inter** (or `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto`) for crisp desktop rendering at small point sizes.

| Role | Font Size | Weight | Line Height | Letter Spacing | CSS / MUI Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **H1 / Page Title** | 24px (1.5rem) | 700 (Bold) | 32px (1.33) | -0.015em | Top headers ("Entitlements", "New Entitlement") |
| **H2 / Section Title** | 18px (1.125rem) | 600 (SemiBold) | 24px (1.33) | -0.01em | Modal titles, Card titles, Chart header |
| **H3 / Subsection** | 16px (1.0rem) | 600 (SemiBold) | 22px (1.37) | 0.0em | Metric card titles, Form section subtitles |
| **Body / Regular** | 14px (0.875rem) | 400 (Regular) | 20px (1.43) | 0.0em | Table data cells, Form inputs, Dialog text |
| **Body / Medium** | 14px (0.875rem) | 500 (Medium) | 20px (1.43) | 0.0em | Table column headers, Active nav, Button text |
| **Body / Bold** | 14px (0.875rem) | 600 (SemiBold) | 20px (1.43) | 0.0em | Summary metric numbers, Emphasized table data |
| **Caption / Small** | 12px (0.75rem) | 500 (Medium) | 16px (1.33) | +0.01em | Pager numbers, Input field labels, Helper text |
| **Badge / Code** | 11px (0.6875rem) | 700 (Bold) | 14px (1.27) | +0.04em | "ALLOWED" / "DENIED" chips, Deployment codes |

---

### 2.3 Spacing, Density & Grid

A strict **8px base grid** (with 4px half-steps) governs all spacing:

| Spacing Token | Pixels | Application |
| :--- | :--- | :--- |
| `spacing.xxs` | 2px | Icon gap, fine border offset |
| `spacing.xs` | 4px | Inner chip padding, input icon margin, table cell vertical micro-padding |
| `spacing.sm` | 8px | Button inline gap, form label bottom margin, table cell padding |
| `spacing.md` | 16px | Card body padding, form field gap, table cell horizontal padding |
| `spacing.lg` | 24px | Page padding, modal dialog padding, card-to-card gutter |
| `spacing.xl` | 32px | Section vertical spacing, form action bar margin |
| `spacing.xxl` | 48px | Top-level layout margins, login view vertical offset |

#### Layout Dimensions
- **Sidebar Width:** 240px fixed desktop width.
- **Top Bar Height:** 64px fixed header bar.
- **Main Viewport Canvas:** `calc(100vw - 240px)` width; fluid responsive flex column.
- **Table Row Height:** 48px standard row height; 40px table header height.
- **Create/Edit Entitlement Forms:** Align the title, breadcrumb and white form panel with the main content area's left edge. The panel fills the available width with a 650px minimum height on desktop; keep the two-column field grid compact within it. Place Cancel and Create/Save below the panel, right-aligned, while retaining them within the HTML form.
- **Check Modal Width:** 400px fixed dialog width.

---

### 2.4 Border Radius & Shape

- `radius.none`: `0px` (Table borders, outer container edges).
- `radius.xs`: `4px` (Deployment badges, small tooltips).
- `radius.sm`: `6px` (Standard form inputs, text fields, dropdown selects).
- `radius.md`: `8px` (Buttons, notification banners, search containers).
- `radius.lg`: `12px` (Elevated cards, main content boxes, Check modal popup).
- `radius.pill`: `9999px` (Product eligibility chips, user avatar, status badges).

---

### 2.5 Elevation & Shadows

- `shadow.none`: `none` (Inputs, static card borders).
- `shadow.card`: `0 1px 3px 0 rgba(0, 0, 0, 0.04), 0 1px 2px -1px rgba(0, 0, 0, 0.04)` (Content cards).
- `shadow.dropdown`: `0 4px 6px -1px rgba(0, 0, 0, 0.08), 0 2px 4px -2px rgba(0, 0, 0, 0.06)` (Filter panel, user menu).
- `shadow.modal`: `0 20px 25px -5px rgba(0, 0, 0, 0.15), 0 8px 10px -6px rgba(0, 0, 0, 0.1)` (Check modal popup).

---

## 3. Component Specifications

### 3.1 Left Navigation Sidebar
- **Visuals:** Fixed 240px width spanning 100vh. Solid background `#EDF9FF` with right vertical border `1px solid #D4EDFC`.
- **Header:** Top brand wordmark "CES Entitlements" rendered in 18px SemiBold text (`#1E293B`) with a stylized blue bank/vault logo glyph (`#006EA8`). No external bank logo or real bank trademark.
- **Navigation Items:**
  - Standard Item: Height 40px, padding `0 16px`, border-radius 6px, font size 14px Medium. Text color `#64748B`. Hover background `#E2F2FE`.
  - Active Item ("Entitlements" or "Audit & Reports"): Background `#E0F2FE` (tinted ice blue), text color `#006EA8` (SemiBold), leading icon `#006EA8`. Left active indicator: 3px solid `#006EA8` rounded pill on left edge.
  - Disabled Item ("Workflow (V2)"): Text color `#94A3B8`, icon `#94A3B8`. Cursor: `not-allowed`. Displays subtle "V2" pill badge (`#E2E8F0`, text `#64748B`, 10px text). Simply disabled, non-clickable (no toast).

### 3.2 Top Bar & Global Header
- **Visuals:** Height 64px, background `#FFFFFF`, bottom border `1px solid #E2E8F0`. Flexbox alignment.
- **Global Search Placeholder:** Centered or left-aligned input field: Width 320px, height 36px, background `#F8FAFC`, border `1px solid #E2E8F0`, border-radius 6px. Leading magnifying glass icon `#94A3B8`. Placeholder text: *"Search..."*. Non-interactive placeholder. Clicking or pressing Enter displays non-blocking toast: *"Coming soon"*.
- **Notification Bell Placeholder:** Right-aligned icon button with bell icon `#64748B`. Clicking displays non-blocking toast: *"Coming soon"*.
- **User Identity Menu:** Display active user avatar (circle 32px with user initials or generic silhouette `#006EA8` on `#E0F2FE`), user display name (e.g., "Bank User" or "Admin"), subtle role label ("Operations" / "Administrator"), and chevron-down icon. Clicking opens dropdown with "Sign out" (`PRD-003`).

### 3.3 Buttons
1. **Primary Button ("+ Create Entitlement", "Create", "Save"):**
   - Background: `#006EA8`. Hover: `#004F7A`. Active/Focus: `#003D60` with 2px offset ring `rgba(0, 110, 168, 0.4)`.
   - Text: `#FFFFFF` (14px SemiBold). Padding: `8px 16px`. Height: 36px. Border-radius: 6px.
   - Contrast: **5.53:1 against white text [PASS WCAG AA]**.
2. **Dark Fallback Button ("Sign In"):**
   - Background: `#536577`. Hover: `#3E4D5B`. Text: `#FFFFFF` (14px SemiBold). Height: 40px full-width.
   - Contrast: **6.01:1 against white text [PASS WCAG AA]**.
3. **Green "Check" Button (Edit Screen Top Right):**
   - Background: `#0B7A07` (accessible dark emerald). Hover: `#085F05`.
   - Text: `#FFFFFF` (14px SemiBold). Leading icon: Shield with checkmark. Height: 32px. Padding: `6px 14px`. Border-radius: 6px.
   - Contrast: **5.52:1 against white text [PASS WCAG AA]**.
4. **Secondary / Outline Button ("Cancel", "Clear"):**
   - Background: `transparent`. Border: `1px solid #CBD5E1`. Hover: `#F1F5F9`. Text: `#475569`.
5. **Table Row Icon Action Buttons ("Edit", "Check"):**
   - 32px square touch target. Hover background `#F1F5F9`. Border-radius: 4px.
   - Edit Icon: Pencil glyph `#64748B`, hover `#006EA8`. Tooltip: "Edit Entitlement".
   - Check Icon: Shield/Check glyph `#64748B`, hover `#0B7A07`. Tooltip: "Check Entitlement".

### 3.4 Form Inputs & Dropdowns
- **Standard Input (`TextField`, `Select`):**
  - Height: 38px. Background: `#FFFFFF`. Border: `1px solid #CBD5E1`. Border-radius: 6px. Padding: `0 12px`.
  - Typography: 14px Regular (`#1E293B`). Placeholder: 14px Regular (`#94A3B8`).
  - Focus State: Border color `#006EA8`, box-shadow `0 0 0 3px rgba(0, 110, 168, 0.15)`.
  - Error State: Border color `#B91C1C`, box-shadow `0 0 0 3px rgba(185, 28, 28, 0.15)`. Helper text: 12px Medium `#B91C1C` with `aria-describedby` linkage.
  - Read-Only / Disabled State: Background `#F1F5F9`, border `#E2E8F0`, text `#64748B`, cursor `not-allowed`.
- **Currency Inputs (Per Txn Limit, Daily Limit, Amount):**
  - Leading adornment: Fixed `$` glyph in `#64748B`, background `#F8FAFC`, right border `1px solid #CBD5E1`.
  - Input: Numeric digits and at most 2 decimals.
- **Password Input with Eye Toggle:**
  - Trailing icon button: Eye / Eye-off glyph `#64748B`. Toggles masked bullets (`type="password"`) and plain text (`type="text"`). Full keyboard focusable (`tabIndex={0}`).

### 3.5 Product Eligibility Chips
- **Interactive Multi-Select Pills ("-> RTP-Send", "<- RTP-Receive"):**
  - Unselected: Height 32px, padding `0 14px`, border `1px solid #CBD5E1`, background `#FFFFFF`, text `#475569` (13px Medium). Hover: `#F8FAFC`.
  - Selected: Height 32px, padding `0 14px`, border `1px solid #006EA8`, background `#E0F2FE`, text `#006EA8` (13px SemiBold).
  - Arrow Icons: Directional arrow glyphs matching approved designs (`->` / `→` for `RTP-Send`, `<-` / `←` for `RTP-Receive`).
  - Keyboard: Space / Enter toggles state; at least one must remain active (`PRD-018`).

### 3.6 Data Table & Pager
- **Columns:** `Client`, `Account`, `Channel`, `Product Eligibility`, `Payment Type`, `Per Transaction Limit`, `Day Limit`, `Deploy`, `Actions`.
- **Header & Sorting:** Height 40px, background `#FFFFFF`, bottom border `2px solid #E2E8F0`. Typography: 13px SemiBold `#64748B`, uppercase tracking `+0.02em`. Sortable columns feature interactive arrow indicators (`▲`, `▼`). Sorting is a two-state toggle (ascending <-> descending), one column at a time; default sorting is Client, Account ascending.
- **Data Rows:** Height 48px, background `#FFFFFF`, bottom border `1px solid #F1F5F9`. Hover state: `#F8FAFC`.
- **Selected Row Highlight:** Background `#E0F2FE` with 3px `#006EA8` left border, text `#006EA8` SemiBold. (Avoids solid blue with white text to eliminate contrast friction).
- **Numbered Pager:**
  - Position: Table footer right-aligned. (Note: "Showing 1-N of M" text omitted per user directive).
  - Pager Buttons: Previous (`‹`), Numbered buttons (`1`, `2`, `3`), Next (`›`).
  - Active page button: Solid `#006EA8` background, `#FFFFFF` text, radius 6px.
  - Inactive page button: Transparent background, text `#475569`, hover `#F1F5F9`.

### 3.7 Filter Panel
- **Trigger:** Filter icon button beside search box (`#64748B`, hover `#006EA8`). Active indicator badge when filters applied.
- **Surface:** Dropdown popover container anchored to the filter button: Width 320px, background `#FFFFFF`, border `1px solid #E2E8F0`, border-radius 10px, shadow `shadow.dropdown`.
- **Controls:** Client dropdown, Channel dropdown, Payment Type dropdown.
- **Footer Actions:** "Clear" (text button) and "Apply" (primary button `#006EA8`).

### 3.8 Check Entitlement Modal Popup
- **Backdrop:** `rgba(15, 23, 42, 0.55)` dimming overlay. Focus trapped within modal while open (`NFR-010`).
- **Dialog Box:** Width 400px, centered horizontally and vertically. Background `#FFFFFF`, border-radius 12px, padding 24px, elevation `shadow.modal`.
- **Header:** Title "Check Entitlement" (18px SemiBold `#1E293B`) + close "✕" icon button in top right. Pressing Escape or clicking "✕" closes modal.
- **Body Fields:**
  - `Account #`: Text field (pre-filled from row or form, digits only).
  - `Payment Type`: Dropdown (pre-selected to "RTP", read-only).
  - `Amount`: Currency input with `$` prefix (empty initially, focused on open).
- **Action:** Full-width "Check" button (`#006EA8`, height 38px, white text).
- **Result Container:** Rendered immediately below button upon calculation.

### 3.9 Result Boxes (ALLOWED / DENIED)
- **Visual Spec:** Height auto, min-height 52px, border-radius 8px, padding `12px 16px`, flexbox row layout with icon + structured text.
- **Outcome 1 - ALLOWED:**
  - Container: Background `#F0FDF4`, border `1px solid #BBF7D0`.
  - Icon: Solid circular checkmark `#15803D`.
  - Header: "Result: ALLOWED" (14px Bold `#15803D`).
  - Subtext: "Eligible · within per-txn and daily limits" (13px Regular `#166534`).
  - Contrast: **5.02:1 against `#F0FDF4` [PASS WCAG AA]**.
- **Outcome 2 - DENIED:**
  - Container: Background `#FEF2F2`, border `1px solid #FECACA`.
  - Icon: Solid circular alert/cross `#B91C1C`.
  - Header: "Result: DENIED" (14px Bold `#B91C1C`).
  - Subtext: Specific reason string per `PRD-024` (e.g., "Exceeds per-transaction limit ($20,000)" or "Exceeds daily limit (remaining $10,000)") in 13px Regular `#991B1B`.
  - Contrast: **5.91:1 against `#FEF2F2` [PASS WCAG AA]**.

### 3.10 Summary Tiles (Audit & Reports)
- **Source and precedence:** The [approved Audit & Reports screenshot](../screenshots/audit%20%26%20reports.png) governs this screen's layout, labels and visual encoding. This section and 3.11 override generic card/table styling only inside `/reports`; all other screens remain unchanged.
- **Layout:** Four equal-width compact tiles within one white dashboard surface; 80px minimum height, 16px padding, 4px radius, 1px colored border. Number first (18px bold, `color.text.primary`), label below (12px medium), small decorative rising-trend arrow top-right. Numbers use tabular figures. Example counts `1248`, `1196`, `52`, `9` are illustrative, never fixed KPI values.
- **Tile accents:** Checks run: `color.reports.checks` (`#15803D`) on white; Allowed: `color.reports.allowed` (`#006EA8`) on `#F0FAFF`; Denied: `color.reports.denied` (`#B91C1C`) on `#FFF8F9`; Limit changes: `color.reports.changes` (`#B45309`) on white. Use each accent for border, label and arrow. The darker blue/amber/red text preserves AA readability instead of copying low-contrast screenshot text.
- **Metric semantics:** Counts of checks, allowed checks, denied checks, and Create + Edit events respectively; not percentages or active-entitlement counts. `Checks run = Allowed + Denied` for the same applied scope.

### 3.11 Audit & Reports Dashboard Composition

| Region | Screenshot-aligned treatment |
| :--- | :--- |
| Header | Page title "Audit & Reports", then smaller context line "Audit & Reports"; right-aligned download-icon actions, solid green "Export CSV" and green-outline "Export PDF". Use existing `color.action.checkGreen` / `checkHover`, 36px controls, 4px radius. |
| Dashboard surface | One white panel; 16px internal padding, 16–24px section gaps, 4px radius, no heavy elevation. Retain the existing 240px CES sidebar and 64px top bar, not the screenshot's bank trademark or solid-blue navigation treatment. |
| Filter strip | Pale `color.surface.subtle` band; filter glyph, date preset, Client, Account #, Event Type, then blue-outline "Search", all on one desktop row. Field height 36px, 4px radius. Labels remain programmatically associated even where the screenshot uses inline placeholders. |
| Lower content | Two equal columns with 24–32px gutter: chart left; Audit Trail right, with Observability Dashboard button directly below its table. Stack chart above table below 1100px to leave room for the table; wrap filters and use two KPI columns below 1000px, one below 600px. No page-level horizontal overflow. |
| Chart | Display heading "Entitlement Checks per day" above a bordered 4px-radius chart frame, aligned with the Audit Trail heading. Allowed bars use `color.reports.chartAllowed = #0994DC`; denied caps use `color.reports.chartDenied = #FF2563`. These local tokens override the earlier green/red chart convention, not check-result colors elsewhere. Axes/grid use existing secondary text/subtle borders; left-align the legend below the plot, Allowed then Denied. Use actual counts and dates, a zero baseline, and an adaptive scale. |
| Audit Trail | Heading above a bordered 4px-radius table. Title-case headers "Time", "User", "Action", "Result"; 12px regular-weight headers on white and 13px body; subtle alternate-row tint. Hide the table scrollbar while preserving pointer and keyboard scrolling. Result is plain semantic text rather than pills: green Allowed/Success, red Denied/Failed, neutral Saved. Text labels always accompany color. |
| Observability | Full-width blue button under the Audit Trail, label "Observability Dashboard" and decorative rising-trend icon. Accessible description identifies the NewRelic placeholder. |

**Intentional screenshot deviations:** Keep CES branding and the established AppShell; use accessible text colors; Account # remains a digits-only text input, not a dropdown; keep local `MMM d, HH:mm` timestamps rather than time-only cells; use actual range dates rather than fixed Mon–Sun labels; do not imply growth percentages from the decorative trend glyphs. Export/observability remain "Coming soon" placeholders. Search retains the PRD's explicit Apply behavior under the screenshot's label.

**Theme mapping:** Add the reports-only accents and chart colors to the shared theme tokens when implementing; components must consume those tokens, never inline hex values. Do not change global `palette.success`, `palette.error`, result badges, or table styles to reproduce this one screen.

---

## 4. MUI v6 Theme Generation Mapping

In accordance with **Architecture Decision AD-13**, the Material UI v6 theme is generated directly from these tokens via `createTheme`.

```typescript
// src/shared/theme/theme.ts
import { createTheme } from '@mui/material/styles';

export const cesTheme = createTheme({
  palette: {
    mode: 'light',
    primary: {
      main: '#006EA8',       // Accessible Primary Blue (was #0994DC)
      light: '#0994DC',      // Original bright azure for graphical borders/accents
      dark: '#004F7A',       // Primary hover
      contrastText: '#FFFFFF',
    },
    secondary: {
      main: '#536577',       // Dark Sign In button color
      dark: '#3E4D5B',
      contrastText: '#FFFFFF',
    },
    success: {
      main: '#0B7A07',       // Accessible Green Check button (was #058F01)
      light: '#F0FDF4',      // ALLOWED background
      dark: '#085F05',
      contrastText: '#FFFFFF',
    },
    error: {
      main: '#B91C1C',       // DENIED red
      light: '#FEF2F2',      // DENIED background
      dark: '#991B1B',
      contrastText: '#FFFFFF',
    },
    background: {
      default: '#F2F6FA',    // Canvas background
      paper: '#FFFFFF',      // Card & Modal surface
    },
    text: {
      primary: '#1E293B',    // Deep slate
      secondary: '#64748B',  // Medium slate
      disabled: '#94A3B8',   // Disabled text
    },
    divider: '#E2E8F0',
    action: {
      hover: '#F8FAFC',
      selected: '#E0F2FE',   // Tinted ice blue selection
      disabled: '#94A3B8',
      disabledBackground: '#F1F5F9',
    },
  },
  typography: {
    fontFamily: ['Inter', '-apple-system', 'BlinkMacSystemFont', '"Segoe UI"', 'Roboto', 'sans-serif'].join(','),
    h1: { fontSize: '1.5rem', fontWeight: 700, lineHeight: 1.33, color: '#1E293B' },
    h2: { fontSize: '1.125rem', fontWeight: 600, lineHeight: 1.33, color: '#1E293B' },
    h3: { fontSize: '1.0rem', fontWeight: 600, lineHeight: 1.37, color: '#1E293B' },
    body1: { fontSize: '0.875rem', fontWeight: 400, lineHeight: 1.43, color: '#1E293B' },
    body2: { fontSize: '0.875rem', fontWeight: 500, lineHeight: 1.43, color: '#64748B' },
    caption: { fontSize: '0.75rem', fontWeight: 500, lineHeight: 1.33, color: '#64748B' },
    button: { textTransform: 'none', fontWeight: 600, fontSize: '0.875rem' },
  },
  shape: {
    borderRadius: 6,
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          borderRadius: 6,
          boxShadow: 'none',
          padding: '8px 16px',
          '&:hover': { boxShadow: 'none' },
        },
        containedPrimary: {
          backgroundColor: '#006EA8',
          '&:hover': { backgroundColor: '#004F7A' },
        },
      },
    },
    MuiTableHead: {
      styleOverrides: {
        root: {
          backgroundColor: '#FFFFFF',
          borderBottom: '2px solid #E2E8F0',
          '& .MuiTableCell-head': {
            fontWeight: 600,
            fontSize: '0.8125rem',
            color: '#64748B',
            padding: '10px 16px',
          },
        },
      },
    },
    MuiTableRow: {
      styleOverrides: {
        root: {
          '&:hover': { backgroundColor: '#F8FAFC' },
          '&.Mui-selected': {
            backgroundColor: '#E0F2FE !important',
            '& .MuiTableCell-body': { color: '#006EA8', fontWeight: 600 },
          },
        },
      },
    },
    MuiDialog: {
      styleOverrides: {
        paper: {
          borderRadius: 12,
          padding: 24,
          boxShadow: '0 20px 25px -5px rgba(0, 0, 0, 0.15), 0 8px 10px -6px rgba(0, 0, 0, 0.1)',
        },
      },
    },
    MuiChip: {
      styleOverrides: {
        root: {
          borderRadius: 16,
          fontWeight: 500,
        },
      },
    },
  },
});
```

---

## 5. WCAG 2.1 AA Contrast Audit & Resolution Matrix

Every text-to-background pairing in the designs was programmatically evaluated for WCAG 2.1 AA compliance (requiring **$\ge 4.5:1$** for normal text $< 18\text{pt}$ / $24\text{px}$, and **$\ge 3.0:1$** for large text $\ge 18\text{pt}$ or graphical UI components).

| UI Element / Surface | Foreground Color | Background Color | Measured Ratio | WCAG AA Status | Design Action & Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Button Text** | `#FFFFFF` | `#0994DC` (Design original) | **3.34:1** | **FAIL** (Normal text) | **Adjusted to `#006EA8`** (Ratio: **5.53:1 [PASS]**). Preserves brand hue while guaranteeing crisp readability. |
| **Green Check Button** | `#FFFFFF` | `#058F01` (Design original) | **4.25:1** | **FAIL** (Normal text) | **Adjusted to `#0B7A07`** (Ratio: **5.52:1 [PASS]**). Emerald green looks identical but satisfies AA. |
| **Dark Sign In Button** | `#FFFFFF` | `#536577` (Design original) | **6.01:1** | **PASS** | Kept exact color token `#536577`. High contrast. |
| **Primary Text on White** | `#1E293B` | `#FFFFFF` | **14.63:1** | **PASS** | Core body copy and data table values. |
| **Secondary Text on White**| `#64748B` | `#FFFFFF` | **4.76:1** | **PASS** | Table headers, breadcrumbs, helper labels. |
| **Sidebar Inactive Nav** | `#64748B` | `#EDF9FF` (Sidebar Bg) | **4.70:1** | **PASS** | Crisp readable menu items. |
| **Sidebar Active Nav** | `#006EA8` | `#EDF9FF` (Sidebar Bg) | **5.16:1** | **PASS** | Active item text and icon. |
| **ALLOWED Decision Text** | `#15803D` | `#F0FDF4` (Soft Green) | **5.02:1** | **PASS** | Semantic success state text with icon. |
| **DENIED Decision Text** | `#B91C1C` | `#FEF2F2` (Soft Red) | **5.91:1** | **PASS** | Semantic failure state text with icon. |
| **Selected Table Row** | `#006EA8` | `#E0F2FE` (Tinted Blue) | **4.52:1** | **PASS** | Selected row uses tinted fill rather than solid `#0994DC` to maintain AA text contrast. |
| **Disabled Inactive Text** | `#94A3B8` | `#F1F5F9` (Disabled Bg) | **2.28:1** | **EXEMPT** | WCAG 1.4.3 explicitly exempts disabled controls. Paired with `not-allowed` cursor & tooltip. |

---

## 6. Iconography & Visual Assets

1. **System Icons (Material Icons):**
   - Search: `SearchRounded`
   - Filter: `FilterListRounded`
   - Edit: `EditOutlined`
   - Check Entitlement: `ShieldOutlined` / `VerifiedOutlined`
   - Close: `CloseRounded`
   - Password Visibility: `VisibilityOutlined` / `VisibilityOffOutlined`
   - Success Indicator: `CheckCircleRounded`
   - Error Indicator: `CancelRounded`
   - Sort Indicators: `ArrowUpwardRounded` / `ArrowDownwardRounded` / `UnfoldMoreRounded`
   - External Link: `OpenInNewRounded`
2. **Branding Asset:**
   - Wordmark: "CES Entitlements" text rendered in font weight 700 with an inline SVG bank/shield emblem in `#006EA8`. No proprietary external bank logos are embedded.
