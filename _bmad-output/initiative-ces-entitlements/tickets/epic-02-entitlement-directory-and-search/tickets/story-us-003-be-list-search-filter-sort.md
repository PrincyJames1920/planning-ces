---
id: 1
type: story
title: "US-003 [BE]: List, search, filter, and sort entitlements with client scope and paging"
parent: epic-02-entitlement-directory-and-search
covers:
  - PRD-010
  - PRD-011
  - PRD-012
  - PRD-013
  - PRD-014
  - PRD-015
  - PRD-036
  - NFR-004
after: ["1.1"]
refined: true
hitl: false
risk: low
---

# US-003 [BE]: List, search, filter, and sort entitlements with client scope and paging

Traces: US-003 -> EPIC-02 -> PRD-010, PRD-011, PRD-012, PRD-013, PRD-014, PRD-015, PRD-036, NFR-004

## Description

Initialize the in-memory entitlement repository with the baseline seed catalog from `entitlements.json` (accounts 1234, 4567, 8901). Implement the multi-tenant client-scoped search endpoint `GET /api/v1/entitlements` accepting query parameters (`search`, `client`, `channel`, `paymentType`, `sort`, `page`, `size`), enforcing server-side column sorting before pagination (`PRD-036`), and validating that free-text queries are not logged to the audit repository. Deliver single entitlement lookup `GET /api/v1/entitlements/{id}` by composite slug `{accountNumber}-{paymentType}`, returning HTTP 404 if not found or outside caller's client scope. Provide reference endpoints `GET /api/v1/ref/clients` (with nested channels) and `GET /api/v1/ref/deployments`.

## Requirements

1. **AC-023 (-> US-003): Baseline entitlement seed loading and attributes** (PRD-012, AD-5)
   **Given** the backend has bootstrapped from `entitlements.json`
   **When** a user holding clients Qualia and SoftPro requests `GET /api/v1/entitlements`
   **Then** the response includes:
     - Account 1234: Qualia, Qualia Shield, ["RTP-Send"], RTP, perTxnLimit 25000.00, dailyLimit 250000.00, deploymentId "D1234"
     - Account 4567: Qualia, Qualia Shield, ["RTP-Send", "RTP-Receive"], RTP, perTxnLimit 20000.00, dailyLimit 750000.00, deploymentId "D1234"
     - Account 8901: SoftPro, SoftPro, ["RTP-Send"], RTP, perTxnLimit 2500.00, dailyLimit 250000.00, deploymentId null.

2. **AC-024 (-> US-003): Client scope restriction on directory query** (PRD-010, AD-10)
   **Given** an authenticated user whose session holds only client "Qualia"
   **When** the user sends `GET /api/v1/entitlements`
   **Then** the results contain rows for Qualia (1234, 4567)
   **And** rows associated with SoftPro (8901) are strictly omitted from the results.

3. **AC-025 (-> US-003): Free-text search matching account and client** (PRD-011, NFR-004)
   **Given** the seed dataset is loaded
   **When** a client queries `GET /api/v1/entitlements?search=1234`
   **Then** the response contains only entitlements matching account number "1234"
   **And** querying `search=Qualia` matches all entitlements for client "Qualia"
   **And** no audit event is created for search queries (`ARCH-16`).

4. **AC-026 (-> US-003): Multi-criteria filter query combining** (PRD-011)
   **Given** the seed dataset is loaded
   **When** a client queries with combined parameters (e.g. `client=Qualia&channel=Qualia%20Shield&paymentType=RTP`)
   **Then** the engine evaluates filters using conjunctive logic (`AND`), returning only records satisfying all criteria.

5. **AC-027 (-> US-003): Server-side column sorting before pagination** (PRD-036)
   **Given** the dataset contains multiple entitlement records
   **When** a client queries `GET /api/v1/entitlements?sort=perTxnLimit,asc`
   **Then** records are sorted by perTxnLimit ascending across the entire filtered dataset before page slicing is evaluated
   **And** default sort order with no sort parameter is `client,asc` then `accountNumber,asc`.

6. **AC-028 (-> US-003): Invalid sort field rejection** (PRD-036, API-05)
   **Given** a query specifying an unallowed sort field (e.g. `sort=unknownField,asc`)
   **When** `GET /api/v1/entitlements` is invoked
   **Then** the server responds with HTTP 400 ProblemDetail (`code`: "VALIDATION_ERROR", `detail`: "Invalid sort field"). Allowed fields are strictly: `client`, `accountNumber`, `channel`, `productEligibility`, `paymentType`, `perTxnLimit`, `dailyLimit`, `deploymentId`.

7. **AC-029 (-> US-003): Pagination calculation and page size enforcement** (PRD-013, NFR-004)
   **Given** a dataset of records
   **When** a client queries `GET /api/v1/entitlements?page=0&size=10`
   **Then** the response payload returns an array of up to 10 items, `totalElements`, `totalPages`, and `number` (current page index)
   **And** response renders in under 500 milliseconds.

8. **AC-030 (-> US-003): Single entitlement lookup by composite slug** (PRD-014, PRD-015, AD-4)
   **Given** seed record 1234 exists for payment type RTP
   **When** an authorized client sends `GET /api/v1/entitlements/1234-RTP`
   **Then** the response status is 200 OK returning that entitlement's attributes
   **And** requesting an unheld client's record or non-existent slug returns HTTP 404 ProblemDetail.

9. **AC-031 (-> US-003): Reference data endpoints for clients and deployments** (PRD-011, PRD-017, API-01)
   **Given** the backend has initialized
   **When** an authenticated client queries `GET /api/v1/ref/clients`
   **Then** it returns the client list with nested originating channels (Qualia $\rightarrow$ Qualia Shield; SoftPro $\rightarrow$ SoftPro)
   **And** querying `GET /api/v1/ref/deployments` returns valid deployment codes (`D1234`, `D5678`).

## Boundaries

- Must not change: Surrogate IDs (e.g. "ENT-001") are strictly forbidden; resource identity is the slug `{accountNumber}-{paymentType}` (`AD-4`).
- Searches and directory queries are explicitly excluded from audit logging (`NFR-006`).

## References

- prd — prds/prd-CES-Entitlements-2026-11-30/prd.md (PRD-010..PRD-015, PRD-036, NFR-004)
- architecture — architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md (AD-4, AD-5, AD-10, Section 7 API Table)
- governance — docs/governance.md (API-01, API-04, API-08, ARCH-04, SEC-07, TEST-01)

## Notes

- Decision: Sorting occurs server-side prior to pagination; allowed sort fields are strictly validated against domain whitelist (`PRD-036`).
