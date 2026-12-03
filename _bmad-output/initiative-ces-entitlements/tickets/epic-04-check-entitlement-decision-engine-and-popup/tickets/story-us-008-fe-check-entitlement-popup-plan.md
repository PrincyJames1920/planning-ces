---
title: 'US-008 [FE]: Check entitlement modal popup component'
type: feature
ticket: '2'
created: '2026-12-02'
status: built
baseline_revision: '34ca1a58b3dbb715e48efbc9e1fce0babc975217'
backend_revision: '2889f0c'
route: full
route_source: pinned
review: thorough
review_source: pinned
context:
  - ux/ux-system-ces-entitlements/DESIGN.md
  - ux/ux-system-ces-entitlements/EXPERIENCE.md
  - ux/screenshots
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - prds/prd-CES-Entitlements-2026-11-30/prd.md
  - docs/governance.md
  - _bmad-output/initiative-ces-entitlements/tickets/epic-04-check-entitlement-decision-engine-and-popup/tickets/story-us-008-fe-check-entitlement-popup.md
---

## Intent and boundaries

Implement a shared, accessible entitlement check modal in `../Frontend-ces`; no backend implementation changes. Create `feature/US-008-check-entitlement-modal` from frontend `main` after approval; commit only this story's frontend changes with the `US-008:` prefix. The frontend baseline is `34ca1a5`; recheck before branching. The user expressly requested updating backend `main`; `git pull --ff-only` completed and its merged baseline is `2889f0c`.

The frontend already has uncommitted changes to `package.json` and `package-lock.json` upgrading React Hook Form and Zod. The user approved preserving them uncommitted and testing with them; do not reset, overwrite, install over, or commit them. Disclose that verification uses these changes. Existing planning changes must also be preserved.

The user also approved minimal compatibility fixes for existing login resolver and edit form types exposed by those dependency upgrades, so the requested typecheck can run.

The US-006 edit form has landed; replace its local modal with the shared provider and wire its header Check button as well as the directory row action. Use the loaded persisted entitlement's channel, not an unsaved edit to the channel field. Preserve unsaved edit fields when the modal closes.

## Confirmed merged backend wire contract

Confirmed against `CheckController`, the request/response records, `CheckEntitlementUseCase.validateRequest` and its tenant check, `EntitlementDecisionEngine`, `GlobalExceptionHandler`, and `GetEntitlementByIdUseCase` on backend `main`. The backend accepts a required nonblank channel, uses channel matching as part of its decision, and hides out-of-scope entitlements as missing. Its actual messages and shape override PRD-024/addendum examples for this implementation.

```typescript
type CheckReason =
  | 'NO_ENTITLEMENT'
  | 'NOT_ELIGIBLE'
  | 'EXCEEDS_PER_TXN_LIMIT'
  | 'EXCEEDS_DAILY_LIMIT'
  | 'ALLOWED'
  | 'SYSTEM_ERROR';

interface CheckEntitlementRequest {
  accountNumber: string;
  channel: string;
  paymentType: 'RTP';
  amount: number;
}

interface CheckEntitlementResponse {
  allowed: boolean;
  /** The backend's stable reason code, not display text. */
  reason: CheckReason;
  message: string;
}
```

`POST /api/v1/entitlements/check` returns 200 for completed allowed and denied checks. Validation errors are 400 ProblemDetail with `code: VALIDATION_ERROR` and a `detail` string; these check errors do not include field `errors[]`. Existing session handling applies to 401. The response JSON has no correlation ID; the server returns `X-Correlation-Id` in the response header. The shared `httpRequest` attaches Bearer and invokes the registered 401 handler but does not itself generate correlation headers; supply a UUID header for check requests without changing unrelated callers, and verify the corresponding response header in the browser.

## Channel and identity

The provider's `open({accountNumber, paymentType, channel}, triggerElement)` captures the triggering entitlement and its channel; channel is never shown or editable in the popup. If the account changes, call existing `getEntitlementById` with the exact slug `${accountNumber}-RTP`, preserving leading zeros, and use the returned channel. On 404 or 403 only, use the trigger's channel and let the check endpoint return `NO_ENTITLEMENT`; do not infer existence from lookup errors. Other lookup failures follow the same 401 / 5xx / network error handling as check failures. Tests assert 1234/4567 use `Qualia Shield`, 8901 uses `SoftPro`, and missing/inaccessible lookup falls back correctly.

