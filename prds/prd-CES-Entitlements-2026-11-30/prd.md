---
title: CES Entitlements (Central Entitlement Service)
status: final
created: 2026-11-30
updated: 2026-11-30
---

# PRD: CES Entitlements (Central Entitlement Service)

## 0. Document Purpose
This Product Requirements Document (PRD) defines the functional requirements, user interactions, business decision rules, and non-functional specifications for the Central Entitlement Service (CES) Entitlements proof of concept (POC). CES Entitlements provides bank administrators and operational staff with a unified web portal to configure, view, and test payment entitlements for client accounts. 

This document serves as the authoritative single source of truth for downstream system architecture, epic/story decomposition, UX specifications, and test acceptance criteria. Technical implementation choices, runtime data structures, and REST API signatures are decoupled into the accompanying `addendum.md`.

---

## 1. Vision & Business Context

### 1.1 Problem Statement
In the bank's current operating model, each payment channel (e.g., Qualia Shield, SoftPro) enforces payment entitlements independently in disparate silos. This decentralization leads to inconsistent policy enforcement, fragmented auditing, operational overhead when updating limits, and significant risk of unauthorized or out-of-policy real-time payments.

### 1.2 Proposed Solution
The Central Entitlement Service (CES) introduces a single, authoritative, bank-owned decision engine and administrative interface for real-time payment entitlements. For Real-Time Payments (RTP) Send operations initiated from client channels, CES provides an immediate, auditable, and fail-closed decision (`ALLOWED` or `DENIED` with an explicit reason code). 

### 1.3 POC Scope & Strategic Goals
This POC demonstrates the end-to-end viability of the administrative UI, core entitlement directory, real-time decision simulation engine, and unified audit trail running locally on a workstation. The business scope is strictly focused on **RTP Send** transaction policy enforcement for designated client accounts.

---

## 2. Target Users & Roles

### 2.1 Jobs To Be Done (JTBD)
- **Operational Oversight (JTBD-1):** As a Bank Operations User, I want to quickly inspect and search account entitlement profiles across client channels so that I can ensure client accounts are configured according to bank credit and risk policy.
- **Limit & Channel Administration (JTBD-2):** As a Bank Operations User, I want to create and update transaction limits and product eligibilities with immediate validation so that changes take effect deterministically without manual errors.
- **Pre-Flight Payment Verification (JTBD-3):** As a Bank Operations User, I want to simulate an RTP Send transaction of any dollar amount against an account's configured limits and current daily usage so that I can verify whether a transaction would be allowed or denied, and understand the exact rule triggered.
- **Audit & Compliance Reporting (JTBD-4):** As a Bank Compliance Officer / Operations Manager, I want to view a chronological trail of all administrative actions and transaction checks, accompanied by volume trends, so that all activity is transparent and verifiable.
- **Emergency Access (JTBD-5):** As an IT Administrator, I want a secure break-glass fallback authentication path in the event that the primary corporate SSO mechanism is inaccessible.

### 2.2 User Personas & Permissions
- **Bank User:**
  - Standard operational persona who accesses the application via Corporate SSO.
  - Authorized to search, create, edit entitlements, execute check simulations, and review audit reports for all client organizations they hold (e.g., Qualia and SoftPro).
- **Admin (Break-Glass):**
  - Emergency administration persona who accesses the application via local username/password credentials.
  - Holds identical operational permissions to the Bank User in this POC, allowing full maintenance during SSO maintenance or outages.
- **Client System User (Synthetic / Seed-Only):**
  - External system actors (e.g., "SoftPro System") that do not log into the interactive web UI.
  - Represented in seed audit records as the originating initiator of channel-initiated entitlement checks.

### 2.3 Non-Users (POC Scope)
- **External End-Clients:** Corporate clients (e.g., title companies or escrow agents) do not have direct access to this internal bank administration portal.
- **General Public / Retail Customers:** This portal is strictly restricted to authorized bank internal personnel.

### 2.4 Key User Journeys

#### UJ-1: Single Sign-On and Entitlement Directory Lookup
- **Persona & Context:** Bank User (Elena, Senior Payment Operations Specialist) arriving for shift duties.
- **Entry State:** Unauthenticated browser session navigating to the application root.
- **Path:**
  1. Elena is redirected to `/login`.
  2. Elena clicks "Sign in with corporate SSO".
  3. The login card left panel displays the progress state "Authenticating..." with a spinner and "Verifying your organization account", followed briefly by "You are successfully logged in..." with a green tick, and redirects Elena to `/entitlements`.
  4. The application shell renders with the left navigation sidebar highlighting "Entitlements", and the top bar reflects her avatar, display name, and role ("Bank User ▾").
  5. Elena enters account number "1234" in the search box ("Search account or client") and presses Enter.
- **Climax:** The table instantly filters to show Qualia Account 1234 with a Per Transaction Limit of $25,000 and Day Limit of $250,000.
- **Resolution:** Elena confirms the account configuration is active; the sign-in event is recorded in the audit log (searches are not audited).

#### UJ-2: Creating a Greenfield Entitlement with Validation
- **Persona & Context:** Elena needs to onboard a newly approved title agency account for SoftPro RTP-Send.
- **Entry State:** Authenticated on `/entitlements`.
- **Path:**
  1. Elena clicks "+ Create Entitlement" (top right), navigating to `/entitlements/new` (breadcrumb "Entitlements › Create Entitlement").
  2. She selects Client "SoftPro"; the Channel dropdown auto-populates with "SoftPro".
  3. She enters Account # "9876", keeps Payment Type "RTP", and selects the "-> RTP-Send" chip.
  4. She enters Per Transaction Limit "$15,000" and Daily Transaction Limit "$100,000".
  5. She leaves Deployment as "None" and clicks "Create".
- **Climax:** The system validates that limits conform to policy ($15,000 <= $25,000 cap; Daily >= Per Txn), commits the entitlement to memory, and redirects to `/entitlements` with a success alert: "Entitlement for account 9876 successfully created."
- **Resolution:** The new row appears in the directory, and a "Create" audit event is recorded.

