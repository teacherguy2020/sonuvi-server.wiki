## Purpose and Scope

This document covers the administrative tools and system management capabilities of the now-playing system. It provides an overview of the configuration interfaces, authentication mechanisms, runtime verification, and service control features that enable system administrators to configure, monitor, and maintain the system.

For detailed information about specific administrative subsystems, see:
- Configuration file structure and runtime API: [Configuration Management](#9.1)
- SSH-based service control (mpdscribble, peppymeter): [Service Control](#9.2)
- Endpoint testing and live UI previews: [Diagnostics Interface](#9.3)
- SSH connectivity and path validation: [Runtime Verification](#9.4)

For library management tasks (album art, metadata, genres, ratings), see [Library Health System](#4.1).

---

## Administrative Interface Hierarchy

The now-playing system provides three primary web-based administrative interfaces, each designed for specific management tasks:

```mermaid
graph TB
    subgraph "Administrative UIs (port 8101)"
        ConfigHTML["config.html<br/>System Configuration"]
        DiagHTML["diagnostics.html<br/>Endpoint Testing"]
        LibHealthHTML["library-health.html<br/>Library Management"]
    end
    
    subgraph "Admin API Routes (port 3101)"
        RuntimeAPI["/config/runtime<br/>GET/POST config"]
        RuntimeCheckAPI["/config/runtime/check-env<br/>SSH + path verification"]
        DiagAPI["/config/diagnostics/*<br/>playback, queue, endpoints"]
        LibHealthAPI["/config/library-health/*<br/>scans, art, genres, ratings"]
        ServiceAPI["/config/restart-*<br/>service control"]
        RatingsAPI["/config/ratings/*<br/>sticker backup/restore"]
    end
    
    subgraph "Backend Services"
        SSHExec["SSH command execution<br/>systemctl, moodeutl"]
        MPDSticker["MPD sticker database<br/>/var/lib/mpd/sticker.sql"]
        ConfigFile["now-playing.config.json<br/>runtime configuration"]
    end
    
    ConfigHTML --> RuntimeAPI
    ConfigHTML --> RuntimeCheckAPI
    ConfigHTML --> ServiceAPI
    ConfigHTML --> RatingsAPI
    
    DiagHTML --> DiagAPI
    DiagHTML -.->|embeds| ConfigHTML
    
    LibHealthHTML --> LibHealthAPI
    
    RuntimeAPI --> ConfigFile
    RuntimeCheckAPI --> SSHExec
    ServiceAPI --> SSHExec
    RatingsAPI --> SSHExec
    RatingsAPI --> MPDSticker
    
    SSHExec -->|SSH to moOde| moOdeHost["moOde Host<br/>systemctl, moodeutl"]
```

**Sources:** [config.html:1-100](), [diagnostics.html:1-50](), [library-health.html:1-50]()

---

## Authentication and Security

Administrative endpoints require authentication via the **trackKey** system. The trackKey is a shared secret configured in [config.html:224-227]() and stored in `now-playing.config.json`.

### trackKey Authentication Flow

```mermaid
sequenceDiagram
    participant UI as "Admin UI<br/>(config.html, diagnostics.html)"
    participant API as "Backend API<br/>moode-nowplaying-api.mjs"
    participant Config as "now-playing.config.json"
    
    Note over UI: User loads admin interface
    
    UI->>API: GET /config/runtime
    API->>Config: Read trackKey
    Config-->>API: trackKey value
    API-->>UI: {ok: true, config: {..., trackKey}}
    
    Note over UI: Store trackKey in hidden input
    
    UI->>API: POST /config/runtime<br/>x-track-key: [secret]<br/>{mpdHost, sshHost, ...}
    API->>API: Validate x-track-key header
    
    alt trackKey valid
        API->>Config: Write updated config
        API-->>UI: {ok: true}
    else trackKey invalid
        API-->>UI: {ok: false, error: "forbidden"}
    end
```

**Implementation Details:**
- trackKey is sent via the `x-track-key` HTTP header on all `/config/*` requests
- Frontend stores trackKey in a hidden input after initial `/config/runtime` fetch: [config.html:1050-1067]()
- Diagnostics interface includes a checkbox to toggle trackKey inclusion: [diagnostics.html:163-166]()
- Backend validates trackKey for all `/config/*` routes requiring authentication

**Sources:** [config.html:224-227](), [config.html:1050-1067](), [diagnostics.html:163-166]()

---

## Runtime Verification System

The runtime verification system validates SSH connectivity and filesystem paths before enabling advanced administrative features. This implements a **feature gate pattern** where functionality is locked until prerequisites are met.

### Verification Process

```mermaid
graph TB
    Start["User clicks<br/>'Check SSH + Paths'"]
    
    Start --> CollectInputs["Collect network inputs<br/>mpdHost, sshHost, sshUser<br/>paths (music root, USB mount, etc)"]
    
    CollectInputs --> BuildPayload["Build verification payload<br/>{mpdHost, mpdPort, sshHost, sshUser, paths}"]
    
    BuildPayload --> SendRequest["POST /config/runtime/check-env<br/>with x-track-key header"]
    
    SendRequest --> SSHTest["Backend: SSH connectivity test<br/>ssh [user]@[host] 'echo test'"]
    
    SSHTest --> PathTest["Backend: Path validation<br/>ssh [user]@[host] 'test -d [path]'"]
    
    PathTest --> SudoTest["Backend: Sudo capability check<br/>ssh [user]@[host] 'sudo -n systemctl --version'"]
    
    SudoTest --> Response{"All checks<br/>passed?"}
    
    Response -->|Yes| UnlockCards["Unlock feature cards<br/>Remove .blocked class<br/>Show green verification pills"]
    
    Response -->|No| ShowErrors["Display error details<br/>Keep cards blocked<br/>Show red/yellow pills"]
    
    UnlockCards --> UpdateUI["Update UI status indicators<br/>runtimeCheckStatus element"]
    ShowErrors --> UpdateUI
```

**Gate Unlock Logic:**
The configuration interface [config.html:169-252]() implements a **runtime gate** where the "Network & Runtime" card must be successfully verified before other administrative cards become interactive. Cards start with the `.blocked` class [config.html:36-37](), which applies:
```css
.cfgCard.blocked { opacity:.45; filter:grayscale(.35); }
.cfgCard.blocked * { pointer-events:none !important; }
```

**Status Indicators:**
Each verification check updates a corresponding "light" indicator [config.html:174-241]():
- `pathMusicLibraryRootLight` - Music library path verification
- `pathMoodeUsbMountLight` - USB mount path verification  
- `pathPiMountBaseLight` - API host mount path verification
- `mpdHostLight` - MPD host connectivity
- `sshHostLight` - SSH host connectivity

**Sources:** [config.html:169-252](), [config.html:36-37](), [config.html:245-251]()

---

## Feature Toggle Architecture

The system uses a centralized feature toggle mechanism in `now-playing.config.json`. Each feature can be independently enabled/disabled, affecting both UI visibility and backend behavior.

### Feature Configuration Map

| Feature ID | Config Path | UI Control | Backend Impact |
|------------|-------------|------------|----------------|
| `podcasts` | `config.features.podcasts` | [config.html:255-264]() | Shows/hides podcast nav link, enables `/podcasts/*` routes |
| `radio` | `config.features.radio` | [config.html:266-270]() | Enables radio artwork behavior in now-playing flows |
| `moodeDisplayTakeover` | `config.features.moodeDisplayTakeover` | [config.html:272-277]() | Enables Peppy/Player display push-to-moOde tools |
| `mpdscribbleControl` | `config.features.mpdscribbleControl` | [config.html:279-289]() | Shows scrobble controls in hero transport |
| `lastfm` | `config.features.lastfm` | [config.html:291-300]() | Enables Vibe tools in Queue Wizard |
| `alexaSkill` | `config.alexa.enabled` | [config.html:304-336]() | Enables Alexa voice control endpoints |
| `ratings` | `config.features.ratings` | [config.html:339-354]() | Enables MPD sticker-based 5-star ratings |
| `pushover` | `config.features.pushover` | [config.html:356-386]() | Enables track change notifications |
| `motionArt` | `config.features.motionArt` | [config.html:388-394]() | Enables animated Apple Music artwork |
| `albumPersonnel` | `config.features.albumPersonnel` | [config.html:396-400]() | Shows/hides personnel block on index page |

### Feature Toggle Synchronization

```mermaid
sequenceDiagram
    participant ConfigUI as "config.html"
    participant API as "/config/runtime"
    participant ConfigFile as "now-playing.config.json"
    participant OtherUI as "Other UIs<br/>(podcasts.html, etc)"
    
    Note over ConfigUI: User toggles feature checkbox
    
    ConfigUI->>ConfigUI: collectFormValues()
    ConfigUI->>API: POST /config/runtime<br/>{features: {podcasts: true, ...}}
    API->>ConfigFile: Write updated config
    API-->>ConfigUI: {ok: true}
    
    Note over ConfigUI: Modal prompts:<br/>"Restart services now?"
    
    alt User clicks "Restart services now"
        ConfigUI->>API: POST /config/restart-services
        API->>API: Restart now-playing API process
        API-->>ConfigUI: {ok: true}
    else User clicks "Later"
        Note over ConfigUI: Changes apply on<br/>next manual restart
    end
    
    Note over OtherUI: On page load
    OtherUI->>API: GET /config/runtime
    API->>ConfigFile: Read config
    API-->>OtherUI: {ok: true, config: {...}}
    OtherUI->>OtherUI: if (!config.features.podcasts)<br/>hide podcasts nav link
```

**Podcast Feature Gate Example:**
All admin pages include a script [podcasts.html:285-298]() that checks the podcast feature flag on page load:
```javascript
(async function syncPodcastsNavVisibility(){
  const r = await fetch(`${apiBase}/config/runtime`, { cache: 'no-store' });
  const j = await r.json().catch(() => ({}));
  const enabled = !!(r.ok && j?.ok && j?.config?.features?.podcasts);
  if (!enabled) link.style.display = 'none';
})();
```

**Sources:** [config.html:255-400](), [podcasts.html:285-298](), [diagnostics.html:309-321](), [library-health.html:200-211]()

---

## Service Control Capabilities

The administration interface provides SSH-based control of services running on the moOde host, particularly `mpdscribble` (Last.fm scrobbling) and `peppymeter` (VU meter data source).

### Service Control Architecture

```mermaid
graph LR
    subgraph "config.html UI"
        MpdScribbleCard["mpdscribble Card<br/>status display<br/>start/stop/refresh buttons"]
        PeppyCard["(future: peppymeter card)"]
    end
    
    subgraph "Backend API"
        ServiceRoutes["/config/service/*<br/>SSH execution wrapper"]
    end
    
    subgraph "SSH Execution Layer"
        SSHClient["child_process.spawn('ssh')<br/>user@host sudo systemctl"]
    end
    
    subgraph "moOde Host"
        SystemCtl["systemctl<br/>start/stop/status/restart"]
        MpdScribble["mpdscribble.service"]
        PeppyMeter["peppymeter.service"]
    end
    
    MpdScribbleCard -->|"POST /config/service/mpdscribble<br/>{action: 'start'}"| ServiceRoutes
    ServiceRoutes --> SSHClient
    SSHClient -->|"ssh moode@10.0.0.254<br/>sudo systemctl start mpdscribble"| SystemCtl
    SystemCtl --> MpdScribble
```

### mpdscribble Service Control

The mpdscribble card [config.html:279-289]() provides:
- **Status display**: Shows current service state (active/inactive)
- **Refresh button**: Re-checks service status
- **Start button**: Executes `sudo systemctl start mpdscribble` on moOde host
- **Stop button**: Executes `sudo systemctl stop mpdscribble` on moOde host

**Status Refresh Logic:**
The status check [config.html:1193-1221]() queries the service state and updates the UI:
```javascript
async function refreshMpdscribbleStatus(){
  const r = await fetch(`${apiBase}/config/service/mpdscribble`, {...});
  const j = await r.json();
  const status = j?.status || 'unknown';
  const el = document.getElementById('mpdscribbleStatus');
  el.textContent = `Status: ${status}`;
  el.style.color = status === 'active' ? '#22c55e' : '#9fb1d9';
}
```

**Sources:** [config.html:279-289](), [config.html:1193-1221]()

---

## Diagnostics Interface

The diagnostics interface [diagnostics.html:1-325]() provides endpoint testing, live UI previews, and queue inspection tools. See [Diagnostics Interface](#9.3) for detailed documentation.

### Diagnostics Features Overview

```mermaid
graph TB
    subgraph "diagnostics.html UI"
        EndpointTester["Endpoint Request Builder<br/>dropdown, method, path, JSON body"]
        LivePreviews["Live UI Previews<br/>index.html, player.html, peppy.html<br/>controller.html, kiosk.html"]
        QueueInspector["Queue Inspector<br/>current queue display<br/>transport controls"]
    end
    
    subgraph "Diagnostics API"
        DiagEndpoints["/config/diagnostics/endpoints<br/>returns endpoint catalog"]
        DiagPlayback["/config/diagnostics/playback<br/>play/pause/next/prev/shuffle"]
        DiagQueue["/config/diagnostics/queue<br/>returns queue with thumbs"]
    end
    
    subgraph "UI Preview Iframes"
        IndexFrame["index.html iframe<br/>1920x1080 scaled"]
        PlayerFrame["player.html iframe<br/>1280x400 scaled"]
        PeppyFrame["peppy.html iframe<br/>1280x400 scaled"]
        ControllerFrame["controller.html iframe<br/>430x932 scaled"]
        KioskFrame["kiosk.html iframe<br/>1280x400 scaled"]
    end
    
    EndpointTester --> DiagEndpoints
    EndpointTester -.->|"run any endpoint"| AnyAPI["Any API endpoint<br/>/now-playing, /rating, etc"]
    
    LivePreviews --> IndexFrame
    LivePreviews --> PlayerFrame
    LivePreviews --> PeppyFrame
    LivePreviews --> ControllerFrame
    LivePreviews --> KioskFrame
    
    QueueInspector --> DiagPlayback
    QueueInspector --> DiagQueue
```

**Endpoint Catalog System:**
Diagnostics loads an endpoint catalog [scripts/diagnostics.js:156-185]() from `/config/diagnostics/endpoints`, which includes metadata for all available API routes (method, path, sample body, group). This catalog powers the endpoint dropdown with intelligent grouping and search.

**Live Preview Scaling:**
Each UI preview uses a scaled iframe [scripts/diagnostics.js:225-244]() with zoom controls. The scaling system maintains native resolution (e.g., 1920x1080 for index.html) while displaying at reduced size via CSS `transform: scale()`.

**Sources:** [diagnostics.html:1-325](), [scripts/diagnostics.js:156-185](), [scripts/diagnostics.js:225-244]()

---

## Configuration Persistence and Restart Workflow

Administrative changes follow a **change → save → restart** workflow:

### Configuration Update Flow

```mermaid
sequenceDiagram
    participant User
    participant ConfigUI as "config.html"
    participant RuntimeAPI as "POST /config/runtime"
    participant ConfigFile as "now-playing.config.json"
    participant Modal as "Restart Modal"
    participant RestartAPI as "POST /config/restart-services"
    participant APIProcess as "now-playing API process"
    
    User->>ConfigUI: Edit network settings,<br/>toggle features
    User->>ConfigUI: Click "Save Configuration"
    
    ConfigUI->>ConfigUI: collectFormValues()<br/>build payload
    ConfigUI->>RuntimeAPI: POST with full config object
    RuntimeAPI->>ConfigFile: fs.writeFileSync()
    RuntimeAPI-->>ConfigUI: {ok: true}
    
    ConfigUI->>Modal: Show restart modal
    Modal->>User: "Restart services now?"
    
    alt User clicks "Restart services now"
        User->>RestartAPI: POST (via modal button)
        RestartAPI->>APIProcess: process.exit(0)
        Note over APIProcess: systemd/pm2 auto-restarts
        RestartAPI-->>Modal: {ok: true}
        Modal->>User: Close modal, show success
    else User clicks "Later"
        Modal->>User: Close modal
        Note over User: Changes apply on next<br/>manual API restart
    end
```

**Configuration Save Logic:**
The save operation [config.html:1117-1162]() collects all form values and sends them to `/config/runtime`:
```javascript
async function saveConfig(){
  const payload = {
    mpdHost: $('mpdHost').value.trim(),
    mpd: { host: ..., port: ... },
    moode: { sshHost: ..., sshUser: ... },
    features: {
      podcasts: $('featurePodcasts').checked,
      ratings: $('featureRatings').checked,
      // ... all feature toggles
    },
    // ... all config sections
  };
  const r = await fetch(`${apiBase}/config/runtime`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'x-track-key': key },
    body: JSON.stringify(payload)
  });
  // ... show restart modal if successful
}
```

**Restart Modal:**
After successful save, a modal [config.html:435-444]() prompts the user to restart services immediately or defer:
- **Restart services now**: Calls `/config/restart-services`, which executes `process.exit(0)` causing systemd/pm2 to restart the API
- **Later**: Closes modal; changes take effect on next manual restart

**Sources:** [config.html:1117-1162](), [config.html:435-444](), [config.html:1163-1191]()

---

## Admin Route Structure

Administrative API routes are organized under `/config/*` with trackKey authentication required for most operations:

### Admin Endpoint Categories

| Route Pattern | Purpose | Examples |
|---------------|---------|----------|
| `/config/runtime` | Config CRUD operations | `GET` returns current config<br/>`POST` updates config |
| `/config/runtime/*` | Runtime validation | `/check-env` - SSH/path verification<br/>`/resolve-host` - hostname resolution |
| `/config/diagnostics/*` | Testing and inspection | `/playback` - transport control<br/>`/queue` - queue inspection<br/>`/endpoints` - endpoint catalog |
| `/config/library-health/*` | Library management | `/albums` - album list<br/>`/album-art` - art tools<br/>`/rating-batch` - bulk ratings |
| `/config/queue-wizard/*` | Queue building | `/preview` - filter preview<br/>`/vibe-start` - AI queue gen<br/>`/apply` - queue update |
| `/config/ratings/*` | Sticker DB management | `/sticker-backup` - backup ratings<br/>`/sticker-restore` - restore backup<br/>`/sticker-backups` - list backups |
| `/config/service/*` | Service control | `/mpdscribble` - scrobbler control<br/>`/peppymeter` - VU meter control |
| `/config/restart-*` | Process management | `/restart-api` - restart API process<br/>`/restart-services` - full restart |
| `/config/alexa/*` | Alexa integration | `/check-domain` - public domain health |
| `/config/library-health/animated-art/*` | Motion art management | `/lookup` - motion art cache<br/>`/discover-start` - discovery job |

**Authentication Requirements:**
All `/config/*` routes require the `x-track-key` header matching the configured trackKey, with the exception of public health check endpoints.

**Sources:** [config.html:1-700](), [diagnostics.html:1-325](), [library-health.html:1-243]()

---

## Pill Status Indicators

The administrative interfaces use **pill indicators** [config.html:132-139]() to display system health at a glance:

```mermaid
graph LR
    subgraph "Pill Indicators (preHeroStatusWrap)"
        APIPill["API Pill<br/>Shows: apiHost:apiPort<br/>State: ok/warn/bad"]
        WebPill["Web Pill<br/>Shows: webHost:uiPort<br/>State: ok/warn/bad"]
        AlexaPill["Alexa Pill<br/>Shows: domain/disabled/unknown<br/>State: ok/warn/off"]
        MoodePill["moOde Pill<br/>Shows: confirmed/not verified<br/>State: ok/warn/bad"]
    end
    
    LoadRuntime["loadRuntimeConfig()<br/>on page load"]
    CheckRuntime["Check SSH + Paths<br/>button click"]
    
    LoadRuntime --> APIPill
    LoadRuntime --> WebPill
    LoadRuntime --> AlexaPill
    LoadRuntime --> MoodePill
    
    CheckRuntime --> MoodePill
```

**Pill State Colors:**
The `setPillState()` function [config.html:1030-1042]() applies color coding:
- **ok** (green `#22c55e`): Service healthy, verification passed
- **warn** (yellow `#f59e0b`): Service accessible but incomplete/missing config
- **bad** (red `#ef4444`): Service unreachable or verification failed
- **off** (gray `#64748b`): Feature disabled by user

**Pill Update Triggers:**
- **On page load**: All pills initialize to "neutral" then update after `/config/runtime` fetch [config.html:1050-1100]()
- **After SSH check**: moOde pill updates to reflect SSH connectivity result [config.html:1227-1256]()
- **After Alexa domain check**: Alexa pill updates to show domain health [config.html:1277-1301]()

**Sources:** [config.html:132-139](), [config.html:1030-1042](), [config.html:1050-1100]()

---

## Summary

The administration system provides a comprehensive web-based interface for configuring, monitoring, and controlling the now-playing system. Key architectural patterns include:

1. **trackKey authentication** for all admin endpoints
2. **Runtime verification gates** that lock features until prerequisites are met
3. **Feature toggles** stored in `now-playing.config.json` that control both UI and backend behavior
4. **SSH-based service control** for managing moOde host services
5. **Pill status indicators** providing at-a-glance system health
6. **Diagnostics interface** for endpoint testing and queue inspection
7. **Change → save → restart workflow** for configuration persistence

For detailed information about specific administrative capabilities, see the child pages under this section.