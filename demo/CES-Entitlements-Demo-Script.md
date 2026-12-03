# CES Entitlements — Client Demo Script

**Audience:** BankUnited stakeholders (operations, compliance, IT)
**Length:** about 45 minutes plus Q&A
**Companion page:** `demo/ces-demo-showcase.html` (open in Chrome or Edge, full screen). Each part of this script names the section of that page to show.

---

## 0. Before the demo (checklist, 15 minutes ahead)

| # | Step | Command / check |
|---|------|-----------------|
| 1 | Start the backend (port 8080) | In `backend-ces`: `.\mvnw.cmd spring-boot:run` |
| 2 | Confirm it is healthy | Open `http://localhost:8080/actuator/health` and see `"UP"` |
| 3 | Open the API docs | `http://localhost:8080/swagger-ui.html` in its own tab |
| 4 | Start the frontend (port 5173) | In `Frontend-ces`: `npm run dev` |
| 5 | Open the app | `http://localhost:5173`; you should land on `/login` |
| 6 | Open the showcase page | `planning-ces/demo/ces-demo-showcase.html` in a third tab |
| 7 | Reset data if you rehearsed | Restart the backend. All data is in memory and returns to the seed state on restart (NFR-008). |
| 8 | Keep the admin credentials ready | In `backend-ces/README.md`. Don't show them on screen. |

**Seed data to remember**

| Account | Client / Channel | Products | Per Txn limit | Daily limit | Used today | Remaining today |
|---|---|---|---|---|---|---|
| 1234 | Qualia / Qualia Shield | RTP-Send | $25,000 | $250,000 | $240,000 | $10,000 |
| 4567 | Qualia / Qualia Shield | RTP-Send, RTP-Receive | $20,000 | $750,000 | $0 | $750,000 |
| 8901 | SoftPro / SoftPro | RTP-Send | $2,500 | $250,000 | $0 | $250,000 |

**Fallback:** if a service won't start, run the demo from the Figma screenshots and API tables in the showcase page (sections "Screens" and "API"), then show the code and tests in the IDE.

---

## 1. Opening (2 minutes) — showcase: *Overview*

> "Good morning. Today we'll show you CES Entitlements, the Central Entitlement Service proof of concept for BankUnited. We'll cover three things: the problem we set out to solve, how we built it with a spec-driven, AI-assisted lifecycle with humans approving every step, and a live walkthrough of the working application and its APIs. We'll finish with what is still open and our roadmap to production."

Show the headline numbers on the Overview section: 37 product requirements, 12 non-functional requirements, 17 architecture decisions, 5 epics, 10 user stories, 102 acceptance criteria.

---

## 2. Problem statement (3 minutes) — showcase: *Problem & Solution*

> "Today each payment channel, such as Qualia Shield and SoftPro, enforces payment entitlements on its own. That causes four problems:
> 1. **Inconsistent policy.** The same account can have different limits depending on the channel.
> 2. **Fragmented audit.** There is no single record of who changed what, or why a payment was refused.
> 3. **Operational overhead.** Changing a limit means touching several systems.
> 4. **Risk.** Real-time payments settle in seconds, so an out-of-policy payment can't be pulled back."

## 3. Our solution (3 minutes)

> "CES is one bank-owned service that is the single source of truth for RTP Send entitlements. It does three jobs:
> - **Administers** entitlements per account and payment type: products, per-transaction limit, daily limit and deployment.
> - **Decides** in real time whether a payment is ALLOWED or DENIED, with an explicit reason. It is fail-closed: if anything is missing or broken, the answer is DENIED.
> - **Audits** every sign-in, sign-out, create, edit and check in an append-only trail, and reports on it.
>
> This POC runs entirely on a workstation with in-memory seed data. That proves the workflow, rules and user experience before we invest in infrastructure."

Key business rules to state clearly (PRD-024):
1. No entitlement for the account → DENIED "No entitlement found"
2. Not eligible for RTP-Send → DENIED "Not eligible for RTP-Send"
3. Amount > per-transaction limit → DENIED "Exceeds per-transaction limit ($X)"
4. Amount > remaining daily limit → DENIED "Exceeds daily limit (remaining $Y)"
5. Otherwise → ALLOWED "Eligible · within per-txn and daily limits"
6. Any missing or corrupt data → DENIED "System error / missing entitlement data"

