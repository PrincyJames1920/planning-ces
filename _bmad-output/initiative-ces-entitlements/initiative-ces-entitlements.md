---
type: initiative
title: "CES Entitlements"
status: in-progress
sources:
  - prds/prd-CES-Entitlements-2026-11-30/prd.md
  - prds/prd-CES-Entitlements-2026-11-30/addendum.md
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - ux/ux-system-ces-entitlements/DESIGN.md
  - ux/ux-system-ces-entitlements/EXPERIENCE.md
  - docs/governance.md
companions:
  - prds/prd-CES-Entitlements-2026-11-30/prd.md
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - ux/ux-system-ces-entitlements/EXPERIENCE.md
after: []
---

# Initiative: CES Entitlements

## Description

The Central Entitlement Service (CES) Entitlements initiative delivers a unified web portal and authoritative backend decision service for managing and testing Real-Time Payment (RTP) Send entitlements for commercial deposit accounts across corporate client channels (Qualia, SoftPro). Built locally on a developer workstation as a decoupled Spring Boot 3 REST API (`backend/`) and React 18 Single Page Application (`frontend/`), the system provides operational staff with an accessible directory, instant authoring/editing with validation, deterministic fail-closed decision simulation, and an immutable 30-day audit and compliance reporting dashboard.

## Outcome

Bank operations personnel and administrators can inspect, administer, simulate pre-flight eligibility, and audit RTP Send payment limits across multi-tenant client accounts without relying on siloed channel enforcement, achieving deterministic policy decisions (`ALLOWED` or `DENIED` with explicit reason codes) in under 1 second.

## Requirements

- **R1 (PRD-001..PRD-009, PRD-035, PRD-037, NFR-001, NFR-002, NFR-009):** Sign-in, session, and application shell — Corporate SSO mock authentication, local admin break-glass login with toggle, token session continuity, deterministic sign-in progress states ("Authenticating..." spinner $\rightarrow$ green tick success $\rightarrow$ `/entitlements`), persistent left navigation sidebar, and top bar placeholders ("Coming soon").
- **R2 (PRD-010..PRD-015, PRD-036, NFR-004):** Entitlement directory and search — Client-scoped directory listing of seeded accounts (1234, 4567, 8901), multi-filter search panel (Client, Channel, Payment Type), two-state column sorting, numbered pagination, and contextual action triggers (Edit navigation and Check modal popup).
- **R3 (PRD-016..PRD-022):** Create and edit entitlement — Greenfield authoring and updating of account entitlements with business validation (Daily Limit $\ge$ Per Transaction Limit $> 0$, Per Txn cap $\le \$25,000$), duplicate conflict prevention (409), client authorization (403), edit immutability rules, and green header "Check" button on Edit.
- **R4 (PRD-023..PRD-028, NFR-003, NFR-007):** Check entitlement decision engine and popup — Accessible simulation modal popup launched from directory rows and the edit header, executing deterministic fail-closed evaluation rules against static usage, rendering visual decision outcomes (`ALLOWED` / `DENIED`), and recording check audit events.
- **R5 (PRD-029..PRD-034, NFR-005, NFR-006):** Audit and reports — 30-day relative historical audit seed synthesizer, unified reports query endpoint with client/user sign-in isolation, 4 summary metric tiles, daily stacked bar trend chart, 4-column chronological event table, and compliance export placeholders.

## Constraints

