---
title: 'US-003 [BE]: List, search, filter, and sort entitlements with client scope and paging'
type: feature
ticket: '1'
created: '2026-12-02'
status: built
baseline_revision: '1c24edd77192ae77ca9daa8909d7e303e2f6d4f1'
route: full
route_source: pinned
risk: low
review: thorough
review_source: pinned
lenses_ran:
  - blind-hunter
  - edge-case-hunter
  - verification-gap
  - intent-alignment
review_loop_iteration: 0
context:
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - docs/governance.md
  - _bmad-output/initiative-ces-entitlements/tickets/epic-02-entitlement-directory-and-search/tickets/story-us-003-be-list-search-filter-sort.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The backend skeleton from US-001 loads seed data into in-memory repositories, but exposes no endpoints to list, search, filter, sort, or retrieve entitlements, nor reference endpoints for clients and deployments.

**Approach:** Implement `GetEntitlementsUseCase`, `GetEntitlementByIdUseCase`, `GetReferenceDataUseCase`, `EntitlementController`, and `ReferenceController` in `../backend-ces` on branch `feature/US-003-entitlement-list` reusing US-001's Clean Architecture layers, `BearerTokenAuthFilter` session context, `GlobalExceptionHandler` (`ProblemDetail`), and ArchUnit/Spotless/Checkstyle/JaCoCo rails.

## Boundaries & Constraints

**Always:**
- Work only in `../backend-ces` on branch `feature/US-003-entitlement-list` created from `main` (`1c24edd`); every commit starts with `US-003:`.
- Reuse US-001 packages, `Session` request attribute (`BearerTokenAuthFilter.AUTH_SESSION_ATTR`), `GlobalExceptionHandler` (`ProblemDetail` + `correlationId`), and `JsonSeedLoader`; do not rework US-001 code beyond adding `ValidationException` mapping in `GlobalExceptionHandler` and bean wiring in `ApplicationConfig`.
- Java 17 LTS only (no Java 21-only features); `BigDecimal` scale 2 (`RoundingMode.UNNECESSARY`) for monetary amounts (`AD-3`, `API-04`); composite slug `{accountNumber}-{paymentType}` only (`AD-4`).
- Multi-tenant client scope (`AD-10`): directory results filtered to `session.heldClients()`; single-record lookup outside held clients returns HTTP 404 `NOT_FOUND`.
- Sort whitelist (`PRD-036`): `client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`, `deploymentId`; sorting applied before paging; default `client,asc` then `accountNumber,asc`; default page size `10`.
- Zero audit events created for searches, list queries, single lookups, or reference queries (`NFR-006`, `ARCH-16`).
- Every `AC-023`..`AC-031` covered by tests whose name or `@DisplayName` contains the AC id and `US-003` (`TEST-08`); `./mvnw clean verify` passes (Spotless, Checkstyle, ArchUnit, JaCoCo >= 80%).

**Never:**
- No `backend/` folder inside `planning-ces`.
- Do not implement create/update entitlements (`EPIC-03`), `checkEnt`/decision engine (`EPIC-04`), or reports (`EPIC-05`).
- No surrogate IDs (`ENT-001`) in responses or URLs.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| AC-023 Seed catalog | User holds `["Qualia", "SoftPro"]`, `GET /api/v1/entitlements` | Returns 3 seeded items (`1234-RTP`, `4567-RTP`, `8901-RTP`) with exact limits (scale 2) & null/non-null `deploymentId` | N/A |
| AC-024 Client scope | User holds only `["Qualia"]`, `GET /api/v1/entitlements` | Returns `1234-RTP` and `4567-RTP`; `8901-RTP` (`SoftPro`) omitted | N/A |
| AC-025 Free-text search | `search=1234` or `search=Qualia` (case-insensitive) | Matches `accountNumber` or `client`; `AuditRepository` count unchanged | N/A |
| AC-026 Conjunctive filter | `client=Qualia&channel=Qualia Shield&paymentType=RTP` | Evaluates all provided filters with `AND` logic | Unknown `paymentType` returns empty page |
| AC-027 Server-side sort | `sort=perTxnLimit,asc` (or `desc`, or omitted) | Sorts entire filtered dataset before paging; omitted uses `client,asc` then `accountNumber,asc` | Null `deploymentId` handled safely |
| AC-028 Invalid sort | `sort=unknownField,asc` or invalid direction | Rejects before paging | 400 `ProblemDetail` (`code`: `"VALIDATION_ERROR"`, `detail`: `"Invalid sort field"`) |
| AC-029 Paging | `page=0&size=10` (or custom `page`/`size`) | Returns `content` (<= `size`), `totalElements`, `totalPages`, `number`, `size` in <500ms | Negative `page` or `size < 1` -> 400 `VALIDATION_ERROR` |
| AC-030 Slug lookup | `GET /api/v1/entitlements/1234-RTP` | 200 OK with entitlement attributes | Missing slug or unheld client -> 404 `ProblemDetail` (`NOT_FOUND`) |
| AC-031 Reference data | `GET /api/v1/ref/clients` & `GET /api/v1/ref/deployments` | 200 OK with clients + nested channels, and deployments (`D1234`, `D5678`) | Unauthenticated -> 401 `UNAUTHORIZED` |

