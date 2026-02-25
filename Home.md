  # JWNetworkUtility
                                                                                                                                                                                                                                                                                                                    
  **Unreal Engine 5.6 plugin — Layered HTTP API client with JWT authentication, automatic token refresh, retry/timeout handling, and Blueprint support.**                                                                                                                                                           

  > Status: Beta &nbsp;|&nbsp; Author: prayslaks &nbsp;|&nbsp; Engine: UE 5.6

  ---

  ## Features

  - **JWT Authentication** — Per-service access/refresh token lifecycle with DPAPI-encrypted persistence
  - **Auto Token Refresh** — 401 responses automatically trigger a single refresh per service type; pending requests are queued and drained on success
  - **Retry & Timeout** — Configurable retry on 5xx, timeout, and network errors via `FJWNU_RequestConfig`
  - **Blueprint Support** — Full Blueprint exposure through `UJWNU_BFL_ApiClientService`; wildcard struct parsing via `ConvertJsonStringToStruct` / `ConvertStructToJsonString`
  - **Job Handle Pattern** — `UJWNU_HttpRequestJobHandle` survives 401 refresh cycles and exposes `Cancel` / `IsRunning` / `IsCancelled`
  - **Response Normalization** — All non-2xx responses converted to a consistent JSON error structure
  - **Steam Auth** — Steam auth ticket acquisition via `UJWNU_GIS_SteamWorks`
  - **Test Server** — Bundled FastAPI server with auth, data CRUD, delay/status simulation

  ---

  ## Architecture Overview

  Blueprint Layer      UJWNU_BFL_ApiClientService
  Handle Layer         UJWNU_HttpRequestJobHandle
  Service Layer        UJWNU_GIS_ApiClientService   ← 401 refresh queue
  Provider Layer       UJWNU_GIS_ApiIdentityProvider / ApiHostProvider
  Transport Layer      UJWNU_GIS_HttpClientHelper / HttpRequestJobProcessor / HttpRequestJob
  Utility              UJWNU_GIS_CustomCodeHelper / SteamWorks

  See [Architecture](https://github.com/prayslaks/JWNetworkUtility/wiki/Architecture) for the full layer diagram and class reference.

  ---

  ## Navigation

  | Page | Description |
  |---|---|
  | [Getting Started](https://github.com/prayslaks/JWNetworkUtility/wiki/Getting-Started) | Installation, build, and first API call |
  | [Architecture](https://github.com/prayslaks/JWNetworkUtility/wiki/Architecture) | Layer diagram, class list, request flow |
  | [Configuration](https://github.com/prayslaks/JWNetworkUtility/wiki/Configuration) | INI settings, console variables |
  | [Blueprint Usage](https://github.com/prayslaks/JWNetworkUtility/wiki/Blueprint-Usage) | Blueprint nodes, struct conversion, handle usage |
  | [C++ Usage](https://github.com/prayslaks/JWNetworkUtility/wiki/Cpp-Usage) | Template API calls, job handle patterns |
  | [Authentication Flow](https://github.com/prayslaks/JWNetworkUtility/wiki/Authentication-Flow) | JWT lifecycle, 401 auto-refresh, token security |
  | [Test Server](https://github.com/prayslaks/JWNetworkUtility/wiki/Test-Server) | FastAPI test server setup and endpoints |
  | [API Reference](https://github.com/prayslaks/JWNetworkUtility/wiki/API-Reference) | Enums, structs, delegates |

  ---
  Requirements

  - Unreal Engine 5.6
  - Windows (DPAPI used for refresh token encryption)
  - OnlineSubsystemSteam (optional, for Steam auth ticket)

  ---