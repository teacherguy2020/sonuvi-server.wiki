**Purpose**: This page documents the SSH-based service management system that allows the now-playing system to remotely control services running on the moOde audio player host. This includes starting/stopping scrobbling services (`mpdscribble`), VU meter display services (`peppymeter`), and other moOde system services via `systemctl` commands.

For information about moOde display URL control and `.xinitrc` modification, see [moOde Display Control](#6.3). For runtime configuration and feature flags, see [Configuration Management](#9.1). For SSH connectivity verification, see [Runtime Verification](#9.4).

---

## Overview

The Service Control subsystem enables administrative operations on moOde services without requiring direct access to the moOde host. All service control actions are:

1. **SSH-based**: Commands execute via SSH from the API host to the moOde host
2. **Feature-gated**: Requires runtime verification and explicit feature enablement
3. **Authenticated**: Requires the `x-track-key` header for all control actions
4. **Asynchronous**: Status polling patterns prevent UI blocking during slow SSH operations

The primary use case is controlling `mpdscribble` (Last.fm scrobbling service) directly from the configuration interface, with architecture designed to support additional services like `peppymeter`.

**Sources**: [config.html:158](), [config.html:279-289](), Diagram 7 (Architecture overview)

---

## Architecture

### SSH Command Flow

```mermaid
sequenceDiagram
    participant UI as "config.html<br/>UI Controls"
    participant API as "Backend API<br/>:3101"
    participant SSH as "SSH Client<br/>(API host)"
    participant Systemctl as "systemctl<br/>(moOde host)"
    participant Service as "Service Process<br/>(mpdscribble/peppymeter)"

    UI->>UI: "User clicks Start/Stop/Refresh"
    UI->>API: "POST /config/services/mpdscribble/action<br/>x-track-key header<br/>{action: 'start'}"
    
    API->>API: "Validate track key"
    API->>SSH: "ssh moode@moode-host<br/>sudo systemctl status mpdscribble"
    SSH->>Systemctl: "Execute command"
    Systemctl->>Service: "Query service status"
    Service-->>Systemctl: "Service state"
    Systemctl-->>SSH: "Command output"
    SSH-->>API: "SSH result"
    
    API->>API: "Parse systemctl output"
    API-->>UI: "{ok: true, running: true, installed: true}"
    
    UI->>UI: "Update status text:<br/>'Status: running (moode-host)'"
    
    Note over UI,Service: "For control actions (start/stop):"
    UI->>API: "POST /config/services/mpdscribble/action<br/>{action: 'start'}"
    API->>SSH: "ssh moode@moode-host<br/>sudo systemctl start mpdscribble"
    SSH->>Systemctl: "Execute start command"
    Systemctl->>Service: "Start service"
    Service-->>Systemctl: "Service started"
    Systemctl-->>SSH: "Success/failure"
    SSH-->>API: "Exit code + output"
    API-->>UI: "{ok: true}"
    UI->>API: "GET /config/services/mpdscribble/status<br/>(auto-refresh after action)"
```

**Sources**: [config.html:849-883](), Diagram 1 (System Topology), Diagram 7 (Configuration & Library Management)

---

### Runtime Gate Pattern

Service controls are blocked until runtime verification succeeds. The `applyRuntimeGate()` function disables all service cards when `runtimeReady` is false.

```mermaid
graph TB
    NetworkCard["Network & Runtime Card<br/>(apiNodeIp, mpdHost, sshHost)"]
    CheckBtn["Check SSH + Paths Button"]
    VerifyAPI["POST /config/runtime/verify<br/>(runtime-admin.routes.mjs)"]
    SSHTest["SSH Connectivity Test<br/>executeSSHCommand()"]
    PathTest["Path Validation Test<br/>(musicLibraryRoot, etc)"]
    
    NetworkCard --> CheckBtn
    CheckBtn --> VerifyAPI
    VerifyAPI --> SSHTest
    VerifyAPI --> PathTest
    
    SSHTest --> RuntimeFlag["runtimeReady = true"]
    PathTest --> RuntimeFlag
    
    RuntimeFlag --> GateCards["applyRuntimeGate()<br/>Unblock .gateCard elements"]
    
    GateCards --> MpdscribbleCard["#mpdscribbleCard<br/>.blocked class removed"]
    GateCards --> RatingsCard["#ratingsCard<br/>.blocked class removed"]
    GateCards --> AlexaCard["#alexaCard<br/>.blocked class removed"]
    GateCards --> LastfmCard["#lastfmCard<br/>.blocked class removed"]
    GateCards --> OtherCards["Other gated features..."]
    
    MpdscribbleCard --> EnabledCheck{"featureMpdscribbleControl<br/>checkbox enabled?"}
    EnabledCheck -->|Yes| ControlsActive["Action buttons enabled<br/>(Start/Stop/Refresh)"]
    EnabledCheck -->|No| ControlsDisabled["Action buttons disabled<br/>Status text: 'controls disabled'"]
    
    style RuntimeFlag fill:#2ecc71
    style MpdscribbleCard fill:#e74c3c
    style ControlsActive fill:#27ae60
```

The gate mechanism prevents users from attempting service control operations before SSH credentials are verified. All cards with class `.gateCard` receive CSS class `.blocked` which applies `opacity: 0.45`, `filter: grayscale(0.35)`, and `pointer-events: none` to all descendant elements.

**Sources**: [config.html:36-37](), [config.html:885-890](), [config.html:279-289]()

---

## mpdscribble Control

`mpdscribble` is a Last.fm/Libre.fm scrobbling daemon that submits track play events from MPD. The now-playing system provides UI controls to manage this service remotely.

### UI Components

The mpdscribble card in `config.html` provides:

| Element | ID | Purpose |
|---------|-----|---------|
| Feature checkbox | `featureMpdscribbleControl` | Enables/disables all service controls |
| Status text | `mpdscribbleStatus` | Displays current service state |
| Refresh button | `mpdscribbleRefreshBtn` | Queries current status |
| Start button | `mpdscribbleStartBtn` | Starts the service |
| Stop button | `mpdscribbleStopBtn` | Stops the service |

The status text format is: `"Status: {marker} ({host})"` where marker is `"running"`, `"stopped"`, or `"not installed"`.

**Sources**: [config.html:279-289]()

---

### Status Refresh Flow

```mermaid
graph TB
    RefreshBtn["User clicks Refresh<br/>or page loads with<br/>feature enabled"]
    
    RefreshBtn --> UpdateStatus["Update UI:<br/>mpdscribbleStatus.textContent<br/>= 'Status: checking…'"]
    
    UpdateStatus --> FetchAPI["fetch(API_BASE +<br/>'/config/services/mpdscribble/status'<br/>cache: 'no-store')"]
    
    FetchAPI --> ParseResp{{"Parse JSON response"}}
    
    ParseResp -->|Success| Extract["Extract fields:<br/>j.ok, j.installed,<br/>j.running, j.host"]
    ParseResp -->|Error| ErrorText["Status: error message"]
    
    Extract --> DetermineMarker{{"Determine marker text"}}
    
    DetermineMarker --> InstalledCheck{"j.installed?"}
    InstalledCheck -->|No| NotInstalled["marker = 'not installed'"]
    InstalledCheck -->|Yes| RunningCheck{"j.running?"}
    
    RunningCheck -->|Yes| Running["marker = 'running'"]
    RunningCheck -->|No| Stopped["marker = 'stopped'"]
    
    NotInstalled --> FinalUpdate["mpdscribbleStatus.textContent<br/>= 'Status: ' + marker +<br/>(j.host ? ' (' + j.host + ')' : '')"]
    Running --> FinalUpdate
    Stopped --> FinalUpdate
    ErrorText --> FinalUpdate
    
    FinalUpdate --> CacheResult["Store in mpdscribbleLastStatus<br/>(global variable)"]
```

The status endpoint returns:
```javascript
{
  ok: true,
  installed: boolean,    // Service exists on moOde host
  running: boolean,      // Service is active
  host: string          // moOde hostname for display
}
```

**Sources**: [config.html:849-864]()

---

### Action Execution Flow

```mermaid
graph TB
    ActionBtn["User clicks Start/Stop"]
    
    ActionBtn --> GetKey["key = getTrackKey()"]
    GetKey --> ValidateKey{{"key exists?"}}
    
    ValidateKey -->|No| LogError["log('Track key is required<br/>for mpdscribble actions.')"]
    ValidateKey -->|Yes| UpdateUI["mpdscribbleStatus.textContent<br/>= 'Status: ' + action + '…'"]
    
    UpdateUI --> PostAction["fetch(API_BASE +<br/>'/config/services/mpdscribble/action'<br/>method: 'POST'<br/>headers: x-track-key<br/>body: {action})"]
    
    PostAction --> ParseResp{{"Parse response"}}
    
    ParseResp -->|Error| ShowError["mpdscribbleStatus.textContent<br/>= 'Status: action failed<br/>(error message)'"]
    ParseResp -->|Success| AutoRefresh["await refreshMpdscribbleStatus()"]
    
    AutoRefresh --> StatusQuery["Fetch fresh status<br/>(see Status Refresh Flow)"]
    StatusQuery --> DisplayNew["Display updated status"]
```

Valid actions are: `"start"`, `"stop"`. The `"refresh"` button directly calls `refreshMpdscribbleStatus()` without an action POST.

**Sources**: [config.html:866-883]()

---

### Feature Synchronization

The `syncMpdscribbleUi()` function enforces feature flag state:

```javascript
function syncMpdscribbleUi() {
  const enabled = !!document.getElementById('featureMpdscribbleControl')?.checked;
  ['mpdscribbleRefreshBtn','mpdscribbleStartBtn','mpdscribbleStopBtn'].forEach((id) => {
    const el = document.getElementById(id);
    if (el) el.disabled = !enabled;
  });
  const statusEl = document.getElementById('mpdscribbleStatus');
  if (statusEl && !enabled) statusEl.textContent = 'Status: controls disabled';
}
```

This function is called:
- On page load after configuration is loaded ([config.html:1028]())
- When the feature checkbox changes state
- After saving configuration

**Sources**: [config.html:838-847]()

---

## Backend API

### Service Status Endpoint

**Route**: `GET /config/services/mpdscribble/status`

This endpoint is likely implemented in `runtime-admin.routes.mjs` (the backend route file for service control operations, importance score 554.18 based on the architecture diagrams).

Expected response format:
```json
{
  "ok": true,
  "installed": true,
  "running": false,
  "host": "moode.local"
}
```

The backend executes:
```bash
ssh moode@<moode-host> "sudo systemctl status mpdscribble"
```

Then parses the output to determine:
- **installed**: Command exit code is not 4 (service not found)
- **running**: Output contains "Active: active (running)"
- **host**: From configuration (`moode.sshHost` or derived from `mpd.host`)

**Sources**: [config.html:853](), Diagram 7 (Service Control Architecture)

---

### Service Action Endpoint

**Route**: `POST /config/services/mpdscribble/action`

**Headers**: `x-track-key` (required for authentication)

**Request body**:
```json
{
  "action": "start" | "stop"
}
```

**Response**:
```json
{
  "ok": true,
  "error": "Optional error message"
}
```

The backend executes:
```bash
ssh moode@<moode-host> "sudo systemctl <action> mpdscribble"
```

Where `<action>` is `start` or `stop`. The operation is synchronous—the API waits for the SSH command to complete before responding. After receiving the response, the UI automatically calls the status endpoint to verify the new state.

**Sources**: [config.html:872-878]()

---

## peppymeter Control

While `peppymeter` service control follows the same architecture as `mpdscribble`, the UI implementation is less prominent in the provided code. The service control would follow identical patterns:

- Feature flag: `featurePeppymeterControl` (hypothetical, following naming convention)
- Status endpoint: `/config/services/peppymeter/status`
- Action endpoint: `/config/services/peppymeter/action`
- Actions: `start`, `stop`, `restart`

The `peppymeter` service provides VU meter data that is POSTed to the now-playing API at `/peppy/vumeter` approximately 10 times per second. Controlling this service allows administrators to:

1. Stop VU meter data transmission when not using Peppy displays
2. Restart the service if data stops flowing
3. Verify the service is running when Peppy displays show no needle movement

**Sources**: Diagram 1 (System Topology - PeppyMeter data flow), Diagram 7 (Service Control mention)

---

## Configuration Integration

### Feature Flags

Service control features are controlled by configuration flags in `now-playing.config.json`:

```json
{
  "features": {
    "mpdscribbleControl": true,
    "peppymeterControl": false  // Future/optional
  }
}
```

These flags are loaded via `GET /config/runtime` and synchronized to UI checkboxes. When a flag is disabled:
- The service card becomes grayed out and non-interactive
- Status text shows "controls disabled"
- Action buttons are set to `disabled` state

**Sources**: [config.html:1025-1026](), [config.html:838-847]()

---

### Configuration Save Flow

When configuration is saved (via `saveCfg()`), the service control feature flag is included in the POST payload:

```javascript
const payload = {
  config: {
    features: {
      mpdscribbleControl: !!document.getElementById('featureMpdscribbleControl')?.checked,
      // ... other feature flags
    }
  }
};
```

After a successful save, the system prompts for a service restart via the restart modal. This modal offers:
- **Later**: Dismiss the modal, changes take effect next time services restart
- **Restart services now**: Execute immediate restart (implementation details in backend)

**Sources**: [config.html:1143-1155](), [config.html:435-444]()

---

## SSH Configuration Requirements

Service control operations require properly configured SSH access from the API host to the moOde host. The configuration must specify:

| Config Path | Purpose | Example |
|-------------|---------|---------|
| `moode.sshHost` | Target host for SSH commands | `"10.0.0.254"` or `"moode.local"` |
| `moode.sshUser` | SSH username | `"moode"` (default) |
| SSH key authentication | Passwordless sudo access | `~/.ssh/id_ed25519` |

The setup process is documented in [config.html:208-214]() with commands:

```bash
ssh-keygen -t ed25519 -C "now-playing-api-to-moode"
ssh-copy-id moode@<moode-host>
ssh moode@<moode-host> "sudo systemctl status mpd"
```

The SSH user must have passwordless sudo access for `systemctl` commands. If sudo prompts for a password, service control operations will fail with timeout errors.

**Sources**: [config.html:208-214](), [config.html:1046-1059]()

---

## Error Handling

### Common Failure Modes

1. **SSH connection failure**
   - Status shows: "Status: SSH connection failed"
   - Cause: Network unreachable, SSH daemon not running, firewall blocking port 22
   - Resolution: Verify network connectivity, check SSH service on moOde host

2. **Authentication failure**
   - Status shows: "Status: Permission denied (publickey)"
   - Cause: SSH key not copied to moOde host, wrong username
   - Resolution: Re-run `ssh-copy-id`, verify `sshUser` configuration

3. **Sudo permission denied**
   - Status shows: "Status: action failed (sudo: no tty present)"
   - Cause: SSH user lacks passwordless sudo for systemctl
   - Resolution: Add sudoers rule on moOde host

4. **Service not installed**
   - Status shows: "Status: not installed"
   - Cause: Service package not present on moOde host
   - Resolution: Install service (e.g., `sudo apt install mpdscribble`)

5. **Track key missing**
   - Log shows: "Track key is required for mpdscribble actions."
   - Cause: No track key configured in Network & Runtime card
   - Resolution: Set track key in configuration

**Sources**: [config.html:862-863](), [config.html:881-882](), [config.html:868]()

---

## State Management

### Client State Variables

```javascript
let mpdscribbleLastStatus = null;  // Cached status response
```

The `mpdscribbleLastStatus` global variable caches the most recent status response. This allows:
- Status display without re-querying the API
- Comparison of states before/after actions
- Offline display of last known state

The variable is updated by `refreshMpdscribbleStatus()` after every successful status fetch.

**Sources**: [config.html:838](), [config.html:856]()

---

### UI State Synchronization

The mpdscribble UI state is synchronized at multiple points:

1. **Initial page load**: [config.html:1098-1100]()
   - Load configuration
   - Apply feature flag to checkbox
   - Call `syncMpdscribbleUi()`
   - If feature enabled, call `refreshMpdscribbleStatus()`

2. **Feature checkbox change**:
   - User toggles checkbox
   - Call `syncMpdscribbleUi()` to enable/disable buttons

3. **Configuration save**:
   - User clicks "Save Configuration"
   - Feature flag written to config file
   - Call `syncMpdscribbleUi()` to reflect saved state

4. **Action completion**:
   - User clicks Start/Stop
   - Action POST completes
   - Call `refreshMpdscribbleStatus()` to update display

This ensures the UI always reflects both the configuration state (feature enabled/disabled) and the runtime state (service running/stopped).

**Sources**: [config.html:1098-1100](), [config.html:838-847]()

---

## Extension Pattern

The service control architecture is designed to support additional services beyond `mpdscribble`. To add a new service:

1. **Add feature flag**: `features.{serviceName}Control` in configuration
2. **Create UI card**: Copy pattern from mpdscribble card with unique IDs
3. **Add backend routes**: 
   - `GET /config/services/{serviceName}/status`
   - `POST /config/services/{serviceName}/action`
4. **Implement SSH commands**: Execute appropriate `systemctl` commands
5. **Add sync function**: `sync{ServiceName}Ui()` following the pattern in [config.html:838-847]()
6. **Call on load**: Add feature flag check and status refresh in `loadCfg()`

The pattern is fully generic and can support any systemd service that requires remote control from the now-playing interface.

**Sources**: [config.html:279-289](), [config.html:838-883]()

# Diagnostics Interface




The diagnostics interface (`diagnostics.html`) is a comprehensive development and debugging tool that provides endpoint testing, live UI previews, and queue inspection capabilities. This interface is designed for developers and administrators to test API endpoints, monitor UI rendering, and control playback without switching contexts.

For general system configuration, see [Configuration Management](#9.1). For service-level administration, see [Service Control](#9.2). For API endpoint reference, see [API Endpoints Reference](#8.5).

---

## Overview

The diagnostics interface serves three primary functions:

1. **Endpoint Testing**: Interactive testing of any backend API endpoint with request customization and response inspection
2. **Live UI Previews**: Real-time embedded previews of all UI variants (index, player, peppy, controller, kiosk) with zoom controls
3. **Queue Management**: Visual queue inspection with playback controls, ratings, and track manipulation

The interface is accessible at `http://<host>:8101/diagnostics.html` and can be embedded within `app.html` as a tab or accessed standalone via `?standalone=1` query parameter.

**Sources:** [diagnostics.html:1-24]()

---

## Accessing the Interface

### Shell Redirect Pattern

When accessed as a standalone page without the `?standalone=1` parameter, the interface automatically redirects to `app.html?page=diagnostics.html` to maintain consistent navigation. This behavior is controlled by an inline script that runs before the page fully loads:

```javascript
// Shell redirect logic
if (window.top !== window.self) return; // Already in iframe
const file = String(location.pathname.split('/').pop() || 'diagnostics.html');
const app = new URL('app.html', location.href);
app.searchParams.set('page', file);
location.replace(app.toString());
```

**Sources:** [diagnostics.html:6-22]()

### Standalone Mode

Adding `?standalone=1` prevents the redirect and adds the `standaloneMode` class to hide certain UI elements like the hero section:

```css
html.standaloneMode .preHeroStatusWrap,
html.standaloneMode .heroRail {
  display: none !important;
}
```

**Sources:** [diagnostics.html:27-28]()

---

## Endpoint Testing System

### Endpoint Catalog Architecture

The diagnostics interface maintains a catalog of available endpoints that can be tested. The catalog is loaded dynamically from the backend and merged with a fallback list to ensure new endpoints appear even if the running API server has an older catalog.

```mermaid
graph TB
    subgraph "Endpoint Catalog Loading"
        Init["diagnostics.js init"]
        ServerFetch["GET /config/diagnostics/endpoints"]
        ServerList["Server endpoint list"]
        Fallback["ENDPOINTS_FALLBACK<br/>(96 endpoints)"]
        Merge["Merge by key:<br/>METHOD + PATH"]
        EndpointList["endpointList array"]
    end
    
    subgraph "Catalog Features"
        Filter["endpointFilter input"]
        Favorites["localStorage favorites"]
        Groups["Group by category"]
        Dropdown["endpoint select"]
    end
    
    Init --> ServerFetch
    ServerFetch -->|success| ServerList
    ServerFetch -->|failure| Fallback
    ServerList --> Merge
    Fallback --> Merge
    Merge --> EndpointList
    
    EndpointList --> Filter
    EndpointList --> Favorites
    EndpointList --> Groups
    Filter --> Dropdown
    Favorites --> Dropdown
    Groups --> Dropdown
```

**Endpoint Structure:**

| Field | Type | Purpose |
|-------|------|---------|
| `name` | string | Display name (defaults to `path`) |
| `method` | string | HTTP method (GET, POST) |
| `path` | string | URL path |
| `body` | object | Default JSON body for POST requests |
| `group` | string | Category label (e.g., "Queue Wizard", "Library Health") |

**Sources:** [scripts/diagnostics.js:8-96](), [scripts/diagnostics.js:156-185]()

### Request Configuration UI

The request configuration card uses a responsive grid layout that adapts to viewport width:

```css
#requestCard .row:first-of-type {
  display: grid !important;
  grid-template-columns: minmax(0,1.15fr) minmax(0,1fr) 120px minmax(0,1.15fr);
  align-items: end;
  gap: 10px;
}
```

**Sources:** [diagnostics.html:84-89]()

**UI Controls:**

| Control | Element ID | Function |
|---------|-----------|----------|
| Filter | `#endpointFilter` | Search by path/group/method |
| Endpoint | `#endpoint` | Dropdown with favorites + grouped options |
| Method | `#method` | GET or POST selector |
| Path | `#path` | Editable URL path |
| Body | `#body` | JSON editor (shown for POST only) |
| Run | `#runBtn` | Execute request |
| Favorite | `#favBtn` | Toggle favorite status |
| Copy curl | `#copyCurlBtn` | Generate curl command |
| trackKey | `#useTrackKey` | Include x-track-key header |

**Sources:** [diagnostics.html:136-174]()

### Favorites System

Favorites are persisted to `localStorage` under the key `diagnostics:favorites:v1` as an array of endpoint keys. The endpoint key format is `"METHOD PATH"` (e.g., `"GET /now-playing"`).

```javascript
function endpointKey(e) {
  return `${String(e?.method || 'GET').toUpperCase()} ${String(e?.path || '')}`;
}
```

Favorites appear in a separate `<optgroup label="⭐ Favorites">` at the top of the dropdown, sorted alphabetically.

**Sources:** [scripts/diagnostics.js:100-102](), [scripts/diagnostics.js:122-124](), [scripts/diagnostics.js:505-512]()

### Endpoint Filtering

The filter input provides real-time search across endpoint names, paths, methods, and groups:

```javascript
const filterTxt = filterTxtRaw.trim().toLowerCase();
const list = source.filter((e) => {
  if (!filterTxt) return true;
  const blob = `${String(e.group || '')} ${String(e.method || '')} ${String(e.name || '')} ${String(e.path || '')}`.toLowerCase();
  return blob.includes(filterTxt);
});
```

The filter state is persisted to `localStorage` under `diagnostics:endpointFilter:v1`.

**Sources:** [scripts/diagnostics.js:481-490](), [scripts/diagnostics.js:134-140]()

### Response Display

Responses are rendered in the `#outputCard` which appears after the request card when a request is run. The card handles both JSON and image responses:

```mermaid
graph LR
    Request["fetch(url, { method, headers, body })"]
    ContentType["Check Content-Type header"]
    ImagePath["content-type: image/*"]
    JsonPath["other content-types"]
    BlobUrl["Create blob URL"]
    ImageOut["Display in img#imageOut"]
    TextParse["Parse JSON or text"]
    PreOut["Display in pre#out"]
    
    Request --> ContentType
    ContentType --> ImagePath
    ContentType --> JsonPath
    ImagePath --> BlobUrl
    BlobUrl --> ImageOut
    JsonPath --> TextParse
    TextParse --> PreOut
```

**Response Elements:**

| Element | Purpose |
|---------|---------|
| `#meta` | Shows `METHOD url • HTTP status • latency` |
| `#out` | JSON or text response (monospace) |
| `#imageOut` | Image preview for art endpoints |
| `#status` | Request status ("Running…", "Done.", "Request failed.") |

**Sources:** [scripts/diagnostics.js:549-609](), [diagnostics.html:289-298]()

### Copy as curl

The "Copy as curl" button generates a shell command that replicates the current request:

```javascript
const parts = [`curl -s -X ${method}`];
if (useKey && key) parts.push(`-H 'x-track-key: ${key.replace(/'/g, "'\\''")}'`);
if (method === 'POST') {
  const bodyObj = JSON.parse($('body').value || '{}');
  const bodyTxt = JSON.stringify(bodyObj);
  parts.push(`-H 'Content-Type: application/json'`);
  parts.push(`-d '${bodyTxt.replace(/'/g, "'\\''")}'`);
}
parts.push(`'${url.replace(/'/g, "'\\''")}'`);
```

**Sources:** [scripts/diagnostics.js:775-796]()

### State Persistence

The interface persists multiple aspects of state to `localStorage`:

| Key | Content | Purpose |
|-----|---------|---------|
| `diagnostics:favorites:v1` | Array of endpoint keys | Favorite endpoints |
| `diagnostics:endpointFilter:v1` | String | Filter text |
| `diagnostics:lastEndpoint:v1` | Endpoint key | Last selected endpoint |
| `diagnostics:requestState:v1` | Object | `useTrackKey` flag + endpoint overrides |

The `requestState` object stores per-endpoint overrides for method, path, and body, allowing customization to persist across page reloads:

```javascript
const state = loadRequestState();
const overrides = { ...(state.overrides || {}) };
overrides[key] = {
  method: String($('method')?.value || 'GET').toUpperCase(),
  path: String($('path')?.value || '').trim(),
  body: bodyObj,
};
saveRequestState({ overrides });
```

**Sources:** [scripts/diagnostics.js:100-154](), [scripts/diagnostics.js:820-834]()

---

## Live UI Previews

### Preview Card Architecture

The interface embeds five UI variants as iframes with individual zoom controls and collapse/expand functionality:

```mermaid
graph TB
    subgraph "Live Preview System"
        LiveCard["liveCard: index.html<br/>1920×1080"]
        PlayerCard["playerCard: player.html<br/>1280×400"]
        PeppyCard["peppyCard: peppy.html<br/>1280×400"]
        MobileCard["mobileCard: controller.html<br/>430×932"]
        KioskCard["kioskCard: kiosk.html<br/>1280×400"]
    end
    
    subgraph "Card Controls"
        ReloadBtn["Reload button"]
        ZoomSlider["Zoom slider (35-100%)"]
        ToggleBtn["Collapse/Expand button"]
        OpenLink["Open in new tab"]
    end
    
    subgraph "Rendering"
        IframeEl["iframe element (fixed dimensions)"]
        ScaleWrap["FrameScaleWrap (CSS transform)"]
        Viewport["FrameViewport (scrollable)"]
    end
    
    LiveCard --> ReloadBtn
    LiveCard --> ZoomSlider
    LiveCard --> ToggleBtn
    LiveCard --> OpenLink
    
    ReloadBtn --> IframeEl
    ZoomSlider --> ScaleWrap
    ScaleWrap --> IframeEl
    IframeEl --> Viewport
