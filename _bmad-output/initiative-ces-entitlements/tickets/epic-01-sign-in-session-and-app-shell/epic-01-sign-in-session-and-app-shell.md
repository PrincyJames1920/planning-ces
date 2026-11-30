---
type: epic
title: "EPIC-01: Sign-in, session and app shell"
parent: initiative-ces-entitlements
status: in-progress
refined: true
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
  - NFR-002
  - NFR-009
after: []
---

# EPIC-01: Sign-in, session and app shell

Traces: PRD-001..PRD-009, PRD-035, PRD-037, NFR-001, NFR-002, NFR-009

## Description

EPIC-01 establishes the application foundations for both backend and frontend. On the backend, it delivers the Java 21 / Spring Boot 3 Clean Architecture skeleton, JSON seed loader, BCrypt credential repository, mock corporate SSO authentication, Bearer token session store, authentication audit logging, request correlation filter, and health check endpoint. On the frontend, it delivers the React 18 / TypeScript / Vite application skeleton, Material UI v6 theme derived from `DESIGN.md`, two-panel login view, deterministic sign-in progress states, client-side route guard, and persistent desktop application shell (permanent left sidebar and top bar with placeholders).

## Outcome

Authorized bank users and emergency administrators can authenticate securely via mock SSO or break-glass fallback credentials, experience deterministic visual sign-in progress feedback, and access a consistent, branded desktop application shell with session resilience across page reloads.

## Requirements

- **R1 (PRD-006, PRD-007, PRD-008, PRD-009):** Primary authentication via mock Corporate SSO (`POST /api/v1/auth/sso`) and emergency fallback authentication via local credentials (`POST /api/v1/auth/login`) with BCrypt verification and configuration toggle (`GET /api/v1/auth/config`).
- **R2 (PRD-003, PRD-005, NFR-009, AD-9):** Bearer session token issuance, `sessionStorage` persistence, sliding session continuity until explicit sign-out or backend reset, and token invalidation on sign-out (`POST /api/v1/auth/logout`).
- **R3 (PRD-006, PRD-007, PRD-009, AD-6):** Authentication audit event generation (`SIGN_IN / Success`, `SIGN_IN / Failed`, `SIGN_OUT / Success`).
- **R4 (PRD-004, PRD-035, AD-16):** Unauthenticated route guard redirecting all protected routes to `/login`, and deterministic sign-in progress states ("Authenticating..." spinner $\rightarrow$ green tick success $\rightarrow$ `/entitlements`).
- **R5 (PRD-001, PRD-002, PRD-037, AD-15):** Persistent application shell layout with permanent left sidebar (navigable "CES Entitlements" brand link, "Entitlements", "Audit & Reports", disabled "Workflow (V2)") and top bar with user profile dropdown and inactive search/bell placeholders displaying "Coming soon" toast.
- **R6 (NFR-001, NFR-002, AD-5, AD-11, AD-14):** System health check (`GET /actuator/health`), RFC 9457 ProblemDetail exception handling with correlation ID (`X-Correlation-Id`), and Clean Architecture package layering verified by ArchUnit.

## Constraints

- Backend framework pinned to Spring Boot 3.5.16 and Java 21 LTS (`STACK-01`, `STACK-02`, `AD-14`).
- Frontend stack pinned to React 18.3.1, TypeScript 5.7.3, Vite 6.0.7, and Material UI 6.4.2 (`STACK-03`, `STACK-04`, `AD-13`).
- Clean Architecture concentric packages enforced: `domain` has zero Spring/Jackson dependencies (`ARCH-01..ARCH-09`).
- Unauthenticated endpoints strictly limited to `POST /api/v1/auth/sso`, `POST /api/v1/auth/login`, `GET /api/v1/auth/config`, `GET /actuator/health`, and Swagger UI (`AD-9`).

## Done when

1. `./mvnw clean test` passes all unit, integration, and ArchUnit architectural layering tests on backend.
2. `POST /api/v1/auth/sso` returns HTTP 200 with Bearer token for seeded Bank User; `POST /api/v1/auth/login` validates seeded Admin credentials and rejects invalid passwords with 401.
3. Unauthenticated requests to protected endpoints return HTTP 401 ProblemDetail with correlation ID; unauthenticated browser visits redirect to `/login`.
4. Browser test verifies complete login flow: clicking SSO displays "Authenticating..." spinner ($\sim 600$ms), transitions to green tick mark ($\sim 800$ms), lands on `/entitlements`, and displays user avatar and role in top bar.
5. Permanent left sidebar highlights active navigation item; clicking top bar search or bell renders non-blocking "Coming soon" toast; clicking "Sign out" terminates session and redirects to `/login`.

## Boundaries

- Out of scope: Live SAML/OIDC IdP server redirects, external LDAP directory connectivity, and database persistence.
- Touch point: `backend/src/main/java/com/bank/ces/entitlements/` — Auth, User, Session, and Infrastructure packages.
- Touch point: `frontend/src/features/auth/` and `frontend/src/shared/components/layout/` — Login and shell modules.

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-001..PRD-009, PRD-035, PRD-037, NFR-001, NFR-002, NFR-009)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-5, AD-6, AD-9, AD-11, AD-12, AD-13, AD-14, AD-15, AD-16)
- design — ux/ux-system-ces-entitlements/DESIGN.md (Colors, Typography, Elevation, MUI theme)
- design — ux/ux-system-ces-entitlements/EXPERIENCE.md (#login, #sign-in-progress, #app-shell)
- governance — docs/governance.md (ARCH-01..09, STACK-01..07, API-01..07, AUTH-01..04, SEC-01..05, UI-01..05)

## Notes

- Decision: 2026-11-30 Inactivity session timeout (15 min) removed per PRD/spine source grounding; session persists until explicit sign-out or backend restart.
- Decision: 2026-11-30 Sign-in progress states (PRD-035) are frontend-only animations without additional backend endpoints (AD-16).
- Decision: 2026-11-30 Test credentials documented exclusively in `backend/README.md` (`admin@bank.com`, password: `Password123!`).
