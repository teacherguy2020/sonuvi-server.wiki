ssh-keygen -t ed25519 -C "now-playing-api"
ssh-copy-id -i ~/.ssh/id_ed25519.pub moode@<moOde_IP>
```

The setup uses `ed25519` keys and stores them in the default `~/.ssh/` location. For unattended operation, leave the passphrase empty.

**Sources:** [config.html:208-214]()

---

## Track Key Authentication

The track key is a shared secret used to protect administrative API endpoints. It functions as a simple bearer token sent via the `x-track-key` header.

```mermaid
graph LR
    ConfigUI["config.html<br/>input#configTrackKey"]
    LocalCache["localStorage<br/>nowplaying.secret.trackKey"]
    APIRequest["API POST/PUT Requests"]
    Backend["Backend<br/>validates x-track-key header"]
    
    ConfigUI <-->|"cache on input"| LocalCache
    ConfigUI -->|"Save"| Backend
    APIRequest -->|"x-track-key: <value>"| Backend
    LocalCache -.->|"restore on reload"| ConfigUI
```

**Sources:** [config.html:224-227](), [config.html:892-920](), [config.html:953]()

### Track Key Workflow

1. User enters a unique secret in the **Track Key** field ([config.html:224-227]())
2. The value is immediately cached to `localStorage.setItem('nowplaying.secret.trackKey', ...)` ([config.html:953]())
3. On save, it's written to `now-playing.config.json` via `/config/runtime` POST
4. The `getTrackKey()` function ([config.html:912-920]()) retrieves it for API calls, checking:
   - The config field value
   - localStorage cache
   - Legacy input elements (for backward compatibility)

All protected endpoints (save config, runtime checks, service control, etc.) require this header.

---

## Runtime Verification & Feature Gating

The runtime gate pattern prevents users from configuring features before verifying basic connectivity. This is enforced by the `applyRuntimeGate()` function ([config.html:885-890]()).

### Runtime Verification Process

```mermaid
stateDiagram-v2
    [*] --> Unverified
    
    Unverified --> CheckingSSH: User clicks "Check SSH + Paths"
    CheckingSSH --> SSHSuccess: SSH connection OK
    CheckingSSH --> SSHFailed: SSH failed
    
    SSHSuccess --> CheckingPaths: Validate filesystem paths
    CheckingPaths --> AllVerified: All paths exist
    CheckingPaths --> PartialFail: Some paths missing
    
    AllVerified --> RuntimeReady: runtimeReady = true
    PartialFail --> RuntimeReady: Warnings shown, gate opens
    SSHFailed --> Unverified: Error displayed
    
    RuntimeReady --> [*]: Feature cards unlocked
    
    note right of Unverified
        Cards with .gateCard class
        have .blocked CSS applied
        (opacity, grayscale, pointer-events:none)
    end note
    
    note right of RuntimeReady
        .blocked removed from .gateCard
        Pill indicators updated:
        - moodePill: good
        - Path lights: good/warn
    end note
```

**Sources:** [config.html:885-890](), [config.html:1097]()

The check performs:
1. SSH connectivity test to moOde host
2. Sudo permission verification
3. Path existence validation (music library root, USB mount, podcast root)
4. MPD connectivity test

Results are displayed via:
- Status pills (apiPill, moodePill) color changes ([config.html:765-782]())
- Individual path "lights" (colored dots next to each field) ([config.html:174-241]())
- Text status in `runtimeCheckStatus` div ([config.html:250]())

**Blocked Cards:** All cards with the `gateCard` class ([config.html:266-401]()) are styled as `.cfgCard.blocked` until verification succeeds. This applies grayscale filter, reduces opacity, and disables pointer events ([config.html:36-37]()).

---

## Feature Toggles

The system uses checkbox toggles to enable/disable major subsystems. Each toggle controls related UI elements, API routes, and background processes.

### Feature Toggle Reference

| Toggle ID | Feature | Related Pages | Config Key |
|-----------|---------|---------------|------------|
| `featurePodcasts` | Podcast management | [4.4](#4.4) | `config.features.podcasts` |
| `featureRadio` | Radio artwork behavior | [4.5](#4.5) | `config.features.radio` |
| `featureRatings` | MPD sticker ratings | [5.3](#5.3) | `config.features.ratings` |
| `featureAlexaSkill` | Alexa voice control | [6.1](#6.1) | `config.alexa.enabled` |
| `featureLastfm` | Vibe queue builder | [3.3](#3.3) | `lastfmApiKey` presence |
| `featurePushover` | Track notifications | N/A | `config.notifications.pushover` |
| `featureMpdscribbleControl` | Scrobble controls | N/A | `config.features.mpdscribbleControl` |
| `featureMoodeDisplayTakeover` | Display enhancement | [6.3](#6.3) | `config.features.moodeDisplayTakeover` |
| `motionArtToggle` | Animated artwork | [4.3](#4.3) | `config.features.motionArt` |
| `featureAlbumPersonnel` | Personnel display | [4.1](#4.1) | `config.features.albumPersonnel` |

**Sources:** [config.html:255-401](), [config.html:1020-1033]()

### Toggle UI Patterns

Each toggle implements a `sync*Ui()` function pattern:

```mermaid
graph TB
    Checkbox["Feature Toggle Checkbox<br/>(e.g., featurePodcasts)"]
    SyncFunc["Sync Function<br/>(e.g., syncPodcastsUi)"]
    RelatedInputs["Related Input Fields"]
    Buttons["Related Action Buttons"]
    
    Checkbox -->|"on change"| SyncFunc
    SyncFunc -->|"checked = true"| EnableState["Enable related fields<br/>.disabled = false"]
    SyncFunc -->|"checked = false"| DisableState["Disable related fields<br/>.disabled = true"]
    
    EnableState --> RelatedInputs
    EnableState --> Buttons
    DisableState --> RelatedInputs
    DisableState --> Buttons
```

**Example:** `syncPodcastsUi()` ([config.html:802-812]()) disables the `pathPodcastRoot` input when podcasts are disabled, and updates hint text to reflect the state.

**Sources:** [config.html:784-847]()

### Conditional Feature Loading

Some toggles require additional configuration before activation:

- **Last.fm**: Requires `lastfmApiKey` input and Python dependencies ([config.html:291-300]())
- **Pushover**: Requires `pushoverToken` and `pushoverUser` ([config.html:356-386]())
- **Alexa**: Requires `alexaDomain` and domain verification ([config.html:304-336]())

These use a two-stage enable process:
1. Check the feature toggle
2. Fill in the required credentials
3. System validates prerequisites before fully activating

---

## Configuration Persistence

The system uses a **dual-layer storage model** for security and convenience.

```mermaid
graph TB
    subgraph "Client-Side Storage"
        LS["localStorage<br/>(browser-local)"]
        SecretKeys["Secret Keys:<br/>- nowplaying.secret.trackKey<br/>- nowplaying.secret.lastfmApiKey<br/>- nowplaying.secret.pushoverToken<br/>- nowplaying.secret.pushoverUser"]
    end
    
    subgraph "Server-Side Storage"
        ConfigFile["now-playing.config.json<br/>(filesystem)"]
        RuntimeConfig["Runtime Config Object<br/>(in-memory)"]
    end
    
    subgraph "API Endpoint"
        GetRoute["GET /config/runtime"]
        PostRoute["POST /config/runtime"]
    end
    
    ConfigUI["config.html Form Fields"]
    
    ConfigUI -->|"on input"| LS
    ConfigUI -->|"Save button"| PostRoute
    PostRoute --> ConfigFile
    ConfigFile --> RuntimeConfig
    
    GetRoute --> ConfigFile
    GetRoute --> ConfigUI
    LS -.->|"restore on load"| ConfigUI
    
    SecretKeys -.->|"cached locally"| LS
