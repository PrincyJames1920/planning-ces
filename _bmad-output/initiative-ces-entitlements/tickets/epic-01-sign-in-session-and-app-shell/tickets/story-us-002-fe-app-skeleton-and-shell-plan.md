---
title: 'US-002 [FE]: App skeleton, MUI theme from DESIGN.md, login + sign-in progress states, route guard, app shell'
type: feature
ticket: '2'
created: '2026-12-01'
status: built
baseline_revision: 'fde410d8e57f01799cf0f2ab8bbaf5672699f2b0'
route: full
route_source: pinned
risk: medium
review: thorough
review_source: pinned
lenses_ran:
  - blind-hunter
  - edge-case-hunter
  - verification-gap
  - intent-alignment
review_loop_iteration: 0
context:
  - ux/ux-system-ces-entitlements/DESIGN.md
  - ux/ux-system-ces-entitlements/EXPERIENCE.md
  - architecture/arch-spine-ces-entitlements/arch-spine-ces-entitlements.md
  - docs/governance.md
  - _bmad-output/initiative-ces-entitlements/tickets/epic-01-sign-in-session-and-app-shell/tickets/story-us-002-fe-app-skeleton-and-shell.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The frontend repository (`../frontend-ces`, `ces-entitlements-ui`) is an empty placeholder with only `README.md`, lacking the React 18 / TypeScript / Vite / MUI v6 foundation, centralized HTTP client, two-panel login & progress states, session route guard, and persistent desktop app shell.

**Approach:** Bootstrap `ces-entitlements-ui` in `../frontend-ces` on branch `feature/US-002-app-skeleton-login-shell` using Node 22.14 LTS, pinned spine 5.2 dependencies, `DESIGN.md` MUI v6 theme, `httpClient.ts` with Vite `/api` -> `http://localhost:8080` proxy, `AuthProvider` (`sessionStorage` token), `LoginView` (`#login` + `#sign-in-progress` `PRD-035`), `ProtectedRoute`, `AppShell` (`AD-15`), and Vitest + RTL + MSW tests covering `AC-011`..`AC-022` at >= 80% coverage.

## Boundaries & Constraints

**Always:**
- All frontend code, `package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig.json`, `eslint.config.js`, and `README.md` live in `../frontend-ces` on branch `feature/US-002-app-skeleton-login-shell`; commits start with `US-002:`.
- Node.js `22.14` LTS (recorded in `../frontend-ces/README.md`); pinned spine 5.2 versions: React `18.3.1`, TypeScript `5.7.3` (`"strict": true`), Vite `6.0.7`, React Router DOM `6.28.2`, TanStack React Query `5.64.1`, React Hook Form `7.54.2`, Zod `3.24.1`, MUI `6.4.2` (`@emotion/react` `11.14.0`, `@emotion/styled` `11.14.0`), Vitest `3.0.8` + `@vitest/coverage-v8` `3.0.8`, Testing Library `16.2.0`, User Event `14.6.0`, MSW `2.7.3`, ESLint `9.19.0`, `typescript-eslint` `8.21.0`, `eslint-plugin-react-hooks` `5.1.0`, `eslint-plugin-jsx-a11y` `6.10.2`, Prettier `3.4.2`.
- Feature-sliced layout (`ARCH-10`..`ARCH-13`): functional components & hooks only; no Redux; no `fetch`/`axios` in JSX components; all API calls go through `src/shared/api/httpClient.ts` and `src/features/auth/api/authApi.ts`.
- MUI theme generated from `DESIGN.md` tokens; brand is `"CES Entitlements"` text wordmark + inline SVG emblem in `#006EA8` (no bank logo).
- Accessibility (`UI-01`, `UI-02`): proper labels, `aria-describedby` on field errors, visible focus, keyboard tab order (`SSO -> Username -> Password -> eye toggle -> Sign In -> Forgot Password?`), `role="status"` / `aria-live="polite"` on sign-in progress states.
- Every `AC-011`..`AC-022` proven by a Vitest + RTL test whose name contains the AC id (`TEST-05`, `TEST-08`), using MSW for API mocks, with >= 80% coverage (`TEST-07`).

