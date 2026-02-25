# API Reference

## Table of Contents

1. [Enums](#1-enums)
2. [Structs](#2-structs)
3. [Delegates](#3-delegates)
4. [Console Variables](#4-console-variables)

---

## 1. Enums

### `EJWNU_ServiceType`

Identifies which server a request targets. Used to look up the correct host URL and
access token from their respective providers.

| Value | Description |
|---|---|
| `GameServer` | Primary game server |
| `AuthServer` | Authentication / identity server |

---

### `EJWNU_HttpMethod`

HTTP verb for a request.

| Value | HTTP method |
|---|---|
| `Get` | `GET` |
| `Post` | `POST` |
| `Put` | `PUT` |
| `Delete` | `DELETE` |

---

### `EJWNU_HttpStatusCode` (Not use in current version)

Blueprint-friendly mapping of HTTP status codes plus non-HTTP states.

| Category | Value | Display name |
|---|---|---|
| Non-HTTP | `None` | None |
| Non-HTTP | `NetworkError` | Network Error |
| Non-HTTP | `Timeout` | Timeout |
| Non-HTTP | `ParseError` | Parse Error |
| 2XX | `OK` | 200 OK |
| 2XX | `Created` | 201 Created |
| 2XX | `Accepted` | 202 Accepted |
| 2XX | `NoContent` | 204 No Content |
| 3XX | `MovedPermanently` | 301 Moved Permanently |
| 3XX | `Found` | 302 Found |
| 3XX | `NotModified` | 304 Not Modified |
| 4XX | `BadRequest` | 400 Bad Request |
| 4XX | `Unauthorized` | 401 Unauthorized |
| 4XX | `PaymentRequired` | 402 Payment Required |
| 4XX | `Forbidden` | 403 Forbidden |
| 4XX | `NotFound` | 404 Not Found |
| 4XX | `MethodNotAllowed` | 405 Method Not Allowed |
| 4XX | `NotAcceptable` | 406 Not Acceptable |
| 4XX | `ProxyAuthRequired` | 407 Proxy Auth Required |
| 4XX | `RequestTimeout` | 408 Request Timeout |
| 4XX | `Conflict` | 409 Conflict |
| 4XX | `Gone` | 410 Gone |
| 4XX | `TooManyRequests` | 429 Too Many Requests |
| 5XX | `InternalServerError` | 500 Internal Server Error |
| 5XX | `NotImplemented` | 501 Not Implemented |
| 5XX | `BadGateway` | 502 Bad Gateway |
| 5XX | `ServiceUnavailable` | 503 Service Unavailable |
| 5XX | `GatewayTimeout` | 504 Gateway Timeout |
| Other | `UnknownError` | Unknown Error |

**Helper function** (C++ only, defined inline in `JWNetworkUtilityTypes.h`):

```cpp
EJWNU_HttpStatusCode JWNU_IntToHttpStatusCode(int32 StatusCode);
```

Converts a raw `int32` HTTP status code to `EJWNU_HttpStatusCode`. Returns `NetworkError`
for code `0` (UE HTTP module failure) and `UnknownError` for any unmapped code.

---

### `EJWNU_ConvertJsonToStructResult`

Result of `ConvertJsonStringToStruct`.

| Value | Meaning |
|---|---|
| `Success` | Parsed and populated successfully |
| `Fail` | Generic conversion failure |
| `InvalidJSON` | Input string is not valid JSON |
| `NoMatch` | JSON is valid but fields do not match the struct |

---

### `EJWNU_ConvertStructToJsonResult`

Result of `ConvertStructToJsonString`.

| Value | Meaning |
|---|---|
| `Success` | Serialized successfully |
| `Fail` | Generic serialization failure |
| `NoMatch` | No matching struct data |

---

### `EJWNU_TokenGetResult`

Result of `LoadRefreshTokenContainer` and `GetAccessTokenContainer`.

| Value | Meaning |
|---|---|
| `Success` | Token loaded successfully |
| `Fail` | Load or decryption failed |
| `Empty` | No token stored (file or memory slot is absent) |

---

### `EJWNU_TokenSetResult`

Result of `SaveRefreshTokenContainer` and `SetAccessTokenContainer`.

| Value | Meaning |
|---|---|
| `Success` | Token saved/set successfully |
| `Fail` | Save or encryption failed |

---

### `EJWNU_HostGetResult`

Result of host URL lookups inside `ApiHostProvider`.

| Value | Meaning |
|---|---|
| `Success` | Host URL retrieved successfully |
| `Fail` | Provider unavailable or lookup failed |
| `Empty` | INI key exists but the value is empty |

---

## 2. Structs

### `FJWNU_RequestConfig`

Controls retry and timeout behaviour for all HTTP requests. The default values can be
overridden in `Config/DefaultJWNetworkUtility.ini`.

| Field | Type | Default | Description |
|---|---|---|---|
| `MaxRetries` | `int32` | `3` | Maximum total attempts (1 = no retry) |
| `RetryDelaySeconds` | `float` | `1.0` | Delay between retry attempts (seconds) |
| `TimeoutSeconds` | `float` | `30.0` | Request timeout (seconds) |
| `bRetryOn5XX` | `bool` | `true` | Retry on 5xx server errors |
| `bRetryOnTimeout` | `bool` | `true` | Retry on timeout |
| `bRetryOnNetworkError` | `bool` | `true` | Retry on network errors (status code 0) |

---

### `FJWNU_AccessTokenContainer`

In-memory holder for a JWT access token.

| Field | Type | Description |
|---|---|---|
| `AccessToken` | `FString` | JWT access token value; defaults to `"TRASH_TOKEN"` |
| `ExpiresAt` | `int64` | Unix timestamp of expiry; `-1` means never set |

> **Note:** A 30-second buffer is applied when checking expiry — the token is treated as
> expired if `CurrentTime >= ExpiresAt - 30`.

---

### `FJWNU_RefreshTokenContainer`

Holder for an opaque refresh token. Persisted to disk via DPAPI encryption.

| Field | Type | Description |
|---|---|---|
| `RefreshToken` | `FString` | Opaque refresh token string; defaults to `"TRASH_TOKEN"` |
| `ExpiresAt` | `int64` | Unix timestamp of expiry; `-1` means never set |

---

### Request Structs

Convenience structs for the Test Server API endpoints. All fields map 1:1 to the
corresponding JSON request body keys.

| Struct | Fields | Used for |
|---|---|---|
| `FJWNU_REQ_AuthRegisterSendCode` | `Email` | `POST /auth/register/send-code` |
| `FJWNU_REQ_AuthRegisterVerifyCode` | `Email`, `Code` | `POST /auth/register/verify-code` |
| `FJWNU_REQ_AuthRegister` | `Email`, `Password`, `Code` | `POST /auth/register` |
| `FJWNU_REQ_AuthLogin` | `Email`, `Password` | `POST /auth/login` |
| `FJWNU_REQ_AuthLogout` | `UserId`, `TargetServer`, `RefreshToken` | `POST /auth/logout` |
| `FJWNU_REQ_AuthRefresh` | `UserId`, `TargetServer`, `RefreshToken` | `POST /auth/refresh` |
| `FJWNU_REQ_Data` | `Data` | `POST/PUT /api/data` |

---

### Response Structs

| Struct | Inherits | Additional fields | Used for |
|---|---|---|---|
| `FJWNU_RES_Base` | — | `Success (bool)`, `Code (FString)`, `Message (FString)` | All responses |
| `FJWNU_RES_AuthRefresh` | `FJWNU_RES_Base` | `AccessToken`, `ExpiresAt (int64)`, `RefreshToken`, `RefreshTokenExpiresAt (int64)`, `UserId` | `POST /auth/login`, `POST /auth/refresh` |
| `FJWNU_RES_Data` | `FJWNU_RES_Base` | `Data (FString)` | `GET/POST/PUT/DELETE /api/data` |

---

## 3. Delegates

All delegates are declared in `JWNetworkUtilityDelegates.h`.

### Low-Level (Transport Layer)

| Delegate | Signature | Fired by |
|---|---|---|
| `FOnHttpRequestJobRetryDelegate` | `(int32 AttemptNumber)` | `UJWNU_HttpRequestJob` on each retry; `AttemptNumber` starts at 2 |
| `FOnHttpRequestJobCompletedDelegate` | `(bool bNetworkAvailable, int32 StatusCode, FString ResponseBody)` | `UJWNU_HttpRequestJob` when the request finishes (after all retries) |

---

### Mid-Level (HttpClientHelper)

| Delegate | Signature | Fired by |
|---|---|---|
| `FOnHttpRequestCompletedDelegate` | `(int32 StatusCode, FString ResponseBody)` | `UJWNU_GIS_HttpClientHelper` after response normalization |

---

### High-Level (Service / Blueprint Layer)

| Delegate | Signature | Fired by |
|---|---|---|
| `FOnHttpResponseDelegate` | `(EJWNU_HttpStatusCode StatusCode, FString ResponseBody)` | `UJWNU_GIS_ApiClientService` — C++ callers |
| `FOnHttpResponseBPEvent` | `(EJWNU_HttpStatusCode StatusCode, FString ResponseBody)` | `UJWNU_BFL_ApiClientService` — Blueprint callers (`DECLARE_DYNAMIC_DELEGATE`) |
| `FOnHttpRequestJobRetryBPEvent` | `(int32 AttemptNumber)` | `UJWNU_BFL_ApiClientService` — Blueprint callers (`DECLARE_DYNAMIC_DELEGATE`) |

> **Note:** `FOnHttpResponseBPEvent` and `FOnHttpRequestJobRetryBPEvent` are the dynamic
> (Blueprint-bindable) counterparts of `FOnHttpResponseDelegate` and
> `FOnHttpRequestJobRetryDelegate`. Pass them to `CallApi` and `SendHttpRequest` via the
> event delegate pins in Blueprint.

---

## 4. Console Variables

| CVar | Type | Default | Description |
|---|---|---|---|
| `JWNU.DebugScreen` | `bool` | `false` | Show on-screen debug messages (`GEngine->AddOnScreenDebugMessage`) for the 401 token refresh flow |

**Toggle via the Unreal Engine console:**

```
JWNU.DebugScreen 1
JWNU.DebugScreen 0
```

See [Authentication Flow](https://github.com/prayslaks/JWNetworkUtility/wiki/Authentication-Flow#6-on-screen-debug-messages)
for the full list of messages, colors, and trigger events.