---

## 4. Our approach: spec-driven development (5 minutes) — showcase: *Approach*

> "We didn't start with code. We started with specifications. Every line of code traces back to a written, approved requirement."

Walk through the pipeline on screen:

1. **PRD** — 37 functional requirements (PRD-001..037), 12 NFRs, 4 user journeys, success metrics and explicit non-goals.
2. **Architecture spine** — 17 architecture decisions (AD-1..AD-17): Clean Architecture, the pure decision engine, money as BigDecimal, the immutable audit log, client scoping, the error format, and the pinned tech stack.
3. **UX system** — `DESIGN.md` (design tokens, components, WCAG contrast audit) and `EXPERIENCE.md` (every screen, state, error message and keyboard path), aligned to the Figma screens.
4. **Governance** — a binding engineering ruleset with stable IDs: architecture, API, code, tests, security, logging, accessibility, PRs, responsible AI and SDLC.
5. **Epics and stories** — 5 epics, 10 stories, each split into a backend story and a frontend story. The backend story lands first so the frontend builds on a real, tested API.
6. **Acceptance criteria** — 102 Given/When/Then criteria (AC-001..AC-102).
7. **Build → review → test** — each story is built against its spec, reviewed, and proven by tests whose names contain the AC ID.

> "That gives us end-to-end traceability. You can pick any test and follow it back: test → AC → user story → epic → PRD requirement. That's what governance rule SDLC-02 demands."

**Example to read out:** `AC-046 (US-005)` → "duplicate account and payment type returns 409 DUPLICATE_ENTITLEMENT" → US-005 → EPIC-03 → PRD-016..022. The test is `CreateEntitlementUseCaseTest`, `@DisplayName("AC-046: execute throws DuplicateEntitlementException when natural key exists")`.

---

## 5. AIDLC with BMAD and human in the loop (6 minutes) — showcase: *AIDLC & Human in the Loop*

> "We use an AI-Driven Development Lifecycle, AIDLC, run with the BMAD method. AI agents speed up drafting, coding, reviewing and testing. But AI never decides on its own. Humans own the intent, approve the plans, review the code and accept the result."

The flow (governance SDLC-01): **PRD → Architecture → Epics & Stories → Sprint Planning → Build (story by story) → Code Review → E2E Tests → Traceability.**

**Human checkpoints. Name each one and point to the evidence:**

| Gate | What the human does | Evidence in the repo |
|---|---|---|
| 1. Spec approval | Product owner and architect approve the PRD, architecture and UX before any story starts | PRD `status: final`; architecture "all core decisions settled" |
| 2. Story refinement | Team reviews each story's ACs and dependencies | `refined: true` in every story file |
| 3. Build prompt | Developer writes the prompt: scope, target repo, branch, references, quality bars | e.g. `/bmad-build route: full, review: thorough` |
| 4. Plan approval | AI produces a build plan and **stops**. The developer approves it before any code is written. The approved intent is frozen. | `<frozen-after-approval reason="human-owned intent">` in every `*-plan.md` |
| 5. Multi-lens AI review | Review agents check from four angles: blind-hunter, edge-case-hunter, verification-gap, intent-alignment | "Review Triage Log" in each plan |
| 6. Human triage | Developer accepts or rejects each finding with a reason | e.g. US-004: 5 medium and 5 low patched, 7 rejected with reasons |
| 7. Verification | Lint, type-check, tests (≥ 80% coverage), then a live walkthrough | "Verification" section of each plan |
| 8. PR and merge | Human code review before merge (PR-04); the PR notes AI involvement (PR-03, DOC-04) | GitHub PRs #1–#3 (backend), #1–#4 (frontend) |

**Responsible-AI rules to quote (governance AI-01..AI-06):**
- A human is accountable for all AI-generated code; it is never "safe by default".
- AI code is untrusted until reviewed.
- No secrets, PII or real customer data in prompts.
- **Extra human review on high-risk areas:** authentication, the decision logic, input validation and the audit trail.
- Generic, unexplainable or dead code is rejected.