```

**Sources:** [config.html:942-956](), [config.html:958-1102](), [config.html:1143-1245]()

### localStorage Secret Cache

The `bindSecretCache()` function ([config.html:942-951]()) establishes automatic caching for sensitive fields:

```javascript
// Pattern: bindSecretCache(inputId, storageKey)
bindSecretCache('configTrackKey', 'nowplaying.secret.trackKey');
bindSecretCache('lastfmApiKey', 'nowplaying.secret.lastfmApiKey');
bindSecretCache('pushoverToken', 'nowplaying.secret.pushoverToken');
bindSecretCache('pushoverUser', 'nowplaying.secret.pushoverUser');
```

This provides:
- **Instant restore** on page reload (no API call needed for secrets)
- **Privacy** (secrets never transmitted unless explicitly saved)
- **Convenience** (user doesn't re-type secrets every session)

**Sources:** [config.html:942-956]()

### Server-Side Config JSON

The `saveCfg()` function ([config.html:1143-1245]()) constructs a hierarchical payload and POSTs to `/config/runtime`:

```javascript
{
  config: {
    ports: { api, ui },
    mpd: { host, port },
    moode: { sshHost, sshUser, baseUrl },
    paths: { musicLibraryRoot, moodeUsbMount, piMountBase, podcastRoot },
    trackKey,
    alexa: { enabled, publicDomain, artistAliases, ... },
    features: { podcasts, radio, ratings, ... },
    notifications: { trackNotify, pushover },
  },
  nodes: [{ ip, priority }],
  lastfmApiKey,
}
```

The backend writes this to `now-playing.config.json` and reloads the runtime configuration.

**Sources:** [config.html:1143-1245]()

### Configuration Load Sequence

On page load, `loadCfg()` ([config.html:958-1102]()) executes:

1. Fetch `GET /config/runtime`
2. Parse `j.config` (sanitized) and `j.fullConfig` (complete)
3. Populate network fields with server values or page-host defaults
4. Check localStorage for cached secrets; if found, use those instead
5. Render Alexa correction tables
6. Load ratings backup dropdown
7. Auto-run runtime verification check
8. Take a configuration snapshot via `markConfigSaved()` for dirty tracking

**Sources:** [config.html:958-1102]()

---

## Save & Restart Workflow

The configuration save process includes optional service restart to apply changes immediately.

```mermaid
sequenceDiagram
    participant User
    participant ConfigUI as config.html
    participant API as /config/runtime
    participant Modal as Restart Modal
    participant Services as System Services
    
    User->>ConfigUI: Click "Save Configuration"
    ConfigUI->>ConfigUI: Validate track key present
    ConfigUI->>ConfigUI: Collect all form values
    ConfigUI->>API: POST payload with x-track-key
    API->>API: Write now-playing.config.json
    API->>API: Reload runtime config
    API-->>ConfigUI: {ok: true}
    ConfigUI->>ConfigUI: markConfigSaved() (clear dirty flag)
    ConfigUI->>Modal: showRestartModal()
    
    alt User chooses "Restart services now"
        Modal->>API: POST /config/services/restart
        API->>Services: systemctl restart nowplaying-*
        Services-->>API: restart complete
        API-->>Modal: {ok: true}
    else User chooses "Later"
        Modal->>ConfigUI: hideRestartModal()
        Note over User: Changes effective on next restart
    end
```

**Sources:** [config.html:691-731](), [config.html:1143-1245]()

### Dirty State Tracking

The system tracks unsaved changes via snapshot comparison ([config.html:733-763]()):

- `collectConfigSnapshot()` serializes all form fields to JSON
- `markConfigSaved()` stores this snapshot as `_savedConfigSnapshot`
- `refreshDirtyState()` compares current state to snapshot, sets `_isDirty` flag
- `confirmIfDirty()` prompts user before navigation if changes exist

This prevents accidental loss of configuration edits.

**Sources:** [config.html:733-763]()

### Restart Modal

The modal ([config.html:435-444](), [config.html:691-731]()) offers two paths:

- **Restart services now**: POSTs to `/config/services/restart`, triggers `systemctl restart` via SSH
- **Later**: Closes modal; user must manually restart or changes take effect on next natural restart

For embedded contexts (when `config.html` is loaded in an iframe), the modal attempts to render in the parent window ([config.html:694-717]()) to ensure visibility.

---

## Advanced Configuration: Full JSON Editor

An expandable "Advanced JSON" section ([config.html:406-417]()) allows direct editing of the complete `now-playing.config.json` structure. This is useful for:

- Editing nested properties not exposed in the UI
- Bulk edits via copy/paste
- Debugging configuration issues

The **Format JSON** button ([config.html:413]()) prettifies the JSON for readability. The **Save Full JSON** button ([config.html:414]()) writes the entire textarea content to the config file without validation, so it requires caution.

**Sources:** [config.html:406-417]()

---

## Service Control Examples

Several features provide direct service control via SSH:

### mpdscribble Control

When `featureMpdscribbleControl` is enabled ([config.html:279-289]()):

- **Refresh** button checks service status via `systemctl is-active mpdscribble.service`
- **Start** button runs `systemctl start mpdscribble.service`
- **Stop** button runs `systemctl stop mpdscribble.service`

These actions execute on the moOde host via SSH ([config.html:849-883]()).

**Sources:** [config.html:279-289](), [config.html:849-883]()

### Ratings Database Control

When `featureRatings` is enabled ([config.html:339-354]()):

- **Check Ratings DB** verifies MPD sticker database exists
- **Backup Ratings DB** creates timestamped backup via SSH
- **Restore** applies selected backup to moOde

All operations use the track key for authentication ([config.html:867-868]()).

**Sources:** [config.html:339-354]()

---

## Configuration Flow Summary

```mermaid
graph TD
    Start[User opens config.html]
    
    Start --> Load["loadCfg()<br/>GET /config/runtime"]
    Load --> Prefill["Auto-prefill network fields<br/>from page host"]
    Prefill --> RestoreSecrets["Restore secrets from localStorage"]
    RestoreSecrets --> Display["Display form with values"]
    
    Display --> Edit["User edits fields"]
    Edit -->|"Check SSH + Paths"| Verify["checkRuntimeEnv()<br/>SSH + path validation"]
    Verify -->|Success| Unlock["applyRuntimeGate()<br/>runtimeReady = true<br/>Remove .blocked from cards"]
    Verify -->|Failure| Error["Show error status<br/>Keep cards blocked"]
    
    Unlock --> EnableFeatures["User enables features<br/>Fill additional fields"]
    EnableFeatures --> Save["Click Save Configuration"]
    Save --> Validate["Validate track key present"]
    Validate --> Post["POST /config/runtime<br/>with x-track-key header"]
    Post --> Write["Backend writes<br/>now-playing.config.json"]
    Write --> Modal["showRestartModal()"]
    
    Modal -->|"Restart now"| Restart["POST /config/services/restart<br/>systemctl restart"]
    Modal -->|Later| End[Configuration complete]
    Restart --> End
