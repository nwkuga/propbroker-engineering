# Data Model

## Entity-Relationship Overview

```mermaid
erDiagram
    USERS {
        uuid id PK
        string email UK
        string role
        string subscription_status
        string subscription_plan
        string telegram_chat_id
        boolean expert_access
        boolean ai_enabled
        boolean approved
    }

    PROP_TEMPLATES {
        uuid id PK
        string name
        string provider
        jsonb rules_json
        string version
    }

    PROP_PROFILES {
        uuid id PK
        uuid user_id FK
        uuid template_id FK
        string name
        numeric capital
        numeric target_pct
        numeric max_dd_pct
        numeric daily_dd_pct
        string dd_type
        numeric profit_split_pct
        numeric fee_cp
    }

    TRADING_CONFIGS {
        uuid id PK
        uuid user_id FK
        string name
        numeric prop_loss_per_trade
        numeric broker_profit_per_trade
        numeric k_ratio
        numeric rr_ratio
        string sync_mode
        integer sync_timeout_sec
        string recovery_policy
    }

    AGENT_TOKENS {
        uuid id PK
        uuid user_id FK
        string auth_key_hash
        string label
        boolean is_active
        string agent_version
        string agent_ip
    }

    ACCOUNTS {
        uuid id PK
        uuid user_id FK
        uuid agent_token_id FK
        string type
        string platform
        string login_ref
        text password_encrypted
        string terminal_path
        string bridge_url
        string status
    }

    FUNDED_PACKAGES {
        uuid id PK
        uuid user_id FK
        uuid prop_profile_id FK
        uuid payout_trading_config_id FK
        uuid maintenance_trading_config_id FK
        string name
    }

    CYCLES {
        uuid id PK
        uuid user_id FK
        uuid prop_profile_id FK
        uuid trading_config_id FK
        uuid prop_account_id FK
        uuid broker_account_id FK
        string status
        string financial_phase
        string funded_mode
        string funded_trading_config_id
        string maintenance_trading_config_id
        datetime funded_at
        numeric initial_equity
        string parent_cycle_id
        string strategy_type
    }

    PHASE_HISTORY {
        uuid id PK
        uuid cycle_id FK
        string from_phase
        string to_phase
        string trigger
        jsonb meta_json
        datetime created_at
    }

    TRADE_INTENTS {
        uuid id PK
        uuid cycle_id FK
        string symbol
        string side
        string status
        integer sync_timeout_sec
        string sync_result
        jsonb meta_json
    }

    TRADE_LEGS {
        uuid id PK
        uuid trade_intent_id FK
        uuid account_id FK
        string leg_type
        numeric volume
        numeric sl_price
        numeric tp_price
        string order_id
        string fill_status
        numeric pnl
        jsonb meta_json
    }

    TRANSACTIONS {
        uuid id PK
        uuid cycle_id FK
        string event_type
        uuid ref_trade_intent_id FK
        numeric delta_prop
        numeric delta_broker
        numeric equity_prop_after
        numeric equity_broker_after
    }

    SNAPSHOTS {
        uuid id PK
        uuid cycle_id FK
        datetime time
        numeric equity_prop
        numeric equity_broker
        numeric dd_buffer_pct
        numeric burn_proximity_pct
        string phase
    }

    PAYOUTS {
        uuid id PK
        uuid cycle_id FK
        uuid user_id FK
        numeric amount_requested
        string payout_method
        text payment_details_encrypted
        string status
        datetime requested_at
        datetime approved_at
        uuid approved_by FK
    }

    SAFETY_FLAGS {
        uuid id PK
        uuid cycle_id FK
        string flag_type
        string severity
        text reason
        boolean is_active
    }

    USERS ||--o{ PROP_PROFILES : owns
    USERS ||--o{ TRADING_CONFIGS : owns
    USERS ||--o{ ACCOUNTS : owns
    USERS ||--o{ CYCLES : owns
    USERS ||--o{ AGENT_TOKENS : owns
    USERS ||--o{ FUNDED_PACKAGES : owns

    PROP_TEMPLATES ||--o{ PROP_PROFILES : instantiates

    PROP_PROFILES ||--o{ CYCLES : guides
    TRADING_CONFIGS ||--o{ CYCLES : configures

    ACCOUNTS ||--o{ CYCLES : prop_account
    ACCOUNTS ||--o{ CYCLES : broker_account
    AGENT_TOKENS ||--o{ ACCOUNTS : connects

    FUNDED_PACKAGES ||--o{ CYCLES : applied_at_funding

    CYCLES ||--o{ PHASE_HISTORY : records
    CYCLES ||--o{ TRADE_INTENTS : generates
    CYCLES ||--o{ TRANSACTIONS : ledger
    CYCLES ||--o{ SNAPSHOTS : timeseries
    CYCLES ||--o{ PAYOUTS : requests
    CYCLES ||--o{ SAFETY_FLAGS : raises

    TRADE_INTENTS ||--o{ TRADE_LEGS : has
    TRADE_INTENTS ||--o{ TRANSACTIONS : references
    ACCOUNTS ||--o{ TRADE_LEGS : executes
```