```

**Preview Cards:**

| Card ID | Page | Default Zoom | Viewport Size | Collapse Key |
|---------|------|--------------|---------------|--------------|
| `liveCard` | `index.html` | 55% | 1920×1080 | `diagnostics:liveCardCollapsed:v1` |
| `playerCard` | `player.html` | 45% | 1280×400 | `diagnostics:playerCardCollapsed:v1` |
| `peppyCard` | `peppy.html?kiosk=1` | 60% | 1280×400 | `diagnostics:peppyCardCollapsed:v1` |
| `mobileCard` | `controller.html` | 65% | 430×932 | `diagnostics:mobileCardCollapsed:v1` |
| `kioskCard` | `kiosk.html` | 55% | 1280×400 | `diagnostics:kioskCardCollapsed:v1` |

**Sources:** [diagnostics.html:179-287](), [scripts/diagnostics.js:104-108](), [scripts/diagnostics.js:214-223]()

### Zoom Implementation

Zoom is implemented using CSS `transform: scale()` applied to a wrapper div that contains the iframe. The iframe itself maintains fixed dimensions matching the target viewport:

```javascript
function applyZoom(prefix, baseW, baseH, fallback = 55) {
  const z = Number($(prefix + 'Zoom')?.value || fallback);
  const scale = Math.max(0.35, Math.min(1, z / 100));
  const wrap = $(prefix + 'FrameScaleWrap');
  const label = $(prefix + 'ZoomLabel');
  const viewport = $(prefix + 'FrameViewport');
  
  if (wrap) {
    wrap.style.transform = `scale(${scale})`;
    wrap.style.width = `${Math.round(baseW * scale)}px`;
    wrap.style.height = `${Math.round(baseH * scale)}px`;
  }
  if (viewport) viewport.style.minHeight = `${Math.round(baseH * scale) + 16}px`;
  if (label) label.textContent = `${Math.round(scale * 100)}%`;
}
```

**Sources:** [scripts/diagnostics.js:225-238]()

### Frame Refresh Logic

The `refreshPreviewFrame()` function handles iframe URL construction with cross-origin considerations:

```javascript
function refreshPreviewFrame({ name, frameId, linkId, page, uiPort = 8101, applyZoom }) {
  const host = location.hostname || '10.0.0.233';
  const proto = location.protocol || 'http:';
  const sameOriginUrl = new URL(page, location.href).toString();
  const fallbackUrl = `${proto}//${host}:${uiPort}/${String(page || '').replace(/^\/+/, '')}`;
  
  // Prefer same-origin when embedded in app.html or when port matches
  const preferSameOrigin = (window.top !== window.self) || (Number(location.port || 0) === Number(uiPort));
  const url = preferSameOrigin ? sameOriginUrl : fallbackUrl;
  const target = `${url}${url.includes('?') ? '&' : '?'}t=${Date.now()}`;
  
  if (fr) fr.src = target;
  if (a) a.href = url;
  if (typeof applyZoom === 'function') applyZoom();
}
```

The `t=${Date.now()}` cache buster ensures the iframe reloads even if the URL is unchanged.

**Sources:** [scripts/diagnostics.js:246-279]()

### Runtime Initialization

During startup, `loadRuntime()` fetches configuration and initializes all preview frames with the correct UI port:

```javascript
async function loadRuntime() {
  const r = await fetch(`${apiBaseDefault()}/config/runtime`, { cache: 'no-store' });
  const j = await r.json().catch(() => ({}));
  const cfg = j.config || {};
  const uiPort = Number(cfg?.ports?.ui || 8101);
  
  refreshLiveFrame(uiPort);
  refreshPlayerFrame(uiPort);
  refreshPeppyFrame(uiPort);
  refreshMobileFrame(uiPort);
  refreshKioskFrame(uiPort);
}
```

**Sources:** [scripts/diagnostics.js:301-344]()

---

## Queue Inspector

### Queue Display

The queue inspector fetches queue data from `/config/diagnostics/queue` and renders an interactive list with thumbnails, metadata, and controls. The rendering logic handles multiple track types (local files, radio streams, YouTube streams, podcasts):

```mermaid
graph TB
    subgraph "Queue Data Flow"
        Fetch["GET /config/diagnostics/queue"]
        Response["{ ok, items[], randomOn, ratingsEnabled }"]
        Enrich["Stream head enrichment<br/>(iTunes art fallback)"]
        Render["Render queue items 0-80"]
    end
    
    subgraph "Track Type Detection"
        IsHead["isHead flag"]
        IsStream["file contains ://"]
        IsYoutube["googlevideo.com|youtube.com"]
        IsPodcast["/podcast/ path or metadata"]
        IsFavorite["isFavoriteStation flag"]
    end
    
    subgraph "UI Elements per Track"
        Thumb["36×36 thumbnail"]
        Position["Position number + play arrow"]
        Metadata["Artist / Title / Album"]
        Stars["5-star rating (if enabled)"]
        FavoriteBtn["Heart button (radio only)"]
        MoveBtns["Up / Down / Remove"]
    end
    
    Fetch --> Response
    Response --> Enrich
    Enrich --> Render
    
    Render --> IsHead
    Render --> IsStream
    Render --> IsYoutube
    Render --> IsPodcast
    Render --> IsFavorite
    
    IsHead --> Position
    IsStream --> Thumb
    IsYoutube --> Metadata
    IsPodcast --> Stars
    IsFavorite --> FavoriteBtn
    Render --> MoveBtns
