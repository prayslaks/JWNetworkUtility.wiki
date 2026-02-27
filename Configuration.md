# Configuration

## Configure Host Addresses

The plugin reads server addresses from `Config/DefaultJWNetworkUtility.ini`,
with a two-step lookup:

1. **Host project** `Config/DefaultJWNetworkUtility.ini` (takes priority)
2. **Plugin** `Config/DefaultJWNetworkUtility.ini` (fallback)

The plugin ships with these defaults pointing to the local test server:

```ini
[/Script/JWNetworkUtility.JWNU_GIS_ApiHostProvider]
GameServer="127.0.0.1:5000"
AuthServer="127.0.0.1:5000"
```

To point to a remote server, add the section to your **host project's**
`Config/DefaultJWNetworkUtility.ini` — the plugin file is left unchanged:

```ini
[/Script/JWNetworkUtility.JWNU_GIS_ApiHostProvider]
GameServer="api.example.com:443"
AuthServer="auth.example.com:443"
```

### Adding a New Service Type

`GameServer` and `AuthServer` are the two service types built into the plugin.
To add a new one (e.g. `ShopServer`), **two** files must be edited — no C++ changes
to `ApiHostProvider` are needed.

**1. Add the enum value — `Source/JWNetworkUtility/Public/JWNetworkUtilityTypes.h`**

```cpp
UENUM(BlueprintType)
enum class EJWNU_ServiceType : uint8
{
    GameServer,
    AuthServer,
    ShopServer,   // ← add here
};
```

**2. Add the INI entry — `Config/DefaultJWNetworkUtility.ini`**

```ini
[/Script/JWNetworkUtility.JWNU_GIS_ApiHostProvider]
GameServer="127.0.0.1:5000"
AuthServer="127.0.0.1:5000"
ShopServer="127.0.0.1:6000"   ; ← add here
```

After rebuilding, `EJWNU_ServiceType::ShopServer` is available in both C++ and Blueprint.
`ApiHostProvider` discovers the new value automatically via reflection — no registration code required.

---

## Configure HTTP Request Behavior

`UJWNU_GIS_HttpClientHelper` exposes a `DefaultRequestConfig` property via UE's config
system (`UCLASS(Config=JWNetworkUtility)`), so it can be overridden from the host project's
`Config/DefaultJWNetworkUtility.ini`.

| Field | Default | Description |
|---|---|---|
| `MaxRetries` | `3` | Maximum attempts (1 = no retry) |
| `RetryDelaySeconds` | `1.0` | Delay between retries (seconds) |
| `TimeoutSeconds` | `30.0` | Request timeout (seconds) |
| `bRetryOn5XX` | `true` | Retry on 5xx server errors |
| `bRetryOnTimeout` | `true` | Retry on timeout |
| `bRetryOnNetworkError` | `true` | Retry on network errors |

To override in your host project, add to `Config/DefaultJWNetworkUtility.ini`:

```ini
[/Script/JWNetworkUtility.JWNU_GIS_HttpClientHelper]
DefaultRequestConfig=(MaxRetries=3,RetryDelaySeconds=1.000000,TimeoutSeconds=30.000000,bRetryOn5XX=True,bRetryOnTimeout=True,bRetryOnNetworkError=True)
```

---

## Console Variables

| CVar | Default | Description |
|---|---|---|
| `JWNU.DebugScreen` | `false` | Show on-screen debug messages for the token refresh flow |

Toggle via the UE console:

```
JWNU.DebugScreen 1
JWNU.DebugScreen 0
```

See [Authentication Flow](https://github.com/prayslaks/JWNetworkUtility/wiki/Authentication-Flow)
for the full list of debug messages and their colors.
