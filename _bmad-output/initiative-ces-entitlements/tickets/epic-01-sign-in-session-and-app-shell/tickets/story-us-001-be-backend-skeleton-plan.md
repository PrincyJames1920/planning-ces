---
title: 'US-001 [BE]: Backend skeleton, seed loading, mock SSO/admin sign-in, session, audit of sign-in/out'
type: feature
ticket: '1'
created: '2026-12-01'
status: built
baseline_revision: '61b8ec3b70161f49d1688d3eac1960cfc9fcbcbc'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran:
  - quick
review_loop_iteration: 0
context:
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - docs/governance.md
  - _bmad-output/initiative-ces-entitlements/tickets/epic-01-sign-in-session-and-app-shell/tickets/story-us-001-be-backend-skeleton.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The backend repository (`../backend-ces`, `ces-entitlements-api`) is an empty placeholder with only `README.md`, lacking the Clean Architecture skeleton, seed data bootstrap, authentication/session endpoints, audit recording, correlation tracking, and build/quality gates required by EPIC-01.

**Approach:** Bootstrap the Java 17 / Spring Boot 3.5.16 Maven service in `../backend-ces` on branch `feature/US-001-backend-skeleton` with concentric Clean Architecture packages (`domain`, `application`, `infrastructure`, `persistence`, `api`), startup JSON seed loading and validation, BCrypt-backed admin + mock SSO auth endpoints, opaque UUID Bearer session management, RFC 9457 `ProblemDetail` + `X-Correlation-Id` filtering, authentication audit events, ArchUnit/Spotless/Checkstyle/JaCoCo gates, and tests proving `AC-001` through `AC-010`.

## Boundaries & Constraints

**Always:**
- All application code, Maven Wrapper (`mvnw`, `mvnw.cmd`), `pom.xml`, and `README.md` live in `../backend-ces` on branch `feature/US-001-backend-skeleton`; commits start with `US-001:`.
- Java 17 LTS (`<java.version>17</java.version>`), Spring Boot `3.5.16`, `springdoc-openapi` `2.8.5`, `spotless-maven-plugin` `2.44.3` with `google-java-format` `1.21.0`, `maven-checkstyle-plugin` `3.6.0` (`checkstyle` `10.21.2`), `archunit` `1.4.0`, `jacoco` `0.8.12`. No Java 21-only features.
- Clean Architecture dependency rule: `domain` has zero Spring/Jackson dependencies; `application` depends only on `domain`; `infrastructure` and `persistence` implement `domain` interfaces; `api` depends on `application` (and `domain` types where exposed by contracts).
- Constructor injection only; `java.time.Clock` injected for timestamps; immutable Java records for DTOs/value objects; SLF4J MDC `correlationId` logging without passwords or tokens.
- Every `AC-001`..`AC-010` proven by tests whose name or `@DisplayName` contains `AC-xxx` and `US-001`; JaCoCo line coverage >= 80%.
- Seeded admin test password documented only in `../backend-ces/README.md` (never hardcoded in spine or Java source).