**Never:**
- No `frontend/` folder inside `planning-ces`.
- Do not implement Entitlements directory table/filters/sorting (`EPIC-02`), Create/Edit Entitlement forms or Check modal (`EPIC-03`), or Audit & Reports dashboard (`EPIC-04`) — render minimal placeholder route views inside `AppShell` for `/entitlements`, `/entitlements/new`, `/entitlements/:id/edit`, and `/reports`.
- No mobile responsive drawer (desktop $1280 \times 720$+ only).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| AC-011 Login view | Unauthenticated visit to `/login` | Two-panel card: left has `"CES Entitlements"`, `"Sign in with your Corporate Account"`, SSO button, `"OR"`, inputs, `"Authorized bank users only; Activity is logged"`; right has `"Secure access for a better Experience"` | N/A |
| AC-012 SSO sign-in | Click `"Sign in with corporate SSO"` | Calls `POST /api/v1/auth/sso`, enters Authenticating state | On network/5xx error, returns to form with inline alert |
| AC-013 Admin login & eye | Enter credentials, toggle eye icon, submit | Eye toggles `password`/`text`; valid submit calls `POST /api/v1/auth/login` -> progress states | `401` renders `"Invalid username or password"` above username without navigating |
| AC-014 Forgot password | Click `"Forgot Password?"` below `"Sign In"` | Renders inline `"Please contact your system administrator."` | No modal or navigation |
| AC-015 Fallback disabled | `GET /api/v1/auth/config` returns `adminFallbackEnabled: false` | Unmounts `"OR"` divider, Username, Password, `"Sign In"`, `"Forgot Password?"` | N/A |
| AC-016 / AC-017 Progress | In-flight auth -> HTTP 200 `{token, user}` | `"Authenticating..."` + `"Verifying your organization account"` (>= 600ms) -> green tick `"You are successfully logged in..."` + `"Redirecting to Entitlements..."` (~800ms) -> `/entitlements` | On failure, skips success state and shows form error |
| AC-018 Route guard | No token in `sessionStorage`, visit protected routes | Immediately redirects to `/login`; valid session on `/login` redirects to `/entitlements` | `401` on authenticated API calls clears session & redirects to `/login` |
| AC-019 / AC-020 Sidebar | Authenticated view | 240px `#EDF9FF` Drawer: `"CES Entitlements"` home link, `"Entitlements"` (active `/entitlements*`), `"Audit & Reports"` (active `/reports`), disabled `"Workflow (V2)"` (`not-allowed`, no toast/nav) | N/A |
| AC-021 / AC-022 Top bar | Click/Enter `"Search..."` or bell; click user menu -> `"Sign out"` | Search/bell show `"Coming soon"` snackbar; Sign out calls `POST /api/v1/auth/logout`, clears `sessionStorage`, redirects to `/login` | Logout clears local session even if request fails |

</frozen-after-approval>

## Code Map

- `../frontend-ces/package.json`, `tsconfig.json`, `vite.config.ts`, `eslint.config.js`, `.prettierrc`, `index.html`, `README.md` -- Vite 6 + React 18 + strict TS + ESLint/Prettier + Vitest + `/api` proxy to `http://localhost:8080`
- `../frontend-ces/src/shared/theme/theme.ts` -- `cesTheme` generated 1:1 from `DESIGN.md` section 4 tokens
- `../frontend-ces/src/shared/api/httpClient.ts` -- Centralized `fetch` wrapper attaching `Authorization: Bearer <token>`, parsing RFC 9457 `ProblemDetail`, and handling `401` session clear/redirect
- `../frontend-ces/src/shared/components/BrandWordmark.tsx` -- `"CES Entitlements"` wordmark with inline `#006EA8` bank/shield SVG
- `../frontend-ces/src/shared/components/layout/AppShell.tsx`, `Sidebar.tsx`, `TopBar.tsx` -- Persistent 240px left Drawer + 64px TopBar + `"Coming soon"` Snackbar + user dropdown
- `../frontend-ces/src/features/auth/types/auth.types.ts` -- `UserProfile`, `AuthResult`, `LoginConfigResponse`, `ProblemDetailError` matching backend `AuthController`
- `../frontend-ces/src/features/auth/api/authApi.ts` -- `signInSso`, `signInAdmin`, `signOut`, `getCurrentUser`, `getLoginConfig`
- `../frontend-ces/src/features/auth/context/AuthContext.tsx` -- Session state in `sessionStorage` + `/api/v1/auth/me` hydration on reload
- `../frontend-ces/src/features/auth/components/LoginView.tsx`, `LoginForm.tsx`, `SignInProgress.tsx`, `ProtectedRoute.tsx` -- Two-panel login, RHF+Zod validation, deterministic `PRD-035` progress states, route guard
- `../frontend-ces/src/app/App.tsx`, `src/main.tsx` -- `ThemeProvider`, `QueryClientProvider`, `AuthProvider`, React Router routes (`/login`, `/entitlements`, `/entitlements/new`, `/entitlements/:id/edit`, `/reports`)
- `../frontend-ces/src/test/` & feature `*.test.tsx` -- MSW server/handlers, `LoginView.test.tsx`, `AppShell.test.tsx`, `ProtectedRoute.test.tsx`, `httpClient.test.ts`

