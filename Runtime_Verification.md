## Purpose and Scope

Runtime verification is the automated system that validates the now-playing server's connectivity to the moOde audio player and verifies critical filesystem paths before enabling advanced administrative features. This verification acts as a prerequisite gate—users must successfully verify SSH connectivity, path accessibility, and network endpoints before feature-specific cards (Podcasts, Ratings, Alexa, etc.) become operational.

This page documents the verification workflow, status pill indicators, feature gate mechanism, and the underlying checks performed against the moOde host. For information about the configuration values being verified, see [Configuration Management](#9.1). For SSH-based operations that depend on successful verification, see [Service Control](#9.2).

---

## Verification Workflow

The runtime verification process follows a two-phase pattern: initial configuration and on-demand verification.

### Verification Flow

```mermaid
sequenceDiagram
    participant User
    participant ConfigUI as "config.html<br/>Network Card"
    participant API as "/config/runtime/check<br/>Endpoint"
    participant SSH as "SSH Client<br/>(to moOde)"
    participant FS as "Filesystem<br/>(moOde host)"
    
    User->>ConfigUI: "Fill network settings<br/>(MPD host, SSH user, paths)"
    User->>ConfigUI: "Click 'Check SSH + Paths'"
    ConfigUI->>API: "POST /config/runtime/check<br/>{mpdHost, sshHost, paths...}"
    
    API->>SSH: "Test SSH connection<br/>(ssh moode@<host> 'echo ok')"
    alt SSH Success
        SSH-->>API: "Connection established"
        API->>SSH: "Test sudo access<br/>(sudo -n true)"
        alt Sudo Success
            SSH-->>API: "Sudo verified"
        else Sudo Fail
            SSH-->>API: "Sudo failed"
        end
        
        API->>FS: "Check path existence<br/>(test -d /path)"
        FS-->>API: "Path status for each"
        
        API->>API: "Verify MPD connectivity<br/>(tcp:<mpdHost>:6600)"
    else SSH Fail
        SSH-->>API: "Connection refused/timeout"
    end
    
    API-->>ConfigUI: "Verification results<br/>{ssh, sudo, paths, mpd}"
    ConfigUI->>ConfigUI: "Update pill states<br/>setPillState()"
    ConfigUI->>ConfigUI: "Update lights<br/>setLight()"
    ConfigUI->>ConfigUI: "Apply runtime gate<br/>applyRuntimeGate()"
    
    alt All Checks Pass
        ConfigUI->>User: "Green pills, unlocked cards"
    else Any Check Fails
        ConfigUI->>User: "Red/yellow pills, blocked cards"
    end
```

**Sources:** [config.html:1426-1522](), [config.html:885-890](), [config.html:769-782]()

---

## Status Pill System

The status pill bar displays four real-time indicators at the top of configuration pages, providing immediate visual feedback about system health.

### Pill Indicator Architecture

```mermaid
graph LR
    subgraph "Pill Indicators (config.html:132-139)"
        API["apiPill<br/>#apiPill<br/>API endpoint"]
        Web["webPill<br/>#webPill<br/>UI endpoint"]
        Alexa["alexaPill<br/>#alexaPill<br/>Public domain"]
        Moode["moodePill<br/>#moodePill<br/>moOde host"]
    end
    
    subgraph "State Values"
        Good["good<br/>green #22c55e"]
        Warn["warn<br/>amber #f59e0b"]
        Bad["bad<br/>red #ef4444"]
        Neutral["neutral<br/>cyan #7dd3fc"]
        Off["off<br/>red #ef4444"]
    end
    
    subgraph "State Function"
        SetPill["setPillState(pillId, state)<br/>config.html:765-782"]
    end
    
    API --> SetPill
    Web --> SetPill
    Alexa --> SetPill
    Moode --> SetPill
    
    SetPill --> Good
    SetPill --> Warn
    SetPill --> Bad
    SetPill --> Neutral
    SetPill --> Off
```

### Pill State Definitions

| Pill ID | Purpose | States |
|---------|---------|--------|
| `apiPill` | Shows API server reachability | `neutral` (loading), `good` (reachable) |
| `webPill` | Shows UI server reachability | `neutral` (loading), `good` (reachable) |
| `alexaPill` | Shows Alexa public domain health | `off` (disabled), `warn` (missing domain), `good` (verified), `neutral` (unknown) |
| `moodePill` | Shows moOde host verification | `neutral` (not verified), `good` (verified), `bad` (failed) |

The `setPillState()` function updates both the dot color and border color of each pill element, using CSS box-shadow for the glow effect.

**Sources:** [config.html:765-782](), [config.html:132-139](), [config.html:452-464]()

---

## Feature Gate Mechanism

The feature gate system prevents user interaction with advanced features until runtime verification succeeds. Cards marked with the `gateCard` class are visually blocked and functionally disabled when `runtimeReady` is false.

### Gate Control Flow

```mermaid
graph TB
    subgraph "Verification Trigger"
        CheckBtn["checkRuntimeBtn<br/>Click event<br/>(config.html:246)"]
        CheckFn["checkRuntimeEnv(silent)<br/>(config.html:1426-1522)"]
    end
    
    subgraph "Verification Execution"
        APICall["POST /config/runtime/check<br/>Payload: {mpdHost, sshHost, paths}"]
        Response["Response: {ssh, sudo, paths, mpd, ok}"]
    end
    
    subgraph "State Management"
        RuntimeReady["runtimeReady<br/>boolean flag<br/>(config.html:885)"]
        ApplyGate["applyRuntimeGate()<br/>(config.html:886-890)"]
    end
    
    subgraph "UI Cards (.gateCard)"
        Podcasts["podcastsCard<br/>(config.html:255-264)"]
        Radio["Radio card<br/>(config.html:266-270)"]
        Display["displayTakeoverCard<br/>(config.html:272-277)"]
        Mpdscribble["mpdscribbleCard<br/>(config.html:279-289)"]
        Lastfm["lastfmCard<br/>(config.html:291-300)"]
        Alexa["alexaCard<br/>(config.html:304-336)"]
        Ratings["ratingsCard<br/>(config.html:339-354)"]
        Pushover["pushoverCard<br/>(config.html:356-386)"]
        AnimArt["animatedArtCard<br/>(config.html:388-394)"]
        Personnel["albumPersonnelCard<br/>(config.html:396-400)"]
    end
    
    CheckBtn --> CheckFn
    CheckFn --> APICall
    APICall --> Response
    Response --> RuntimeReady
    RuntimeReady --> ApplyGate
    
    ApplyGate -.blocks.-> Podcasts
    ApplyGate -.blocks.-> Radio
    ApplyGate -.blocks.-> Display
    ApplyGate -.blocks.-> Mpdscribble
    ApplyGate -.blocks.-> Lastfm
    ApplyGate -.blocks.-> Alexa
    ApplyGate -.blocks.-> Ratings
    ApplyGate -.blocks.-> Pushover
    ApplyGate -.blocks.-> AnimArt
    ApplyGate -.blocks.-> Personnel
```

### Blocked Card Styling

When `runtimeReady` is `false`, `applyRuntimeGate()` applies the `blocked` class to all elements with class `gateCard`:

```
.cfgCard.blocked {
  opacity: .45;
  filter: grayscale(.35);
}

.cfgCard.blocked * {
  pointer-events: none !important;
}
```

This creates a visually dimmed, non-interactive state. Once verification succeeds, the class is removed and cards become fully functional.

**Sources:** [config.html:885-890](), [config.html:36-37](), [config.html:254-402]()

---

## SSH Connectivity Verification

SSH connectivity is the most critical verification check, as most administrative operations require SSH access to the moOde host.

### SSH Verification Components

```mermaid
graph TB
    subgraph "Input Fields"
        MpdHost["mpdHost<br/>#mpdHost input<br/>(config.html:191)"]
        SshHost["moodeSshHost<br/>#moodeSshHost input<br/>(config.html:201)"]
        SshUser["moodeSshUser<br/>#moodeSshUser input<br/>(config.html:205)"]
    end
    
    subgraph "Backend Check (runtime-admin.routes.mjs)"
        SSHTest["Test: ssh user@host 'echo ok'"]
        SudoTest["Test: sudo -n true"]
    end
    
    subgraph "Visual Indicators"
        SshLight["sshHostLight<br/>(config.html:200)"]
        SshUserLight["sshUserLight<br/>(config.html:204)"]
        MpdLight["mpdHostLight<br/>(config.html:190)"]
        MpdVerifyText["mpdHostVerifyText<br/>(config.html:190)"]
    end
    
    subgraph "Status Display"
        CheckStatus["runtimeCheckStatus<br/>(config.html:250)"]
        CheckDetails["runtimeCheckDetails<br/>(config.html:251)"]
    end
    
    MpdHost --> SSHTest
    SshHost --> SSHTest
    SshUser --> SSHTest
    
    SSHTest --> SudoTest
    
    SudoTest --> SshLight
    SudoTest --> SshUserLight
    SudoTest --> MpdLight
    SudoTest --> MpdVerifyText
    SudoTest --> CheckStatus
    SudoTest --> CheckDetails
```

### SSH Host Resolution

If `moodeSshHost` is left blank, the system defaults to using `mpdHost` as the SSH target. This simplifies configuration when the MPD server and SSH server are the same machine (typical moOde setup).

### Sudo Access Requirement

The verification checks not only SSH connectivity but also **passwordless sudo access**. The backend runs `sudo -n true` (non-interactive mode) to verify the SSH user can execute privileged commands without password prompts. This is required for operations like:

- Starting/stopping services (`systemctl`)
- Modifying moOde configuration (`moodeutl`)
- Writing to system directories

### SSH Key Setup Help

The UI provides expandable SSH setup instructions at [config.html:208-214]():

1. Generate key: `ssh-keygen -t ed25519`
2. Copy to moOde: `ssh-copy-id moode@<mpdHost>`
3. Test connection: `ssh moode@<mpdHost> 'echo ok'`

The help text dynamically populates the commands with the current `mpdHost` value.

**Sources:** [config.html:188-214](), [config.html:1426-1522](), [config.html:1062-1069]()

---

## Path Validation

Path validation ensures that critical filesystem directories exist and are accessible from both the moOde host (via SSH) and the API host (via mounted filesystems).

### Path Verification Matrix

```mermaid
graph LR
    subgraph "Path Input Fields"
        MusicRoot["pathMusicLibraryRoot<br/>/var/lib/mpd/music<br/>(config.html:232)"]
        MoodeMount["pathMoodeUsbMount<br/>/media/DRIVE<br/>(config.html:236)"]
        PiMount["pathPiMountBase<br/>/mnt/DRIVE<br/>(config.html:240)"]
        PodcastRoot["pathPodcastRoot<br/>/var/lib/mpd/music/Podcasts<br/>(config.html:260)"]
    end
    
    subgraph "Verification Lights"
        MusicLight["pathMusicLibraryRootLight<br/>(config.html:231)"]
        MoodeLight["pathMoodeUsbMountLight<br/>(config.html:235)"]
        PiLight["pathPiMountBaseLight<br/>(config.html:239)"]
        PodcastLight["pathPodcastRootLight<br/>(config.html:259)"]
    end
    
    subgraph "Backend Checks"
        SSHCheck["SSH test -d /path<br/>(on moOde host)"]
        LocalCheck["fs.access() check<br/>(on API host)"]
    end
    
    MusicRoot --> SSHCheck
    MoodeMount --> SSHCheck
    PodcastRoot --> SSHCheck
    
    PiMount --> LocalCheck
    
    SSHCheck --> MusicLight
    SSHCheck --> MoodeLight
    SSHCheck --> PodcastLight
    LocalCheck --> PiLight
```

### Auto-Fill Behavior

When the user types into `pathMoodeUsbMount` (moOde USB mount path), the system auto-fills `pathPiMountBase` with a corresponding path for the API host. This assumes a naming convention where the mount base uses the same drive name:

- User types: `/media/SamsungMoode`
- System fills: `/mnt/SamsungMoode`

This is a convenience feature documented at [config.html:243](): "Typing in (1) auto-fills path (2)."

### Path Verification Results

Each path gets a status light that displays:

- **Green** (`good`): Path exists and is accessible
- **Red** (`bad`): Path does not exist or is not accessible
- **Cyan** (`neutral`): Not yet verified

The detailed results appear in `runtimeCheckDetails`, listing each path with a ✓ or ✗ indicator.

**Sources:** [config.html:229-243](), [config.html:1426-1522]()

---

## Network Endpoint Checks

Beyond SSH and paths, runtime verification tests network connectivity to key endpoints.

### Endpoint Verification Table

| Endpoint | Input Field | Verification Method | Pill Updated |
|----------|-------------|---------------------|--------------|
| API Server | `apiNodeIp:apiPort` | Config load success | `apiPill` |
| Web UI | `(current host):uiPort` | Page load success | `webPill` |
| Alexa Domain | `alexaDomain` | HTTPS GET `/alexa/health` | `alexaPill` |
| MPD Server | `mpdHost:mpdPort` | TCP socket connect | `moodePill` (partial) |
| moOde Base URL | `moodeBaseUrl` or derived | HTTP GET `/command/?cmd=status` | `moodePill` (partial) |

### Alexa Domain Verification

The Alexa domain check is a separate operation triggered by the "Check domain" button at [config.html:313](). It performs an HTTPS request to `https://<alexaDomain>/alexa/health` with the track key header and expects a JSON response with `{ok: true}`.

The `checkAlexaDomain()` function at [config.html:1524-1567]() handles this check and updates:

- `alexaDomainLight` indicator
- `alexaDomainCheckStatus` text
- `alexaPill` state

### Auto-Verification Triggers

The system automatically triggers Alexa domain verification when:

1. Config loads with Alexa enabled
2. A non-empty `alexaDomain` value exists
3. A track key is available

This happens in the background at [config.html:1007-1009]() using `setTimeout()` to avoid blocking the UI.

**Sources:** [config.html:1524-1567](), [config.html:304-315](), [config.html:1007-1009]()

---

## Lights System

The "lights" system provides inline visual feedback next to input fields, using colored dots that match the pill color scheme.

### Light Implementation

```mermaid
graph TB
    subgraph "Light Elements (HTML)"
        ApiNodeLight["apiNodeIpLight<br/>(config.html:174)"]
        ApiPortLight["apiPortLight<br/>(config.html:179)"]
        UiPortLight["uiPortLight<br/>(config.html:183)"]
        MpdHostLight["mpdHostLight<br/>(config.html:190)"]
        MpdPortLight["mpdPortLight<br/>(config.html:195)"]
        SshHostLight["sshHostLight<br/>(config.html:200)"]
        SshUserLight["sshUserLight<br/>(config.html:204)"]
        PathLights["Various path lights<br/>(config.html:231-259)"]
        AlexaLight["alexaDomainLight<br/>(config.html:310)"]
    end
    
    subgraph "Light States"
        Good["good: #22c55e"]
        Bad["bad: #ef4444"]
        Neutral["neutral: #7dd3fc"]
    end
    
    subgraph "Control Function"
        SetLight["setLight(id, state)<br/>(config.html:1570-1581)"]
        SetMpdLight["setMpdHostLight(state, text)<br/>(config.html:1583-1595)"]
    end
    
    ApiNodeLight --> SetLight
    ApiPortLight --> SetLight
    MpdHostLight --> SetMpdLight
    AlexaLight --> SetLight
    
    SetLight --> Good
    SetLight --> Bad
    SetLight --> Neutral
    
    SetMpdLight --> Good
    SetMpdLight --> Bad
    SetMpdLight --> Neutral
```

### Light Styling

Each light is an inline `<span>` with dynamic styles:

```html
<span id="apiNodeIpLight" 
      style="display:inline-block;
             width:8px;
             height:8px;
             border-radius:50%;
             background:#7dd3fc;
             box-shadow:0 0 0 3px rgba(125,211,252,.2);
             margin-left:6px;
             vertical-align:middle;">
</span>
```

The `setLight()` function updates the background color and box-shadow based on state.

### MPD Host Special Case

The MPD host input has a composite indicator combining a light dot and verification text. The `setMpdHostLight()` function at [config.html:1583-1595]() updates both:

- Light color
- Text content in `mpdHostVerifyText` (e.g., "verified", "not verified", "failed")

**Sources:** [config.html:1570-1595](), [config.html:174-310]()

---

## Manual Verification Trigger

Users can manually trigger runtime verification at any time by clicking the "Check SSH + Paths" button.

### Verification Button Flow

```mermaid
sequenceDiagram
    participant User
    participant Btn as "checkRuntimeBtn"
    participant Fn as "checkRuntimeEnv()"
    participant Collect as "collectRuntimePayload()"
    participant API as "POST /config/runtime/check"
    participant Display as "UI Update Functions"
    
    User->>Btn: "Click"
    Btn->>Fn: "checkRuntimeEnv(false)"
    Fn->>Collect: "Build payload from form"
    
    Collect-->>Fn: "{mpdHost, sshHost, sshUser, paths...}"
    Fn->>API: "POST with trackKey header"
    
    API-->>Fn: "{ssh, sudo, paths, mpd, moode, ok}"
    
    Fn->>Display: "setMpdHostLight(state, text)"
    Fn->>Display: "setLight(id, state) for paths"
    Fn->>Display: "setPillState('moodePill', state)"
    Fn->>Display: "Update runtimeCheckStatus text"
    Fn->>Display: "Update runtimeCheckDetails HTML"
    
    alt All checks pass
        Fn->>Fn: "runtimeReady = true"
        Fn->>Fn: "applyRuntimeGate()"
        Display-->>User: "Green indicators, unlocked cards"
    else Any check fails
        Fn->>Fn: "runtimeReady = false"
        Fn->>Fn: "applyRuntimeGate()"
        Display-->>User: "Red/yellow indicators, blocked cards"
    end
```

### Silent Mode

The `checkRuntimeEnv()` function accepts a `silent` parameter. When `true`, verification runs without displaying error alerts to the user. This is used during:

1. Initial page load (auto-verification)
2. Config reload operations

When `false` (manual button click), errors display as browser alerts.

### Payload Collection

The `collectRuntimePayload()` function at [config.html:1358-1424]() gathers all form values into a structured payload:

```javascript
{
  mpdHost: string,
  mpdPort: number,
  moodeBaseUrl: string,
  moode: {
    sshHost: string,
    sshUser: string
  },
  paths: {
    musicLibraryRoot: string,
    moodeUsbMount: string,
    piMountBase: string,
    podcastRoot: string
  }
}
```

This payload is sent to the backend for verification.

**Sources:** [config.html:1426-1522](), [config.html:1358-1424](), [config.html:245-251]()

---

## Status Display Components

Verification results are communicated through multiple UI elements that provide both summary and detailed information.

### Status Element Architecture

| Element ID | Location | Purpose | Content Type |
|------------|----------|---------|--------------|
| `runtimeCheckStatus` | Below "Check" button | Summary status message | Text |
| `runtimeCheckDetails` | Below status | Detailed check results | HTML list |
| `mpdHostVerifyText` | MPD host label | MPD-specific status | Text |
| Pill indicators | Top bar | System-wide health | Visual dots |
| Light indicators | Field labels | Per-field validation | Colored dots |

### Status Message Examples

**Success (all checks pass):**
```
✓ Runtime environment verified
```

**Partial failure:**
```
⚠ Runtime checks completed with warnings (see details below)
```

**Complete failure:**
```
✗ Runtime verification failed
```

### Details Display Format

The `runtimeCheckDetails` element displays a bulleted list of check results:

```html
<div id="runtimeCheckDetails">
  <div>✓ SSH connectivity: ok</div>
  <div>✓ Sudo access: ok</div>
  <div>✓ MPD host: reachable</div>
  <div>✓ Path /var/lib/mpd/music: exists</div>
  <div>✗ Path /media/SamsungMoode: not found</div>
  <div>⚠ Path /var/lib/mpd/music/Podcasts: created (was missing)</div>
</div>
```

The backend may auto-create missing directories for certain paths (like podcast root) and report them as warnings rather than errors.

**Sources:** [config.html:250-251](), [config.html:1426-1522]()

---

## Integration with Configuration Workflow

Runtime verification is integrated into the broader configuration workflow as a mandatory prerequisite step.

### Configuration Sequence

```mermaid
graph TB
    Start["User opens config.html"]
    
    subgraph "Phase 1: Network Setup"
        FillNetwork["Fill Network & Runtime card<br/>(Step 1 in UI hint)"]
        CheckRuntime["Click 'Check SSH + Paths'"]
        Verify["Runtime verification executes"]
    end
    
    subgraph "Phase 2: Feature Configuration"
        UnlockCards["Feature cards unlock<br/>(if verification passes)"]
        ConfigFeatures["Configure Podcasts, Alexa,<br/>Ratings, etc."]
    end
    
    subgraph "Phase 3: Persistence"
        SaveConfig["Click 'Save Configuration'"]
        Restart["Optional: Restart services"]
    end
    
    Start --> FillNetwork
    FillNetwork --> CheckRuntime
    CheckRuntime --> Verify
    
    Verify -->|Success| UnlockCards
    Verify -->|Failure| FillNetwork
    
    UnlockCards --> ConfigFeatures
    ConfigFeatures --> SaveConfig
    SaveConfig --> Restart
```

### UI Hint Guidance

The Network & Runtime card displays a prominent hint at [config.html:171]():

> **Step 1:** Fill this card, then click **Check SSH + Paths** to unlock the other modules.

This guides users through the required sequence and makes it clear that feature configuration cannot proceed without successful verification.

### Auto-Verification on Load

When the page loads via `loadCfg()` at [config.html:958-1102](), the system automatically attempts verification:

```javascript
await checkRuntimeEnv(true).catch(() => {});
```

This silent verification (no error alerts) updates the pill states and feature gates based on the saved configuration values, providing immediate feedback about system health.

**Sources:** [config.html:958-1102](), [config.html:1097](), [config.html:169-252]()

---

## Error Handling and Recovery

The verification system implements multiple layers of error handling to guide users toward successful configuration.

### Error Scenarios and Recovery

| Error Type | Symptom | Recovery Action |
|------------|---------|-----------------|
| SSH connection refused | `moodePill` red, "SSH connection failed" | Verify moOde is reachable; check firewall; ensure SSH is enabled on moOde |
| SSH timeout | `moodePill` red, "SSH timeout" | Check network connectivity; verify IP address is correct |
| Sudo access denied | Warning in details, "Sudo check failed" | Configure passwordless sudo on moOde for the SSH user |
| Path not found | Red light, "path does not exist" | Create directory on moOde or correct path in config |
| MPD unreachable | `moodePill` yellow, "MPD not reachable" | Verify MPD port (default 6600); ensure MPD is running |
| Track key missing | Alert on verify attempt | Enter track key in config (required for verification) |

### Graceful Degradation

If verification partially succeeds (e.g., SSH works but some paths are missing), the system:

1. Sets `moodePill` to `warn` (yellow) instead of `bad` (red)
2. Shows warnings (⚠) in the details list
3. May still set `runtimeReady = true` if core requirements pass
4. Allows proceeding with caution

This prevents blocking users entirely when only non-critical paths are misconfigured.

### Re-Verification

Users can click "Check SSH + Paths" repeatedly to re-test after making configuration changes. Each click:

1. Clears previous status messages
2. Re-collects form values
3. Sends a fresh verification request
4. Updates all indicators with new results

There is no throttling or cooldown on verification attempts.

**Sources:** [config.html:1426-1522](), [config.html:1497-1520]()

---

## Backend Verification Endpoint

The verification logic executes in the backend via the `/config/runtime/check` endpoint (referenced but not shown in the provided files).

### Expected Request Format

```http
POST /config/runtime/check HTTP/1.1
Content-Type: application/json
x-track-key: <trackKey>

{
  "mpdHost": "10.0.0.254",
  "mpdPort": 6600,
  "moodeBaseUrl": "http://10.0.0.254",
  "moode": {
    "sshHost": "10.0.0.254",
    "sshUser": "moode"
  },
  "paths": {
    "musicLibraryRoot": "/var/lib/mpd/music",
    "moodeUsbMount": "/media/SamsungMoode",
    "piMountBase": "/mnt/SamsungMoode",
    "podcastRoot": "/var/lib/mpd/music/Podcasts"
  }
}
```

### Expected Response Format

```json
{
  "ok": true,
  "ssh": {
    "ok": true,
    "message": "SSH connection successful"
  },
  "sudo": {
    "ok": true,
    "message": "Sudo access verified"
  },
  "paths": {
    "musicLibraryRoot": {"ok": true, "path": "/var/lib/mpd/music"},
    "moodeUsbMount": {"ok": true, "path": "/media/SamsungMoode"},
    "piMountBase": {"ok": true, "path": "/mnt/SamsungMoode"},
    "podcastRoot": {"ok": false, "path": "/var/lib/mpd/music/Podcasts", "created": true}
  },
  "mpd": {
    "ok": true,
    "message": "MPD reachable at 10.0.0.254:6600"
  },
  "moode": {
    "ok": true,
    "message": "moOde HTTP API reachable"
  }
}
```

The frontend parses this response and updates UI elements accordingly. The `ok` field at the top level indicates overall success, while individual sections have their own `ok` fields for granular status reporting.

**Sources:** [config.html:1426-1522](), [config.html:1497-1520]()

---

## Related Pages

- **[Configuration Management](#9.1)**: Structure of `now-playing.config.json` and configuration values
- **[Service Control](#9.2)**: SSH-based operations that require verified connectivity (mpdscribble, peppymeter control)
- **[Diagnostics Interface](#9.3)**: Testing tools and endpoint validation
- **[Installation & Setup](#1.2)**: Initial SSH key configuration and prerequisites