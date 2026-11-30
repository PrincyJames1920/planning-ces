---
id: 2
type: story
title: "US-002 [FE]: App skeleton, MUI theme from DESIGN.md, login + sign-in progress states, route guard, app shell"
parent: epic-01-sign-in-session-and-app-shell
covers:
  - PRD-001
  - PRD-002
  - PRD-003
  - PRD-004
  - PRD-005
  - PRD-006
  - PRD-007
  - PRD-008
  - PRD-009
  - PRD-035
  - PRD-037
  - NFR-001
  - NFR-009
after: [1]
refined: true
hitl: false
risk: medium
---

# US-002 [FE]: App skeleton, MUI theme from DESIGN.md, login + sign-in progress states, route guard, app shell

Traces: US-002 -> EPIC-01 -> PRD-001, PRD-002, PRD-003, PRD-004, PRD-005, PRD-006, PRD-007, PRD-008, PRD-009, PRD-035, PRD-037, NFR-001, NFR-009

## Description

Bootstrap the React 18 / TypeScript / Vite Single Page Application configured with the Material UI (MUI v6) theme derived from `DESIGN.md`. Implement centralized HTTP client (`src/shared/api/httpClient.ts`) with Bearer token injection and Vite reverse proxy (`/api` $\rightarrow$ `http://localhost:8080`). Construct the two-panel login view (`#login`) with mock SSO, admin fallback form with eye toggle, and "Forgot Password?" inline alert. Implement the deterministic sign-in progress state animations ("Authenticating..." spinner $\rightarrow$ green tick success $\rightarrow$ `/entitlements` per `PRD-035` and `AD-16`). Implement client-side session persistence in `sessionStorage` and route guard enforcing authentication on all routes except `/login`. Deliver the persistent desktop application shell (`AD-15`) with permanent left sidebar (navigable "CES Entitlements" brand link, "Entitlements", "Audit & Reports", disabled "Workflow (V2)" [no toast]) and top bar with user profile avatar menu and inactive search/bell placeholders displaying `"Coming soon"` toast (`PRD-037`).

## Requirements

