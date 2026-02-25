# C++ Usage

## Table of Contents

1. [Overview](#1-overview)
2. [Module Setup](#2-module-setup)
3. [Template API Calls](#3-template-api-calls)
4. [Non-Template API Calls](#4-non-template-api-calls)
5. [Job Handle Pattern](#5-job-handle-pattern)
6. [Direct HTTP Layer](#6-direct-http-layer)
7. [Identity Provider API](#7-identity-provider-api)

---

## 1. Overview

The plugin exposes two C++ entry points on `UJWNU_GIS_ApiClientService`:

| Function | Response delivery | Use when |
|---|---|---|
| `CallApi_Template<T>()` | Typed struct via `TFunction` callback | You want automatic JSON→struct parsing |
| `CallApi_NoTemplate()` | Raw `FString` via delegate callback | You need the raw body or custom parsing, Blueprint |

Both are **static** functions — no subsystem pointer needed. Both return a
`UJWNU_HttpRequestJobHandle*` for cancellation and status checks, and both support
the full authentication pipeline: host resolution, access token injection, and 401
auto-refresh with per-`ServiceType` queuing.

The layers below (`HttpClientHelper`, `ApiIdentityProvider`, `ApiHostProvider`) are also
accessible directly for advanced use cases.

---

## 2. Module Setup

Add `JWNetworkUtility` to your module's dependency list in `Build.cs`:

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
    "JWNetworkUtility",
});
```

Then include the service header wherever you call the API:

```cpp
#include "JWNU_GIS_ApiClientService.h"
```

That single include pulls in `JWNetworkUtilityTypes.h`, `JWNetworkUtilityDelegates.h`,
`JWNU_HttpRequestJobHandle.h`, and the provider headers transitively.

---

## 3. Template API Calls

### Signature

```cpp
template<typename StructType>
static UJWNU_HttpRequestJobHandle* UJWNU_GIS_ApiClientService::CallApi_Template(
    const UObject*                        WorldContextObject,
    const EJWNU_HttpMethod                InMethod,
    const EJWNU_ServiceType               InServiceType,
    const FString                         InEndpoint,
    const FString&                        InContentBody,
    const TMap<FString, FString>&         InQueryParams,
    TFunction<void(const StructType&)>    OnGetCustomStruct,
    const FOnHttpRequestJobRetryDelegate& OnHttpRequestJobRetry = {},
    const bool                            bRequiresAuth = true
);
```

`StructType` must be a `USTRUCT` that is compatible with `FJsonObjectConverter::JsonObjectStringToUStruct`.
It must have at least `Code (FString)` and `Message (FString)` fields because the error
paths assign to those directly. Using a struct that inherits from `FJWNU_RES_Base` satisfies
this requirement automatically.

### Basic GET Request

```cpp
UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
    this,                           // WorldContextObject
    EJWNU_HttpMethod::Get,
    EJWNU_ServiceType::GameServer,
    TEXT("/api/data"),
    TEXT(""),                       // no body for GET
    {},                             // no query params
    [](const FJWNU_RES_Data& Response)
    {
        if (Response.Success)
        {
            UE_LOG(LogTemp, Log, TEXT("Data: %s"), *Response.Data);
        }
        else
        {
            UE_LOG(LogTemp, Warning, TEXT("[%s] %s"), *Response.Code, *Response.Message);
        }
    }
);
```

### POST Request with JSON Body

```cpp
// Build a request struct and serialize it
FJWNU_REQ_Data RequestData;
RequestData.Data = TEXT("hello world");

FString Body;
FJsonObjectConverter::UStructToJsonObjectString(RequestData, Body);

UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
    this,
    EJWNU_HttpMethod::Post,
    EJWNU_ServiceType::GameServer,
    TEXT("/api/data"),
    Body,
    {},
    [](const FJWNU_RES_Data& Response)
    {
        UE_LOG(LogTemp, Log, TEXT("Posted: %s"), *Response.Message);
    }
);
```

### With Query Parameters

```cpp
TMap<FString, FString> Params;
Params.Add(TEXT("delay"), TEXT("2"));
Params.Add(TEXT("status"), TEXT("500"));

UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
    this,
    EJWNU_HttpMethod::Get,
    EJWNU_ServiceType::GameServer,
    TEXT("/api/data"),
    TEXT(""),
    Params,
    [](const FJWNU_RES_Data& Response)
    {
        UE_LOG(LogTemp, Log, TEXT("Code: %s"), *Response.Code);
    }
);
```

### Unauthenticated Request

Pass `bRequiresAuth = false` to skip all token logic. The access token is not attached
to the request and no 401 handling is performed.

```cpp
UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Base>(
    this,
    EJWNU_HttpMethod::Get,
    EJWNU_ServiceType::GameServer,
    TEXT("/health"),
    TEXT(""),
    {},
    [](const FJWNU_RES_Base& Response)
    {
        UE_LOG(LogTemp, Log, TEXT("Health: %s"), *Response.Code);
    },
    {},    // no retry delegate
    false  // bRequiresAuth = false
);
```

### With Retry Delegate

```cpp
FOnHttpRequestJobRetryDelegate OnRetry;
OnRetry.BindLambda([](const int32 AttemptNumber)
{
    UE_LOG(LogTemp, Warning, TEXT("Retry attempt %d"), AttemptNumber);
});

UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
    this,
    EJWNU_HttpMethod::Get,
    EJWNU_ServiceType::GameServer,
    TEXT("/api/data"),
    TEXT(""),
    {},
    [](const FJWNU_RES_Data& Response) { /* ... */ },
    OnRetry
);
```

---

## 4. Non-Template API Calls

### Signature

```cpp
static UJWNU_HttpRequestJobHandle* UJWNU_GIS_ApiClientService::CallApi_NoTemplate(
    const UObject*                        WorldContextObject,
    const EJWNU_HttpMethod                InMethod,
    const EJWNU_ServiceType               InServiceType,
    const FString&                        InEndpoint,
    const FString&                        InContentBody,
    const TMap<FString, FString>&         InQueryParams,
    const FOnHttpResponseDelegate&        OnHttpResponse,
    const FOnHttpRequestJobRetryDelegate& OnHttpRequestJobRetry = {},
    const bool                            bRequiresAuth = true
);
```

The response is delivered as `(EJWNU_HttpStatusCode StatusCode, FString ResponseBody)`.
You parse `ResponseBody` manually — typically with `FJsonObjectConverter` or the plugin's
`ConvertJsonStringToStruct` helper.

### Example

```cpp
FOnHttpResponseDelegate OnResponse;
OnResponse.BindWeakLambda(this,
    [this](const EJWNU_HttpStatusCode StatusCode, const FString& ResponseBody)
    {
        if (StatusCode == EJWNU_HttpStatusCode::OK)
        {
            FJWNU_RES_Data ParsedResponse;
            if (FJsonObjectConverter::JsonObjectStringToUStruct(ResponseBody, &ParsedResponse))
            {
                UE_LOG(LogTemp, Log, TEXT("Data: %s"), *ParsedResponse.Data);
            }
        }
        else
        {
            UE_LOG(LogTemp, Warning, TEXT("Error %s: %s"),
                *UEnum::GetValueAsString(StatusCode), *ResponseBody);
        }
    });

UJWNU_HttpRequestJobHandle* Handle = UJWNU_GIS_ApiClientService::CallApi_NoTemplate(
    this,
    EJWNU_HttpMethod::Get,
    EJWNU_ServiceType::GameServer,
    TEXT("/api/data"),
    TEXT(""),
    {},
    OnResponse
);
```

> **Note:** `CallApi_NoTemplate` is the function `UJWNU_BFL_ApiClientService::CallApi`
> wraps internally. The Blueprint node and this function have identical authentication
> and 401-refresh behaviour.

---

## 5. Job Handle Pattern

### Storing and Using the Handle

Both `CallApi_Template` and `CallApi_NoTemplate` return a `UJWNU_HttpRequestJobHandle*`
immediately — before the HTTP response arrives. Store this in a `UPROPERTY` to prevent
garbage collection:

```cpp
// In your header:
UPROPERTY()
TObjectPtr<UJWNU_HttpRequestJobHandle> PendingHandle;

// In your source:
PendingHandle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
    this, EJWNU_HttpMethod::Get, EJWNU_ServiceType::GameServer,
    TEXT("/api/data"), TEXT(""), {},
    [this](const FJWNU_RES_Data& Response) { /* ... */ }
);
```

### Polling State

```cpp
// True while the job runs OR while waiting for a 401 token refresh
bool bInFlight = PendingHandle && PendingHandle->IsRunning();