## Tasks & Acceptance

**Execution:**
- [x] `../frontend-ces/` (git + npm) -- Initialize `package.json`, `tsconfig.json` (`strict: true`), `vite.config.ts` (proxy `/api` -> `http://localhost:8080`, Vitest v8 coverage >= 80%), `eslint.config.js`, `.prettierrc`, `index.html`, `README.md`, and run `npm install` -- Establishes Node 22.14 LTS + Vite 6 + React 18 build and lint/test rails (`STACK-03`, `CODE-02`, `AD-12`).
- [x] `../frontend-ces/src/shared/theme/theme.ts` & `BrandWordmark.tsx` -- Generate `cesTheme` from `DESIGN.md` tokens and create `"CES Entitlements"` wordmark component -- Satisfies `AD-13` and `UI-01`..`UI-04`.
- [x] `../frontend-ces/src/shared/api/httpClient.ts` & `src/features/auth/{types,api,context}/` -- Implement `httpClient`, `authApi`, and `AuthContext` (`sessionStorage` persistence + reload `/me` validation) -- Satisfies `ARCH-12`, `ARCH-13`, `AD-9`, `SEC-03`.
- [x] `../frontend-ces/src/features/auth/components/` -- Implement `LoginView`, `LoginForm` (SSO, RHF+Zod admin fallback, eye toggle, `"Forgot Password?"`, config toggle), `SignInProgress` (>= 600ms spinner + ~800ms tick), and `ProtectedRoute` -- Proves `AC-011`..`AC-018` (`PRD-035`, `AD-16`).
- [x] `../frontend-ces/src/shared/components/layout/` & `src/app/` -- Implement `AppShell`, `Sidebar`, `TopBar`, and `App.tsx` routes with placeholder views for `/entitlements*` and `/reports` -- Proves `AC-019`..`AC-022` (`AD-15`, `PRD-037`).
- [x] `../frontend-ces/src/**/*.test.tsx` -- Add MSW handlers and Vitest + RTL tests covering `AC-011`..`AC-022` (`TEST-05`, `TEST-08`) with >= 80% coverage (`TEST-07`) -- Verifies all ACs and edge cases.

**Acceptance Criteria:**
- Given `../frontend-ces` on branch `feature/US-002-app-skeleton-login-shell`, when `npm run lint`, `npm run typecheck`, and `npm test` run, then all pass with zero errors and >= 80% coverage.
- Given the backend running on `:8080` and `npm run dev` on `:5173`, a browser at `http://localhost:5173` renders `/login`, signs in via SSO through progress states to `AppShell` at `/entitlements`, displays `"Invalid username or password"` on bad admin credentials, and signs out back to `/login`.

## Implementation Notes

## Plan Change Log

## Review Triage Log