#### UJ-3: Simulating Transaction Eligibility (Allowed vs. Denied Checks)
- **Persona & Context:** Elena investigates a client inquiry regarding why a $22,000 RTP Send payment might fail for Account 4567.
- **Entry State:** Authenticated on `/entitlements`.
- **Path:**
  1. Elena locates row 4567 (Qualia Shield, Per Transaction Limit $20,000, Day Limit $750,000) and clicks row action "Check" (circle-check icon).
  2. The Check Entitlement popup opens as an accessible modal over the list (without route navigation), pre-filled with Account # "4567" and Payment Type "RTP", with Amount empty.
  3. Elena enters Amount "$22,000" and clicks "Check".
  4. The result box inside the popup immediately displays `DENIED` in red with reason: "Exceeds per-transaction limit ($20,000)".
  5. Elena updates Amount to "$15,000" and clicks "Check".
  6. The result box switches to `ALLOWED` in green: "Result: ALLOWED - Eligible · within per-txn and daily limits".
  7. Elena presses Escape (or clicks "✕") to dismiss the popup, and subsequently clicks row action "Edit" (pencil icon) navigating to `/entitlements/4567-RTP/edit`. From the Edit screen header, she clicks the green "Check" button top right, which opens the Check Entitlement popup pre-filled with Account # "4567" and Payment Type "RTP".
- **Climax:** Elena confirms policy boundaries seamlessly both from the directory table row and from the edit view.
- **Resolution:** Both simulation attempts generate unique audit events with distinct correlation IDs (UUID).

#### UJ-4: Audit Inspection and Activity Monitoring
- **Persona & Context:** Compliance Reviewer / Operations Manager inspecting weekly payment volume and limit alterations.
- **Entry State:** Authenticated on any page.
- **Path:**
  1. User clicks the "Audit & Reports" item in the left navigation sidebar.
  2. The page loads with default date filter "Last 7 days", displaying summary tiles: Checks run (e.g., 1,248), Allowed (1,196), Denied (52), and Limit changes (9).
  3. User inspects the "Entitlement checks per day" stacked bar chart and filters by Event Type "Edit".
  4. User clicks "Apply".
- **Climax:** The audit trail table updates to show only administrative limit modification records, displaying Time, User, Action (e.g., "Edit 4567"), and Result ("Saved").
- **Resolution:** User validates that all modifications comply with operational change standards.

---

## 3. Glossary

- **Account #:** The numeric identifier representing a commercial deposit account held at the bank.
- **Admin:** Emergency break-glass administrator persona who signs in with username and password fallback.
- **Audit Event:** An immutable record of a sign-in, sign-out, create, edit, or check event.
- **Bank User:** Standard operational persona who accesses the application via Corporate SSO to manage and test entitlements, and view reports.
- **Central Entitlement Service (CES):** The authoritative bank service responsible for storing entitlement rules and rendering real-time payment authorization decisions.
- **Channel:** The ingestion or originating software platform through which payments are submitted (e.g., Qualia Shield, SoftPro).
- **Check Entitlement Popup:** The dedicated modal simulation dialog component (titled "Check Entitlement", containing the "Check" button) that tests an account and amount against decision engine rules.
- **Client:** The institutional or enterprise corporate customer of the bank (e.g., Qualia, SoftPro) that holds one or more operating channels and deposit accounts.
- **Client System User:** Synthetic external system user (e.g., "SoftPro") that does not sign in to the UI, but appears in audit trail records for channel-initiated checks.
- **Correlation ID:** A unique identifier stored on every audit event (UUID format).
- **Daily Txn Limit:** The maximum aggregate cumulative dollar amount of outbound RTP Send payments permitted for an account within a calendar day. (The table column header is labelled "Day Limit" in the UI).
- **Decision:** The authoritative result of an entitlement check: `ALLOWED` or `DENIED`, accompanied by an explicit reason message.
- **Deployment ID:** An optional configuration identifier (e.g., `D1234`) referencing the specific infrastructure or routing environment assigned to the entitlement.
- **Entitlement:** The authoritative configuration record for one Account # + Payment Type combination, comprising Client, Channel, Product Eligibility, Per Txn Limit, Daily Txn Limit, and optional Deployment ID. Unique by Account # + Payment Type.
- **Fail Closed:** The security and risk architecture principle requiring that any check encountering missing data, unhandled errors, or malformed inputs must evaluate to `DENIED`.
- **Per Txn Limit:** The maximum dollar amount allowed for a single individual outbound RTP Send payment transaction (capped at $25,000 for this MVP; labelled "Per Transaction Limit" in forms and table).
- **Payment Type:** The underlying payment rail/instrument. In this POC, strictly `RTP` (The Clearing House Real-Time Payments).
- **Product Eligibility:** The set of payment capabilities granted to an account (`RTP-Send`, `RTP-Receive`).
- **Used Today:** The static aggregate dollar amount of settled outbound payments executed by an account on the current operating date (sourced from mock usage data).

---

## 4. Functional Requirements

### 4.1 Global Application Shell & Common Navigation
*Applies across all authenticated screens.*

#### PRD-001: Common Header & Brand
The system shall display a persistent application shell across all authenticated views containing:
1. A fixed left navigation sidebar containing:
   - The brand wordmark "CES Entitlements" (navigable home link returning to `/entitlements`).
   - Navigation items: "Entitlements" (routes to `/entitlements`), "Audit & Reports" (routes to `/reports`), and "Workflow (V2)" (visibly rendered in a disabled/greyed-out state with a "V2" badge, non-clickable).
   - The active navigation item is visually highlighted.
   - The top navigation tabs are replaced by this left sidebar.
2. A persistent top bar containing:
   - A global search input with placeholder "Search..." (visible but inactive placeholder; clicking or pressing Enter displays a "Coming soon" toast).
   - A notification bell icon (visible but inactive placeholder; clicking displays a "Coming soon" toast).
   - A right-aligned user profile displaying the user avatar, display name, and role (e.g., "Elena Rostova" / "Bank User" or "Admin").
   - A dropdown menu on the user profile containing a "Sign out" action.
*Realizes UJ-1, UJ-4.*

