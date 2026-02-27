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

> **C++ users:** See [C++ Usage](https://github.com/prayslaks/JWNetworkUtility/wiki/Cpp-Usage) for the equivalent C++ API.

---

## 2. Sending Requests

### `CallApi`

The primary request node. Resolves the host URL and access token from config automatically,
and handles 401 token refresh transparently.

<img width="1567" alt="UnrealEditor_yxCIurYddk" src="https://github.com/user-attachments/assets/6c5b310e-1cf0-4d3a-b526-625fa0cb1446" />

<img width="1567" alt="UnrealEditor_bIignMT81b" src="https://github.com/user-attachments/assets/8fc75aed-7a14-44ab-98c0-89278685691a" />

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

<img width="1569" alt="UnrealEditor_rGH64fezOI" src="https://github.com/user-attachments/assets/2c621768-d3da-40ad-9611-fc473339eb62" />

<img width="1568" alt="image" src="https://github.com/user-attachments/assets/1e73ff21-2c96-464c-9799-345df85b0d84" />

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

<img width="1569" alt="UnrealEditor_nItTbOSVf3" src="https://github.com/user-attachments/assets/efa770a6-c199-49de-b92a-52a0fa4da69f" />

<img width="1568" alt="UnrealEditor_Llljo2CVxF" src="https://github.com/user-attachments/assets/7b16f2a6-0399-48b1-8f34-a54c8f50df31" />

<img width="1568" alt="UnrealEditor_vCQTjmXZeD" src="https://github.com/user-attachments/assets/4f345344-f47c-4046-92b7-28d2c706c7cb" />

**Typical Blueprint pattern:**

1. Store the handle in a local variable when you fire `CallApi`.
2. Call `IsRunning` at any time to show a loading indicator.
3. Call `Cancel` on widget close or game mode change to abort the request cleanly.
4. Call 'Check Request Go or Stop' and implement the logic using Go or Stop branches.

> **Note:** `IsRunning` returns `true` during the 401 refresh window, so polling it is safe
> for controlling UI state — you do not need to distinguish "waiting for server" from
> "waiting for token refresh".

---

## 4. JSON ↔ Struct Conversion

### `ConvertStructToJsonString`

Serializes a `USTRUCT(BlueprintType)` struct to a JSON object string.

<img width="1568" alt="image" src="https://github.com/user-attachments/assets/1125cdb8-6614-450c-abc6-f00d230328ca" />

| `OutConvertResult` value | Meaning |
|---|---|
| `Success` | Serialized successfully; `OutJsonString` is populated |
| `Fail` | Serialization failed |
| `NoMatch` | No matching struct data found |

### `ConvertJsonStringToStruct`

Parses a JSON object string into any `USTRUCT(BlueprintType)` struct.

<img width="1567" alt="UnrealEditor_YWhnQlDeqP" src="https://github.com/user-attachments/assets/c111334f-5a12-4ee1-9df1-820c7b7a222a" />

| `OutConvertResult` value | Meaning |
|---|---|
| `Success` | Parsed successfully; `OutStruct` is populated |
| `Fail` | Conversion failed for an unspecified reason |
| `InvalidJSON` | The input string is not valid JSON |
| `NoMatch` | JSON parsed but fields did not match the struct |

> **Note:** Both nodes use `CustomThunk` (`CustomStructureParam`) to accept **any**
> `USTRUCT(BlueprintType)`. The wildcard pin will show a struct type picker in Blueprint.
> Any struct — including the built-in `FJWNU_RES_*` types — works with these nodes.

---

## 5. Token Management

### `GetAccessTokenContainer`

Read in-memory access token for a `ServiceType`.

<img width="1568" alt="UnrealEditor_dXRm6IVcsY" src="https://github.com/user-attachments/assets/709fef09-6bbd-46ca-9a69-a05c262293e5" />

> **Note:** You rarely need to call these directly. `CallApi` manages the access token
> automatically. Use them only when implementing a custom login or token-injection flow.

### `LoadRefreshTokenContainer`

Loads the DPAPI-encrypted refresh token for a `ServiceType` from
`Saved/Config/JWNetworkUtility/auth_{ServiceType}.bin`.

<img width="1567" alt="image" src="https://github.com/user-attachments/assets/7e90f8d8-0db9-43b9-80cf-00b159fac104" />

### `SetAccessTokenContainer` / `SaveRefreshTokenContainer`

Write in-memory access token for a `ServiceType`. The access token is **never** written to disk — it lives only for the duration of the process.
On the other side DPAPI-encrypts and saves a refresh token container to disk.

<img width="1567" alt="image" src="https://github.com/user-attachments/assets/b3935772-595b-462d-8c0a-fce0cf566d6b" />

---

## 6. Session & Identity

### `GetUserId` / `SetUserId`

Retrieve or set the UserId stored in `ApiIdentityProvider`. This is a single `FString` shared
across all service types and lives in memory only.

<img width="1567" alt="UnrealEditor_UDLzprn6xj" src="https://github.com/user-attachments/assets/2f0aab9e-2738-49b6-83b3-ad0e3ca4abcd" />

`SetUserId` is typically called after a successful login response before any authenticated
`CallApi` calls are made.

---

### `GetHost`

Returns the resolved host URL for a `ServiceType` as configured in `DefaultJWNetworkUtility.ini`.

<img width="1567" alt="image" src="https://github.com/user-attachments/assets/366c86bd-6106-42eb-b6ca-a53d03f9e79a" />

Returns `false` if the host is not configured or the provider is unavailable.

---

### `ClearSession`

Resets the stored access token for the given `ServiceType` **without** affecting the UserId or the persisted refresh token.

Use this on logout — call your logout API endpoint first, then call `ClearSession` to discard the in-memory access token:

1. Call `POST /auth/logout` (or equivalent) with the current refresh token.
2. Call `ClearSession(ServiceType)` to clear the in-memory access token for that service.
3. Optionally call `SetUserId("")` to clear the UserId if the session is fully terminated.

> **Note:** `ClearSession` does **not** delete the refresh token file from disk. To fully sign out
> and prevent auto-login on the next startup, call `SaveRefreshTokenContainer` with an empty
> container after `ClearSession`.
