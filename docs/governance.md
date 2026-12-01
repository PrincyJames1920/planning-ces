ENGINEERING STANDARDS RULESET — CES ENTITLEMENTS (JAVA & REACT)
Product: CES Entitlements (Central Entitlement Service) — admin UI + entitlement check service. Applies to: backend/ (Java, Spring Boot) and frontend/ (React) in the planning repo.

HOW TO READ THIS FILE
Every rule has a stable ID (e.g. ARCH-03). Architecture decisions, stories and code reviews cite these IDs.
Every rule is tagged with a scope:
[POC] — binding now. The current proof of concept must follow it.
[TARGET] — the production standard. Record it in the architecture as the target or a deferred item. Do NOT build it in the POC.
POC context: runs on a developer laptop only (frontend and backend on localhost). No database, no cloud, no CI/CD pipeline. All data is static JSON seed data held in backend memory and reset on restart.
If a rule conflicts with the PRD, the PRD wins for what is built; this file wins for how it is built. Raise any conflict as an open question; do not silently pick one.
CATEGORY: ARCHITECTURE
RULE ARCH-01 [POC]: Use Clean Architecture for the backend and a feature-based structure for the frontend.
RULE ARCH-02 [POC]: Backend layers, inner to outer: Domain, Application, Infrastructure, Persistence, API.
RULE ARCH-03 [POC]: Domain layer has zero framework dependencies (no Spring, no Jackson annotations). Contains entities and value objects (Java records where immutable), domain enums (e.g. Product, PaymentType, Decision, AuditEventType), domain exceptions, repository interfaces, and the pure entitlement decision logic.
RULE ARCH-04 [POC]: Application layer contains use-case services (one per operation: get, create, update, check entitlement; sign in/out; reports), request/response DTOs, and business validation. Depends on Domain only.
RULE ARCH-05 [POC]: Infrastructure layer contains cross-cutting concerns: JSON seed loading, clock/time provider, correlation ID, logging, mock identity (SSO and admin fallback), configuration properties.
RULE ARCH-06 [POC]: Persistence layer implements the Domain repository interfaces. POC: thread-safe in-memory repositories (e.g. ConcurrentHashMap) filled from JSON seed files at startup. [TARGET]: replace with a database-backed implementation without changing Domain or Application code.
RULE ARCH-07 [POC]: API layer is the only layer that handles HTTP: Spring @RestControllers, request/response mapping, validation annotations, exception-to-HTTP mapping (@RestControllerAdvice), CORS, and the auth filter.
RULE ARCH-08 [POC]: Dependency direction: outer layers depend on inner layers. Never the reverse.
RULE ARCH-09 [POC]: Reference rules:
API -> Application
Application -> Domain
Application -> Infrastructure (via interfaces)
Application -> Persistence (via Domain repository interfaces)
Infrastructure -> Domain
Persistence -> Domain Enforced by package structure; an ArchUnit test checks it.
RULE ARCH-10 [POC]: Frontend uses a feature-based folder structure: src/features/<feature>/{components,hooks,api,types} with features auth, entitlements, entitlement-check, reports, plus src/shared/ (layout, UI primitives, formatters) and src/app/ (router, providers).
RULE ARCH-11 [POC]: React: functional components and custom hooks only. No class components.
RULE ARCH-12 [POC]: Frontend state: server state via TanStack Query; small global client state (signed-in user) via React Context. No Redux in the POC.
RULE ARCH-13 [POC]: No business logic in JSX. Data fetching, mutations and form logic live in hooks and API modules. Components never call fetch/axios directly; only features/*/api modules do, through one shared HTTP client.
RULE ARCH-14 [POC]: The entitlement decision (ALLOWED / DENIED + reason) is made ONLY in the backend Domain layer. The frontend never decides; it only displays the result. Frontend form validation is for user experience only; the backend repeats every validation.
RULE ARCH-15 [POC]: Fail closed. Any missing, invalid or unexpected state during a check (unknown account, missing limits, exception) results in DENIED with a reason, never ALLOWED.
RULE ARCH-16 [POC]: Audit trail is append-only. Audit events are created by the Application layer for sign-in (success and failure), sign-out, create, edit and check. No API exists to update or delete an audit event.
RULE ARCH-17 [TARGET]: Production path: UI -> AWS API Gateway -> CES microservice -> entitlement repository, with JWT-based auth and NewRelic observability. The POC structure must not block this path.
CATEGORY: TECH STACK
- RULE STACK-01 [POC]: Backend language: Java 17 (LTS). Do not use Java 21+ only features (virtual threads, record patterns in switch, SequencedCollection). [TARGET]: Java 21 LTS. 
RULE STACK-02 [POC]: Backend framework: Spring Boot 3.x (latest stable 3.x), Spring Web (MVC), Bean Validation (jakarta.validation), Jackson. Build tool: Maven with the Maven Wrapper (mvnw) committed.
RULE STACK-03 [POC]: Frontend: React 18+ with TypeScript in strict mode ("strict": true), built with Vite. Node.js LTS.
RULE STACK-04 [POC]: Frontend libraries: React Router (routing), TanStack Query (server state), React Hook Form + Zod (forms and validation), Recharts (Audit & Reports chart), one component library chosen in architecture (e.g. MUI). No other UI or state libraries without an architecture decision.
RULE STACK-05 [POC]: API documentation via springdoc-openapi (Swagger UI at /swagger-ui.html, spec at /v3/api-docs) enabled locally. [TARGET]: disabled or secured in production.
RULE STACK-06 [POC]: Data: no database. Seed files in backend/src/main/resources/seed/ (users.json, clients.json, deployments.json, entitlements.json, usage.json, audit-events.json). [TARGET]: relational database chosen in a later architecture decision.
RULE STACK-07 [POC]: Pin exact versions of all dependencies and record them in the architecture spine.
CATEGORY: API DESIGN
RULE API-01 [POC]: REST + JSON, base path /api/v1. Resource-based paths, plural nouns (e.g. /api/v1/entitlements).
RULE API-02 [POC]: Wireframe operation names are kept as OpenAPI operationIds and mapped to REST endpoints: getEnt (list/search), createEnt, updateEnt, checkEnt. The mapping is recorded in the architecture spine.
RULE API-03 [POC]: JSON fields use camelCase. Dates/times are ISO 8601 strings with offset (UTC on the wire; the UI shows local time).
RULE API-04 [POC]: Money is sent as a JSON number with at most 2 decimal places, in US dollars. Backend uses BigDecimal (scale 2) for all money. Never double or float for money in Java; never compare money as floating point in TypeScript (compare in cents or use backend results).
RULE API-05 [POC]: Errors use one shape: Spring ProblemDetail (RFC 9457) with an extra code field (e.g. VALIDATION_ERROR, DUPLICATE_ENTITLEMENT, NOT_FOUND, UNAUTHORIZED) and field-level errors[] for validation. No stack traces in responses.
RULE API-06 [POC]: HTTP status: 200 read/update and every completed check (ALLOWED and DENIED are both 200), 201 created, 400 validation error, 401 not signed in / bad credentials, 404 not found, 409 duplicate entitlement, 500 unexpected error.
RULE API-07 [POC]: Every request carries or receives an X-Correlation-Id header. The backend generates one if missing, returns it, puts it in logs (MDC) and stores it on audit events.
RULE API-08 [POC]: Entitlement key is Account # + Payment Type. Account # is a string of digits (keeps leading zeros).
RULE API-09 [POC]: Decision reasons are stable codes plus a display message (e.g. NO_ENTITLEMENT, NOT_ELIGIBLE, EXCEEDS_PER_TXN_LIMIT, EXCEEDS_DAILY_LIMIT). The UI shows the message; tests assert the code.
CATEGORY: NAMING CONVENTIONS
RULE NAME-01 [POC]: Module names, kebab-case: backend ces-entitlements-api, frontend ces-entitlements-ui. They live in backend/ and frontend/ of the planning repo.
RULE NAME-02 [POC]: Java base package: com.bank.ces.entitlements, with sub-packages domain, application, infrastructure, persistence, api.
RULE NAME-03 [POC]: Java: PascalCase classes (EntitlementService, InMemoryEntitlementRepository), camelCase methods and fields (checkEntitlement, dailyLimit), UPPER_SNAKE_CASE constants and enum values. Suffixes: *Controller, *Service, *Repository, *Request, *Response, *Exception.
RULE NAME-04 [POC]: React: PascalCase components and types (EntitlementTable.tsx, EntitlementFormProps), camelCase hooks with use prefix (useEntitlements.ts), camelCase modules (entitlementApi.ts, formatters.ts), UPPER_SNAKE_CASE constants.
RULE NAME-05 [POC]: Tests mirror source. Java: same package under src/test/java, named <ClassName>Test (unit) and <ClassName>IT (integration), methods should<Outcome>When<Condition>. React: <ComponentName>.test.tsx / <hookName>.test.ts next to the source.
RULE NAME-06 [POC]: Use the PRD Glossary terms exactly in code, UI text and docs (Entitlement, Client, Channel, Product Eligibility, Per Txn Limit, Daily Limit, Deployment, Used Today, Check, Audit Event). No synonyms.
RULE NAME-07 [POC]: Avoid abbreviations except widely known ones (id, dto, api, url) and the wireframe terms (Txn, Pmt, Ent in operation IDs only).
CATEGORY: CODING STANDARDS
RULE CODE-01 [POC]: Java style: Google Java Style, enforced by Spotless (google-java-format) and Checkstyle in the Maven build.
RULE CODE-02 [POC]: React/TypeScript: ESLint (typescript-eslint recommended + react-hooks + jsx-a11y) and Prettier. tsc --noEmit must pass with zero errors. No any without a comment explaining why.
RULE CODE-03 [POC]: Apply SOLID and DRY, without premature abstractions. Constructor injection only in Spring (no field @Autowired).
RULE CODE-04 [POC]: Public classes and methods in Domain and Application have Javadoc. Exported React components, hooks and types have TSDoc.
RULE CODE-05 [POC]: Immutable by default: Java records for DTOs and value objects; final fields; no setters on domain objects. React: no direct state mutation.
RULE CODE-06 [POC]: Inject a java.time.Clock wherever "today" or "now" is used, so date logic is testable. "Today" = the server's local date.
RULE CODE-07 [POC]: Seed data and configuration are loaded once at startup and validated; the app fails to start with a clear message if a seed file is invalid.
RULE CODE-08 [POC]: Package management: Maven with pinned versions (backend); npm with committed package-lock.json (frontend). Run npm audit and remove unused dependencies.
RULE CODE-09 [POC]: No dead code, unused imports, commented-out code or TODO without a story ID.
RULE CODE-10 [TARGET]: Static analysis via SonarQube / Codacy with zero critical findings before merge.
RULE CODE-11 [POC]: Versioning: Semantic Versioning MAJOR.MINOR.PATCH, starting at 0.1.0 for the POC.
CATEGORY: TESTING
RULE TEST-01 [POC]: Backend unit tests: JUnit 5 + AssertJ + Mockito.
RULE TEST-02 [POC]: Backend API/integration tests: Spring Boot Test with MockMvc against the in-memory repositories loaded from test seed data.
RULE TEST-03 [POC]: The entitlement decision logic has a full unit test per rule and boundary: no entitlement, not eligible, amount = per-txn limit (ALLOWED), amount just above per-txn limit, amount = remaining daily (ALLOWED), just above remaining daily, amount ≤ 0, fail-closed paths.
RULE TEST-04 [POC]: Validation rules have boundary tests: daily < per-txn, per-txn = $25,000 (OK) and $25,000.01 (rejected), more than 2 decimals, duplicate Account # + Payment Type, non-digit Account #.
RULE TEST-05 [POC]: Frontend unit and component tests: Vitest + React Testing Library + @testing-library/user-event, with Mock Service Worker (MSW) for API mocking.
RULE TEST-06 [POC]: End-to-end tests: Playwright, run against the locally running frontend + backend, covering the PRD user journeys (sign in, list/search, create, edit, check ALLOWED and DENIED, see events in Audit & Reports).
RULE TEST-07 [POC]: Minimum coverage 80% line coverage for backend (JaCoCo) and frontend (Vitest v8). Domain decision logic: 100% branch coverage.
RULE TEST-08 [POC]: Traceability: every test name or tag references its acceptance criterion and story (e.g. AC-003, US-002). IDs follow the chain TEST -> AC -> US -> EPIC -> PRD.
RULE TEST-09 [TARGET]: Penetration testing and automated OWASP scanning before any external exposure.
CATEGORY: SECURITY & SECRETS
RULE SEC-01 [POC]: Never hardcode real secrets in code, config, committed .env files or AI prompts.
RULE SEC-02 [POC]: Mock users in users.json are TEST-ONLY. Admin fallback passwords are stored as BCrypt hashes (Spring Security Crypto), never in plain text. Test passwords are documented only in the README's local-run section.
RULE SEC-03 [POC]: All API endpoints except sign-in and health require a signed-in session (mechanism decided in architecture). The frontend redirects to /login when the API returns 401.
RULE SEC-04 [POC]: Admin fallback can be switched off with a config property (e.g. ces.auth.admin-fallback.enabled). When off, the backend rejects password sign-in and the UI hides the form.
RULE SEC-05 [POC]: CORS allows only the local Vite dev origin.
RULE SEC-06 [POC]: Never log passwords, tokens or full request bodies of sign-in calls. Account numbers may be logged (test data only).
RULE SEC-07 [POC]: Validate all input on the backend (Bean Validation + domain rules), regardless of frontend validation.
RULE SEC-08 [POC]: Use only approved, actively maintained dependencies. No dependency with known critical CVEs.
RULE SEC-09 [TARGET]: Secrets owned by DevOps and injected at runtime (AWS Secrets Manager or equivalent). Developers access dev keys only.
RULE SEC-10 [TARGET]: Vulnerability scanning (Snyk / Wiz / OWASP Dependency-Check, npm audit) with zero critical/high findings before merge.
CATEGORY: AUTHENTICATION
RULE AUTH-01 [POC]: SSO is MOCKED: "Sign in with corporate SSO" signs in the default Bank User from users.json with no external redirect. No real identity provider is called.
RULE AUTH-02 [POC]: Admin fallback checks username + password against BCrypt hashes in users.json.
RULE AUTH-03 [POC]: Every sign-in (success and failure) and sign-out creates an audit event.
RULE AUTH-04 [TARGET]: Real SSO via the bank's identity provider (SAML 2.0 / OIDC) with roles mapped from IdP groups; API protected by JWT validated at the API Gateway and the service (issuer, audience, expiry and signature all verified).
CATEGORY: CI/CD & DEPLOYMENT
RULE CICD-01 [POC]: No CI/CD pipeline and no deployment in the POC. Quality checks run locally: ./mvnw verify (format, Checkstyle, tests, coverage, ArchUnit) and npm run lint && npm run typecheck && npm test (frontend).
RULE CICD-02 [POC]: Local run: one command starts the backend (./mvnw spring-boot:run, port 8080), one command starts the frontend (npm run dev, port 5173). Both documented in the README.
RULE CICD-03 [TARGET]: GitHub Actions pipeline with lint, type check, tests, coverage, security scan; promotion path feature -> Dev -> QA/UAT -> main; protected main; release notes and rollback plan per release.
RULE CICD-04 [TARGET]: Backend as a Linux, non-root, multi-stage Docker image on AWS (EKS) behind AWS API Gateway; frontend as static build on S3 + CloudFront.
CATEGORY: PULL REQUEST / CODE REVIEW
RULE PR-01 [POC]: Branch naming: feature/{STORY-ID}-{short-title} (e.g. feature/US-003-entitlement-list).
RULE PR-02 [POC]: Commit messages start with the story ID: US-003: add entitlement search.
RULE PR-03 [POC]: PR description includes: scope, story ID(s) and the PRD IDs they trace to, manual summary, and a note when AI generated or heavily influenced the code.
RULE PR-04 [POC]: Every story is reviewed with the bmad-code-review skill and by a human before it is marked done.
RULE PR-05 [TARGET]: Minimum 2 non-author reviewers + 1 final approver; merge blocked unless static analysis and security scans pass.
CATEGORY: MONITORING & LOGGING
RULE LOG-01 [POC]: Backend logs via SLF4J + Logback to the console, one line per event, including the correlation ID (MDC). Use parameterised messages (log.info("Check {} for account {}", decision, accountNumber)).
RULE LOG-02 [POC]: Log levels: DEBUG (detail), INFO (normal operations: sign-in, create, edit, check), WARN (rejected input, failed sign-in), ERROR (unexpected failures).
RULE LOG-03 [POC]: Logs are not the audit trail. Audit events (ARCH-16) are the record of who did what; logs are for troubleshooting.
RULE LOG-04 [POC]: The "Observability dashboard (NewRelic)" link in the UI is a placeholder.
RULE LOG-05 [TARGET]: JSON structured logs and telemetry to NewRelic (APM + Browser), tagged with env, service, version, team; log retention per bank audit policy.
CATEGORY: ACCESSIBILITY & UI
RULE UI-01 [POC]: Target WCAG 2.1 AA for the four screens: labelled fields, visible focus, full keyboard use, field errors linked to their inputs (aria-describedby), sufficient contrast.
RULE UI-02 [POC]: Never use colour alone to show meaning: ALLOWED / DENIED / Success / Failed always show text.
RULE UI-03 [POC]: Desktop layout (latest Chrome and Edge). Mobile layout is out of scope for the POC.
RULE UI-04 [POC]: UI text, labels and screen layout follow the wireframes and PRD wording exactly. Money shows as US dollars with thousands separators (e.g. $25,000).
RULE UI-05 [POC]: Placeholders (Export CSV, Export PDF, Forgot password?, NewRelic link, Workflow (V2) tab) are visible but clearly inactive or show a "coming soon" style message.
CATEGORY: DOCUMENTATION
RULE DOC-01 [POC]: README.md at the repo root explains how to run backend and frontend locally, the test users, and where seed data lives.
RULE DOC-02 [POC]: The API contract is the generated OpenAPI spec; endpoints are listed in the architecture spine.
RULE DOC-03 [POC]: Architecture decisions are recorded as AD-n entries in the BMAD architecture spine, citing the governance rule IDs they apply.
RULE DOC-04 [POC]: When AI tooling materially generated or influenced a design or code change, note it in the PR / story file.
CATEGORY: RESPONSIBLE AI USAGE
RULE AI-01 [POC]: A human is accountable for all AI-generated code. AI output is never "safe by default".
RULE AI-02 [POC]: Treat AI-generated code as untrusted until reviewed, with the same or higher bar as hand-written code.
RULE AI-03 [POC]: Never put in AI prompts/context: real secrets, tokens, passwords, private keys, PII, real customer data, confidential business documents or internal client names beyond those already in the PRD.
RULE AI-04 [POC]: No license-incompatible or copied code.
RULE AI-05 [POC]: High-risk areas get extra human review even when AI-assisted: authentication, entitlement decision logic, input validation, audit trail.
RULE AI-06 [POC]: Reject AI code that is generic/tutorial-like, does not fit this architecture, has dead code or unused imports, or that the reviewer cannot explain.
CATEGORY: SDLC GOVERNANCE
RULE SDLC-01 [POC]: This project follows the AIDLC flow with BMAD skills: PRD -> Architecture -> Epics & Stories -> Sprint Planning -> Build (story by story) -> Code Review -> E2E Tests -> Traceability.
RULE SDLC-02 [POC]: Tier: Rapid Application Development (low-risk POC). Documentation depth is condensed, but traceability IDs are mandatory: PRD-xxx -> EPIC-xx -> US-xxx -> AC-xxx -> TEST-xxx.
RULE SDLC-03 [POC]: Stories are split into frontend (FE) and backend (BE) stories, built in frontend/ and backend/ of the planning repo. A BE story that defines an API lands before the FE story that uses it.
RULE SDLC-04 [POC]: Exceptions to these rules are recorded as decisions in the architecture memlog with a reason.
CATEGORY: COMPLIANCE CHECKLIST (per story)
CHECK-01: Story file exists and is linked to its EPIC and PRD IDs
CHECK-02: Branch name follows feature/{STORY-ID}-{short-title} (PR-01)
CHECK-03: Commits start with the story ID (PR-02)
CHECK-04: Clean Architecture layering respected; ArchUnit test passes (ARCH-02..09)
CHECK-05: Frontend feature structure respected; no fetch in components (ARCH-10, ARCH-13)
CHECK-06: Entitlement decision only in backend Domain; fail closed (ARCH-14, ARCH-15)
CHECK-07: Audit event written where the PRD requires it (ARCH-16, AUTH-03)
CHECK-08: Money uses BigDecimal / no floating-point comparisons (API-04)
CHECK-09: Errors use the ProblemDetail shape with a code (API-05)
CHECK-10: ./mvnw verify passes (format, Checkstyle, tests, JaCoCo ≥ 80%)
CHECK-11: Frontend lint, type check and tests pass; coverage ≥ 80%
CHECK-12: No secrets or real data committed; test passwords hashed (SEC-01, SEC-02)
CHECK-13: Accessibility basics checked (UI-01, UI-02)
CHECK-14: Tests reference AC and US IDs (TEST-08)
CHECK-15: bmad-code-review run and human review done (PR-04)
CHECK-16: AI involvement noted where applicable (DOC-04)