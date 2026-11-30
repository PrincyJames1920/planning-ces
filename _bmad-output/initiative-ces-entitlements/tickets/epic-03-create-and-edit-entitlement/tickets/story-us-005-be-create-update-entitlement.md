---
id: 1
type: story
refined: true
after: ["2.1"]
---

# US-005 [BE]: Entitlement Creation, Update & Audit Service

## Summary
Implements the backend endpoints for provisioning new entitlements (`POST /api/v1/entitlements`) and modifying existing ones (`PUT /api/v1/entitlements/{accountNumber}-{paymentType}`). Enforces strict validation on monetary limits, scale, relationship rules, global limits, duplicate key detection, client authority scoping, natural key immutability on edit, zero deletion capability, and synchronous generation of `CREATE` and `EDIT` audit log events.

## Context & User Stories
- **As a** bank operations user,
- **I want to** create and update account entitlements with immediate validation and audit logging,
- **So that** customer accounts are accurately configured for payment channels while preventing unauthorized or invalid limit configurations.

## Traces
- **Traces:** US-005 -> EPIC-03 -> PRD-016, PRD-017, PRD-018, PRD-019, PRD-020, PRD-021, PRD-022

## References
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-3` (Core Entitlements & Catalog Storage)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-6` (Audit Log Stream)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-016` through `PRD-022`
- **Governance:** `docs/governance.md#backend-conventions`

---

## Acceptance Criteria

### AC-042 (-> US-005): Mandatory Field Validation on Creation
- **Given** a request to `POST /api/v1/entitlements`,
- **When** any mandatory field (`client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`) is missing or null,
- **Then** the service returns `400 Bad Request` with error code `VALIDATION_ERROR` detailing the missing field(s).

### AC-043 (-> US-005): Limit Monetary Decimal Scale Validation
- **Given** an entitlement creation or update payload,
- **When** `perTxnLimit` or `dailyLimit` contains more than two decimal places of fractional currency,
- **Then** the request is rejected with `400 Bad Request` and error code `VALIDATION_ERROR`.

### AC-044 (-> US-005): Positivity & Daily-to-Per-Transaction Limit Relational Check
- **Given** limit values submitted to create or update,
- **When** `perTxnLimit <= 0`, `dailyLimit <= 0`, or `dailyLimit < perTxnLimit`,
- **Then** the service rejects the payload with `400 Bad Request` and error code `VALIDATION_ERROR` explaining the constraint violation.

### AC-045 (-> US-005): Global Per-Transaction Limit Cap Enforcement
- **Given** an entitlement creation or update payload,
- **When** `perTxnLimit` exceeds the global maximum ceiling of `$25,000.00`,
- **Then** the request is rejected with `400 Bad Request` and error code `VALIDATION_ERROR` indicating the transaction limit cap is exceeded.

### AC-046 (-> US-005): Natural Key Duplicate Detection
- **Given** an existing entitlement record for composite key `(accountNumber, paymentType)`,
- **When** a user submits `POST /api/v1/entitlements` with the identical `(accountNumber, paymentType)` combination,
- **Then** the service returns `409 Conflict` with error code `DUPLICATE_ENTITLEMENT` and does not overwrite the existing record.

### AC-047 (-> US-005): Client Authorization Scope Enforcement on Create
- **Given** an authenticated user whose session token permits clients `["Qualia"]`,
- **When** the user attempts `POST /api/v1/entitlements` with `client: "SoftPro"`,
- **Then** the request is rejected with `403 Forbidden` and error code `FORBIDDEN_CLIENT`.

### AC-048 (-> US-005): Successful Creation Persistence & Representation
- **Given** a valid entitlement payload within the user's authorized client scope,
- **When** `POST /api/v1/entitlements` is executed,
- **Then** the record is persisted, a `201 Created` status is returned along with the full record body, and the `Location` header is set to `/api/v1/entitlements/{accountNumber}-{paymentType}`.

### AC-049 (-> US-005): Natural Key Immutability Enforcement on Edit
- **Given** an existing entitlement record identified by `{accountNumber}-{paymentType}`,
- **When** a user submits `PUT /api/v1/entitlements/{accountNumber}-{paymentType}` attempting to modify `client`, `accountNumber`, or `paymentType`,
- **Then** the service returns `400 Bad Request` with error code `VALIDATION_ERROR` stating that key fields are immutable.

### AC-050 (-> US-005): Successful Entitlement Update
- **Given** a valid update payload modifying mutable fields (`channel`, `productEligibility`, `perTxnLimit`, `dailyLimit`, `deploymentId`),
- **When** `PUT /api/v1/entitlements/{accountNumber}-{paymentType}` is processed,
- **Then** the record is updated in the repository and returned with `200 OK`.

### AC-051 (-> US-005): Synchronous Creation & Update Audit Logging
- **Given** successful creation or update of an entitlement,
- **When** the transaction commits,
- **Then** an audit event (`CREATE` or `EDIT`) is synchronously appended to the audit store recording timestamp, actor username, event type, and details.

### AC-052 (-> US-005): Zero Deletion Architecture Enforcement
- **Given** any entitlement record in the catalog,
- **When** an HTTP `DELETE` request is targeted at `/api/v1/entitlements/{accountNumber}-{paymentType}`,
- **Then** the server responds with `405 Method Not Allowed`, ensuring records cannot be purged.