**Consequences (Testable):**
- Application shell is rendered on `/entitlements`, `/entitlements/new`, `/entitlements/:id/edit`, and `/reports`.
- Brand title in sidebar returns to `/entitlements`.
- Top bar search and bell icons display "Coming soon" on interaction.

#### PRD-002: Navigation Tab Routing
The system shall route user navigation based on sidebar navigation item clicks:
1. Clicking "Entitlements" navigates to `/entitlements`.
2. Clicking "Audit & Reports" navigates to `/reports`.
3. The "Workflow (V2)" item shall be visually rendered in a disabled/greyed-out state and shall not respond to click events or trigger route changes or toasts.
*Realizes UJ-1, UJ-4.*

**Consequences (Testable):**
- Clicking "Entitlements" in the sidebar loads the entitlement directory.
- Clicking "Audit & Reports" in the sidebar loads the reporting view.
- Hovering or clicking "Workflow (V2)" displays a disabled cursor style and does not navigate away.

#### PRD-003: User Session Menu & Sign-Out
The system shall provide a dropdown menu anchored to the user's avatar and display name in the top bar containing a "Sign out" action.
*Realizes UJ-1.*

**Consequences (Testable):**
- Clicking the user profile opens a dropdown showing "Sign out".
- Clicking "Sign out" terminates the session, logs a "Sign out" audit event, and redirects the browser to `/login`.

#### PRD-004: Unauthenticated Access Guard & Landing Route
The system shall enforce authentication on every application route except `/login`. After successful sign-in, the user shall always land on `/entitlements` (no redirect back to the originally attempted page).
*Realizes UJ-1.*

**Consequences (Testable):**
- Attempting to navigate directly to `/entitlements`, `/entitlements/new`, `/entitlements/:id/edit`, or `/reports` while unauthenticated immediately redirects to `/login`.
- Upon successful sign-in (via corporate SSO or admin fallback), the application always transitions to `/entitlements`.

---

### 4.2 Authentication & Access Control (Screen 1 - `/login`)
*Handles single sign-on, emergency administrator fallback, and login audit tracking.*

#### PRD-005: Login View Layout & Card
The system shall present a centralized two-panel login card:
1. Left Panel (Form):
   - Brand wordmark: "CES Entitlements".
   - Form title: "Sign in with your Corporate Account".
   - Primary action button: "Sign in with corporate SSO" (with arrow icon).
   - Help text beneath button: "You will be redirected to your organization's identity provider (SAML 2.0/OIDC)."
   - Visual divider labelled "OR".
   - Input fields: "Username" (placeholder `user@bank.com`) and "Password" (masked text input with leading icon and trailing show/hide eye toggle).
   - Submission button: "Sign In".
   - Text link: "Forgot Password?" positioned below the "Sign In" button.
   - Compliance footer notice: "Authorized bank users only; Activity is logged".
2. Right Panel (Illustration):
   - Security illustration accompanied by text: "Secure access for a better Experience".
*Realizes UJ-1.*

**Consequences (Testable):**
- Navigating to `/login` renders the two-panel authentication card centered on the screen.
- Left panel contains the corporate SSO section, divider "OR", fallback inputs, and compliance footer.
- Right panel renders the security illustration and text "Secure access for a better Experience".

#### PRD-006: Mock Corporate SSO Authentication (Primary Path)
The system shall provide a primary action button labelled "Sign in with corporate SSO", accompanied by help text: "You will be redirected to your organization's identity provider (SAML 2.0/OIDC)."
*Realizes UJ-1.*

**Consequences (Testable):**
- Clicking "Sign in with corporate SSO" initiates mock corporate SSO authentication as the default seeded "Bank User".
- Shows progress states per PRD-035 before transitioning to `/entitlements`.
- The user is granted access to the seeded client accounts (Qualia and SoftPro).
- A successful "Sign in (SSO)" event is appended to the audit log.

#### PRD-007: Administrator Break-Glass Fallback
The system shall provide an administrative fallback section separated by a visual divider labelled "OR".
*Realizes UJ-1.*

**Consequences (Testable):**
- The fallback section contains input fields: "Username" (placeholder `user@bank.com`), "Password" (masked text input with show/hide eye toggle), and a "Sign In" submission button.
- Submitting valid credentials matching the seeded Admin user in the mock users repository initiates sign-in progress states (PRD-035) and redirects to `/entitlements`.
- A successful "Sign in (Admin)" event is recorded in the audit log.
- Submitting invalid credentials fails authentication, leaves the user on `/login`, displays an inline error alert: "Invalid username or password", and records a "Sign in Failed" audit event.
- Includes a "Forgot Password?" link placed below the "Sign In" button which displays an inline message directly on the page: "Please contact your system administrator."

#### PRD-008: Admin Fallback Feature Configuration Toggle
The system shall support a backend configuration setting that determines whether the admin fallback form is active.
*Realizes UJ-1.*

**Consequences (Testable):**
- When the configuration setting is disabled, the "OR" divider, Username, Password, "Sign In" button, and "Forgot Password?" link are hidden from `/login`.
- When enabled, the fallback form is visible and interactive.

#### PRD-009: Authentication Compliance & Audit Notice
The system shall display a persistent footer notice on the login card: "Authorized bank users only; Activity is logged".
*Realizes UJ-1, UJ-4.*

**Consequences (Testable):**
- Text is visibly positioned at the bottom of the login card.
- Every login attempt (successful SSO, successful Admin, failed Admin) and logout event is captured in the audit repository.

#### PRD-035: Sign-In Progress States
Following a click on "Sign in with corporate SSO" or submitting valid credentials via "Sign In", the left panel of the login card shall transition through deterministic progress states while the sign-in call runs, prior to navigating to `/entitlements`:
1. In-Progress State: Form inputs fade out and are replaced by a centered circular progress spinner accompanied by the title "Authenticating..." and subtitle "Verifying your organization account".
2. Success State: Spinner morphs into an animated circular green checkmark badge accompanied by the text "You are successfully logged in..." and "Redirecting to Entitlements...".
3. Timing: Each progress state is displayed briefly (approximately 1 second / 600-800ms per AD-16) to provide clear visual confirmation of authentication.
4. Navigation: Following the success state, the application navigates deterministically to `/entitlements`.
5. Failure Handling: If admin credentials fail authentication, progress states are bypassed; the card remains on the form with the error alert: "Invalid username or password".
*Realizes UJ-1.*

