# Getting Started — JWNetworkUtility

This guide walks you through setting up the JWNetworkUtility plugin test environment step by step.

**※ If you can't see the image clearly, use browser Zoom In/Out.**

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Plugin Setup](#2-plugin-setup)
3. [Running the Test Server](#3-running-the-test-server)
4. [Using Test Assets](#4-using-test-assets)

---

## 1. Prerequisites

### Install Python

To run the test server from source, **Python 3.10 or later** is required.

1. Download the latest Python 3.x installer from [https://www.python.org/downloads/](https://www.python.org/downloads/).
2. During installation, check **"Add Python to PATH"**.
3. After installation, verify it in a terminal (Command Prompt or PowerShell):

```bash
python --version
```

> **Note:** If `dist/main.exe` is provided, you can run the server without installing Python at all. See [Step 3](#3-running-the-test-server) for details.

### Dependencies

The server requires the following packages (installed in Step 3, Option B):

| Package | Purpose |
|---|---|
| `fastapi` | Web API framework |
| `uvicorn` | ASGI server (FastAPI runtime) |
| `pyjwt` | JWT token creation and verification |
| `python-dotenv` | Load `.env` environment variable file |

---

## 2. Plugin Setup

### Enable the Plugin in Unreal Editor

1. Open your project in Unreal Editor.
2. Go to **Edit → Plugins** in the top menu.
3. Search for `JWNetworkUtility`.
4. Confirm the **JWNetworkUtility** plugin is enabled (checked).
5. If it is not enabled, check the checkbox and restart the editor.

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

---

## 3. Running the Test Server

### Option A — Pre-built Executable (Recommended, no Python required)

Run the server immediately without configuring a Python environment:

```
TestServer/dist/main.exe
```

Double-click the file or run it from a terminal. The server starts on port `5000`.

### Option B — Run from Source

Complete [Step 1](#1-prerequisites) first, then follow these steps.

**1. Create a virtual environment**

Creating a virtual environment keeps the server's dependencies isolated from your global Python installation.

```bash
cd TestServer
python -m venv .venv
```

Activate it:

- **Windows (Command Prompt)**
  ```bat
  .venv\Scripts\activate
  ```
- **Windows (PowerShell)**
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
- **macOS / Linux**
  ```bash
  source .venv/bin/activate
  ```

When activated, your terminal prompt changes to show `(.venv)`.
To deactivate later, run `deactivate`.

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Create the environment variable file (optional)**

```bash
cd TestServer
cp .env.example .env
```

Open `.env` and fill in the values as needed.
If SMTP is not configured, the server still runs normally and email verification codes are **printed to the server console** instead.

```env
# Server log language (ko / en)
LOG_LANG=en

# SMTP settings (if not set, codes are printed to the console)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=your-email@gmail.com
```

**4. Start the server**

```bash
python main.py
```

Or with `--reload` for auto-restart on code changes:

```bash
uvicorn main:app --reload --port 5000
```

**5. Verify the server is running**

When the server starts successfully, the following banner is displayed:

```
  ╔══════════════════════════════════════════╗
  ║   JWNetworkUtility Test Server           ║
  ╠══════════════════════════════════════════╣
  ║  SMTP: Not configured (console output mode)  ║
  ║  Access Token TTL:     15s              ║
  ║  Refresh Token TTL:    60s              ║
  ║  Verify Code TTL:     300s              ║
  ╚══════════════════════════════════════════╝
```

Open [http://127.0.0.1:5000/health](http://127.0.0.1:5000/health) in a browser. A `"Success": true` response confirms the server is running.

### Endpoint Reference

| Method | Path | Auth Required | Description |
|---|---|:---:|---|
| GET | `/health` | No | Health check |
| GET | `/timeout?second=N` | No | Timeout simulation (max 60s) |
| POST | `/auth/register/send-code` | No | Send email verification code |
| POST | `/auth/register/verify-code` | No | Verify the code |
| POST | `/auth/register` | No | Complete registration |
| POST | `/auth/login` | No | Login (issues JWT) |
| POST | `/auth/refresh` | No | Refresh the access token |
| POST | `/auth/logout` | Yes | Logout |
| POST | `/auth/reset` | No | Reset all server data |
| GET/POST/PUT/DELETE | `/api/data` | Yes | CRUD test (supports `?delay=N&status=CODE`) |
| GET | `/debug/users/registered` | No | List registered users (dev) |
| GET | `/debug/users/active` | No | List active sessions (dev) |
| GET | `/debug/verifications` | No | Verification code status (dev) |

> **OpenAPI UI:** While the server is running, open [http://127.0.0.1:5000/docs](http://127.0.0.1:5000/docs) to test all endpoints interactively via Swagger UI.

### Command-line Options (`python main.py`)

| Option | Default | Description |
|---|---|---|
| `--host` | `0.0.0.0` | Bind host |
| `--port` | `5000` | Bind port |
| `--access-token-expire` | `60` | Access token expiry in seconds |
| `--refresh-token-expire` | `360` | Refresh token expiry in seconds |

Example:

```bash
python main.py --port 8080 --access-token-expire 30
```

---

## 4. Using Test Assets

The plugin content folder (`Plugins/JWNetworkUtility/Content`) includes a ready-to-use test level, a test actor Blueprint, sample widgets, and a Blueprint Function Library.

### Content Folder Structure

```
Content/
├── Blueprints/
│   ├── Libraries/
│   │   └── BML_ApiClientService.uasset   — Blueprint Macro Library for convenient blueprint logic.
│   └── BP_CppTester.uasset               — Inherits AActor and implements C++ logic using plugin APIs (placed in the test level)
├── Maps/
│   └── L_TestJWNetworkUtility.uasset     — Pre-configured test level with BP_CppTester placed
└── Widgets/
    ├── WBP_FullSample.uasset             — Root widget created by the Level Blueprint (contains the other Widget Blueprints)
    ├── WBP_LoginSample.uasset            — Login only (try logging in with email and password)
    ├── WBP_RegisterSample.uasset         — Registration flow (send code → verify → register)
    ├── WBP_ClientDebugSample.uasset      — Client-side debug info (displays UID and tokens; provides UI for calling authorized API endpoints)
    ├── WBP_ServerDebugSample.uasset      — Server-side debug info (registered users, active sessions)
    └── WBP_TokenViewerSample.uasset      — Sub-widget used inside WBP_ClientDebugSample to display stored access/refresh token values
```

### Opening Test Assets in Content Browser

1. Open the **Content Browser** at the bottom of the Unreal Editor.
2. In the left folder tree, click **Plugins → JWNetworkUtility Content**.
   *(If the folder is not visible, click the filter icon in the top-right and enable "Show Plugin Content".)*
3. Navigate to the subfolders described above to locate individual assets.

### Test Flow

With the test server running, follow these steps:

1. Open **`Maps/L_TestJWNetworkUtility`** in Unreal Editor.
2. Click the **Play** button (Play in Editor).
3. The Level Blueprint creates `WBP_FullSample`, which contains all four sample widgets on a single screen.

> `BP_CppTester` is also placed in the level for pure C++ API testing and is independent of the widget UI. If you are interested in the C++ API, check its implementation.

**Widget layout inside WBP_FullSample**

<img width="1286" alt="UnrealEditor_ScVaXCey4x" src="https://github.com/user-attachments/assets/13222965-063a-482d-84c3-975271c73ce7" />

**User flow — Register → Login → Client**

```
[1] WBP_RegisterSample
    → Enter email → click "Send Code"
    → Check the server console for the verification code (if SMTP is not configured)
    → Enter the code → click "Verify" → enter password → click "Register"

[2] WBP_LoginSample
    → Enter email + password → click "Login"
    → On success, UID and tokens are stored automatically by the plugin

[3] WBP_ClientDebugSample
    → Displays the current UID and stored token values
    → Use the input field and buttons to call JWT-protected API endpoints
      and verify that the 401 auto-refresh flow works correctly
```

**Server debug**

```
[4] WBP_ServerDebugSample
    → Shows the number of registered users and active sessions
    → "Reset" button calls POST /auth/reset to clear all server data
      (users, verification codes, tokens) — useful for repeating tests from scratch
```

### Calling the API from Blueprint

The basic pattern for making API calls directly from Blueprint:

**A minimal HTTP request using the `SendHttpRequest` node (lower-level):**

<img width="1808" alt="UnrealEditor_q9l1pOMgiW" src="https://github.com/user-attachments/assets/9d389be5-faea-43a1-ac77-d1ba6b421754" />

***

**Implementing the login API using the `CallApi` node (recommended):**

<img width="2028" alt="UnrealEditor_pXpkBmgLgh" src="https://github.com/user-attachments/assets/a3195646-7ae4-4d8f-b641-8787e7d33dc8" />

**Declare your own USTRUCTs for the request body and response body. See example code in `/Source/Public/JWNetworkUtilityTypes.h`.**

<img width="1328" alt="rider64_YozwOzO1aF" src="https://github.com/user-attachments/assets/61952396-c870-4fd8-aef1-aaf7f0140dcf" />

**Construct your USTRUCT and serialize it with the `ConvertStructToJsonString` node.**

<img width="1807" alt="UnrealEditor_mtdoLB5x0O" src="https://github.com/user-attachments/assets/f91d9cf8-37ae-4e07-ab0a-6af6e6074b99" />

**Call the API with all parameters: host, method, endpoint, content body, query parameters, response event, retry event, and auth settings.**

<img width="1808" alt="UnrealEditor_1x85dSyuBp" src="https://github.com/user-attachments/assets/29e79a7d-293f-44f3-b319-43b1a7a345c5" />

**Deserialize the response body using the `ConvertJsonStringToStruct` node.**

<img width="1808" alt="UnrealEditor_vOCO7LtAqQ" src="https://github.com/user-attachments/assets/ceab279d-b90f-4967-a718-a0922b7a1e8c" />

**Handle the retry event for network errors.**

<img width="1808" alt="UnrealEditor_UYkRRGezSF" src="https://github.com/user-attachments/assets/47d6f8f8-2262-4080-96ce-5061a4657b49" />

***

### Enabling On-Screen Debug Messages

To monitor the token refresh flow in real time, open the Unreal console (`` ` `` key) and type:

```
JWNU.DebugScreen 1
```

| Event | Color | Message |
|---|---|---|
| Access token expired → queued for refresh | Yellow | `Access Token Expired — Queuing refresh` |
| 401 response → refresh triggered | Orange | `401 Unauthorized — Triggering token refresh` |
| Refresh API called | Cyan | `Calling Refresh API → {URL}` |
| Refresh success → pending jobs resumed | Green | `Token Refresh SUCCESS — Draining N pending jobs` |
| Refresh failure | Red | `Token Refresh FAILED — {Code}: {Message}` |

To disable:

```
JWNU.DebugScreen 0
```

---

## Troubleshooting

| Symptom | Solution |
|---|---|
| `pip` command not found | Verify that "Add Python to PATH" was checked during installation, or use `python -m pip install -r requirements.txt`. |
| Cannot connect to server (`Connection refused`) | Confirm the server is running and that port `5000` is allowed through your firewall. |
| Plugin content folder not visible | In the Content Browser, click the filter icon (top-right) and enable **"Show Plugin Content"**. |
| Verification code email not received | If SMTP is not configured, the code is printed to the **server console window**, not sent by email. |
| Need to reset all server data | Call `POST /auth/reset` or restart the server — all in-memory data (users, tokens, codes) is cleared on restart. |