```

**Sources:** [config.html:958-1102](), [config.html:1143-1245](), [config.html:691-731]()

# User Interfaces




## Purpose and Scope

This page provides an overview of the different user interface entry points in the now-playing system, their purposes, and when to use each one. The system offers multiple specialized UIs optimized for different devices, screen sizes, and use cases—all communicating with the same backend API on port 3101.

For detailed information about specific interfaces, see:
- Main Dashboard → [2.1](#2.1)
- Display Pages → [2.2](#2.2)
- Peppy Bridge Display → [2.3](#2.3)
- Mobile Controller → [2.4](#2.4)
- Kiosk Mode → [2.5](#2.5)

For theme customization, see [Theme System](#7.1). For backend integration details, see [API Endpoints Reference](#8.5).

## Architecture Overview

The now-playing system implements a dual-port architecture with separation of concerns:

- **UI Server (port 8101):** Serves static HTML, CSS, JavaScript, and assets
- **API Server (port 3101):** Provides RESTful endpoints for all business logic
- **Unified Backend:** All UI variants communicate with the same API, ensuring consistent data and behavior

This separation allows the UI layer to scale independently and enables multiple interface paradigms (desktop, mobile, kiosk) to coexist without backend changes.

### Diagram: UI Architecture and Entry Points

```mermaid
graph TB
    subgraph "Access Patterns"
        DesktopBrowser["Desktop/Laptop Browser"]
        MobileBrowser["Mobile Browser"]
        KioskDisplay["Dedicated Display<br/>(moOde Chromium)"]
    end
    
    subgraph "UI Server :8101"
        AppHTML["app.html<br/>Tabbed Dashboard"]
        IndexHTML["index.html<br/>Full-Featured Display"]
        PeppyHTML["peppy.html<br/>VU Meter Display"]
        ControllerHTML["controller.html<br/>Mobile Navigation"]
        ControllerNPHTML["controller-now-playing.html<br/>Mobile Player"]
        DisplayHTML["display.html<br/>Smart Router"]
        ThemeHTML["theme.html<br/>Theme Editor"]
    end
    
    subgraph "Backend API :3101"
        NowPlayingAPI["/now-playing"]
        PeppyAPI["/peppy/*"]
        ConfigAPI["/config/runtime"]
        ArtAPI["/art/*"]
    end
    
    DesktopBrowser --> AppHTML
    DesktopBrowser --> ThemeHTML
    MobileBrowser --> ControllerHTML
    MobileBrowser --> ControllerNPHTML
    KioskDisplay --> DisplayHTML
    
    DisplayHTML -->|Routes to| PeppyHTML
    DisplayHTML -->|Routes to| IndexHTML
    
    AppHTML --> NowPlayingAPI
    AppHTML --> ConfigAPI
    IndexHTML --> NowPlayingAPI
    IndexHTML --> ArtAPI
    PeppyHTML --> PeppyAPI
    PeppyHTML --> NowPlayingAPI
    ControllerHTML --> NowPlayingAPI
    ControllerNPHTML --> NowPlayingAPI
    
    style AppHTML fill:#4a90e2
    style PeppyHTML fill:#9b59b6
    style ControllerHTML fill:#16a085
```

**Sources:** [app.html:1-100](), [display.html:1-60](), [peppy.html:1-50](), [controller.html:1-50](), [index.html:1-50]()

## UI Entry Points Reference

### Desktop Dashboard (app.html)

The primary desktop interface featuring a tabbed navigation system with hero transport section and iframe-based content embedding.

**Key Components:**
- **Hero Transport Section:** Now-playing display with playback controls and queue management [app.html:283-341]()
- **Tab Navigation:** Switches between administrative interfaces [app.html:347-358]()
- **Status Pills:** API health, Alexa connectivity, moOde status, Peppy mode [app.html:366-374]()
- **Quick Search:** Global search across queue wizard [app.html:289-293]()
- **Theme Selector:** Live theme switching [app.html:294-296]()

**Embedded Child Pages (via iframe):**
- `config.html` - System configuration
- `diagnostics.html` - API testing and playback control
- `queue-wizard.html` - Queue building and vibe generation
- `library-health.html` - Library scanning and art management
- `radio.html` - Radio station browser
- `podcasts.html` - Podcast subscriptions
- `alexa.html` - Voice control configuration
- `theme.html` - Color scheme editor

**Entry Point:** `http://<host>:8101/app.html`

**When to Use:**
- Primary interface for desktop/laptop users
- Administrative tasks and system configuration
- Multi-tab workflow for complex operations
- Queue management and playlist creation

**Sources:** [app.html:1-500](), [app.html:344-383]()

### Display Pages (index.html, player-render.html)

Full-featured now-playing displays optimized for dedicated screens and kiosk environments.

#### index.html - Canonical Display

Full-screen now-playing visualization with rich metadata display and background art effects.

**Key Features:**
- Album art with background blur and crossfade [index.html:60-102]()
- Double-buffer background system for smooth transitions [scripts/index-ui.js:458-478]()
- Next-up preview with 75x75 thumbnail [index.html:127-134]()
- Rating stars with click-to-rate [index.html:110]()
- Favorite heart toggle [index.html:85-101]()
- Personnel information hotspot [index.html:73-83]()
- Progress bar with smooth animation [index.html:136-138]()
- Phone controls overlay for touch [index.html:149-179]()

**Responsive Modes:**
- Desktop: Side-by-side layout (art + text column) [styles/index1080.css:93-104]()
- Phone: Vertical grid layout [controller-now-playing.html:77-111]()
- Landscape: Two-column grid [controller-now-playing.html:309-333]()

**Entry Point:** `http://<host>:8101/index.html?kiosk=1`

#### player-render.html - Compact Player

Size-adaptive compact player for dedicated displays with minimal chrome.

**Screen Profiles:**
- 1280×400 (default)
- 1024×320
- 800×480
- 480×320

**Entry Point:** `http://<host>:8101/player-render.html?kiosk=1&size=1280x400`

**Sources:** [index.html:1-212](), [scripts/index-ui.js:1-700](), [styles/index1080.css:1-100]()

### Peppy Bridge Display (peppy.html)

Highly customizable VU meter display with real-time audio visualization, integrating with PeppyMeter running on the moOde host.

**Key Features:**
- **Meter Types:** Circular and linear [peppy.html:267-270]()
- **Skins:** Pre-configured visual styles (blue-1280, matrix-green, red-neon, etc.) [peppy.html:490-508]()
- **Themes:** Color scheme presets [peppy.html:474-489]()
- **Screen Profiles:** 1280×400, 1024×320, 800×480, 480×320 [peppy.html:413-418]()
- **Font Modes:** UI Sans, Inter Tight, Montserrat, Dot Matrix [peppy.html:273-279]()
- **Canvas Rendering:** Custom text drawing for vintage aesthetics [peppy.html:228-230]()
- **VU Meter Integration:** Real-time data from PeppyMeter via `/peppy/vumeter` endpoint
- **Needle Controls:** Sensitivity (low/medium/high) and smoothing [peppy.html:296-306]()