**Consequences (Testable):**
- Clicking SSO shows "Authenticating..." spinner $\rightarrow$ green tick success $\rightarrow$ `/entitlements`.
- Valid admin credentials show "Authenticating..." spinner $\rightarrow$ green tick success $\rightarrow$ `/entitlements`.
- Invalid admin credentials immediately display "Invalid username or password" on the form.

---

### 4.3 Entitlement Directory & Search (Screen 2 - `/entitlements`)
*Displays account entitlement configurations and provides multi-criteria search.*

The view displays the page title "Entitlements" and a primary action button "+ Create Entitlement" positioned top right which opens the Create screen (`/entitlements/new`).

#### PRD-010: Client Scope Restriction
The system shall restrict the display of entitlements to only those client organizations held by the signed-in user.
*Realizes UJ-1, UJ-4.*

**Consequences (Testable):**
- For the seeded Bank User and Admin who hold both Qualia and SoftPro, all entitlements across both clients are accessible.
- If a user holds only "Qualia", entitlements associated with "SoftPro" shall not appear in the table or dropdown filter options.
- In Audit & Reports, the user only sees events associated with clients they hold, plus their own sign-in/sign-out events.

#### PRD-011: Multi-Filter Search Controls
The system shall provide search and filter controls above the entitlements table:
1. Free-text search input: "Search account or client" (executes filtering on Enter keypress or search icon click).
2. A Filter icon button that toggles an accessible filter popover panel containing:
   - Dropdown filter: "Client" (populated from user-held clients: All Clients, Qualia, SoftPro).
   - Dropdown filter: "Channel" (populated with channels corresponding to held clients: All Channels, Qualia Shield, SoftPro).
   - Dropdown filter: "Payment Type" (options: "All", "RTP"; default: "All").
   - Filter action buttons: "Apply" (executes conjunctive filtering) and "Clear Filters" (resets all filter controls).
3. Sourcing for dropdown options is dynamically drawn from reference data.
4. Search queries do NOT generate audit events.
*Realizes UJ-1.*

**Consequences (Testable):**
- Filters combine using conjunctive logic (`AND`).
- Entering an account number (e.g., "1234") and pressing Enter restricts results to rows matching account "1234".
- Text search matches either Account # or Client name.
- Sourcing for dropdown options is dynamically drawn from reference data.
- Search queries do NOT generate audit events.

#### PRD-012: Entitlements Table Columns & Formatting
The system shall render an entitlements table containing the following columns:
1. `Client` (text, e.g., "Qualia")
2. `Account` (numeric string, e.g., "1234")
3. `Channel` (text, e.g., "Qualia Shield")
4. `Product Eligibility` (text representation, e.g., "RTP-Send" or "RTP-Send & RTP-Receive")
5. `Payment Type` (text, "RTP")
6. `Per Transaction Limit` (formatted in US dollars with thousands separators; cents shown only when not zero, e.g., "$25,000", "$2,500", "$25,000.50")
7. `Day Limit` (formatted in US dollars with thousands separators; cents shown only when not zero, e.g., "$250,000", "$750,000")
8. `Deploy` (deployment ID string, or em-dash "—" if blank/null)
9. `Actions` (inline action icon buttons: Edit [pencil icon] and Check [circle-check icon], each with a tooltip and accessible aria-label)
*Realizes UJ-1, UJ-3.*

**Consequences (Testable):**
- Money display rule is applied consistently: whole dollar values do not display trailing `.00`.
- Missing or null deployment values display as "—".
- Initial startup seed data renders exactly as specified:
  - Row 1: Qualia | 1234 | Qualia Shield | RTP-Send | RTP | $25,000 | $250,000 | D1234 (Note: Day Limit for 1234 is $250,000; the design mock-up showing $25,000 is a typographical error).
  - Row 2: Qualia | 4567 | Qualia Shield | RTP-Send & RTP-Receive | RTP | $20,000 | $750,000 | D1234
  - Row 3: SoftPro | 8901 | SoftPro | RTP-Send | RTP | $2,500 | $250,000 | —

#### PRD-036: Column Sorting
Every data column header in the entitlements table shall support interactive sorting:
1. Two-state toggle: clicking an active header toggles between ascending and descending sort order; an arrow icon indicates current sort direction.
2. Single-column sorting: sorting evaluates on one column at a time.
3. Pre-paging application: sorting applies across the entire filtered dataset before pagination is calculated.
4. Default sort order: Client ascending, then Account ascending.
*Realizes UJ-1.*

**Consequences (Testable):**
- Clicking "Account" toggles sorting of all records by account number ascending, then descending.
- Paged results reflect the full dataset sort order.

#### PRD-013: Pagination & Result Status
The table footer shall display pagination controls:
1. Numbered pager with previous/next arrows and an ellipsis for long page ranges (e.g., `< 1 2 ... 5 >`).
2. The "Showing 1–N of M" text is omitted.
3. Fixed page size of 10 rows.
4. Empty state: when no records match filter criteria, the table body displays: "No entitlements found".
*Realizes UJ-1.*

**Consequences (Testable):**
- Applying an unmatched filter (e.g., account "9999") clears the rows and renders "No entitlements found".
- Pager navigates between pages when record count exceeds 10.

#### PRD-014: Row Action - Edit Navigation
Clicking the Edit icon (pencil) in any table row shall navigate to Screen 3 in edit mode (`/entitlements/:id/edit`) with the form pre-filled with that entitlement's attributes.
*Realizes UJ-3.*

