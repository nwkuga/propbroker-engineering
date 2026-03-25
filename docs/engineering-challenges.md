# Engineering Challenges

Six substantial engineering problems encountered during PropBroker's development, and how each was solved.

---

## 1. Race Conditions in Dual-Leg Execution

### The Problem

PropBroker needs to open two positions simultaneously on two different MT5 terminals. The critical constraint: the two legs must be treated as one atomic unit. A "half-open" state — where only one leg fills — creates naked exposure on a real money account.

Race conditions arise in two scenarios:
1. **Concurrent requests**: user clicks trade button twice, or both the Telegram bot and the dashboard submit a request in the same second
2. **Concurrent executions**: a previous trade is still in the fill-confirmation phase when the next request arrives

### The Solution

**Database-level locking** as the single source of truth:

```
BEGIN TRANSACTION
  SELECT * FROM cycles WHERE id = $1 FOR UPDATE  -- acquires row lock
  -- if a TradeIntent with status=EXECUTING exists → raise 409
  -- if a TradeIntent with status=COMPLETED matches this request → return idempotent result
  INSERT INTO trade_intents (..., status='EXECUTING')
COMMIT  -- lock released here
```

This is a "compare-and-swap" at the database level. Only one request can hold the `FOR UPDATE` lock at a time. The second request either finds the first in-progress and returns 409, or finds it completed and returns the cached result.

**Why not a Redis lock?** Adding a Redis dependency for a single locking use case introduces an operational SPOF. PostgreSQL is already the source of truth; using its built-in row locking keeps the failure domain small.

**The compensation pattern** handles partial failures after both legs attempt to fill:

```
state = get_current_state(trade_intent)

if state == PROP_FILLED_BROKER_PENDING:
    try:
        broker_result = fill_broker_leg()
        mark_completed()
    except BrokerFillError:
        close_prop_position()    # compensation
        mark_failed()
        raise

if state == PROP_FILL_FAILED:
    mark_failed()
    raise  # nothing to compensate
```

If the compensation itself fails (cannot close the prop position), the system raises a `CRITICAL` safety flag, pauses the cycle, and sends an immediate Telegram alert. A human must resolve the orphaned position.

---

## 2. MT5 Process-Wide Library Constraint

### The Problem

The MetaTrader5 Python library is a thin wrapper over a C DLL. It maintains a **single global connection state per process**: you call `mt5.initialize()` to connect to one terminal, and every subsequent call uses that connection. There is no multi-connection API.

PropBroker needs to operate on **two terminals simultaneously**: the prop firm account and the personal broker account, which run on different MT5 installations, possibly on different machines.

### The Solution

**Abstract the connector behind an interface**:

```python
class TerminalConnector(ABC):
    def connect(self) -> bool: ...
    def place_order(self, symbol, side, volume, sl, tp) -> OrderResult: ...
    def close_position(self, position_id) -> bool: ...
    def get_account_info(self) -> AccountInfo: ...
    def get_positions(self) -> list[Position]: ...
    def disconnect(self) -> None: ...
```

Three implementations:
- `Mt5Connector`: direct local library call, acquires the global state by calling `initialize()` with a specific `path=` parameter pointing to a terminal executable
- `RemoteMT5Connector`: HTTP client to an ngrok-tunneled Flask bridge
- `WsMt5Connector`: RPC over persistent WebSocket to the v3 agent

The routing logic selects the implementation per account at call time:

```
account.agent_token_id is set  → WsMt5Connector
account.bridge_url is set      → RemoteMT5Connector
account.terminal_path is set   → Mt5Connector (local)
```

For the **local dual-terminal case** (both terminals on the same Windows machine), the system serializes MT5 operations: connect to terminal A, execute, disconnect; connect to terminal B, execute, disconnect. The operations take ~30–80ms each, well within acceptable latency.

For the **remote agent case**, each agent maintains its own connection. The backend sends commands via WebSocket to the appropriate agent; there is no shared global state on the backend side.

