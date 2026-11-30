---
id: 1
type: story
refined: true
after: ["1.1"]
---

# US-009 [BE]: Audit Log Synthesizer & Reports Query Service

## Summary
Implements the unified reporting service endpoint (`GET /api/v1/reports`), the 30-day relative synthetic audit log generator, client-scoping and own-login session isolation filters, dynamic metric aggregations, and daily check time-series compilation. Preserves strict append-only audit trail immutability.

## Context & User Stories
- **As a** compliance or bank operations officer,
- **I want to** query aggregated usage statistics and audit logs with date and client filters,
- **So that** I have end-to-end visibility into entitlement modifications, transaction decisions, and system access without compromising data security.

## Traces
- **Traces:** US-009 -> EPIC-05 -> PRD-029, PRD-030, PRD-031, PRD-032, PRD-033, PRD-034, NFR-005, NFR-006

## References
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-6` (Audit Log Stream)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-7` (Reporting Synthesizer)
- **Architecture:** `architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#AD-8` (Reports API Design)
- **PRD:** `prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-029` through `PRD-034`, `NFR-005`, `NFR-006`
- **Governance:** `docs/governance.md#backend-conventions`

---

## Acceptance Criteria

### AC-083 (-> US-009): Unified Reports Endpoint Schema
- **Given** an authenticated request to `GET /api/v1/reports`,
- **When** invoked with valid session credentials,
- **Then** the service returns HTTP 200 with a unified JSON payload comprising `metrics` (summary stats), `dailyChecks` (time-series volume buckets), and `auditLog` (list of audit event records).

### AC-084 (-> US-009): 30-Day Relative Synthetic Log Initialization
- **Given** server startup,
- **When** the audit synthesizer runs,
- **Then** it generates 30 days of realistic synthetic event history calculated relative to `now()`, covering `SIGN_IN`, `SIGN_OUT`, `CHECK`, `CREATE`, and `EDIT` event types.

### AC-085 (-> US-009): Canonical Current-Day Seed Records
- **Given** generated synthetic audit history,
- **When** querying events for the current calendar day (`today`),
- **Then** exactly 4 canonical records are present:
  1. Qualia transaction check (ALLOWED)
  2. Qualia transaction check (DENIED)
  3. SoftPro entitlement edit (EDIT)
  4. Current user sign-in session (SIGN_IN).

### AC-086 (-> US-009): Client Authorization Data Scoping
- **Given** an authenticated user whose session permissions grant access only to `["Qualia"]`,
- **When** querying `GET /api/v1/reports`,
- **Then** audit logs and metrics omit all records belonging to other clients (e.g. `SoftPro`).

### AC-087 (-> US-009): Own-Login Session Audit Isolation
- **Given** authentication audit events (`SIGN_IN`, `SIGN_OUT`),
- **When** a user views the audit log,
- **Then** session events for other operators are filtered out so that users only see their own authentication entries.

### AC-088 (-> US-009): Date Range Query Filtering
- **Given** query parameters `from` and `to` representing ISO date boundaries,
- **When** `GET /api/v1/reports?from={from}&to={to}` is received,
- **Then** the metrics, daily check time-series, and audit log items are constrained to events within the specified range.

### AC-089 (-> US-009): Multi-Parameter Audit Event Filtering
- **Given** optional query filters `client`, `account`, and `eventType`,
- **When** supplied in the request,
- **Then** returned audit log records match all specified criteria simultaneously.

### AC-090 (-> US-009): Dynamic Summary KPI Metrics Computation
- **Given** a filtered set of audit records and check history,
- **When** compiling `metrics`,
- **Then** the service accurately computes `totalChecks`, `allowedRate` (percentage), `deniedRate` (percentage), and `activeEntitlements`.

### AC-091 (-> US-009): Daily Checks Time-Series Bucketing
- **Given** transaction check events within the requested window,
- **When** compiling `dailyChecks`,
- **Then** records are aggregated into daily buckets providing `date`, `allowedCount`, and `deniedCount` suitable for stacked chart visualization.

### AC-092 (-> US-009): Append-Only Immutability Enforcement
- **Given** the audit event repository,
- **When** any endpoint or service interaction is evaluated,
- **Then** no mechanism exists to edit, rewrite, or delete logged audit records.
