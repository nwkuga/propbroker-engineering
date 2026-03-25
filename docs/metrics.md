# System Performance & Metrics

## Execution Latency

The most latency-sensitive operation is the dual-leg trade execution. The target is that both legs are filled within 200ms of the user's request.

### Measured Breakdown (XAUUSD, local dual-terminal)

| Step | Typical Latency |
|------|----------------|
| Request validation + DB lock acquisition | 5–15ms |
| Pre-flight checks (TC, budget, safety flags) | 2–5ms |
| SL/TP calculation (spread fetch included) | 10–30ms |
| MT5 prop leg order + fill confirmation | 20–60ms |
| DB write (TradeLeg PROP) | 3–8ms |
| MT5 broker leg order + fill confirmation | 20–60ms |
| DB write (TradeLeg BROKER + Intent + Transaction) | 5–12ms |
| Response serialization | 2–5ms |
| **Total (local, direct MT5)** | **~67–195ms** |

For remote agents (WebSocket), add the agent round-trip latency:

| Connection Type | Added Latency per MT5 Call |
|-----------------|--------------------------|
| WS Agent (local network) | +5–20ms |
| WS Agent (VPS → user's home, fiber) | +15–50ms |
| HTTP Bridge (ngrok) | +80–300ms |

The WebSocket agent is recommended over the HTTP bridge for this reason. In practice, the combined latency for a remote dual-leg trade with WS agents is 150–350ms — within the acceptable range for XAUUSD at normal volatility.

---

## Position Monitor

| Metric | Value |
|--------|-------|
| Polling interval | 2 seconds |
| MT5 positions query latency | 5–20ms |
| Close detection latency (worst case) | 2s + MT5 query time |
| Notification delivery latency | < 5 seconds (Telegram API) |
| Retry on MT5 error | 5 attempts, exponential backoff |
| Escalation threshold | 5 consecutive failures |

The 2-second polling interval was chosen as a balance between responsiveness and MT5 connection stability. Lower intervals increase the risk of MT5 connection timeouts; higher intervals increase the window where a closed position is not yet detected.

For XAUUSD SL/TP events (which are the most common close triggers), 2-second detection is acceptable. The maximum additional slippage due to detection delay at normal market hours is negligible compared to spread.

---

## API Throughput

Under typical single-user operation:

| Endpoint | P50 | P95 | P99 |
|----------|-----|-----|-----|
| GET /cycles (list) | 8ms | 22ms | 45ms |
| GET /cycles/{id}/phase-status | 12ms | 35ms | 65ms |
| GET /statistics/drawdown | 15ms | 40ms | 80ms |
| POST /execution/execute-trade | 80ms | 185ms | 320ms |
| GET /mt5/account-info | 25ms | 70ms | 120ms |

The dashboard makes approximately 8–12 API calls on initial load and 3–5 API calls per 30-second refresh interval. No real-time WebSocket push from the backend to the dashboard is implemented; the dashboard polls.

---

## Database

| Metric | Value |
|--------|-------|
| Tables | 20+ |
| Migrations | 35+ |
| Typical query time (ORM, indexed) | 1–5ms |
| Typical query time (aggregation, snapshots) | 5–30ms |
| Connection pool size | 10 (SQLAlchemy default) |
| Max concurrent users per instance | ~50 (single-machine estimate) |

PostgreSQL runs in Docker on the same machine as the FastAPI app. The `127.0.0.1` connection (not `localhost`) avoids IPv6 resolution on Windows/WSL2, which was an operational issue discovered during development.

---

## Bot Performance

| Metric | Value |
|--------|-------|
| Command response latency | < 2 seconds |
| Burn detection loop interval | 5 minutes |
| Position monitor polling | 2 seconds |
| Telegram notification delivery | < 5 seconds |
| Bot thread startup time | < 3 seconds |

The Telegram bot runs as a separate daemon thread. It uses `python-telegram-bot`'s async polling mode. Commands that require MT5 access (`/status`, `/trade`) use `run_in_executor` to avoid blocking the async handler while waiting for MT5 responses.

---

## Background Services Memory

| Service | Typical RSS |
|---------|-------------|
| FastAPI (uvicorn, idle) | ~120MB |
| FastAPI (uvicorn, under load) | ~200MB |
| Telegram Bot + FastPositionMonitor | ~80MB |
| Broker Selector (Streamlit) | ~150MB |
| Arbitrage Bot | ~60MB |

Total memory for all services on a single machine: ~600MB. A VPS with 2GB RAM is the minimum recommended configuration, leaving headroom for PostgreSQL (~200MB) and the OS.

---

## Uptime Targets

| Component | Target SLA |
|-----------|-----------|
| FastAPI backend | 99.5% |
| Telegram bot | 99.0% |
| Position monitor | 99.9% (critical path) |
| MT5 agent (user-managed) | Best effort |

The position monitor has the highest uptime requirement because a missed close event means delayed notification and potentially a missed burn detection. NSSM restarts it within 10 seconds of a crash.

The MT5 agent runs on user machines (not server-controlled), so its uptime is outside the system's direct control. The backend handles agent disconnections gracefully: if an agent is offline, trade execution returns a clear error rather than hanging.

---

## Broker Selector Performance

| Operation | Typical Duration |
|-----------|----------------|
| Score all brokers (local registry) | < 100ms |
| Discovery run (HTTP scraping) | 5–30 seconds |
| Generate pairs and triplets | < 50ms |
| Streamlit GUI load | < 2 seconds |

The broker registry is stored as JSON files on disk; no database required for the broker selector module. This keeps it deployable as a standalone tool independent of the main PropBroker stack.
