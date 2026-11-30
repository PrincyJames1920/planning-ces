---
id: 1
type: story
title: "US-001 [BE]: Backend skeleton, seed loading, mock SSO/admin sign-in, session, audit of sign-in/out"
parent: epic-01-sign-in-session-and-app-shell
covers:
  - PRD-001
  - PRD-002
  - PRD-003
  - PRD-005
  - PRD-006
  - PRD-007
  - PRD-008
  - PRD-009
  - NFR-001
  - NFR-002
  - NFR-009
after: []
refined: true
hitl: false
risk: low
---

# US-001 [BE]: Backend skeleton, seed loading, mock SSO/admin sign-in, session, audit of sign-in/out

Traces: US-001 -> EPIC-01 -> PRD-001, PRD-002, PRD-003, PRD-005, PRD-006, PRD-007, PRD-008, PRD-009, NFR-001, NFR-002, NFR-009

## Description

Bootstrap the Java 21 / Spring Boot 3.5.16 backend service adhering to Clean Architecture layering (`domain`, `application`, `infrastructure`, `persistence`, `api`), enforce layering with ArchUnit, and initialize in-memory repositories with static JSON seed data (`users.json`, `clients.json`, `deployments.json`, `entitlements.json`, `usage.json`, `audit-seed.json`). Implement the mock corporate SSO endpoint (`POST /api/v1/auth/sso`), administrator fallback authentication with BCrypt hashing (`POST /api/v1/auth/login`), login configuration toggle (`GET /api/v1/auth/config`), user profile endpoint (`GET /api/v1/auth/me`), sign-out session termination (`POST /api/v1/auth/logout`), bearer session authentication filter, request correlation tracking filter (`X-Correlation-Id`), audit logging for all authentication events, RFC 9457 ProblemDetail exception handler, and the system health check (`GET /actuator/health`).

## Requirements

1. **AC-001 (-> US-001): Corporate SSO authentication** (PRD-006, NFR-002, AUTH-01)
   **Given** the backend application is running with seed data initialized
   **When** an unauthenticated client sends `POST /api/v1/auth/sso`
   **Then** the response status is 200 OK within 500 milliseconds
   **And** the payload contains an opaque Bearer token (UUID) and user profile (`displayName`: "Bank User", `role`: "Bank User", `heldClients`: `["Qualia", "SoftPro"]`)
   **And** an immutable audit event of type `SIGN_IN` with method `SSO` and result `Success` is recorded.

2. **AC-002 (-> US-001): Administrator fallback authentication** (PRD-007, AUTH-02, SEC-02)
   **Given** the configuration property `ces.auth.admin-fallback.enabled` is `true`
   **When** an unauthenticated client sends `POST /api/v1/auth/login` with JSON body `{"username": "admin@bank.com", "password": "Password123!"}`
   **Then** the response status is 200 OK
   **And** the payload contains a Bearer token and user profile (`displayName`: "Admin", `role`: "Admin", `heldClients`: `["Qualia", "SoftPro"]`)
   **And** an audit event of type `SIGN_IN` with method `ADMIN` and result `Success` is recorded.

3. **AC-003 (-> US-001): Failed administrator authentication** (PRD-007, AUTH-02)
   **Given** the administrator fallback is enabled
   **When** a client sends `POST /api/v1/auth/login` with invalid credentials (e.g., incorrect password)
   **Then** the response status is 401 Unauthorized with RFC 9457 ProblemDetail (`title`: "Unauthorized", `detail`: "Invalid username or password")
   **And** an audit event of type `SIGN_IN` with method `ADMIN`, actor "admin@bank.com", and result `Failed` is recorded.

4. **AC-004 (-> US-001): Administrator fallback feature toggle** (PRD-008, SEC-04)
   **Given** the configuration property `ces.auth.admin-fallback.enabled` is configured
   **When** an unauthenticated client sends `GET /api/v1/auth/config`
   **Then** the response status is 200 OK returning `{"adminFallbackEnabled": boolean}` matching the configured setting
   **And** if disabled, any call to `POST /api/v1/auth/login` returns HTTP 404 or 403.

5. **AC-005 (-> US-001): Session token lifecycle and bearer authorization** (PRD-003, NFR-009, AD-9)
   **Given** an authenticated session has been established via SSO or Admin login
   **When** a client sends a request to any protected endpoint (`/api/v1/...`) with header `Authorization: Bearer <token>`
   **Then** the request is accepted and executes under the authenticated user's security context
   **And** sending a request with an invalid, expired, or missing Bearer token returns HTTP 401 ProblemDetail.

6. **AC-006 (-> US-001): Explicit user sign-out** (PRD-003, PRD-005, AUTH-03)
   **Given** an active authenticated session
   **When** the client sends `POST /api/v1/auth/logout` with header `Authorization: Bearer <token>`
   **Then** the response status is 204 No Content (or 200 OK)
   **And** the token is immediately invalidated in the in-memory session repository
   **And** an audit event of type `SIGN_OUT` with result `Success` is recorded
   **And** subsequent requests with that token return HTTP 401.

7. **AC-007 (-> US-001): Current user context endpoint** (PRD-001, PRD-010, API-01)
   **Given** an active authenticated session for Bank User or Admin
   **When** the client sends `GET /api/v1/auth/me` with a valid Bearer token
   **Then** the response status is 200 OK returning the active user's `displayName`, `role`, and `heldClients`.

8. **AC-008 (-> US-001): Request correlation tracking & ProblemDetail error mapping** (AD-11, API-05, API-07, LOG-01)
   **Given** any incoming HTTP request to the backend
   **When** the request includes header `X-Correlation-Id: <uuid>` (or omits it)
   **Then** the response includes header `X-Correlation-Id` (propagating the provided UUID or a newly generated UUID)
   **And** any error response conforms to RFC 9457 `ProblemDetail` with attributes `type`, `title`, `status`, `detail`, `instance`, `code`, and `correlationId`.

9. **AC-009 (-> US-001): System health check endpoint** (NFR-001, AD-9, STACK-05)
   **Given** the backend Spring Boot process is running
   **When** an unauthenticated client sends `GET /actuator/health`
   **Then** the response status is 200 OK returning `{"status": "UP"}`.

10. **AC-010 (-> US-001): Clean Architecture layering and seed bootstrap validation** (ARCH-01..ARCH-09, AD-5, CODE-07)
    **Given** the backend codebase structure
    **When** ArchUnit test suite runs
    **Then** zero layering violations occur across `domain`, `application`, `infrastructure`, `persistence`, and `api`
    **And** if any seed file (`users.json`, `clients.json`, etc.) is missing or corrupt, application bootstrap fails immediately with a descriptive exception.

## Boundaries

- Must not change: Zero relational database connections; data resides strictly in concurrent in-memory maps.
- Excludes: Inactivity session expiration timer (sessions persist until explicit logout or server reset).

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-001, PRD-002, PRD-003, PRD-005, PRD-006, PRD-007, PRD-008, PRD-009, NFR-001, NFR-002, NFR-009)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-5, AD-6, AD-9, AD-11, AD-12, AD-14, Section 7 API Table)
- governance — docs/governance.md (ARCH-01..09, STACK-01, STACK-02, API-01..07, AUTH-01..04, SEC-02..05, LOG-01, TEST-01)

## Notes

- Decision: Test credentials for seeded Admin (`admin@bank.com` / `Password123!`) are documented in `backend/README.md` (`SEC-02`).
- Decision: Health check endpoint is unprefixed `GET /actuator/health` per standard Spring Boot Actuator convention.