- **NFR-001 (Local Execution):** System runs entirely on a developer workstation without cloud dependencies or physical database installations.
- **NFR-002 (Simple Startup):** Frontend startable via `npm run dev` (Vite, port 5173); backend startable via `./mvnw spring-boot:run` (Spring Boot 3.5.16, port 8080).
- **NFR-003 (Check Decision Latency):** Decision engine computes and returns decisions within 1,000 milliseconds.
- **NFR-004 (Search Responsiveness):** Directory search and reports filtering render in under 500 milliseconds across seeded data.
- **NFR-005 & NFR-006 (Audit Immutability & Provenance):** Audit events are append-only and immutable; UI exposes no edit/delete actions. Every sign-in, sign-out, creation, edit, and check evaluation is audited; searches are not audited.
- **NFR-007 (Fail-Closed Default):** Missing data, syntax errors, or unhandled exceptions strictly evaluate to `DENIED` with reason `"System error / missing entitlement data"`.
- **NFR-008 (In-Memory Volatility):** All created/modified records reside in concurrent memory collections and reset to seed data on backend restart.
- **NFR-009 (Session Continuity):** Bearer token stored in browser `sessionStorage` survives page reloads until explicit sign-out or backend reset.
- **NFR-010 (Accessibility):** WCAG 2.1 AA compliance, full keyboard tab navigation, modal focus traps, and field-level inline error messages.
- **NFR-011 (Color Independence):** Status outcomes (`ALLOWED` / `DENIED`) and legends never rely solely on color; always paired with explicit text tokens.
- **NFR-012 (Desktop Target):** Optimized for Google Chrome and Microsoft Edge at $1280 \times 720$ and higher; mobile out of scope.
- **ARCH-01..ARCH-09 (Clean Architecture):** Backend structured into concentric `domain`, `application`, `infrastructure`, `persistence`, and `api` packages, enforced by ArchUnit.
- **AD-3 & API-04 (Money Precision):** `BigDecimal` scale 2 (`RoundingMode.UNNECESSARY`); values with $> 2$ decimals rejected with HTTP 400 ProblemDetail, never silently rounded. Display format: US dollars with thousands separators, omitting zero cents (`$25,000`, `$2,500.50`).
- **AD-4 (Resource Identity):** Composite slug `{accountNumber}-{paymentType}` used exclusively across routes and API endpoints; no surrogate IDs.

## Done when

1. A bank user signs in via mock SSO, observes deterministic progress states, and lands on `/entitlements` with active client scopes (Qualia, SoftPro).
2. The user searches for account "1234", sorts by column headers, filters by Channel, and pages through results.
3. The user creates a new entitlement for account "9876", edits existing account "4567" with immutability enforced, and verifies validation rules.
4. The user launches the Check Entitlement popup from the list row and edit screen, executes simulations returning both `ALLOWED` and `DENIED`, and confirms zero mutation to `Used Today`.
5. The user inspects `/reports`, verifying summary tiles, daily stacked bar chart, and chronological audit log entries populated by relative 30-day seed data and live actions.
6. ArchUnit tests pass on backend, TypeScript and Vitest suites pass with $\ge 80\%$ coverage on frontend, and Playwright E2E verifies all user journeys.

## Boundaries

- Out of scope for this POC: Live corporate IdP SAML/OIDC redirects, relational SQL persistence across restarts, dual-control maker-checker approval workflows, entitlement deletion/deactivation, payment rails other than RTP Send, real debiting/clearing of funds, server-side CSV/PDF file generation, and live NewRelic telemetry export.
- Touch point: `backend/` — Java 21 / Spring Boot 3.5.16 API service.
- Touch point: `frontend/` — React 18 / TypeScript / Vite / MUI v6 application.

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-001..PRD-037, NFR-001..NFR-012, UJ-1..UJ-4)
- prd — prds/prd-CES-Entitlements-2026-11-30/addendum.md (Seed contracts, schemas)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-1..AD-16, API table)
- design — ux/ux-system-ces-entitlements/DESIGN.md (Tokens, MUI theme mapping)
- design — ux/ux-system-ces-entitlements/EXPERIENCE.md (Interaction specifications, states, accessibility)
- governance — docs/governance.md (ARCH, STACK, API, TEST, SEC, SDLC rules)

## Notes

- Decision: 2026-11-30 UX specification settled in ux/ux-system-ces-entitlements (DESIGN.md, EXPERIENCE.md, and HTML mockups); per-epic ux-epic runs declined.
- Decision: 2026-11-30 Architecture settled in architecture/arch-spine-ces-entitlements (AD-1..AD-16, API, seed, audit); per-epic arch-epic runs declined.
- Decision: 2026-11-30 Product requirements settled in prds/prd-CES-Entitlements-2026-11-30/prd.md; per-epic prd-epic runs declined.
- Decision: 2026-11-30 Core design alignment principle adopted: Design wins for layout, labels, and look; the PRD wins for data, business rules, validation, and messages.
- Decision: 2026-11-30 FE and BE stories separated within each epic per governance SDLC-03 and AIDLC demo model (backend Spring Boot first, frontend React after).
