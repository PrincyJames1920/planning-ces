# User Experience Specification: CES Entitlements (UX System)

**Document Type:** UX System Experience Specification (`EXPERIENCE.md`)  
**Status:** Final  
**Updated:** 2026-12-03 — Audit & Reports screenshot alignment

**Visual reference:** [Audit & Reports screenshot](../screenshots/audit%20%26%20reports.png)
**Target Platform:** Desktop Web Application (Modern Google Chrome, Microsoft Edge)  
**Implementation Stack:** React 18+ / React Router / TanStack Query / React Hook Form / MUI v6  
**Design Authority:** Sally, Lead UX Designer  
**Scope:** Definitive interaction patterns, screen layouts, comprehensive state models, keyboard/focus management, and routing architecture for Central Entitlement Service (CES).

---

## Table of Contents
1. [Global Routing & Navigation Map](#global-routing--navigation-map)
2. [#login — Authentication View](#login)
3. [#sign-in-progress — Progress & Verification States](#sign-in-progress)
4. [#app-shell — Global Layout, Sidebar & Header](#app-shell)
5. [#entitlements-list — Directory & Data Table](#entitlements-list)
6. [#filter-panel — Multi-Criteria Search Popover](#filter-panel)
7. [#entitlement-form — Create & Edit Views](#entitlement-form)
8. [#check-entitlement-popup — Decision Simulation Modal](#check-entitlement-popup)
9. [#audit-reports — Compliance Metrics, Trends & Audit Log](#audit-reports)
10. [Accessibility, Focus Traps & Global Keyboard Conventions](#accessibility-focus-traps--global-keyboard-conventions)

---

## 1. Global Routing & Navigation Map

The application is architected as an authenticated Single Page Application (SPA). Unauthenticated requests redirect to `/login`. Upon successful sign-in, the user lands deterministically on `/entitlements` (`PRD-004`).

| Route Path | View / Component | Primary Purpose | Auth Guard | Breadcrumb / Shell |
| :--- | :--- | :--- | :--- | :--- |
| `/login` | `LoginView` | Corporate SSO and Admin fallback sign-in | Public (Redirects to `/entitlements` if session exists) | Standalone two-panel container (No app shell) |
| `/entitlements` | `EntitlementsDirectoryView` | Directory table, search, filter popover, pager | Required | Left Sidebar: "Entitlements" active |
| `/entitlements/new` | `EntitlementCreateView` | Greenfield entitlement authoring form | Required | Sidebar: "Entitlements" active; Breadcrumb: `Entitlements › Create Entitlement` |
| `/entitlements/:slug/edit` | `EntitlementEditView` | Entitlement editing + green Check action button | Required | Sidebar: "Entitlements" active; Breadcrumb: `Entitlements › Edit Entitlement` |
| `/reports` | `AuditReportsView` | Summary metric tiles, daily trend chart, audit log | Required | Left Sidebar: "Audit & Reports" active |
| *(None - Modal)* | `CheckEntitlementModal` | Entitlement check simulation popup | Required | Renders as accessible modal over caller view |

> [!NOTE]
> Resource identifier slug for edit routes follows Architecture Decision AD-4: strictly `{accountNumber}-{paymentType}` (e.g., `/entitlements/1234-RTP/edit`). Check Entitlement is a modal dialog and does **not** have its own URL route.

---

## 2. #login — Authentication View

```
┌──────────────────────────────────────┬──────────────────────────────────────┐
│          LEFT PANEL (Form)           │       RIGHT PANEL (Illustration)     │
│                                      │                                      │
│  [Logo] CES Entitlements             │        [Security Illustration]       │
│  Sign in with your Corporate Account │                                      │
│                                      │    "Secure access for a better       │
│  ┌────────────────────────────────┐  │     Experience"                      │
│  │ Sign in with corporate SSO    │  │                                      │
│  └────────────────────────────────┘  │                                      │
│  You will be redirected to your      │                                      │
│  organization's identity provider    │                                      │
│  (SAML 2.0/OIDC).                    │                                      │
│                                      │                                      │
│  ────────────── OR ──────────────    │                                      │
│                                      │                                      │
│  Username [user@bank.com        ]   │                                      │
│  Password [••••••••••••       👁]   │                                      │
│  ┌────────────────────────────────┐  │                                      │
│  │ Sign In                        │  │                                      │
│  └────────────────────────────────┘  │                                      │
│  Forgot Password?                    │                                      │
│                                      │                                      │
│  Authorized bank users only; Activity is logged                             │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### 2.1 Layout & Structure
- Two-column card container centered on `#F2F6FA` canvas. Card width: 1040px, height: 600px, border-radius 12px, elevation `shadow.card`.
- **Left Panel (50% width, 520px):** Pure white `#FFFFFF` surface. Holds branding wordmark, SSO action, divider, fallback credentials form, and compliance footer.
- **Right Panel (50% width, 520px):** Tinted `#EDF9FF` surface with subtle geometric security vector shield/vault illustration. Headline: *"Secure access for a better Experience"*. (Extra right-panel subtitle removed).

### 2.2 Components & Controls
1. **Brand Wordmark:** "CES Entitlements" (18px Bold `#1E293B`) with blue bank icon (`#006EA8`).
2. **SSO Button:** Full-width contained button (`#006EA8`), height 42px, white text: "Sign in with corporate SSO". SSO help text below: *"You will be redirected to your organization's identity provider (SAML 2.0/OIDC)."*
3. **Divider:** Centered text *"OR"* in 12px Medium `#64748B`.
4. **Username Field:** Standard input with placeholder `user@bank.com`, label "Username".
5. **Password Field:** Standard input with label "Password" and trailing eye toggle button.
6. **Sign In Button:** Full-width dark slate button (`#536577`), height 42px, white text: "Sign In".
7. **Forgot Password Link:** Text link `#006EA8` (12px) placed **BELOW the "Sign In" button**. Label: "Forgot Password?". Clicking renders inline message: *"Please contact your system administrator."*
8. **Compliance Footer:** 12px Regular `#64748B`: *"Authorized bank users only; Activity is logged"*.

### 2.3 States
- **Default State:** Form fields empty, SSO button ready, Sign In button enabled.
- **Validation Error:**
  - Empty username or password submitted: Highlight border in `#B91C1C`, error helper text: *"Username is required"* / *"Password is required"*.
- **Authentication Error:**
  - Bad credentials submitted (`401`): Displays high-contrast alert container above username field: Background `#FEF2F2`, border `#FECACA`, text `#B91C1C` with warning icon: *"Invalid username or password"*. Failed attempt logs a `SIGN_IN / Failed` audit event (`PRD-007`).
- **Feature Disabled State (`PRD-008`):**
  - When `ces.auth.admin-fallback.enabled = false`, the divider and fallback form are unmounted from the DOM; only the SSO button and compliance footer remain.

### 2.4 Keyboard & Focus Order
`Tab` sequence: SSO button $\rightarrow$ Username $\rightarrow$ Password $\rightarrow$ eye toggle $\rightarrow$ Sign In $\rightarrow$ Forgot Password?. `Enter` in Username or Password submits the Admin fallback form.

---

## 3. #sign-in-progress — Progress & Verification States

When the user initiates sign-in (either clicking "Sign in with corporate SSO" or submitting valid fallback credentials), the login card transitions through two deterministic progress states before navigation to `/entitlements` (timings per architecture AD-16).

### 3.1 State A: In-Progress ("Authenticating...")
```
┌──────────────────────────────────────┐
│                                      │
│             [🌀 Spinner]             │
│                                      │
│           Authenticating...          │
│   Verifying your organization        │
│   account                            │
│                                      │
└──────────────────────────────────────┘
```
- **Trigger:** Immediate response to click event.
- **Visuals:** The form inputs in the left panel smoothly fade out and are replaced by a centered loading state:
  - Circular progress spinner: 48px diameter, animated `#006EA8`.
  - Title: 18px SemiBold `#1E293B`: *"Authenticating..."*.
  - Helper copy: 14px Regular `#64748B`: *"Verifying your organization account"*.
- **ARIA:** `role="status"`, `aria-live="polite"`. Focus moves to the status container.

### 3.2 State B: Verification Success ("Tick Mark")
```
┌──────────────────────────────────────┐
│                                      │
│          [🟢 Tick Circle]            │
│                                      │
│   You are successfully logged in...  │
│    Redirecting to Entitlements...    │
│                                      │
└──────────────────────────────────────┘
```
- **Trigger:** Backend returns HTTP 200 with session token.
- **Visuals:** Spinner morphs into an animated circular green success badge (`#15803D` / soft green ring `#A7E388`):
  - Checkmark icon: Crisp white check inside filled green circle.
  - Title: 18px SemiBold `#1E293B`: *"You are successfully logged in..."*.
  - Subtext: 14px Regular `#64748B`: *"Redirecting to Entitlements..."*.
- **Duration & Transition:** Holds on screen for 600-800ms per AD-16, then transitions browser route to `/entitlements`. Audit event `SIGN_IN / Success` is recorded (`PRD-006`, `PRD-007`).

---

## 4. #app-shell — Global Layout, Sidebar & Header

The App Shell wraps all authenticated views (`/entitlements`, `/entitlements/new`, `/entitlements/:slug/edit`, `/reports`).

```
┌──────────────┬─────────────────────────────────────────────────────────────┐
│ CES Wordmark │  [🔍 Search... (Coming soon)]    [🔔]  [Avatar] Bank User ▾ │
├──────────────┼─────────────────────────────────────────────────────────────┤
│ 📋 Entitle-  │  [BREADCRUMB / VIEW HEADER]                                 │
│    ments     │                                                             │
│ 📊 Audit &   │  MAIN VIEWPORT CONTENT CANVAS                               │
│    Reports   │  (Cards, Tables, Forms, Reports)                            │
│ ⚡ Workflow  │                                                             │
│    (V2)      │                                                             │
│              │                                                             │
└──────────────┴─────────────────────────────────────────────────────────────┘
```

### 4.1 Navigation Sidebar Specs
- **Position & Sizing:** Fixed left column, width 240px, height 100vh, background `#EDF9FF`, border-right `1px solid #D4EDFC`.
- **Top Branding:** Height 64px, padding `0 20px`, aligns vertically with the top bar. Text: "CES Entitlements" (18px Bold `#1E293B`) + logo glyph. Acts as home link navigating to `/entitlements`.
- **Navigation Links:**
  - `Entitlements`: Path `/entitlements`. Icon: `TableChartOutlined` or `AssignmentOutlined`. Active when route starts with `/entitlements`.
  - `Audit & Reports`: Path `/reports`. Icon: `BarChartOutlined` or `AssessmentOutlined`. Active when route is `/reports`.
  - `Workflow (V2)`: Disabled navigation item. Icon: `AccountTreeOutlined` (`#94A3B8`). Contains trailing badge: "V2" (`#E2E8F0`, text `#64748B`, 10px). Simply disabled, non-clickable (no toast).

### 4.2 Top Bar Specs
- **Position & Sizing:** Height 64px, background `#FFFFFF`, border-bottom `1px solid #E2E8F0`, padding `0 24px`.
- **Search Placeholder:** Left-aligned. Input width 320px, height 36px, background `#F8FAFC`, border `#E2E8F0`. Placeholder: *"Search..."*. Non-interactive placeholder (`UI-05`). Pressing Enter or clicking shows toast: *"Coming soon"*.
- **Bell Icon:** Notification placeholder button. Clicking shows toast: *"Coming soon"*.
- **User Session Menu:** Right-aligned avatar (32px circle, `#E0F2FE` fill, `#006EA8` user icon), display name "Bank User" (or "Admin"), and chevron icon. Clicking opens dropdown with "Sign out". Clicking "Sign out" records `SIGN_OUT` event, clears `sessionStorage`, and redirects to `/login`.

---

## 5. #entitlements-list — Directory & Data Table

Route: `/entitlements`

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│  Entitlements                                                [+ Create Entitlement]  │
│                                                                                      │
│  [🔍 Search account or client] [Filter Icon]                                         │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  Client  Account  Channel       Product Elig.  Payment Type  Per Transaction Limit  Day Limit  Deploy  Actions │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  Qualia  1234     Qualia Shield RTP-Send       RTP           $25,000                $250,000   D1234   ✏️ 🛡️   │
│  Qualia  4567     Qualia Shield RTP-Send & Rec RTP           $20,000                $750,000   D1234   ✏️ 🛡️   │
│  SoftPro 8901     SoftPro       RTP-Send       RTP           $2,500                 $250,000   —       ✏️ 🛡️   │
├──────────────────────────────────────────────────────────────────────────────────────┤
│                                                                      [‹] [1] [2] [›] │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Layout & Controls
1. **View Header:** Page title "Entitlements" (24px Bold `#1E293B`) on left; primary action button `+ Create Entitlement` (`#006EA8`, white text) on right. Clicking navigates to `/entitlements/new`.
2. **Search Bar Container:**
   - Text input: Width 300px, height 36px, placeholder *"Search account or client"*. Leading magnifying glass icon. **Runs filter query on `Enter` keypress or search icon click** (free-text searches are not audited per `ARCH-16`).
   - Filter Button: Adjacent square icon button with filter icon (`#64748B`). Clicking toggles the [#filter-panel](#filter-panel).
3. **Data Table Structure:**
   - 9 Columns: `Client`, `Account`, `Channel`, `Product Eligibility`, `Payment Type`, `Per Transaction Limit`, `Day Limit`, `Deploy`, `Actions`.
   - **Sorting:** Every data column header features a sort toggle icon. Sorting is a **two-state toggle (ascending <-> descending), one column at a time; default sorting is Client, Account ascending**.
   - Column 8 (`Deploy`): Displays deployment ID (e.g., `D1234`) or em-dash `"—”` when blank.
   - Column 9 (`Actions`): Two distinct icon buttons with tooltips:
     - `Edit` (Pencil icon): Navigates to `/entitlements/{accountNumber}-{paymentType}/edit`.
     - `Check` (Shield with checkmark icon): **Opens the [#check-entitlement-popup](#check-entitlement-popup) modal**, pre-filled with this row's `Account #` and `Payment Type` ("RTP"), with `Amount` blank.
4. **Pager:**
   - Bottom right alignment. Page size fixed at 10 rows. Numbered buttons (`1`, `2`...) with previous/next chevrons.
   - **Per user decision:** The status text `"Showing 1-N of M"` is omitted.

### 5.2 States
- **Default State:** Seed rows loaded (Row 1234: Day Limit $250,000; Row 4567: Day Limit $750,000; Row 8901: Day Limit $250,000).
- **Row Hover State:** Row background transitions to `#F8FAFC`.
- **Selected Row State:** Row background `#E0F2FE` with 3px `#006EA8` left border, text `#006EA8` SemiBold.
- **Empty Filter State:** When query yields zero matches, table body renders a single span row: Height 160px, centered text: 14px Medium `#64748B`: *"No entitlements found"*. A text button *"Clear all filters"* allows immediate reset.
- **Success Banner State:** When returning from successful create or edit, a top banner appears: Background `#F0FDF4`, border `#BBF7D0`, text `#15803D`: *"Entitlement for account {accountNumber} successfully created"* (or *"saved"*). Auto-dismisses after 5 seconds or via "✕".

---

## 6. #filter-panel — Multi-Criteria Search Popover

Anchored to the filter icon button beside the directory search bar.

```
┌──────────────────────────────────────┐
│  Filters                             │
├──────────────────────────────────────┤
│  Client                              │
│  [All Clients                     ▾] │
│                                      │
│  Channel                             │
│  [All Channels                    ▾] │
│                                      │
│  Payment Type                        │
│  [All                             ▾] │
├──────────────────────────────────────┤
│  [Clear Filters]             [Apply] │
└──────────────────────────────────────┘
```

### 6.1 Layout & Controls
- Surface: Popover container, width 320px, padding 20px, background `#FFFFFF`, border-radius 10px, shadow `shadow.dropdown`.
- **Client Dropdown:** "All Clients", plus user-held clients ("Qualia", "SoftPro"). Selecting a client updates available Channels dynamically.
- **Channel Dropdown:** "All Channels", "Qualia Shield", "SoftPro".
- **Payment Type Dropdown:** Options: **"All", "RTP"; default: "All"**.
- **Footer Buttons:**
  - `Clear Filters` (Text button `#64748B`, hover `#1E293B`): Resets dropdowns to defaults.
  - `Apply` (Contained button `#006EA8`, height 32px): Executes conjunctive filter against table data and closes popover. Filter icon displays an active badge dot (`#006EA8`) when non-default filters are active.

---

## 7. #entitlement-form — Create & Edit Views

Routes: `/entitlements/new` (Create) and `/entitlements/:slug/edit` (Edit)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Entitlements › Edit Entitlement                      [🛡️ Check]          │
│  Edit Entitlement                                                          │
├────────────────────────────────────────────────────────────────────────────┤
│  Client *                         Account # *                              │
│  [Qualia                       🔒] [1234                                🔒]│
│                                                                            │
│  Channel *                        Payment Type *                           │
│  [Qualia Shield                 ▾] [RTP                                 🔒]│
│                                                                            │
│  Product Eligibility *                                                     │
│  [→ RTP-Send]  [← RTP-Receive]                                             │
│                                                                            │
│  Per Transaction Limit ($) *      Daily Transaction Limit ($) *            │
│  [$ 25,000.00                    ] [$ 250,000.00                          ]│
│                                                                            │
│  Deployment (Optional)                                                     │
│  [D1234                         ▾]                                         │
├────────────────────────────────────────────────────────────────────────────┤
│  [Cancel]                                                   [Save]         │
└────────────────────────────────────────────────────────────────────────────┘
```

### 7.1 Field Specifications & Slips Resolution
1. **Breadcrumb:** `Entitlements › Create Entitlement` (or `Edit Entitlement`). Clicking "Entitlements" returns to directory without saving.
2. **Page Title:** "Create Entitlement" / "Edit Entitlement" (24px Bold).
3. **Green "Check" Button (Edit Mode Only):**
   - Positioned in top right of header (`#0B7A07`, white text, shield icon).
   - **Action:** Opens the [#check-entitlement-popup](#check-entitlement-popup) modal, pre-populated with Account # and Payment Type.
   - **Create Mode:** The green Check button is **NOT present** (per user decision).
4. **Client Field:**
   - Create Mode: Editable dropdown ("Select client": "Qualia", "SoftPro").
   - Edit Mode: **READ-ONLY / DISABLED** (`PRD-019` & User decision). Background `#F1F5F9`, lock icon or disabled styling.
5. **Account # Field:**
   - Create Mode: Text input (digits only, placeholder "e.g. 1234").
   - Edit Mode: **READ-ONLY / DISABLED** (immutable composite key).
6. **Channel Field:**
   - Dropdown dynamically populated by Client: "Qualia" $\rightarrow$ "Qualia Shield"; "SoftPro" $\rightarrow$ "SoftPro". Editable in both modes.
7. **Payment Type Field:**
   - Dropdown pre-selected to "RTP". **READ-ONLY / DISABLED** in both modes (RTP is the sole supported rail).
8. **Product Eligibility Chips:**
   - Interactive toggle chips with design arrow icons: `"->"` / `→` for `RTP-Send`, `"<-"` / `←` for `RTP-Receive`.
   - Selected: `#E0F2FE` fill, `#006EA8` border, `#006EA8` text + arrow icon. At least one must be selected (`PRD-018`).
9. **Per Transaction Limit & Daily Transaction Limit:**
   - **Labels:** `"Per Transaction Limit"` and `"Daily Transaction Limit"`.
   - **Currency text inputs with `$` prefix** (slip resolved: NOT dropdowns).
   - Validation: Must be $> 0.00$, max 2 decimals. Per Transaction Limit cap $\le \$25,000$. Daily Transaction Limit $\ge$ Per Transaction Limit.
10. **Deployment Field:**
    - Dropdown of known deployments (`D1234`, `D5678`) with an empty `"None"` option (optional per user decision).
11. **Bottom Action Bar:**
    - Create Mode: `Cancel` (secondary) and `Create` (primary `#006EA8`).
    - Edit Mode: `Cancel` (secondary) and `Save` (primary `#006EA8`).

### 7.2 Validation Errors & Placements
Field validation executes on blur and on submit:
- Per Transaction Limit $> \$25,000$: Field border turns `#B91C1C`; text below: *"Per-transaction limit cannot exceed $25,000"*.
- Daily Transaction Limit $<$ Per Transaction Limit: Field border turns `#B91C1C`; text below: *"Daily limit must be greater than or equal to per-transaction limit"*.
- Both product chips deselected: Red warning text below chips: *"At least one product must be selected"*.
- Duplicate Account # + Payment Type (Create mode): Red banner below header: *"An entitlement already exists for this Account and Payment Type."*

---

## 8. #check-entitlement-popup — Decision Simulation Modal

Opened from:
1. List row `Check` icon action button.
2. Edit screen green `Check` button in top right.

```
┌──────────────────────────────────────────────────────────┐
│  Check Entitlement                                   [✕] │
├──────────────────────────────────────────────────────────┤
│  Account # *                                             │
│  [1234                                                  ]│
│                                                          │
│  Payment Type *                                          │
│  [RTP                                                 🔒]│
│                                                          │
│  Amount ($) *                                            │
│  [$ 15,000.00                                           ]│
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ Check                                              │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ [🟢 Tick] Result: ALLOWED                          │  │
│  │ Eligible · within per-txn and daily limits         │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### 8.1 Modal Interaction & Focus Trap
- **Trigger:** Click on table row Check icon or Edit screen Check button.
- **Overlay:** Fixed position `inset: 0`, background `rgba(15, 23, 42, 0.55)`.
- **Focus Management:** Focus is trapped inside modal dialog (`tab` cycles through close button, fields, Check button).
- **Dismissal:** Clicking the close `✕` button, clicking backdrop, or pressing `Escape` key immediately unmounts modal.
- **Pre-Population:**
  - `Account #`: Filled with source account (e.g., `"1234"`). Editable if operator wishes to test another account.
  - `Payment Type`: Filled with `"RTP"` (read-only).
  - `Amount`: **Empty / Blank** upon opening. Auto-focuses on open.

### 8.2 Execution & Result Rendering
- Clicking "Check" (or pressing Enter in Amount field) submits the simulation request to `POST /api/v1/entitlements/check`.
- Check is a non-mutating simulation: it reads `Used Today` but never debits limits (`PRD-026`).
- Result appears inside the popup directly beneath the "Check" button:
  - **ALLOWED Result:** Mint container `#F0FDF4`, border `#BBF7D0`, green check icon, title: *"Result: ALLOWED"*, subtext: *"Eligible · within per-txn and daily limits"* (`PRD-025`).
  - **DENIED Result:** Rose container `#FEF2F2`, border `#FECACA`, red alert icon, title: *"Result: DENIED"*, subtext: Exact reason string per `PRD-024`:
    - *"No entitlement found"*
    - *"Not eligible for RTP-Send"*
    - *"Exceeds per-transaction limit ($X)"*
    - *"Exceeds daily limit (remaining $Y)"*
    - *"System error / missing entitlement data"*
- Audit Event: Every completed check writes an immutable audit record with UUID correlation ID (`PRD-027`).

---

## 9. #audit-reports — Compliance Metrics, Trends & Audit Log

Route: `/reports`

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Audit & Reports                           [Export CSV] [Export PDF]       │
│  Audit & Reports                                                          │
├────────────────────────────────────────────────────────────────────────────┤
│  [Filter] [Last 7 days ▾] [Client ▾] [Account #] [Event Type ▾] [Search]    │
├────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐       │
│  │ 1248      ↗  │ │ 1196      ↗  │ │ 52        ↗  │ │ 9         ↗ │       │
│  │ Checks run   │ │ Allowed      │ │ Denied       │ │ Limit changes│       │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘       │
├────────────────────────────────────────────────────────────────────────────┤
│  Entitlement Checks per day          Audit Trail                          │
│  ┌──────────────────────────────┐    ┌─────────────────────────────────┐ │
│  │ Stacked daily volume chart   │    │ Time | User | Action | Result   │ │
│  │ Allowed: blue; Denied: pink   │    │ ...newest events first...       │ │
│  │ Legend beneath plot          │    └─────────────────────────────────┘ │
│  └──────────────────────────────┘    [Observability Dashboard       ↗]   │
└────────────────────────────────────────────────────────────────────────────┘
```

### 9.1 Filter Controls & Client Isolation (`PRD-029`, `AD-8`)
- **Visual authority:** [Approved screenshot](../screenshots/audit%20%26%20reports.png); [DESIGN.md 3.10–3.11](DESIGN.md#310-summary-tiles-audit--reports) specifies the local styling overrides. Keep the existing CES AppShell.
- Filter strip order: decorative filter glyph, Date Range ("Last 7 days" default, "Today", "Last 30 days"), single-select Client ("Client" means all held clients, then named held clients), digits-only Account # text input (blank means all accounts), Event Type ("Event Type" means all, then "Sign in", "Sign out", "Check", "Create", "Edit"), and "Search".
- **Explicit apply:** Search performs the PRD's Apply action; Enter in the filter form does the same. Editing filters alone does not fetch. On apply, one `GET /api/v1/reports` updates tiles, chart and table together for the same scope. Do not add From/To date fields, client multi-select, or a dropdown of account numbers.
- User Isolation: User sees operational events for held clients + their own sign-in/sign-out events.
- Client/account-specific filters must not leak other clients' events. Sign-in/out visibility remains caller-scoped per the backend contract; the UI must not invent client ownership for authentication events.

### 9.2 Summary Metric Tiles (`PRD-030`)
- Four number-first outlined tiles: Checks run (`1248`), Allowed (`1196`), Denied (`52`), Limit changes (`9`). Examples illustrate the screenshot, not hard-coded production values. All are counts; limit changes includes Create and Edit.
- Green/blue/red/amber outlines and decorative trend icons follow DESIGN.md 3.10. Trend icons do not represent computed growth.
- After successful check/create/edit and revisiting reports, fetch current aggregates for the applied scope; never increment arbitrary cached totals outside that scope.

### 9.3 Daily Trend Chart (`PRD-031`)
- Left-hand panel heading: "Entitlement Checks per day". Recharts stacked daily bar chart with blue Allowed segments and pink Denied caps; this screenshot-approved visual override replaces the prior green/red encoding on reports only.
- X-axis: calendar days in the applied range; use compact weekday labels for up to seven days, but tooltips and accessible descriptions identify the full date including year. Longer ranges use readable date labels. Cap bar widths at 28px to retain space between daily stacks. Y-axis: count, zero baseline, scale derived from the returned data.
- Legend below plot, Allowed then Denied. Hover and keyboard-focus affordances expose exact date, Allowed and Denied counts. Provide an accessible chart summary/data alternative so color and hover are not the only ways to read values.

### 9.4 Audit Trail Table (`PRD-032`)
- Right-hand panel titled "Audit Trail", exactly four columns: `Time`, `User`, `Action`, `Result`; newest first. Time retains local `"MMM d, HH:mm"` per AD-3 (not the screenshot's ambiguous time-only format).
- Canonical current-day sample rows: `14:02 / Bank User / Check 1234 / Allowed`, `13:47 / Bank User / Edit 4567 / Saved`, `11:15 / SoftPro / Check 8901 / Denied`, `09:30 / Bank User / Sign in (SSO) / Success`; prepend the current local date when rendered.
- Results are inline semantic text, not pills: Allowed/Success green, Denied/Failed red, Saved neutral. Do not replace these with Timestamp/Actor/Event Type/Details or event-type chips.
- Hide the table scrollbar while retaining scrolling; expose a keyboard-focusable, named scroll region.
- Keep a 28px non-scrolling bottom inset inside the table frame so scrolling rows do not touch the frame's bottom border.

### 9.5 Placeholders (`PRD-033`, `PRD-034`, `UI-05`)
- Header actions: green-filled `Export CSV` and green-outline `Export PDF`, both with download icons. Clicking shows *"Coming soon"*, without downloading.
- Below the Audit Trail: full-width blue `Observability Dashboard` button with a trend/external-direction icon. Accessible description: "NewRelic observability dashboard placeholder". Clicking shows *"Coming soon"*, without navigation. This is the screenshot's visible label for the PRD's NewRelic placeholder, not a new integration.

### 9.6 States, Keyboard & Responsive Layout

| State | Required behavior |
| :--- | :--- |
| Initial loading | Retain header/filter layout; mark dashboard busy, show tile/chart/table skeletons and a polite "Loading reports" status. Never present invented zero totals while fetching. |
| Applying filters | Keep draft controls available; disable duplicate Search requests, mark all three data regions busy, announce completion. Replace the snapshot together; do not mix old metrics and new rows. |
| No matching events | Show zero counts, an empty chart message "No checks in this period", and table message "No audit events found". These regions can be independently empty (e.g. Edit-only filter has changes but no check bars). |
| Error | Show server detail in an error alert with Retry for the last applied scope. Do not label stale data as the new scope or silently substitute zeros. |
| Unauthorized | Follow existing session-expiry handling; never retain a previous user's report data. |
| Keyboard | Date Range → Client → Account # → Event Type → Search; exports and Observability are native buttons. Every filter has an accessible name; chart counts have a non-pointer alternative; toast uses a polite live region. |
| Narrow desktop/mobile | Below 1100px stack chart above Audit Trail to leave room for the four table columns. Below 1000px wrap filters and use two KPI columns; below 600px use one KPI column. Permit table-container scrolling only when needed; no page-level horizontal overflow. |

**Scope:** Screenshot alignment changes presentation, not client authorization, append-only auditing, metric formulas or placeholder behavior. The [HTML mockup](mockup-audit-reports.html) is an in-browser synthetic-data demonstration, not a backend implementation: counts/chart use all matching synthetic events, while the table previews the four newest matching rows to reproduce the screenshot. Its navigation returns to the mockup index; it does not implement application routing, server loading/error states or session authorization. Production must implement the states above and the full authorized audit results, not this preview limit.

---

## 10. Accessibility, Focus Traps & Global Keyboard Conventions

### 10.1 Modal Focus Trapping Algorithm
When `CheckEntitlementModal` opens:
1. Active element prior to opening is stored in `refPreviousActiveElement`.
2. First tabbable element (`Amount` input or close `✕` button) receives focus.
3. Keydown listener on `Tab`:
   - If `Shift + Tab` on first element $\rightarrow$ wrap focus to last element ("Check" button).
   - If `Tab` on last element $\rightarrow$ wrap focus to first element (`✕` button).
4. `Escape` key immediately closes modal and restores focus to `refPreviousActiveElement`.

### 10.2 Global Keyboard Shortcuts
- `Enter` inside table search box $\rightarrow$ executes filter query.
- `Enter` inside Check modal Amount field $\rightarrow$ runs simulation check.
- `Space` / `Enter` on product chips $\rightarrow$ toggles chip selection state.
- `Escape` on open filter popover or modal $\rightarrow$ closes popover/modal cleanly.