```

**Sources:** [scripts/diagnostics.js:411-477]()

### Track Rendering Logic

The track rendering function adapts its display based on track type:

**Radio Streams:**
- Artist → Station name
- Title → Current metadata (if head) or empty
- Album → Station genre
- Favorite button (heart) → Toggle favorite status

**YouTube Streams:**
- Artist → Video title (or "YouTube Audio Stream")
- Title → Channel name or "YouTube"
- No favorite button
- No rating stars

**Podcasts:**
- Detected by `/podcast/` path or "podcast" in metadata
- No rating stars (podcasts use different metadata)

**Local Files:**
- Standard artist/title/album display
- 5-star rating interface (if ratings enabled)

**Sources:** [scripts/diagnostics.js:376-383](), [scripts/diagnostics.js:442-471]()

### Stream Art Enrichment

For the currently-playing radio stream (head item), the queue inspector attempts to fetch enriched album art from `/now-playing` to replace moOde's default question-mark placeholder:

```javascript
const head = items.find((x) => !!x?.isHead);
const isHeadStream = !!head && (head.isStream || String(head.file || '').includes('://'));
if (isHeadStream) {
  const nr = await fetch(`${base}/now-playing`, { headers: { 'x-track-key': key } });
  const nj = await nr.json().catch(() => ({}));
  const npArt = String(nj?.albumArtUrl || '').trim();
  if (npArt && /^https?:\/\//i.test(npArt)) {
    head.thumbUrl = npArt; // Override with iTunes/external art
  }
}
```

**Sources:** [scripts/diagnostics.js:428-439]()

### Rating Interface

Rating stars are rendered as clickable buttons when ratings are enabled and the track is not a stream or podcast:

```javascript
function starsHtml(file, rating) {
  if (!ratingsEnabled) return '';
  const raw = String(file || '');
  if (raw.includes('://')) return ''; // No ratings for streams
  const r = Math.max(0, Math.min(5, Number(rating) || 0));
  
  let out = '<div style="display:flex;gap:2px;align-items:center;">';
  for (let i = 1; i <= 5; i += 1) {
    const on = i <= r;
    out += `<button type="button" data-rate-file="${f}" data-rate-val="${i}" class="rateStar ${on?'on':'off'}" ...>★</button>`;
  }
  out += '</div>';
  return out;
}
```

Clicking a star triggers an optimistic UI update followed by a POST to `/config/diagnostics/playback` with `action: "rate"`:

```javascript
// Optimistic update
const stars = row.querySelectorAll('button[data-rate-file][data-rate-val]');
stars.forEach((s) => {
  const v = Number(s.getAttribute('data-rate-val') || 0);
  s.classList.toggle('on', v <= rating);
  s.classList.toggle('off', v > rating);
});