## UI and behavioral decisions

- One provider mounted at `AppShell` hosts one modal, sharing it between directory and edit form. Keep the directory mounted with search, filters, sort, pagination and scroll state intact. Highlight the original triggering row in the primary-filled selected state while open; clear modal-related highlighting on close without altering unrelated selection state. Restore focus to the actual trigger on Escape, backdrop and close; do not focus an element that has been removed.
- Use the six screenshots as visual references, the existing CES wordmark (no bank logo), a 400px modal and `rgba(15,23,42,0.55)` backdrop. The result banner goes **inside the modal between the title and Account #**, overriding PRD-023 / EXPERIENCE 8.2's placement below the button. Use success/error design tokens, an aria-hidden check-circle or warning-triangle icon, vertical divider, visible bold `ALLOWED` or `DENIED`, and the server's `message` verbatim. Give the `role=\"status\"` / `aria-live=\"polite\"` banner an accessible name containing `Result:`. No toast or outside alert.
- Account # is editable, prefilled and digits-only (PRD-023 overrides AC-077's locked-account wording). Payment Type is prefilled RTP and read-only/disabled. Amount starts empty, auto-focused, has `$` adornment and `0.00` placeholder, and is free text, not a dropdown. Use the existing shared `formatCurrency` on valid blur; adapt its result locally to show `.00` for whole-dollar amounts as requested by the screenshots without changing shared directory formatting. Never reformat server messages.
- A completed result disables the grey Check button until Account # or Amount changes; changes re-enable repeat checks. Pending lookup plus check shows loading and disables submission. Reset fields and banner on every open. Retain the MUI focus trap and ensure keyboard order skips the disabled payment type.
- Validate with React Hook Form + Zod before any lookup or check: empty/non-digit account and empty, zero, negative, nonnumeric or more-than-two-decimal amounts receive linked inline helper text. Do not silently round. Ensure decimal input-to-JSON conversion cannot silently alter an amount; test edge cases. Check/Enter trigger the same guarded submission.
- Map a 400 detail naming `Amount` or `accountNumber` to its respective field; otherwise use form-level helper text, never a decision banner. Let the existing 401 handler redirect to login. Network errors, 5xx and timeout show `DENIED` / `System error / missing entitlement data`; never manufacture an ALLOWED result. Surface other failures explicitly.
- Guard synchronous double submit, and invalidate or abort stale lookup/check work when inputs change, modal closes or reopens; a late response must not overwrite a newer result. Aborting a client request does not guarantee the server did not already audit it.

## Code map and execution

1. Add feature-local `types/check.types.ts`, `api/checkApi.ts`, a TanStack `useMutation` hook and provider/context under `src/features/entitlement-check`; use `httpRequest`, no direct fetch in components. Configure no automatic mutation retries and a bounded request timeout covering lookup and check.
2. Refactor `CheckEntitlementModal.tsx` into the real form and result UI. Extend the existing shared `formatCurrency` only if needed without changing existing consumers' display contract; otherwise adapt it locally for fixed cents.
3. Wrap `AppShell` content in the provider. Replace the directory's local modal with `open` and pass the actual clicked element and row channel. Update `EntitlementTable` to keep the triggering row selected while open. Remove the edit form's local modal and pass loaded persisted account/payment type/channel and header trigger to the shared provider.
4. Update MSW check/lookup handlers and replace placeholder-only AC-041 assertions with real requests and results. Add focused tests and update directly related frontend documentation.
5. Thorough review for correctness, intent alignment, edge cases and verification gaps; address findings before committing. Do not modify or commit the pre-existing dependency changes without an explicit decision.

## Verification

Vitest + RTL + user-event tests carry `US-008` and the relevant AC IDs:

