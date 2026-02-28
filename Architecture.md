# Architecture

## Table of Contents

1. [Overview](#1-overview)
2. [Layer Diagram](#2-layer-diagram)
3. [Class List](#3-class-list)
4. [Request Flow](#4-request-flow)
5. [Response Normalization](#5-response-normalization)

---

## 1. Overview

JWNetworkUtility is built as a five-layer stack sitting entirely inside `UGameInstanceSubsystem`
objects and `UObject`-based helpers. The Blueprint layer at the top exposes every feature through
a single `BlueprintFunctionLibrary`, while the layers beneath handle authentication token
management, host URL resolution, HTTP transport, retry/timeout, and cancellation. Each layer has
a single responsibility and communicates with the layer directly below it, so any layer can be
replaced or extended without touching the others.

---

## 2. Layer Diagram

```
──────────────────────────────────────────────────────────────────────────────────
  Blueprint Layer                                     
  UJWNU_BFL_ApiClientService (BlueprintFunctionLib)   
    - CallApi → Handle*, SendHttpRequest → Handle*    
    - ConvertJsonStringToStruct / ConvertStructToJsonString (CustomThunk wildcard)               
    - GetUserId, SetUserId, ClearSession              
──────────────────────────────────────────────────────────────────────────────────
  Handle Layer                                        
  UJWNU_HttpRequestJobHandle (UObject, BlueprintType) 
    - Cancel, IsRunning, IsCancelled                  
    - BindJob (internal: Job rebind on 401 refresh)   
    - WaitingForRefresh state management              
──────────────────────────────────────────────────────────────────────────────────
  Service Layer                                       
  UJWNU_GIS_ApiClientService (GameInstanceSubsystem)  
    - CallApi_Template<T>() → Handle*                 
    - CallApi_NoTemplate()  → Handle*                 
    - 401 auto-refresh with per-ServiceType queue     
    - Host & token resolution from providers          
──────────────────────────────────────────────────────────────────────────────────
  Provider Layer                                      
  UJWNU_GIS_ApiIdentityProvider                       
    - AccessTokenContainer + RefreshTokenContainer    
    - UserId/SessionId, DPAPI encryption              
  UJWNU_GIS_ApiHostProvider   
    - Host URL config (INI) 
──────────────────────────────────────────────────────────────────────────────────
  Transport Layer                                     
  UJWNU_GIS_HttpClientHelper (GameInstanceSubsystem)  
    - Response normalization (non-2xx → custom JSON)  
    - SendRequest_* → UJWNU_HttpRequestJob*           
  UJWNU_GIS_HttpRequestJobProcessor                   
    - ProcessHttpRequestJob → UJWNU_HttpRequestJob*   
  UJWNU_HttpRequestJob (UObject)                      
    - Retry, timeout, cancellation                    
──────────────────────────────────────────────────────────────────────────────────
  Utility
  UJWNU_GIS_CustomCodeHelper  
    - Error code → FText
  UJWNU_GIS_SteamWorks
    - Steam auth tickets (stub only)
──────────────────────────────────────────────────────────────────────────────────
```

**Blueprint Layer** — Thin static wrapper. Forwards calls to the Service Layer and returns a
`UJWNU_HttpRequestJobHandle*` to Blueprint.

**Handle Layer** — A single `UObject` per logical request. Survives 401 token-refresh cycles
by rebinding the inner `UJWNU_HttpRequestJob` after the refresh completes. Exposes `Cancel`,
`IsRunning`, and `IsCancelled` to Blueprint.

**Service Layer** — Orchestrates the entire call: resolves host and access token from the
Provider Layer, detects expired tokens, queues pending jobs, executes the actual refresh, and
drains the queue when a new token arrives.

**Provider Layer** — Stateless data stores. `ApiIdentityProvider` holds access/refresh tokens
and UserId in memory (with DPAPI-encrypted disk persistence for refresh tokens).
`ApiHostProvider` reads host URLs from the plugin's INI config.

**Transport Layer** — Sends raw HTTP requests, applies retry/timeout logic, and normalizes
all non-2xx responses to a consistent JSON error envelope.

**Utility** — `CustomCodeHelper` maps HTTP status codes to localized `FText` strings.
`SteamWorks` obtains Steam session tickets (transmission to server not yet implemented).

---

## 3. Class List

### JWNetworkUtility (Core Module)

| Class | Base | Role |
|---|---|---|
| `UJWNU_GIS_ApiClientService` | `UGameInstanceSubsystem` | High-level API entry point: template/non-template `CallApi`, 401 refresh queue per `ServiceType` |
| `UJWNU_GIS_HttpClientHelper` | `UGameInstanceSubsystem` | Low-level HTTP dispatch: raw and normalized response variants |
| `UJWNU_GIS_HttpRequestJobProcessor` | `UGameInstanceSubsystem` | Creates `UJWNU_HttpRequestJob` objects, encodes query parameters |
| `UJWNU_GIS_ApiIdentityProvider` | `UGameInstanceSubsystem` | Access token + refresh token storage, DPAPI encryption, UserId management |
| `UJWNU_GIS_ApiHostProvider` | `UGameInstanceSubsystem` | Reads host URLs from INI config; discovers `ServiceType` values via reflection |
| `UJWNU_GIS_CustomCodeHelper` | `UGameInstanceSubsystem` | Converts HTTP status codes to localized `FText` (Korean default) |
| `UJWNU_GIS_SteamWorks` | `UGameInstanceSubsystem` | Obtains Steam session auth tickets *(stub only — transmission to server not yet implemented)* |
| `UJWNU_HttpRequestJob` | `UObject` | Single HTTP request lifecycle: retry, timeout, and cancellation |
| `UJWNU_HttpRequestJobHandle` | `UObject` (`BlueprintType`) | Logical request handle: exposes `Cancel`/`IsRunning`/`IsCancelled`, survives 401 refresh |
| `UJWNU_BFL_ApiClientService` | `UBlueprintFunctionLibrary` | Blueprint-exposed API surface for all plugin features |

### JWNetworkUtilityTest (Test/Demo Module)

| Class | Base | Role |
|---|---|---|
| `AJWNU_Actor_ApiTest` | `AActor` | Test/demo actor that exercises all API features |
| `UJWNU_BFL_AuthWidget` | `UBlueprintFunctionLibrary` | Auth widget input validation helpers (email, password) |
| — | Module init | `JWNetworkUtilityTest` module startup/shutdown |

---

## 4. Request Flow

The following steps trace a `CallApi` call from Blueprint all the way to the server and back.

1. **Blueprint node fires** — `UJWNU_BFL_ApiClientService::CallApi` is called with
   `ServiceType`, `Method`, `Endpoint`, `ContentBody`, `QueryParams`, `OnHttpResponse`,
   `OnRetry`, and `bRequiresAuth`.

2. **Handle created** — `CallApi` immediately allocates a `UJWNU_HttpRequestJobHandle` object
   and returns it to the caller. The handle is valid for the lifetime of the request including
   any token refresh that occurs.

3. **Service Layer resolves providers** — `UJWNU_GIS_ApiClientService::CallApi_NoTemplate`
   calls `UJWNU_GIS_ApiHostProvider` to build the full URL, then calls
   `UJWNU_GIS_ApiIdentityProvider` to retrieve the current access token for the given
   `ServiceType` (skipped when `bRequiresAuth = false`).

4. **Token expiry check** — If the access token's `ExpiresAt` is within 30 seconds of the
   current time, or a refresh is already in progress, the job is placed in the
   `PendingJobQueues[ServiceType]` map and `Handle->MarkWaitingForRefresh()` is called.
   `IsRunning()` remains `true`. Execution resumes at step 8 once the refresh completes.

5. **Transport Layer dispatches the request** —
   `UJWNU_GIS_HttpClientHelper::SendRequest_CustomResponse` is called with the resolved URL
   and access token. It forwards to `UJWNU_GIS_HttpRequestJobProcessor`, which creates a
   `UJWNU_HttpRequestJob` and starts the UE HTTP module request.

6. **Job bound to handle** — The new `UJWNU_HttpRequestJob` is passed to
   `Handle->BindJob(Job)`. `Handle->Cancel()` now delegates to this job.

7. **Retry/timeout loop** — `UJWNU_HttpRequestJob` applies the `FJWNU_RequestConfig` rules
   (retries on 5xx, timeout, network error). The `OnRetry` delegate fires on each retry.

8. **401 detected → refresh triggered** — If the server returns `401`,
   `CallApi_Template_Execution` queues the job via `RequestTokenRefresh`, which calls
   `ExecuteTokenRefresh` once per `ServiceType`. The refresh POSTs to `/auth/refresh`.

9. **Queue drained** — On refresh success, `DrainPendingJobs_Success` updates the stored
   access token and re-executes all queued jobs with the new token. On failure,
   `DrainPendingJobs_Failure` delivers an error to every queued job's `OnTokenFailed`.

> **Detail:** See [Authentication Flow §3](https://github.com/prayslaks/JWNetworkUtility/wiki/Authentication-Flow#3-401-auto-refresh-flow) for the complete step-by-step refresh flow including handle state transitions.

10. **Response delivered** — The response body (or error envelope) is passed back up through
    `HttpClientHelper` → `ApiClientService` → the `OnHttpResponse` delegate →
    `BFL_ApiClientService` → Blueprint.

---

## 5. Response Normalization

`UJWNU_GIS_HttpClientHelper` normalizes every response before passing it up the chain.
Any non-2xx HTTP response is rewritten to the following JSON structure so that upper
layers always deal with a uniform format:

```json
{
  "Success": false,
  "Code": "<HTTP_STATUS_TEXT>",
  "Message": "<STATUS_TEXT>"
}
```

Network failures (status code `0` from UE) and timeouts are similarly wrapped:

```json
{ "Success": false, "Code": "NETWORK_ERROR", "Message": "Network unavailable" }
{ "Success": false, "Code": "TIMEOUT",        "Message": "Request timed out"   }
```

The server is expected to return:

```json
{
  "Success": true,
  "Code": "SOME_CODE",
  "Message": "Human-readable message"
}
```

Because `FJWNU_RES_Base` and its derived structs use the same field names (`Success`, `Code`,
`Message`), the normalized error envelope is always parseable by `ConvertJsonStringToStruct`
and `CallApi_Template<T>` without any extra error-path handling in the caller.

> **Note:** The normalization happens at the `HttpClientHelper` layer, so custom raw
> requests made via `SendHttpRequest` also benefit from it automatically.
