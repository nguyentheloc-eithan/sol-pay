# Payment Infrastructure Platform

A Go-based distributed payment system built around double-entry accounting, idempotent transfers, and event-driven microservices.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?logo=google&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?logo=natsdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
/

> **Status:** Under active development. The diagrams below describe the target design. The platform has not yet undergone an external security audit or PCI DSS assessment.

## Overview

A payment system has to preserve financial integrity when requests are duplicated, services fail, networks drop, or transactions compete for the same funds. This platform is designed to meet those conditions, with a focus on:

- **Financial correctness:** balanced, auditable ledger operations.
- **Transaction reliability:** idempotency, concurrency control, recovery.
- **Service isolation:** each service owns its data and responsibilities.
- **Event-driven messaging:** durable, asynchronous communication.
- **Observability and security:** traceable workflows, least privilege.

## Architecture

Services communicate synchronously over gRPC and asynchronously through NATS JetStream.

```mermaid
flowchart TB
    Client["Clients / External Systems"]

    subgraph EDGE["Edge"]
        Gateway["API Gateway"]
    end

    subgraph SERVICES["Application Services"]
        Auth["Auth Service"]
        Wallet["Wallet Service"]
        Transfer["Transfer Service"]
        Notification["Notification Service"]
        Webhook["Webhook Service"]
    end

    subgraph INFRA["Infrastructure"]
        Redis[("Redis")]
        NATS[["NATS JetStream"]]
    end

    subgraph STORAGE["Persistence"]
        AuthDB[("Auth DB")]
        WalletDB[("Wallet DB")]
        TransferDB[("Transfer DB")]
    end

    Client --> Gateway
    Gateway --> Auth
    Gateway --> Wallet
    Gateway --> Transfer
    Gateway --> Redis

    Auth --> AuthDB
    Wallet --> WalletDB
    Transfer --> TransferDB
    Transfer --> Wallet

    Transfer --> NATS
    Wallet --> NATS
    NATS --> Notification
    NATS --> Webhook
```

| Service              | Responsibility                                   |
| -------------------- | ------------------------------------------------ |
| API Gateway          | External entry point and request routing         |
| Auth Service         | Identity, authentication, and token management   |
| Wallet Service       | Wallet accounts, balances, and ledger operations |
| Transfer Service     | Payment orchestration and transfer lifecycle     |
| Notification Service | Asynchronous notification delivery               |
| Webhook Service      | External event delivery and webhook management   |

## Core Design

### Double-entry ledger

Every completed transfer produces balanced debit and credit entries. The ledger is append-only: corrections are made with new entries, never by editing history.

```mermaid
flowchart TD
    T["Transfer: 100 USD"] --> D["Debit Account A: -100"]
    T --> C["Credit Account B: +100"]
    D --> V{"Entries sum to 0?"}
    C --> V
    V -->|Yes| S["Transaction balanced"]
    V -->|No| E["Reject transaction"]
```

### Payment lifecycle

A payment is a state machine, not a single database update.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATING
    VALIDATING --> REJECTED
    VALIDATING --> PROCESSING
    PROCESSING --> COMPLETED
    PROCESSING --> FAILED
    FAILED --> RETRYING
    RETRYING --> PROCESSING
    COMPLETED --> [*]
    REJECTED --> [*]
```

### Idempotency

Clients retry on timeouts, so transfer requests carry an idempotency key. A repeated key returns the original result instead of moving money twice. The key record and the financial operation are persisted in the same database transaction.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant T as Transfer Service
    participant D as Database

    C->>G: POST /transfers + Idempotency-Key
    G->>T: Create transfer
    T->>D: Check idempotency key

    alt New request
        D-->>T: Not found
        T->>D: Execute transaction
        T-->>G: Transfer result
        G-->>C: Success
    else Duplicate request
        D-->>T: Existing result
        T-->>G: Original result
        G-->>C: Same response as the first call
    end
```

### Events and the Transactional Outbox

State changes and their events are written in one database transaction (outbox), then published to NATS JetStream. Delivery is at-least-once, so consumers must be idempotent.

```mermaid
flowchart LR
    A["Transfer Service"] --> B["Outbox"]
    B --> C["NATS JetStream"]
    C --> D["Notification Consumer"]
    C --> E["Webhook Consumer"]
```

### Saga coordination

Multi-service workflows use the Saga pattern with explicit compensation steps, rather than a distributed database transaction.

```mermaid
flowchart TD
    A["Validate request"] --> B["Reserve funds"]
    B --> C["Execute transfer"]
    C --> D["Commit ledger"]
    D --> E["Publish event"]

    B -. failure .-> R["Release reservation"]
    C -. failure .-> R
    D -. failure .-> R
```

## Data Model

PostgreSQL is the transactional store, and each service owns its own database. The model below is conceptual; the actual schemas live in each service's migrations.

```mermaid
erDiagram
    USERS ||--o{ WALLETS : owns
    WALLETS ||--o{ ACCOUNTS : contains
    TRANSFERS ||--|{ LEDGER_ENTRIES : generates
    ACCOUNTS ||--o{ LEDGER_ENTRIES : records
    TRANSFERS ||--o| IDEMPOTENCY_KEYS : protected_by
    TRANSFERS ||--o{ OUTBOX_EVENTS : produces
```

Financial data rules:

- Store amounts as integer minor units, never floating point.
- Always pair an amount with its currency.
- Enforce critical invariants with database constraints.
- Change balances only through controlled ledger workflows.

## Security Approach

| Area                  | Approach                                  |
| --------------------- | ----------------------------------------- |
| Authentication        | JWT with refresh tokens                   |
| Authorization         | Role-based access control                 |
| Passwords             | Strong salted hashing                     |
| Service communication | Mutual TLS                                |
| API protection        | Request validation and rate limiting      |
| Database              | Least-privilege roles                     |
| Webhooks              | Signature verification                    |
| Secrets               | Injected via environment, never committed |

Logs must never contain credentials, tokens, or sensitive financial data.

## Observability

Services emit distributed traces (OpenTelemetry, Jaeger), metrics (Prometheus, Grafana), and structured JSON logs with correlation and trace IDs.

## Technology Stack

| Category      | Technology                                 |
| ------------- | ------------------------------------------ |
| Language      | Go                                         |
| Database      | PostgreSQL, sqlc, pgx                      |
| Cache         | Redis                                      |
| RPC           | gRPC, Protocol Buffers                     |
| Messaging     | NATS JetStream                             |
| Packaging     | Docker, Kubernetes, Helm                   |
| Observability | OpenTelemetry, Prometheus, Grafana, Jaeger |
| Testing       | Testcontainers, k6                         |
| CI            | GitHub Actions                             |

## Repository Layout

```text
.
├── gateway/
├── auth-service/
├── wallet-service/
├── transfer-service/
├── notification-service/
├── webhook-service/
├── contracts/proto/
├── infrastructure/
├── deployments/
├── observability/
├── tests/
└── docs/
```

Each service is an independent Go module with its own configuration and lifecycle. Setup instructions and required environment variables are documented in each service's README.

## Design Principles

- **Correctness over convenience:** every operation preserves accounting invariants.
- **Explicit boundaries:** services interact only through defined contracts.
- **Failure is normal:** retries, duplicates, and timeouts are expected.
- **Observable by design:** workflows are traceable across services.
- **Verifiable:** behavior is covered by automated tests.