**Consequences (Testable):**
- Clicking Edit on Row 1234 opens Screen 3 in "Edit Entitlement" mode.
- Form inputs (Client, Account #, Channel, Product chips, Limits, Deployment) match the selected row.

#### PRD-015: Row Action - Check Simulation Modal
Clicking the Check icon (circle-check) in any table row shall open the Check Entitlement popup modal directly over the current directory view (without route navigation), pre-filled with that row's Account # and Payment Type ("RTP"), with Amount empty ($0.00 / blank), ready for the user to enter an amount and run the check.
*Realizes UJ-3.*

**Consequences (Testable):**
- Clicking Check on Row 4567 opens the Check Entitlement popup modal over `/entitlements`.
- In the popup, Account # is set to "4567", Payment Type is set to "RTP", and Amount is empty ($0.00 / blank).
- Dismissing the popup leaves the user on `/entitlements` without page reload.

---

### 4.4 Entitlement Creation & Editing (Screen 3 - `/entitlements/new` & `/edit`)
*Provides authoring, updating, field-level validation, and audit logging for entitlement records.*

#### PRD-016: Header & Breadcrumb Navigation
The view shall display:
1. A breadcrumb hierarchy: "Entitlements › Create Entitlement" (create mode) or "Entitlements › Edit Entitlement" (edit mode).
2. Page title: "Create Entitlement" or "Edit Entitlement".
3. Bottom action buttons:
   - Create mode: "Cancel" (secondary) and "Create" (primary).
   - Edit mode: "Cancel" (secondary) and "Save" (primary).
4. Header Check Action: The Edit screen features a green "Check" button in the top right header (with shield icon) that opens the Check Entitlement popup modal pre-filled with that entitlement's Account # and Payment Type. The Create screen has no Check button.
*Realizes UJ-2, UJ-3.*

**Consequences (Testable):**
- Clicking "Entitlements" in the breadcrumb navigates back to `/entitlements` without submitting changes.
- Edit view displays green "Check" button top right; clicking it opens the Check Entitlement popup modal.
- Create view has no "Check" button.

#### PRD-017: Form Input Specification
The form shall provide the following input controls:
1. `Client` (Dropdown, placeholder "Select client"): options filtered to clients held by the user. Read-only in edit mode.
2. `Account #` (Text field, placeholder "e.g. 1234"): restricted to digit characters. Read-only in edit mode.
3. `Channel` (Dropdown, placeholder "Select channel"): options dynamically populated based on selected Client.
4. `Payment Type` (Dropdown): preselected to "RTP", read-only in both create and edit modes.
5. `Product Eligibility` (Multi-select toggle chips with design arrow icons): "-> RTP-Send" and "<- RTP-Receive".
6. `Per Transaction Limit` (Currency input, prefix "$", placeholder "0.00").
7. `Daily Transaction Limit` (Currency input, prefix "$", placeholder "0.00").
8. `Deployment` (Dropdown of known deployments, e.g., "D1234", "D5678", with an empty "None" option; optional).
*Realizes UJ-2.*

**Consequences (Testable):**
- Selecting Client "Qualia" restricts the Channel dropdown to "Qualia Shield".
- Selecting Client "SoftPro" restricts the Channel dropdown to "SoftPro".
- Entering non-digit characters in Account # is prevented or triggers a field-level error.
- Per Transaction Limit and Daily Transaction Limit accept currency numeric values (not dropdowns).

#### PRD-018: Field Validation Rules & Error Placement
The system shall perform client-side and server-side validation prior to saving:
1. Mandatory fields: Client, Account #, Channel, Payment Type, Per Transaction Limit, and Daily Transaction Limit are required.
2. Product selection: At least one product chip ("-> RTP-Send" or "<- RTP-Receive") must be active.
3. Numeric constraints: Limits must be positive numeric values greater than 0, with at most two decimal places.
4. Limit relationship: Daily Transaction Limit must be greater than or equal to Per Transaction Limit (`Daily Transaction Limit >= Per Transaction Limit`).
5. MVP Maximum Per-Txn Cap: Per Transaction Limit cannot exceed $25,000 (`Per Transaction Limit <= $25,000`).
6. Uniqueness Key: An entitlement must be uniquely identified by `Account # + Payment Type`. Attempting to create an entitlement with an existing `Account # + Payment Type` combination shall be rejected with an error: "An entitlement already exists for this Account and Payment Type."
7. Deployment Validation: If selected, the Deployment ID must exist in the known deployments reference set (e.g., `D1234`); selecting "None" or leaving empty is valid.
8. Error presentation: Validation messages shall appear directly adjacent to or beneath the offending field.
*Realizes UJ-2.*

**Consequences (Testable):**
- Submitting Per Transaction Limit of $30,000 displays: "Per-transaction limit cannot exceed $25,000".
- Submitting Daily Transaction Limit of $5,000 with Per Transaction Limit of $10,000 displays: "Daily limit must be greater than or equal to per-transaction limit".
- Deselecting both product chips displays: "At least one product must be selected".

#### PRD-019: Edit Mode Immutability Rules
In Edit mode (`/entitlements/:id/edit`), `Account #`, `Payment Type`, AND `Client` shall be read-only and immutable (an account cannot move to another client; the design comp showing an editable Client dropdown is overridden by this PRD rule). The user may modify `Channel`, `Product Eligibility`, `Per Transaction Limit`, `Daily Transaction Limit`, and `Deployment`.
*Realizes UJ-3.*

**Consequences (Testable):**
- In Edit mode, Account #, Payment Type, and Client dropdown are disabled/read-only.
- The user can modify Channel, Product chips, Limits, and Deployment.

#### PRD-020: Form Submission & State Lifecycle
1. Clicking "Save" validates all fields.
2. If validation succeeds, the entitlement is persisted in backend memory, an audit record is logged, and the user is redirected to `/entitlements` with a success banner (e.g., "Entitlement saved successfully").
3. Clicking "Cancel" discards unsaved changes and immediately returns to `/entitlements`.
*Realizes UJ-2.*

**Consequences (Testable):**
- Successful creation appends the new record to the list.
- Cancelling leaves the list unchanged.

#### PRD-021: Deletion & Deactivation Boundary
The system shall not provide deletion, deactivation, or dual-control approval mechanisms in this POC.
*Realizes UJ-2.*

**Consequences (Testable):**
- There are no "Delete", "Disable", or "Deactivate" buttons in the UI.

#### PRD-022: Entitlement Change Audit Recording
Every successful entitlement creation and edit operation shall generate an audit event containing:
1. Timestamp (ISO 8601).
2. Acting User display name.
3. Target Account #.
4. Action type ("Create" or "Edit").
5. State delta: For "Create", the initial attribute values; for "Edit", both old values and new values.
*Realizes UJ-2, UJ-4.*

**Consequences (Testable):**
- Creating or editing an entitlement increments the "Limit changes" metric on `/reports`.
- Audit table on `/reports` reflects the modification with action "Create <Account>" or "Edit <Account>". (Old/new values are stored on the event record, but not shown directly in the table columns).

---

### 4.5 Central Decision Engine & Check Simulator (Check Entitlement Popup)
*Provides real-time payment authorization simulation and decision enforcement for RTP Send.*

#### PRD-023: Check Entitlement Popup Interface & Modal Interaction
The system shall provide a dedicated simulation dialog titled "Check Entitlement" presented as an accessible modal popup:
1. Modal Container & Lifecycle:
   - Titled "Check Entitlement" with a close ("✕") button in the top right.
   - Fixed position overlay backdrop with background `rgba(15, 23, 42, 0.55)`.
   - Accessible focus trap: while open, keyboard focus is trapped within the modal (`Tab` cycles through close button, fields, and Check button).
   - Dismissal: Pressing `Escape`, clicking the backdrop, or clicking the close "✕" button closes the popup and returns keyboard focus to the triggering control.
2. Input Fields:
   - `Account #` (Text field, digits only; pre-filled when launched from a table row or Edit screen, but editable to allow testing any account number).
   - `Payment Type` (Dropdown, preselected to "RTP", read-only).
   - `Amount` (Currency input, prefix "$", placeholder "0.00"; empty/blank upon initial open, auto-focused).
3. Action Button: "Check" (executes check evaluation on click or Enter keypress in Amount).
4. Inline Result Display Box: Positioned directly inside the popup beneath the "Check" button.
5. Repeatable Simulation: The user may update the Amount value and click "Check" again without closing the modal.
6. Contextual Launch Points: The popup opens from the directory table row Check icon (PRD-015) and from the Edit screen green "Check" header button (PRD-016).
*Realizes UJ-3.*

**Consequences (Testable):**
- The modal title is "Check Entitlement"; the action button is "Check".
- The popup functions independently: a user can check any account number regardless of whether the directory or edit screen is in the background.
- Amount must be greater than $0; submitting $0 or negative amounts triggers an inline input validation error without executing a decision.
- Escape key or clicking "✕" unmounts the modal and restores focus.

#### PRD-024: Fail-Closed Decision Engine Logic
The entitlement check decision engine shall evaluate outbound RTP Send requests sequentially according to the following strict business rules:
1. **Rule 1 - Entitlement Existence:** If no entitlement matches `Account # + Payment Type`, the decision shall be `DENIED` with reason: `"No entitlement found"`.
2. **Rule 2 - Product Eligibility:** If the matched entitlement does not include `RTP-Send` in its product eligibility set, the decision shall be `DENIED` with reason: `"Not eligible for RTP-Send"`.
3. **Rule 3 - Per-Transaction Limit:** If the requested transaction Amount exceeds the entitlement's `Per Txn Limit`, the decision shall be `DENIED` with reason: `"Exceeds per-transaction limit ($X)"` (where `$X` is formatted in US dollars with thousands separators, omitting cents if zero).
4. **Rule 4 - Daily Limit Availability:** If the requested transaction Amount exceeds the remaining daily capacity (`Daily Txn Limit - Used Today`), the decision shall be `DENIED` with reason: `"Exceeds daily limit (remaining $Y)"` (where `$Y` is formatted in US dollars with thousands separators, omitting cents if zero).
5. **Rule 5 - Allowed Decision:** If all preceding rules pass, the decision shall be `ALLOWED` with rationale: `"Eligible · within per-txn and daily limits"`.
6. **Rule 6 - Fail Closed:** If any required parameter, usage record, or entitlement attribute is missing, corrupt, or unparseable, the engine shall evaluate to `DENIED` with reason: `"System error / missing entitlement data"`.
*Realizes UJ-3.*

**Seeded Baseline Usage Today:**
- Account 1234: $240,000 used today (Daily Limit $250,000 -> remaining $10,000; Per Txn Limit $25,000)
- Account 4567: $0 used today (Daily Limit $750,000 -> remaining $750,000; Per Txn Limit $20,000)
- Account 8901: $0 used today (Daily Limit $250,000 -> remaining $250,000; Per Txn Limit $2,500)

**Consequences (Testable):**
- Checking non-existent account 9999 for any amount returns `DENIED - No entitlement found`.
- Checking Account 1234 with Amount $5,000 returns `ALLOWED - Eligible · within per-txn and daily limits`.
- Checking Account 1234 with Amount $15,000 returns `DENIED - Exceeds daily limit (remaining $10,000)`.
- Checking Account 1234 with Amount $25,001 returns `DENIED - Exceeds per-transaction limit ($25,000)`.
- Checking Account 4567 with Amount $22,000 returns `DENIED - Exceeds per-transaction limit ($20,000)`.
- If an account has only `RTP-Receive`, checking any amount returns `DENIED - Not eligible for RTP-Send`.

#### PRD-025: Decision Visual Indicator & Accessibility
The simulation result box inside the Check Entitlement popup shall render decision outcomes unambiguously:
1. `ALLOWED`: Displayed with a prominent green visual background/badge, accompanied by text: "Result: ALLOWED - Eligible · within per-txn and daily limits".
2. `DENIED`: Displayed with a prominent red visual background/badge, accompanied by text: "Result: DENIED - <Reason>".
3. Visual styling shall combine high-contrast color, iconography/badges, and explicit text so that color blindness does not impede understanding.
*Realizes UJ-3.*

**Consequences (Testable):**
- Result text explicitly states "ALLOWED" or "DENIED" as readable string tokens inside the popup.

#### PRD-026: Non-Mutating Simulation Principle
Entitlement checks executed via the Check Entitlement popup are simulations only:
1. A check shall not increment, debit, or mutate the account's "Used Today" value.
2. Subsequent checks for the same account shall evaluate against the unchanged static usage seed.
*Realizes UJ-3.*

**Consequences (Testable):**
- Running an allowed check for $5,000 multiple times in succession yields identical results and identical remaining daily capacity each time.

#### PRD-027: Check Audit Event Generation
Every executed check shall generate an immutable audit event containing:
1. Timestamp (ISO 8601).
2. Acting User display name.
3. Inputs: Account #, Payment Type, Amount.
4. Decision outcome (`ALLOWED` or `DENIED`).
5. Reason string.
6. A system-generated correlation ID in UUID format.
*Realizes UJ-3, UJ-4.*

**Consequences (Testable):**
- Every click of "Check" that passes input validation generates a new audit record with a UUID correlation ID, visible on `/reports`.

#### PRD-028: Check Response Latency
The entitlement check calculation and UI rendering shall complete in under 1 second on a local workstation.
*Realizes UJ-3.*

**Consequences (Testable):**
- Clicking "Check" displays the result box almost instantaneously (< 1000ms).

---

### 4.6 Audit Trail & Operational Reports (Screen 4 - `/reports`)
*Visualizes payment volume, decision distribution, administrative actions, and chronological event logs.*

#### PRD-029: Reporting Filter Bar & Client Scope
The system shall provide a top-level filter bar containing:
1. `Date Range` dropdown: options "Last 7 days" (default), "Today", and "Last 30 days".
2. `Client` dropdown: options "All Clients", plus user-held clients ("Qualia", "SoftPro").
3. `Account #` text input: filter by specific account digits.
4. `Event Type` dropdown: options "All Events", "Sign in", "Sign out", "Check", "Create", "Edit".
5. An "Apply" submission button.
*Realizes UJ-4.*

**Consequences (Testable):**
- Reports display only events belonging to clients the user holds, plus the user's own sign-in/sign-out events.
- When a `Client` or `Account #` filter is applied, sign-in/sign-out events (which have no client or account association) are excluded from the results.
- Selecting "Today" and clicking "Apply" restricts summary tiles, charts, and table rows to events occurring on the current calendar date.

#### PRD-030: Operational Metric Summary Tiles
The system shall calculate and display four summary statistic tiles reflecting the filtered period:
1. `Checks run`: Total count of entitlement checks evaluated.
2. `Allowed`: Total count of checks evaluated to `ALLOWED` (highlighted in green).
3. `Denied`: Total count of checks evaluated to `DENIED` (highlighted in red).
4. `Limit changes`: Total count of administrative "Create" and "Edit" events.
*Realizes UJ-4.*

**Consequences (Testable):**
- On initial launch with default "Last 7 days" seed data, tiles display realistic enterprise volumes (e.g., ~1,248 checks run, ~1,196 allowed, ~52 denied, ~9 limit changes).
- Executing a live check in Screen 3 increments `Checks run` and either `Allowed` or `Denied`.
- Saving a new or modified entitlement increments `Limit changes`.
- When scoped by Client or Account #, only events matching that scope are aggregated.

#### PRD-031: Daily Check Trend Chart
The system shall render a daily stacked bar chart titled "Entitlement checks per day":
1. X-axis: Calendar dates spanning the selected date range.
2. Y-axis: Total check volume count.
3. Stacked bar segments:
   - Green segment representing `ALLOWED` checks.
   - Red segment representing `DENIED` checks.
4. A chart legend identifying "Allowed" and "Denied" color keys.
*Realizes UJ-4.*

**Consequences (Testable):**
- The chart renders a stacked bar for each day in the filtered range.
- Tooltips or bar heights accurately reflect the underlying aggregation of seeded and live audit events.

#### PRD-032: Chronological Audit Log Table
The system shall render an audit event log table sorted in reverse chronological order (newest first) with exactly four columns:
1. `Time` (Formatted timestamp, e.g., `HH:mm` or `YYYY-MM-DD HH:mm:ss`, local time "MMM d, HH:mm").
2. `User` (Acting user or client channel identifier, e.g., "Bank User", "Admin", "SoftPro").
3. `Action` (Descriptive action string, e.g., "Check 1234", "Edit 4567", "Create 9876", "Sign in (SSO)").
4. `Result` (Outcome indicator, e.g., "Allowed", "Denied", "Saved", "Success", "Failed").
*Realizes UJ-4.*

**Consequences (Testable):**
- The table displays seeded historical events and appends newly generated live events at the top.
- Old and new limit values are preserved on the underlying audit event payload but are not rendered as distinct table columns in this POC.
- Example seed rows appear as:
  - `14:02 | Bank User | Check 1234 | Allowed`
  - `13:47 | Bank User | Edit 4567 | Saved`
  - `11:15 | SoftPro | Check 8901 | Denied`
  - `09:30 | Bank User | Sign in (SSO) | Success`

#### PRD-033: Compliance Export Placeholders
The system shall display "Export CSV" and "Export PDF" action buttons in the reporting header.
*Realizes UJ-4.*

**Consequences (Testable):**
- In this POC, clicking either button does not download a file, but displays a non-blocking toast message: "Coming soon".

#### PRD-034: Observability Integration Placeholder
The system shall display a link titled "Observability dashboard (NewRelic) ↗".
*Realizes UJ-4.*

**Consequences (Testable):**
- Clicking the link does NOT open any external URL; instead, it displays a non-blocking toast message: "Coming soon".

#### PRD-037: Placeholder Controls & Coming Soon Feedback
The system shall visibly render future or out-of-scope controls across the application shell and views as placeholders to indicate forthcoming capabilities:
1. Global Search Box: Positioned in the top bar with placeholder "Search..."; clicking or pressing Enter displays a non-blocking toast: "Coming soon".
2. Notification Bell: Positioned in the top bar; clicking displays a non-blocking toast: "Coming soon".
3. Compliance Exports: "Export CSV" and "Export PDF" buttons in the reports header display a non-blocking toast: "Coming soon".
4. Observability Dashboard: Link "Observability dashboard (NewRelic) ↗" displays a non-blocking toast: "Coming soon".
5. Workflow (V2) Navigation: Rendered in the left navigation sidebar in a disabled state with a "V2" badge; non-clickable (no toast).
*Realizes UJ-1, UJ-4.*

**Consequences (Testable):**
- Interacting with any active placeholder control triggers a transient "Coming soon" notification toast without altering application state.
- Workflow (V2) sidebar item displays disabled cursor styling and does not emit toasts.

---

## 5. Non-Functional Requirements (NFRs)

### 5.1 Local Execution & Deployment
- **NFR-001: Local Workstation Execution:** The system shall execute entirely on a developer laptop or local workstation without requiring external cloud services, physical servers, or external relational database installations.
- **NFR-002: Simple Startup:** The frontend and backend shall each be startable with a single standard terminal command:
  - Frontend: `npm run dev` (Vite dev server)
  - Backend: `./mvnw spring-boot:run` (Spring Boot local server)

### 5.2 Performance & Responsiveness
- **NFR-003: Check Decision Latency:** The entitlement evaluation engine shall compute and return decisions within 1000 milliseconds on a standard local developer machine.
- **NFR-004: UI Search & Filter Responsiveness:** Search queries and table filtering on the entitlement list and audit reports shall render in under 500 milliseconds across the seeded dataset.

### 5.3 Auditability & Immutability
- **NFR-005: Audit Record Immutability:** Audit events recorded by the backend shall be immutable. The application UI shall provide no mechanism to edit, alter, or delete audit records.
- **NFR-006: Exhaustive Provenance:** Every sign-in, sign-out, entitlement creation, entitlement modification, and check simulation shall generate an audit record. Searches do NOT generate audit records.

### 5.4 Security, Integrity & Resilience
- **NFR-007: Fail-Closed Default:** In any scenario involving missing records, malformed payloads, unhandled backend exceptions, or network disconnection, the decision engine must strictly fail closed, rendering a `DENIED` result.
- **NFR-008: In-Memory Volatility Acceptance:** It is explicitly accepted that in this POC, all newly created entitlements, user modifications, and live audit events reside in server memory and are reset to the initial seed state upon backend process restart.
- **NFR-009: Session Continuity:** The authenticated session shall remain active across browser page reloads until the user explicitly signs out or the backend process is restarted.

### 5.5 Usability & Accessibility
- **NFR-010: Form Accessibility & Keyboard Navigation:** All form fields, buttons, and navigation elements shall possess explicit accessibility labels (`aria-label` / `htmlFor`), support full keyboard tab navigation, and display inline field validation error messages directly beside input controls.
- **NFR-011: Color Independence:** The system shall not convey critical information (specifically `ALLOWED` vs. `DENIED` outcomes and chart legends) solely through color; all indicators must pair color cues with clear textual tokens.
- **NFR-012: Target Desktop Form Factor:** The user interface shall be optimized for modern desktop web browsers (latest versions of Google Chrome and Microsoft Edge) at a standard resolution (1280x720 and higher). Mobile layouts are out of scope.

---

## 6. Non-Goals & Boundaries (Explicit)

The following capabilities are explicitly out of scope for this POC:
- **Production Identity Provider Integration:** No real SAML 2.0 / OIDC redirects, OAuth token exchanges, or enterprise LDAP connections.
- **Database Persistence:** No SQL or NoSQL database storage (e.g., PostgreSQL, Oracle, MongoDB); changes do not persist across process restarts.
- **Dual-Control / Maker-Checker Approval:** No four-eyes approval workflows for limit modifications or entitlement onboarding.
- **Entitlement Deletion:** No delete or deactivate capabilities in the UI.
- **Alternative Payment Rails:** No Fedwire, ACH, SWIFT, or Card network rails; RTP Send is the sole business scope.
- **Real Payment Processing:** No actual debiting of bank accounts, payment clearing, or settlement through The Clearing House RTP network.
- **Export Engine:** No actual server-side PDF generation or CSV file assembly.
- **External Observability:** No live telemetry export or active NewRelic daemon connections.
- **External Entitlement Synchronization:** No two-way synchronization with legacy channel entitlement stores.

---

## 7. MVP Scope Matrix

| Capability / Feature | In Scope for MVP | Deferred to V2 / Post-POC |
| :--- | :---: | :---: |
| Mock Corporate SSO Sign-In | Yes | Deferred (post-POC) |
| Admin Fallback Authentication | Yes | Deferred (post-POC) |
| Client-Scoped Entitlement Directory | Yes | — |
| Entitlement Creation & Editing | Yes | Deferred (post-POC) |
| Limit Validation (Cap <= $25K, Daily >= Per Txn) | Yes | Deferred (post-POC) |
| Check Entitlement Decision Engine (Fail-Closed) | Yes | Deferred (post-POC) |
| Static "Used Today" Account Simulation | Yes | Deferred (post-POC) |
| Audit Trail Logging & Summary Tiles | Yes | Deferred (post-POC) |
| 7-Day Trend Stacked Bar Chart | Yes | Deferred (post-POC) |
| CSV / PDF Export | No (Placeholder UI Only) | Deferred (post-POC) |
| Workflow (V2) Navigation Item | No (Disabled UI Only) | Deferred (post-POC) |

---

## 8. Success Metrics

- **SM-1 (Demo Fluency):** A bank demonstration user can sign in via SSO, search and locate an existing entitlement, create a new entitlement, edit an existing entitlement, execute both an `ALLOWED` and a `DENIED` check simulation, and observe all corresponding events in the Audit & Reports dashboard without errors in a single 15-minute walkthrough. Validates PRD-001 through PRD-037.
- **SM-2 (Decision Determinism):** 100% of check simulations matching valid limits return `ALLOWED`, and 100% of out-of-policy or out-of-limit checks return `DENIED` with the exact corresponding reason string. Validates PRD-024.

### Counter-Metrics (Do Not Optimize)
- **SM-C1 (Simulation Speed vs. Safety):** Do not optimize check execution speed by bypassing input validation or fail-closed checks; safety and complete audit event logging take precedence over microsecond latency gains.

---

## 9. Open Questions & Confirmation Items

None. All architectural, scope, and interface items have been closed and incorporated directly into requirements.

---

## 10. Assumptions Index

None. All preliminary working assumptions have been reviewed, decided, and converted into definitive functional and non-functional requirements.
