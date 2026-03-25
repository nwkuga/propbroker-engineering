# PropBroker

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)](https://postgresql.org)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-red)](https://sqlalchemy.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

**A production-grade algorithmic trading platform for Prop Trading Firm challenge automation.**

PropBroker automates the entire lifecycle of prop trading — from challenge execution through funded account management — using a dual-leg trade strategy that hedges risk across two independent MT5 terminals simultaneously.

> This repository showcases the system architecture, design decisions, and engineering challenges. Source code is proprietary.

---

## What I Built

PropBroker is a complete backend platform that:

- **Executes dual-leg trades atomically** across two MT5 terminals: one on the prop firm account (controlled drawdown), one on a personal broker account (real profit extraction)
- **Manages the full prop cycle lifecycle** from CHALLENGE phase through FUNDED phase, with automatic transition detection and phase-specific risk parameters
- **Monitors positions in real time** at 2-second intervals with automatic burn detection and Telegram notifications
- **Exposes a 50+ endpoint REST API** serving a single-page dashboard (14,000+ lines of frontend code) with live equity charts, KPI cards, and cycle management
- **Connects MT5 terminals remotely** via a custom WebSocket agent (v3) that runs as a system service on any Windows machine
- **Handles concurrency and race conditions** in a multi-user environment with per-cycle database locks
- **Manages subscriptions, payouts, and cash flow** with Stripe integration and Fernet-encrypted payment details

### Scale

| Metric | Value |
|--------|-------|
| Backend lines of code | ~15,000 |
| Frontend lines of code | ~14,000 |
| REST API endpoints | 50+ |
| Database tables | 20+ |
| Alembic migrations | 35+ |
| Background services | 5 |
| Position monitor polling | 2 seconds |
| Dual-leg execution latency | < 200ms |

---

## Architecture Overview

```
                        ┌─────────────────────────────────┐
                        │         Browser / Dashboard      │
                        │  Single-Page HTML/CSS/JS (14k)   │
                        │  WebGL + Canvas + Chart.js       │
                        └────────────┬────────────────────┘
                                     │ HTTPS REST + WebSocket
                        ┌────────────▼────────────────────┐
                        │         FastAPI Backend          │
                        │  ┌──────────┐  ┌─────────────┐  │
                        │  │  50+ API │  │  WebSocket  │  │
                        │  │ Routers  │  │  WS Hub     │  │
                        │  └────┬─────┘  └──────┬──────┘  │
                        │       │                │         │
                        │  ┌────▼────────────────▼──────┐  │
                        │  │        Service Layer        │  │
                        │  │  CycleService │ TradeExec   │  │
                        │  │  StatsService │ PayoutSvc   │  │
                        │  └────┬────────────────────────┘  │
                        │       │                            │
                        │  ┌────▼──────────┐  ┌──────────┐  │
                        │  │  Repository   │  │ MT5 Con- │  │
                        │  │  Layer (15)   │  │  nector  │  │
                        │  └────┬──────────┘  └────┬─────┘  │
                        └───────┼──────────────────┼────────┘
                                │                  │
               ┌────────────────▼──┐    ┌──────────▼──────────────┐
               │    PostgreSQL 16   │    │    MT5 Routing Layer     │
               │  20+ tables        │    │  1. WS Agent (remote)    │
               │  JSONB + UUID      │    │  2. HTTP Bridge (ngrok)  │
               │  35+ migrations    │    │  3. Local terminal       │
               └────────────────────┘    └──────────────────────────┘
                                                    │
                         ┌──────────────────────────┴───────────────┐
                         │                                           │
              ┌──────────▼──────────┐               ┌───────────────▼──┐
              │   MT5 Terminal A    │               │  MT5 Terminal B   │
              │   (Prop Firm)       │               │  (Personal Broker)│
              │   FundedNext 100k   │               │  TMGM             │
              └─────────────────────┘               └──────────────────┘

              ┌──────────────────────────────────────────────────────┐
              │              Background Services                       │
              │  ┌─────────────────┐  ┌──────────────────────────┐   │
              │  │ Telegram Bot    │  │  FastPositionMonitor     │   │
              │  │ (python-tg-bot) │  │  2s polling, burn detect │   │
              │  └─────────────────┘  └──────────────────────────┘   │
              │  ┌─────────────────┐  ┌──────────────────────────┐   │
              │  │ Broker Selector │  │  Arbitrage Bot           │   │
              │  │ (Streamlit GUI) │  │  (async + rollback)      │   │
              │  └─────────────────┘  └──────────────────────────┘   │
              └──────────────────────────────────────────────────────┘
```

---

## Key Engineering Challenges

### 1. Atomic Dual-Leg Execution with Rollback

The core of PropBroker is a trade execution that must open two positions — on two different MT5 terminals, across two different brokers — in a way that is either fully committed or fully rolled back.

MT5 does not support distributed transactions. The solution: a carefully ordered execution sequence with explicit state checkpoints, idempotency guards, and a compensation pattern for partial failures.

A `SELECT FOR UPDATE` database lock ensures only one execution can proceed per cycle at a time. If the broker leg fails after the prop leg is filled, the system automatically closes the prop position and records the failure — never leaving the user in a one-sided exposure.

See [docs/engineering-challenges.md#race-conditions](docs/engineering-challenges.md) for the full design.

### 2. Dynamic SL/TP Calculation (Burn Mode)

Standard prop trading uses fixed risk-reward ratios. PropBroker uses a **dynamic RR system** during CHALLENGE phase:

```
rr = (challenge_target - current_prop_equity) / prop_loss_per_trade
```

As the challenge target approaches, the TP moves further away — concentrating remaining risk budget into fewer, larger-reward trades. This is the mathematically optimal strategy when you are constrained by both a minimum profit target and a maximum drawdown.

In FUNDED phase, a fixed RR from the `TradingConfig` replaces the dynamic formula.

The `k_ratio` parameter (broker_profit / prop_loss) scales broker lot size relative to prop lot size, factoring in live spread at execution time:

```
effective_distance = sl_distance - live_spread
lots_broker = broker_profit / (effective_distance × profit_per_point)
```

### 3. MT5 Process-Wide Library Constraint

The MetaTrader5 Python library can only connect to **one terminal per process**. Dual-terminal trading requires two separate connection contexts managed without conflicts.

The solution is a `TerminalConnector` abstract interface with three concrete implementations: local MT5, HTTP bridge (ngrok), and WebSocket agent. A routing layer selects the appropriate connector per account on every operation, enabling seamless multi-terminal execution within a single process.

### 4. WebSocket Agent Protocol (v3)

Running the MT5 terminal locally on the server is impossible in production (MT5 requires a Windows GUI). The solution: a lightweight Python agent that runs as a **Windows system service** (via NSSM) on the user's own machine.

The agent maintains a persistent WebSocket connection to the backend, accepts RPC-style commands, and streams real-time position and account data back. It features:
- One-click installation: backend generates a signed token, packages it into a ZIP, user double-clicks
- Auto-start via Windows Task Scheduler
- System tray icon for visibility
- Token format: `PB1_<base64({url, uid, key})>` — self-contained, no manual config

### 5. Financial Phase State Machine

Each prop trading cycle moves through a two-dimensional state space:

- **Operational status**: IDLE → RUNNING → PAUSED → COMPLETED / FAILED
- **Financial phase**: CHALLENGE → FUNDED
- **Funded sub-mode**: PAYOUT_MODE / MAINTENANCE_MODE

Every dimension has its own set of valid `TradingConfig` parameters. A missing config for the current phase is a hard error — the system refuses to execute a trade rather than use the wrong parameters.

Full state diagram in [docs/state-machine.md](docs/state-machine.md).

### 6. Multi-Tenant Security on MT5 Operations

Every MT5 operation goes through three ownership verification layers:
1. JWT auth → user identity
2. Account ownership → account belongs to authenticated user
3. Cycle ownership → cycle belongs to same user and references the verified account

This prevents any cross-tenant data leak even if a request is crafted to reference another user's resources. All DB queries include `user_id` predicates; there are no admin-bypass shortcuts in the execution path.

---

## Tech Stack & Justifications

| Layer | Technology | Why |
|-------|-----------|-----|
| API framework | FastAPI | Async-native, automatic OpenAPI docs, Pydantic validation at the boundary |
| ORM | SQLAlchemy 2.0 | Mature, explicit, supports `SELECT FOR UPDATE` needed for race condition handling |
| Database | PostgreSQL 16 | ACID transactions, JSONB for flexible metadata, UUID primary keys, proven at scale |
| Migrations | Alembic | Version-controlled schema changes, essential for zero-downtime deploys |
| Bot | python-telegram-bot | Async handlers, clean update routing, battle-tested in prod |
| MT5 bridge | Custom WebSocket | Only viable option: MT5 requires Windows GUI, backend runs Linux/VPS |
| Auth | JWT + bcrypt | Stateless, horizontally scalable; bcrypt for password hashing |
| Encryption | Fernet (cryptography) | Symmetric encryption for MT5 passwords and payment details at rest |
| Task runner | asyncio + daemon threads | asyncio for I/O-bound API work; threads for MT5 polling (blocking C library) |
| Deployment | NSSM + Nginx | Windows service management for MT5 agents; Nginx for reverse proxy + SSL |

### Why FastAPI over Django/Flask?

Django's ORM and admin would add unnecessary coupling. Flask lacks native async support. FastAPI gives async-first handlers, automatic request validation via Pydantic, and OpenAPI generation — all critical for a 50+ endpoint API that talks to both MT5 (blocking) and async database operations.

### Why PostgreSQL over MongoDB?

The data model is relational at its core: users own profiles, profiles have cycles, cycles have trade intents, intents have legs, legs have accounts. Referential integrity and `SELECT FOR UPDATE` row-level locking are not optional when handling real money. JSONB columns (meta_json on trade legs, rules_json on prop templates) handle the flexible metadata without sacrificing ACID guarantees.

---

## System Modules

```
propbroker/
├── app/
│   ├── api/v1/             # 25+ route modules (auth, cycles, execution, payouts...)
│   ├── services/           # Business logic (trade_execution, cycle, payout, stats...)
│   ├── services/mt5/       # MT5 connector abstractions + routing
│   ├── repositories/       # 15 repository classes, one per aggregate
│   ├── infrastructure/
│   │   ├── database/       # SQLAlchemy models, Alembic migrations
│   │   └── security/       # JWT, Fernet, RBAC
│   ├── domain/             # Value objects, enums, state machine rules
│   └── core_engine/        # Position sizing, risk calculator, validators
├── bot/
│   ├── telegram_bot.py     # 2,000+ line async Telegram handler
│   └── position_monitor.py # FastPositionMonitor (2s daemon thread)
├── broker_selector/        # Standalone broker scoring + GUI (Streamlit)
│   └── arbitrage/          # Broker-to-broker arbitrage bot
├── static/                 # Single-page dashboard (14,000+ lines)
└── propbroker_agent_v3.py  # Standalone Windows agent (pystray + WS)
```

---

## Screenshots

> Dashboard and bot screenshots are available on request. The system handles real money; public screenshots are kept minimal to avoid exposing operational details.

**Dashboard panels:**
- Live equity curves (PROP vs BROKER, dual Y-axis)
- Drawdown gauge with burn proximity indicator
- Trade history with per-leg P&L
- Cycle wizard (new cycle setup in 4 steps)
- Admin panel (user management, subscription control, analytics)
- Cash flow ledger (deposits, withdrawals, payouts)

**Telegram bot commands:**
- `/status` — current phase, equity, open positions
- `/trade` — execute dual-leg trade with confirmation prompt
- `/burn` — trigger burn mode (final trade optimization)
- `/close` — close all positions

---

## About Me

I'm Roberto — a self-taught developer who moved into algorithmic trading after years of manual prop trading. PropBroker is the system I wished existed when I started: one that handles the mechanical execution, risk management, and record-keeping so the trader can focus on strategy.

This project was built over approximately 3 months of evenings and weekends, iterated through 7 major milestones (M1–M7) from basic dual-leg execution to a multi-tenant SaaS with Stripe subscriptions and remote MT5 agent deployment.

**What this demonstrates:**
- Designing and building a complete production backend from scratch
- Making and documenting real architectural trade-offs under real constraints
- Building for reliability first: idempotency, rollback, fail-fast validation
- Understanding the domain deeply enough to model it correctly

---

## Documentation

- [Architecture Deep Dive](docs/architecture.md)
- [State Machine & Cycle Lifecycle](docs/state-machine.md)
- [Engineering Challenges](docs/engineering-challenges.md)
- [Data Model](docs/data-model.md)
- [Security Architecture](docs/security.md)
- [Production Deployment](docs/deployment.md)
- [System Metrics](docs/metrics.md)

---

*PropBroker is proprietary software. This repository documents the architecture and engineering decisions for portfolio purposes.*
