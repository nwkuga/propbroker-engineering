# Cycle Lifecycle & State Machine

## Overview

A **Cycle** is the core operational entity in PropBroker. It represents one complete trading engagement: from accepting a prop firm challenge through earning and paying out funded profits (or failing the challenge).

Each cycle has **three independent state dimensions** that together define what operations are permitted and which parameters are active.

---

## State Dimensions

### Dimension 1: Operational Status

```mermaid
stateDiagram-v2
    [*] --> IDLE : cycle created
    IDLE --> RUNNING : start()
    RUNNING --> PAUSED : pause()
    RUNNING --> COMPLETED : confirm_funded() or natural completion
    RUNNING --> FAILED : burn_reached or max_dd exceeded
    PAUSED --> RUNNING : resume()
    PAUSED --> FAILED : admin force-fail
    COMPLETED --> [*]
    FAILED --> [*]

    note right of RUNNING
        Trades can execute
        Monitor is active
        Balance snapshots taken
    end note

    note right of PAUSED
        No trades allowed
        Monitor stays active
        Can resume or fail
    end note
```

### Dimension 2: Financial Phase

```mermaid
stateDiagram-v2
    [*] --> CHALLENGE : cycle start
    CHALLENGE --> FUNDED : confirm_funded() + FundedPackage selected

    note right of CHALLENGE
        Uses: trading_config_id
        RR: dynamic formula
        Target: prop_profile.challenge_target
    end note

    note right of FUNDED
        Uses: funded_trading_config_id
        RR: fixed from TradingConfig
        Budget: funded PropProfile
    end note
```

### Dimension 3: Funded Sub-Mode (only active when financial_phase = FUNDED)

```mermaid
stateDiagram-v2
    [*] --> PAYOUT_MODE : default at confirm_funded
    PAYOUT_MODE --> MAINTENANCE_MODE : switch_mode()
    MAINTENANCE_MODE --> PAYOUT_MODE : switch_mode()

    note right of PAYOUT_MODE
        Uses: funded_trading_config_id
        High broker profit target
        rr_ratio = 2.63 (example)
    end note

    note right of MAINTENANCE_MODE
        Uses: maintenance_trading_config_id
        Conservative broker profit
        Fallback: funded config
    end note
```

---

## TradingConfig Selection Rules

The system selects the active `TradingConfig` based on the current combination of dimensions. This is enforced as a hard precondition before any trade execution:

```
financial_phase = CHALLENGE
  → trading_config_id  (required, no fallback)

financial_phase = FUNDED, funded_mode = PAYOUT_MODE
  → funded_trading_config_id  (required, no fallback)

financial_phase = FUNDED, funded_mode = MAINTENANCE_MODE
  → maintenance_trading_config_id  (fallback: funded_trading_config_id)
  → if both null: ValueError → trade blocked
```

If the required config is missing, `_assert_phase_tc_complete()` raises a `ValueError` before any MT5 connection is attempted. The system never executes a trade with wrong risk parameters.

---

## Full State Transition Diagram

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Created

    state Created {
        [*] --> IDLE
    }

    state Running {
        RUNNING_CHALLENGE : RUNNING / CHALLENGE
        RUNNING_FUNDED_PAYOUT : RUNNING / FUNDED / PAYOUT
        RUNNING_FUNDED_MAINT : RUNNING / FUNDED / MAINTENANCE
        RUNNING_CHALLENGE --> RUNNING_FUNDED_PAYOUT : confirm_funded()
        RUNNING_FUNDED_PAYOUT --> RUNNING_FUNDED_MAINT : switch_mode()
        RUNNING_FUNDED_MAINT --> RUNNING_FUNDED_PAYOUT : switch_mode()
    }

    IDLE --> RUNNING_CHALLENGE : start()
    RUNNING_CHALLENGE --> PAUSED : pause()
    RUNNING_FUNDED_PAYOUT --> PAUSED : pause()
    PAUSED --> RUNNING_CHALLENGE : resume() [if CHALLENGE]
    PAUSED --> RUNNING_FUNDED_PAYOUT : resume() [if FUNDED]

    RUNNING_CHALLENGE --> FAILED : burn_confirmed()
    RUNNING_FUNDED_PAYOUT --> COMPLETED : cycle_end()
    RUNNING_FUNDED_MAINT --> COMPLETED : cycle_end()
    PAUSED --> FAILED : force_fail()
