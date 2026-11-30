---
id: 1
type: story
refined: true
after: ["2.1"]
---

# US-007 [BE]: Entitlement Decision Engine & Check Audit Service

## Summary
Implements the real-time entitlement decision API (`POST /api/v1/entitlements/check`) and pure domain rule evaluation engine. Evaluates transaction requests in sequential order (Rules 1-6) returning standardized reason codes (`NO_ENTITLEMENT`, `NOT_ELIGIBLE`, `EXCEEDS_PER_TXN_LIMIT`, `EXCEEDS_DAILY_LIMIT`, `ALLOWED`, `SYSTEM_ERROR`). Integrates non-mutating static usage lookups (`usage.json`), synchronous `CHECK` audit trail logging, and enforces sub-second latency SLA (< 1000 ms).

## Context & User Stories
- **As a** payment processing client or internal operator,
- **I want to** evaluate a proposed transaction amount against configured limits and current daily usage,
- **So that** payments are deterministically authorized or declined with precise reason codes in under 1000 ms.

## Traces
- **Traces:** US-007 -> EPIC-04 -> PRD-023, PRD-024, PRD-025, PRD-026, PRD-027, PRD-028, NFR-003, NFR-007

## References
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-1` (Entitlement Decision Engine)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-2` (Aggregated Daily Usage Storage)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-6` (Audit Log Stream)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-023` through `PRD-028`, `NFR-003`, `NFR-007`
- **Governance:** `docs/governance.md#backend-conventions`

---

## Acceptance Criteria

### AC-064 (-> US-007): Check Endpoint Payload Contract & Authentication
- **Given** an authenticated API request to `POST /api/v1/entitlements/check`,
- **When** the payload provides `accountNumber`, `channel`, `paymentType`, and `amount`,
- **Then** the service parses the request and executes the sequential entitlement rules engine.

### AC-065 (-> US-007): Rule 1 - Missing Entitlement Evaluation
- **Given** an account number and payment type with no record in the entitlement repository,
- **When** `POST /api/v1/entitlements/check` is called,
- **Then** the engine returns HTTP 200 with `allowed: false`, `reason: "NO_ENTITLEMENT"`, and message `"No entitlement found for account {accountNumber} and payment type {paymentType}"`.

### AC-066 (-> US-007): Rule 2 - Channel Ineligibility Evaluation
- **Given** an existing entitlement configured for channel `Web`,
- **When** a check request arrives specifying `channel: "API"`,
- **Then** the engine returns HTTP 200 with `allowed: false`, `reason: "NOT_ELIGIBLE"`, and message `"Channel API not entitled"`.

### AC-067 (-> US-007): Rule 3 - Product Eligibility Evaluation
- **Given** an entitlement whose `productEligibility` list excludes the requested payment type,
- **When** evaluated by the engine,
- **Then** it returns HTTP 200 with `allowed: false`, `reason: "NOT_ELIGIBLE"`, and message `"Product {paymentType} not eligible for this account"`.

### AC-068 (-> US-007): Rule 4 - Exceeds Per-Transaction Limit Evaluation
- **Given** an entitlement with `perTxnLimit: 5000.00`,
- **When** a check request is received with `amount: 5001.00`,
- **Then** the engine returns HTTP 200 with `allowed: false`, `reason: "EXCEEDS_PER_TXN_LIMIT"`, and message `"Amount 5001.00 exceeds per-transaction limit of 5000.00"`.

### AC-069 (-> US-007): Rule 5 - Exceeds Daily Limit Evaluation
- **Given** an entitlement with `dailyLimit: 20000.00` and current static usage of `18000.00`,
- **When** a check request is received with `amount: 3000.00`,
- **Then** the engine returns HTTP 200 with `allowed: false`, `reason: "EXCEEDS_DAILY_LIMIT"`, and message `"Amount 3000.00 would exceed daily limit of 20000.00 (current daily usage: 18000.00)"`.

### AC-070 (-> US-007): Rule 6 - Successful Entitlement Authorization
- **Given** a valid check request passing Rules 1 through 5,
- **When** evaluated by the decision engine,
- **Then** it returns HTTP 200 with `allowed: true`, `reason: "ALLOWED"`, and message `"Transaction entitled"`.

### AC-071 (-> US-007): Pure Domain Rule Evaluator Isolation
- **Given** the `EntitlementDecisionEngine` domain component,
- **When** invoked with an entitlement model, current usage, and transaction context,
- **Then** evaluation logic executes purely in-memory without making external network or database queries.

### AC-072 (-> US-007): Non-Mutating Static Usage Idempotency
- **Given** repeated check calls with identical transaction parameters,
- **When** checks are executed against static usage data (`usage.json`),
- **Then** subsequent evaluations yield identical outcomes and do not increment or alter recorded daily usage.

### AC-073 (-> US-007): Synchronous Check Audit Persistence with Correlation ID
- **Given** any check evaluation completed by the service,
- **When** the response is prepared,
- **Then** a synchronous audit event of type `CHECK` is recorded containing timestamp, operator username, account number, payment type, evaluated amount, decision (`ALLOWED`/`DENIED`), reason code, and a generated correlation UUID.

### AC-074 (-> US-007): Sub-Second Latency SLA Verification
- **Given** standard local execution conditions,
- **When** `POST /api/v1/entitlements/check` is invoked,
- **Then** the round-trip server processing time completes in under 1000 ms per NFR-003.