// Server update (no queue refresh)
sendPlayback('rate', { file, rating }, { refreshQueue: false })
```

**Sources:** [scripts/diagnostics.js:385-398](), [scripts/diagnostics.js:686-712]()

### Favorite Station Toggle

Radio streams display a heart button that toggles favorite status via `/config/queue-wizard/radio-favorite`:

```javascript
const favBtn = (isStream && !isYoutube)
  ? `<button type="button" data-queue-fav-file="${encodeURIComponent(String(x.file || ''))}" data-queue-fav-state="${x.isFavoriteStation ? '1' : '0'}" title="${x.isFavoriteStation ? 'Unfavorite station' : 'Favorite station'}" style="...;color:${x.isFavoriteStation ? '#ef4444' : '#7f8fae'}">♥</button>`
  : '';
```

Clicking the heart triggers a POST with the station file path and desired favorite state, then reloads the queue to reflect the change.

**Sources:** [scripts/diagnostics.js:454-456](), [scripts/diagnostics.js:647-671]()

---

## Playback Control Integration

### Playback Actions

The diagnostics interface integrates playback controls by sending POST requests to `/config/diagnostics/playback`:

```mermaid
graph LR
    subgraph "Playback Actions"
        Play["action: play"]
        Pause["action: pause"]
        Prev["action: prev"]
        Next["action: next"]
        Shuffle["action: shuffle"]
        Repeat["action: repeat"]
        PlayPos["action: playpos + position"]
        Move["action: move + fromPosition + toPosition"]
        Remove["action: remove + position"]
        Rate["action: rate + file + rating"]
    end
    
    subgraph "Backend Route"
        Endpoint["/config/diagnostics/playback"]
        MPDCommands["mpc commands:<br/>play, pause, prev, next, etc."]
        Response["{ ok, randomOn?, state? }"]
    end
    
    Play --> Endpoint
    Pause --> Endpoint
    Prev --> Endpoint
    Next --> Endpoint
    Shuffle --> Endpoint
    Repeat --> Endpoint
    PlayPos --> Endpoint
    Move --> Endpoint
    Remove --> Endpoint
    Rate --> Endpoint
    
    Endpoint --> MPDCommands
    MPDCommands --> Response
    Response -->|auto-refresh| QueueReload["loadQueue()"]
