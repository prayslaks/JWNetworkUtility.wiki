# Blueprint Usage

## Table of Contents

1. [Overview](#1-overview)
2. [Sending Requests](#2-sending-requests)
3. [Using the Request Handle](#3-using-the-request-handle)
4. [JSON ↔ Struct Conversion](#4-json--struct-conversion)
5. [Token Management](#5-token-management)
6. [Session & Identity](#6-session--identity)

---

## 1. Overview

All plugin features are exposed through `UJWNU_BFL_ApiClientService`, a
`BlueprintFunctionLibrary` whose nodes appear in the **JWNU Blueprint Function Library**
category in Blueprint. No additional setup is required — the plugin's `GameInstanceSubsystem`
objects initialize automatically when the game starts.

Key nodes at a glance:

| Node | Purpose |
|---|---|
| `CallApi` | Call a typed endpoint with automatic JWT auth and 401 refresh |
| `SendHttpRequest` | Send a raw HTTP request with an explicit auth token |
| `ConvertJsonStringToStruct` | Parse a JSON string into any `BlueprintType` struct |
| `ConvertStructToJsonString` | Serialize any `BlueprintType` struct to a JSON string |
| `LoadRefreshTokenContainer` | Load the DPAPI-encrypted refresh token from disk |
| `SaveRefreshTokenContainer` | Save the refresh token to disk (DPAPI-encrypted) |
| `GetAccessTokenContainer` / `SetAccessTokenContainer` | Read/write the in-memory access token |
| `GetUserId` / `SetUserId` | Read/write the in-memory UserId |
| `ClearSession` | Reset the access token for a `ServiceType` (UserId preserved) |
| `GetHost` | Read the configured host URL for a `ServiceType` |

---

## 2. Sending Requests

### `CallApi`

The primary request node. Resolves the host URL and access token from config automatically,
and handles 401 token refresh transparently.

```
CallApi(
    WorldContextObject,  // implicit
    ServiceType,         // EJWNU_ServiceType
    Method,              // EJWNU_HttpMethod
    Endpoint,            // FString  e.g. "/api/data"
    ContentBody,         // FString  JSON body (empty for GET)
    QueryParams,         // TMap<FString,FString>
    OnHttpResponse,      // FOnHttpResponseBPEvent delegate pin
    OnRetry,             // FOnHttpRequestJobRetryBPEvent delegate pin
    bRequiresAuth        // bool  (false skips all token logic)
) → UJWNU_HttpRequestJobHandle*
```

| Parameter | Type | Description |
|---|---|---|
| `ServiceType` | `EJWNU_ServiceType` | Determines which host URL and access token to use |
| `Method` | `EJWNU_HttpMethod` | `Get`, `Post`, `Put`, or `Delete` |
| `Endpoint` | `FString` | Path appended to the resolved host, e.g. `/api/data` |
| `ContentBody` | `FString` | JSON request body; leave empty for `Get`/`Delete` |
| `QueryParams` | `TMap<FString,FString>` | URL query parameters appended automatically |
| `OnHttpResponse` | Event | Fires with `(StatusCode EJWNU_HttpStatusCode, ResponseBody FString)` |
| `OnRetry` | Event | Fires with `(AttemptNumber int32)` on each retry attempt |
| `bRequiresAuth` | `bool` | Set `false` for unauthenticated endpoints (e.g. `/health`) |
| **Return** | `UJWNU_HttpRequestJobHandle*` | Handle object for cancellation / status polling |

> **Note:** The `OnHttpResponse` and `OnRetry` delegate pins use `AutoCreateRefTerm`, so they
> are optional — leaving them unbound is safe.

---

### `SendHttpRequest`

Lower-level variant. Sends to an explicit full URL with an explicit token. Use this when you
need to call an endpoint outside the configured `ServiceType` hosts, or when you manage tokens
manually.

```
SendHttpRequest(
    WorldContextObject,  // implicit
    Method,              // EJWNU_HttpMethod
    URL,                 // FString  full URL e.g. "http://127.0.0.1:5000/api/data"
    AuthToken,           // FString  Bearer token value
    ContentBody,         // FString
    QueryParams,         // TMap<FString,FString>
    OnHttpResponse,      // FOnHttpResponseBPEvent
    OnRetry              // FOnHttpRequestJobRetryBPEvent
) → UJWNU_HttpRequestJobHandle*
```

| Parameter | Type | Description |
|---|---|---|
| `URL` | `FString` | Complete endpoint URL including scheme and host |
| `AuthToken` | `FString` | Inserted as `Authorization: Bearer <token>` |
| `ContentBody` | `FString` | JSON request body |
| `QueryParams` | `TMap<FString,FString>` | Appended as `?key=value&...` |

> **Note:** `SendHttpRequest` does **not** perform 401 auto-refresh. If you need that behavior,
> use `CallApi` instead.

---

## 3. Using the Request Handle

Both `CallApi` and `SendHttpRequest` return a `UJWNU_HttpRequestJobHandle*`. Keep a reference
to this object to monitor or cancel the request.

| Function | Returns | Description |
|---|---|---|
| `IsRunning()` | `bool` | `true` while the underlying job is active **or** while waiting for a 401 token refresh |
| `IsCancelled()` | `bool` | `true` after `Cancel()` has been called |
| `Cancel()` | `void` | Cancels the in-flight job; if a 401 refresh is pending, the retry is skipped |

**Typical Blueprint pattern:**

1. Store the handle in a local variable when you fire `CallApi`.
2. Call `IsRunning` at any time to show a loading indicator.
3. Call `Cancel` on widget close or game mode change to abort the request cleanly.

> **Note:** `IsRunning` returns `true` during the 401 refresh window, so polling it is safe
> for controlling UI state — you do not need to distinguish "waiting for server" from
> "waiting for token refresh".

---

## 4. JSON ↔ Struct Conversion

### `ConvertJsonStringToStruct`

Parses a JSON object string into any `USTRUCT(BlueprintType)` struct.

```
ConvertJsonStringToStruct(
    JsonString,       // FString
    OutConvertResult, // EJWNU_ConvertJsonToStructResult  (exec split)
    OutStruct         // wildcard USTRUCT pin
) → bool
```

| `OutConvertResult` value | Meaning |
|---|---|
| `Success` | Parsed successfully; `OutStruct` is populated |
| `Fail` | Conversion failed for an unspecified reason |
| `InvalidJSON` | The input string is not valid JSON |
| `NoMatch` | JSON parsed but fields did not match the struct |

### `ConvertStructToJsonString`

Serializes a `USTRUCT(BlueprintType)` struct to a JSON object string.

```
ConvertStructToJsonString(
    InStruct,         // wildcard USTRUCT pin
    OutConvertResult, // EJWNU_ConvertStructToJsonResult  (exec split)
    OutJsonString     // FString
) → bool
```

| `OutConvertResult` value | Meaning |
|---|---|
| `Success` | Serialized successfully; `OutJsonString` is populated |
| `Fail` | Serialization failed |
| `NoMatch` | No matching struct data found |

> **Note:** Both nodes use `CustomThunk` (`CustomStructureParam`) to accept **any**
> `USTRUCT(BlueprintType)`. The wildcard pin will show a struct type picker in Blueprint.
> Any struct — including the built-in `FJWNU_RES_*` types — works with these nodes.

---

## 5. Token Management

### `LoadRefreshTokenContainer`

Loads the DPAPI-encrypted refresh token for a `ServiceType` from
`Saved/Config/JWNetworkUtility/auth_{ServiceType}.bin`.

```
LoadRefreshTokenContainer(
    WorldContextObject,
    ServiceType,
    OutTokenGetResult,         // EJWNU_TokenGetResult  (ExpandEnumAsExecs)
    OutRefreshTokenContainer   // FJWNU_RefreshTokenContainer  (out)
)
```

Execution splits on `OutTokenGetResult`:

| Exec pin | Meaning |
|---|---|
| `Success` | Token loaded; `OutRefreshTokenContainer` is valid |
| `Fail` | Decryption or file read failed |
| `Empty` | File does not exist (user not previously logged in) |

---

### `SaveRefreshTokenContainer`

DPAPI-encrypts and saves a refresh token container to disk.

```
SaveRefreshTokenContainer(
    WorldContextObject,
    ServiceType,
    OutTokenSetResult,        // EJWNU_TokenSetResult  (ExpandEnumAsExecs)
    InRefreshTokenContainer   // FJWNU_RefreshTokenContainer
)
```

Execution splits on `OutTokenSetResult`: `Success` or `Fail`.

---

### `GetAccessTokenContainer` / `SetAccessTokenContainer`

Read and write the in-memory access token for a `ServiceType`. The access token is **never**
written to disk — it lives only for the duration of the process.

```
GetAccessTokenContainer(
    WorldContextObject,
    ServiceType,
    OutTokenGetResult,        // EJWNU_TokenGetResult  (ExpandEnumAsExecs)
    OutAccessTokenContainer   // FJWNU_AccessTokenContainer  (out)
)

SetAccessTokenContainer(
    WorldContextObject,
    ServiceType,
    OutTokenSetResult,        // EJWNU_TokenSetResult  (ExpandEnumAsExecs)
    InAccessTokenContainer    // FJWNU_AccessTokenContainer
)
```

> **Note:** You rarely need to call these directly. `CallApi` manages the access token
> automatically. Use them only when implementing a custom login or token-injection flow.

---

## 6. Session & Identity

### `GetUserId` / `SetUserId`

Retrieve or set the UserId stored in `ApiIdentityProvider`. This is a single `FString` shared
across all service types and lives in memory only.

```
GetUserId(WorldContextObject) → FString
SetUserId(WorldContextObject, InUserId)
```

`SetUserId` is typically called after a successful login response before any authenticated
`CallApi` calls are made.

---

### `GetHost`

Returns the resolved host URL for a `ServiceType` as configured in `DefaultJWNetworkUtility.ini`.

```
GetHost(WorldContextObject, ServiceType, OutHost FString) → bool
```

Returns `false` if the host is not configured or the provider is unavailable.

---

### `ClearSession`

Resets the access token for a specific `ServiceType` back to its default "invalid" state,
**without** clearing the UserId. Use this after a logout that only invalidates one server's
session.

```
ClearSession(WorldContextObject, ServiceType)
```

> **Note:** To fully log out, also call `SaveRefreshTokenContainer` with an empty container
> (or delete the `.bin` file) so that the refresh token is not reused on the next startup.
