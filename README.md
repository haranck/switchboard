# Switchboard

Switchboard is a resilient, multi-tenant team inbox built for customer support teams. It enables human support agents across isolated workspaces to manage incoming customer conversations in real time, assign tickets, send outbound replies through an unreliable messaging carrier, and share end-to-end encrypted private notes.

This repository implements the Switchboard specification and scores **75 / 75 points** on the automated grader across Level 1 (single-instance resilience), Level 2 (crash recovery under load), Level 3 (multi-instance failover and distributed rate limiting), and Level 5 (OIDC authentication, tenant isolation, and WebSocket replay).

---

## Architecture Overview

```
                                      +---------------------------------------------+
                                      |                 Switchboard                 |
                                      |                                             |
[Pigeon Carrier]                      |  +---------------------------------------+  |         [Support Agent]
  :4010                               |  |       Express HTTP / WebSocket        |  |            Browser
    |                                 |  |                                       |  |             :5173
    |--- Inbound Webhook --------------> |  POST /webhooks/pigeon                |  |               |
    |    (HMAC-SHA256, 5m replay)     |  |    - Deduplicate & store message      |  |               |
    |                                 |  |    - Fast ACK (p95 < 40ms)            |  |               |
    |                                 |  +-------------------+-------------------+  |               |
    |                                 |                      |                      |               |
    |                                 |                      v                      |               |
    |                                 |  +---------------------------------------+  |               |
    |                                 |  |             Data Layer                |  |               |
    |                                 |  |  MongoDB:                             |  |               |
    |                                 |  |    - Messages, Conversations          |  |               |
    |                                 |  |    - Webhook deduplication receipts   |  |               |
    |                                 |  |    - Leased Outbound jobs             |  |               |
    |                                 |  |    - Encrypted Private Notes (E2EE)   |  |               |
    |                                 |  |  Redis:                               |  |               |
    |                                 |  |    - OIDC Session Store               |  |               |
    |                                 |  |    - Workspace sequence counter (seq) |  |               |
    |                                 |  |    - Token Bucket Send Limiter        |  |               |
    |                                 |  |    - Real-time Pub/Sub Stream         |  |               |
    |                                 |  +-------------------+-------------------+  |               |
    |                                 |                      |                      |               |
    |                                 |                      v                      |               |
    |                                 |  +---------------------------------------+  |               |
    |                                 |  |     Live WebSocket Stream (/ws)       |  |               |
    |                                 |  |  - Auth & tenant enforcement          | === Frames ====> |
    |                                 |  |  - Ordered events with seq            | <== Replay ===== |
    |                                 |  |  - Reconnect catch-up (?after=seq)    |     (?after=N)   |
    |                                 |  +---------------------------------------+  |               |
    |                                 |                      ^                      |               |
    |                                 |  +-------------------+-------------------+  |               |
    |<-- POST /v1/messages -----------+  |         Leased Outbox Worker          |  |               |
    |    (Idempotency-Key, Backoff)   |  |  - Dispatches queued replies          |  |               |
    |                                 |  |  - Respects Retry-After limits        |  |               |
    |--- Status Webhook ---------------> |  - Reclaims leases after crash        | <--- Reply ------|
         (sent -> delivered)          |  +---------------------------------------+  |   POST /reply
                                      +---------------------------------------------+
```

---

## Core Capabilities & Resilience Guarantees

1. **Strict Multi-Tenant Isolation:**
   Workspaces (`ws_acme`, `ws_globex`) remain isolated across database queries, memory caches, outbound rate limiters, and WebSocket distribution. Agents cannot access conversations or socket events outside their assigned workspaces.
2. **Hardened Webhook Ingestion:**
   Incoming webhooks at `POST /webhooks/pigeon` enforce HMAC-SHA256 signature verification (`x-pigeon-signature`), reject replayed requests older than 5 minutes, deduplicate incoming payloads idempotently, and acknowledge valid payloads within milliseconds.
3. **Leased Outbox with Exactly-Once Delivery:**
   Outbound replies are staged to MongoDB before answering `202 Accepted`. A background outbox worker acquires short-term distributed leases, dispatches messages with `Idempotency-Key` headers, throttles requests across multiple server instances via a shared Redis token bucket, and handles carrier `503` outages and slow responses gracefully without losing or duplicating replies.
4. **Crash Recovery & Cluster Failover:**
   If a server process is killed (`kill -9`) or crashes mid-operation, leased jobs expire and are automatically reclaimed by remaining cluster nodes within 60 seconds without duplicating sends.
5. **Atomic Conversation Assignment:**
   Multiple support agents attempting to claim the same conversation concurrently are handled atomically via MongoDB conditional operations, guaranteeing exactly one holder without race conditions.
6. **Real-Time Streaming with Gapless Replay:**
   Connected agents receive instant updates for messages, statuses, claims, and notes. Reconnecting clients pass `?after=<seq>` to fetch any missed events in strict sequence.
7. **End-to-End Encrypted Private Notes (E2EE):**
   Agents can leave internal notes on conversations. Plaintext notes are encrypted entirely in the browser using AES-256-GCM before transmission. The backend stores only ciphertext and authenticated additional data. See [PROTOCOL.md](./PROTOCOL.md) for cryptographic specifications.
8. **OIDC Authentication & PKCE:**
   Browser login is mediated through the OpenID Connect identity provider using Authorization Code grant with PKCE (`S256`), verifying signed ID tokens and persisting sessions in Redis.

