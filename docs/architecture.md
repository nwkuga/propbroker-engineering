# System Architecture

## Overview

PropBroker follows a layered architecture with clear separation between the API boundary, business logic, and infrastructure. The guiding principle is **dependency inversion**: higher layers depend on abstractions, not on MT5, PostgreSQL, or Telegram directly.

```mermaid
graph TD
    subgraph Clients
        BROWSER[Browser Dashboard]
        TGBOT[Telegram Bot]
        AGENT[MT5 Agent v3]
    end

    subgraph API["FastAPI Backend (uvicorn)"]
        ROUTER[API Routers v1]
        WSAGENT[WebSocket Hub]
        MIDDLEWARE[Auth + Rate Limiting]
        SERVICES[Service Layer]
        REPOS[Repository Layer]
    end

    subgraph Infrastructure
        PG[(PostgreSQL 16)]
        MT5LOCAL[Local MT5]
        MT5REMOTE[Remote MT5 via WS]
        MT5BRIDGE[MT5 HTTP Bridge]
    end

    subgraph BackgroundServices
        MONITOR[FastPositionMonitor 2s]
        BOTLOOP[Bot Alert Loop 5min]
    end

    BROWSER -->|HTTPS REST| ROUTER
    TGBOT -->|python-telegram-bot| SERVICES
    AGENT -->|WebSocket| WSAGENT

    ROUTER --> MIDDLEWARE
    MIDDLEWARE --> SERVICES
    WSAGENT --> SERVICES
    SERVICES --> REPOS
    REPOS --> PG
    SERVICES --> MT5LOCAL
    SERVICES --> MT5REMOTE
    SERVICES --> MT5BRIDGE

    MONITOR --> SERVICES
    BOTLOOP --> SERVICES
```

---

## Component Responsibilities

### API Layer (`app/api/v1/`)

Twenty-five route modules, each responsible for a single aggregate or feature area:

| Module | Responsibility |
|--------|---------------|
| `auth.py` | JWT issuance, refresh, user registration |
| `cycles.py` | Cycle CRUD, phase transitions, phase-status endpoint |
| `execution.py` | Dual-leg trade trigger, confirm-funded, confirm-burn |
| `payouts.py` | Payout request workflow (REQUESTED → APPROVED → PROCESSED → COMPLETED) |
| `accounts.py` | MT5 account registration, connection status |
| `ws_agent.py` | WebSocket upgrade, agent command routing |
| `statistics.py` | Drawdown, win rate, equity history |
| `cashflow.py` | Deposits, withdrawals, P&L ledger |
| `subscription.py` | Subscription enforcement, Stripe webhook |
| `admin.py` | User management, system analytics |

The routers are thin: they validate the request shape (Pydantic), extract the authenticated user, delegate to the service layer, and return the response. No business logic lives in routers.

### Service Layer (`app/services/`)

```mermaid
graph LR
    TE[trade_execution_service] -->|calculates| RC[risk_calculator]
    TE -->|reads phase| CS[cycle_service]
    TE -->|connects| MT5[mt5_connector]
    TE -->|writes| TR[trade_repository]
    CS -->|transitions| SM[state_machine]
    CS -->|reads rules| RV[rules_validation_service]
    STATS[statistics_service] -->|reads| SR[snapshot_repository]
    BAL[balance_tracking_service] -->|reads| MT5
    BAL -->|writes| SR
```

`trade_execution_service.py` is the most critical service. It orchestrates:
1. Pre-flight checks (`_assert_phase_tc_complete`, daily budget check)
2. SL/TP calculation (`_calculate_sl_tp_from_volume`, dynamic RR)
3. Dual-leg execution with per-leg rollback
4. Transaction ledger update
5. Snapshot write

### Repository Layer (`app/repositories/`)

Fifteen repositories, one per aggregate root. All queries include `user_id` filters — no query ever returns records from multiple users. Repositories accept a SQLAlchemy `Session` injected by the API's `Depends()` chain.

No raw SQL is used; all queries go through SQLAlchemy ORM or `select()` expressions. This keeps the query layer testable with any dialect and auditable by reading Python, not SQL strings.

### MT5 Connector Routing (`app/services/mt5/`)

The MT5 Python library is process-wide and can only talk to one terminal at a time. The routing layer solves this:

```mermaid
graph TD
    REQUEST[Any MT5 Operation] --> ROUTER{_get_mt5_connector}
    ROUTER -->|agent_token set| WS[WsConnector WebSocket]
    ROUTER -->|bridge_url set| HTTP[RemoteMT5Connector HTTP]
    ROUTER -->|local path set| LOCAL[Mt5Connector direct]
    WS --> AGENT[Remote Windows Machine]
    HTTP --> BRIDGE[ngrok HTTP bridge]
    LOCAL --> TERMINAL[Local MT5 terminal64.exe]
```

`TerminalConnector` is an abstract base class. All three implementations expose the same interface: `connect()`, `disconnect()`, `place_order()`, `close_position()`, `get_account_info()`, `get_positions()`. The service layer never knows which connector is in use.

This made testing straightforward: `MockConnector` implements the same ABC, injected in tests without touching a real terminal.

### Domain Layer (`app/domain/`)

Value objects and enums that capture the business vocabulary:

