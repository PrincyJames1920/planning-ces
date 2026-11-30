# Addendum: CES Entitlements Technical Architecture & Implementation Specifications

This document captures technical architecture choices, data schemas, API contracts, in-memory repository structures, and downstream delivery guidelines for the **CES Entitlements** proof of concept. Per BMad PRD conventions, technical and transport mechanisms reside here to preserve functional purity in `prd.md`.

---

## 1. Repository Structure & Workspace Layout

To optimize for local developer ergonomics and seamless demo execution, the solution resides entirely within this single repository (`planning-ces`), organized into decoupled subfolders:

```text
planning-ces/
├── prds/
│   └── prd-CES-Entitlements-2026-11-30/
│       ├── .memlog.md          # Canonical execution and decision log
│       ├── prd.md              # Functional PRD (single source of truth)
│       └── addendum.md         # Technical architecture & contracts (this file)
├── backend/                    # Java 21 + Spring Boot 3 REST API service
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/bank/ces/...
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       └── data/       # Seed JSON files loaded at startup
│   │   │           ├── users.json
│   │   │           ├── clients.json
│   │   │           ├── deployments.json
│   │   │           ├── entitlements.json
│   │   │           ├── usage.json
│   │   │           └── audit_events.json
│   └── pom.xml (or build.gradle)
└── frontend/                   # ReactJS (Vite + TypeScript)
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/api.ts
    │   └── App.tsx
    └── package.json
```

---

## 2. Technology Stack Selection

### 2.1 Backend: Java 21 + Spring Boot 3
- **Language / Runtime:** Java 21 (LTS) leveraging modern records, pattern matching, and virtual threads where beneficial.
- **Framework:** Spring Boot 3.x (`spring-boot-starter-web`, `spring-boot-starter-validation`).
- **Start Command:** `./mvnw spring-boot:run`
- **Persistence:** **No relational database or disk persistence.**
  - All data is parsed from JSON seed files at application bootstrap using Jackson (`ObjectMapper`).
  - Stored in concurrent in-memory data structures (e.g., `ConcurrentHashMap<String, Entitlement>`, `CopyOnWriteArrayList<AuditEvent>`).
  - Runtime modifications (created/edited entitlements, check events, sign-in logs) mutate the in-memory collections and reset on server restart.
- **Port:** Configured to run on `http://localhost:8080`.
- **CORS:** Enabled for `http://localhost:5173` (Vite dev server) and `http://localhost:3000`.

### 2.2 Frontend: ReactJS (Vite)
- **Framework:** React 18+ (SPA) with Vite.
- **Start Command:** `npm run dev`
- **Routing:** React Router for route management.
- **Session Continuity:** In-memory / browser state holding session across page reloads until explicit sign-out or backend reset.
- **UI & Styling:** Clean enterprise styling (Tailwind CSS or modular CSS) adhering to the bank's operational palette (neutral greys, enterprise navy/blue accents, distinct green for `ALLOWED`, red for `DENIED`).
- **Port:** Localhost dev server on `http://localhost:5173` (or configured port).

---

## 3. Seed Data Contracts & JSON Schemas

At startup, the Spring Boot backend initializes its in-memory stores by reading the following JSON assets located in `src/main/resources/data/`:

### 3.1 `users.json`
Defines the mock users, sign-in credentials, and client scopes:
```json
[
  {
    "username": "user@bank.com",
    "passwordHash": null,
    "displayName": "Bank User",
    "role": "Bank User",
    "authMethod": "SSO",
    "heldClients": ["Qualia", "SoftPro"]
  },
  {
    "username": "admin@bank.com",
    "password": "Password123!",
    "displayName": "Admin",
    "role": "Admin",
    "authMethod": "PASSWORD",
    "heldClients": ["Qualia", "SoftPro"]
  }
]
```

### 3.2 `clients.json`
Defines available client organizations and their affiliated originating payment channels:
```json
[
  {
    "clientId": "qualia",
    "clientName": "Qualia",
    "channels": ["Qualia Shield"]
  },
  {
    "clientId": "softpro",
    "clientName": "SoftPro",
    "channels": ["SoftPro"]
  }
]
```

### 3.3 `deployments.json`
Defines recognized infrastructure deployment IDs:
```json
[
  { "deploymentId": "D1234", "name": "Production Primary Cluster" },
  { "deploymentId": "D5678", "name": "Production Secondary Cluster" }
]
```

