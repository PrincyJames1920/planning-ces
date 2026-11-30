---
id: 2
type: story
refined: true
after: [1, "1.2"]
---

# US-004 [FE]: Entitlement Directory & Search UI

## Summary
Implements the full Entitlements Directory screen in React and MUI v6, featuring a top action header, keyword search on Enter or filter icon, a client filter popover, a sortable 9-column data table, pagination with a numbered pager, row actions for Edit navigation and Check modal trigger, and zero-state handling for empty searches.

## Context & User Stories
- **As a** logged-in bank operations user (Holding Qualia and/or SoftPro),
- **I want to** browse, search, filter, and sort client entitlements in a clear 9-column directory table,
- **So that** I can rapidly inspect payment limits, check eligibility, and navigate to create or edit entitlements.

## Traces
- **Traces:** US-004 -> EPIC-02 -> PRD-010, PRD-011, PRD-012, PRD-013, PRD-014, PRD-015, PRD-036, NFR-004

## References
- **UX:** `ux/ux-system-ces-entitlements/EXPERIENCE.md#entitlements-list`
- **UX:** `ux/ux-system-ces-entitlements/DESIGN.md` (Table tokens, Elevation, Status chips)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-4` (Component layout, routes)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-10` (State management & caching)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-010` through `PRD-015`, `PRD-036`, `NFR-004`
- **Governance:** `docs/governance.md#frontend-conventions`

---

## Acceptance Criteria

### AC-032 (-> US-004): Directory Header & Create Action Navigation
- **Given** an authenticated user on `/entitlements`,
- **When** the page renders,
- **Then** the header displays the title "Entitlements" and a primary button "+ Create Entitlement", which when clicked navigates the user to `/entitlements/new`.

### AC-033 (-> US-004): Search Input & Enter Key Trigger
- **Given** the directory search input with placeholder `"Search account or client"`,
- **When** the user types a query string and presses `Enter` or clicks the filter icon,
- **Then** the search query is dispatched to the backend `GET /api/v1/entitlements?search=<query>` and the table updates with matching results.

### AC-034 (-> US-004): Client Filter Popover Multi-Select
- **Given** the client filter popover control,
- **When** the user opens the popover,
- **Then** checkboxes for held clients (Qualia, SoftPro) are presented; selecting or unselecting clients updates the directory listing to show only matching client records.

### AC-035 (-> US-004): Nine-Column Data Grid Layout
- **Given** loaded entitlement data,
- **When** the directory table renders,
- **Then** it presents exactly 9 columns matching the approved design:
  1. `Client` (text)
  2. `Account` (account number)
  3. `Channel` (API / Web)
  4. `Product Eligibility` (product chip)
  5. `Payment Type` (RTP / FedNow / ACH / Wire)
  6. `Per Transaction Limit` (formatted USD currency)
  7. `Day Limit` (formatted USD currency)
  8. `Deploy` (deployment badge or "—")
  9. `Actions` (Edit pencil icon and Check checkmark icon).

### AC-036 (-> US-004): Deployment Representation & Formatting
- **Given** entitlement records with deployment identifiers,
- **When** the table rows render,
- **Then** rows with an active deployment display a deployment badge showing the deployment name/ID, and rows without a deployment display an em-dash `"—"`.

### AC-037 (-> US-004): Two-State Column Sorting Toggles
- **Given** the 8 sortable column headers (Client, Account, Channel, Product Eligibility, Payment Type, Per Transaction Limit, Day Limit, Deploy),
- **When** a user clicks a column header,
- **Then** it toggles sort order between ascending (`asc`) and descending (`desc`) via backend query `sort=<field>,<direction>`, displaying the appropriate active sort arrow indicator without a third unsorted state.

### AC-038 (-> US-004): Numbered Pager Controls Without Showing Text
- **Given** a multi-page entitlement list,
- **When** viewing the bottom pagination bar,
- **Then** it displays numbered pagination buttons `[<] [1] [2] ... [>]` with total page count, omitting any verbose "Showing X to Y of Z" text per the approved design.

### AC-039 (-> US-004): Zero Results Search State
- **Given** a search or filter query returning zero records,
- **When** the backend returns an empty page (`items: []`),
- **Then** the table body displays a clear, centered empty state message indicating "No entitlements found matching your search" with an option to reset filters.

### AC-040 (-> US-004): Row Edit Action Navigation
- **Given** an entitlement row in the directory table,
- **When** the user clicks the Edit (pencil) icon button,
- **Then** the application navigates to `/entitlements/{accountNumber}-{paymentType}/edit` for that specific record.

### AC-041 (-> US-004): Row Check Action Popup Modal Trigger
- **Given** an entitlement row in the directory table,
- **When** the user clicks the Check (checkmark) icon button,
- **Then** the reusable Check Entitlement modal popup opens pre-filled with the row's `Account #` and `Payment Type` without navigating away from `/entitlements`.
