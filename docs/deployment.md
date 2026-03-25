# Production Deployment

## Infrastructure Topology

```
                         Internet
                             │
                    ┌────────▼────────┐
                    │   Cloudflare    │
                    │   DNS + CDN     │
                    └────────┬────────┘
                             │ HTTPS :443
                    ┌────────▼────────┐
                    │   Nginx         │
                    │   Reverse Proxy │
                    │   SSL via ACME  │
                    └────────┬────────┘
                             │ HTTP :8000
              ┌──────────────┼────────────────┐
              │              │                │
    ┌─────────▼──────┐  ┌────▼───────┐  ┌────▼──────────┐
    │ FastAPI App     │  │ Telegram   │  │ Broker        │
    │ NSSM service   │  │ Bot        │  │ Selector GUI  │
    │ uvicorn :8000  │  │ NSSM svc   │  │ Streamlit     │
    └─────────┬──────┘  └────────────┘  │ :8501         │
              │                          └───────────────┘
    ┌─────────▼──────┐
    │ PostgreSQL 16   │
    │ Docker          │
    │ :5432           │
    └─────────────────┘

    Remote (user machines):
    ┌─────────────────┐
    │ MT5 Agent v3    │
    │ Windows Service │
    │ NSSM / Task     │
    │ Scheduler       │
    │ WS → :8000      │
    └─────────────────┘
```

---

## Service Management

All long-running processes are managed by **NSSM** (Non-Sucking Service Manager) on Windows, which wraps Python scripts as Windows services:

| Service Name | Entry Point | Restart Policy |
|-------------|-------------|---------------|
| `PropBrokerAPI` | `uvicorn app.main:app --host 0.0.0.0 --port 8000` | On failure, 5s delay |
| `PropBrokerBot` | `python run_bot.py` | On failure, 10s delay |
| `PropBrokerArbBot` | `python run_arb_bot.py` | On failure, 10s delay |

NSSM handles stdout/stderr redirection to log files, automatic restart on crash, and startup-with-system behavior.

On VPS (Linux), the equivalent is `systemd` unit files — NSSM is used on Windows developer machines and Windows VPS targets.

---

## Zero-Downtime Deployment

PropBroker is a single-instance service (no load balancer). Zero-downtime means minimizing the gap between the old process stopping and the new process accepting connections.

The deployment procedure:

```bash
# 1. Run pre-deploy checks
python scripts/pre_deploy_check.py
# - Verify all active cycles have no open trades
# - Verify no EXECUTING trade intents
# - Check DB connectivity
# - Run pending migration dry-run

# 2. Apply database migrations
alembic upgrade head
# Migrations are backward-compatible: additive only
# No column renames or type changes without multi-step migrations

# 3. Restart the service
nssm restart PropBrokerAPI
# NSSM sends SIGTERM, waits for graceful shutdown (uvicorn handles in-flight requests)
# New process starts, Nginx health check detects readiness

# 4. Verify
curl -s http://localhost:8000/health | jq .
# Expected: {"status": "ok", "db": "connected", "version": "x.y.z"}

# 5. Post-deploy smoke test
python scripts/smoke_test.py
# - Auth endpoint responds
# - DB round-trip succeeds
# - Active cycles are visible
```

**Graceful shutdown**: uvicorn handles SIGTERM by completing in-flight requests (up to 30 seconds) before exiting. Trade executions that are mid-flight complete before the process stops. This is the most critical window: a trade execution that is interrupted mid-MT5-call would leave the compensation logic incomplete.

---

## Backward-Compatible Migrations

Every database migration follows these rules:

1. **Additive first**: new columns must be nullable or have a default value. Old application code must continue to work while the migration is applied.
2. **No column renames in one step**: rename = add new column + backfill data + remove old column, across 3 migrations.
3. **No enum type changes**: enums are strings; adding a new valid value requires no migration.
4. **Index creation is non-blocking**: indexes are created with `CONCURRENTLY` to avoid table locks on production data.

This means a deployment can be performed as: `alembic upgrade head` → restart service. Rollback is `alembic downgrade -1` → restart previous binary.

---

## Health Checks

The `/health` endpoint provides structured readiness information:

```json
{
  "status": "ok",
  "version": "3.2.1",
  "db": {
    "status": "connected",
    "latency_ms": 2.3
  },
  "active_cycles": 2,
  "connected_agents": 1,
  "uptime_seconds": 86400
}
```

Nginx uses this endpoint for upstream health checking. If three consecutive checks fail, Nginx stops routing to the backend and returns 503 to clients.

---

## Database Backup

PostgreSQL backups use `pg_dump` via a scheduled script:

```bash
# Daily backup (cron / Task Scheduler)
pg_dump -h 127.0.0.1 -U propbroker propbroker \
  --format=custom \
  --file=/backups/propbroker_$(date +%Y%m%d_%H%M).dump

# Retention: 7 daily, 4 weekly, 3 monthly
# Off-site: rsync to external storage
```

The backup includes all tables and sequences. The `JSONB` columns (meta_json, rules_json) are included in the dump; no data is stored outside PostgreSQL.

**Restore procedure**:
```bash
pg_restore -h 127.0.0.1 -U propbroker -d propbroker_restore \
  --clean --if-exists \
  /backups/propbroker_20260315_0300.dump
```

RTO (Recovery Time Objective): < 30 minutes from backup to running system.
RPO (Recovery Point Objective): < 24 hours (daily backup; point-in-time via WAL archiving if configured).

---

## Logging

All services write structured logs to files in the `logs/` directory:

| Service | Log File | Format |
|---------|----------|--------|
| FastAPI | `logs/backend.log` | JSON lines with timestamp, level, request_id |
| Telegram Bot | `logs/bot.log` | Plain text with timestamp |
| Arb Bot | `logs/arb_bot.log` | Plain text with timestamp |

Log rotation is handled by the OS (Windows Event Log / logrotate on Linux). Logs are retained for 30 days by default.

For production monitoring, key events are also emitted as Telegram notifications to the admin chat:
- Service restart detected
- Database connection failure
- Critical safety flag raised
- Failed trade requiring manual intervention

---

## Environment Configuration

All environment-specific configuration is in `.env` (not committed to version control):

```
DATABASE_URL=postgresql://propbroker:password@127.0.0.1:5432/propbroker
JWT_SECRET_KEY=<random 256-bit key>
FERNET_KEY=<random 32-byte base64 key>
TELEGRAM_BOT_TOKEN=<bot API token>
ANTHROPIC_API_KEY=<Claude API key>
STRIPE_SECRET_KEY=<Stripe key>
STRIPE_WEBHOOK_SECRET=<Stripe webhook signature secret>
BACKEND_URL=https://propbroker.example.com
USE_MOCK_MT5=false
```

The `USE_MOCK_MT5=true` flag switches all MT5 connectors to a `MockConnector` implementation — used for local development and testing without a running MT5 terminal.

---

## Kill Switch

A `maintenance_mode` flag in the database can be flipped by an admin to immediately block all trade execution:

```
POST /admin/maintenance-mode {"enabled": true}
```

When enabled, all requests to `/execution/*` endpoints return `503 Service Unavailable` with a message explaining maintenance mode. Active monitors continue running (to detect position closes) but no new trades are accepted.

This is the safest way to pause the system without stopping services: no process restart required, takes effect immediately, reversible in seconds.