**Configuration Persistence:**
- LocalStorage: `peppy.presets.v1`, `peppy.screenProfile` [peppy.html:458-460]()
- Backend: `/peppy/last-profile` for moOde display integration [src/routes/config.runtime-admin.routes.mjs:233-278]()

**Entry Point:** `http://<host>:8101/peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue`

**When to Use:**
- Dedicated audio visualization display
- Retro/vintage meter aesthetics
- PeppyMeter integration for real-time VU data
- Highly customized visual presentation

**Sources:** [peppy.html:1-500](), [peppy.html:232-320](), [src/routes/config.runtime-admin.routes.mjs:209-278]()

### Mobile Controller (controller.html, controller-now-playing.html)

Touch-optimized mobile interfaces with gesture support and swipe navigation.

#### controller.html - Navigation Hub

Mobile home screen with now-playing card, quick search, and library browsing rails.

**Key Features:**
- **Now-Playing Card:** Tap to expand to full-screen player [controller.html:24-46]()
- **Quick Search:** Autocomplete across library with action buttons [controller.html:48-68]()
- **Recent Rails:** Horizontal scrolling for albums, artists, genres [controller.html:81-102]()
- **Library Navigation:** Artists, Albums, Genres, Podcasts, Radio [controller.html:70-79]()
- **Album Modal:** Track list with play/append/insert actions [controller.html:108-124]()
- **Kiosk Mode (1280×400):** Grid-based layout for landscape displays [controller.html:133-165]()

**Entry Point:** `http://<host>:8101/controller.html`

#### controller-now-playing.html - Full-Screen Player

Immersive full-screen player with brass-ring controls and swipe navigation.

**Key Features:**
- **Brass-Ring Controls:** Metallic button treatment with gradient borders [controller-now-playing.html:138-158]()
- **Active Ring Animation:** Golden spinning ring around play/pause button [controller-now-playing.html:256-286]()
- **Background Art:** Fixed background with blur and blend mode [controller-now-playing.html:19]()
- **Podcast Seek:** Inline skip-back/skip-forward buttons [controller-now-playing.html:133-136]()
- **Exit Animation:** Slide-out transition to reveal home card [controller-now-playing.html:409-418]()
- **Personnel Modal:** Overlay for album personnel info [controller-now-playing.html:344-351]()

**Grid Layout (Phone Portrait):**
```
[back]
[art]
[progress]
[artist]
[title]
[stars]
[album]
[file]
[controls]
[nextup]
```
[controller-now-playing.html:97-107]()

**Entry Point:** `http://<host>:8101/controller-now-playing.html`

**Sources:** [controller.html:1-200](), [controller-now-playing.html:1-500](), [controller-now-playing.html:70-140]()

### Display Router (display.html)

Smart routing system that automatically loads the appropriate display mode based on backend configuration.

**Routing Logic:**

```mermaid
graph TD
    Start["display.html Loads"]
    FetchProfile["Fetch /peppy/last-profile"]
    ParseMode["Parse displayMode from profile"]
    
    Start --> FetchProfile
    FetchProfile --> ParseMode
    
    ParseMode --> CheckMode{"displayMode?"}
    
    CheckMode -->|"moode"| LoadMoode["window.location = 'http://moode.local/index.php'"]
    CheckMode -->|"player"| LoadPlayer["Load player-render.html?size={playerSize}"]
    CheckMode -->|"index or webui"| LoadIndex["Load index.html?kiosk=1"]
    CheckMode -->|"peppy (default)"| LoadPeppy["Load peppy.html?kiosk=1&skin={skin}&theme={theme}"]
```

**Implementation:** [display.html:23-56]()

**Profile Structure (from `/peppy/last-profile`):**
```json
{
  "displayMode": "peppy",
  "skin": "blue-1280",
  "theme": "midnight-blue",
  "playerSize": "1280x400",
  "url": "http://10.0.0.233:8101/peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue"
}
```

**Entry Point:** `http://<host>:8101/display.html`

**When to Use:**
- moOde display integration via browser URL control
- Automatic mode switching based on configuration
- Single URL that adapts to user preferences

**Sources:** [display.html:14-56](), [src/routes/config.runtime-admin.routes.mjs:209-231]()

## UI Comparison Matrix

| Interface | Primary Device | Screen Size | Primary Use Case | Navigation Model | Key File(s) |
|-----------|---------------|-------------|------------------|------------------|-------------|
| **app.html** | Desktop/Laptop | >1200px | Administration, queue management | Tab navigation + iframes | [app.html:1-500]() |
| **index.html** | Dedicated Display | 1080p+ | Always-on visualization | Auto-refresh, touch optional | [index.html:1-212](), [scripts/index-ui.js:1-700]() |
| **peppy.html** | Dedicated Display | 480×320–1280×400 | VU meter display | Preset-driven config | [peppy.html:1-3000]() |
| **controller.html** | Mobile Phone | <520px | Navigation hub | Touch, modals, rails | [controller.html:1-400]() |
| **controller-now-playing.html** | Mobile Phone | <520px | Full-screen playback | Swipe gestures, tap | [controller-now-playing.html:1-500]() |
| **display.html** | moOde Display | Any | Smart routing | Auto-redirect | [display.html:1-60]() |
| **theme.html** | Desktop | >800px | Theme editing | Color pickers, presets | [theme.html:1-300]() |

**Sources:** [app.html:1-100](), [index.html:1-50](), [peppy.html:1-50](), [controller.html:1-50](), [controller-now-playing.html:1-100](), [display.html:1-60](), [theme.html:1-100]()

## Common UI Patterns

### API Authentication

All UIs use the `x-track-key` header for API requests. The track key is fetched once from `/config/runtime` and cached in memory.

**Implementation:**
```javascript
async function ensureRuntimeTrackKey() {
  if (runtimeTrackKeyAttempted || runtimeTrackKeyAuth) return runtimeTrackKeyAuth;
  runtimeTrackKeyAttempted = true;
  const r = await fetch(`${API_BASE}/config/runtime`, { cache: 'no-store' });
  const j = await r.json().catch(() => ({}));
  const k = String(j?.config?.trackKey || '').trim();
  if (k) runtimeTrackKeyAuth = k;
  return runtimeTrackKeyAuth;
}
```
[scripts/index-ui.js:269-279]()

**Sources:** [scripts/index-ui.js:269-279]()

### Polling Architecture

Display UIs use staggered polling intervals to balance freshness and performance:

| Endpoint | Interval | Purpose |
|----------|----------|---------|
| `/now-playing` | 2000ms | Current track state |
| `/next-up` | 8000ms | Next track preview |
| `/rating/current` | 2000ms | Track rating (when enabled) |
| `/peppy/vumeter` | ~100ms | VU meter data (Peppy only) |

**Implementation:** [scripts/index-ui.js:451-453]()

**Sources:** [scripts/index-ui.js:451-453]()

### Background Art System (index.html, controller-now-playing.html)

Double-buffer crossfade system for smooth background transitions without flashing.

**Components:**
- `#background-a` - Front buffer (visible)
- `#background-b` - Back buffer (preloading)

**Algorithm:**
1. Track change detected via `trackKey` comparison
2. Load new art into back buffer (currently invisible)
3. Wait for load event
4. Crossfade: fade out front, fade in back (800ms opacity transition)
5. Swap buffer roles for next update

**CSS:** [styles/index1080.css:75-88]()

**JavaScript State:** [scripts/index-ui.js:474-478]()