> "A concrete example: when we built the Create/Edit forms, the Figma screenshot showed the per-transaction limit as a dropdown, but the spec says it is a currency text field. The AI flagged the conflict and a human decided. Spec wins on behaviour, the screenshot wins on look. That decision is written into the plan."

---

## 6. Architecture (4 minutes) — showcase: *Architecture*

> "Three repositories, one product:
> - `planning-ces` holds every specification, story and build plan, the single source of truth.
> - `backend-ces` is Java 17 and Spring Boot 3.5.16, using Clean Architecture.
> - `Frontend-ces` is React 18, TypeScript in strict mode, Vite and Material UI v6."

Backend layers (enforced automatically by ArchUnit tests):
**Domain** (pure rules, no framework) → **Application** (one use case per operation) → **Infrastructure** (seed loading, correlation IDs, mock identity) → **Persistence** (thread-safe in-memory repositories) → **API** (REST controllers, validation, error mapping).

> "Because the decision engine is pure domain code, it is fully unit-tested and has no framework surprises. When we move to a real database we replace only the persistence layer. The domain and use cases don't change."

Frontend: feature folders (`auth`, `entitlements`, `entitlement-check`, `reports`), TanStack Query for server state, React Hook Form + Zod for forms, MSW for API mocking in tests, and an MUI theme generated from the design tokens.

---

## 7. API structure and documentation (5 minutes) — showcase: *API* · live: Swagger tab

> "All endpoints are versioned under `/api/v1`, documented automatically with OpenAPI, and every error uses one standard shape."

Switch to `http://localhost:8080/swagger-ui.html` and walk the groups:

| Group | Endpoints |
|---|---|
| Auth | `POST /auth/sso`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `GET /auth/config` |
| Entitlements | `GET /entitlements` (search, filter, sort, page), `GET /entitlements/{id}`, `POST /entitlements`, `PUT /entitlements/{id}`, `DELETE` → 405 by design |
| Decision | `POST /entitlements/check` |
| Reference | `GET /ref/clients`, `GET /ref/deployments` |
| Reports | `GET /reports` |
| Health | `GET /actuator/health` |

Points to make:
- **Readable IDs:** an entitlement's ID is `{accountNumber}-{paymentType}`, e.g. `1234-RTP`. The key can't be changed after creation (AD-4).
- **Money** is BigDecimal with at most 2 decimals. No floating-point rounding errors (AD-3).
- **Errors** use RFC 9457 ProblemDetail with a machine-readable `code` (VALIDATION_ERROR, DUPLICATE_ENTITLEMENT, FORBIDDEN_CLIENT, NOT_FOUND…) plus an `X-Correlation-Id` header for tracing (AD-11).
- **Security:** bearer session token; every query is scoped to the user's held clients (AD-10).
- **No deletes:** entitlements and audit records can't be deleted (PRD-021, NFR-005).

**Human in the loop for APIs:** the API contract is designed in the architecture spine first and reviewed by a human. The backend story implements it with MockMvc tests per AC. The frontend developer then reads the real controllers before building the UI, so there's no guessing at payload shapes. Example: we confirmed that the `client` field takes the client *name* ("Qualia"), not an internal ID.

Optional live API call: in Swagger, call `POST /auth/sso`, copy the token, authorize, then call `POST /entitlements/check` with `{"accountNumber":"1234","channel":"Qualia Shield","paymentType":"RTP","amount":5000}`, which returns `allowed: true`. (`channel` is required; leave it out to show a VALIDATION_ERROR ProblemDetail.)

---

## 7b. Git workflow and how Copilot handles Git (4 minutes) — showcase: *Git*

> "All three repositories are on GitHub. We work one story at a time: one branch, one pull request, one human review."