- `CycleStatus`: IDLE, RUNNING, PAUSED, COMPLETED, FAILED
- `Phase` (financial): CHALLENGE, FUNDED
- `FundedMode`: PAYOUT_MODE, MAINTENANCE_MODE
- `AccountType`: PROP, BROKER
- `SyncMode`: PARALLEL, SEQUENTIAL, PROP_FIRST, BROKER_FIRST
- `RecoveryPolicy`: CLOSE_ALL, CLOSE_PROP, CLOSE_BROKER, MANUAL

These enums are stored as strings in PostgreSQL (not native DB enums) so migrations can add values without a full table rebuild.

---

## Key Design Decisions

### FastAPI over Django/Flask

Django would impose its ORM and auth system, both replaced by SQLAlchemy and a custom JWT layer. Flask is sync-only, which would force workarounds for the mix of async API handlers and blocking MT5 calls. FastAPI provides async-native handlers, automatic Pydantic validation at the request boundary, and dependency injection — without prescribing ORM or auth implementation.

### PostgreSQL over MongoDB

The core data model is strongly relational: `users → prop_profiles → cycles → trade_intents → trade_legs → accounts`. Each relationship has referential integrity requirements. `SELECT FOR UPDATE` row-level locking on cycles is essential for the race condition prevention in dual-leg execution. MongoDB provides neither guarantee.

JSONB columns (`meta_json` on trade legs, `rules_json` on prop templates) handle the fields that genuinely vary — without schema migrations every time a new exchange adds a metadata field.

### WebSocket Agent over HTTP Bridge

The original design used an HTTP bridge via ngrok: the backend sent HTTP requests to a tunnel that forwarded to a local Flask server talking to MT5. This worked but had two problems:

1. ngrok sessions expire; re-tunneling requires manual intervention
2. The request-response round trip adds ~100–300ms latency per MT5 call

The WebSocket agent inverts the connection: the agent initiates a persistent WS connection to the backend, which can then push commands at any time. Combined with a token-based authentication and a one-click Windows installer, this became transparent to the end user.

### Asyncio + Daemon Threads

The API layer is fully async (uvicorn + asyncio event loop). MT5 operations are blocking C-extension calls — they cannot be awaited. The solution: `asyncio.get_event_loop().run_in_executor(None, blocking_mt5_call)` offloads them to a thread pool without blocking the event loop.

The position monitor and bot alert loop run as daemon threads, independent of the event loop, and communicate results back via async queue when they need to trigger notifications.

---

## Data Flow: Dual-Leg Trade Execution

```mermaid
sequenceDiagram
    participant User
    participant API
    participant TradeExec
    participant DB
    participant MT5_PROP
    participant MT5_BROKER

    User->>API: POST /cycles/{id}/execute-trade
    API->>DB: SELECT FOR UPDATE cycle
    DB-->>API: cycle locked

    API->>TradeExec: execute_dual_leg_trade()
    TradeExec->>DB: _assert_phase_tc_complete()
    TradeExec->>TradeExec: _get_dynamic_rr_ratio()
    TradeExec->>TradeExec: _calculate_sl_tp_from_volume()
    TradeExec->>DB: create TradeIntent (PENDING)

    TradeExec->>MT5_PROP: place_order(lots, sl, tp)
    MT5_PROP-->>TradeExec: fill confirmed

    TradeExec->>DB: update TradeLeg PROP (FILLED)

    TradeExec->>MT5_BROKER: place_order(lots_broker, sl_broker, tp_broker)
    alt Broker fill success
        MT5_BROKER-->>TradeExec: fill confirmed
        TradeExec->>DB: update TradeLeg BROKER (FILLED)
        TradeExec->>DB: update TradeIntent (COMPLETED)
        TradeExec->>DB: write Transaction ledger entry
        TradeExec->>DB: write Snapshot
    else Broker fill failure
        MT5_BROKER-->>TradeExec: error
        TradeExec->>MT5_PROP: close_position(prop_order_id)
        TradeExec->>DB: update TradeIntent (FAILED)
        TradeExec-->>API: raise ExecutionError
    end

    API-->>User: 200 OK or 4xx/5xx
```

---

## Infrastructure Topology

```
                    Internet
                       │
               ┌───────▼────────┐
               │   Nginx (VPS)  │
               │   SSL Termination│
               │   Reverse Proxy  │
               └───────┬────────┘
                       │
               ┌───────▼────────┐
               │  FastAPI App   │
               │  (uvicorn)     │
               │  Port 8000     │
               └───────┬────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼───────┐             ┌───────▼───────┐
│  PostgreSQL   │             │  MT5 Agent    │
│  Docker       │             │  (user's PC)  │
│  Port 5432    │             │  WS → :8000   │
└───────────────┘             └───────────────┘
```

---

## Broker Selector Module

A standalone module (`broker_selector/`) that is independent of the core trading system:

- **Scoring engine**: rates brokers across 4 dimensions — Cost (35%), Execution (30%), Margin (20%), Operations (15%)
- **Discovery**: scrapes broker registry data and stores in JSON files
- **Pairing**: generates optimal pairs (P1/P2/P3) and triplets (T1/T2/T3) from the scored registry
- **GUI**: Streamlit interface on port 8501
- **CLI**: `python -m broker_selector.cli [discover|run|score|update|list|seeds]`

The arbitrage sub-module (`broker_selector/arbitrage/`) is a separate bot that executes broker-to-broker trades using margin-target formulas rather than the equity-based strategy of the main system.