**Sources:** [styles/index1080.css:75-88](), [scripts/index-ui.js:458-478]()

### Theme System Integration

All UIs read theme tokens from CSS variables prefixed with `--theme-`. The theme editor (theme.html) updates these variables and broadcasts changes to parent/child windows via `postMessage`.

**Core Tokens:**
- `--theme-bg` - App background
- `--theme-text` - Primary text
- `--theme-tab-bg` - Inactive tabs
- `--theme-tab-active-bg` - Active tabs
- `--theme-hero-card-bg` - Card backgrounds
- `--theme-pill-border` - Stars and borders

**Storage Key:** `nowplaying.themeTokens.v1`

**Implementation:** [theme.html:130-154]()

**Sources:** [theme.html:130-154](), [app.html:24-49]()

### Responsive Design Breakpoints

| Breakpoint | Width/Height | Layout Strategy |
|------------|--------------|-----------------|
| Desktop | >1200px | Side-by-side (art + text column) |
| Tablet | 980px–1200px | Stacked with adaptive sizing |
| Mobile Portrait | <520px | Vertical grid (`phone-ui` class) |
| Mobile Landscape | <520px height | Two-column grid |

**Phone UI Detection:**
```javascript
function isPhoneUI() {
  return window.matchMedia('(max-width: 520px) and (orientation: portrait)').matches;
}
```
[scripts/index-ui.js:525-530]()

**CSS Implementation:** [controller-now-playing.html:76-140](), [styles/index1080.css:42-50]()

**Sources:** [scripts/index-ui.js:525-530](), [controller-now-playing.html:76-140](), [styles/index1080.css:42-50]()

## Navigation Flows

### Diagram: User Navigation Patterns

```mermaid
graph TD
    UserStart["User Opens Browser"]
    
    UserStart --> DeviceCheck{"Device Type"}
    
    DeviceCheck -->|"Desktop"| OpenApp["Open app.html"]
    DeviceCheck -->|"Mobile"| OpenController["Open controller.html"]
    DeviceCheck -->|"Kiosk"| OpenDisplay["Open display.html"]
    
    OpenApp --> AppHero["Hero Transport<br/>(Now-Playing + Queue)"]
    OpenApp --> AppTabs["Click Tab"]
    AppTabs --> LoadIframe["Load Child Page in Iframe"]
    LoadIframe --> ConfigPage["config.html"]
    LoadIframe --> QueueWizPage["queue-wizard.html"]
    LoadIframe --> LibHealthPage["library-health.html"]
    
    OpenController --> CtrlNowPlayingCard["Now-Playing Card"]
    CtrlNowPlayingCard -->|"Tap"| ExpandNP["controller-now-playing.html"]
    ExpandNP -->|"Swipe/Back"| OpenController
    
    OpenController --> CtrlLibrary["Library Navigation"]
    CtrlLibrary --> CtrlAlbumModal["Album Modal"]
    CtrlAlbumModal -->|"Close"| OpenController
    
    OpenDisplay --> FetchProfile["Fetch /peppy/last-profile"]
    FetchProfile --> RouterDecision{"displayMode?"}
    RouterDecision -->|"peppy"| LoadPeppy["peppy.html"]
    RouterDecision -->|"player"| LoadPlayerRender["player-render.html"]
    RouterDecision -->|"index"| LoadIndex["index.html"]
    RouterDecision -->|"moode"| LoadMoode["moOde Native UI"]
```

**Sources:** [app.html:344-383](), [controller.html:20-30](), [display.html:20-56]()

## URL Parameters Reference

### Common Parameters (All UIs)

| Parameter | Values | Purpose | Example |
|-----------|--------|---------|---------|
| `kiosk` | `1` | Hide chrome, enable auto-refresh | `?kiosk=1` |
| `display` | `1` | Alias for `kiosk=1` | `?display=1` |
| `ts` | `<timestamp>` | Cache-busting | `?ts=1234567890` |

### Peppy-Specific Parameters

| Parameter | Values | Purpose |
|-----------|--------|---------|
| `skin` | `blue-1280`, `matrix-green`, etc. | VU meter skin |
| `theme` | `midnight-blue`, `red-neon`, etc. | Color theme |
| `admin` | `1` | Show configuration controls |

**Example:** `peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue`

### Player-Specific Parameters

| Parameter | Values | Purpose |
|-----------|--------|---------|
| `size` | `1280x400`, `1024x320`, etc. | Screen profile |

**Example:** `player-render.html?kiosk=1&size=1280x400`

**Sources:** [peppy.html:409-473](), [display.html:38-55]()

## State Management

### LocalStorage Keys

| Key | Purpose | Format | Used By |
|-----|---------|--------|---------|
| `nowplaying.themeTokens.v1` | Theme tokens | JSON object | All UIs |
| `nowplaying.themePresets.v1` | Saved presets | JSON array | [theme.html:1-300]() |
| `nowplaying.ui.motionArtEnabled` | Motion art toggle | String ('0'/'1') | [scripts/index-ui.js:262-263]() |
| `peppy.presets.v1` | Peppy presets | JSON array | [peppy.html:1-500]() |
| `peppy.screenProfile` | Active profile | String | [peppy.html:458-460]() |
| `player.profile.size` | Player size | String | player-render.html |

**Sources:** [scripts/index-ui.js:262-263](), [theme.html:126-128](), [peppy.html:458-460]()

### Session State (In-Memory)

Runtime state not persisted across page reloads:

- `runtimeTrackKeyAuth` - Cached API authentication key [scripts/index-ui.js:265]()
- `motionArtCache` - Resolved motion art URLs (Map) [scripts/index-ui.js:263]()
- `lastAlbumArtKey` - Deduplication for album art fetches [scripts/index-ui.js:462]()
- `bgFront` - Active background buffer ('a' or 'b') [scripts/index-ui.js:475]()
- `currentTrackKey` - Current track identifier [scripts/index-ui.js:483]()

**Sources:** [scripts/index-ui.js:265-485]()

## Best Practices

### Choosing the Right UI

**For End Users (Playback Control):**
- Desktop → Use `app.html` hero section or open `index.html` in separate window
- Mobile → Use `controller.html` with tap-to-expand now-playing
- Dedicated Display → Use `display.html` (auto-routes to configured mode)

**For Administrators (System Configuration):**
- Desktop → Use `app.html` with tab navigation
- Mobile → Use `app.html` on tablet (functional but not optimized)

**For Audio Visualization:**
- Use `peppy.html` with appropriate skin and theme
- Configure via app.html → Displays tab → Push to moOde

**For Library Browsing:**
- Desktop → Use `queue-wizard.html` (via app.html tab)
- Mobile → Use `controller.html` Recent rails and search
- Kiosk → Use `kiosk.html` for grid-based browsing

### Performance Considerations

- **Polling Intervals:** Default 2s for `/now-playing` is optimal for Pi 3B+/4; increase for slower hardware
- **Motion Art:** Disable via `localStorage.setItem('nowplaying.ui.motionArtEnabled', '0')` if experiencing lag
- **Background Art:** Double-buffer system uses ~2× memory but prevents flashing
- **VU Meter:** PeppyMeter integration adds ~100ms latency; use lower sensitivity on slow networks

**Sources:** [scripts/index-ui.js:451-453](), [scripts/index-ui.js:262-289]()

# Main Dashboard (app.html)