- **Branching:** `feature/{STORY-ID}-{short-title}`, cut from the latest `main`. Commits start with the story ID (`US-006: …`). Show the merged PRs: backend #1–#3 (US-003/005, US-007, US-009) and frontend #1–#4 (US-004…US-008, US-006).
- **Order:** the backend story that defines an API merges before the frontend story that uses it, so the UI always builds on a merged, tested contract.
- **What Copilot does:** before starting, it checks the working tree is clean and the branch matches the story, and stops and asks if not. It records the starting commit (`baseline_revision`) and reviews the full diff from it. It makes story-prefixed commits after the gates pass, and drafts the PR description including the AI-use note. Commits show "Co-authored-by: Copilot".
- **What people do:** approve the push, review the PR, merge to `main`, and decide any conflict in a high-risk file.
- **Merge conflicts, in four steps:**
  1. *Prevent:* separate repos, feature folders, sync with `main` before starting and before the PR.
  2. *Detect and explain:* Copilot merges `main` into the feature branch locally and explains each side of every conflict.
  3. *Resolve with the spec as tie-breaker:* Copilot keeps both sides for simple conflicts. For semantic conflicts it proposes a fix and cites the ACs and decisions behind it. Conflicts in authentication, the decision engine, validation, audit, money or security files go to a human.
  4. *Verify:* Copilot re-runs all gates, commits `US-xxx: merge main and resolve conflicts`, lists the conflicts in the PR, and a human reviews the resolution.
- **Real example:** `main` was merged into the US-006 branch to pick up the US-008 modal before PR #3 was merged.
- **Copilot never** force-pushes, rewrites shared history, merges PRs, skips hooks, commits secrets or works on `main` directly.
- **Say honestly:** a few early commits missed the story prefix. Next we'll add a commit-message hook, a PR title check, branch protection and CI.

---

## 8. Live application walkthrough (12 minutes) — app tab

Follow the user journeys from the PRD. Say the epic and story as you reach each screen.

### 8.1 Sign in — EPIC-01 (US-001 BE, US-002 FE)
1. Open `http://localhost:5173`. You are redirected to **/login** (route guard).
2. Point out: the "Sign in with corporate SSO" button, the admin break-glass fallback, and the "Authorized bank users only; activity is logged" notice.
3. Click **Sign in with corporate SSO**. Show "Authenticating…" → green tick "You are successfully logged in" → the Entitlements screen.
4. Point out the app shell: the BankUnited logo (matching the Figma designs), the sidebar (Entitlements, Audit & Reports, Workflow (V2) disabled with a V2 badge), and the top bar with user name and role.
> "Sign-in is mocked for the POC. The real bank identity provider (SAML/OIDC) is on the roadmap. Every sign-in and sign-out is already audited."

### 8.2 Entitlement directory — EPIC-02 (US-003 BE, US-004 FE)
1. Show the table: Client, Account, Channel, Product Eligibility, Payment Type, Per Transaction Limit, Day Limit, Deploy, Actions.
2. Type `1234` in search and press Enter. The list filters to that account.
3. Open the filter panel: Client → Channel (channels follow the client) → Payment Type → Apply.
4. Click a column header to sort, and show paging.
> "Users only ever see the clients they hold. That's enforced on the server, not just hidden in the UI. Searches are deliberately not audited."

### 8.3 Create an entitlement — EPIC-03 (US-005 BE, US-006 FE)
1. Click **+ Create Entitlement**.
2. Client **SoftPro** (Channel fills in), Account **9876**, Payment Type RTP (fixed), select **→ RTP-Send**.
3. **Show validation first:** Per Transaction Limit `30000` → "Per-transaction limit cannot exceed $25,000". Then daily below per-txn → "Daily limit must be greater than or equal to per-transaction limit". Then deselect all products → "At least one product must be selected".
4. Fix the values: Per Txn `15000`, Daily `100000`, Deployment None → **Create**. You return to the list with a success toast and the new row.
5. **Duplicate:** create 9876 / RTP again → banner "An entitlement already exists for this Account and Payment Type." (409).

### 8.4 Edit an entitlement — EPIC-03
1. Click the pencil on **4567**. The Edit screen opens with Client, Account # and Payment Type locked (the key can't change).
2. Change a limit → **Save** → toast, and the list shows the new value.
> "Every create and edit writes an audit event, synchronously, in the same operation."

