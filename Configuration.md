### Configure Host Addresses

The plugin reads server addresses from `Config/DefaultJWNetworkUtility.ini`.
The default values point to the local test server:

```ini
[/Script/JWNetworkUtility.JWNU_GIS_ApiHostProvider]
GameServer="127.0.0.1:5000"
AuthServer="127.0.0.1:5000"
```

Modify these values if you are using a remote server or a different port.
To override them in a host project, add the same section to the project's `Config/DefaultJWNetworkUtility.ini`.

### Adding a New Service Type

`GameServer` and `AuthServer` are the two service types built into the plugin. To add a new one (e.g. `ShopServer`), three files must be edited:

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

**2. Register the host key — `Source/JWNetworkUtility/Private/JWNU_GIS_ApiHostProvider.cpp`**

Add a `TryLoad` call for the new enum value inside `Initialize`:

```cpp
TryLoad(EJWNU_ServiceType::GameServer, TEXT("GameServer"));
TryLoad(EJWNU_ServiceType::AuthServer, TEXT("AuthServer"));
TryLoad(EJWNU_ServiceType::ShopServer, TEXT("ShopServer"));   // ← add here
```

**3. Add the INI entry — `Config/DefaultJWNetworkUtility.ini`**

```ini
[/Script/JWNetworkUtility.JWNU_GIS_ApiHostProvider]
GameServer="127.0.0.1:5000"
AuthServer="127.0.0.1:5000"
ShopServer="127.0.0.1:6000"   ; ← add here
```

After rebuilding, the new `ShopServer` service type is available in both C++ and Blueprint as `EJWNU_ServiceType::ShopServer`.