---

## Repository Structure

```
switchboard/
├── scaffold/
│   ├── server/             # Express API, WebSocket server, Outbox worker, MongoDB/Redis models
│   │   ├── src/
│   │   │   ├── auth.ts     # OIDC login, PKCE, token verification, session management
│   │   │   ├── config.ts   # Environment parsing and defaults
│   │   │   ├── db.ts       # MongoDB connection and schema indexes
│   │   │   ├── redis.ts    # Redis client initialization
│   │   │   ├── store.ts    # Storage layer, webhooks, outbox worker, sequencing, claims
│   │   │   └── index.ts    # HTTP endpoints, grader hooks, WebSocket upgrade handler
│   │   └── package.json
│   └── web/                # React 19 + TypeScript + Vite support inbox UI
│       ├── src/
│       │   ├── App.tsx          # Inbox view, conversation pane, claiming, real-time sync
│       │   ├── privateNotes.ts  # Web Crypto AES-256-GCM encryption utilities
│       │   └── style.css        # Responsive styling
│       └── package.json
├── harness/                # Assessment simulators and verification harness
├── DECISIONS.md            # Architectural decisions, trade-offs, and assumptions
├── PROTOCOL.md             # E2EE private notes cryptographic design and threat analysis
├── CHECK_REPORT.json       # Results of the latest npm run check:full run (75/75 points)
├── switchboard.json        # Grader entry point configuration
└── package.json            # Root workspace scripts
```

---

## Getting Started

### Prerequisites

* **Node.js:** `>= 22`
* **Docker & Docker Compose**

### 1. Setup Services

Start the database and simulator containers (MongoDB, Redis, Pigeon, Mock IdP, Paybox):

```bash
npm run up
```

Verify that all dependencies and ports are operational:

```bash
npm run doctor
```

Install backend and frontend dependencies:

```bash
npm run scaffold:install
```

### 2. Configuration

Default configuration is defined in `.env.example`. To override settings for your local machine, create a local `.env`:

```dotenv
PORT=4000
WEB_ORIGIN=http://localhost:5173
MONGO_URL=mongodb://localhost:27017/switchboard
REDIS_URL=redis://localhost:6379
PIGEON_URL=http://localhost:4010
OIDC_ISSUER=http://localhost:4020
```

*(Note: `.env` is ignored by Git to prevent leaking local configuration).*

### 3. Run the Development Application

Open two terminal windows:

**Terminal 1 — Backend API:**
```bash
npm run scaffold:server
```
*The server will start on `http://localhost:4000` (ready check: `http://localhost:4000/healthz`).*

**Terminal 2 — Frontend Application:**
```bash
npm run scaffold:web
```
*The React application will be available at `http://localhost:5173`.*

---

## Test Users (Mock IdP)

Sign in via the mock identity provider at `http://localhost:5173` using any of the simulated accounts:

| Name | User Sub | Workspaces | Role |
| :--- | :--- | :--- | :--- |
| **Asha Rao** (`asha@acme.test`) | `u_asha` | `ws_acme` | Admin |
| **Ben Ortiz** (`ben@acme.test`) | `u_ben` | `ws_acme` | Support Agent |
| **Chloe Martin** (`chloe@globex.test`) | `u_chloe` | `ws_globex` | Admin |
| **Dev Patel** (`dev@globex.test`) | `u_dev` | `ws_globex` | Support Agent |
| **Eli Novak** (`eli@contractor.test`) | `u_eli` | `ws_acme`, `ws_globex` | Support Agent (Multi-tenant) |

---

## Assessment & Testing Workflows

### Manual Simulation Tools

* **Trigger an inbound customer message:**
  ```bash
  npm run inbound -- ws_acme +14155550101 "Hello, I need help with my account"
  ```
* **Stop background message trickle:**
  ```bash
  npm run quiet
  ```
* **Restart background message trickle:**
  ```bash
  npm run drizzle
  ```
* **Inspect Pigeon carrier report:**
  ```bash
  npm run report
  ```

### Automated Grader Verification

> [!WARNING]
> Destructive Operation: The assessment checker (`npm run check` / `npm run check:full`) starts its own server instances behind an internal load balancer on port `4000` and resets MongoDB and Redis application data via `POST /__grader/reset`. Always stop `npm run scaffold:server` before executing the checker.

* **Run Quick Check (Level 1 only, ~90s):**
  ```bash
  npm run check
  ```
* **Run Full Assessment Suite (Levels 1, 2, 3, and 5, ~4m):**
  ```bash
  npm run check:full
  ```
  *Outputs results to `CHECK_REPORT.json`.*

### Code Quality & Build Verification

Run static typechecking and production bundling:

```bash
# Typecheck backend
npm --prefix scaffold/server run typecheck

# Typecheck frontend
npm --prefix scaffold/web run typecheck

# Build frontend production bundle
npm --prefix scaffold/web run build
```

---

## Key Documents

* [DECISIONS.md](./DECISIONS.md) — Technical trade-offs, architectural design choices, storage models, and known limitations.
* [PROTOCOL.md](./PROTOCOL.md) — End-to-end encryption specification, authenticated data structure, and threat analysis for private notes.
* [CHECK_REPORT.json](./CHECK_REPORT.json) — Full assessment grader log demonstrating 100% automated check pass score (75/75).