```

**Sources:** [scripts/diagnostics.js:358-374]()

### Event Delegation

All queue interactions use event delegation on `#queueWrap` to handle clicks efficiently:

**Click Targets:**

| Selector | Action |
|----------|--------|
| `[data-queue-playback]` | Transport control (play/pause/prev/next/shuffle/repeat) |
| `[data-queue-fav-file]` | Toggle station favorite |
| `[data-queue-play-pos]` | Play track at position |
| `[data-rate-file][data-rate-val]` | Set track rating |
| `[data-move-pos][data-move-dir]` | Move track up/down |
| `[data-remove-pos]` | Remove track from queue |

**Sources:** [scripts/diagnostics.js:627-738]()

### Shuffle State Tracking

The interface tracks shuffle (random) state to display it correctly in the UI:

```javascript
function updateShuffleBtn(randomOn) {
  const btn = $('shuffleBtn');
  if (!btn) return;
  if (typeof randomOn === 'boolean') {
    btn.textContent = `Shuffle: ${randomOn ? 'On' : 'Off'}`;
    btn.style.borderColor = randomOn ? '#22c55e' : '';
  } else {
    btn.textContent = 'Shuffle: ?';
    btn.style.borderColor = '';
  }
}
```

The `/config/diagnostics/playback` and `/config/diagnostics/queue` endpoints both return the current `randomOn` state.

