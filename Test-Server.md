# Test Server

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Setup](#3-setup)
4. [Default Token Expiration](#4-default-token-expiration)
5. [Endpoint Reference](#5-endpoint-reference)
6. [Simulation Parameters](#6-simulation-parameters)
7. [Response Format](#7-response-format)

---

## 1. Overview

The `TestServer/` directory contains a self-contained **FastAPI** server that exercises every
feature of the plugin:

- Full JWT auth flow (register, verify email, login, refresh, logout)
- Bearer-protected data endpoints (GET/POST/PUT/DELETE)
- Configurable response delay and forced status codes for retry/timeout testing
- Intentionally short token lifetimes (15 s access, 60 s refresh by default) so the 401
  auto-refresh flow triggers frequently during development

The server stores all data **in memory only** — restarting it clears all users, tokens, and
stored data. This makes it safe to use as a scratch pad without any database setup.

---

## 2. Prerequisites

- **Python 3.10+**
- The packages listed in `TestServer/requirements.txt`:

| Package | Minimum version | Purpose |
|---|---|---|
| `fastapi` | 0.100.0 | Web framework |
| `uvicorn` | 0.23.0 | ASGI server |
| `pyjwt` | 2.8.0 | JWT encode/decode |
| `python-dotenv` | 1.0.0 | `.env` file support |

---

## 3. Setup

**1. Navigate to the test server directory:**

```bash
cd TestServer
```

**2. Install dependencies:**

```bash
pip install -r requirements.txt
```

**3. (Optional) Configure SMTP for real email verification:**

Copy `.env.example` to `.env` and fill in your SMTP credentials:

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=your-email@gmail.com
```

If SMTP is not configured, verification codes are printed to the server console instead of
being emailed.

**4. Start the server:**

```bash
uvicorn main:app --reload --port 5000
```

Or with direct Python:

```bash
python main.py
```

The server binds to `0.0.0.0:5000` by default. The plugin's default INI config
(`Config/DefaultJWNetworkUtility.ini`) points to `127.0.0.1:5000`, so no further
configuration is needed for local testing.

---

## 4. Default Token Expiration

The server uses very short token lifetimes to make the refresh flow easy to test without
waiting:

| Token | Default TTL | Configurable via |
|---|---|---|
| Access token | **15 seconds** | `--access-token-expire` CLI argument or `.env` |
| Refresh token | **60 seconds** | `--refresh-token-expire` CLI argument or `.env` |
| Verification code | 300 seconds (5 min) | Source constant `VERIFICATION_CODE_EXPIRE_SECONDS` |

**Example with custom TTLs (CLI arguments):**

```bash
python main.py --access-token-expire 60 --refresh-token-expire 360
```

> **Note:** With the default 15-second access token, the 401 auto-refresh flow triggers
> roughly every 15 seconds during a testing session. This is intentional — reduce the
> aggressiveness by passing longer TTLs for more realistic scenarios.

---

## 5. Endpoint Reference

### Authentication & Registration

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | No | Health check — returns `{ "Success": true, "Code": "HEALTH_OK" }` |
| `POST` | `/auth/register/send-code` | No | Send a 6-digit email verification code (or print to console if SMTP is unconfigured) |
| `POST` | `/auth/register/verify-code` | No | Verify the code sent in the previous step |
| `POST` | `/auth/register` | No | Complete registration (requires verified code) |
| `POST` | `/auth/login` | No | Login with email + password; returns `AccessToken`, `RefreshToken`, `UserId` |
| `POST` | `/auth/refresh` | No | Exchange a refresh token for a new access + refresh token pair |
| `POST` | `/auth/logout` | Bearer | Blacklist the current access token and revoke all refresh tokens for the user |
| `POST` | `/auth/reset` | No | **Debug only** — clear all users, tokens, and stored data |

### Protected Data API

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/data` | Bearer | Retrieve the caller's stored data string |
| `POST` | `/api/data` | Bearer | Set the caller's stored data string |
| `PUT` | `/api/data` | Bearer | Update the caller's stored data string |
| `DELETE` | `/api/data` | Bearer | Delete the caller's stored data string |

### Simulation & Debug

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/timeout` | No | Delay the response by `?second=N` seconds (timeout simulation) |
| `GET` | `/debug/users/registered` | No | List all registered users (no password hashes) |
| `GET` | `/debug/users/active` | No | List users with active (non-expired) refresh tokens |
| `GET` | `/debug/verifications` | No | List pending verification codes and their remaining TTL |

---

## 6. Simulation Parameters

The `/api/data` endpoints (GET, POST, PUT, DELETE) support two optional query parameters for
testing error handling and retry logic:

| Parameter | Type | Description |
|---|---|---|
| `delay` | `float` | Adds a response delay of N seconds (max 60 s). Useful for timeout testing. |
| `status` | `int` | After the delay, returns the specified HTTP status code. Any code ≥ 400 produces an error JSON body instead of the normal response. |

**Example URLs:**

```
GET  /api/data?delay=5              → waits 5 s, then returns normal data
GET  /api/data?delay=30             → waits 30 s (triggers plugin timeout if TimeoutSeconds < 30)
GET  /api/data?delay=2&status=500   → waits 2 s, then returns 500 (triggers plugin retry)
POST /api/data?status=503           → immediately returns 503
```

The forced-status JSON body follows the standard server format:

```json
{
  "Success": false,
  "Code": "SIMULATED_500",
  "Message": "Simulated HTTP 500 error"
}
```

---

## 7. Response Format

All endpoints (success and error) use PascalCase field names that match the plugin's
`USTRUCT` `UPROPERTY` names exactly, so `ConvertJsonStringToStruct` maps them without
any manual remapping.

**Success response:**

```json
{
  "Success": true,
  "Code": "LOGIN_SUCCESS",
  "Message": "Login successful: user@example.com"
}
```

**Error response:**

```json
{
  "Success": false,
  "Code": "WRONG_PASSWORD",
  "Message": "Incorrect password."
}
```

**Auth response (login / refresh) — extends the base:**

```json
{
  "Success": true,
  "Code": "LOGIN_SUCCESS",
  "Message": "Login successful: user@example.com",
  "AccessToken": "eyJ...",
  "ExpiresAt": 1700000015,
  "RefreshToken": "550e8400-e29b-41d4-a716-446655440000",
  "RefreshTokenExpiresAt": 1700000060,
  "UserId": "550e8400-..."
}
```

**Data response — extends the base:**

```json
{
  "Success": true,
  "Code": "SUCCESS",
  "Message": "Data retrieved",
  "Data": "hello world"
}
```

These correspond to `FJWNU_RES_Base`, `FJWNU_RES_AuthRefresh`, and `FJWNU_RES_Data`
respectively.
