---
id: 2
type: story
refined: true
after: [1, "2.2"]
---

# US-008 [FE]: Check Entitlement Modal Popup Component

## Summary
Implements the reusable Check Entitlement modal popup in React and MUI v6 located at `src/features/entitlement-check/components/CheckEntitlementModal`. Mounts globally in the app shell, accessible from directory table row actions and the Edit Entitlement screen. Pre-fills account and payment type, traps keyboard focus on amount, executes real-time evaluation, and renders styled inline pass/fail decision banners.

## Context & User Stories
- **As a** bank operator inspecting an entitlement,
- **I want to** trigger a quick entitlement check popup without leaving my current screen,
- **So that** I can immediately test hypothetical transaction amounts against live limits and rules.

## Traces
- **Traces:** US-008 -> EPIC-04 -> PRD-023, PRD-024, PRD-025, PRD-026, PRD-027, PRD-028

## References
- **UX:** `ux/ux-system-ces-entitlements/EXPERIENCE.md#check-entitlement-popup`
- **UX:** `ux/ux-system-ces-entitlements/DESIGN.md` (Modals, Form inputs, Result banners)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-4` (Check Entitlement Modal Component)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-023` through `PRD-028`
- **Governance:** `docs/governance.md#frontend-conventions`

---

## Acceptance Criteria

### AC-075 (-> US-008): Reusable Modal Component Architecture
- **Given** the app shell structure,
- **When** the Check action is triggered from either the directory table row or the edit screen header,
- **Then** the single reusable modal component (`CheckEntitlementModal`) renders as an overlay without page reload.

### AC-076 (-> US-008): Focus Management & Modal Dismissal
- **Given** an active Check Entitlement modal popup,
- **When** the user presses `Escape`, clicks the backdrop, or activates the top-right `✕` close button,
- **Then** the modal unmounts/closes cleanly and returns focus to the originating trigger element.

### AC-077 (-> US-008): Contextual Pre-Population of Key Fields
- **Given** opening the modal from a specific entitlement context,
- **When** the popup opens,
- **Then** `Account Number` and `Payment Type` are pre-populated and locked as read-only values.

### AC-078 (-> US-008): Auto-Focused Transaction Amount Input
- **Given** the modal appearing on screen,
- **When** rendered,
- **Then** the `Amount` input field receives automatic focus, displaying an empty value with a leading `$` currency adornment.

### AC-079 (-> US-008): Check Execution Trigger via Button or Enter Key
- **Given** a valid amount entered in the popup,
- **When** the user clicks the modal's primary `"Check"` button or presses `Enter` while inside the amount field,
- **Then** the client dispatches `POST /api/v1/entitlements/check` with a loading indicator on the submit button.

### AC-080 (-> US-008): Inline Success Banner Presentation (ALLOWED)
- **Given** an evaluation response with `allowed: true`,
- **When** the result is received,
- **Then** an inline green success banner renders inside the modal displaying a green checkmark, the bold status `"ALLOWED"`, and the message `"Transaction entitled"`.

### AC-081 (-> US-008): Inline Denial Banner Presentation (DENIED)
- **Given** an evaluation response with `allowed: false`,
- **When** the result is received,
- **Then** an inline red alert banner renders inside the modal displaying a red warning icon, the bold status `"DENIED"`, and the descriptive reason message returned by the engine.

### AC-082 (-> US-008): Screen State Preservation on Dismissal
- **Given** multiple checks performed inside the modal,
- **When** the user closes the modal,
- **Then** the underlying directory table or edit form retains its full state, unsaved input, and scroll position unaltered.