### 8.5 Check entitlement — EPIC-04 (US-007 BE, US-008 FE)
From the **list Check icon** on 1234:
| Amount | Expected result |
|---|---|
| 5,000 | **ALLOWED** — Eligible · within per-txn and daily limits |
| 15,000 | **DENIED** — Exceeds daily limit (remaining $10,000) |
| 25,001 | **DENIED** — Exceeds per-transaction limit ($25,000) |

From the **Edit screen's green Check button** on 4567: 22,000 → **DENIED** — Exceeds per-transaction limit ($20,000).
Optional: account **9999** → **DENIED** — No entitlement found.
> "A check is a simulation. It reads today's usage but never changes it. Each check gets its own correlation ID in the audit trail. Results are always shown in words as well as colour, for accessibility."

### 8.6 Audit & Reports — EPIC-05 (US-009 BE, US-010 FE)
1. Click **Audit & Reports**. Show the tiles: Checks run, Allowed, Denied, Limit changes.
2. Show the "Entitlement Checks per day" stacked chart and the Audit Trail (Time, User, Action, Result).
3. Filter Event Type = **Check** → Search. Your checks from a minute ago appear at the top.
4. Filter Event Type = **Edit** → Search. Your 4567 edit shows as "Saved".
5. Click **Export CSV** → "Coming soon" (a placeholder by design).
6. Point out: the tiles, chart and table all change together from one Search; times show in local "MMM d, HH:mm"; Results are shown as text (Allowed / Denied / Saved / Success), not colour alone.
> "This completes EPIC-05. The reports API (US-009) and the dashboard (US-010) are both merged, and all ten US-010 acceptance criteria, AC-093 to AC-102, have named tests."

Close the loop:
> "That's the full journey from the PRD, success metric SM-1: sign in, find, create, edit, check ALLOWED and DENIED, and see it all in the audit trail."

---

## 9. Quality and evidence (3 minutes) — showcase: *Quality*

- **Backend:** 142 automated tests in 21 test classes (JUnit 5, MockMvc, ArchUnit). Spotless formatting, Checkstyle and JaCoCo coverage ≥ 80% all run in `mvnw verify`.
- **Frontend:** 88 automated tests in 9 suites, using Vitest + React Testing Library + MSW. ESLint (with accessibility rules), Prettier, strict TypeScript, coverage ≥ 80%.
- **Traceability:** each AC has a test whose name contains its ID.
- **Accessibility:** target WCAG 2.1 AA; colour contrast audited in DESIGN.md; keyboard navigation and focus trap in the Check modal.
- **Per-story compliance checklist:** governance CHECK-01..CHECK-15.

---

## 10. What's done, what's missing, and the roadmap (5 minutes) — showcase: *Status & Roadmap*

**Delivered**
- EPIC-01 Sign-in and app shell: done
- EPIC-02 Directory and search: done
- EPIC-03 Create and edit: done
- EPIC-04 Check decision engine and popup: done
- EPIC-05 Audit & Reports: done (US-009 reports API, US-010 dashboard)
- All 5 epics, 10 stories and 102 acceptance criteria are delivered.

**Open in the POC (next sprint)**
- End-to-end browser tests with Playwright (pinned in the stack, not yet written).
- Final traceability report: PRD → AC → test.
- Housekeeping: close out build-plan statuses, and the small follow-up of scoping `/ref/clients` to the user's held clients on the server.

**Deliberately out of POC scope, with a production plan for each** (architecture spine section 9)

| Gap | Production plan |
|---|---|
| Mock SSO | Bank identity provider via SAML 2.0 / OIDC; roles from IdP groups; JWT validated at the API gateway |
| In-memory data | Relational database. Only the persistence layer changes (Clean Architecture). |
| Local run only | Docker images on AWS EKS behind an API gateway; frontend on S3 + CloudFront |
| No CI/CD | GitHub Actions: lint, type-check, tests, coverage, security scans, Dev → QA/UAT → main |
| Console logs | Structured JSON logs and NewRelic APM + Browser (the dashboard button is a placeholder today) |
| Mock credentials | AWS Secrets Manager |
| No security scanning | Snyk / Wiz / OWASP Dependency-Check before merge |
| Export placeholders | Real CSV and PDF export |
| Single operator | Maker-checker (four-eyes) approval workflow: the "Workflow (V2)" item |
| Static "used today" | Live balances from the core ledger or cache |
| RTP Send only | More rails (FedNow, ACH, wire) using the same engine pattern |
| Runtime versions | Upgrade to Java 21 LTS and Node 26 LTS |