// True after Cancel() was called
bool bWasCancelled = PendingHandle && PendingHandle->IsCancelled();
```

### Cancellation

```cpp
void AMyActor::EndPlay(const EEndPlayReason::Type Reason)
{
    if (PendingHandle && PendingHandle->IsRunning())
    {
        PendingHandle->Cancel();
    }
    Super::EndPlay(Reason);
}
```

Calling `Cancel()` on a handle that is in the middle of a 401 refresh is safe — the retry
is silently skipped when the new token arrives.

### Multiple Concurrent Handles

Each `CallApi` call produces a distinct handle. Track multiple in-flight requests
independently:

```cpp
UPROPERTY()
TObjectPtr<UJWNU_HttpRequestJobHandle> FetchHandle;

UPROPERTY()
TObjectPtr<UJWNU_HttpRequestJobHandle> PostHandle;

void AMyActor::FetchData()
{
    // Cancel any existing fetch before starting a new one
    if (FetchHandle && FetchHandle->IsRunning())
    {
        FetchHandle->Cancel();
    }

    FetchHandle = UJWNU_GIS_ApiClientService::CallApi_Template<FJWNU_RES_Data>(
        this, EJWNU_HttpMethod::Get, EJWNU_ServiceType::GameServer,
        TEXT("/api/data"), TEXT(""), {},
        [this](const FJWNU_RES_Data& Response) { /* ... */ }
    );
}
```

### Handle Validity After 401 Refresh

A handle returned by `CallApi_Template` or `CallApi_NoTemplate` remains valid and
represents the **same logical request** through a 401 cycle:

1. Request sent → handle bound to Job A
2. Server returns 401 → `Handle->IsRunning()` stays `true`
3. Plugin refreshes token → new Job B created → handle rebound to Job B
4. Job B completes → callback fires → `Handle->IsRunning()` becomes `false`

Your code that holds the handle never needs to know a refresh occurred.

---

## 6. Direct HTTP Layer

For cases where you need to bypass the authentication pipeline entirely, use
`UJWNU_GIS_HttpClientHelper` directly. This returns a `UJWNU_HttpRequestJob*`
(not a handle) and does **not** perform 401 handling or token injection.

### `SendRequest_CustomResponse`

Non-2xx responses are normalized to the standard error JSON envelope before the
callback fires.

```cpp
FOnHttpRequestCompletedDelegate OnCompleted;
OnCompleted.BindWeakLambda(this,
    [](const int32 StatusCode, const FString& ResponseBody)
    {
        UE_LOG(LogTemp, Log, TEXT("[%d] %s"), StatusCode, *ResponseBody);
    });

