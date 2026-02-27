# Authentication Flow

## Table of Contents

1. [Overview](#1-overview)
2. [Token Lifecycle](#2-token-lifecycle)
3. [401 Auto-Refresh Flow](#3-401-auto-refresh-flow)
4. [Handle Lifecycle During Refresh](#4-handle-lifecycle-during-refresh)
5. [Token Security](#5-token-security)
6. [On-Screen Debug Messages](#6-on-screen-debug-messages)

---

## 1. Overview

JWNetworkUtility uses a standard JWT access token + opaque refresh token model. Tokens are
managed **per `ServiceType`** (`GameServer` / `AuthServer`), so each server can have
independent authentication state. The plugin handles the entire token lifecycle automatically:

- **Client-side expiry** — before sending a request, if the access token is expired (or expires within 30 seconds), the request is queued immediately and a refresh is triggered without ever hitting the server
- **Server-side 401** — if the token appeared valid client-side but the server returns `401` (e.g. due to clock skew or server-side invalidation), the request is retroactively queued and a refresh is triggered
- **Queue-based fan-out** — both paths share the same queue mechanism: multiple concurrent requests that trigger a refresh are held and re-sent together after a single refresh, avoiding a thundering herd of refresh calls

---

## 2. Token Lifecycle

### Login

After a successful `POST /auth/login`, the server returns:

```json
{
  "Success": true,
  "AccessToken": "eyJ...",
  "ExpiresAt": 1700000015,
  "RefreshToken": "uuid-string",
  "RefreshTokenExpiresAt": 1700000060,
  "UserId": "uuid-string"
}
```

The caller is responsible for:

1. Calling `SetAccessTokenContainer` (or `SetAccessTokenContainer` via `CallApi` template) to
   store the access token in `ApiIdentityProvider`.
2. Calling `SaveRefreshTokenContainer` to persist the refresh token to disk.
3. Calling `SetUserId` to store the UserId.

### Access Token Expiry

Before every authenticated `CallApi`, the service compares the current UTC Unix timestamp to
`AccessTokenContainer.ExpiresAt`. A **30-second buffer** is applied: if the token expires
within the next 30 seconds it is treated as already expired, preventing a request from
succeeding now but failing mid-flight.

```
bTokenExpired = (ExpiresAt > 0) AND (CurrentUnixTime >= ExpiresAt - 30)
```

If expired, the request is not sent. Instead it is queued and a refresh is triggered
immediately (see Section 3).

### Refresh Token Persistence

The refresh token is encrypted with Windows DPAPI (`CryptProtectData`) before being written
to disk. On the next startup, `LoadRefreshTokenContainer` reads and decrypts the token so the
user does not need to log in again until the refresh token itself expires.

---

## 3. 401 Auto-Refresh Flow

This flow is also triggered if the access token appears valid client-side but the server
still returns 401 (e.g. due to clock skew or server-side invalidation).

**Step-by-step:**

1. `CallApi` sends a request with the current access token. The server responds with `401`.

2. The 401 response is intercepted inside `CallApi_Template_Execution` (or
   `CallApi_NoTemplate_Execution`). The original request parameters are captured in
   `FJWNU_PendingJob`.

3. `Handle->MarkWaitingForRefresh()` is called so that `IsRunning()` continues to return
   `true` while the refresh is in progress.

4. `RequestTokenRefresh(ServiceType, Job)` is called. The job is pushed onto
   `PendingJobQueues[ServiceType]`.

5. If `RefreshInProgressFlags[ServiceType]` is already `true`, only the job is queued and the
   function returns — the in-progress refresh will drain the queue when it completes.
   **Only one refresh request is sent per `ServiceType` at a time.**

6. If no refresh is currently in progress, `RefreshInProgressFlags[ServiceType]` is set to
   `true` and `ExecuteTokenRefresh(ServiceType)` is called.

7. `ExecuteTokenRefresh` loads the refresh token from `ApiIdentityProvider` and POSTs to
   `AUTH_HOST/auth/refresh`:

   ```json
   { "userId": "...", "targetServer": "GameServer", "refreshToken": "..." }
   ```

8. **On success:** `DrainPendingJobs_Success` is called with the new access token. The new
   token is stored in `ApiIdentityProvider`. Every job in `PendingJobQueues[ServiceType]` has
   its `OnTokenReady` callback invoked, which re-sends the original request with the fresh
   token. The flag is cleared.

9. **On failure:** `DrainPendingJobs_Failure` is called with the error code and message. Every
   job's `OnTokenFailed` callback is invoked, delivering the error to the original caller. The
   flag is cleared.

> **Note:** Jobs that were queued because the access token was expired **before** the request
> was sent (step checked in `CallApi_Template`) go through the same queue and drain mechanism
> as jobs that received a live 401, so the behaviour is identical from the caller's perspective.

---

## 4. Handle Lifecycle During Refresh

`UJWNU_HttpRequestJobHandle` is designed so that a single handle object can represent a
request across a token refresh cycle.

| Event | Internal state change | Effect on `IsRunning()` |
|---|---|---|
| `CallApi` called | `BindJob(Job)` | `true` (job running) |
| 401 detected | `MarkWaitingForRefresh()` | `true` (waiting for refresh) |
| Refresh succeeds | `ClearWaitingForRefresh()`, `BindJob(newJob)` | `true` (new job running) |
| New job completes | Job notifies handle | `false` |
| Refresh fails | `ClearWaitingForRefresh()`, error delivered | `false` |

### Cancelling During a Refresh

If `Handle->Cancel()` is called while the handle is in the `WaitingForRefresh` state:

- `bIsCancelled` is set to `true` on the handle.
- The underlying job (if any) is cancelled immediately.
- When `OnTokenReady` fires after the refresh completes, the lambda checks
  `Handle->IsCancelled()` **before** re-sending. If cancelled, it calls
  `ClearWaitingForRefresh()` and returns without creating a new job.

This guarantees that a cancelled request is never silently re-sent after a 401 refresh.

---

## 5. Token Security

| Token | Storage | Lifetime |
|---|---|---|
| Access token (`FJWNU_AccessTokenContainer`) | Memory only (per `ServiceType` in `ApiIdentityProvider`) | Process lifetime; discarded on shutdown |
| Refresh token (`FJWNU_RefreshTokenContainer`) | DPAPI-encrypted binary file | Persists across restarts until `ExpiresAt` |
| UserId (`FString`) | Memory only | Process lifetime |

### Refresh Token Encryption

The refresh token container is encrypted using Windows DPAPI (`CryptProtectData`) with a
device-specific entropy salt:

```
Entropy salt = FPlatformMisc::GetDeviceId() + "JWNetworkUtility"
```

The encrypted binary is written to:

```
<Project>/Saved/Config/JWNetworkUtility/auth_GameServer.bin
<Project>/Saved/Config/JWNetworkUtility/auth_AuthServer.bin
```

One file exists per `ServiceType`. The file is created by `SaveRefreshTokenContainer` and
read by `LoadRefreshTokenContainer`. The DPAPI binding to the device ID means the file cannot
be decrypted on a different machine.

> **Note:** This encryption is Windows-only. On other platforms the refresh token persistence
> mechanism would need a platform-appropriate equivalent.

---

## 6. On-Screen Debug Messages

Enable real-time debug overlays via the console variable `JWNU.DebugScreen`:

```
JWNU.DebugScreen 1    // enable
JWNU.DebugScreen 0    // disable
```

The following messages are displayed at key points in the token refresh flow:

| Event | Color | Message |
|---|---|---|
| Access token expired → queue | Yellow | `[JWNU] Access Token Expired — Queuing refresh for {ServiceType}` |
| 401 response → refresh trigger | Orange | `[JWNU] 401 Unauthorized — Triggering token refresh for {ServiceType}` |
| Refresh API called | Cyan | `[JWNU] Calling Refresh API : {URL}` |
| Refresh success → drain queue | Green | `[JWNU] Token Refresh SUCCESS — Draining N pending jobs` |
| Refresh failure → drain error | Red | `[JWNU] Token Refresh FAILED — {Code}: {Message} (N jobs drained)` |

These messages are rendered via `GEngine->AddOnScreenDebugMessage` using the
`JWNU_SCREEN_DEBUG` macro defined in `JWNetworkUtility.h`.

See [Configuration](https://github.com/prayslaks/JWNetworkUtility/wiki/Configuration) for the full
console variable reference.