### 3.4 `entitlements.json`
Initial baseline entitlement catalog:
```json
[
  {
    "id": "ENT-001",
    "client": "Qualia",
    "accountNumber": "1234",
    "channel": "Qualia Shield",
    "productEligibility": ["RTP-Send"],
    "paymentType": "RTP",
    "perTxnLimit": 25000.00,
    "dailyLimit": 250000.00,
    "deploymentId": "D1234"
  },
  {
    "id": "ENT-002",
    "client": "Qualia",
    "accountNumber": "4567",
    "channel": "Qualia Shield",
    "productEligibility": ["RTP-Send", "RTP-Receive"],
    "paymentType": "RTP",
    "perTxnLimit": 20000.00,
    "dailyLimit": 750000.00,
    "deploymentId": "D1234"
  },
  {
    "id": "ENT-003",
    "client": "SoftPro",
    "accountNumber": "8901",
    "channel": "SoftPro",
    "productEligibility": ["RTP-Send"],
    "paymentType": "RTP",
    "perTxnLimit": 2500.00,
    "dailyLimit": 250000.00,
    "deploymentId": null
  }
]
```

### 3.5 `usage.json`
Static baseline simulating the accumulated dollar volume already processed today for each account, calibrated so the demonstration exhibits both `ALLOWED` and `DENIED` outcomes:
```json
[
  { "accountNumber": "1234", "usedToday": 240000.00 },
  { "accountNumber": "4567", "usedToday": 0.00 },
  { "accountNumber": "8901", "usedToday": 0.00 }
]
```
*Note: If an account does not appear in `usage.json`, its `usedToday` evaluates to `$0.00`.*

### 3.6 `audit_events.json`
Seed historical events. In the backend, timestamps are transformed relative to the application launch time so that the default "Last 7 days" window is always populated with realistic volume (e.g., ~1,248 checks, ~1,196 allowed, ~52 denied, ~9 limit modifications):
```json
[
  {
    "id": "AUD-001",
    "relativeDaysAgo": 0,
    "timeOffsetMinutes": -45,
    "user": "Bank User",
    "action": "Check 1234",
    "result": "Allowed",
    "eventType": "Check",
    "client": "Qualia",
    "accountNumber": "1234",
    "details": { "amount": 5000.00, "correlationId": "8b92d6e4-4a25-4c07-9bb3-5db9d38c64a1" }
  },
  {
    "id": "AUD-002",
    "relativeDaysAgo": 0,
    "timeOffsetMinutes": -60,
    "user": "Bank User",
    "action": "Edit 4567",
    "result": "Saved",
    "eventType": "Edit",
    "client": "Qualia",
    "accountNumber": "4567",
    "details": { "oldDailyLimit": 500000.00, "newDailyLimit": 750000.00 }
  },
  {
    "id": "AUD-003",
    "relativeDaysAgo": 1,
    "timeOffsetMinutes": -180,
    "user": "SoftPro",
    "action": "Check 8901",
    "result": "Denied",
    "eventType": "Check",
    "client": "SoftPro",
    "accountNumber": "8901",
    "details": { "amount": 3000.00, "reason": "Exceeds per-transaction limit ($2,500)" }
  }
]
```

---

## 4. REST API Endpoint Specifications

All endpoints communicate via JSON over standard HTTP.

### 4.1 Entitlement Management Endpoints

#### 1. Search & List Entitlements (`/getEnt`)
- **HTTP Method:** `GET`
- **Path:** `/api/getEnt`
- **Query Parameters:**
  - `query` (optional): Free-text matching Account # or Client name.
  - `client` (optional): Filter by client name (e.g., `Qualia`).
  - `channel` (optional): Filter by channel name (e.g., `Qualia Shield`).
  - `paymentType` (optional): Filter by payment rail (default `RTP`).
- **Response (`200 OK`):**
  ```json
  [
    {
      "id": "ENT-001",
      "client": "Qualia",
      "accountNumber": "1234",
      "channel": "Qualia Shield",
      "productEligibility": ["RTP-Send"],
      "paymentType": "RTP",
      "perTxnLimit": 25000.00,
      "dailyLimit": 250000.00,
      "deploymentId": "D1234"
    }
  ]
  ```

#### 2. Create Entitlement (`/createEnt`)
- **HTTP Method:** `POST`
- **Path:** `/api/createEnt`
- **Request Body:**
  ```json
  {
    "client": "SoftPro",
    "accountNumber": "9876",
    "channel": "SoftPro",
    "productEligibility": ["RTP-Send"],
    "paymentType": "RTP",
    "perTxnLimit": 15000.00,
    "dailyLimit": 100000.00,
    "deploymentId": null
  }
  ```
- **Response (`201 Created` or `400 Bad Request`):**
  ```json
  {
    "success": true,
    "message": "Entitlement created successfully",
    "data": { "id": "ENT-004", "accountNumber": "9876", ... }
  }
  ```

#### 3. Update Entitlement (`/updateEnt`)
- **HTTP Method:** `PUT`
- **Path:** `/api/updateEnt`
- **Request Body:**
  ```json
  {
    "id": "ENT-002",
    "accountNumber": "4567",
    "paymentType": "RTP",
    "client": "Qualia",
    "channel": "Qualia Shield",
    "productEligibility": ["RTP-Send", "RTP-Receive"],
    "perTxnLimit": 20000.00,
    "dailyLimit": 800000.00,
    "deploymentId": "D1234"
  }
  ```