UJWNU_HttpRequestJob* Job = UJWNU_GIS_HttpClientHelper::SendRequest_CustomResponse(
    this,
    EJWNU_HttpMethod::Get,
    TEXT("http://127.0.0.1:5000/health"),
    TEXT(""),   // no auth token
    TEXT(""),   // no body
    {},
    OnCompleted
);
```

### `SendRequest_RawResponse`

The response body is delivered exactly as received from the server, with no normalization.
Non-2xx responses are **not** rewritten to the error envelope.

```cpp
UJWNU_HttpRequestJob* Job = UJWNU_GIS_HttpClientHelper::SendRequest_RawResponse(
    this,
    EJWNU_HttpMethod::Get,
    TEXT("http://127.0.0.1:5000/health"),
    TEXT(""),
    TEXT(""),
    {},
    OnCompleted
);
```

> **Note:** `UJWNU_HttpRequestJob` is a `UObject`. If you need to cancel it manually, call
> `Job->Cancel()`. However, for most use cases prefer the handle pattern from Section 5,
> which wraps cancellation safely across 401 refresh cycles.

---

## 7. Identity Provider API

`UJWNU_GIS_ApiIdentityProvider` manages tokens and UserId. You rarely need to call it
directly — `CallApi_Template` and `CallApi_NoTemplate` handle token lookup automatically.
Use these functions only when implementing a custom login or session flow.

### Get the Subsystem

```cpp
UJWNU_GIS_ApiIdentityProvider* IdentityProvider = UJWNU_GIS_ApiIdentityProvider::Get(this);
if (!IdentityProvider) { return; }
```

### Access Token (Memory Only)

```cpp
// Read
FJWNU_AccessTokenContainer AccessToken;
if (IdentityProvider->GetAccessTokenContainer(EJWNU_ServiceType::GameServer, AccessToken))
{
    UE_LOG(LogTemp, Log, TEXT("Token: %s"), *AccessToken.AccessToken);
}

// Write (e.g. after a successful login response)
FJWNU_AccessTokenContainer NewToken(LoginResponse.AccessToken, LoginResponse.ExpiresAt);
IdentityProvider->SetAccessTokenContainer(EJWNU_ServiceType::GameServer, NewToken);
```

### Refresh Token (DPAPI-Encrypted, Disk-Persisted)

```cpp
// Save to disk (call after login/refresh to persist the token)
FJWNU_RefreshTokenContainer RefreshToken(LoginResponse.RefreshToken, LoginResponse.RefreshTokenExpiresAt);
UJWNU_GIS_ApiIdentityProvider::SetRefreshTokenContainer(
    EJWNU_ServiceType::GameServer, RefreshToken);

// Load from disk (call on startup to restore a previous session)
FJWNU_RefreshTokenContainer Loaded;
if (UJWNU_GIS_ApiIdentityProvider::GetRefreshTokenContainer(
        EJWNU_ServiceType::GameServer, Loaded))
{
    UE_LOG(LogTemp, Log, TEXT("Loaded refresh token, expires at %lld"), Loaded.ExpiresAt);
}
```

> **Note:** The static overloads (`GetRefreshTokenContainer` / `SetRefreshTokenContainer`)
> are the C++-friendly versions that return `bool` directly without the `EJWNU_TokenGetResult`
> output parameter used by the Blueprint overloads.

### UserId

```cpp
// Set after login
IdentityProvider->SetUserId(LoginResponse.UserId);

// Read anywhere
FString UserId = IdentityProvider->GetUserId();
```

### Clear Session

Resets the access token for a `ServiceType` back to its default invalid state while
keeping the UserId intact. Call this after a logout that only invalidates one server's
session.

```cpp
IdentityProvider->ClearSession(EJWNU_ServiceType::GameServer);
```