**Sources:** [scripts/diagnostics.js:346-356](), [scripts/diagnostics.js:370](), [scripts/diagnostics.js:423]()

### Auto-refresh on Transport Events

The interface listens for `heroTransport:update` events (dispatched by the hero transport section) and automatically refreshes the queue when playback state changes:

```javascript
window.addEventListener('heroTransport:update', () => {
  if (document.hidden) return; // Skip if tab is not visible
  loadQueue().catch(() => {});
});
```

**Sources:** [scripts/diagnostics.js:863-867]()

---

## Backend Integration

### Diagnostics Endpoints

The backend provides dedicated diagnostics endpoints that are not part of the main API surface:

**Primary Endpoints:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/config/diagnostics/endpoints` | GET | Return endpoint catalog with groups |
| `/config/diagnostics/queue` | GET | Return formatted queue with thumbnails |
| `/config/diagnostics/playback` | POST | Execute playback action (play/pause/move/rate/etc.) |

**Sources:** Backend endpoints are defined in `diagnostics.routes.mjs` (not shown in provided files but referenced throughout the UI code)

### Runtime Configuration

The interface loads runtime configuration to determine API/UI ports and feature flags:

```javascript
const r = await fetch(`${apiBaseDefault()}/config/runtime`, { cache: 'no-store' });
const j = await r.json().catch(() => ({}));
const cfg = j.config || {};
const apiPort = Number(cfg?.ports?.api || 3101);
const uiPort = Number(cfg?.ports?.ui || 8101);
const base = `${location.protocol}//${host}:${apiPort}`;
```

The `ratingsEnabled` flag controls whether rating stars appear in the queue:

```javascript
ratingsEnabled = Boolean(cfg?.features?.ratings ?? true);
```

**Sources:** [scripts/diagnostics.js:301-344]()

### Authentication

The interface respects the `x-track-key` header requirement controlled by the `#useTrackKey` checkbox:

```javascript
const useKey = !!$('useTrackKey').checked;
const key = String($('key').value || '').trim();
const headers = {};
if (useKey && key) headers['x-track-key'] = key;
```

The checkbox state is persisted to `localStorage` so it survives page reloads:

```javascript
$('useTrackKey')?.addEventListener('change', () => {
  saveRequestState({ useTrackKey: !!$('useTrackKey')?.checked });
});
```

**Sources:** [scripts/diagnostics.js:553-566](), [scripts/diagnostics.js:817-819]()

---

## Theme Integration

The diagnostics interface uses the unified token mapping system introduced in phase 1 to ensure consistent theming:

```css
:root {
  --np-bg: var(--npb-bg, #0c1526);
  --np-rail-bg: var(--npb-rail-bg, #0b1426);
  --np-text: var(--npb-text, #e7eefc);
  --np-card-bg: var(--npb-card-bg, rgba(10,18,34,.45));
  --np-card-border: var(--npb-card-border, #2a3a58);
  --np-tab-bg: var(--npb-tab-bg, #0f1a31);
  --np-tab-text: var(--npb-tab-text, #e7eefc);
  --np-tab-border: var(--npb-tab-border, #2a3a58);
  --np-tab-hover: var(--npb-tab-hover-bg, #2f4f93);
  --np-tab-active-bg: var(--npb-tab-active-bg, #3357d6);
  --np-tab-active-text: var(--npb-tab-active-text, #ffffff);
}
```