</frozen-after-approval>

## Code Map

- `../backend-ces/src/main/java/com/bank/ces/entitlements/domain/exception/ValidationException.java` -- New domain exception (`VALIDATION_ERROR`) for invalid sort/paging parameters
- `../backend-ces/src/main/java/com/bank/ces/entitlements/api/advice/GlobalExceptionHandler.java` -- Add `@ExceptionHandler(ValidationException.class)` -> 400 `ProblemDetail`
- `../backend-ces/src/main/java/com/bank/ces/entitlements/application/dto/` -- `EntitlementResponse`, `PagedEntitlementResponse`, `EntitlementSearchQuery`, `ClientResponse`, `DeploymentResponse` (all Java records)
- `../backend-ces/src/main/java/com/bank/ces/entitlements/application/service/` -- `GetEntitlementsUseCase`, `GetEntitlementByIdUseCase`, `GetReferenceDataUseCase` (pure application services, zero Spring imports)
- `../backend-ces/src/main/java/com/bank/ces/entitlements/infrastructure/config/ApplicationConfig.java` -- Wire the 3 new use-case beans
- `../backend-ces/src/main/java/com/bank/ces/entitlements/api/controller/` -- `EntitlementController` (`/api/v1/entitlements`, `/{id}`) and `ReferenceController` (`/api/v1/ref/clients`, `/deployments`)
- `../backend-ces/src/test/java/com/bank/ces/entitlements/` -- Unit tests (`GetEntitlementsUseCaseTest`, `GetEntitlementByIdUseCaseTest`, `GetReferenceDataUseCaseTest`) and MockMvc IT (`EntitlementControllerIT`, `ReferenceControllerIT`)

## Tasks & Acceptance

**Execution:**
- [x] `../backend-ces/` (git) -- Create branch `feature/US-003-entitlement-list` from clean `main` (`1c24edd`) -- Isolates US-003 work per `PR-01` / `AD-17`.
- [x] `../backend-ces/src/main/java/.../domain/exception/` & `api/advice/GlobalExceptionHandler.java` -- Add `ValidationException` (`VALIDATION_ERROR`) and map it to HTTP 400 `ProblemDetail` -- Satisfies `AC-028` and `API-05`.
- [x] `../backend-ces/src/main/java/.../application/dto/` & `application/service/` -- Implement `EntitlementSearchQuery`, `EntitlementResponse` (scale-2 `BigDecimal`), `PagedEntitlementResponse`, `ClientResponse`, `DeploymentResponse`, `GetEntitlementsUseCase`, `GetEntitlementByIdUseCase`, and `GetReferenceDataUseCase` -- Satisfies `ARCH-04`, `AD-3`, `AD-4`, `AD-10`, `PRD-036`.
- [x] `../backend-ces/src/main/java/.../infrastructure/config/ApplicationConfig.java` & `api/controller/` -- Wire use-case beans and implement `EntitlementController` (`getEnt`, `getEntById`) and `ReferenceController` (`getClients`, `getDeployments`) with OpenAPI annotations -- Satisfies `API-01`, `API-02`, `DOC-02`.
- [x] `../backend-ces/src/test/java/.../` -- Add unit and MockMvc integration tests covering `AC-023`..`AC-031` (`TEST-08`) and verify ArchUnit, Spotless, Checkstyle, and JaCoCo >= 80% -- Proves all ACs and quality gates.

