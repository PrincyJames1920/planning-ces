---
title: "Architecture Spine: CES Entitlements"
template: arch-spine
label: "Architecture Spine"
version: 1.5.0
category: delivery
status: final
created: "2026-11-30"
updated: "2026-12-01"
---

# Architecture Spine: CES Entitlements

## Table of Contents
1. [Context and Inherited Invariants](#1-context-and-inherited-invariants)
2. [Design Paradigm and Boundaries](#2-design-paradigm-and-boundaries)
3. [Invariants and Decisions](#3-invariants-and-decisions)
4. [Consistency Conventions](#4-consistency-conventions)
5. [Stack (Adopted & Pinned)](#5-stack-adopted--pinned)
6. [Structural Seed and Operations](#6-structural-seed-and-operations)
7. [API Endpoints](#7-api-endpoints)
8. [Capability Map](#8-capability-map)
9. [Explicitly Deferred Decisions](#9-explicitly-deferred-decisions)
10. [Open Questions](#10-open-questions)

---

## 1. Context and Inherited Invariants

### 1.1 Upstream Specification Inputs
This architecture spine establishes the foundational technical contracts for the **CES Entitlements** proof of concept (POC). It directly inherits, operationalizes, and enforces specifications from the following documents:
- **PRD (status: final):** [prd.md](../../prds/prd-CES-Entitlements-2026-11-30/prd.md) (covers `PRD-001` through `PRD-037`, `NFR-001` through `NFR-012`, `UJ-1` through `UJ-4`, `SM-1`, `SM-2`).
- **PRD Addendum:** [addendum.md](../../prds/prd-CES-Entitlements-2026-11-30/addendum.md) (seed schemas, endpoint conventions, and architectural roadmaps).
- **Engineering Governance Ruleset:** [governance.md](../../docs/governance.md) (binding engineering rules categorized by `ARCH-xx`, `STACK-xx`, `API-xx`, `NAME-xx`, `CODE-xx`, `TEST-xx`, `SEC-xx`, `AUTH-xx`, `CICD-xx`, `PR-xx`, `LOG-xx`, `UI-xx`, `DOC-xx`, `AI-xx`, and `SDLC-xx`).

### 1.2 Binary Invariants and Quantitative Bounds
The architecture enforces the following hard constraints:
- **Fail-Closed Evaluation (`PRD-024 Rule 6`, `NFR-007`, `ARCH-15`):** Any missing entitlement, invalid input, parse error, or unhandled exception during an entitlement check MUST evaluate strictly to `DENIED`.
- **Append-Only Immutable Audit Log (`PRD-022`, `PRD-027`, `NFR-005`, `NFR-006`, `ARCH-16`):** Every sign-in (successful or failed), sign-out, entitlement creation, entitlement modification, and check simulation produces an immutable audit record. No API exists to edit or delete audit events. Free-text searches are explicitly not audited.
- **Non-Mutating Simulation Principle (`PRD-026`):** Running an entitlement check reads the current account daily usage but never mutates, debits, or increments `Used Today`.
- **Check Decision Latency Bound (`NFR-003`):** The backend evaluation and response rendering must execute in under 1,000 milliseconds on a standard local workstation.
- **Directory Search / Filter Latency Bound (`NFR-004`):** Entitlement searches and audit filtering must render in under 500 milliseconds across the seeded in-memory dataset.

### 1.3 PRD Clarifications (Settled)
- **PRD-032 Timestamp Rendering:** The audit trail table displays date and time in local browser time formatted as `"MMM d, HH:mm"` (e.g., `"Nov 30, 14:02"`) to accommodate multi-day ranges (7 to 30 days).
- **PRD-001 Top Bar Branding:** The "CES Entitlements" brand header acts as a navigable link returning the user to `/entitlements`.
- **Client System User Identity:** Synthetic client actors appear in audit records under their exact brand name (e.g., `"SoftPro"`, not `"SoftPro System"`).

---

## 2. Design Paradigm and Boundaries

### 2.1 Backend Architecture: Clean Architecture (`ARCH-01`..`ARCH-09`)
The backend is structured into five concentric, decoupled packages under `com.bank.ces.entitlements`:
1. **Domain (`ARCH-03`):** Pure enterprise domain models, value objects, domain enums, repository interfaces, and the core decision engine. Zero external framework dependencies (no Spring, no Jackson).
2. **Application (`ARCH-04`):** Use-case orchestration services, input/output DTOs, domain event dispatching, and business validation. Depends only on the Domain layer.
3. **Infrastructure (`ARCH-05`):** Cross-cutting concerns including JSON seed loading, `Clock` time providers, correlation ID filters, logging filters, and mock security utilities. Implements Domain interfaces.
4. **Persistence (`ARCH-06`):** Implementations of Domain repository interfaces using thread-safe in-memory collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`). Implements Domain interfaces.
5. **API (`ARCH-07`):** Spring Web `@RestController` controllers, OpenAPI definitions, validation annotations, `@RestControllerAdvice` exception mapping, and CORS configuration. Depends on Application.

Strict dependency rule: **Outer layers depend on inner layers; inner layers never depend on outer layers** (`ARCH-08`, `ARCH-09`). This is verified automatically by an ArchUnit test suite on every build.

### 2.2 Frontend Architecture: Feature-Based Modularity (`ARCH-10`..`ARCH-13`)
The React application is modularized by business feature under `src/features/`:
- `src/features/auth/` (Login card, mock SSO button, admin fallback form, session context)
- `src/features/entitlements/` (Directory table, search filters, create/edit form)
- `src/features/entitlement-check/` (Check Entitlement panel, simulation state, result badges)
- `src/features/reports/` (Summary metric cards, stacked bar trend chart, audit log table)
- `src/shared/` (Header layout, navigation tabs, UI primitives, formatters, HTTP client)
- `src/app/` (Router configuration, TanStack Query provider, global error boundary)

Components never invoke `fetch` or `axios` directly; all network requests pass through feature-level API modules leveraging a single centralized HTTP client (`src/shared/api/httpClient.ts`) (`ARCH-13`).

### 2.3 Layer & Feature Dependency Direction
```mermaid
flowchart TD
    subgraph Frontend["Frontend Architecture (React 18 + Vite)"]
        UI_APP["App Entry & Router<br>(src/app)"]
        FEAT["Feature Modules<br>(src/features/{auth, entitlements, entitlement-check, reports})"]
        SHARED["Shared Infrastructure & UI<br>(src/shared/components, src/shared/api)"]
        UI_APP --> FEAT
        FEAT --> SHARED
    end

    subgraph Backend["Backend Clean Architecture (Java 17 + Spring Boot 3)"]
        API["API Layer (@RestController, DTOs, Advice)<br>com.bank.ces.entitlements.api"]
        APP["Application Layer (Use-Case Services, Commands)<br>com.bank.ces.entitlements.application"]
        DOM["Domain Layer (Entities, Pure Decision Engine, Repos)<br>com.bank.ces.entitlements.domain"]
        INFRA["Infrastructure (JSON Loaders, Clock, Correlation)<br>com.bank.ces.entitlements.infrastructure"]
        PERSIST["Persistence (In-Memory Concurrent Repositories)<br>com.bank.ces.entitlements.persistence"]

        API --> APP
        APP -->|uses domain interfaces| DOM
        PERSIST -.->|implements domain interfaces| DOM
        INFRA -.->|implements domain interfaces| DOM
    end

    SHARED -.->|HTTP / REST (Vite Proxy :5173 -> :8080)| API
```

### 2.4 Runtime Container Topology
```mermaid
flowchart LR
    Browser["Web Browser Client<br>(React 18 SPA on localhost:5173)"]
    ViteProxy["Vite Dev Proxy<br>(localhost:5173/api)"]
    SpringBoot["Spring Boot 3 API Server<br>(localhost:8080)"]
    
    subgraph InMemStore["In-Memory Thread-Safe Data Store"]
        UserStore[("User Store<br>ConcurrentHashMap")]
        EntStore[("Entitlement Store<br>ConcurrentHashMap")]
        UsageStore[("Usage Store<br>ConcurrentHashMap")]
        AuditStore[("Audit Trail<br>CopyOnWriteArrayList")]
    end

    subgraph SeedAssets["JSON Seed Files (Classpath: resources/seed/)"]
        SeedUsers["users.json"]
        SeedClients["clients.json"]
        SeedDeploys["deployments.json"]
        SeedEnts["entitlements.json"]
        SeedUsage["usage.json"]
        SeedAudit["audit-seed.json"]
    end

    Browser -->|User Interaction| ViteProxy
    ViteProxy -->|Proxy Forwarding| SpringBoot
    SpringBoot -->|Query / Mutate| InMemStore
    SeedAssets -->|Bootstrap Load & Validate| SpringBoot
```

---

## 3. Invariants and Decisions

### AD-1: Pure Decision Engine in Backend Domain
- **Serves:** `PRD-024`, `NFR-007` · **Applies:** `ARCH-03`, `ARCH-14`, `ARCH-15`, `TEST-03`
- **Binds:** All entitlement decision evaluations (`checkEnt`).
- **Prevents:** Client-side evaluation bypass, duplicate decision logic, and framework coupling in core business rules.
- **Rule:** The decision engine resides exclusively in `com.bank.ces.entitlements.domain.service.EntitlementDecisionEngine` as a pure, deterministic Java class with zero framework annotations.
  - **Evaluation Order:**
    1. Input Validation: Request payload amount must be $> 0.00$. If $\le 0.00$, the API layer rejects the call with HTTP 400 ProblemDetail (no decision evaluated, no audit record written).
    2. Rule 1 (`NO_ENTITLEMENT`): Lookup entitlement by `Account # + Payment Type`. If absent $\rightarrow$ `DENIED` with reason `"No entitlement found"`.
    3. Rule 2 (`NOT_ELIGIBLE`): Check product eligibility set for `RTP-Send`. If absent $\rightarrow$ `DENIED` with reason `"Not eligible for RTP-Send"`.
    4. Rule 3 (`EXCEEDS_PER_TXN_LIMIT`): If `Amount > Per Txn Limit` $\rightarrow$ `DENIED` with reason `"Exceeds per-transaction limit ($X)"`.
    5. Rule 4 (`EXCEEDS_DAILY_LIMIT`): If `Amount > (Daily Txn Limit - Used Today)` $\rightarrow$ `DENIED` with reason `"Exceeds daily limit (remaining $Y)"`.
    6. Rule 5 (`ALLOWED`): If all rules pass $\rightarrow$ `ALLOWED` with reason `"Eligible · within per-txn and daily limits"`.
    7. Rule 6 (`SYSTEM_ERROR` / Fail-Closed): Any unexpected null, missing data, or unhandled exception $\rightarrow$ `DENIED` with reason `"System error / missing entitlement data"`.
  - First failing rule wins. The frontend strictly displays the server result.
- **Why:** Centralizes authoritative bank risk policy in a pure domain component that is testable with 100% branch coverage without spinning up an application context.

### AD-2: Checks are Non-Mutating Simulations
- **Serves:** `PRD-026` · **Applies:** `ARCH-03`, `ARCH-14`
- **Binds:** All executions of the Check Entitlement panel.
- **Prevents:** False depletion of client daily limits during operational pre-flight testing.
- **Rule:** The `checkEnt` operation reads the account's static `Used Today` value from `UsageRepository` to calculate `Remaining Today = Daily Txn Limit - Used Today`. It never updates or increments the `usage` store.
- **Why:** The POC models pre-flight payment verification without acting as an actual clearing rail ledger.

### AD-3: Money Representation, Scale Rejection, and Unified Display Formatting
- **Serves:** `PRD-012`, `PRD-018`, `PRD-024` · **Applies:** `API-04`, `UI-04`
- **Binds:** All monetary fields across backend and frontend.
- **Prevents:** Floating-point rounding inaccuracies, silent precision loss, and inconsistent currency strings.
- **Rule:**
  - **Backend Representation:** Represent all currency amounts using `java.math.BigDecimal` with scale 2 (`RoundingMode.UNNECESSARY`).
  - **Scale Rejection Contract:** Amounts submitted with more than 2 decimal places are strictly REJECTED with HTTP 400 ProblemDetail (`VALIDATION_ERROR`). Values are NEVER silently rounded.
  - **On the Wire:** Transmitted as standard JSON numbers with at most 2 decimals (e.g., `25000` or `25000.50`).
  - **Frontend Display Rule:** Unified formatter (`formatCurrency`) applied across directory tables, forms, summary tiles, and error/decision messages: US dollars, thousands separators, cents displayed only when non-zero (e.g., `"$25,000"`, `"$2,500"`, `"$25,000.50"`).
  - Backend decision strings use the exact same formatting rule (e.g., `"Exceeds per-transaction limit ($25,000)"`, `"Exceeds daily limit (remaining $10,000)"`).
- **Why:** Standardizes high-precision financial arithmetic while eliminating silent truncation or rounding errors.

### AD-4: Entitlement Identity, Composite Slug Key, and Immutability
- **Serves:** `PRD-014`, `PRD-015`, `PRD-018`, `PRD-019` · **Applies:** `API-08`, `ARCH-04`
- **Binds:** Entitlement resource identification, URLs, and editing lifecycle.
- **Prevents:** Ambiguous identifier schemes, duplicate records, and cross-client account reassignment.
- **Rule:**
  - **Primary Key & Resource Identifier:** Exactly ONE identifier format is used throughout the entire system: the slug `{accountNumber}-{paymentType}` (e.g., `"1234-RTP"`, `"4567-RTP"`, `"8901-RTP"`). Surrogate IDs (e.g., `"ENT-001"`) are strictly forbidden.
  - **Business Key:** Composite key consisting of `accountNumber` (string of digits preserving leading zeros) + `paymentType` (enum `RTP`).
  - **Application Routes:** Exactly five URL routes exist in the Single Page Application:
    1. `/login` (Public login card)
    2. `/entitlements` (Directory list table & search)
    3. `/entitlements/new` (Create entitlement form)
    4. `/entitlements/{accountNumber}-{paymentType}/edit` (Edit entitlement form)
    5. `/reports` (Audit & operational reports dashboard)
  - **Check Simulation Component:** Check Entitlement is a modal popup dialog, **not** a distinct route (the legacy `?check=1` query parameter is eliminated). The simulation modal is implemented as a single reusable component (`src/features/entitlement-check/components/CheckEntitlementModal.tsx`), invoked contextually from both the directory table row Check icon (PRD-015) and the Edit screen header "Check" button (PRD-016), pre-filled with `Account #` and `Payment Type` ("RTP"), with `Amount` blank.
  - **Immutability Contract:** In edit mode, `accountNumber`, `paymentType`, and `client` are strictly read-only and immutable. The backend rejects any payload attempting to alter these fields with HTTP 400 (`IMMUTABLE_FIELD_MODIFIED`).
  - **Uniqueness:** Creating an entitlement with an existing `accountNumber + paymentType` yields HTTP 409 (`DUPLICATE_ENTITLEMENT`).
- **Why:** Removes identifier redundancy across the API and UI routes while mirroring bank accounting reality where deposit accounts cannot transfer across corporate clients.

### AD-5: In-Memory Seed Persistence and Bootstrap Validation
- **Serves:** `NFR-001`, `NFR-008` · **Applies:** `STACK-06`, `ARCH-06`, `CODE-07`
- **Binds:** Persistence lifecycle and repository implementations.
- **Prevents:** Reliance on external database drivers or unvalidated seed corruption.
- **Rule:** All repositories (`EntitlementRepository`, `UserRepository`, `ClientRepository`, `DeploymentRepository`, `UsageRepository`, `AuditRepository`) are implemented in `com.bank.ces.entitlements.persistence.memory` using concurrent collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`).
  - Seed assets reside in `backend/src/main/resources/seed/`: `users.json`, `clients.json`, `deployments.json`, `entitlements.json`, `usage.json`, and `audit-seed.json`.
  - A bootstrap loader (`JsonSeedLoader`) validates and loads all files once at startup (`ApplicationRunner`).
  - If any seed file is missing, syntactically malformed, or violates domain rules (e.g., daily limit < per-txn limit), the application fails to start immediately with a descriptive startup exception (`CODE-07`).
- **Why:** Guarantees zero-infrastructure execution on any developer laptop while keeping persistence cleanly swappable for a relational database in production without touching domain code.

### AD-6: Immutable Audit Trail and Normalized Event Schema
- **Serves:** `NFR-005`, `NFR-006`, `PRD-009`, `PRD-022`, `PRD-027` · **Applies:** `ARCH-16`, `AUTH-03`, `LOG-03`
- **Binds:** All operational, administrative, and security audit event generation and storage.
- **Prevents:** Redundant denormalized text storage, audit log tampering, and inconsistent event shapes.
- **Rule:**
  - Audit events are emitted exclusively by the Application layer.
  - **Stored Record Schema:**
    ```java
    public record AuditEvent(
        String id,                 // UUID
        String correlationId,      // UUID (from request context / MDC)
        Instant timestamp,         // UTC Instant
        String actor,              // User display name (e.g. "Bank User", "Admin", "SoftPro")
        AuditEventType eventType,  // SIGN_IN, SIGN_OUT, CHECK, CREATE, EDIT
        String method,             // "SSO" or "ADMIN" (for SIGN_IN), null otherwise
        String result,             // "Success", "Failed", "Allowed", "Denied", "Saved"
        String clientId,           // Associated client ID, or null for user sign-in/out
        String accountNumber,      // Associated account number, or null for sign-in/out
        Map<String, Object> details// Structured context (inputs, reason, old/new deltas)
    ) {}
    ```
  - **Dynamic Action Derivation:** The stored record does NOT store an `action` string. The reports presentation layer dynamically derives the display string from normalized fields:
    - `CHECK` $\rightarrow$ `"Check " + accountNumber` (e.g., `"Check 1234"`)
    - `EDIT` $\rightarrow$ `"Edit " + accountNumber` (e.g., `"Edit 4567"`)
    - `CREATE` $\rightarrow$ `"Create " + accountNumber` (e.g., `"Create 9876"`)
    - `SIGN_IN` with method `"SSO"` $\rightarrow$ `"Sign in (SSO)"`
    - `SIGN_IN` with method `"ADMIN"` $\rightarrow$ `"Sign in (Admin)"`
    - `SIGN_OUT` $\rightarrow$ `"Sign out"`
  - Repository exposes only `save(AuditEvent event)`, `findById(String id)`, and `findAll(AuditFilter filter)`. There are NO update or delete methods (`ARCH-16`).
  - Free-text directory searches are NOT audited. Failed admin sign-ins are recorded as `SIGN_IN / Failed`.
- **Why:** Normalizes the audit store, prevents string formatting drift, and enforces non-repudiation.

### AD-7: Relative Startup Seed Generation for 30-Day Historical Trends
- **Serves:** `PRD-029`, `PRD-030`, `PRD-031`, `PRD-032` · **Applies:** `ARCH-05`, `CODE-06`, `CODE-07`
- **Binds:** Historical audit data generation for reports across 7-day and 30-day filters.
- **Prevents:** Stale, hardcoded dates in seed files causing date range filters to appear empty after calendar progression.
- **Rule:** The seed file `audit-seed.json` stores daily volumetric distribution offsets spanning days-ago `-29..0` and the canonical PRD table rows:
  - At startup, a deterministic event synthesizer (`AuditSeedSynthesizer`) expands these templates relative to `clock.instant()`:
    - Generates ~1,248 total checks, ~1,196 allowed, ~52 denied, and ~9 limit changes across the "Last 7 days" window (`days-ago -6..0`), and additional scaled historical volume across `days-ago -29..-7` to fully populate the "Last 30 days" view.
    - **Today's Canonical Rows:** The 4 exact example rows from `PRD-032` (`14:02 | Bank User | Check 1234 | Allowed`, `13:47 | Bank User | Edit 4567 | Saved`, `11:15 | SoftPro | Check 8901 | Denied`, `09:30 | Bank User | Sign in (SSO) | Success`) are synthesized as the newest seeded rows and MUST all fall on TODAY (local server date), placed between startup-of-day and current launch time in exact PRD order.
    - Uses a fixed PRNG seed (`seed = 42`) to guarantee deterministic numbers on every application launch.
- **Why:** Ensures demo consistency and realistic enterprise charting out of the box regardless of what date or time the POC is evaluated.

### AD-8: Backend-Computed Unified Operational Reports with User Sign-In Isolation
- **Serves:** `PRD-010`, `PRD-029`, `PRD-030`, `PRD-031`, `PRD-032` · **Applies:** `ARCH-04`, `ARCH-10`, `CODE-06`
- **Binds:** Reporting calculation, privacy, and delivery contracts.
- **Prevents:** Cross-user authentication event leakage and client-side aggregation inconsistencies.
- **Rule:** A single backend reporting endpoint (`GET /api/v1/reports`) accepts query parameters (`dateRange`, `client`, `accountNumber`, `eventType`, `page`, `size`) and returns an aggregated composite response:
  - **Client & User Isolation Rule:** The report includes:
    1. Operational events (`CHECK`, `CREATE`, `EDIT`) matching client organizations held by the active user.
    2. Authentication events (`SIGN_IN`, `SIGN_OUT`) belonging STRICTLY to the currently authenticated user. A user cannot view sign-in/out records of other bank users.
  - **Filter Exclusion Rule:** When a `client` or `accountNumber` filter is applied, sign-in/sign-out events (which possess no client or account association) are automatically excluded from the results.
  - "Today" is evaluated using the server's local date via an injected `java.time.Clock` (`CODE-06`).
- **Why:** Protects user privacy across internal staff while keeping aggregation logic strictly within the backend.

### AD-9: Mock Authentication, Unauthenticated Documentation, and Session Security
- **Serves:** `PRD-005`, `PRD-006`, `PRD-007`, `PRD-008`, `NFR-009` · **Applies:** `AUTH-01`, `AUTH-02`, `SEC-02`, `SEC-03`, `SEC-04`, `STACK-05`
- **Binds:** Security context, session lifecycle, and authentication filters.
- **Prevents:** Unsecured operational endpoints while keeping local API documentation frictionless.
- **Rule:**
  - **SSO Mock:** Calling `POST /api/v1/auth/sso` immediately authenticates the caller as the seeded `"Bank User"` without external redirects (`AUTH-01`).
  - **Admin Fallback:** Calling `POST /api/v1/auth/login` checks credentials against BCrypt hashes stored in `users.json` using Spring Security Crypto (`BCryptPasswordEncoder`) (`AUTH-02`, `SEC-02`).
  - **Credential Storage & Documentation:** Test passwords are NEVER hardcoded in the architecture spine. Seed passwords and test accounts are documented exclusively in `backend/README.md` (`SEC-02`, `DOC-01`). The admin username `admin@bank.com` is preserved in the spine for contract visibility.
  - **Session Model:** The backend issues an opaque cryptographically random bearer token (UUID), stored in `InMemorySessionRepository` mapped to user identity and held client scopes.
  - **Client Handling:** The frontend stores the token in `sessionStorage` and attaches it as an `Authorization: Bearer <token>` header on all requests.
  - **Continuity:** Browser page reloads preserve the session. Backend restart invalidates in-memory sessions; any subsequent request returns HTTP 401, triggering frontend redirection to `/login` (`NFR-009`, `SEC-03`).
  - **Admin Toggle:** Spring property `ces.auth.admin-fallback.enabled` (default `true`) controls whether password authentication is active. Exposed to the UI via `GET /api/v1/auth/config`. If `false`, the backend rejects password login and the UI hides the form (`SEC-04`).
  - **Unauthenticated Endpoints:** Exactly five paths are unauthenticated locally:
    1. `POST /api/v1/auth/sso`
    2. `POST /api/v1/auth/login`
    3. `GET /api/v1/auth/config`
    4. `GET /actuator/health`
    5. `/swagger-ui.html`, `/swagger-ui/**`, and `/v3/api-docs/**` (`STACK-05`).
    All other application endpoints require an active bearer session.
- **Why:** Provides realistic token security while keeping local Swagger UI exploration frictionless for developers.

### AD-10: Multi-Tenant Client Scope Enforcement and Creation Authorization
- **Serves:** `PRD-010`, `PRD-029` · **Applies:** `ARCH-04`, `API-06`, `SEC-07`
- **Binds:** All data access operations across entitlements and reporting.
- **Prevents:** Unauthorized cross-client data leakage and illegal entitlement creation.
- **Rule:** Client isolation is enforced within the backend Application layer:
  - The authenticated user's session resolves to a set of `heldClients` (e.g., `["Qualia", "SoftPro"]`).
  - For directory search (`/getEnt`), results are strictly filtered to the user's held clients.
  - **Read/Update/Check Scope Violation:** For single entitlement lookup, update, check, or audit inspection: if the targeted client is not held by the user, the backend returns HTTP 404 (`NOT_FOUND`), refusing to reveal that the record exists.
  - **Create Scope Violation:** Attempting to create an entitlement (`createEnt`) specifying a client that the authenticated user does not hold returns HTTP 403 Forbidden with error code `FORBIDDEN_CLIENT`. (This is an authoritative authorization denial, not a missing resource lookup; recorded as an extension of `API-06`).
- **Why:** Enforces proper HTTP semantics (403 for unauthorized intent on known input vs 404 for resource non-disclosure) while upholding complete tenant boundary isolation.

### AD-11: Standardized RFC 9457 ProblemDetail and Request Correlation
- **Serves:** `PRD-024`, `PRD-027` · **Applies:** `API-05`, `API-06`, `API-07`, `LOG-01`
- **Binds:** Error responses, HTTP logging, and request tracing.
- **Prevents:** Leaking Java stack traces and inconsistent frontend error handling.
- **Rule:**
  - All errors conform to Spring Boot 3 `ProblemDetail` (RFC 9457) with extended fields:
    ```json
    {
      "type": "about:blank",
      "title": "Validation Error",
      "status": 400,
      "detail": "Invalid entitlement request parameters",
      "instance": "/api/v1/entitlements",
      "code": "VALIDATION_ERROR",
      "correlationId": "8b92d6e4-4a25-4c07-9bb3-5db9d38c64a1",
      "errors": [
        { "field": "perTxnLimit", "message": "Per-transaction limit cannot exceed $25,000" }
      ]
    }
    ```
  - **Correlation Tracking:** A servlet filter (`CorrelationIdFilter`) inspects `X-Correlation-Id`. If missing, it generates a UUID, attaches it to the response header, injects it into SLF4J MDC, and stamps it on all generated audit events (`API-07`, `LOG-01`).
- **Why:** Provides unified, parseable error payloads for frontend forms while guaranteeing complete traceability across server logs and audit records.

### AD-12: Localhost Development Network Topology and Proxy Configuration
- **Serves:** `NFR-001`, `NFR-002` · **Applies:** `CICD-02`, `SEC-05`
- **Binds:** Local execution and networking configuration.
- **Prevents:** Browser CORS friction during development while maintaining production-like origin isolation.
- **Rule:**
  - Backend runs on `http://localhost:8080`.
  - Frontend runs on `http://localhost:5173` via Vite dev server.
  - Vite dev server configures a reverse proxy: `/api` $\rightarrow$ `http://localhost:8080/api`, enabling the browser to make same-origin requests (`http://localhost:5173/api/v1/...`).
  - Backend `WebMvcConfigurer` restricts allowed CORS origins strictly to `http://localhost:5173` (`SEC-05`).
- **Why:** Eliminates browser pre-flight delays and CORS complications while allowing independent frontend and backend process execution.

### AD-13: UI Component Library Selection — Material UI (MUI v6)
- **Serves:** `NFR-010`, `NFR-011`, `NFR-012` · **Applies:** `STACK-04`, `UI-01`, `UI-02`, `UI-04`
- **Binds:** Frontend presentation and layout architecture.
- **Prevents:** Fragmented ad-hoc styling and accessibility compliance violations.
- **Rule:** Adopt **Material UI (MUI v6)** (`@mui/material`, `@emotion/react`, `@emotion/styled`, `@mui/icons-material`) as the sole component library.
  - Use standard MUI components: `Table`, `TablePagination`, `TextField`, `Select`, `Chip`, `Button`, `Alert`, `Card`, `Tabs`.
  - Theme tokens are defined in `DESIGN.md`; the MUI theme is generated from them.
  - Ensure all form fields link error messages via `aria-describedby` and maintain full keyboard tab navigation (`UI-01`).
- **Why:** MUI provides mature, WCAG 2.1 AA accessible data tables, chip selectors, and form components out of the box, drastically accelerating delivery and preventing hand-rolled UI defects.

### AD-14: Framework Baseline — Spring Boot 3.5.16 & Java 17 LTS (Option A)
- **Serves:** Governance compliance · **Applies:** `STACK-01`, `STACK-02`, `ARCH-01`
- **Binds:** Backend framework and runtime ecosystem.
- **Prevents:** Governance drift, unexpected breaking framework changes, and migration friction during the POC.
- **Rule:** Retain **Spring Boot 3.5.16** for the POC per governance rule `STACK-02` (Option A), compiled and run on **Java 17 LTS (`17.0.10+`)** per `STACK-01` with Maven `<java.version>17</java.version>`. No Java 21-only language features (e.g., virtual threads, record patterns in `switch`, `SequencedCollection`) may be used. Spring Boot 3.5.16 is the stable 3.x baseline with active support running through 2032. All core Spring framework and standard libraries managed by the Spring Boot 3.5.16 BOM (Jackson, JUnit Jupiter, Mockito, AssertJ, Spring Security Crypto, Jakarta Validation) are aligned without overriding BOM-managed versions.
- **Why:** Complies strictly with enterprise governance `STACK-01` and `STACK-02`, eliminates dependency version churn for a zero-infrastructure in-memory POC, and provides stable compatibility with Java 17 LTS (installed workstation runtime `17.0.10`).

### AD-15: Persistent Left Sidebar and App Shell Architecture
- **Serves:** `PRD-001`, `PRD-002`, `PRD-003`, `PRD-037` · **Applies:** `ARCH-10`, `UI-01`, `UI-05`
- **Binds:** Frontend presentation layout and layout routing.
- **Prevents:** Layout re-rendering on page changes, inconsistent desktop navigation, and ad-hoc header definitions.
- **Rule:**
  - All authenticated views (`/entitlements`, `/entitlements/new`, `/entitlements/{accountNumber}-{paymentType}/edit`, `/reports`) are nested inside a single persistent React Router layout route (`src/shared/components/layout/AppShell.tsx`):
    - **Permanent Left Sidebar:** Built using Material UI `Drawer` (variant `permanent`, width 240px, fixed left, background `#EDF9FF`, border-right `1px solid #D4EDFC`). Renders the "CES Entitlements" brand wordmark (navigates to `/entitlements`) and nav items "Entitlements", "Audit & Reports", and "Workflow (V2)" (visible with a "V2" badge, permanently disabled, non-clickable, no toast).
    - **Top Bar:** Built using Material UI `AppBar` (`src/shared/components/layout/TopBar.tsx`, height 64px, background `#FFFFFF`). Contains a global search input (placeholder `"Search..."`, width 320px) and a notification bell icon. Both are non-interactive placeholders (`PRD-037`); clicking or pressing Enter displays a transient non-blocking `"Coming soon"` toast. The right side renders the user avatar, display name, role, and "Sign out" dropdown menu.
  - No backend changes or new API endpoints are required.
- **Why:** Aligns with the approved UX system (`EXPERIENCE.md` section 4) and provides a unified, accessible desktop shell without layout churn across route transitions.

### AD-16: Deterministic Frontend-Only Sign-In Progress States
- **Serves:** `PRD-035` · **Applies:** `UI-01`, `ARCH-10`
- **Binds:** Authentication view transitions and timing.
- **Prevents:** Jarring instantaneous screen jumps during login and uncommunicative network waits.
- **Rule:**
  - Sign-in progress states are managed exclusively on the client side (`src/features/auth/components/LoginForm.tsx`) without adding new backend endpoints:
    - **State 1 ("Authenticating..."):** When the user clicks "Sign in with corporate SSO" or submits valid credentials via "Sign In", the form inputs smoothly fade out and display an animated circular progress spinner (`CircularProgress`, 48px, `#006EA8`) with title *"Authenticating..."* and subtitle *"Verifying your organization account"*. This state is held while the sign-in request is in flight, with a minimum display threshold of ~600 ms.
    - **State 2 (Success Verification):** Upon HTTP 200 response from `/api/v1/auth/sso` or `/api/v1/auth/login`, the spinner transitions into a green circular checkmark badge (`#15803D`) with title *"You are successfully logged in..."* and subtitle *"Redirecting to Entitlements..."*, displayed for ~800 ms.
    - **State 3 (Route Navigation):** The application automatically transitions the route to `/entitlements`.
    - **Failure State:** If administrator credentials fail authentication (`401`), the progress states are bypassed; the form remains visible with an inline error alert: *"Invalid username or password"*.
- **Why:** Delivers enterprise visual polish and unambiguous feedback on authentication progress while preserving clean, stateless backend authentication contracts.

### AD-17: Polyrepo Code Layout (`planning-ces`, `../backend-ces`, `../frontend-ces`)
- **Serves:** `SDLC-03`, `PR-01`, `PR-02`, `DOC-01` · **Applies:** `NAME-01`, `PR-01`, `PR-02`, `DOC-01`, `SDLC-03`, `SEC-02`
- **Binds:** Repository boundaries, local workspace layout, branching, commit prefixes, and `README.md` ownership across planning, backend, and frontend codebases.
- **Prevents:** Ambiguity over where BMAD artifacts versus application source code live, cross-repo path drift, and inconsistent branch/commit traceability.
- **Rule:**
  - **Three-Repository Polyrepo Layout:** Code and planning artifacts are separated into three sibling Git repositories under the shared workspace parent:
    1. `planning-ces/` — Holds BMAD agent definitions and skills (`.agents/`, `_bmad/`, `_bmad-output/`), governance docs (`docs/`), PRDs (`prds/`), UX specs (`ux/`), and architecture spines (`architecture/`). No application source code lives here.
    2. `../backend-ces/` (`ces-entitlements-api`) — Holds the Java 17 + Spring Boot 3 Maven backend (`src/`, `mvnw`, `mvnw.cmd`, `pom.xml`, and `README.md`).
    3. `../frontend-ces/` (`ces-entitlements-ui`) — Holds the React 18 + TypeScript + Vite frontend (`src/`, `e2e/`, `index.html`, `package.json`, `tsconfig.json`, `vite.config.ts`, and `README.md`).
  - **Unchanged Internal Source Trees:** Directory and package structures inside `../backend-ces/` (`com.bank.ces.entitlements.*`, `src/main/resources/seed/`) and `../frontend-ces/` (`src/app/`, `src/features/`, `src/shared/`, `e2e/`) remain unchanged.
  - **Per-Repo Documentation & VCS Hygiene:** Each repository maintains its own root `README.md` (`../backend-ces/README.md` documents local backend execution, seed data location, and test credentials per `SEC-02` and `DOC-01`; `../frontend-ces/README.md` documents local frontend setup and E2E execution), independent feature branches (`feature/US-xxx-...` per `PR-01`), and story-prefixed commit messages (`US-xxx:` per `PR-02`).
  - **Governance Amendment:** Supersedes the monorepo sub-folder location wording in `NAME-01` and `SDLC-03` (`backend/` and `frontend/` inside the planning repo) while preserving module names (`ces-entitlements-api`, `ces-entitlements-ui`), story splitting (`BE`/`FE`), and all traceability rules.
- **Why:** Decouples backend, frontend, and BMAD planning lifecycles into independent Git histories and build roots without altering clean-architecture or feature-sliced code organization.

---

## 4. Consistency Conventions

| Concern | Convention | Governing Rule |
| :--- | :--- | :--- |
| **Java Identifiers** | PascalCase classes (`EntitlementService`), camelCase methods (`checkEntitlement`), UPPER_SNAKE_CASE constants (`MAX_PER_TXN_LIMIT`). | `NAME-03` |
| **TypeScript Identifiers** | PascalCase components/types (`EntitlementTable`, `CheckRequest`), camelCase hooks/functions (`useEntitlements`, `formatCurrency`), UPPER_SNAKE_CASE constants. | `NAME-04` |
| **JSON Serialization** | Strict camelCase for all request/response attributes (e.g., `accountNumber`, `perTxnLimit`, `dailyLimit`). | `API-03` |
| **Dates and Timestamps** | Wire protocol: ISO 8601 UTC strings (`2026-11-30T14:02:00Z`). UI presentation: Local time string (`MMM d, HH:mm`, e.g., `"Nov 30, 14:02"`). | `API-03`, `PRD-032` |
| **Money Representation** | Backend: `BigDecimal(scale = 2)` with `RoundingMode.UNNECESSARY`. Wire: JSON numbers with max 2 decimals (`25000` or `25000.50`). UI: US Dollars with thousands separators, omitting zero cents (`"$25,000"`, `"$2,500.50"`). | `API-04`, `UI-04` |
| **Decision Response** | Wire format: `{ "decision": "ALLOWED" \| "DENIED", "reasonCode": "EXCEEDS_DAILY_LIMIT", "message": "Exceeds daily limit (remaining $10,000)", "correlationId": "<uuid>" }`. | `API-09` |
| **PRD Wording & Labels** | Strict adherence to Glossary terms: `Entitlement`, `Client`, `Channel`, `Product Eligibility`, `Per Txn Limit`, `Daily Limit`, `Deployment`, `Used Today`, `Check Entitlement`, `Audit Event`. | `NAME-06`, `UI-04` |
| **Logging Format** | SLF4J + Logback console output: `[timestamp] [level] [correlationId] [logger] - message`. Never log plain passwords, tokens, or sensitive auth bodies. | `LOG-01`, `SEC-06` |
| **Artifact Traceability** | Strict traceability chain maintained across tickets, code, and tests: `PRD-xxx -> EPIC-xx -> US-xxx -> AC-xxx -> TEST-xxx`. Commits prefixed with Story ID. | `TEST-08`, `PR-02` |

---

## 5. Stack (Adopted & Pinned)

All dependencies are verified on the web for mutual compatibility, support lifecycle, and pinned to exact stable release versions (`STACK-07`):

### 5.1 Backend Stack (Java 17 + Spring Boot 3)
| Dependency / Tool | Exact Version | Support Status & Role / Justification | Source Checked |
| :--- | :--- | :--- | :--- |
| **Java SDK (LTS)** | `17.0.10+` (Java 17 LTS) | Active LTS (installed: `17.0.10`); Maven `<java.version>17</java.version>`; no Java 21-only language features (`STACK-01`). | Local SDK / Governance `STACK-01` |
| **Spring Boot Parent** | `3.5.16` | Final stable release of the 3.x line on Maven Central (June 2026; commercial support runs to 2032); supports Java 17+ (`STACK-02`). | Maven Central / Spring.io |
| **Spring Boot Actuator**| `managed by Spring Boot BOM` | System health checks at `/actuator/health`. | Spring Boot 3.5.16 BOM |
| **Spring Web MVC** | `managed by Spring Boot BOM` | Core REST API servlet handling (`ARCH-07`). | Spring Boot 3.5.16 BOM |
| **Jakarta Validation** | `managed by Spring Boot BOM` | Declarative request payload validation (`jakarta.validation`). | Spring Boot 3.5.16 BOM |
| **Spring Security Crypto**| `managed by Spring Boot BOM` | BCrypt password hashing for admin fallback (`SEC-02`). | Spring Boot 3.5.16 BOM |
| **Jackson Databind** | `managed by Spring Boot BOM` | High-performance JSON seed loading and serialization. | Spring Boot 3.5.16 BOM |
| **springdoc-openapi** | `2.8.5` | OpenAPI 3.0 / Swagger UI documentation generation; supports Spring Boot 3.x and Java 17 (`STACK-05`). | Maven Central |
| **Spotless Plugin** | `2.44.3` | Code formatting build enforcement; supports Java 17 (`CODE-01`). | Maven Central |
| **google-java-format** | `1.21.0` | Google Java Style formatting engine; `1.21.0` is the latest release supporting Java 17 runtime (`1.22.0+` requires Java 21) (`CODE-01`). | Maven Central / GitHub Releases |
| **Checkstyle Plugin** | `3.6.0` | Static code analysis enforcement with Checkstyle `10.21.2` (supports Java 11+) (`CODE-01`). | Maven Central |
| **ArchUnit** | `1.4.0` | Automated architectural layering enforcement; supports Java 17 bytecode (`ARCH-09`). | Maven Central |
| **JUnit 5 (Jupiter)** | `managed by Spring Boot BOM` | Modern test execution platform (`TEST-01`). | Spring Boot 3.5.16 BOM |
| **AssertJ** | `managed by Spring Boot BOM` | Fluent test assertions (`TEST-01`). | Spring Boot 3.5.16 BOM |
| **Mockito** | `managed by Spring Boot BOM` | Test mocking framework (`TEST-01`). | Spring Boot 3.5.16 BOM |
| **JaCoCo** | `0.8.12` | Code coverage reporting ($\ge 80\%$ line, $100\%$ decision branch); supports Java 17 (`TEST-07`). | Maven Central |

### 5.2 Frontend Stack (React 18 + TypeScript + Vite)
| Dependency / Tool | Exact Version | Support Status & Role / Justification | Source Checked |
| :--- | :--- | :--- | :--- |
| **Node.js** | `22.14.0+` (Node 22 LTS) | Active LTS (installed: `22.14`; Maintenance LTS through April 2027); verified compatible with all pinned frontend tools (`STACK-03`). | Node.js Release Matrix |
| **React & React DOM** | `18.3.1` | Stable React 18 LTS baseline; flawless peer compatibility (`STACK-03`). | npm registry |
| **TypeScript** | `5.7.3` | Strict static typing (`"strict": true`) (`CODE-02`). | npm registry |
| **Vite** | `6.0.7` | High-performance build tool and local proxy server (`STACK-03`). | npm registry |
| **React Router DOM** | `6.28.2` | Client-side declarative routing and guards (`STACK-04`). | npm registry |
| **TanStack React Query**| `5.64.1` | Server state management and caching (`ARCH-12`, `STACK-04`). | npm registry |
| **React Hook Form** | `7.54.2` | Accessible form state management (`STACK-04`). | npm registry |
| **Zod** | `3.24.1` | Declarative schema validation (`STACK-04`). | npm registry |
| **Material UI (MUI)** | `6.4.2` | Adopted enterprise component library (`@mui/material`, `@emotion/react` `11.14.0`, `@emotion/styled` `11.14.0`) (`AD-13`). | npm registry |
| **MUI Icons** | `6.4.2` | Standard enterprise icons (`@mui/icons-material`). | npm registry |
| **Recharts** | `2.15.1` | Stacked daily trend bar chart component (`STACK-04`). | npm registry |
| **Vitest** | `3.0.8` | Modern frontend test runner natively supporting Vite 6 (`TEST-05`). | npm registry |
| **Vitest Coverage v8** | `3.0.8` | Code coverage reporting provider supporting Vitest 3 (`TEST-07`). | npm registry |
| **Testing Library** | `16.2.0` | React component test utilities (`@testing-library/react`). | npm registry |
| **User Event** | `14.6.0` | Realistic browser interaction simulation (`@testing-library/user-event`) (`TEST-05`). | npm registry |
| **MSW** | `2.7.3` | Mock Service Worker for network isolation tests (`TEST-05`). | npm registry |
| **Playwright** | `1.50.1` | Local end-to-end browser test automation (`TEST-06`). | npm registry |
| **ESLint** | `9.19.0` | Static analysis linter (`CODE-02`). | npm registry |
| **typescript-eslint** | `8.21.0` | TypeScript parsing rules for ESLint (`CODE-02`). | npm registry |
| **eslint-plugin-react-hooks** | `5.1.0` | Rules of Hooks enforcement (`CODE-02`). | npm registry |
| **eslint-plugin-jsx-a11y** | `6.10.2` | Accessibility linting for JSX (`CODE-02`, `UI-01`). | npm registry |
| **Prettier** | `3.4.2` | Opinionated code formatting (`CODE-02`). | npm registry |

---

## 6. Structural Seed and Operations

### 6.1 Repository Directory Structure (`SDLC-03`, `NAME-01`, `AD-17`)
Three sibling Git repositories under the shared workspace parent, each with its own `README.md`, feature branches (`feature/US-xxx-...`), and story-prefixed commits (`US-xxx:`):

```text
planning-ces/                   # BMAD & planning artifacts repo
├── .agents/                    # BMAD agent definitions and skills
├── _bmad/                      # BMAD configuration and helper scripts
├── _bmad-output/               # Initiative planning and ticket artifacts
├── architecture/               # Architecture spine and design artifacts
│   └── arch-spine-ces-entitlements/
│       └── arch-spine-ces-entitlements.md
├── docs/                       # Engineering governance and guides
│   └── governance.md
├── prds/                       # Product requirements documents
│   └── prd-CES-Entitlements-2026-11-30/
│       ├── .memlog.md
│       ├── prd.md
│       └── addendum.md
├── ux/                         # UX system, design tokens, and mockups
└── README.md                   # Planning workspace overview

../backend-ces/                 # ces-entitlements-api (Maven, sibling repo)
├── src/
│   ├── main/
│   │   ├── java/com/bank/ces/entitlements/
│   │   │   ├── domain/             # Pure entities, value objects, rules
│   │   │   │   ├── model/
│   │   │   │   ├── repository/
│   │   │   │   └── service/
│   │   │   ├── application/        # Use-cases, DTOs, orchestrators
│   │   │   │   ├── dto/
│   │   │   │   └── service/
│   │   │   ├── infrastructure/     # Seed loaders, clock, correlation
│   │   │   │   ├── config/
│   │   │   │   ├── filter/
│   │   │   │   └── seed/
│   │   │   ├── persistence/        # In-memory concurrent stores
│   │   │   │   └── memory/
│   │   │   └── api/                # Controllers, advice, OpenAPI
│   │   │       ├── controller/
│   │   │       └── dto/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── seed/               # Static JSON seed data assets
│   │           ├── users.json
│   │           ├── clients.json
│   │           ├── deployments.json
│   │           ├── entitlements.json
│   │           ├── usage.json
│   │           └── audit-seed.json
│   └── test/                       # Unit, integration, ArchUnit tests
├── README.md                   # Backend runbook, seed paths, test credentials
├── mvnw
├── mvnw.cmd
└── pom.xml

../frontend-ces/                # ces-entitlements-ui (Vite + React, sibling repo)
├── src/
│   ├── app/                # Router, providers, theme
│   ├── features/           # Feature-sliced modules
│   │   ├── auth/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   ├── entitlements/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── types/
│   │   ├── entitlement-check/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   └── hooks/
│   │   └── reports/
│   │       ├── api/
│   │       ├── components/
│   │       └── hooks/
│   └── shared/             # Shared layout, components, formatters
│       ├── api/
│       ├── components/
│       └── utils/
├── e2e/                    # Playwright end-to-end test specs
├── README.md               # Frontend runbook and E2E execution
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### 6.2 Core Domain Entity Relationships
```mermaid
erDiagram
    User ||--o{ UserClient : "holds"
    Client ||--o{ UserClient : "assigned"
    Client ||--|{ Channel : "owns"
    Client ||--o{ Entitlement : "governs"
    Entitlement }o--o| Deployment : "routed_to"
    Entitlement ||--|| Usage : "tracks_daily"
    AuditEvent }o--o| Client : "references"
    AuditEvent }o--o| Entitlement : "audits"

    User {
        string username PK
        string displayName
        string role
        string authMethod
        string passwordHash
    }

    Client {
        string clientId PK
        string clientName
    }

    Channel {
        string channelId PK
        string channelName
        string clientId FK
    }

    Deployment {
        string deploymentId PK
        string name
    }

    Entitlement {
        string id PK "e.g. 1234-RTP"
        string accountNumber
        string paymentType
        string clientId FK
        string channelId FK
        string deploymentId FK
        string productEligibility
        decimal perTxnLimit
        decimal dailyLimit
    }

    Usage {
        string accountNumber PK
        decimal usedToday
    }

    AuditEvent {
        string id PK
        string correlationId
        datetime timestamp
        string actor
        string eventType
        string method
        string result
        string clientId FK
        string accountNumber
        json details
    }
```

### 6.3 Local Operations and Execution Runbook (`DOC-01`, `CICD-02`, `AD-17`)
Assuming a current working directory inside `planning-ces`, the application executes locally using two independent terminal commands:

#### Terminal 1: Backend API Service
```bash
cd ../backend-ces
./mvnw clean spring-boot:run
```
- Listens on `http://localhost:8080`.
- Swagger UI accessible at `http://localhost:8080/swagger-ui.html`.
- Actuator health check accessible at `http://localhost:8080/actuator/health`.

#### Terminal 2: Frontend Client Service
```bash
cd ../frontend-ces
npm install
npm run dev
```
- Listens on `http://localhost:5173`.
- Automatically proxies `/api` calls to `http://localhost:8080`.

#### Test Credentials (`SEC-02`, `DOC-01`)
- **Bank User (Primary Path):** Click **"Sign in with corporate SSO"** (immediate mock login).
- **Admin (Break-Glass Fallback):**
  - Username: `admin@bank.com`
  - Password: Test user passwords and credentials are documented exclusively in `../backend-ces/README.md` (`SEC-02`, `DOC-01`).

### 6.4 Verification Gates and Testing Rails (`TEST-01`..`TEST-08`)
- **Backend Build & Verification (`CICD-01`):**
  `./mvnw clean verify`
  - Executes Spotless format check (`CODE-01`).
  - Executes Checkstyle code standards (`CODE-01`).
  - Runs JUnit 5 unit and integration tests.
  - Verifies Clean Architecture layering via ArchUnit (`ARCH-09`).
  - Checks JaCoCo test coverage threshold ($\ge 80\%$ line, $100\%$ decision branch) (`TEST-07`).
- **Frontend Build & Verification (`CICD-01`):**
  `npm run lint && npm run typecheck && npm test`
  - ESLint (`typescript-eslint`, `react-hooks`, `jsx-a11y`) and Prettier validation (`CODE-02`).
  - TypeScript zero-error typecheck (`tsc --noEmit`).
  - Vitest component and hook suite execution with `@vitest/coverage-v8` ($\ge 80\%$ coverage) (`TEST-07`).
- **End-to-End Verification (`TEST-06`):**
  `npx playwright test`
  - Validates full user journeys (`UJ-1` SSO & Directory, `UJ-2` Create Entitlement, `UJ-3` Allowed & Denied Checks, `UJ-4` Reports Dashboard).

---

## 7. API Endpoints

All core application endpoints are prefixed with `/api/v1` and map to wireframe operations (`API-01`, `API-02`, `DOC-02`):

| Method | Path | Operation ID | Serves PRD IDs | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/sso` | `signInSso` | `PRD-006` | Simulates corporate SSO login; establishes session for Bank User. |
| `POST` | `/api/v1/auth/login` | `signInAdmin` | `PRD-007` | Validates admin username & password against BCrypt hashes. |
| `POST` | `/api/v1/auth/logout` | `signOut` | `PRD-003` | Invalidates active bearer session and logs audit event. |
| `GET` | `/api/v1/auth/me` | `getCurrentUser` | `PRD-001`, `PRD-010` | Returns current user profile, display name, and held client list. |
| `GET` | `/api/v1/auth/config` | `getLoginConfig` | `PRD-008` | Returns public login configuration (e.g. `adminFallbackEnabled`). |
| `GET` | `/api/v1/entitlements` | `getEnt` | `PRD-010`, `PRD-011`, `PRD-012`, `PRD-013`, `PRD-036` | Lists and searches entitlements scoped to held clients with server-side sorting (`sort=<field>,asc|desc`, allowed: `client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`, `deploymentId`; default `client,asc`, then `accountNumber,asc`; unknown field returns 400 `VALIDATION_ERROR`) and paging. |
| `GET` | `/api/v1/entitlements/{id}` | `getEntById` | `PRD-014`, `PRD-019` | Retrieves single entitlement by slug (e.g. `1234-RTP`) for pre-filling edit form. |
| `POST` | `/api/v1/entitlements` | `createEnt` | `PRD-016`, `PRD-017`, `PRD-018`, `PRD-020`, `PRD-022` | Creates a new entitlement with validation and audit logging. |
| `PUT` | `/api/v1/entitlements/{id}` | `updateEnt` | `PRD-018`, `PRD-019`, `PRD-020`, `PRD-022` | Updates limits/channels for an entitlement by slug with audit logging. |
| `POST` | `/api/v1/entitlements/check` | `checkEnt` | `PRD-023`, `PRD-024`, `PRD-025`, `PRD-026`, `PRD-027` | Runs simulation check against pure decision engine; returns decision. |
| `GET` | `/api/v1/ref/clients` | `getClients` | `PRD-011`, `PRD-017` | Returns available client list and nested originating channels. |
| `GET` | `/api/v1/ref/deployments`| `getDeployments` | `PRD-017`, `PRD-018` | Returns valid infrastructure deployment codes (e.g. `D1234`). |
| `GET` | `/api/v1/reports` | `getReports` | `PRD-029`, `PRD-030`, `PRD-031`, `PRD-032` | Returns composite reporting payload (summary, trend series, audit table). |
| `GET` | `/actuator/health` | `getHealth` | `NFR-001` | Spring Boot actuator health status endpoint (unprefixed, unauthenticated). |

---

## 8. Capability Map

This matrix maps each PRD functional area to its backend packages, frontend feature folders, and governing decisions to drive story decomposition into decoupled frontend (`FE`) and backend (`BE`) tickets (`SDLC-03`):

| PRD Feature Area | Primary Scope | Backend Package(s) | Frontend Feature Folder | Governing ADs & Rules |
| :--- | :---: | :--- | :--- | :--- |
| **4.1 Shell & Navigation** (`PRD-001`..`PRD-004`, `PRD-037`) | **FE** | `api.controller.AuthController` | `src/shared/components/layout/`, `src/app/` | `PRD-001`..`004`, `PRD-037`, `AD-15`, `ARCH-10`, `UI-01`..`05` |
| **4.2 Authentication & Session** (`PRD-005`..`PRD-009`, `PRD-035`) | **Both** | `api.controller.AuthController`, `application.service.AuthService`, `infrastructure.config.SecurityConfig` | `src/features/auth/` | `AD-9`, `AD-16`, `AUTH-01`..`03`, `SEC-02`..`04` |
| **4.3 Entitlement Directory** (`PRD-010`..`PRD-015`, `PRD-036`) | **Both** | `api.controller.EntitlementController`, `application.service.GetEntitlementsUseCase` | `src/features/entitlements/components/EntitlementTable` | `AD-4`, `AD-10`, `AD-13`, `PRD-036`, `ARCH-04`, `UI-01` |
| **4.4 Create & Edit Entitlement** (`PRD-016`..`PRD-022`) | **Both** | `api.controller.EntitlementController`, `application.service.CreateEntitlementUseCase`, `UpdateEntitlementUseCase` | `src/features/entitlements/components/EntitlementForm` | `AD-3`, `AD-4`, `AD-6`, `CODE-05`, `TEST-04` |
| **4.5 Decision Engine & Simulator** (`PRD-023`..`PRD-028`) | **Both** | `domain.service.EntitlementDecisionEngine`, `api.controller.CheckController`, `application.service.CheckEntitlementUseCase` | `src/features/entitlement-check/components/CheckEntitlementModal` | `AD-1`, `AD-2`, `AD-4`, `AD-6`, `ARCH-14`, `ARCH-15`, `TEST-03` |
| **4.6 Audit Trail & Reports** (`PRD-029`..`PRD-034`) | **Both** | `api.controller.ReportController`, `application.service.GetReportsUseCase`, `persistence.memory.AuditRepository` | `src/features/reports/` | `AD-6`, `AD-7`, `AD-8`, `AD-10`, `UI-01`..`05` |

---

## 9. Explicitly Deferred Decisions

The following architectural concerns are deferred beyond this POC, citing their governance drivers and revisit triggers verbatim from governance standards:

| Deferred Capability | Reason for Deferral | Target Production Strategy | Revisit Trigger |
| :--- | :--- | :--- | :--- |
| **Enterprise Identity Provider (SAML 2.0 / OIDC)** | POC runs on standalone laptop without corporate IdP integration (`AUTH-01`). | Bank identity provider via SAML 2.0 / OIDC with roles mapped from IdP groups; API protected by JWT validated at AWS API Gateway (`AUTH-04`, `ARCH-17`). | Transition from local demo to bank enterprise infrastructure. |
| **Persistent Relational Database** | POC uses in-memory JSON data to enable instant zero-config startup (`STACK-06`). | Relational database — product TBD; repository interfaces implemented without touching Domain/Application code (`ARCH-06`, `STACK-06`). | Onboarding multi-session users requiring data persistence across restarts. |
| **Containerization & Cloud Infrastructure** | Localhost demo execution requires direct host runtime (`CICD-01`). | Linux, non-root, multi-stage Docker image on AWS (EKS) behind AWS API Gateway (`CICD-04`). | Promotion to shared Dev / QA cloud environments. |
| **Automated CI/CD Pipeline** | Local manual commands satisfy RAD tier for POC (`CICD-01`). | GitHub Actions pipeline with lint, type check, tests, coverage, security scans, and promotion stages (`CICD-03`). | Establishing team repository collaboration and shared branches. |
| **External Observability & APM** | POC uses local SLF4J console logs; NewRelic link is an informational placeholder (`LOG-04`). | JSON structured logs and telemetry to NewRelic (APM + Browser) (`LOG-05`). | Deployment to staging / production environments. |
| **Enterprise Secrets Vault** | POC test passwords are mock BCrypt hashes stored in JSON (`SEC-02`). | AWS Secrets Manager or equivalent; runtime secret injection (`SEC-09`). | Introduction of live external credentials or database connection strings. |
| **Automated Security Scanning** | Out of scope for rapid local prototyping (`SEC-01`). | Vulnerability scanning via Snyk / Wiz / OWASP Dependency-Check before merge (`SEC-10`, `TEST-09`). | Security review prior to production readiness assessment. |
| **Export File Generation (CSV/PDF)** | Non-blocking compliance placeholder in POC (`PRD-033`). | CSV and PDF export — library TBD (`PRD-033`). | Formal compliance audit review workflow requirement. |
| **Maker-Checker Governance (Workflow V2)** | Tab is disabled; single operator sufficient for POC (`PRD-002`). | Dual-control (maker-checker) approval workflow (`PRD-002`, `PRD-021`). | Operational handover to high-risk production payment desks. |
| **Runtime Upgrade (Java 21 LTS & Node 26 LTS)** | POC workstation runs Java 17.0.10 and Node 22.14 LTS (`STACK-01`, `STACK-03`). | Upgrade backend to Java 21 LTS (enabling virtual threads, record patterns in `switch`, `SequencedCollection`, and `google-java-format` 1.25+) and frontend runtime to Node 26 LTS (`STACK-01`, `STACK-03`). | Transition from local POC workstation to shared CI/CD or production build environments. |

---

## 10. Open Questions

### Current Status: All Core Decisions Settled
There are zero open questions. All design criteria, constraints, and interface specifications are fully resolved:
- **Session Continuity Confirmed:** Resolved in `AD-9` (`sessionStorage` bearer token; survives reloads, terminates on backend restart).
- **Composite Key Routing Confirmed:** Resolved in `AD-4` (Composite key slug `{accountNumber}-{paymentType}` for edit routes; modal popup for check simulation).
- **Component Library Confirmed:** Resolved in `AD-13` (MUI v6 adopted, tokens derived from `DESIGN.md`).
- **Seed Volumetrics Confirmed:** Resolved in `AD-7` (Deterministic synthesizer generating ~1,248 checks relative to `now`, 30-day historical horizon).