**Never:**
- No relational database, JDBC, JPA, or disk persistence; all repositories use thread-safe in-memory collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`).
- No `backend/` folder inside `planning-ces`.
- Do not implement entitlement CRUD/search (`getEnt`, `createEnt`, `updateEnt`), decision engine (`checkEnt`), reference endpoints (`/api/v1/ref/*`), or reporting endpoints (`/api/v1/reports`) — those belong to later epics/stories.
- No inactivity session timeout; sessions persist until explicit logout or backend restart.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| AC-001 Mock SSO | `POST /api/v1/auth/sso` (unauthenticated) | 200 OK (<500ms) with UUID Bearer token + `"Bank User"` profile (`heldClients`: `["Qualia", "SoftPro"]`); `SIGN_IN / SSO / Success` audit event | N/A |
| AC-002 Admin login | `POST /api/v1/auth/login` with valid seeded admin credentials, `admin-fallback.enabled=true` | 200 OK with UUID Bearer token + `"Admin"` profile; `SIGN_IN / ADMIN / Success` audit event | N/A |
| AC-003 Bad credentials | `POST /api/v1/auth/login` with wrong password or unknown user | `SIGN_IN / ADMIN / Failed` audit event (actor = submitted username) | 401 `ProblemDetail` (`title`: `"Unauthorized"`, `detail`: `"Invalid username or password"`, `code`: `"UNAUTHORIZED"`) |
| AC-004 Fallback disabled | `GET /api/v1/auth/config` & `POST /api/v1/auth/login` when `admin-fallback.enabled=false` | `GET /config` returns `{"adminFallbackEnabled":false}` | `POST /login` returns 403 `ProblemDetail` (`code`: `"ADMIN_FALLBACK_DISABLED"`) |
| AC-005 Protected route | `GET /api/v1/auth/me` with valid vs missing/invalid Bearer token | 200 OK for valid token | 401 `ProblemDetail` (`code`: `"UNAUTHORIZED"`) for missing/invalid token |
| AC-006 Logout | `POST /api/v1/auth/logout` with valid Bearer token, then reuse token | 204 No Content; token invalidated; `SIGN_OUT / Success` audit event | Subsequent call with same token returns 401 `ProblemDetail` |
| AC-008 Correlation | Request with or without `X-Correlation-Id` | Response echoes or generates UUID `X-Correlation-Id`; MDC + audit events carry it | Error responses include `type`, `title`, `status`, `detail`, `instance`, `code`, `correlationId` |
| AC-010 Corrupt seed | Missing or invalid JSON seed file at startup | ApplicationContext fails fast with descriptive `IllegalStateException` | Startup aborts cleanly |

</frozen-after-approval>

## Code Map

- `../backend-ces/pom.xml`, `mvnw`, `mvnw.cmd` -- Maven build, Java 17 compiler, Spring Boot 3.5.16 parent, Spotless, Checkstyle, ArchUnit, JaCoCo
- `../backend-ces/README.md` -- Local runbook, seed location, and admin test credentials (`SEC-02`, `DOC-01`)
- `../backend-ces/src/main/resources/application.yml` -- Server port `8080`, `ces.auth.admin-fallback.enabled: true`, Swagger/Actuator config
- `../backend-ces/src/main/resources/seed/*.json` -- `users.json`, `clients.json`, `deployments.json`, `entitlements.json`, `usage.json`, `audit-seed.json`
- `../backend-ces/src/main/java/com/bank/ces/entitlements/domain/` -- Pure models (`User`, `Session`, `AuditEvent`, `AuditEventType`, `Client`, `Deployment`, `Entitlement`, `Usage`, `PaymentType`), `DomainException`s, and repository interfaces
- `../backend-ces/src/main/java/com/bank/ces/entitlements/application/` -- `AuthService`, `AuthResult`/`UserProfile`/`LoginConfigResponse` DTOs, `PasswordVerifier` port, `AuditService`
- `../backend-ces/src/main/java/com/bank/ces/entitlements/persistence/memory/` -- `ConcurrentHashMap` / `CopyOnWriteArrayList` repository implementations
- `../backend-ces/src/main/java/com/bank/ces/entitlements/infrastructure/` -- `JsonSeedLoader` (`ApplicationRunner`), `ClockConfig`, `BcryptPasswordVerifier`, `CorrelationIdFilter`, `BearerTokenAuthFilter`, `SecurityConfig` / CORS (`http://localhost:5173`)
- `../backend-ces/src/main/java/com/bank/ces/entitlements/api/` -- `AuthController`, `GlobalExceptionHandler` (`@RestControllerAdvice` RFC 9457 `ProblemDetail`), request/response DTOs
- `../backend-ces/src/test/java/com/bank/ces/entitlements/` -- `ArchitectureTest` (ArchUnit), unit tests (`AuthServiceTest`, `JsonSeedLoaderTest`), integration tests (`AuthControllerIT`, `ActuatorAndCorrelationIT`)

## Tasks & Acceptance

**Execution:**
- [x] `../backend-ces/` (git + Maven) -- Create branch `feature/US-001-backend-skeleton`, `pom.xml`, Maven Wrapper (`mvnw`, `mvnw.cmd`), Checkstyle config, and `application.yml` -- Establishes Java 17 / Spring Boot 3.5.16 build and quality rails (`STACK-01`, `STACK-02`, `CODE-01`).
- [x] `../backend-ces/src/main/resources/seed/` -- Author the 6 JSON seed files (`users.json` with BCrypt admin hash, `clients.json`, `deployments.json`, `entitlements.json`, `usage.json`, `audit-seed.json`) -- Provides deterministic startup data (`AD-5`, `SEC-02`).
- [x] `../backend-ces/src/main/java/.../domain/` -- Create pure domain records, enums (`AuditEventType`, `PaymentType`), exceptions, and repository interfaces with zero framework imports -- Satisfies `ARCH-03` and `AD-6`.
- [x] `../backend-ces/src/main/java/.../persistence/memory/` -- Implement thread-safe in-memory repositories (`User`, `Session`, `Audit`, `Client`, `Deployment`, `Entitlement`, `Usage`) -- Satisfies `ARCH-06` and `AD-5`.
- [x] `../backend-ces/src/main/java/.../application/` -- Implement `AuthService` (SSO, admin login, fallback toggle, `/me`, logout) and audit emission -- Satisfies `ARCH-04`, `AD-6`, `AD-9`.
- [x] `../backend-ces/src/main/java/.../infrastructure/` -- Implement `JsonSeedLoader` with startup validation, `ClockConfig`, `BcryptPasswordVerifier`, `CorrelationIdFilter`, `BearerTokenAuthFilter`, and `WebMvcConfigurer` CORS -- Satisfies `ARCH-05`, `AD-5`, `AD-9`, `AD-11`, `AD-12`.
- [x] `../backend-ces/src/main/java/.../api/` -- Implement `AuthController` (`/api/v1/auth/{sso,login,logout,me,config}`) and `GlobalExceptionHandler` producing RFC 9457 `ProblemDetail` -- Satisfies `ARCH-07`, `AD-9`, `AD-11`.
- [x] `../backend-ces/src/test/java/.../` & `../backend-ces/README.md` -- Add ArchUnit test, unit & MockMvc integration tests tagged with `AC-001`..`AC-010` / `US-001`, and complete `README.md` with runbook & admin password -- Proves all ACs, >= 80% JaCoCo coverage, and `DOC-01`/`SEC-02`.

**Acceptance Criteria:**
- Given the backend is built on Java 17 LTS, when `./mvnw clean verify` runs in `../backend-ces`, then Spotless, Checkstyle, ArchUnit, JUnit 5 unit/integration tests (`AC-001`..`AC-010`), and JaCoCo (>= 80% line) all pass.
- Given the running server on port 8080, `GET /actuator/health` returns `{"status":"UP"}`, `/swagger-ui.html` loads unauthenticated, and `POST /api/v1/auth/sso` returns 200 OK with a Bearer token and `"Bank User"` profile.

## Implementation Notes

## Plan Change Log

## Review Triage Log

- **Pass 1 (`quick`):** 0 high, 1 medium, 1 low, 0 false, 0 maybe-false.
  - `medium` | `patch` | `GlobalExceptionHandler.java`: Verified `@ExceptionHandler(Exception.class)` catches `HttpMessageNotReadableException`, `HttpRequestMethodNotSupportedException`, and `NoResourceFoundException`, returning HTTP 500 `INTERNAL_ERROR` instead of 4xx `ProblemDetail` (`API-05`, `API-06`, `AC-008`). Patched via explicit handlers + MockMvc test.
  - `low` | `patch` | `ActuatorAndCorrelationIT.java`, `AuthControllerIT.java`, `AuthServiceTest.java`: Verified 5 test method names omit `When<Condition>` required by `NAME-05`. Patched by renaming methods to `should<Outcome>When<Condition>`.

## Design Notes

- **google-java-format `1.21.0` for Java 17:** The architecture spine pins `1.25.2`, which requires Java 21+ at runtime (`jdk.compiler` module). `1.21.0` is used here because it is the latest `1.x` release that runs on Java 17 LTS (`17.0.10`).
- **Actuator & Unauthenticated OpenAPI Routes (`AD-9`):** Include `spring-boot-starter-actuator` and `springdoc-openapi-starter-webmvc-ui` (`2.8.5`). `BearerTokenAuthFilter` must permit `/actuator/health`, `/swagger-ui.html`, `/swagger-ui/**`, and `/v3/api-docs/**` without a Bearer token, and each of those unauthenticated paths must be covered by a MockMvc test.
- **Filter Ordering & Security Context:** Rather than pulling in full `spring-boot-starter-security` (which adds default form-login redirects and CSRF complexity not needed for a pure Bearer token POC), use `spring-security-crypto` (`BCryptPasswordEncoder`) + a lightweight `OncePerRequestFilter` (`BearerTokenAuthFilter`) ordered after `CorrelationIdFilter`. `CorrelationIdFilter` sets `X-Correlation-Id` and SLF4J MDC `correlationId` first so even `401` rejections from `BearerTokenAuthFilter` carry `correlationId` in `ProblemDetail` and logs.
- **Startup Seed Validation (`AD-5`):** `JsonSeedLoader` validates all 6 seed files during startup (`ApplicationRunner`), checking non-empty `users.json`/`clients.json`, valid `perTxnLimit <= dailyLimit` in `entitlements.json`, and valid JSON syntax, throwing `IllegalStateException` on any violation.

## Verification

**Commands:**
- `./mvnw clean verify` (in `D:\BankUnited-CES\backend-ces`) -- expected: exit 0 (Spotless, Checkstyle, unit + integration + ArchUnit tests pass, JaCoCo >= 80% line coverage).
- Start `./mvnw spring-boot:run` and verify `GET http://localhost:8080/actuator/health`, `GET http://localhost:8080/swagger-ui.html`, and `POST http://localhost:8080/api/v1/auth/sso`.