**Acceptance Criteria:**
- Given `../backend-ces` on branch `feature/US-003-entitlement-list`, when `./mvnw clean verify` runs, then Spotless, Checkstyle, ArchUnit, and all unit/integration tests (`AC-023`..`AC-031`) pass with JaCoCo >= 80% line coverage.
- Given an authenticated Bearer session, `GET /api/v1/entitlements`, `GET /api/v1/entitlements/{id}`, `GET /api/v1/ref/clients`, and `GET /api/v1/ref/deployments` enforce client scope, sort whitelist, paging, and 404/400 `ProblemDetail` contracts without creating audit events.

## Implementation Notes

## Plan Change Log

## Review Triage Log

- **Pass 1 (`thorough`: `blind-hunter`, `edge-case-hunter`, `verification-gap`, `intent-alignment`):** 0 high, 4 medium, 2 low, 4 false, 0 maybe-false.
  - `medium` | `patch` | `GetEntitlementsUseCase.java`: Integer overflow in `int fromIndex = query.page() * query.size()` on large `page` values. Patched to `long` arithmetic before bounds check + unit test.
  - `medium` | `patch` | `GetEntitlementsUseCase.java`: `primary.reversed()` flips `nullsLast` to `nullsFirst` on `deploymentId,desc`. Patched so `nullsLast` is preserved in both directions + unit test.
  - `medium` | `patch` | `GetEntitlementsUseCaseTest.java` & `EntitlementControllerIT.java`: `client` and `channel` filters were only tested together. Patched to test `client` alone, `channel` alone, and mismatched `client` + `channel` -> 0 items.
  - `medium` | `patch` | `EntitlementControllerIT.java`: Missing `401 UNAUTHORIZED` tests for `/api/v1/entitlements` and `/{id}`, plus `size=101` HTTP test. Patched.
  - `low` | `patch` | `EntitlementController.java`, `GetEntitlementsUseCase.java`, `GetEntitlementByIdUseCase.java`: Add null check on `authSession` attribute (`UnauthorizedException`) and null-element/null-field guards in filters/comparators. Patched.
  - `false` | `reject` | `EntitlementResponse` `RoundingMode.UNNECESSARY` (`AD-3`), `"Invalid sort field"` message (`AC-028`), global `/api/v1/ref/clients` (`AC-031`), `< 500ms` assertion (`AC-029`).
  - `low` | `reject` | Missing `@Parameter`/`@ApiResponse` OpenAPI annotations (matches US-001 `AuthController` style).

## Design Notes

- **Page Size Cap (`AC-029`):** `size` must be between `1` and `100` (inclusive) and `page >= 0`; `size < 1`, `size > 100`, or `page < 0` throws `ValidationException` -> HTTP 400 `VALIDATION_ERROR`, explicitly covered in `AC-029` tests.
- **Free-Text Search Semantics (`AC-025`):** `search` is a case-insensitive substring ("contains") match on `accountNumber` or `client` (e.g. `search=123` matches `1234`, `search=qualia` matches `Qualia`).
- **Sort Whitelist & Comparator Design (`PRD-036`, `AC-027`, `AC-028`):** Parse `sort` as `field[,direction]` (default direction `asc`; reject unknown fields or directions other than `asc`/`desc` with `ValidationException("Invalid sort field")`). Compare strings case-insensitively with `Comparator.nullsLast(String.CASE_INSENSITIVE_ORDER)` for nullable `deploymentId`, `BigDecimal::compareTo` for `perTxnLimit` / `dailyLimit`, and `String.join(",", productEligibility)` for `productEligibility`. Tie-break with `client,asc` then `accountNumber,asc` for deterministic ordering; when `sort` is omitted/blank, use `client,asc` then `accountNumber,asc`.
- **Client Scope Extraction (`AD-10`):** `EntitlementController` reads `Session` from `request.getAttribute(BearerTokenAuthFilter.AUTH_SESSION_ATTR)` (guaranteed non-null by `BearerTokenAuthFilter`) and passes `session.heldClients()` to the use cases so `application` remains framework-free (`ARCH-04`).

## Verification

**Commands:**
- `./mvnw clean verify` (in `D:\BankUnited-CES\backend-ces`) -- expected: exit 0 (Spotless, Checkstyle, ArchUnit, unit + integration tests pass, JaCoCo >= 80% line coverage).