---

## 3. Real-Time Position Monitoring

### The Problem

When a trade is open, the system needs to detect close events (SL hit, TP hit, margin call, manual close) and react:
1. Record the close in the database
2. Update the equity snapshot
3. Send a Telegram notification with P&L
4. If the burn level is breached, trigger automatic cycle failure handling

MT5 does not have a push API. Detection requires polling.

### The Solution

`FastPositionMonitor` runs as a **daemon thread** at 2-second intervals. It was extracted from the main bot loop specifically to avoid notification latency (the original 30-second loop was too slow for stop-loss events in volatile markets).

```
Thread: FastPositionMonitor
  Every 2 seconds:
    for each active cycle:
      positions_now = mt5.get_positions(cycle)
      if positions_now != positions_before:
        determine what changed (new open, partial close, full close)
        emit event (EV_ONE_CLOSED, EV_BOTH_CLOSED, etc.)
        persist to DB
        queue Telegram notification

  On MT5 error:
    retry up to 5 times with exponential backoff
    after 5 failures: emit EV_ESCALATE
    wait 60 seconds before retry
```

Close reasons are detected by comparing the `position_id` presence before and after:

| Close type | Detection | Indicator |
|------------|-----------|-----------|
| SL hit | position gone, pnl ≈ -sl_distance | Label: "SL" |
| TP hit | position gone, pnl ≈ +tp_distance | Label: "TP" |
| Margin | position gone, equity drop > threshold | Label: "Margin" |
| Manual | position gone, pnl ≠ expected levels | Label: "Manual" |
| EA close | position gone, matching EA comment | Label: "EA" |

The Telegram notification includes the close reason label, final P&L for both legs, and the updated cycle equity.

**Burn detection** runs in the main bot alert loop (every 5 minutes) to avoid false positives from transient equity fluctuations:

```
if cycle.has_open_trade:
    sync live equity from MT5
    phase_status = calculate_phase_status(cycle)
    if phase_status.burn_reached:
        call /cycles/{id}/confirm-burn
        send burn notification
```

---

## 4. Burn Mode Algorithm Design

### The Problem

In prop trading, a "burn" is when the account drawdown reaches the maximum allowed level, ending the challenge. PropBroker's strategy aims to make the final trade count: rather than placing the last trade at the same risk as previous trades, can the system optimize the final trade to maximize the probability of passing the challenge?

### The Solution

**Dynamic Risk-Reward during CHALLENGE phase**:

```
rr = (challenge_target - current_equity) / prop_loss_per_trade
```

This formula makes the TP distance proportional to the remaining deficit. If you are $500 away from the challenge target and each trade risks $950:

```
rr = 500 / 950 = 0.53
```

If you are $5,000 away from the target (early in the challenge):

```
rr = 5000 / 950 = 5.26
```

There is **no upper cap** on the RR — this is intentional. A very high RR means a very distant TP. The trade is "buy and hold until target." The position sizing remains fixed (determined by prop_loss); only the TP moves.

This contrasts with a fixed RR strategy, which would require many successful trades to reach the target regardless of how close you are. The dynamic formula means the final trade, if successful, always reaches the target exactly.

**The burn level** is the equity at which the maximum drawdown has been consumed:

```
burn_equity = prop_profile.capital × (1 - max_dd_pct)
# e.g. 100,000 × (1 - 0.06) = 94,000
```

Once `current_equity <= burn_equity`, the system triggers `confirm_burn()`, which:
1. Closes all open positions
2. Transitions the cycle to FAILED
3. Records the final equity in the phase history
4. Sends a notification with the final P&L summary

---

## 5. Multi-Tenant Security on MT5 Operations

### The Problem

In a multi-tenant system, any API endpoint that accepts resource IDs (cycle ID, account ID, trade ID) must verify that the requesting user owns the referenced resource — not just that the resource exists.

The specific risk: a crafted request with `cycle_id` from another user could trigger a trade on their MT5 account. With real money, this is unacceptable.

