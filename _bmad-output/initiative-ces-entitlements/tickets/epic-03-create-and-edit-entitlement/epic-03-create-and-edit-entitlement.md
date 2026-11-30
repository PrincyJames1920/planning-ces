---
type: epic
title: "EPIC-03: Create and edit entitlement"
parent: initiative-ces-entitlements
status: in-progress
refined: true
after: []
covers:
  - PRD-016
  - PRD-017
  - PRD-018
  - PRD-019
  - PRD-020
  - PRD-021
  - PRD-022
---

# EPIC-03: Create and edit entitlement

## Summary
Enables operations users to provision new client account entitlements and edit existing payment limits, channels, product eligibility, and deployment configurations. Enforces complete business validations, client scoping permissions, natural key immutability on edit, duplicate checking, audit logging (`CREATE`, `EDIT`), and zero deletion capability.

## Traces
- **Traces:** EPIC-03 -> PRD-016, PRD-017, PRD-018, PRD-019, PRD-020, PRD-021, PRD-022

## Decisions
- **Decision: 2026-11-30** - Enforce composite natural key `(accountNumber, paymentType)` immutability on update. Modifying client, account number, or payment type on edit returns `400 VALIDATION_ERROR`.
- **Decision: 2026-11-30** - Duplicate creation attempts return `409 CONFLICT` with error code `DUPLICATE_ENTITLEMENT`.
- **Decision: 2026-11-30** - In accordance with PRD-022, no entitlement record deletion endpoint or UI action is exposed.

## Stories
- **US-005 [BE]:** Entitlement Creation, Update & Audit Service
- **US-006 [FE]:** Create & Edit Entitlement Forms
