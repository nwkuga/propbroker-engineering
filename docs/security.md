# Security Architecture

## Overview

PropBroker handles real money and real MT5 credentials. Security is not an add-on layer — it is integrated at every component boundary. The threat model assumes a multi-tenant environment where users should have zero visibility into each other's accounts, cycles, or positions.

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant DB
    participant JWTLib

    Client->>API: POST /auth/login {email, password}
    API->>DB: SELECT user WHERE email = ? AND is_active = true
    DB-->>API: user record
    API->>API: bcrypt.verify(password, hashed_password)
    alt valid
        API->>JWTLib: create_access_token(user_id, role, exp=30min)
        API->>JWTLib: create_refresh_token(user_id, exp=7days)
        API-->>Client: {access_token, refresh_token}
    else invalid
        API-->>Client: 401 Unauthorized
    end

    Client->>API: GET /cycles (Authorization: Bearer <token>)
    API->>JWTLib: decode_token()
    JWTLib-->>API: {user_id, role, exp}
    API->>API: check exp > now()
    API-->>Client: filtered cycles for user_id only
```

Key properties:
- **Stateless tokens**: no server-side session storage; tokens are self-contained JWTs
- **Short access token lifetime** (30 minutes): limits exposure window if a token is leaked
- **Refresh tokens** (7 days): allow seamless re-authentication without re-entering credentials
- **is_active check**: disabled users are rejected at the authentication layer, not at the resource layer
- **approved check**: new registrations require admin approval before the first login is accepted

---

## Password Security

Passwords are hashed with **bcrypt** (work factor 12). The hash is stored in `users.hashed_password`. Plain-text passwords are never logged, never stored, and never returned in API responses.

Password reset is handled via a time-limited token (10 minutes) sent through Telegram's bot deep-link mechanism — not email, which avoids needing an SMTP server in production.

---

## MT5 Credential Encryption

MT5 account passwords are stored encrypted in `accounts.password_encrypted`. The encryption uses **Fernet** (symmetric authenticated encryption from the `cryptography` library):

```
FERNET_KEY = os.getenv("FERNET_KEY")  # 32-byte URL-safe base64 key
encrypted = Fernet(FERNET_KEY).encrypt(password.encode())
decrypted = Fernet(FERNET_KEY).decrypt(encrypted).decode()
```

Fernet provides:
- AES-128-CBC encryption
- HMAC-SHA256 authentication (tamper detection)
- Timestamp (can detect replay attacks with time window)

The same scheme is used for `payouts.payment_details_encrypted` (IBAN, wallet addresses, etc.) and `accounts.bridge_api_key_encrypted`.

**Key rotation**: the FERNET_KEY is an environment variable, not hardcoded. Rotating it requires re-encrypting all encrypted fields — a documented maintenance procedure in the operations runbook.

---

## Multi-Tenant Isolation

Every query that touches a user-owned resource includes `user_id` as a filter condition. This is enforced at the repository layer, not the service layer:

```python
# Repository pattern — user_id is a required parameter, not optional
def get_cycle(session, cycle_id: str, user_id: str) -> CycleModel | None:
    return session.scalar(
        select(CycleModel)
        .where(CycleModel.id == cycle_id)
        .where(CycleModel.user_id == user_id)  # always present
    )
```

If `cycle_id` belongs to a different user, the query returns `None`. The service layer raises `404 Not Found` — not `403 Forbidden`. This prevents resource enumeration: an attacker cannot determine whether a resource exists for another user.

The trade execution path has an additional cross-reference check:

```
Execute trade for cycle C using account A:
  1. C.user_id == authenticated_user_id  (cycle ownership)
  2. A.user_id == authenticated_user_id  (account ownership)
  3. C.prop_account_id == A.id or C.broker_account_id == A.id  (account ↔ cycle binding)