## Purpose and Scope

The Main Dashboard (`app.html`) is the primary desktop interface for the now-playing system. It serves as a container shell that provides persistent controls and embeds specialized admin/management tools via iframe navigation. The dashboard combines a sticky hero transport section displaying current playback state with a tabbed interface for accessing configuration, diagnostics, library management, and other subsystems.

This page documents the shell architecture, hero transport section, tab navigation, and queue management features. For the individual tools accessible via tabs, see [Configuration Basics](#1.3), [Queue Wizard Interface](#3.1), [Library Health System](#4.1), [Podcast Management](#4.4), and [Theme System](#7.1). For display-optimized interfaces, see [Display Pages](#2.2) and [Peppy Bridge Display](#2.3).

---

## Architecture Overview

### Shell Design Pattern

The dashboard implements a **persistent shell + iframe content** pattern:

```mermaid
graph TB
    Browser["Browser Window"]
    Shell["app.html<br/>Shell Container"]
    HeroRail["Hero Rail<br/>(Sticky)"]
    HeroTransport["Hero Transport<br/>Now Playing + Controls"]
    QueueCard["Queue Card<br/>Expandable"]
    TabBar["Tab Navigation Bar"]
    StatusPills["Status Pills<br/>API/Alexa/Peppy/moOde"]
    IFrame["#appFrame<br/>iframe Element"]
    
    Browser --> Shell
    Shell --> HeroRail
    HeroRail --> HeroTransport
    HeroRail --> QueueCard
    Shell --> TabBar
    TabBar --> StatusPills
    Shell --> IFrame
    
    IFrame -.->|loads| ConfigPage["config.html"]
    IFrame -.->|loads| QueueWiz["queue-wizard.html"]
    IFrame -.->|loads| LibHealth["library-health.html"]
    IFrame -.->|loads| OtherPages["diagnostics.html<br/>alexa.html<br/>radio.html<br/>podcasts.html<br/>theme.html"]
```

**Sources:** [app.html:1-409]()

The shell remains constant while navigation changes only the iframe content. This provides:
- Persistent playback controls
- Continuous now-playing updates
- Consistent status monitoring
- Unified queue access

### URL Routing

Navigation uses query parameter routing:

| URL Pattern | Loaded Page | Tab Highlight |
|-------------|-------------|---------------|
| `app.html?page=config.html` | config.html in iframe | Config tab active |
| `app.html?page=queue-wizard.html` | queue-wizard.html in iframe | Queue Wizard tab active |
| `app.html?page=library-health.html` | library-health.html in iframe | Library tab active |
| `app.html` (no page param) | about:blank or last visited | No tab active |

**Sources:** [app.html:399-409](), [app.html:410-510]()

The routing logic in the shell script validates page names against a whitelist:

```javascript
const VALID = new Set(['config.html','diagnostics.html','alexa.html',
  'library-health.html','queue-wizard.html','radio.html','podcasts.html',
  'youtube.html','peppy.html','player.html','mobile.html','displays.html',
  'controller-kiosk.html','kiosk.html','kiosk-designer.html','theme.html']);
```

**Sources:** [app.html:399]()

### Standalone Redirect Pattern

Pages loaded directly (not in iframe) auto-redirect to the shell:

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Page as "config.html"
    participant Shell as "app.html"
    
    User->>Browser: Navigate to config.html
    Browser->>Page: Load config.html
    Page->>Page: Detect window.top === window.self
    Page->>Shell: location.replace('app.html?page=config.html')
    Shell->>Browser: Render shell with config.html in iframe
```

This redirect logic appears in every embeddable page's `<head>`:

**Sources:** [radio.html:6-22](), [alexa.html:6-22](), [theme.html:1-80]()

---

## Hero Transport Section

### Component Structure

The hero transport section displays now-playing information and playback controls:

```mermaid
graph LR
    HeroTransport["#heroTransport.heroTransport"]
    HeroArt["Album Art<br/>img or video"]
    HeroMain[".heroMain"]
    NPSection[".np"]
    TxtDiv[".txt<br/>Artist • Title"]
    Rating[".heroRating<br/>5-star buttons"]
    Controls[".heroTransportControls<br/>prev/play/next/shuffle/repeat"]
    ProgressBar[".progress-bar-wrapper<br/>seekable progress"]
    
    HeroTransport --> HeroArt
    HeroTransport --> HeroMain
    HeroMain --> NPSection
    NPSection --> TxtDiv
    NPSection --> Rating
    NPSection --> Controls
    NPSection --> ProgressBar
```

**Sources:** [app.html:299-301](), [scripts/hero-transport.js:298-456]()

### Data Flow

The hero transport polls `/now-playing` every 2 seconds and dynamically renders the UI:

```mermaid
sequenceDiagram
    participant Timer
    participant HeroJS as "hero-transport.js"
    participant API as "API :3101"
    participant DOM
    
    Timer->>HeroJS: setInterval (2000ms)
    HeroJS->>API: GET /now-playing
    API-->>HeroJS: {artist, title, album, file, elapsed, duration, ...}
    HeroJS->>HeroJS: render(el, queueData, nowPlayingData)
    HeroJS->>DOM: Update innerHTML
    HeroJS->>DOM: applyHeroArtBackground()
    HeroJS->>DOM: updateHeroDynamic() for play/pause state
```

**Sources:** [scripts/hero-transport.js:1-127](), [scripts/hero-transport.js:298-456]()

### Album Art Rendering

The hero section supports both static images and motion art (H.264 video):

| Condition | Rendered Element |
|-----------|------------------|
| Motion art available (`_motionMp4` present) | `<video class="heroArtVid">` with fallback `<img class="heroArtFallback">` |
| Static art only | `<img>` element |
| Apple Music URL available | Wrapped in `<a class="heroArtLink">` |
| Album clickable (library track) | `data-hero-open-album` attribute triggers modal |

**Sources:** [scripts/hero-transport.js:425-432]()

Motion art resolution happens via `resolveMotionMp4()` which queries the animated art cache:

**Sources:** [scripts/hero-transport.js:212-258]()

### Transport Controls

The control buttons invoke the diagnostics playback API:

```mermaid
graph LR
    CtrlBtn[".tbtn Button"]
    DataAttr["data-a attribute<br/>play/pause/next/prev/shuffle/repeat"]
    Handler["Event Handler"]
    PlaybackAPI["POST /config/diagnostics/playback"]
    
    CtrlBtn --> DataAttr
    CtrlBtn --> Handler
    Handler --> PlaybackAPI
    PlaybackAPI -.->|mpc command| MPD
```

**Sources:** [scripts/hero-transport.js:105-114]()

The `playback()` function sends actions to the backend:

```javascript
async function playback(action, key, payload = {}) {
  const r = await fetch(`${apiBase}/config/diagnostics/playback`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 
               ...(key ? { 'x-track-key': key } : {}) },
    body: JSON.stringify({ action, ...(payload || {}) }),
  });
  // ...
}
```

**Sources:** [scripts/hero-transport.js:105-114]()

---

## Tab Navigation System

### Tab Bar Layout

The tab navigation bar is positioned directly above the iframe:

```mermaid
graph TB
    ViewWrap[".viewWrap"]
    HeroRailTop[".heroRailTop"]
    HeroTopBar[".heroTopBar"]
    AppTabs["#appTabs.topTabs"]
    StatusInline[".statusInline"]
    IFrame["#appFrame<br/>iframe"]
    
    ViewWrap --> HeroRailTop
    ViewWrap --> IFrame
    HeroRailTop --> HeroTopBar
    HeroTopBar --> AppTabs
    HeroTopBar --> StatusInline
