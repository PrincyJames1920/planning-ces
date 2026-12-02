# EPIC-03 frontend build prompt — US-006 [FE] Create & Edit Entitlement

US-005 [BE] is already merged to backend-ces main (POST / PUT / DELETE on /api/v1/entitlements).
EPIC-01 and EPIC-02 (US-001..US-004) are merged in both code repos. This prompt builds the frontend story, US-006.

```
/bmad-build route: full, review: thorough

Build story US-006 [FE] "Create and edit entitlement form screens"
— story file: _bmad-output/initiative-ces-entitlements/tickets/epic-03-create-and-edit-entitlement/tickets/story-us-006-fe-create-edit-screens.md

- Write ALL code in the sibling repo ../frontend-ces (D:\Data\official\Bank_United\Frontend-ces), on a new branch
  feature/US-006-create-edit-entitlement-forms cut from the latest main, which already contains US-002 and US-004
  (AD-17). Nothing goes into planning-ces except the build plan.
- Use the story file as the spec and read its References: ux/ux-system-ces-entitlements/EXPERIENCE.md
  #entitlement-form (sections 7, 7.1 and 7.2), DESIGN.md sections 2 (tokens), 3.3 Buttons, 3.4 Form Inputs,
  3.5 Product Eligibility Chips and 4 (MUI theme mapping), the arch spine (AD-4, AD-10, section 7 API Endpoints,
  section 8 row 4.4), prds/prd-CES-Entitlements-2026-11-30/prd.md PRD-016..PRD-022, and docs/governance.md
  (UI-01..UI-05, ARCH-10..ARCH-13, TEST-05..TEST-08).
- Same stack and theme as EPIC-01/02: Node.js 22.14 LTS, Vite + React 18 + TypeScript (strict) + MUI v6, versions
  as pinned in spine 5.2. Add no new dependencies unless the plan justifies them. All styling goes through the
  existing theme in src/shared/theme/theme.ts (extend it there if a token is missing). No hard-coded hex values in
  components.

UI DESIGN — match the Figma screenshots exactly:
- ux/screenshots/on click of new entitlement.png       -> Create Entitlement screen (/entitlements/new)
- ux/screenshots/on click of edit icon in the list.png -> Edit Entitlement screen (/entitlements/:id/edit)
  Open both images before planning and reproduce them pixel-close inside the existing AppShell. Don't change
  Sidebar.tsx, TopBar.tsx or BrandWordmark.tsx.
  * Page header: the title "Create Entitlement" / "Edit Entitlement" (bold) on top, with the breadcrumb under it:
    "Entitlements  →  Create Entitlement" / "Entitlements  →  Edit Entitlement" with a grey arrow separator.
    "Entitlements" is a link back to /entitlements.
  * Edit only: the green "Check" button is right-aligned on the breadcrumb row, just above the top-right corner of
    the form card (#0B7A07, white text, shield-check icon, DESIGN.md 3.3 #3). It is absent on Create.
  * One white card with rounded corners on the light grey page background holds the form: a 2-column grid of
    fixed-width fields (about 300px each, left-aligned, not stretched to the card width), each label above its
    field:
      row 1: Client | Account #
      row 2: Channel | Payment Type
      row 3: "Product Eligibility" heading, with the chips "→ RTP-Send" and "← RTP-Receive" under it
      row 4: Per Transaction Limit | Daily Transaction Limit
      row 5: Deployment (left column only)
    Keep the empty space under Deployment that the screenshot shows.
  * Selected chip = filled blue with white text and arrow; unselected chip = white with blue outline, blue text and
    arrow, the same as the screenshot.
  * The action buttons sit OUTSIDE and BELOW the card, right-aligned: grey filled "Cancel", then blue filled
    "Create" / "Save", with the same size as in the screenshot.
  * Take spacing, font sizes, colours, radii and field heights from the screenshots. Where a value can't be read
    from the image, use the DESIGN.md token.
- Where the screenshots and the spec disagree, the SCREENSHOT wins on look and the SPEC wins on behaviour:
  * Per Transaction Limit and Daily Transaction Limit are "$"-prefixed currency TEXT inputs, not dropdowns
    (EXPERIENCE 7.1 #9, "slip resolved"), even though the screenshot shows a chevron on Per Transaction Limit.
  * Payment Type shows "RTP" and is disabled in both modes (EXPERIENCE 7.1 #7, RTP is the only rail).
  * On Edit, Client, Account # and Payment Type are disabled / read-only (AC-056), with the DESIGN.md 3.4 disabled
    style, even though the Edit screenshot draws them as normal fields.
  * The BankUnited logo in the screenshots is NOT used. The sidebar keeps the existing "CES Entitlements"
    wordmark, because DESIGN.md forbids a real bank logo.
  List these and every other deviation from the screenshots in the plan before writing code.

BEHAVIOUR:
- Routes (AD-4): src/app/App.tsx already has /entitlements/new and /entitlements/:id/edit inside ProtectedRoute +
  AppShell, both pointing at PlaceholderView. Replace the two placeholders with the real screens. :id is the slug
  {accountNumber}-{paymentType}, e.g. 1234-RTP. The "+ Create Entitlement" button and the row Edit icon in
  EntitlementsDirectoryView already navigate there; keep that.
- Build the screens in src/features/entitlements/components/EntitlementForm (spine section 8): one form component
  with a create/edit mode prop. Put the API calls in src/features/entitlements/api/entitlementsApi.ts on the
  existing shared/api/httpClient.ts, and the types in entitlement.types.ts. Don't add a second HTTP client.
- The US-005 backend is merged to backend-ces main and runs on http://localhost:8080. Use its real contracts and
  read EntitlementController, application/dto (CreateEntitlementRequest, UpdateEntitlementRequest,
  EntitlementResponse, ClientResponse, DeploymentResponse) and api/advice/GlobalExceptionHandler in
  ../backend-ces/src/main/java/com/bank/ces/entitlements/ to confirm the exact shapes and error codes:
  GET  /api/v1/ref/clients     -> [{clientId, clientName, channels[]}]. Show and send clientName ("Qualia",
       "SoftPro"), not clientId ("qualia"): the "client" field in POST bodies, EntitlementResponse and the user's
       heldClients all hold the client NAME. Client options are limited to clients whose clientName is in
       heldClients. Channel options come from the selected client's channels, and changing the client resets
       Channel.
  GET  /api/v1/ref/deployments -> [{deploymentId, name}], plus a "None" option that is sent as deploymentId: null.
  GET  /api/v1/entitlements/{id} -> EntitlementResponse {id, client, accountNumber, channel, productEligibility[],
       paymentType, perTxnLimit, dailyLimit, deploymentId}. It prefills Edit: show a loading state, and a 404 shows
       a not-found message with a link back to the list.
  POST /api/v1/entitlements    -> body {client, accountNumber, channel, productEligibility[], paymentType: "RTP",
       perTxnLimit, dailyLimit, deploymentId}. Returns 201 with the record.
  PUT  /api/v1/entitlements/{id} -> body has ONLY the mutable fields {channel, productEligibility[], perTxnLimit,
       dailyLimit, deploymentId}. Returns 200 with the record.
  Errors are RFC 9457 ProblemDetail with "code", "errors" (field errors) and "correlationId".
- Field rules (EXPERIENCE 7.1): Client is a dropdown with a "Select" placeholder; Account # takes digits only
  (placeholder "e.g. 1234"); Channel is a dropdown with a "Select" placeholder; product chips are a multi-select
  toggle with at least one required; limits are typed as numbers and shown formatted with 2 decimals (reuse
  shared/utils/formatters.ts) and sent as numbers; Deployment is optional.
- Validation runs on blur and on submit. Show the exact EXPERIENCE 7.2 text in red under the field, with a red
  border:
  required fields; limits > 0 with at most 2 decimals; "Per-transaction limit cannot exceed $25,000";
  "Daily limit must be greater than or equal to per-transaction limit"; "At least one product must be selected".
  Submit stays blocked while there are errors, and the Create/Save button shows a busy state while a request is
  in flight. Map the "errors" of a server 400 VALIDATION_ERROR onto the same fields.
- 409 DUPLICATE_ENTITLEMENT -> warning Alert at the top of the form: "An entitlement already exists for this
  Account and Payment Type." 403 FORBIDDEN_CLIENT and other errors -> error Alert with the server's detail text.
- 201 / 200 -> navigate to /entitlements and show a success toast ("Entitlement created" / "Entitlement saved").
  Reuse the Snackbar already in AppShell.tsx (e.g. via router state) rather than adding a second toast system.
- Cancel and the breadcrumb "Entitlements" link go back to /entitlements without a network request. No delete
  action anywhere (PRD-022).
- The green Check button opens the existing
  src/features/entitlement-check/components/CheckEntitlementModal, prefilled with the record's accountNumber and
  paymentType, exactly as the list's Check icon does. Don't build a second modal.
- Accessibility (UI-01..UI-05): every input has a label, error text is linked with aria-describedby, chips are
  buttons with aria-pressed that toggle on Space/Enter, the tab order runs row by row through the 2-column grid,
  and focus moves to the first invalid field on a failed submit.

TESTS AND DELIVERY:
- Every AC-053..AC-063 of US-006 is proven by a Vitest + React Testing Library test whose name contains the AC id
  (TEST-05, TEST-08). Use MSW for API mocks (add handlers in src/test/handlers.ts), including 201, 200, 400
  VALIDATION_ERROR, 403 FORBIDDEN_CLIENT, 404 and 409 DUPLICATE_ENTITLEMENT, and use
  src/test/renderWithProviders.tsx. Keep all existing US-002 and US-004 tests green. Coverage >= 80% (TEST-07).
- Commits in frontend-ces start with "US-006:" (PR-02).
- Show me the plan, including the screenshot deviation list, and wait for my approval before writing code.
- When done: run npm run lint, npm run typecheck and npm test in frontend-ces, start the backend (backend-ces
  main) on :8080 and npm run dev, then show me at http://localhost:5173 a screenshot of each of these, side by
  side with the matching Figma screenshot:
  1. the Create screen, empty
  2. inline errors for per-txn > 25,000, daily < per-txn, and no product selected
  3. a successful create that returns to /entitlements with the toast and the new row in the list
  4. the same account + RTP created again, showing the duplicate banner
  5. the Edit screen opened from the list's Edit icon, with locked Client / Account # / Payment Type and the green
     Check button
  6. the Check button opening the check modal prefilled
  7. a successful Save with the updated limits visible in the list
  8. Cancel back to /entitlements
```