```

---

## Phase History Audit Trail

Every state transition is recorded in the `phase_history` table:

| Field | Description |
|-------|-------------|
| `from_phase` | Previous operational status |
| `to_phase` | New operational status |
| `trigger` | What caused the transition (API call, burn detection, manual) |
| `meta_json` | Relevant data at transition time (equity, trade count, etc.) |
| `created_at` | Timestamp |

This creates a complete audit trail for every cycle — useful for dispute resolution with prop firms and for backtesting analysis.

---

## Transition Rules and Guards

### start() guard
- Cycle must be IDLE
- Cycle must have a `prop_account_id` and `broker_account_id`
- Both accounts must be reachable (connection test)
- `trading_config_id` must be set

### confirm_funded() guard
- Cycle must be RUNNING + CHALLENGE
- A `FundedPackage` must be specified
- The package must belong to the same user
- Transition sets: `financial_phase=FUNDED`, `funded_mode=PAYOUT_MODE`, `funded_at=now()`

### confirm_burn() guard
- Burn = drawdown has reached the maximum (burn level)
- Triggered automatically by the position monitor or manually via Telegram
- All open positions are closed before the transition
- Cycle status moves to FAILED

### pause() / resume()
- Pausing does not close open positions
- The position monitor continues running during PAUSED
- If a SL/TP is hit while paused, the system records the close but does not auto-resume

---

## Error States and Recovery

```mermaid
graph TD
    EXEC_START[Execute Trade] --> PROP_FILL{Prop leg filled?}
    PROP_FILL -->|No| EXEC_FAIL[Record FAILED intent]
    PROP_FILL -->|Yes| BROKER_FILL{Broker leg filled?}
    BROKER_FILL -->|Yes| SUCCESS[Record COMPLETED intent]
    BROKER_FILL -->|No| COMPENSATE[Close prop position]
    COMPENSATE --> PROP_CLOSED{Prop closed?}
    PROP_CLOSED -->|Yes| EXEC_FAIL
    PROP_CLOSED -->|No - MT5 error| ESCALATE[SafetyFlag CRITICAL]
    ESCALATE --> MANUAL[Requires manual intervention]
```

When compensation itself fails (the system cannot close the prop leg after broker failure), a `SafetyFlag` with severity `CRITICAL` is raised on the cycle. The Telegram bot sends an immediate alert. The cycle is paused. No further trades are permitted until the flag is cleared by an admin or the user manually resolves the open position.

---

## SafetyFlag States

Safety flags are non-exclusive — a cycle can have multiple active flags:

| Flag | Severity | Description |
|------|----------|-------------|
| `DAILY_DD_EXCEEDED` | CRITICAL | Daily drawdown limit hit |
| `MAX_DD_APPROACHING` | WARNING | Within 20% of max drawdown |
| `PROP_LEG_ORPHANED` | CRITICAL | Prop position open, broker failed to fill |
| `BROKER_LEG_ORPHANED` | CRITICAL | Broker position open, prop SL triggered early |
| `EXECUTION_TIMEOUT` | WARNING | MT5 response exceeded sync_timeout_sec |
| `BURN_PROXIMITY` | WARNING | Equity within burn_proximity_pct of burn level |

---

## Idempotency

Trade execution is idempotent by design:

- If a `TradeIntent` in status `COMPLETED` receives a duplicate request, the system returns the existing result without re-executing
- If a `TradeIntent` in status `EXECUTING` receives a concurrent request, the system returns HTTP 409 Conflict
- The `SELECT FOR UPDATE` on the cycle row prevents two concurrent executions from entering the critical section simultaneously

This means retries from the Telegram bot or dashboard are safe: double-tapping the trade button will never open two positions.