```

**Sources:** [app.html:344-384]()

### Tab Definitions

Tabs are defined as anchor elements with `data-page` attributes:

```html
<nav class="topTabs" aria-label="Main pages" id="appTabs">
  <a href="?page=config.html" data-page="config.html">Config</a>
  <a href="?page=diagnostics.html" data-page="diagnostics.html">Diagnostics</a>
  <a href="?page=alexa.html" data-page="alexa.html">Alexa</a>
  <a href="?page=library-health.html" data-page="library-health.html">Library</a>
  <a href="?page=queue-wizard.html" data-page="queue-wizard.html">Queue Wizard</a>
  <a href="?page=radio.html" data-page="radio.html">Radio</a>
  <a href="?page=podcasts.html" data-page="podcasts.html">Podcasts</a>
  <a href="?page=youtube.html" data-page="youtube.html">YouTube</a>
  <a href="?page=displays.html" data-page="displays.html">Displays</a>
  <a href="?page=theme.html" data-page="theme.html">Theme</a>
</nav>
```

**Sources:** [app.html:347-358]()

### Active Tab Highlighting

The shell script synchronizes tab highlighting with iframe URL:

```mermaid
sequenceDiagram
    participant User
    participant TabLink as "Tab <a> Element"
    participant ShellJS as "app.html Script"
    participant IFrame as "#appFrame"
    
    User->>TabLink: Click tab
    TabLink->>ShellJS: Navigate ?page=X
    ShellJS->>ShellJS: Parse query param
    ShellJS->>IFrame: Set src to X
    ShellJS->>TabLink: Add .active class
    ShellJS->>TabLink: Set aria-current="page"
```

**Sources:** [app.html:410-550]()

The synchronization logic:

```javascript
function syncActiveTab() {
  const p = shellUrl.searchParams.get('page') || '';
  tabs.forEach(t => {
    const match = (t.dataset.page === p);
    t.classList.toggle('active', match);
    if (match) t.setAttribute('aria-current', 'page');
    else t.removeAttribute('aria-current');
  });
}
```

**Sources:** [app.html:410-550]()

---

## Status Pills

### Pill Inventory

The dashboard displays system health via status pills:

| Pill ID | Title | Purpose |
|---------|-------|---------|
| `#apiPill` | Active API endpoint | Shows API connection status and host |
| `#webPill` | Active web UI endpoint | Shows web server status |
| `#alexaPill` | Alexa public domain health | Indicates Alexa skill reachability |
| `#peppyPill` | moOde display mode | Shows active display mode (peppy/player/moOde) |
| `#peppyAlsaPill` | PeppyALSA driver status | PeppyMeter ALSA driver state |
| `#moodePill` | Restart moOde | moOde host connectivity |
| `#notifyPill` | Pushover track notifications | Track notification toggle |
| `#scrobblePill` | mpdscribble scrobble service | Scrobbling service status |

**Sources:** [app.html:366-375]()

### Pill States

Pills use CSS classes to indicate state:

```css
.pill { /* base styles */ }
.pill.busy { cursor: progress; opacity: .92; }
.pill.busy .miniSpin { display: inline-block; } /* loading spinner */
```

**Sources:** [app.html:69-72]()

### Pill Update Mechanism

Pills are updated by JavaScript that polls configuration endpoints:

```mermaid
graph TB
    Timer["Polling Timer<br/>Varies by pill"]
    PillJS["Pill Update Logic"]
    ConfigAPI["GET /config/runtime"]
    StatusAPI["GET /config/services/mpdscribble/status"]
    AlexaCheck["POST /config/alexa/check-domain"]
    DOM["Update pill .hint text<br/>Add/remove .busy class"]
    
    Timer --> PillJS
    PillJS --> ConfigAPI
    PillJS --> StatusAPI
    PillJS --> AlexaCheck
    PillJS --> DOM
```

The shell loads runtime configuration to populate pill states:

**Sources:** [app.html:550-900]()

Pills can be clickable (e.g., `#moodePill` triggers moOde restart, `#scrobblePill` toggles scrobbling):

**Sources:** [app.html:366-375](), [src/routes/config.runtime-admin.routes.mjs:367-413]()

---

## Queue Management Card

### Queue Card Structure

The queue card is an expandable section below the hero transport:

```mermaid
graph TB
    QueueCard["#heroQueueCard.heroQueueCard"]
    QueueHead[".heroQueueHead"]
    QueueTitle["Title + Checkboxes"]
    QueueActions["#heroQueueActionsHead<br/>Buttons"]
    QueueNextUp["#heroQueueNextUp<br/>Next track preview"]
    QueueWrap["#heroQueueWrap<br/>Track list"]
    BusyOverlay["#heroQueueBusyOverlay<br/>Loading state"]
    
    QueueCard --> QueueHead
    QueueCard --> QueueNextUp
    QueueCard --> QueueWrap
    QueueCard --> BusyOverlay
    QueueHead --> QueueTitle
    QueueHead --> QueueActions
```

**Sources:** [app.html:302-341]()

### Queue Controls

The queue head provides multiple controls:

| Control ID | Function |
|------------|----------|
| `#heroQueueArrowKeys` | Checkbox to enable keyboard arrow key navigation |
| `#heroQueueConsume` | Checkbox to enable consume mode |
| `#heroQueueMinRating` | Filter queue by minimum rating |
| `#heroQueueApplyFilter` | Apply rating filter to queue |
| `#heroQueueClear` | Clear entire queue |
| `#heroQueueCrop` | Remove played tracks from queue |
| `#heroQueueSavePlaylist` | Save current queue as playlist |
| `#heroQueueToggle` | Collapse/expand queue card |

**Sources:** [app.html:303-334]()

### Queue Track Rendering

Each queue track is rendered with metadata and controls:

```html
<div class="heroQueueRow">
  <img src="[thumbUrl]" style="width:34px;height:34px;border-radius:7px;" />
  <div class="heroQueueMeta">[artist] • [title]</div>
  <div class="heroQueueStarsCtl">
    <button class="heroQueueStarBtn [on|off]">★</button>
    <!-- ... repeat for 5 stars -->
  </div>
  <button class="heroQueueFavBtn [on|off]">♥</button>
  <div class="heroQueueActions">
    <button data-action="play">▶</button>
    <button data-action="remove">✕</button>
  </div>
</div>
```

**Sources:** [app.html:99-124](), [scripts/hero-transport.js:550-900]()

### Album Modal Integration

Clicking an album name in the queue opens a modal with track listing:

```mermaid
sequenceDiagram
    participant User
    participant QueueRow as ".heroQueueRow"
    participant Modal as "#queueAlbumModal"
    participant API as "GET /library/album-tracks"
    participant ModalBody as "#queueAlbumBody"
    
    User->>QueueRow: Click album name
    QueueRow->>Modal: Open modal
    QueueRow->>API: Fetch album tracks
    API-->>ModalBody: Render track list
    ModalBody->>User: Display tracks with Play/Queue buttons
```

**Sources:** [app.html:386-394](), [scripts/hero-transport.js:900-1200]()

