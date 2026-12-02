---
title: 'US-006 [FE] Create and edit entitlement form screens'
type: feature
ticket: 2
created: '2026-12-02'
status: in-progress
baseline_revision: 'db530373590428cacaf69648079712e27e9f5a54'
route: full
route_source: pinned
risk: medium
review: thorough
review_source: pinned
lenses_ran: []
review_loop_iteration: 0
context:
  - ux/ux-system-ces-entitlements/EXPERIENCE.md#entitlement-form
  - ux/ux-system-ces-entitlements/DESIGN.md
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md#section-7
  - prds/prd-CES-Entitlements-2026-11-30/prd.md#PRD-016
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The CES Entitlements frontend has two placeholder routes (`/entitlements/new` and `/entitlements/:id/edit`) that need fully-functional Create and Edit forms to let operations specialists configure entitlement limits, channels, and product eligibility with comprehensive validation, field locking on edit, and duplicate handling.

**Approach:** Build a single reusable `EntitlementForm` component with mode-aware UI/behavior (Create vs. Edit), integrate with the backend REST API, implement inline validation per EXPERIENCE.md 7.2, wire Check action modal on Edit, and prove all 11 acceptance criteria (AC-053..AC-063) with 80%+ test coverage.

## Boundaries & Constraints

**Always:**
- Routes & navigation must match EXPERIENCE.md section 7 exactly (breadcrumb, page title, action buttons).
- **Create Mode:** Lock Client (editable dropdown), Account # (editable, digits only), **Payment Type LOCKED to "RTP" (disabled in both modes, not editable Create or Edit)**.
- **Edit Mode:** Lock Client, Account #, Payment Type all disabled using DESIGN.md 3.4 disabled styling (#F1F5F9 bg, #64748B text, cursor not-allowed).
- Product Eligibility chips require at least one selection; validation must run on blur and submit.
- Currency limits formatted with 2 decimals (e.g. "$25,000.00"); validation: must be > 0.00, at most 2 decimals; Per Transaction Limit capped at $25,000; Daily ≥ Per Transaction.
- Exact validation error copy per EXPERIENCE.md 7.2:
  - "Per-transaction limit cannot exceed $25,000"
  - "Daily limit must be greater than or equal to per-transaction limit"
  - "At least one product must be selected"