---

## Key Design Decisions

### UUID Primary Keys

All tables use UUID v4 as the primary key, stored as `VARCHAR(36)` rather than a native UUID type. This choice was made for compatibility across SQLAlchemy, PostgreSQL, and Python without dialect-specific handling.

The downside is slightly larger indexes compared to integer PKs. The upside: IDs are safe to expose in URLs (no enumeration), generated client-side if needed, and collision-resistant across distributed components.

### JSONB for Flexible Metadata

Three types of JSONB usage:

1. **`meta_json` on trade legs and intents**: stores broker-specific order metadata, spread at fill time, MT5 order comments. These fields vary by broker and MT5 version — JSONB avoids migrations for every new metadata field.

2. **`rules_json` on prop templates**: each prop firm has different rule structures (some have daily DD, some don't; some have minimum trading days, some don't). JSONB stores the rule set; the application validates against it at cycle start.

3. **`config_json` on strategy states**: strategy-specific configuration overrides stored per-cycle.

The rule: if a field is always present and always queried, it's a column. If it's optional, varies by type, or only read to display to the user, it goes in JSONB.

### No Soft-Delete on Core Entities

Cycles, trade intents, and trade legs are never deleted — they're immutable audit records. Status transitions (COMPLETED, FAILED) are the terminal states.

Users and accounts use a boolean `is_active` flag rather than deletion. This preserves the referential integrity of historical cycle data.

### Enum Storage as Strings

SQLAlchemy enums are stored as `VARCHAR` (not native PostgreSQL ENUM types). Native PG enums require an `ALTER TYPE ... ADD VALUE` migration to add new values, which is non-transactional. String enums can have new values added by simply using them — no DDL required.

The downside is no DB-level validation. The application layer (Pydantic schemas) enforces valid enum values at the API boundary.

### Financial Precision with Numeric(15, 2)

All monetary values use `Numeric(15, 2)` — exact decimal arithmetic, not floating point. Python's `Decimal` type maps to this column type automatically via SQLAlchemy. No floating point rounding errors in P&L calculations.

Percentage columns that can exceed ±999.99% (e.g., `dd_buffer_pct`, `burn_proximity_pct`) use `Numeric(8, 2)` to prevent overflow when equity moves far from baseline.

### The Transactions Table as a Ledger

Every financial event (trade open, trade close, payout, deposit, withdrawal) writes a row to `transactions` with:
- `delta_prop`: equity change on the prop account
- `delta_broker`: equity change on the broker account
- `equity_prop_after` / `equity_broker_after`: running balance after the event

This is a double-entry-style append-only ledger. Recalculating account equity from scratch is always possible by replaying the ledger. This makes debugging equity discrepancies straightforward: walk the ledger forward from the initial balance.

---

## Indexing Strategy

Critical read paths and their supporting indexes:

| Query Pattern | Index |
|--------------|-------|
| Active cycles for a user | `(user_id, status)` on cycles |
| Phase history for a cycle ordered by time | `(cycle_id, created_at)` on phase_history |
| Trade intents for a cycle ordered by time | `(cycle_id, requested_at)` on trade_intents |
| Trade legs for an intent | `(trade_intent_id)` on trade_legs |
| Snapshots for equity chart | `(cycle_id, time)` on snapshots |
| Transactions ledger replay | `(cycle_id, created_at)` on transactions |
| Agent tokens by active status | `(is_active)` on agent_tokens |
| Financial phase filtering | `(financial_phase)` on cycles |
| Trade leg fill status | `(fill_status)` on trade_legs |

The unique constraint `(trade_intent_id, leg_type)` on trade_legs enforces the business rule that each intent has exactly one PROP leg and one BROKER leg — enforced at the database level, not just application level.

---

## Migration History

The schema evolved through 35+ Alembic migrations corresponding to 7 development milestones:

| Migration Group | What Changed |
|----------------|-------------|
| M1 (initial) | Core tables: users, accounts, prop_profiles, cycles, trade_intents, trade_legs, transactions |
| M2 | Strategy tables, safety flags, phase history |
| M3 | Trading configs, sync modes, recovery policies |
| M4 | Payout workflow extension, payment_details_encrypted |
| M5 | Strategy tables, signals, indicators, backtests |
| Financial phases | financial_phase, funded_mode, maintenance_trading_config_id on cycles |
| Agent v2/v3 | agent_tokens, pairing_codes tables |
| Subscription | subscription_status, subscription_plan, subscription_expires_at on users |
| Cash flow | Ledger events, deposit/withdrawal types |
| Performance | Indexes on financial_phase, funded_mode, trade_legs.fill_status |

Each migration is named with a timestamp prefix (`YYYYMMDD_HHMM_description`) for chronological ordering and a short description for at-a-glance review.