---

## Iframe Communication

### PostMessage Bridge

The shell communicates with embedded pages using `window.postMessage`:

```mermaid
sequenceDiagram
    participant Shell as "app.html (parent)"
    participant IFrame as "Embedded Page (child)"
    
    Shell->>IFrame: postMessage({type: 'themeUpdate', theme: {...}})
    IFrame->>IFrame: Apply theme tokens to CSS variables
    IFrame-->>Shell: postMessage({type: 'themeApplied'})
    
    IFrame->>Shell: postMessage({type: 'requestTheme'})
    Shell-->>IFrame: postMessage({type: 'themeUpdate', ...})
```

This enables:
- **Theme synchronization**: Shell pushes theme changes to iframe
- **Height adjustment**: Embedded pages can request shell resize
- **Action delegation**: Pages can trigger shell-level actions (e.g., "push to moOde")

**Sources:** [app.html:550-900]()

### Theme Bridge Implementation

The shell listens for theme requests and broadcasts updates:

```javascript
window.addEventListener('message', (e) => {
  if (!e.data || typeof e.data !== 'object') return;
  
  if (e.data.type === 'requestTheme') {
    // Send current theme to iframe
    const theme = getCurrentThemeTokens();
    frame.contentWindow.postMessage({
      type: 'themeUpdate',
      theme: theme
    }, '*');
  }
  
  if (e.data.type === 'themeChanged') {
    // Iframe notified of user theme change, propagate to other iframes
    applyThemeToShell(e.data.theme);
  }
});
```

**Sources:** [app.html:550-900]()

### Peppy Action Delegation

When the Peppy page is loaded in the iframe, it sends display control actions to the shell:

```mermaid
graph LR
    PeppyPage["peppy.html in iframe"]
    ShellJS["app.html script"]
    PushBtn["#pushPeppyBtn in shell"]
    API["POST /config/runtime/push-to-moode"]
    
    PeppyPage -->|postMessage| ShellJS
    ShellJS -->|Show/hide| PushBtn
    PushBtn -->|Click| API
    API -.->|SSH command| MoodeHost
```

**Sources:** [app.html:359-365](), [peppy.html:258-278]()

---

## Theme Integration

### CSS Variable System

The shell defines a complete set of theme tokens as CSS custom properties:

| Token | Default | Purpose |
|-------|---------|---------|
| `--theme-bg` | `#0c1526` | App background |
| `--theme-text` | `#e7eefc` | Primary text |
| `--theme-text-secondary` | `#9fb1d9` | Secondary text |
| `--theme-rail-bg` | `#0b1426` | Surface tint |
| `--theme-tab-bg` | `#0f1a31` | Inactive tab background |
| `--theme-tab-active-bg` | `#3357d6` | Active tab background |
| `--theme-hero-card-bg` | `#0a122273` | Card background |
| `--theme-pill-border` | `#94a3b873` | Star rating color |

**Sources:** [app.html:24-49]()

### Live Theme Updates

Theme changes from `theme.html` propagate immediately:

```mermaid
sequenceDiagram
    participant User
    participant ThemePage as "theme.html"
    participant Shell as "app.html"
    participant DOM
    
    User->>ThemePage: Change color in picker
    ThemePage->>Shell: postMessage({type: 'themeChanged', theme: {...}})
    Shell->>DOM: document.documentElement.style.setProperty('--theme-bg', value)
    Shell->>ThemePage: postMessage({type: 'themeUpdate', ...})
    ThemePage->>ThemePage: Sync picker state
```

The shell applies theme tokens to the document root:

```javascript
function applyThemeToShell(tokens) {
  const root = document.documentElement.style;
  Object.entries(tokens).forEach(([key, value]) => {
    root.setProperty(key, value);
  });
}
```

**Sources:** [app.html:214-280](), [theme.html:1-500]()

### Theme Storage

Theme preferences persist to `localStorage` under the key `nowplaying.themeTokens.v1`:

**Sources:** [theme.html:126-130]()

The shell reads this on load to restore the user's theme:

**Sources:** [app.html:550-900]()

---

## Responsive Behavior

### Desktop Layout

At full width (`min-width: 1201px`), the hero transport uses a horizontal layout with album art on the left and controls on the right:

**Sources:** [styles/hero.css:7-14]()

### Tablet Layout

At medium widths (`max-width: 980px`), the hero switches to a grid layout with art and controls stacked:

**Sources:** [styles/hero.css:17-39]()

### Mobile Layout

At narrow widths (`max-width: 700px`), controls are further compacted:

```css
.heroTransport {
  grid-template-columns: 92px minmax(0,1fr);
  gap: 18px;
}
.heroTransport .tbtn { width: 40px; height: 40px; }
.heroTransport .tbtn.tbtnBig { width: 40px; height: 40px; }
```

**Sources:** [styles/hero.css:42-62]()

### Shell Responsiveness

The shell's `.viewWrap` container uses a max-width constraint:

```css
.viewWrap {
  max-width: var(--app-shell-max);
  width: min(var(--app-shell-max), calc(100% - 12px));
  margin: 0 auto;
}
```

**Sources:** [app.html:52-53]()

---

## Key Code Entities

### HTML Elements

| Element ID | Purpose |
|------------|---------|
| `#heroTransport` | Now-playing display container |
| `#heroQueueCard` | Queue management card |
| `#appFrame` | Iframe for embedded pages |
| `#appTabs` | Tab navigation container |
| `#apiPill`, `#webPill`, etc. | Status indicator pills |
| `#heroQueueToggle` | Queue expand/collapse button |
| `#quickThemeSelect` | Quick theme preset dropdown |

**Sources:** [app.html:283-384]()

### JavaScript Functions

| Function | File | Purpose |
|----------|------|---------|
| `playback(action, key, payload)` | scripts/hero-transport.js | Send playback commands |
| `loadNowPlaying(key)` | scripts/hero-transport.js | Fetch current track data |
| `loadQueueState(key)` | scripts/hero-transport.js | Fetch queue snapshot |
| `render(el, q, np)` | scripts/hero-transport.js | Render hero transport HTML |
| `updateHeroDynamic(el, q, np)` | scripts/hero-transport.js | Update dynamic state only |
| `syncActiveTab()` | app.html | Highlight active tab |
| `applyThemeToShell(tokens)` | app.html | Apply CSS variables |

**Sources:** [scripts/hero-transport.js:105-456](), [app.html:410-900]()

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/now-playing` | GET | Current track metadata |
| `/config/diagnostics/playback` | POST | Transport control actions |
| `/config/diagnostics/queue` | GET | Queue snapshot |
| `/config/runtime` | GET | Runtime configuration |
| `/config/services/mpdscribble/status` | GET | Scrobble service health |
| `/config/alexa/check-domain` | POST | Alexa domain reachability |
| `/peppy/last-profile` | GET/POST | Peppy display profile |

**Sources:** [scripts/hero-transport.js:98-127](), [src/routes/config.runtime-admin.routes.mjs:199-278]()

---

**Sources:** [app.html:1-900](), [scripts/hero-transport.js:1-1500](), [styles/hero.css:1-62](), [src/routes/config.runtime-admin.routes.mjs:1-500](), [peppy.html:1-400](), [radio.html:1-100](), [alexa.html:1-100](), [theme.html:1-200](), [display.html:1-60]()