- **Response (`200 OK` or `400 Bad Request`):** Returns updated entitlement object.

---

### 4.2 Central Decision Engine (`/checkEnt`)

#### Check Entitlement Simulation
- **HTTP Method:** `POST`
- **Path:** `/api/checkEnt`
- **Request Body:**
  ```json
  {
    "accountNumber": "4567",
    "paymentType": "RTP",
    "amount": 15000.00
  }
  ```
- **Response (`200 OK` - Allowed Example):**
  ```json
  {
    "decision": "ALLOWED",
    "reason": "Eligible · within per-txn and daily limits",
    "accountNumber": "4567",
    "paymentType": "RTP",
    "amount": 15000.00,
    "perTxnLimit": 20000.00,
    "dailyLimit": 750000.00,
    "usedToday": 0.00,
    "remainingDaily": 750000.00,
    "correlationId": "8b92d6e4-4a25-4c07-9bb3-5db9d38c64a1",
    "timestamp": "2026-11-30T10:15:30Z"
  }
  ```
- **Response (`200 OK` - Denied Example):**
  ```json
  {
    "decision": "DENIED",
    "reason": "Exceeds per-transaction limit ($20,000)",
    "accountNumber": "4567",
    "paymentType": "RTP",
    "amount": 22000.00,
    "perTxnLimit": 20000.00,
    "dailyLimit": 750000.00,
    "usedToday": 0.00,
    "remainingDaily": 750000.00,
    "correlationId": "f784e12c-9a13-4b62-b7e1-872f30b91d55",
    "timestamp": "2026-11-30T10:16:02Z"
  }
  ```

---

### 4.3 Authentication & Session Endpoints

- **`POST /api/auth/sso`**: Simulates corporate identity-provider callback, establishing session for "Bank User".
- **`POST /api/auth/login`**: Accepts `{ "username": "...", "password": "..." }`, validates against Admin test account.
- **`POST /api/auth/logout`**: Terminates the active session and logs audit event.
- **`GET /api/auth/me`**: Returns the currently active user profile and held clients.

---

### 4.4 Reference Data & Reporting Endpoints

- **`GET /api/ref/clients`**: Returns list of clients and nested channels.
- **`GET /api/ref/deployments`**: Returns list of valid deployment IDs.
- **`GET /api/reports/summary`**: Returns `{ checksRun: 1248, allowed: 1196, denied: 52, limitChanges: 9 }` scoped to held clients and filters.
- **`GET /api/reports/trend`**: Returns daily time series data for the stacked bar chart: `[{ date: "2026-11-24", allowed: 180, denied: 8 }, ...]`.
- **`GET /api/audit/events`**: Returns paginated/filtered list of audit event records (Time, User, Action, Result).

---

## 5. Target Architecture (Post-POC Production Vision)

In the target production architecture beyond this laptop POC, CES Entitlements transitions from local in-memory simulation to an enterprise-grade cloud service:

```mermaid
flowchart LR
    A["Client Channels<br>(Qualia, SoftPro)"] -->|mTLS / REST| B["API Gateway<br>(Kong / Apigee)"]
    UI["Bank Admin UI<br>(React SPA)"] -->|OIDC / SAML 2.0| B
    B -->|JWT Auth & Rate Limiting| C["CES Microservice<br>(Java / Spring Boot)"]
    C -->|Read/Write Entitlements| D[("Entitlement Store<br>(PostgreSQL / Aurora)")]
    C -->|Real-Time Balances| E[("Core Banking Ledger /<br>Cache (Redis)")]
    C -->|Telemetry / Metrics| F["NewRelic / Datadog"]
    C -->|Audit Logs| G["Enterprise SIEM<br>(Splunk / Kafka)"]
```

---

## 6. Story Splitting & Delivery Strategy

Following approval of the PRD and Addendum, implementation stories will be partitioned cleanly across the two subfolders within this planning repository:
- **Backend Stories (`backend/`):**
  - Bootstrapping Spring Boot 3 with Java 21, CORS, and Jackson data loaders.
  - In-memory entitlement and audit repositories with thread-safe maps.
  - Decision engine implementation (`/checkEnt`) with strict fail-closed rules and UUID correlation IDs.
  - REST controllers for `/getEnt`, `/createEnt`, `/updateEnt`, `/ref/*`, and `/reports/*`.
- **Frontend Stories (`frontend/`):**
  - React application setup (Vite), routing, and common layout (left sidebar, top bar placeholders, user menu).
  - Screen 1: Login page with mock SSO, admin fallback toggle, and deterministic sign-in progress states (PRD-035).
  - Screen 2: Entitlements table, search filters, column sorting (PRD-036), and row action handlers ("Edit" and "Check").
  - Screen 3: Entitlement create/edit form with immutability rules, green header "Check" button, and the modal "Check Entitlement" popup dialog.
  - Screen 4: Audit & Reports dashboard with summary cards, stacked bar chart, and 4-column audit trail table.