| AC | Evidence |
|---|---|
| AC-075 | Directory and edit header open the same provider-hosted modal, including loaded channel and preserved edit form state. |
| AC-076 | Escape, backdrop and close restore trigger focus; focus remains trapped and tab order skips read-only Payment Type. |
| AC-077 | Account and RTP are prefilled; account remains editable; payment type is read-only. |
| AC-078 | Amount is blank, dollar-adorned and focused on opening/reopening. |
| AC-079 | Click and Enter post exactly once; pending state covers channel lookup; validate request channel, errors, 401, timeout and stale responses. |
| AC-080 | Actual `allowed: true` response renders accessible green ALLOWED banner with exact server message and disables Check. |
| AC-081 | All five denial codes, including channel/product variants, plus failure-closed errors render accessible DENIED with exact applicable message. |
| AC-082 | Close/reopen preserves directory search/filter/sort/page/scroll and edit unsaved form state; results reset and changed input enables the next check. |

Use MSW for allowed, no entitlement, channel/product ineligibility, per-transaction and daily limits, system error, 400, 401, network error and GET-by-id cases. Test field validation without requests, large/decimal precision, leading zeros, 403/404 fallback, lookup network failure, rapid double submit, close/reopen and late replies. Run `npm run lint`, `npm run typecheck`, `npm test`; require all configured coverage thresholds (currently 80% lines, functions, branches and statements).

For browser verification use a real merged backend and frontend with the Vite proxy; inspect six screenshot states, SSO, 1234 at 5000/15000/25001, 8901 at 100 after channel lookup, 9999 denial, amount-zero no-request behavior, focus return and retained directory state. Capture one request body and response `X-Correlation-Id` without exposing tokens. Ports 8080 and 5173 are currently occupied by existing Java and Node processes; do not terminate or replace them. Verify whether they are the correct responsive processes, and request guidance if they cannot safely be reused or the requested ports cannot be obtained.

## Progress

- [x] Plan approved; preserve dependency changes uncommitted (2026-12-02).
- [x] Create feature branch and implement directory and landed edit-form triggers.
- [x] Review and verify live browser flows using the already-running services; do not restart or reset their data.
- [x] Re-run verification after review fixes.
- [x] Commit only authorized frontend changes with `US-008:` prefix.

Frontend commit: `883b5ba` on `feature/US-008-check-entitlement-modal`. The pre-existing dependency changes remain uncommitted. Final `npm run lint`, `npm run typecheck` and `npm test -- --maxWorkers=2 --minWorkers=1` passed: 80 tests; 89.18% statements and lines, 88.49% branches, and 89.43% functions. The unrestricted test run previously timed out under load, so worker limits were used for the successful runs.

### Browser evidence

The existing service has account 1234's per-transaction limit set to $23,000, not the $25,000 seed; it was preserved at the user's direction. SSO and the selected-row modal were observed, with 1234/RTP prefilled and Amount focused. The displayed modal measured 400 CSS pixels. $5,000 returned ALLOWED / `Transaction entitled`; $15,000 returned the expected daily-limit message; $25,001 returned `Amount 25001.00 exceeds per-transaction limit of 23000.00`. Changing the account to 8901 sent channel `SoftPro` and returned ALLOWED; 9999 fell back to `Qualia Shield` and returned NO_ENTITLEMENT. Zero showed an inline error with no check request. Escape returned focus and preserved the active 1234 search.

One observed request body was `{"accountNumber":"1234","channel":"Qualia Shield","paymentType":"RTP","amount":5000}` and its response header was `X-Correlation-Id: 1e89c325-2a52-4119-a9f6-db37a8a66f80`. Screenshots of the open, allowed and denied states, including close-ups, were displayed in the session.

Review fixed the first floating label being clipped, the dialog's accessible name including the close button, result titles inheriting the wrong text color, and a large-amount case where the shared formatter could otherwise alter cents. Lint, typecheck and tests passed with the user's preserved, uncommitted dependency updates. The baseline committed manifest pins React Hook Form 7.54.2 and Zod 3.24.1 despite its resolver requiring at least 7.55.0 and 3.25.0 respectively; a clean checkout without those updates is therefore not verified to build.