- **Pass 1 (`thorough`: `blind-hunter`, `edge-case-hunter`, `verification-gap`, `intent-alignment`):** 0 high, 5 medium, 9 low, 5 false, 0 maybe-false.
  - `medium` | `patch` | `AuthContext.tsx` / `LoginView.tsx` / `ProtectedRoute.tsx`: Pre-hydration `isAuthenticated` causes `/login` -> `/entitlements` -> `/login` bounce on expired token. Patched by checking `isHydrating` in `ProtectedRoute` and `LoginView`.
  - `medium` | `patch` | `LoginForm.tsx`: Missing `inFlightRef` re-entrancy guard and timeout cleanup on unmount. Patched with `inFlightRef` and `timersRef` cleanup.
  - `medium` | `patch` | `httpClient.ts`: `response.json()` returning `null` or primitive throws `TypeError` on `payload.detail`. Patched with object type guard.
  - `medium` | `patch` | `LoginView.test.tsx`: Admin fallback `200` success path not tested. Patched with MSW test for valid admin credentials.
  - `medium` | `patch` | `AppShell.test.tsx`: `logout()` clearing session on `500` failure not tested. Patched with MSW `500` logout test.
  - `low` | `patch` | `AuthContext.tsx`: Non-401 `/me` errors call `clearSession()` and `queryClient.clear()` is not called on sign-out. Patched to clear query cache and only clear session on `401`.
  - `low` | `patch` | `LoginForm.tsx`: Duplicated `authError` `<Alert>`, `401` on SSO shows password error, and `adminFallbackEnabled` flashes `true` while config loads. Patched.
  - `low` | `patch` | `Sidebar.tsx` & `TopBar.tsx`: Missing `aria-current="page"` on active nav links, `aria-label` on `TopBar` native `<input>`, and `.trim()` fallback on `displayName`. Patched.
  - `low` | `patch` | `LoginView.test.tsx`, `httpClient.test.ts`, `AppShell.test.tsx`: Missing tests for SSO error when fallback disabled, `204`/empty-body/non-JSON error in `httpClient`, and `Enter` key on `TopBar` search. Patched.
  - `false` | `reject` | `LoginView.tsx` non-responsive grid (desktop-only per Boundaries), `Inter` font CDN (no external CDN per Design Notes), `theme.ts` green tokens (both defined in `DESIGN.md`), `ErrorBoundary` class component (forbidden by `ARCH-11`), `tsconfig.json` / `tsc -b` (`npm run build` passes).
  - `low` | `reject` | `httpClient.ts` `FormData` `Content-Type` / `AbortSignal` (no `FormData` in app; `cancelled` flag guards `AuthContext`).

## Design Notes

- **Login Layout & Controls (`#login`, `EXPERIENCE.md`):** Two-panel card (`1040px × 600px`). Left panel: `"CES Entitlements"` wordmark, title `"Sign in with your Corporate Account"`, SSO button with trailing arrow icon + help text `"You will be redirected to your organization's identity provider (SAML 2.0/OIDC)."`, `"OR"` divider, Username and Password fields with leading icons (plus trailing eye toggle on Password), dark `"Sign In"` button (`#536577`), `"Forgot Password?"` link placed **below** `"Sign In"`, and footer `"Authorized bank users only; Activity is logged"`. Right panel: inline SVG security illustration (no external image) + `"Secure access for a better Experience"`.
- **Failed Admin Sign-In (`PRD-007`):** `401` on `POST /api/v1/auth/login` displays `"Invalid username or password"` inline above Username and stays on the form (does not redirect).
- **Route Redirects (`AC-018`):** Visiting `/login` with a valid session redirects to `/entitlements`; unknown/catch-all routes (`*`) redirect to `/entitlements` when signed in or `/login` when signed out.
- **Accessibility & Focus Order (`UI-01`, `EXPERIENCE.md`):** `SignInProgress` uses `role="status"` and `aria-live="polite"`; `/login` keyboard tab order is `SSO button -> Username -> Password -> eye toggle -> Sign In -> Forgot Password?`.
- **Font (`DESIGN.md` 2.2):** No external CDN `<link>`; use the system font stack (`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) without external network font requests.
- **Deterministic Progress Timing (`PRD-035`, `AD-16`):** `LoginForm` / `SignInProgress` enforces `Math.max(0, 600 - elapsedMs)` before transitioning from `"Authenticating..."` to the green checkmark state, then waits `800ms` before navigating to `/entitlements`. Tests use `vi.useFakeTimers()` (or short configurable defaults via props/constants) so timer-gated transitions are tested deterministically without slow suites.
- **401 Handling Split:** `httpClient.ts` clears `sessionStorage` and triggers the registered unauthorized handler on `401` responses from protected endpoints, while `POST /api/v1/auth/login` handles `401` locally to display `"Invalid username or password"` above the username field without redirecting.

## Verification

**Commands:**
- `npm run lint && npm run typecheck && npm test` (in `D:\BankUnited-CES\frontend-ces`) -- expected: exit 0, zero lint/TS errors, all `AC-011`..`AC-022` tests pass, coverage >= 80%.
- Start `npm run dev` (with backend running on `:8080`) and verify in browser at `http://localhost:5173`: `/login`, SSO sign-in through progress states to `/entitlements` app shell, failed admin sign-in error, and sign-out back to `/login`.