### The Solution

**Three-layer ownership verification** on all MT5 operations:

```
Layer 1: JWT authentication
  → identifies user_id from token
  → user must be active and subscription must be valid

Layer 2: Account ownership
  → accounts.user_id = authenticated user_id
  → verified at repository level, not service level
  → SELECT ... WHERE id = $cycle_id AND user_id = $user_id
    fails with 404 (not 403) to avoid resource enumeration

Layer 3: Cycle ownership + account cross-reference
  → cycle.user_id = authenticated user_id
  → cycle.prop_account_id references an account WHERE account.user_id = user_id
  → cycle.broker_account_id references an account WHERE account.user_id = user_id
```

The critical detail: returning 404 (not 403) when a resource doesn't belong to the user. Returning 403 would confirm the resource exists. Returning 404 makes resource enumeration attacks useless — the attacker cannot distinguish "doesn't exist" from "exists but not yours."

All queries at the repository level include `user_id` as a mandatory filter parameter. There are no admin-bypass paths in the execution chain — even admin users cannot trigger a trade on another user's account through the standard execution endpoint.

**WebSocket agent security** adds a fourth layer:

```
Token: PB1_<base64({backend_url, user_id, auth_key})>
  → agent_token.auth_key_hash = SHA256(auth_key)  -- stored in DB
  → on WS connect: verify token → extract user_id
  → on each command: verify command.target_account belongs to agent.user_id
```

---

## 6. WebSocket Agent Protocol Design

### The Problem

MetaTrader5 requires a Windows GUI environment. The production backend runs on a Linux VPS. The bridge must:
1. Allow the user's Windows machine to connect to the backend (not the other way around — firewall/NAT)
2. Handle connection drops gracefully (user reboots, network interruptions)
3. Be installable by a non-technical user
4. Support multiple users, each with their own MT5 terminals

### The Solution

**Inverted connection model**: the agent on the user's machine initiates the WebSocket connection to the backend. The backend maintains a registry of connected agents in `ws_hub.py`.

```
Agent startup:
  1. Read embedded token from config file
  2. Decode token → extract backend_url, user_id, auth_key
  3. Connect to backend WebSocket at {backend_url}/ws/agent
  4. Authenticate: send {type: "auth", auth_key: "...", agent_version: "3.x"}
  5. Receive {type: "auth_ok", session_id: "..."}
  6. Enter read loop: receive commands, execute, send responses
  7. On disconnect: exponential backoff reconnect (1s → 2s → 4s → max 60s)
```

**RPC protocol** over WebSocket:

```json
Command (backend → agent):
{
  "request_id": "uuid",
  "method": "place_order",
  "params": {"symbol": "XAUUSD", "side": "BUY", "volume": 1.2, ...}
}

Response (agent → backend):
{
  "request_id": "uuid",  // matches command
  "status": "ok",
  "result": {"order_id": "12345", "fill_price": 2901.50}
}
```

The backend uses `asyncio.Future` keyed by `request_id` to correlate responses with the waiting service call. Timeout is configurable per trading config (`sync_timeout_sec`).

**One-click installation**:
1. User clicks "Download Agent" in the dashboard
2. Backend generates a signed `AgentToken`, encodes it as `PB1_<base64>`, packages it into a ZIP with the agent binary and a pre-written config file
3. User extracts the ZIP, double-clicks `install.bat`
4. The installer: copies files to `%APPDATA%\PropBrokerAgent`, creates a Task Scheduler entry, starts the service
5. The agent appears in the system tray and connects automatically

No manual URL or key configuration required.

**v3 upgrade considerations** over v2:
- v2 used a pairing-code flow (user enters 6-digit code in the dashboard, separate from the agent config)
- v3 embeds the full connection info in the token, eliminating the pairing step
- Protocol is backward-compatible: the backend identifies v2 vs v3 by the `agent_version` field in the auth message
- v2 agents continue to work unchanged