- Backend error codes must map to field errors (400 VALIDATION_ERROR with `errors: [{field, message}]`) and conflict handling (409 DUPLICATE_ENTITLEMENT).
- Edit form must exclude locked fields (Client, Account #, Payment Type, Deployment immutable on edit?) from PUT request payload.
- All existing US-002, US-004 tests must remain green.
- No new npm dependencies (React Hook Form + Zod already installed).

**Never:**
- Do not modify Sidebar.tsx, TopBar.tsx, BrandWordmark.tsx, AppShell.tsx internal structure (only use router state for toast).
- Do not add a second HTTP client; reuse src/shared/api/httpClient.ts.
- Do not hard-code colors; all styling via theme tokens (src/shared/theme/theme.ts).
- Do not expose entitlement deletion anywhere (PRD-022).
- Do not build a second Check modal; reuse existing CheckEntitlementModal component.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| **Create: Load empty form** | Navigate to `/entitlements/new` | Breadcrumb "Entitlements › Create Entitlement", title "Create Entitlement", empty fields (Client default "Select"), no Check button, action buttons: "Cancel" + "Create" | N/A |
| **Create: Valid submission** | All fields valid, click "Create" | POST /api/v1/entitlements succeeds (201), navigate to /entitlements, success toast "Entitlement created", new row appears in list | N/A |
| **Create: Duplicate Account+RTP** | Resubmit existing account & RTP pair | POST returns 409 DUPLICATE_ENTITLEMENT, warning banner appears: "An entitlement already exists for this Account and Payment Type." | 409 Conflict → banner, stay on form |
| **Create: Validation error (limits)** | Per-txn > $25k, daily < per-txn | On blur or submit: red error text under field, field border red (#B91C1C), submit button disabled | 400 VALIDATION_ERROR → map to fields, red highlights |
| **Create: Validation error (no product)** | No product chip selected, click "Create" | Red text under chips: "At least one product must be selected", submit blocked | On-submit check, red text |
| **Edit: Load prefilled form** | Navigate to `/entitlements/1234-RTP/edit`, backend returns record | Breadcrumb "Entitlements › Edit Entitlement", title "Edit Entitlement", Client/Account#/PaymentType disabled (grey bg), green "Check" button top-right, Channel/Product/Limits editable, action buttons: "Cancel" + "Save" | GET /api/v1/entitlements/{id}: 200 → prefill; 404 → "not found" message + link to list |
| **Edit: Modify & save** | Edit Daily limit to $500k, click "Save" | PUT /api/v1/entitlements/{id} succeeds (200), navigate to /entitlements, success toast "Entitlement saved", row in list shows new value | N/A |
| **Edit: Check button click** | Click green "Check" button on Edit form | CheckEntitlementModal opens, prefilled with current Account# and PaymentType, focus on Amount field | Modal mounts; existing CheckEntitlementModal reused |
| **Cancel** | Either mode, click "Cancel" or breadcrumb "Entitlements" link | Navigate to /entitlements without network request (no form submission) | N/A |
| **Server error (400 non-validation)** | Backend returns 400 VALIDATION_ERROR with invalid structure | Display error Alert with detail text from server response | 400 → error Alert (red), stay on form |
| **Server error (403 FORBIDDEN_CLIENT)** | Backend returns 403 not in held clients | Error Alert at top: server detail text | 403 → error Alert (red), stay on form |

</frozen-after-approval>

## Code Map

**Key paths to touch or reference:**

- **Routes & Layout:** `src/app/App.tsx` — Replace PlaceholderView for `/entitlements/new` and `/entitlements/:id/edit` routes with real screen components (create a wrapper or route both to `EntitlementForm` with mode prop).
- **Form Component:** `src/features/entitlements/components/EntitlementForm.tsx` — Main form UI with mode (create/edit), field locking, chips, inline validation, action buttons.
- **API Integration:** `src/features/entitlements/api/entitlementsApi.ts` — HTTP calls via `src/shared/api/httpClient.ts`:
  - `GET /api/v1/ref/clients` → returns `{clientId?, clientName, channels: []}` (confirm field names from backend DTO)
  - `GET /api/v1/ref/deployments` → returns `{deploymentId, name}[]` plus "None" synthetic option (null value)
  - `GET /api/v1/entitlements/{id}` → returns EntitlementResponse (id, client, accountNumber, channel, productEligibility[], paymentType, perTxnLimit, dailyLimit, deploymentId)
  - `POST /api/v1/entitlements` → body {client, accountNumber, channel, productEligibility[], paymentType: "RTP", perTxnLimit, dailyLimit, deploymentId}; returns 201 with record
  - `PUT /api/v1/entitlements/{id}` → body {channel, productEligibility[], perTxnLimit, dailyLimit, deploymentId} **only** (immutable fields excluded); returns 200 with record
- **Types:** `src/features/entitlements/api/entitlement.types.ts` — Exact DTO shapes from backend Java DTOs (CreateEntitlementRequest, UpdateEntitlementRequest, EntitlementResponse, ClientResponse, DeploymentResponse); confirm client field name and productEligibility type.
- **Shared Utils:** `src/shared/utils/formatters.ts` — Reuse `formatCurrency()` for currency display; validate that it outputs "$X,XXX.XX" format with 2 decimals.
- **Testing:** `src/test/renderWithProviders.tsx`, `src/test/handlers.ts` — MSW mocks for all 5 API endpoints; test file: `src/features/entitlements/components/EntitlementForm.test.tsx`.
- **UI Theme:** `src/shared/theme/theme.ts` — Confirm all required tokens exist (primary #006EA8, hover #004F7A, check green #0B7A07, error #B91C1C, disabled #F1F5F9, borders #CBD5E1, etc.); extend if missing per DESIGN.md 2.1–2.5.
- **CheckEntitlementModal:** `src/features/entitlement-check/components/CheckEntitlementModal.tsx` — Already exists; reuse as-is from Edit screen's Check button.
- **AppShell toast:** `src/shared/components/AppShell.tsx` — Verify that it reads `location.state.toast` and displays success Snackbar; if not implemented, add route-state toast handling so navigate('/entitlements', { state: { toast: 'Entitlement created' } }) displays the message.
- **Screenshots reference:** `ux/screenshots/on click of new entitlement.png`, `ux/screenshots/on click of edit icon in the list.png` — Pixel-close layout matching.

**What not to change:**
- `src/shared/components/AppShell.tsx` structure (only extend to handle route state toast if needed).
- Existing US-002/US-004 component tree.
- HTTP client implementation or authentication flow.

## Tasks & Acceptance

**Execution:**

1. **`src/features/entitlements/api/entitlement.types.ts`** -- Define TypeScript interfaces for CreateEntitlementRequest, UpdateEntitlementRequest, EntitlementResponse, ClientResponse, DeploymentResponse with exact field names from backend Java DTOs (verify: does client field take clientId string or clientName string? is productEligibility a string[] or object[]?). UpdateEntitlementRequest must have ONLY mutable fields: {channel, productEligibility[], perTxnLimit, dailyLimit, deploymentId}. -- Ensures type safety and documents immutable-field exclusion rule.

2. **`src/app/App.tsx`** -- Wire `/entitlements/new` to EntitlementForm mode="create" and `/entitlements/:id/edit` to EntitlementForm mode="edit" slug={id}. -- Enables both routes to load the form in correct mode.

3. **`src/features/entitlements/api/entitlementsApi.ts`** -- Implement getClients(), getDeployments(), getEntitlementById(id), createEntitlement(data), updateEntitlement(id, data) with:
   - Base URL `/api/v1` prefix on all paths
   - Error mapping: 400 VALIDATION_ERROR with field array → map to Zod form state via `setError(field, {message})`; 409 DUPLICATE_ENTITLEMENT → code/detail for banner; 403/404/5xx → Alert detail text
   - Payload validation: updateEntitlement omits Client, Account #, Payment Type (immutable fields excluded from PUT body)
   -- Centralizes backend contract, ensures immutable fields never leak into update requests, standardizes error handling.

4. **`src/features/entitlements/components/EntitlementForm.tsx`** -- Build form component with React Hook Form + Zod validation:
   - (a) Mode-aware rendering: Create = all fields editable; Edit = Client, Account#, PaymentType disabled (#F1F5F9 bg), plus green Check button top-right
   - (b) Payment Type ALWAYS disabled (dropdown reads "RTP", not editable, not sent in PUT)
   - (c) Product Eligibility chips as multi-select buttons with aria-pressed
   - (c) Currency inputs $ prefix, formatted 2 decimals, validation: > 0.00, ≤ 2 decimals, per-txn ≤ $25,000, daily ≥ per-txn with EXACT error copy per EXPERIENCE.md 7.2
   - (d) Inline error text (red border + red 12px text #B91C1C below field); error tied to input via aria-describedby
   - (e) Duplicate 409 banner: "An entitlement already exists for this Account and Payment Type." (red bg #FEF2F2, red border #FECACA)
   - (f) Server error Alert (red bg) with detail text from 400/403/404/5xx responses
   - (g) Loading state on submit button (disabled + spinner/text "Creating..." / "Saving...")
   - (h) Cancel navigation to /entitlements without submit; breadcrumb "Entitlements" link also navigates without submit
   - (i) Pre-fetch ref data (clients, deployments) on mount; on Edit, fetch and prefill EntitlementResponse by id on route param change
   - (j) Tab order: breadcrumb → fields row-by-row left-to-right → buttons; on failed submit, focus first invalid field
   -- Implements all AC-053..AC-063 UX and all EXPERIENCE.md 7.1-7.2 validation rules; ensures immutables stay locked.

5. **`src/features/entitlements/components/EntitlementForm.test.tsx`** -- MSW mock handlers for 5 API calls; write tests proving:
   - AC-053: Create form empty + correct breadcrumb/title/buttons (no Check button)
   - AC-054: Edit form + correct breadcrumb/title/buttons
   - AC-055: Green Check button on Edit only
   - AC-056: Client/Account#/PaymentType disabled on Edit (verify disabled attr and grey bg)
   - AC-057: Product chips with arrows, min 1 required
   - AC-058: Limit labels exact, $ prefix, 2 decimals
   - AC-059: Deployment dropdown + "None" option
   - AC-060: Per-txn > $25k → error text exact "Per-transaction limit cannot exceed $25,000", red border, submit blocked; daily < per-txn → error text exact, submit blocked; no product → "At least one product must be selected", submit blocked
   - AC-061: 409 DUPLICATE → banner text exact: "An entitlement already exists for this Account and Payment Type."
   - AC-062: 201/200 success → redirect /entitlements + toast visible + new/updated row in list
   - AC-063: Cancel button and breadcrumb link → navigate /entitlements without POST/PUT request
   - Error paths: 400 VALIDATION_ERROR field array → mapped to fields; 403 FORBIDDEN_CLIENT → Alert with detail; 404 → "not found"; 500 → generic error
   - Validation edge cases: > 0 check, 2-decimal check, required fields
   - Coverage ≥80% for EntitlementForm and entitlementsApi
   -- Each test name includes AC id; cover all 11 ACs, all error paths, validation boundaries.

6. **`src/shared/theme/theme.ts`** -- Verify all required tokens exist per DESIGN.md 2.1–2.5 (primary #006EA8, hover #004F7A, check green #0B7A07, error #B91C1C, disabled #F1F5F9, borders #CBD5E1, etc.); add any missing. -- Ensures theme completeness.

7. **`src/shared/components/AppShell.tsx`** (if needed) -- Verify that it reads `location.state.toast` from react-router and displays success Snackbar with the message. If not implemented, add:
   ```tsx
   const location = useLocation();
   const toastMessage = (location.state as any)?.toast;
   useEffect(() => {
     if (toastMessage) setSnackbar({ open: true, message: toastMessage, ... });
   }, [toastMessage]);
   ```
   -- Enables form success messages to surface via router navigation state without duplicate toast system.

8. **`src/test/handlers.ts`** -- Add MSW request handlers for all 5 API endpoints:
   - GET /api/v1/ref/clients → 200 with ClientResponse[] (verify field names: clientId? clientName? channels[]?)
   - GET /api/v1/ref/deployments → 200 with DeploymentResponse[]
   - GET /api/v1/entitlements/{id} → 200 with EntitlementResponse; 404 "not found" on unknown id
   - POST /api/v1/entitlements → 201 on success; 400 VALIDATION_ERROR with field array; 409 DUPLICATE_ENTITLEMENT on account+RTP conflict
   - PUT /api/v1/entitlements/{id} → 200 on success; 400/403/5xx variants; return updated record matching input changes
   -- Enables offline testing of all success and error flows.

**Acceptance Criteria:**

- Given AC-053: Navigate to `/entitlements/new`, when page loads, then breadcrumb "Entitlements › Create Entitlement", title "Create Entitlement", buttons "Cancel" and "Create" present (no Check button).
- Given AC-054: Navigate to `/entitlements/{accountNumber}-{paymentType}/edit`, when page loads, then breadcrumb "Entitlements › Edit Entitlement", title "Edit Entitlement", buttons "Cancel" and "Save" present.
- Given AC-055: Edit screen header area, when rendering, then green "Check" button top-right; Create screen has no Check button.
- Given AC-056: Edit Entitlement form with existing record loaded, when displayed, then Client, Account #, Payment Type are read-only/disabled (DESIGN.md 3.4 disabled styling).
- Given AC-057: Product Eligibility selector, when user selects options, then chips render with direction arrows (→ RTP-Send, ← RTP-Receive) matching UX spec.
- Given AC-058: Limit inputs on form, when rendered, then exact labels "Per Transaction Limit" and "Daily Transaction Limit", $-prefixed currency inputs, formatted decimals.
- Given AC-059: Deployment selector, when user clicks, then list includes deployments + "None" option (persists as null in backend).
- Given AC-060: Mandatory fields or violating limits (daily < per-txn, per-txn > $25k), when user submits or blurs, then inline red error message below field, red border, submission blocked.
- Given AC-061: Create submission returning 409 Conflict, when API response received, then warning alert banner top-of-form: "An entitlement already exists for this Account and Payment Type."
- Given AC-062: Valid form data Create/Save, when API returns 201/200, then redirect to `/entitlements`, success toast confirms record saved.
- Given AC-063: Create or Edit form, when user clicks "Cancel" or breadcrumb "Entitlements" link, then navigate to `/entitlements` without network request.

## Implementation Notes

### Current corrective pass: create-then-edit client/channel hydration (2026-12-02)

The original screen implementation is already delivered. Execute ONLY this corrective pass; the remaining original tasks and design notes below are historical context, not instructions to rebuild or change unrelated behavior.

Verified root cause:
- Frontend `src/features/entitlements/components/EntitlementForm.tsx` uses client IDs as Select values and sends `data.client` unchanged on POST.
- Backend `application/service/CreateEntitlementUseCase.java` authorizes client names case-insensitively and persists `request.client()` unchanged. `application/dto/EntitlementResponse.java` documents `client` as the owning client name and returns the stored value unchanged.
- Edit matches only `clientName === entitlement.client`, sets unmatched clients to an empty string, and consequently has no Channel options. Existing seeded names work; newly persisted lowercase IDs do not.
- Existing form tests render Edit without a matching route parameter and never prove create-then-edit hydration.

Corrective tasks (all application changes stay in the sibling Frontend-ces repository):
1. In `src/features/entitlements/components/EntitlementForm.tsx`, preserve internal Select IDs but send the selected reference client's canonical name in Create. Resolve Edit client by exact ID or case-insensitive name (including case-insensitive ID when necessary) so records created by the old UI work too. An unresolved client must surface an explicit loading/submission error, not silently become an empty value or send an invalid identifier. Restore the stable React Hook Form `reset` dependency instead of suppressing exhaustive-deps; do not attribute this bug to reset timing or deployment null values. Do not modify unrelated styling, toast, validation, backend or shared HTTP behavior.
2. In `src/features/entitlements/types/entitlement.types.ts`, document the client-name request/response invariant; adjust types only if needed for this fix. Update directly related API documentation if warranted.
3. Add focused regression cases in the existing `EntitlementForm.test.tsx`, using MSW and `src/test/renderWithProviders.tsx` with real Routes and :id parameters. Drive valid Create submissions for both Qualia and SoftPro, assert POST has the canonical name, then fetch the persisted response and navigate to Edit (preferably through the directory Edit action) and assert visible Client and Channel values plus locked Client/Account/Payment Type. Include legacy ID-valued and case-varied names and a clearly surfaced unmatched-client error. Verify channel options remain available/editable and PUT continues omitting immutable fields. Tests must exercise user-visible values, not merely headings/button labels, and names must include AC-054, AC-056 or AC-062 as appropriate.
4. Keep mock persistence faithful to the backend: POST stores the submitted client unchanged. Do not normalize mocks to hide the defect. Avoid changing global seeded fixtures (accounts 7777/8765 previously introduced multiple em-dashes and broke a directory assertion); use test-local response overrides where practical. Fix directly coupled fixture/test failures only, not unrelated existing issues.
5. Run targeted form regressions first without global coverage, then `npm run lint`, `npm run typecheck`, and `npm test` in Frontend-ces. On shared-host timeout contention, rerun with one Vitest worker rather than weakening assertions, timeouts or coverage thresholds. Report exact exit status and coverage; never call a failed coverage command successful. No commit or push unless requested.

Success signal: a valid UI-created record persists the canonical client name, and both new and already-created legacy records visibly prefill Client and Channel on their real Edit routes, proven by regression tests.

## Plan Change Log

*Empty until step-04 review loopback.*

## Review Triage Log

*Empty until first review pass.*

## Design Notes

**Form Layout & 2-Column Grid:**
- Use MUI `Grid` container with 2 equal columns (300px each, left-aligned on card, not stretched).
- Row 1: Client | Account #
- Row 2: Channel | Payment Type
- Row 3: Product Eligibility heading + chips (full width)
- Row 4: Per Transaction Limit | Daily Transaction Limit
- Row 5: Deployment (left column only, leave right empty per screenshot)
- Card: white background, rounded corners (12px per DESIGN.md 2.4), **16px padding** (per DESIGN.md 2.3 card-body spacing), centered on light grey page background (#F2F6FA).
- Breadcrumb row: Light grey background, 12px text, with "Entitlements" link navigating to /entitlements without submit.

**Field Locking Strategy (Both Create & Edit):**
- **Payment Type:** ALWAYS disabled (shows "RTP", not in form state sent to backend, neither POST nor PUT).
- **Create mode:** Client, Account # fully editable.
- **Edit mode:** Client, Account # ALSO disabled (not just Payment Type); set `disabled={true}` on all three inputs.
- Disabled styling per DESIGN.md 3.4: background #F1F5F9, border #E2E8F0, text #64748B, cursor `not-allowed`.
- Use conditional `defaultValue` from API prefetch on edit mount.
- PUT payload excludes all three locked fields (backend also rejects them per EXPERIENCE decision).

**Validation & Error Text:**
- Use Zod schema with custom refinements for multi-field rules (daily ≥ per-txn, per-txn ≤ 25000, limits > 0, 2 decimals max).
- On blur: Validate single field, show inline error if touched.
- On submit: Validate all, focus first invalid field (accessibility), block submit button.
- Error text: exactly per EXPERIENCE.md 7.2:
  - "Per-transaction limit cannot exceed $25,000"
  - "Daily limit must be greater than or equal to per-transaction limit"
  - "At least one product must be selected"
  - Required fields: "[fieldName] is required"
- Error text color: #B91C1C (DESIGN.md 2.1); input border: 1px solid #B91C1C on error; helper text `<FormHelperText>` with `aria-describedby` linking error message to input.

**Server Error Mapping:**
- 400 VALIDATION_ERROR with `errors: [{field, message}, ...]` → map each to Zod form state via `setError(field, {message})`.
- 409 DUPLICATE_ENTITLEMENT → show Alert component (red bg #FEF2F2, red border #FECACA, text #B91C1C, 12px) below breadcrumb: "An entitlement already exists for this Account and Payment Type."
- 403 FORBIDDEN_CLIENT or other 4xx → Alert with server `detail` text.
- 500+ → Alert with generic "System error" message.
- Alerts: dismissible (X button), auto-clear on form reset or successful re-submit.

**Check Button (Edit Mode Only):**
- Position: top-right of breadcrumb row, above form card, same line as page title.
- Style: `#0B7A07` (check green), white text, shield-check icon, height 32px, padding `6px 14px`, border-radius 6px.
- Action: `onClick={() => setCheckModalOpen(true)}` with pre-filled Account# and PaymentType from form state values.
- Reuse existing `CheckEntitlementModal` component (no changes to it).

**Toast Notification (Success Path):**
- After successful POST 201 / PUT 200: `navigate('/entitlements', { state: { toast: 'Entitlement created' } })` or `'Entitlement saved'`.
- AppShell reads `location.state.toast` and displays Snackbar (green bg, auto-dismiss 5s, dismissible).
- No second toast system needed; reuse existing AppShell notification infrastructure.

**Accessibility (UI-01..UI-05):**
- Every input has `<label>` with `htmlFor` linking to input id; labels visible (not placeholder-only).
- Error text `aria-describedby={errorId}` on input.
- Product Eligibility chips are `<button>` elements with `aria-pressed={selected}` toggled by Space/Enter.
- Tab order: breadcrumb link → Client → Account# → Channel → PaymentType → Product chips → Per-Txn → Daily → Deployment → Check (edit only) → Cancel → Create/Save.
- On failed submit, `useEffect` calls `firstInvalidInput?.focus()` after validation completes.

**Styling & Theme Integration:**
- All colors from theme tokens (no hard-coded hex values in components).
- Form container: MUI `Paper` or Card component with 12px border-radius, 1px border #E2E8F0.
- Input fields: MUI `TextField` with variant="outlined", 38px height, controlled via React Hook Form `register`.
- Buttons: MUI `Button` with variant="contained"/"outlined"; primary blue #006EA8, secondary grey #CBD5E1.
- Currency inputs: use `<TextField type="number" inputProps={{ step: "0.01" }}` with leading `$` via `startAdornment`.
- Chips: MUI `Chip` or custom `<button>` elements with toggle styling (selected: #E0F2FE bg + #006EA8 border, unselected: white bg + #CBD5E1 border).

## Verification

**Commands:**
- `npm run lint` -- Expects 0 errors, 0 warnings.
- `npm run typecheck` -- Expects strict TypeScript with no errors.
- `npm test` -- Expects all tests green, coverage ≥80% for EntitlementForm and entitlementsApi.

**Manual checks (after all code):**
1. Start backend: `cd ../backend-ces && npm run dev` (or equivalent) on port 8080.
2. Start frontend: `npm run dev` (Vite on 5173).
3. Navigate `/entitlements/new` → empty Create form loads, breadcrumb correct, no Check button, action buttons present.
4. Submit valid form → 201 success, redirect to list, success toast visible, new row in table.
5. Create duplicate → 409 conflict, warning banner appears.
6. Navigate Edit from list → Edit form loads, Client/Account#/Payment Type disabled, green Check button top-right, pre-filled data visible.
7. Click Check button → CheckEntitlementModal opens, prefilled with account & payment type.
8. Edit limits, click Save → 200 success, redirect to list, success toast visible, updated values in list.
9. Click Cancel → Navigate to list without submit (no POST/PUT request in network tab).
10. Test validation: Try Per-Txn > $25k, Daily < Per-Txn, no product selected → errors appear inline, submit blocked.
