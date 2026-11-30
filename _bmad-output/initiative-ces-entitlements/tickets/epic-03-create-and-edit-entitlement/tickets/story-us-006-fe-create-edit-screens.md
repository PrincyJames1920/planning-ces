---
id: 2
type: story
refined: true
after: [1, "2.2"]
---

# US-006 [FE]: Create & Edit Entitlement Forms

## Summary
Implements the Create Entitlement (`/entitlements/new`) and Edit Entitlement (`/entitlements/{accountNumber}-{paymentType}/edit`) forms in React and MUI v6. Features exact label fidelity ("Per Transaction Limit", "Daily Transaction Limit"), product chips with direction arrows, read-only field locking on edit, inline validation feedback, the green "Check" header button on edit, and duplicate handling alerts.

## Context & User Stories
- **As a** bank operations specialist,
- **I want to** configure or amend client entitlement limits and product options via structured form screens,
- **So that** I have immediate guidance on limits, format errors, and convenient access to verify rules via the Check action.

## Traces
- **Traces:** US-006 -> EPIC-03 -> PRD-016, PRD-017, PRD-018, PRD-019, PRD-020, PRD-021, PRD-022

## References
- **UX:** `ux/ux-system-ces-entitlements/EXPERIENCE.md#entitlement-form`
- **UX:** `ux/ux-system-ces-entitlements/DESIGN.md` (Form controls, Chips, Alerts)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-4` (Form Routes)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-10` (Form State & Mutation)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-016` through `PRD-022`
- **Governance:** `docs/governance.md#frontend-conventions`

---

## Acceptance Criteria

### AC-053 (-> US-006): Create Entitlement Route, Breadcrumb & Header
- **Given** an authenticated user navigating to `/entitlements/new`,
- **When** the page loads,
- **Then** the breadcrumb displays `Entitlements > Create Entitlement`, the page title is `"Create Entitlement"`, and action buttons `"Cancel"` and `"Create"` are present at the bottom.

### AC-054 (-> US-006): Edit Entitlement Route, Breadcrumb & Header
- **Given** navigation to `/entitlements/{accountNumber}-{paymentType}/edit`,
- **When** the page loads,
- **Then** the breadcrumb displays `Entitlements > Edit Entitlement`, the page title is `"Edit Entitlement"`, and action buttons `"Cancel"` and `"Save"` are rendered.

### AC-055 (-> US-006): Top-Right Green Check Action Button on Edit Only
- **Given** the form header area,
- **When** rendering the Edit screen,
- **Then** a prominent green button labelled `"Check"` is displayed in the upper right header; this button is omitted from the Create screen.

### AC-056 (-> US-006): Natural Key Field Locking on Edit
- **Given** the Edit Entitlement screen,
- **When** the existing entitlement record is loaded,
- **Then** the `Client`, `Account Number`, and `Payment Type` form controls are displayed as read-only / disabled fields, preventing modifications to the composite key.

### AC-057 (-> US-006): Product Chips Selection with Direction Arrows
- **Given** the Product Eligibility selector,
- **When** the user selects product options,
- **Then** the UI renders selectable chips featuring direction arrows matching the approved UX specification (`-> RTP-Send`, `<- RTP-Receive`, `-> FedNow-Send`, `<- FedNow-Receive`).

### AC-058 (-> US-006): Currency Input Formatting & Exact Labels
- **Given** the limit inputs,
- **When** rendered on screen,
- **Then** they display the exact labels `"Per Transaction Limit"` and `"Daily Transaction Limit"`, with a leading `$` currency adornment and formatted decimal values.

### AC-059 (-> US-006): Deployment Dropdown with "None" Option
- **Given** the Deployment selector control,
- **When** the user clicks the dropdown,
- **Then** the list includes available deployments and a `"None"` option, which persists as null/empty in the backend record.

### AC-060 (-> US-006): Inline Form Validation Feedback
- **Given** empty mandatory fields or limits violating validation rules (e.g. daily limit < per-txn limit or per-txn > $25,000),
- **When** the user submits or blurs the input field,
- **Then** clear inline red validation error messages appear directly below the offending input fields and submission is blocked.

### AC-061 (-> US-006): Conflict Handling Banner for Duplicate Natural Key
- **Given** a creation submission returning HTTP 409 Conflict,
- **When** the error response is received,
- **Then** a warning alert banner appears at the top of the form stating that an entitlement for this Account Number and Payment Type already exists.

### AC-062 (-> US-006): Successful Submission Navigation & Toast
- **Given** valid form data submitted to Create or Save,
- **When** the API returns HTTP 201 or 200,
- **Then** the user is redirected to `/entitlements` and a success toast notification confirms the record was saved.

### AC-063 (-> US-006): Form Cancel Action Navigation
- **Given** the Create or Edit form,
- **When** the user clicks the `"Cancel"` button,
- **Then** the application navigates back to `/entitlements` without submitting any network request.