```

All three checks must pass. Failing any one returns 404.

---

## Rate Limiting

API rate limiting is implemented in `app/api/rate_limit.py` using an in-memory sliding window counter:

| Endpoint Group | Limit |
|---------------|-------|
| Auth endpoints (login, register) | 5 requests / minute |
| Trade execution | 10 requests / minute per user |
| MT5 connection operations | 20 requests / minute per user |
| Read endpoints (cycles, stats) | 60 requests / minute per user |

The rate limiter is keyed by `user_id` (from JWT), not by IP address. This prevents VPN rotation from bypassing the limit, and avoids penalizing users behind shared NAT.

For unauthenticated endpoints (login, register), the limit is keyed by IP address.

---

## Role-Based Access Control

Three roles are defined:

| Role | Capabilities |
|------|-------------|
| `USER` | Manage own cycles, accounts, configs, payouts |
| `EXPERT` | Same as USER + access to advanced TradingConfig parameters (sync mode, recovery policy, timeout) |
| `ADMIN` | All USER capabilities + view/manage all users, approve new registrations, manage subscriptions, view system analytics |

Role is stored in the JWT claims (`role` field) and re-verified from the database on sensitive operations. A user's role can be changed by an admin; the user's next token refresh will pick up the new role.

`expert_access` is a separate boolean flag (not just the EXPERT role) that controls visibility of advanced UI panels. It can be granted by an admin without changing the user's role.

---

## WebSocket Agent Security

The agent token format encodes all connection parameters:

```
PB1_<base64url({"url": "https://...", "uid": "uuid", "key": "random-256bit"})>
```

On connection:
1. Backend decodes the base64 payload
2. Looks up `agent_tokens WHERE id = uid AND user_id = uid.user_id`
3. Computes `SHA256(key)` and compares to `agent_tokens.auth_key_hash`
4. Mismatch → connection rejected immediately

The `auth_key` is never stored — only its hash. If a token is compromised, the user can revoke it from the dashboard (sets `is_active = false`) and generate a new one. The old token is permanently invalidated.

Each agent command carries the `account_id` it targets. The backend verifies:
```
account.agent_token_id == agent_token.id AND account.user_id == agent_token.user_id
```

An agent cannot target an account registered to a different user, even if the attacker gains network access to the WebSocket endpoint.

---

## Subscription Enforcement

The `require_active_subscription` dependency is applied to all trade execution endpoints and cycle creation:

```python
async def require_active_subscription(current_user = Depends(get_current_user)):
    if current_user.subscription_status not in ("ACTIVE", "TRIAL"):
        raise HTTPException(402, "Subscription required")
    if current_user.subscription_expires_at and current_user.subscription_expires_at < datetime.utcnow():
        raise HTTPException(402, "Subscription expired")
    return current_user
```

Read-only endpoints (dashboard view, historical data) remain accessible after subscription expiry, allowing users to export data before their access is fully revoked.

---

## Input Validation

All API inputs are validated by Pydantic schemas at the request boundary. The schemas enforce:
- **Type coercion**: strings that must be UUIDs, numerics with range constraints
- **Field presence**: required vs optional fields
- **Business constraints**: lot sizes > 0, valid symbol names, valid enum values

Pydantic validation failures return `422 Unprocessable Entity` with field-level error details. No raw validation error messages from SQLAlchemy or Python reach the client.

SQL injection is not possible via the ORM layer (SQLAlchemy parameterizes all queries). JSONB fields stored from user input are stored as-is but never executed as SQL.

---

## Security Checklist

| Item | Status |
|------|--------|
| Passwords hashed with bcrypt (work factor 12) | Done |
| JWT short-lived access tokens (30min) | Done |
| MT5 passwords encrypted at rest (Fernet) | Done |
| Payment details encrypted at rest (Fernet) | Done |
| All queries filtered by user_id | Done |
| Resource enumeration prevention (404 not 403) | Done |
| Rate limiting on all endpoints | Done |
| Agent token revocation | Done |
| Input validation via Pydantic | Done |
| HTTPS via Nginx (production) | Done |
| Admin approval for new users | Done |
| Subscription enforcement on execution | Done |
| Safety flags for anomalous states | Done |