1. **AC-011 (-> US-002): Two-panel login view structure and branding** (PRD-005, PRD-009, UX #login)
   **Given** an unauthenticated user navigates to `/login`
   **When** the page renders
   **Then** a centered two-panel card is displayed
   **And** the left panel renders "CES Entitlements" wordmark, title "Sign in with your Corporate Account", "Sign in with corporate SSO" button, divider "OR", fallback inputs, and compliance footer notice: "Authorized bank users only; Activity is logged"
   **And** the right panel renders the security illustration with text: "Secure access for a better Experience".

2. **AC-012 (-> US-002): Corporate SSO sign-in trigger** (PRD-006, UJ-1)
   **Given** the user is on `/login`
   **When** the user clicks "Sign in with corporate SSO"
   **Then** the frontend initiates authentication against `POST /api/v1/auth/sso`
   **And** the login card transitions immediately to the progress state (AC-016).

3. **AC-013 (-> US-002): Administrator fallback credentials and eye toggle** (PRD-007, UX #login)
   **Given** the user is on `/login` with admin fallback visible
   **When** the user enters Username and Password
   **Then** the Password field masks input by default and clicking the trailing eye icon toggles between masked and plaintext
   **And** submitting valid credentials initiates authentication against `POST /api/v1/auth/login`
   **And** submitting invalid credentials displays an inline error alert: "Invalid username or password" above the username field without navigating.

4. **AC-014 (-> US-002): Forgot password inline administrator notice** (PRD-007, UX #login)
   **Given** the user is on `/login`
   **When** the user clicks the "Forgot Password?" link placed below the "Sign In" button
   **Then** an inline informational message appears directly on the page: "Please contact your system administrator." without opening modal or navigating.

5. **AC-015 (-> US-002): Admin fallback configuration toggle handling** (PRD-008)
   **Given** the frontend mounts `/login` and queries `GET /api/v1/auth/config`
   **When** the response indicates `adminFallbackEnabled: false`
   **Then** the "OR" divider, Username, Password, "Sign In" button, and "Forgot Password?" link are unmounted from the DOM, leaving only the SSO button and compliance footer.

6. **AC-016 (-> US-002): Deterministic sign-in progress state A (Authenticating...)** (PRD-035, AD-16)
   **Given** the user triggers SSO or submits valid admin credentials on `/login`
   **When** the authentication request is in flight
   **Then** the form controls smoothly fade out and are replaced by a centered circular progress spinner (`CircularProgress`) with title "Authenticating..." and subtitle "Verifying your organization account"
   **And** this state is visible for at least 600 milliseconds.

7. **AC-017 (-> US-002): Deterministic sign-in progress state B (Verification success tick)** (PRD-035, AD-16)
   **Given** the authentication request returns HTTP 200 with Bearer token
   **When** the in-flight state completes
   **Then** the spinner transitions into a green circular checkmark badge with title "You are successfully logged in..." and subtitle "Redirecting to Entitlements..."
   **And** this state displays for approximately 800 milliseconds before route navigation transitions to `/entitlements`.

8. **AC-018 (-> US-002): Unauthenticated route guard and landing navigation** (PRD-004, NFR-009)
   **Given** the browser session has no active Bearer token in `sessionStorage`
   **When** a user attempts to navigate directly to `/entitlements`, `/entitlements/new`, `/entitlements/:id/edit`, or `/reports`
   **Then** the route guard immediately intercepts the attempt and redirects to `/login`
   **And** upon successful sign-in, the application deterministically navigates to `/entitlements`.

9. **AC-019 (-> US-002): Application shell and permanent left navigation sidebar** (PRD-001, PRD-002, AD-15, UX #app-shell)
   **Given** an authenticated session on any protected view
   **When** the application shell renders
   **Then** a permanent left sidebar (`MUI Drawer`, width 240px, `#EDF9FF`) is displayed containing:
     - "CES Entitlements" brand wordmark that acts as a home link returning to `/entitlements`
     - Navigation item "Entitlements" (active on `/entitlements*`)
     - Navigation item "Audit & Reports" (active on `/reports`).

10. **AC-020 (-> US-002): Disabled Workflow (V2) navigation item** (PRD-002, AD-15, PRD-037)
    **Given** the left navigation sidebar is visible
    **When** the user inspects or clicks "Workflow (V2)"
    **Then** it is visually rendered in a disabled state with a "V2" badge
    **And** clicking or hovering exhibits disabled cursor styling without triggering route changes, network calls, or notification toasts.

11. **AC-021 (-> US-002): Top bar placeholder interactions (Coming soon)** (PRD-037, AD-15)
    **Given** the authenticated top bar is visible
    **When** the user clicks or presses Enter inside the global search input ("Search...", width 320px) or clicks the notification bell icon
    **Then** a transient non-blocking snackbar/toast displays: "Coming soon" without altering application state.

12. **AC-022 (-> US-002): User profile menu and sign-out action** (PRD-003, UX #app-shell)
    **Given** the authenticated top bar is visible
    **When** the user clicks their avatar / display name ("Bank User" or "Admin")
    **Then** a dropdown menu appears showing a "Sign out" action
    **And** clicking "Sign out" calls `POST /api/v1/auth/logout`, clears `sessionStorage`, and redirects the browser to `/login`.

## Boundaries

- Must not change: Layout is strictly desktop web ($1280 \times 720$+); mobile viewport responsive drawer is out of scope.
- Top navigation tabs are replaced by the permanent left sidebar (`AD-15`).

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-001..PRD-009, PRD-035, PRD-037, NFR-001, NFR-009)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-9, AD-12, AD-13, AD-15, AD-16)
- design — ux/ux-system-ces-entitlements/DESIGN.md (Colors, Typography, Elevations, Components)
- design — ux/ux-system-ces-entitlements/EXPERIENCE.md (#login, #sign-in-progress, #app-shell)
- governance — docs/governance.md (STACK-03, STACK-04, UI-01..05, SEC-03, TEST-05)

## Notes

- Decision: Tab order on `/login`: SSO button $\rightarrow$ Username $\rightarrow$ Password $\rightarrow$ eye toggle $\rightarrow$ Sign In $\rightarrow$ Forgot Password?.
- Decision: Placeholders (global search, bell icon) display standardized non-blocking message "Coming soon" (`PRD-037`).