The theme toggle button (provided by `scripts/theme-toggle.js`) switches between dark and light modes by adding/removing the `theme-light` class to `<body>`.

**Sources:** [diagnostics.html:109-132](), [diagnostics.html:306]()

---

## Development Workflow

### Using the Diagnostics Interface

**Common Workflows:**

1. **Testing a new endpoint:**
   - Use filter to find endpoint
   - Click "⭐ Favorite" to pin it
   - Customize path/body if needed
   - Click "Run request"
   - Review JSON output in `#out`

2. **Debugging UI rendering:**
   - Open appropriate preview card (live/player/peppy/controller/kiosk)
   - Adjust zoom to comfortable level
   - Use "Reload" button to refresh after code changes
   - "Open in new tab" for devtools inspection

3. **Testing queue operations:**
   - Load queue inspector
   - Click queue items to jump playback
   - Use move/remove buttons to test queue manipulation
   - Test rating stars for metadata updates

4. **Generating curl commands:**
   - Configure request as desired
   - Click "🧪 Copy as curl"
   - Paste in terminal for scripting/automation

**Sources:** All diagnostics interaction patterns described in [scripts/diagnostics.js:1-868]()

---

## Performance Considerations

### Queue Loading Debouncing

The `loadQueue()` function uses an in-flight flag to prevent concurrent requests:

```javascript
let queueLoadInFlight = false;

async function loadQueue() {
  if (queueLoadInFlight) return;
  queueLoadInFlight = true;
  try {
    // ... fetch and render queue
  } finally {
    queueLoadInFlight = false;
  }
}
```

**Sources:** [scripts/diagnostics.js:6](), [scripts/diagnostics.js:411-477]()

### Viewport Rendering Optimization

Preview iframes maintain fixed dimensions regardless of zoom level, avoiding expensive layout recalculations. Only the CSS `transform: scale()` changes, which is hardware-accelerated:

```javascript
wrap.style.transform = `scale(${scale})`;
wrap.style.width = `${Math.round(baseW * scale)}px`;
wrap.style.height = `${Math.round(baseH * scale)}px`;
```

**Sources:** [scripts/diagnostics.js:232-234]()

### Cache Busting

Frame refreshes append `t=${Date.now()}` to ensure the browser doesn't serve stale content:

```javascript
const target = `${url}${url.includes('?') ? '&' : '?'}t=${Date.now()}`;
```

**Sources:** [scripts/diagnostics.js:257]()