> "Because we built to a spec with a clean architecture, each of these is a replaceable component, not a rewrite."

---

## 10b. Accessibility and current limits (3 minutes) — showcase: *Accessibility*, *Current Limits*

- **WCAG 2.1 AA** is applied at every stage: requirements (NFR-010..012), governance (UI-01..05, CHECK-13), design (the contrast audit fixed the primary button 3.34→5.53 and the Check button 4.25→5.52 before coding), UX spec (focus trap, keyboard), code (`aria-describedby`, `aria-pressed`, `aria-sort`, labels), lint (`jsx-a11y`) and tests (role-based queries, AC-041 focus return).
- **Not done yet:** a screen-reader (NVDA/JAWS) audit and automated axe checks. Mobile is out of POC scope.
- **Static by design:** mock SSO; data held in memory and reset on restart; fixed "used today"; audit history generated at startup; fixed reference lists; RTP Send only.
- **Placeholders:** Export CSV/PDF, Observability, Workflow (V2), Forgot password, top-bar search and bell.
- **Unfinished:** end-to-end tests, server-side scoping of the client list, traceability report, Git enforcement (hooks, branch protection, CI), maker-checker.

---

## 11. Conclusion (2 minutes) — showcase: *Conclusion*

> "To summarise:
> 1. We turned a fragmented, risky process into one auditable, fail-closed decision service.
> 2. Every feature traces from requirement to test: 37 requirements, 102 acceptance criteria, all built story by story.
> 3. AI made us faster, but humans approved every spec, every plan and every merge, with extra scrutiny on authentication, decision logic, validation and audit.
> 4. The architecture is ready to grow into production one component at a time.
>
> We'd like to agree on the next steps with you: confirm the production priorities (identity, database, maker-checker) and schedule a session with your security and infrastructure teams."

---

## 12. Q&A preparation

| Likely question | Answer |
|---|---|
| Is the AI writing all the code? | AI drafts code against an approved plan. A developer approves the plan first, reviews the findings, and owns the merge. High-risk areas get extra human review (AI-05). |
| How do you prevent AI hallucinating APIs? | Specs and the architecture define the contract. Backend stories land first. Frontend prompts tell the agent to read the real controllers, and tests mock the real shapes. |
| What happens if the engine errors? | Fail-closed: DENIED "System error / missing entitlement data" (Rule 6, NFR-007). |
| Can someone delete or edit the audit trail? | No. There is no endpoint to do it. The audit log is append-only (NFR-005). |
| Does a check consume the daily limit? | No. Checks are non-mutating simulations (PRD-026, AD-2). |
| Why can't I change the account number on edit? | It is part of the key (account + payment type). Changing it would be a different entitlement (AD-4). |
| Is our data safe in the POC? | The POC uses synthetic seed data only. No real customer data is used or sent to AI tools (AI-03). |
| How fast are decisions? | Under 1 second (NFR-003); in practice milliseconds, because the engine is pure in-memory logic. |
| How long to production? | It depends on the identity, database and infrastructure choices. The roadmap table lists each item and what triggers it. We'll estimate after the next-steps session. |
| What if two developers change the same file? | Copilot merges `main` into the feature branch, explains both sides, and proposes a fix backed by the spec. Conflicts in high-risk files are decided by a human, then all gates re-run and a human reviews the PR. |
| Can Copilot push or merge on its own? | No. It prepares commits and PR descriptions. A person approves pushes and merges every PR. |
| Why is there a 405 on DELETE? | Deletion is excluded by design (PRD-021). Records stay for compliance. |
