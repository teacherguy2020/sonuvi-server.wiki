## Purpose and Scope

This document covers the radio station management system in the now-playing codebase, including:

- The **radio.html** interface for browsing and adding stations
- Integration with **Radio Browser** global directory
- **Favorites management** with heart icons and quick-access drawer
- **Metadata holdback system** for stabilizing rapidly-changing stream metadata
- Station logo resolution and caching
- Integration with the moOde radio catalog

For information about how radio streams are displayed during playback, see [Now Playing Display](#5.1). For podcast management (which shares similar UI patterns), see [Podcast Management](#4.4).

---

## Radio Stations Interface Overview

The radio stations system provides two primary interfaces for station management:

1. **Radio.html** - A full-featured station browser and manager
2. **Hero Favorites Drawer** - A quick-access side panel for favorite stations

The radio.html page supports three main workflows:

| Workflow | Description | Primary Use Case |
|----------|-------------|------------------|
| **Global Directory Search** | Browse Radio Browser API with filters | Discovering new stations worldwide |
| **Manual Stream Addition** | Add custom stream URLs with optional metadata | Adding unlisted or private streams |
| **Catalog Management** | Filter and organize moOde's existing stations | Managing your station library |

Sources: [radio.html:1-202]()

---

## Radio Browser Integration

The system integrates with the Radio Browser API (api.radio-browser.info) to provide access to a global directory of internet radio stations.

### Search and Filter Parameters

```mermaid
graph LR
    UI["radio.html Search Form"]
    
    UI --> Name["rbSearch<br/>Station name filter"]
    UI --> Country["rbCountry<br/>Country code (US, GB)"]
    UI --> Tag["rbTag<br/>Genre/tag filter"]
    UI --> Codec["rbCodec<br/>Audio codec (mp3, aac)"]
    UI --> HQ["rbHqOnly<br/>High quality filter"]
    UI --> Exclude["rbExcludeExisting<br/>Omit moOde stations"]
    
    Name --> API["Radio Browser API<br/>/json/stations/search"]
    Country --> API
    Tag --> API
    Codec --> API
    HQ --> API
    Exclude --> API
    
    API --> Results["Station results with<br/>name, url, codec, bitrate,<br/>country, tags, favicon"]
```

Sources: [radio.html:140-147]()

### Manual Stream Addition

The interface also supports adding arbitrary stream URLs with automatic or manual metadata:

```mermaid
graph TB
    Input["rbManualUrl input<br/>Stream URL"]
    Logo["rbManualLogo<br/>Logo preview"]
    Name["rbManualName<br/>Optional name override"]
    
    Input --> Preview["rbManualPreview button<br/>▶ Preview stream"]
    Input --> Add["rbManualAdd button<br/>＋ Add to moOde"]
    Input --> AddFav["rbManualAddFav button<br/>♥ Add as favorite"]
    
    Preview --> AutoDetect["Auto-detect metadata<br/>from stream headers"]
    AutoDetect --> Logo
    
    Add --> QueueAPI["/config/queue-wizard/apply"]
    AddFav --> FavAPI["/config/queue-wizard/radio-favorite"]
```

Sources: [radio.html:149-161]()

---

## Station Display and Clustering

Stations are displayed in collapsible clusters organized by genre or station group. Each cluster supports expand/collapse functionality for better organization.

### Station Card Structure

```mermaid
graph LR
    Card["stationCard div"]
    
    Card --> Logo["logo img<br/>44x44px station logo"]
    Card --> Info["Station info div"]
    Card --> Controls["stationControls div"]
    
    Info --> Name["stationName<br/>Display name"]
    Info --> Meta["stationMeta<br/>Genre, bitrate, codec"]
    
    Controls --> Heart["heartBtn<br/>♥ Favorite toggle"]
    Controls --> Add["stationAction<br/>＋ Add to queue"]
    Controls --> Preview["stationAction<br/>▶ Preview"]
```

The station card UI includes visual feedback for active stations and loading states:

| CSS Class | Purpose | Visual Effect |
|-----------|---------|---------------|
| `.stationCard.isActive` | Currently playing station | Green border with glow |
| `.stationAction.isOn` | Active action button | Green color with shadow |
| `.stationAction .spin` | Loading indicator | Rotating spinner icon |
| `.heartBtn.on` | Favorited station | Red heart color (#ef4444) |

Sources: [radio.html:70-101]()

---

## Metadata Holdback System

Radio streams often broadcast rapidly-changing metadata (especially classical stations with movement-by-movement updates). The holdback system prevents metadata thrashing by stabilizing updates.

### Holdback Architecture

```mermaid
stateDiagram-v2
    [*] --> Init
    Init --> Stable: Initial metadata
    Stable --> PendingNew: New metadata arrives
    PendingNew --> Stable: Holdback timeout reached
    PendingNew --> PendingNew: Same pending metadata
    PendingNew --> Stable: Elapsed time reset detected
    Stable --> Stable: Same metadata repeated
```

### Holdback Policy Implementation

The system applies different holdback durations based on station type:

```mermaid
graph TB
    Station["Radio Station<br/>stationName + stationKey"]
    
    Station --> Policy["radioHoldbackPolicy()<br/>moode-nowplaying-api.mjs:59-69"]
    
    Policy --> Check["Pattern matching on<br/>station name/key"]
    
    Check -->|"wfmt, classical,<br/>king fm, kusc, kdfc,<br/>bbc radio 3"| Strict["STRICT mode<br/>RADIO_META_HOLDBACK_MS<br/>default: 6000ms"]
    
    Check -->|"Other stations"| Normal["NORMAL mode<br/>RADIO_META_HOLDBACK_MS_NORMAL<br/>default: 1500ms"]
    
    Strict --> Apply["applyRadioMetadataHoldback()"]
    Normal --> Apply
```

Sources: [moode-nowplaying-api.mjs:59-69]()

### Holdback State Machine

The holdback system maintains per-station state in `radioMetaHoldbackState` Map:

| State Field | Type | Purpose |
|-------------|------|---------|
| `stableSig` | string | Lowercase signature of stable metadata |
| `stable` | object | Current stable metadata with timestamp |
| `pendingSig` | string | Signature of pending (unconfirmed) metadata |
| `pending` | object | Pending metadata with first/last seen timestamps |
| `lastElapsedSec` | number | Previous elapsed time (for reset detection) |

The signature format is: `${artist}||${title}||${album}||${radioPerformers}`.

**Promotion Conditions** (when pending metadata becomes stable):

1. **Elapsed Time Reset**: Previous elapsed > 0 and current elapsed causes delta >= `RADIO_META_NEW_STREAM_RESET_DELTA_S` (default 3s)
2. **Holdback Timeout**: Pending metadata age >= holdback duration (1500ms or 6000ms)

Sources: [moode-nowplaying-api.mjs:71-158]()

### Metadata Evaluation Logging

The system optionally logs all metadata changes for analysis:

```mermaid
graph LR
    Metadata["Radio metadata update"]
    
    Metadata --> Check["appendRadioMetaEval()<br/>moode-nowplaying-api.mjs:160-175"]
    
    Check --> KeyCheck["Check key:<br/>station||artist||title"]
    
    KeyCheck -->|"Different or<br/>interval elapsed"| Log["Append to<br/>RADIO_META_EVAL_LOG<br/>data/radio-metadata-eval.jsonl"]
    
    KeyCheck -->|"Same key within<br/>RADIO_META_EVAL_MIN_INTERVAL_MS<br/>(default 45s)"| Skip["Skip duplicate"]
```

Each log entry includes: timestamp, station name, raw metadata, applied metadata, holdback status.

Sources: [moode-nowplaying-api.mjs:160-175]()

---

## Station Logo Resolution

The system implements a multi-tier logo resolution strategy with caching to minimize external requests.

### Logo Resolution Flow

```mermaid
graph TB
    Request["Art request for radio station"]
    
    Request --> Cache["Check radioLogoCacheDirUrl<br/>var/radio-logo-cache/<br/>safeLogoKey(name).jpg"]
    
    Cache -->|"Cache hit"| Serve["Return cached logo"]
    
    Cache -->|"Cache miss"| Alias["Check radio-logo-aliases.json<br/>loadRadioLogoAliases()"]
    
    Alias -->|"Alias found"| UseAlias["Use aliased station name"]
    Alias -->|"No alias"| Direct["Use station name as-is"]
    
    UseAlias --> Fetch["Fetch from external source"]
    Direct --> Fetch
    
    Fetch --> Save["writeCachedRadioLogo()<br/>Save to cache"]
    Save --> Serve
```

Sources: [src/routes/config.diagnostics.routes.mjs:41-67](), [src/routes/config.diagnostics.routes.mjs:108-117]()

### Safe Key Generation

Logo cache keys are sanitized to prevent filesystem issues:

```javascript
// safeLogoKey() implementation pattern
function safeLogoKey(name) {
  return String(name || '')
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9._-]+/g, '_')
    .replace(/^_+|_+$/g, '')
    .slice(0, 120);
}
```

This ensures cache filenames are:
- Lowercase for case-insensitive filesystems
- Limited to alphanumeric + `.` `_` `-`
- Max 120 characters to avoid path length limits

Sources: [src/routes/config.diagnostics.routes.mjs:43-45]()

---

## moOde Radio Catalog Integration

The system integrates with moOde's native radio station catalog stored in SQLite.

### Catalog Loading Architecture

```mermaid
graph TB
    Load["loadRadioCatalogMap()<br/>config.diagnostics.routes.mjs:125-160"]
    
    Load --> Cache["Check cache<br/>radioCatalogCacheTs<br/>5 minute TTL"]
    
    Cache -->|"Fresh"| Return["Return cached<br/>radioMetaByStation Map"]
    
    Cache -->|"Stale"| SSH["SSH to moOde host<br/>MOODE_SSH_USER@MOODE_SSH_HOST"]
    
    SSH --> SQL["Execute SQL:<br/>select station,name,genre,type<br/>from cfg_radio"]
    
    SQL --> Parse["Parse tab-delimited output"]
    
    Parse --> BuildMap["Build Map with keys:<br/>1. Full station URL<br/>2. stationKey(url)<br/>3. host:hostname"]
    
    BuildMap --> Return
```

**Map Key Strategies**:

1. **Full URL**: Exact match for direct lookups
2. **Station Key**: Normalized URL without query params/trailing slashes via `stationKey()` function
3. **Host-based**: Single-entry hosts get `host:hostname` key for fallback matching

Sources: [src/routes/config.diagnostics.routes.mjs:125-160]()

### Station Key Normalization

The `stationKey()` function creates stable identifiers for stations:

```mermaid
graph LR
    URL["Raw station URL"]
    
    URL --> Parse["Parse as URL object"]
    
    Parse --> Extract["Extract:<br/>hostname + port + pathname"]
    
    Extract --> Normalize["Remove trailing slashes<br/>Convert to lowercase"]
    
    Normalize --> Key["Station key<br/>example: example.com:8000/stream"]
```

This normalization ensures that URLs with different query parameters or trailing slashes are treated as the same station.

Sources: [src/routes/config.diagnostics.routes.mjs:69-79]()

---

## Queue Integration

Stations can be sent to the moOde queue through multiple pathways.

### Queue Application Modes

```mermaid
graph TB
    RadioUI["radio.html interface"]
    
    RadioUI --> Mode{Queue mode}
    
    Mode -->|"Replace"| Replace["Clear queue first<br/>Add station(s)<br/>Start playback"]
    
    Mode -->|"Append"| Append["Add to end of queue<br/>Keep current playback"]
    
    Mode -->|"Crop"| Crop["Remove all except<br/>current track<br/>Add station(s)"]
    
    Replace --> API["/config/queue-wizard/apply"]
    Append --> API
    Crop --> API
    
    API --> ForceRandom["forceRandomOff: true<br/>Disable shuffle for<br/>predictable station order"]
```

The system automatically disables random mode when sending stations to ensure they play in the selected order.

Sources: [radio.html:183-186]()

### iHeart Radio Metadata Cleanup

The system includes special handling for iHeart Radio streams which embed metadata in non-standard formats:

```mermaid
graph LR
    Raw["Raw metadata from<br/>iHeart stream"]
    
    Raw --> Detect["cleanIheartQueueMeta()<br/>config.diagnostics.routes.mjs:8-29"]
    
    Detect --> Parse["Extract patterns:<br/>TPID=, text=, title=,<br/>amgArtworkURL="]
    
    Parse --> Clean["Return:<br/>cleanArtist<br/>cleanTitle<br/>artUrl"]
```

This cleanup removes technical metadata fields and extracts human-readable artist/title information plus artwork URLs.

Sources: [src/routes/config.diagnostics.routes.mjs:8-29]()

---

## Hero Transport Favorites Drawer

A persistent favorites drawer provides quick access to favorite stations from any page displaying the hero transport.

### Drawer Architecture

```mermaid
graph TB
    Host["heroTransport div"]
    
    Host --> Wrap["heroRadioDrawerWrap<br/>Absolute positioned wrapper"]
    
    Wrap --> Tab["heroFavTab button<br/>♥ Favorites<br/>Vertical text"]
    Wrap --> Drawer["heroRadioDrawer aside<br/>Slide-out panel"]
    
    Drawer --> Grid["3x3 grid of tiles"]
    
    Grid --> Tile1["tile div<br/>Station logo + spinner"]
    Grid --> Tile2["tile div<br/>Station logo + spinner"]
    Grid --> TileN["tile div<br/>Station logo + spinner"]
    
    Tab -->|"Click"| Toggle["setHeroDrawerOpen()<br/>Toggle open/closed state"]
    Tile1 -->|"Click"| Send["sendStationToQueue()<br/>Load station"]
```

Sources: [scripts/hero-transport.js:619-685]()

### Drawer State Management

```mermaid
stateDiagram-v2
    [*] --> Hidden: Initial (not sized)
    Hidden --> Closed: heroDrawerSizedReady = true
    Closed --> Open: User clicks tab
    Open --> Closed: User clicks tab
    
    note right of Hidden
        opacity: 0
        visibility: hidden
        Handle visible but
        panel hidden until sizing
    end note
    
    note right of Closed
        transform: translateX(0)
        Drawer off-screen
    end note
    
    note right of Open
        transform: translateX(-168px)
        Drawer visible with
        3x3 favorite grid
    end note
```

The drawer state persists in localStorage via `HERO_FAV_DRAWER_OPEN_KEY` ('nowplaying.heroFavDrawerOpen.v1').

Sources: [scripts/hero-transport.js:542-617]()

### Favorites List Management

Favorites are loaded from the backend and cached for quick drawer rendering:

```mermaid
graph TB
    Load["loadRadioFavoritesList()<br/>hero-transport.js:687-710"]
    
    Load --> API["GET /config/queue-wizard/radio-favorites"]
    
    API --> Parse["Parse favorites array:<br/>file, name, logo, genre"]
    
    Parse --> Cache["Store in heroFavoriteList<br/>Save to localStorage<br/>HERO_FAV_LIST_KEY"]
    
    Cache --> Render["renderRadioDrawerGrid()<br/>Populate 3x3 tile grid"]
    
    Render --> Tiles["Each tile shows:<br/>- Station logo<br/>- Live indicator (green border)<br/>- Loading spinner when active"]
```

**Tile States**:

| CSS Class | Visual Effect | Trigger |
|-----------|---------------|---------|
| `.tile.isLive` | Green border (2px) + glow | Station is currently playing |
| `.tile.isLoading` | Spinning icon top-right | Station is being loaded |
| `.tile:hover` | Blue border + box-shadow | Mouse hover |

Sources: [scripts/hero-transport.js:687-710]()

### Live Station Tracking

The drawer tracks which station is actively playing to highlight it:

```javascript
// Live station state variables (hero-transport.js)
let pendingLiveStationKey = '';        // Station being loaded
let pendingLiveStationUntilMs = 0;     // Loading timeout
let stickyLiveStationKey = '';          // Currently playing station
let loadingStationKey = '';             // Station with spinner
let loadingStationUntilMs = 0;         // Spinner timeout
```

When a user clicks a favorite tile, the system:
1. Sets `loadingStationKey` to show spinner
2. Calls `sendStationToQueue()` with `playNow: true`
3. Updates `stickyLiveStationKey` on success
4. Applies `.isLive` class to highlight the active tile

Sources: [scripts/hero-transport.js:573-577]()

---

## Configuration and Environment Variables

The radio system supports extensive configuration through environment variables:

### Metadata Holdback Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `RADIO_META_HOLDBACK_ENABLED` | `1` | Enable/disable holdback system |
| `RADIO_META_HOLDBACK_MS` | `6000` | Strict mode holdback duration (ms) |
| `RADIO_META_HOLDBACK_MS_NORMAL` | `1500` | Normal mode holdback duration (ms) |
| `RADIO_META_NEW_STREAM_RESET_DELTA_S` | `3` | Elapsed time delta for stream reset detection (s) |

### Metadata Evaluation Logging

| Variable | Default | Purpose |
|----------|---------|---------|
| `RADIO_META_EVAL_ENABLED` | `1` | Enable metadata change logging |
| `RADIO_META_EVAL_LOG` | `data/radio-metadata-eval.jsonl` | Log file path |
| `RADIO_META_EVAL_MIN_INTERVAL_MS` | `45000` | Min time between duplicate log entries (ms) |

Sources: [moode-nowplaying-api.mjs:41-49]()

---

## Private Stream Metadata Integration

The system supports optional private integration for enhanced stream metadata via the "Mother Earth" module pattern:

```mermaid
graph TB
    Load["Try import<br/>src/private/mother-earth.local.mjs"]
    
    Load -->|"Success"| Functions["Load functions:<br/>matchStation(file)<br/>fetchMeta(entry)"]
    
    Load -->|"Fail"| Disabled["motherEarth.enabled = false"]
    
    Functions --> Enabled["motherEarth.enabled = true"]
    
    Enabled --> Flow["Now-playing flow calls:<br/>matchMotherEarthStation()<br/>fetchMotherEarthMeta()"]
    
    Disabled --> Public["Continue with<br/>standard metadata only"]
```

This pattern allows proprietary or private stream metadata enrichment without requiring it in public builds.

Sources: [moode-nowplaying-api.mjs:388-411]()

# Playback Control




This page provides an overview of the playback control mechanisms available in the now-playing system. It covers the various interfaces for controlling playback, the backend API architecture that processes control commands, and the state synchronization mechanisms that keep all interfaces in sync.

For details on how now-playing data is fetched and enriched, see [Now Playing Display](#5.1). For rating and favorite management, see [Ratings & Favorites](#5.3). For queue building workflows, see [Queue Management](#3).

---

## Control Interface Locations

The now-playing system exposes playback controls in multiple locations, each optimized for different usage patterns:

| Interface | Location | Primary Actions | Special Features |
|-----------|----------|-----------------|------------------|
| Hero Transport | `scripts/hero-transport.js` | Play/pause, next, prev, shuffle, repeat | Progress bar seeking, podcast skip buttons, motion art |
| Mobile Controller | `controller.html` | Full transport controls | Touch gestures, swipe navigation |
| Diagnostics | `config.html` (Diagnostics tab) | All actions + queue manipulation | Position jump, file-level control, metadata inspection |
| Alexa Voice | `alexa.html` configuration | Voice commands via skill | Natural language, "here" mode for local control |
| Radio Drawer | `scripts/hero-transport.js` favorites | Station selection, add to queue | Preview, favorite toggle, live indicator |

**Sources:** [scripts/hero-transport.js:1-1500](), [config.html](), [alexa.html:1-193](), [radio.html:1-203]()

---

## Backend API Architecture

All playback control commands flow through a centralized backend endpoint that translates high-level actions into MPD commands.

```mermaid
graph TB
    subgraph "Client Interfaces"
        HeroJS["hero-transport.js<br/>playback(action, key, payload)"]
        ControllerUI["controller.html<br/>Mobile gestures"]
        DiagUI["diagnostics.html<br/>Admin controls"]
        AlexaSkill["Alexa Skill<br/>Voice intents"]
    end
    
    subgraph "Backend API"
        PlaybackRoute["POST /config/diagnostics/playback<br/>Action dispatcher"]
        QueueRoute["GET /config/diagnostics/queue<br/>State reader"]
    end
    
    subgraph "MPD Integration"
        MpcCommands["mpc CLI wrapper<br/>execFileP('mpc', args)"]
        MPDDaemon["MPD on moOde<br/>:6600"]
    end
    
    subgraph "State Sources"
        StatusCmd["mpc status<br/>Random/repeat/consume flags"]
        PlaylistCmd["mpc playlist<br/>Queue contents"]
        CurrentCmd["mpc current<br/>Now playing track"]
    end
    
    HeroJS -->|"JSON { action, ...payload }"| PlaybackRoute
    ControllerUI -->|"JSON { action, ...payload }"| PlaybackRoute
    DiagUI -->|"JSON { action, ...payload }"| PlaybackRoute
    AlexaSkill -->|"JSON { action, ...payload }"| PlaybackRoute
    
    PlaybackRoute --> MpcCommands
    QueueRoute --> MpcCommands
    
    MpcCommands --> MPDDaemon
    
    MPDDaemon --> StatusCmd
    MPDDaemon --> PlaylistCmd
    MPDDaemon --> CurrentCmd
    
    StatusCmd -.->|"Polled every 2s"| HeroJS
    PlaylistCmd -.->|"Polled every 2s"| HeroJS
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:487-821](), [scripts/hero-transport.js:105-127](), [moode-nowplaying-api.mjs:208-211]()

---

## Playback Action Catalog

The `/config/diagnostics/playback` endpoint accepts a JSON payload with an `action` field. The following actions are supported:

### Basic Transport

| Action | MPD Command | Description | Special Behavior |
|--------|-------------|-------------|------------------|
| `play` | `mpc play` | Start playback | Resumes from current position |
| `pause` | `mpc pause` | Pause playback | Maintains position |
| `toggle` | `mpc toggle` | Toggle play/pause | - |
| `next` | `mpc next` | Skip to next track | - |
| `prev` | `mpc prev` | Skip to previous track | - |
| `stop` | `mpc stop` | Stop playback | Resets position to start |

**Sources:** [src/routes/config.diagnostics.routes.mjs:487-597]()

### Mode Toggles

```mermaid
graph LR
    ShuffleAction["Action: shuffle"]
    RepeatAction["Action: repeat"]
    ConsumeAction["Action: consume"]
    
    ShuffleAction -->|"mpc random on/off"| ShuffleState["Random flag<br/>Toggles on each call"]
    RepeatAction -->|"mpc repeat on/off"| RepeatState["Repeat flag<br/>Toggles on each call"]
    ConsumeAction -->|"mpc consume on/off"| ConsumeState["Consume flag<br/>Toggles or explicit setTo"]
    
    ShuffleState -.->|"Special: Alexa anchor"| AlexaPrime["When random OFF + Alexa active<br/>Prime pos to was-playing anchor"]
```

The `shuffle` action includes special logic for Alexa continuity. When random mode is turned **off** while an Alexa was-playing lifecycle is active, the system automatically primes MPD's current position to the remembered anchor position, enabling seamless resumption when the user switches back from Alexa to local playback.

**Sources:** [src/routes/config.diagnostics.routes.mjs:494-550]()

### Queue Manipulation

| Action | Parameters | Description | Example Payload |
|--------|-----------|-------------|-----------------|
| `remove` | `position` (integer) | Remove track at position | `{ action: "remove", position: 3 }` |
| `clear` | - | Clear entire queue | `{ action: "clear" }` |
| `crop` | - | Remove all but current track | `{ action: "crop" }` |
| `playpos` | `position` (integer) | Jump to track position | `{ action: "playpos", position: 5 }` |
| `move` | `fromPosition`, `toPosition` | Reorder queue | `{ action: "move", fromPosition: 2, toPosition: 7 }` |
| `addfile` | `file` (string) | Append single track | `{ action: "addfile", file: "Music/song.flac" }` |
| `playfile` | `file` (string) | Add and play immediately | `{ action: "playfile", file: "Music/song.flac" }` |
| `addalbum` | `album`, `artist`, `mode` | Add full album | `{ action: "addalbum", album: "Continuum", artist: "John Mayer", mode: "replace" }` |

**Sources:** [src/routes/config.diagnostics.routes.mjs:565-821]()

### Podcast Seeking

For podcast tracks, the hero transport UI renders special seek buttons:

```mermaid
graph LR
    PodcastDetect["Track is podcast<br/>np.isPodcast === true"]
    Back15["← 15 button<br/>action: seekback15"]
    Fwd30["30 → button<br/>action: seekfwd30"]
    
    PodcastDetect --> Back15
    PodcastDetect --> Fwd30
    
    Back15 -->|"mpc seek -15"| MPD
    Fwd30 -->|"mpc seek +30"| MPD
```

These buttons appear in place of shuffle/repeat buttons when the current track is identified as a podcast.

**Sources:** [scripts/hero-transport.js:444-450]()

---

## Hero Transport Controls

The hero transport section is the primary playback control interface, rendered at the top of `app.html` and `index.html`. It provides a rich, always-visible control surface.

### Transport Button Rendering

The transport controls are dynamically generated based on track type and playback state:

```mermaid
graph TB
    RenderLogic["render(el, q, np)"]
    
    TrackType{"Track Type"}
    
    PodcastBtns["Podcast buttons<br/>← 15 | ▶️ | 30 →"]
    RadioBtns["Radio buttons<br/>⏮️ | ▶️ | ⏭️ (no shuffle/repeat)"]
    StandardBtns["Standard buttons<br/>🔁 | ⏮️ | ▶️ | ⏭️ | 🔀"]
    AlexaBtns["Alexa-only buttons<br/>🔀 (shuffle only)"]
    
    RenderLogic --> TrackType
    
    TrackType -->|"isPodcast"| PodcastBtns
    TrackType -->|"isRadio || isStream"| RadioBtns
    TrackType -->|"alexaMode"| AlexaBtns
    TrackType -->|"normal track"| StandardBtns
    
    PodcastBtns --> ButtonState["Apply state classes<br/>.on for active<br/>.tbtnBig for play/pause"]
    RadioBtns --> ButtonState
    StandardBtns --> ButtonState
    AlexaBtns --> ButtonState
```

**Sources:** [scripts/hero-transport.js:260-456]()

### Progress Bar and Seeking

For non-radio tracks with valid duration, a seekable progress bar is rendered:

```javascript
// Rendered HTML structure (simplified)
<div class="progress-bar-wrapper" data-seekable="1">
  <div class="progress-fill" style="transform:scaleX(0.42)"></div>
  <div class="progress-handle" style="left:42%;"></div>
  <div class="progress-tip" style="left:42%">Drag to seek</div>
</div>
```

The progress bar supports click-to-seek and drag-to-seek interactions. Position is calculated as a percentage of total duration and updated every 2 seconds during the polling cycle.

**Sources:** [scripts/hero-transport.js:283-295](), [scripts/hero-transport.js:417-420]()

### Dynamic State Updates

The `updateHeroDynamic()` function provides fast state updates without full re-renders, minimizing flicker:

```mermaid
graph LR
    Poll["Poll cycle (2s)"]
    Check{"Full track change?"}
    
    Poll --> Check
    
    Check -->|"No, same track"| UpdateDynamic["updateHeroDynamic()<br/>Button states, progress only"]
    Check -->|"Yes, new track"| FullRender["render()<br/>Full UI rebuild"]
    
    UpdateDynamic --> StateClasses["Toggle .on classes<br/>Update progress bar<br/>Update spin delay"]
```

This optimization prevents visual disruption when only playback state (playing vs paused) or progress changes, while still allowing full re-renders when the track changes.

**Sources:** [scripts/hero-transport.js:260-296]()

---

## Queue State Synchronization

Playback controls need access to current queue state to display correct button states (random on/off, repeat on/off) and enable queue-dependent features.

### Queue State Endpoint

The `GET /config/diagnostics/queue` endpoint provides a complete snapshot of queue state:

```json
{
  "ok": true,
  "playbackState": "playing",
  "randomOn": true,
  "repeatOn": false,
  "consumeOn": false,
  "elapsed": 42.3,
  "duration": 234.5,
  "items": [
    {
      "position": 1,
      "isHead": true,
      "file": "Music/Artist/Album/01 Song.flac",
      "title": "Song Title",
      "artist": "Artist Name",
      "album": "Album Name",
      "thumbUrl": "/art/track_640.jpg?file=...",
      "rating": 4
    }
  ]
}
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:199-250]()

### Shared State Pattern

The hero transport maintains cached snapshots to minimize redundant API calls:

```javascript
// Shared latest queue/now-playing snapshots
let lastQ = null;
let lastNp = null;
```

When the drawer or hero transport needs queue data, it reuses `lastQ` if still fresh, avoiding duplicate `/queue` fetches within the same polling cycle.

**Sources:** [scripts/hero-transport.js:59-60]()

---

## Radio Favorites Drawer Integration

The hero transport includes an optional radio favorites drawer that provides one-click station playback:

```mermaid
graph TB
    DrawerToggle["Favorites tab button<br/>♥ Favorites"]
    DrawerPanel["Drawer panel<br/>3x3 grid of stations"]
    
    DrawerToggle -->|"Click"| ToggleState["heroDrawerOpen = !heroDrawerOpen"]
    ToggleState --> SyncState["syncDrawerOpenState()"]
    
    SyncState --> SlideIn["CSS transform:<br/>translateX(-168px)"]
    
    DrawerPanel --> TileClick["Station tile click"]
    TileClick --> LoadStation["sendStationToQueue(file, mode, keepNowPlaying, playNow)"]
    LoadStation --> API["POST /config/queue-wizard/apply"]
    API --> MPD["mpc add + mpc play"]
```

Each station tile shows the station logo and includes buttons for:
- **Play now**: Replace queue and start playback immediately
- **Add to queue**: Append station to queue
- **Toggle favorite**: Add/remove from favorites list

**Sources:** [scripts/hero-transport.js:542-751](), [radio.html:1-203]()

---

## Alexa Voice Control Flow

Alexa playback commands follow a different path but ultimately invoke the same backend endpoints:

```mermaid
sequenceDiagram
    participant User
    participant Echo as "Echo Device"
    participant Skill as "Alexa Skill<br/>(Lambda)"
    participant API as "now-playing API<br/>:3101"
    participant MPD
    
    User->>Echo: "Ask mood audio to play artist John Mayer"
    Echo->>Skill: Intent: PlayArtistIntent<br/>artist="John Mayer"
    
    alt Local Control ("here" keyword)
        Skill->>API: POST /config/diagnostics/playback<br/>{action: "addalbum", artist: "John Mayer", mode: "replace"}
        API->>MPD: mpc find artist "John Mayer"<br/>mpc add {files}<br/>mpc play
        MPD-->>API: OK
        API-->>Skill: { ok: true, randomOn: false }
        Skill-->>Echo: "Playing John Mayer on your system"
    else Remote Control (AudioPlayer)
        Skill->>Skill: Query library for tracks
        Skill-->>Echo: AudioPlayer.Play directive<br/>(stream URLs)
        Note over Echo: Plays on Echo speakers
    end
```

The "here" keyword forces local moOde playback. Without it, Alexa streams tracks directly to Echo speakers using AudioPlayer directives.

**Sources:** [alexa.html:1-193](), [src/routes/config.diagnostics.routes.mjs:487-821]()

---

## Diagnostics Interface

The diagnostics page (`diagnostics.html` embedded in `app.html`) provides advanced playback controls for testing and troubleshooting:

| Diagnostic Action | Purpose | Use Case |
|-------------------|---------|----------|
| `trackmeta` | Fetch full metadata for a file | Inspect personnel, audio format, genre tags |
| `playfile` | Add specific file and play immediately | Jump to arbitrary track by path |
| `addalbum` with mode | Add album with queue strategy | Test append/replace/crop modes |
| Position jump (`playpos`) | Jump to arbitrary queue position | Test queue navigation |
| Queue inspection | View full queue with metadata | Verify queue builder output |

**Sources:** [src/routes/config.diagnostics.routes.mjs:620-756]()

---

## Authentication

All playback control endpoints require the `x-track-key` header for authentication. The hero transport automatically fetches and caches the runtime key:

```javascript
async function ensureRuntimeKey(force = false) {
  if (!force && currentKey()) return;
  const now = Date.now();
  if (!force && runtimeKeyLastAttemptMs && (now - runtimeKeyLastAttemptMs) < 3000) return;
  runtimeKeyLastAttemptMs = now;
  try {
    const r = await fetch(`${apiBase}/config/runtime`, { cache: 'no-store' });
    const j = await r.json().catch(() => ({}));
    const k = String(j?.config?.trackKey || '').trim();
    if (k) runtimeTrackKey = k;
  } catch {}
}
```

This key is then included in all `playback()` calls as the second parameter.

**Sources:** [scripts/hero-transport.js:87-103](), [scripts/hero-transport.js:105-114]()

---

## Error Handling and Retry Logic

When a playback command fails with 401/403 (authentication error), the client automatically retries after refreshing the runtime key:

```mermaid
graph TB
    Command["playback(action, key)"]
    FirstTry["POST /config/diagnostics/playback"]
    
    Command --> FirstTry
    
    FirstTry --> Check{"Response status"}
    
    Check -->|"200 OK"| Success["Return JSON"]
    Check -->|"401/403"| RefreshKey["ensureRuntimeKey(true)"]
    
    RefreshKey --> Retry["Retry POST with new key"]
    Retry --> Success
    
    Check -->|"Other error"| Throw["Throw error"]
```

This pattern appears in multiple client-side functions (`playback`, `sendStationToQueue`, `loadRadioFavoritesList`) to handle transient authentication failures gracefully.

**Sources:** [scripts/hero-transport.js:105-114](), [scripts/hero-transport.js:687-751]()

# Now Playing Display




This page documents the real-time now-playing display system, covering the data polling cycle, mode detection, metadata enrichment, and UI rendering. For transport controls (play/pause/next/prev), see [Transport Controls](#5.2). For the ratings system, see [Ratings & Favorites](#5.3).

---

## Purpose and Scope

The now-playing display system is responsible for:

- **Polling** the backend `/now-playing` endpoint every 2 seconds
- **Detecting playback modes** (local track, radio stream, podcast, Airplay, UPnP, YouTube)
- **Enriching metadata** with podcast episode details, radio holdback, and personnel information
- **Updating the UI** with artist, title, album, progress, and album art
- **Managing art display** including static images, motion art, and background crossfades

This system runs in all UI contexts: `index.html`, `app.html`, `controller.html`, and `controller-now-playing.html`.

---

## Architecture Overview

The now-playing display operates as a **poll-render loop**:

```mermaid
graph TB
    subgraph "Frontend (scripts/index-ui.js)"
        Timer["setInterval<br/>(NOW_PLAYING_POLL_MS = 2000)"]
        Fetch["fetchNowPlaying()"]
        Update["updateUI(data)"]
        Render["DOM update:<br/>artist, title, album,<br/>art, progress, stars"]
    end
    
    subgraph "Backend API (moode-nowplaying-api.mjs)"
        Endpoint["/now-playing"]
        MPDStatus["mpdGetStatus()<br/>mpdQueryRaw('currentsong')"]
        Enrich["enrichPodcastNowPlaying()"]
        Holdback["applyRadioMetadataHoldback()"]
        Cache["ratingCache<br/>(2.5s TTL)"]
    end
    
    subgraph "MPD on moOde"
        MPD["MPD :6600"]
        Stickers["Sticker DB<br/>(ratings)"]
    end
    
    Timer --> Fetch
    Fetch -->|GET /now-playing| Endpoint
    Endpoint --> MPDStatus
    MPDStatus --> MPD
    Endpoint --> Cache
    Cache --> Stickers
    Endpoint --> Enrich
    Endpoint --> Holdback
    Endpoint -->|JSON payload| Fetch
    Fetch --> Update
    Update --> Render
```

**Sources:** [moode-nowplaying-api.mjs:1-1324](), [scripts/index-ui.js:450-661]()

---

## Data Flow: Polling Cycle

### Frontend Poll Timer

The UI starts a polling interval on load:

```mermaid
sequenceDiagram
    participant UI as Frontend JS
    participant Timer as setInterval
    participant API as Backend /now-playing
    participant MPD as MPD :6600
    
    UI->>Timer: startNowPlayingPoll()
    Timer->>UI: fetchNowPlaying() every 2000ms
    UI->>API: GET /now-playing
    API->>MPD: status + currentsong
    MPD-->>API: state, file, elapsed, duration
    API->>API: enrichPodcastNowPlaying()
    API->>API: applyRadioMetadataHoldback()
    API-->>UI: JSON payload
    UI->>UI: updateUI(data)
    UI->>UI: Update DOM: artist, title, album, art, progress
```

**Key Constants:**

| Constant | Value | Purpose |
|----------|-------|---------|
| `NOW_PLAYING_POLL_MS` | `2000` | Frontend poll interval |
| `RATING_REFRESH_MS` | `2000` | Rating sticker poll interval |
| `NEXT_UP_REFRESH_MS` | `8000` | Next-up track refresh interval |

**Sources:** [scripts/index-ui.js:450-661](), [moode-nowplaying-api.mjs:1-1324]()

---

## Backend `/now-playing` Endpoint

### Payload Structure

The `/now-playing` endpoint returns a rich JSON payload with mode-specific fields:

```mermaid
graph LR
    subgraph "Core Fields (always present)"
        state["state: 'play'|'pause'|'stop'"]
        file["file: MPD file path or URL"]
        artist["artist"]
        title["title"]
        album["album"]
        elapsed["elapsed: seconds"]
        duration["duration: seconds"]
    end
    
    subgraph "Mode Flags"
        isStream["isStream: boolean"]
        isRadio["isRadio: boolean"]
        isPodcast["isPodcast: boolean"]
        isAirplay["isAirplay: boolean"]
        isUpnp["isUpnp: boolean"]
        isYoutube["isYoutube: boolean"]
    end
    
    subgraph "Enrichment Fields"
        albumArtUrl["albumArtUrl: URL"]
        personnel["personnel: string"]
        published["published: timestamp (podcast)"]
        holdback["holdback: radio metadata state"]
        stationName["stationName: radio"]
    end
    
    state --> file
    file --> artist
    artist --> title
    title --> album
    album --> elapsed
    elapsed --> duration
    
    duration --> isStream
    isStream --> isRadio
    isRadio --> isPodcast
    isPodcast --> isAirplay
    isAirplay --> isUpnp
    isUpnp --> isYoutube
    
    isYoutube --> albumArtUrl
    albumArtUrl --> personnel
    personnel --> published
    published --> holdback
    holdback --> stationName
```

**Sources:** [moode-nowplaying-api.mjs:1-1324]()

---

## Mode Detection

The system detects different playback modes and adjusts the UI accordingly:

### Mode Detection Logic

```mermaid
flowchart TD
    Start["Receive /now-playing payload"]
    
    Start --> CheckState{state?}
    CheckState -->|"'stop'"| StopMode["Idle overlay<br/>(if queue empty)"]
    CheckState -->|"'pause'"| PauseCheck{Duration check}
    CheckState -->|"'play'"| PlayCheck["Continue to mode checks"]
    
    PauseCheck -->|"elapsed >= duration - 2"| StopMode
    PauseCheck -->|"else"| PauseMode["Pause screensaver"]
    
    PlayCheck --> FileCheck{file pattern?}
    
    FileCheck -->|"contains 'Podcasts/'"| Podcast["isPodcast = true<br/>enrichPodcastNowPlaying()"]
    FileCheck -->|"http:// or https://"| Stream["isStream = true"]
    FileCheck -->|"else"| Local["Local file"]
    
    Stream --> StreamKind{streamKind?}
    StreamKind -->|"'airplay'"| Airplay["isAirplay = true<br/>Show Airplay logo"]
    StreamKind -->|"'upnp'"| UPnP["isUpnp = true<br/>Show UPnP logo"]
    StreamKind -->|"'youtube'"| YouTube["isYoutube = true"]
    StreamKind -->|"else"| Radio["isRadio = true<br/>applyRadioMetadataHoldback()"]
    
    Podcast --> UI["Update UI with mode classes"]
    Airplay --> UI
    UPnP --> UI
    YouTube --> UI
    Radio --> UI
    Local --> UI
    PauseMode --> UI
    StopMode --> UI
```

**Frontend Mode Application:**

The UI applies body classes based on detected modes:

| Mode | Body Class | UI Changes |
|------|------------|------------|
| Radio | `is-radio` | Hide favorites heart, show station logo |
| Airplay | `is-airplay` | Show Airplay icon, disable ratings |
| UPnP | `is-upnp` | Show UPnP icon, disable ratings |
| Podcast | `is-podcast` | Hide favorites, show episode metadata |
| Pause | `pause` | Show pause screensaver, drift album art |
| Stream | `is-stream` | General streaming mode |

**Sources:** [scripts/index-ui.js:562-607](), [moode-nowplaying-api.mjs:1-1324]()

---

## Metadata Enrichment

### Podcast Enrichment

When a podcast track is detected, the backend enriches it with episode metadata:

```mermaid
sequenceDiagram
    participant API as /now-playing
    participant Enrich as enrichPodcastNowPlaying()
    participant Maps as podcastMaps<br/>(data/podcast-maps/*.json)
    participant Payload as Response
    
    API->>Enrich: file = "USB/SamsungMoode/Podcasts/..."
    Enrich->>Maps: loadPodcastMaps()
    Maps-->>Enrich: Array of lookup maps
    
    Enrich->>Enrich: Build candidate keys:<br/>- HTTP URL (canonical)<br/>- id:megaphoneId<br/>- id:nprId
    
    loop For each map
        Enrich->>Enrich: Check itemsByUrl[key]
        Enrich-->>Enrich: Hit found?
    end
    
    Enrich->>Payload: artist = showTitle
    Enrich->>Payload: title = episodeTitle
    Enrich->>Payload: album = prettyDate
    Enrich->>Payload: albumArtUrl = imageUrl
    Enrich->>Payload: isPodcast = true
    Enrich->>Payload: published = timestamp
    
    Payload-->>API: Enriched payload
```

**Key Functions:**

- [moode-nowplaying-api.mjs:654-739]() `enrichPodcastNowPlaying()` - Main enrichment function
- [moode-nowplaying-api.mjs:616-646]() `loadPodcastMaps()` - Loads cached podcast metadata
- `PODCAST_MAP_DIR` = `data/podcast-maps/` - JSON files with episode lookup tables

**Sources:** [moode-nowplaying-api.mjs:654-739]()

---

### Radio Metadata Holdback

Radio streams often send rapid metadata changes that stabilize after a few seconds. The holdback system prevents flickering:

```mermaid
stateDiagram-v2
    [*] --> Init: First metadata
    Init --> Stable: Set as stable
    
    Stable --> PendingNew: New metadata arrives
    PendingNew --> Holding: Start timer
    
    Holding --> PendingNew: Metadata changes again
    Holding --> PromotePending: Stable for holdbackMs
    Holding --> PromoteElapsed: Elapsed reset detected
    
    PromotePending --> Stable: Promote to stable
    PromoteElapsed --> Stable: Promote to stable
    
    Stable --> Stable: Same metadata (no change)
```

**Holdback Configuration:**

| Station Type | Holdback Duration | Reason |
|--------------|-------------------|--------|
| Classical (WFMT, KUSC, BBC Radio 3) | `6000ms` (default) | Frequent composer/work updates |
| Normal stations | `1500ms` | Standard stream metadata delay |

**Key Functions:**

- [moode-nowplaying-api.mjs:71-158]() `applyRadioMetadataHoldback()` - Main holdback logic
- [moode-nowplaying-api.mjs:59-69]() `radioHoldbackPolicy()` - Determines holdback duration by station name
- `radioMetaHoldbackState` - Map storing per-station holdback state

**Environment Variables:**

```javascript
RADIO_META_HOLDBACK_ENABLED=1              // Enable/disable feature
RADIO_META_HOLDBACK_MS=6000                // Classical stations
RADIO_META_HOLDBACK_MS_NORMAL=1500         // Normal stations
RADIO_META_NEW_STREAM_RESET_DELTA_S=3      // Elapsed reset threshold
```

**Sources:** [moode-nowplaying-api.mjs:45-158]()

---

## UI Update Mechanisms

### Main Update Function

The `updateUI(data)` function is the central hub for all UI updates:

```mermaid
graph TD
    subgraph "updateUI(data)"
        Start["Receive /now-playing payload"]
        
        Start --> DetectMode["Detect mode:<br/>isRadio, isPodcast,<br/>isAirplay, etc."]
        DetectMode --> ApplyClasses["Apply body classes:<br/>.is-radio, .is-podcast, etc."]
        
        ApplyClasses --> UpdateText["Update text fields:<br/>#artist-name,<br/>#track-title,<br/>#album-text"]
        
        UpdateText --> CheckTrackChange{Track changed?}
        CheckTrackChange -->|Yes| ArtUpdate["Update album art:<br/>setAlbumArt()"]
        CheckTrackChange -->|No| SkipArt["Keep current art"]
        
        ArtUpdate --> BgUpdate["Update background:<br/>setBackgroundCrossfade()"]
        BgUpdate --> MotionCheck{Motion art enabled?}
        MotionCheck -->|Yes| MotionFetch["resolveMotionMp4()"]
        MotionCheck -->|No| SkipMotion["Use static art"]
        
        MotionFetch --> MotionVideo["setMotionArtVideo()"]
        SkipMotion --> Progress["Update progress bar:<br/>startProgressAnimation()"]
        MotionVideo --> Progress
        
        SkipArt --> Progress
        Progress --> UpdateRating["Update rating stars:<br/>renderStars()"]
        UpdateRating --> UpdateFav["Update favorites heart"]
        UpdateFav --> NextUp["Update next-up display"]
        NextUp --> End["Complete"]
    end
```

**Sources:** [scripts/index-ui.js:1-2800]()

---

## Album Art Display

### Art Caching and Display

The system uses a multi-tier art display strategy:

```mermaid
flowchart TB
    subgraph "Frontend (scripts/index-ui.js)"
        CheckKey["Check lastAlbumArtKey"]
        SetStatic["Set #album-art src"]
        SetVideo["Set #album-art-video src"]
        SetBg["Set #album-art-bg background"]
    end
    
    subgraph "Backend Art Routes"
        CurrentArt["/art/current.jpg<br/>(640x640)"]
        CurrentBg["/art/current_bg_640_blur.jpg<br/>(blurred background)"]
        ArtCache["art-cache/<br/>SHA-1 keyed files"]
    end
    
    subgraph "Motion Art (api.aritra.ovh)"
        CheckLocal["Check localMotionCache"]
        QueryBackend["/config/library-health/<br/>animated-art/lookup"]
        H264Cache["data/animated-art-h264/"]
    end
    
    CheckKey -->|Key changed| SetStatic
    SetStatic -->|Load| CurrentArt
    CurrentArt --> ArtCache
    
    CheckKey -->|Key changed| SetBg
    SetBg -->|Load| CurrentBg
    CurrentBg --> ArtCache
    
    CheckKey -->|Motion enabled| CheckLocal
    CheckLocal -->|Cache miss| QueryBackend
    QueryBackend --> H264Cache
    H264Cache -->|MP4 URL| SetVideo
    CheckLocal -->|Cache hit| SetVideo
```

**Key Variables:**

- `lastAlbumArtKey` - Tracks current art URL to prevent redundant updates
- `lastAlbumContinuityKey` - Album identity for motion art continuity
- `motionLockTrackKey` - Prevents motion art from changing mid-playback
- `bgFront` - Which background layer is currently visible ('a' or 'b')
- `bgKeyFront` - Current background art key

**Art Update Rules:**

1. **Static art updates** when `lastAlbumArtKey` changes
2. **Motion art updates** when album changes (not track changes within same album)
3. **Background crossfades** use double-buffering via `#background-a` and `#background-b`
4. **Video playback** hides static `#album-art` once motion source loads

**Sources:** [scripts/index-ui.js:458-468](), [scripts/index-ui.js:391-445]()

---

## Progress Tracking

### Real-Time Progress Animation

The progress bar animates smoothly between polling intervals using `requestAnimationFrame`:

```mermaid
sequenceDiagram
    participant Poll as fetchNowPlaying()
    participant Animator as progressAnimator()
    participant RAF as requestAnimationFrame
    participant DOM as #progress-fill
    
    Poll->>Poll: Receive elapsed, duration
    Poll->>Animator: Start animation:<br/>progressAnim.t0 = now<br/>progressAnim.baseElapsed = elapsed<br/>progressAnim.duration = duration
    
    Animator->>RAF: Request frame
    RAF->>Animator: Callback
    Animator->>Animator: Calculate:<br/>t = now - t0<br/>currentElapsed = baseElapsed + t
    Animator->>DOM: Set transform:<br/>scaleX(currentElapsed / duration)
    Animator->>RAF: Request next frame
    
    Note over Animator,RAF: Loop continues until<br/>next poll updates baseElapsed
```

**Key Variables:**

```javascript
progressAnim = {
  t0: 0,                // Animation start timestamp
  baseElapsed: 0,       // Elapsed at last poll
  duration: 0,          // Track duration
  running: false        // Animation state
}
```

**Update Logic:**

1. **On each poll**: Update `baseElapsed` and restart timer `t0 = Date.now()`
2. **On each RAF tick**: `currentElapsed = baseElapsed + (now - t0)` (in milliseconds)
3. **Scale progress**: `scaleX = Math.min(1, currentElapsed / duration)`

**Sources:** [scripts/index-ui.js:512-518]()

---

## Mode-Specific Display Features

### Idle Overlay

When the queue is empty and playback stops, an idle overlay displays a clock:

**Trigger Conditions:**
- `state === 'stop'`
- Queue is empty (or near end of queue)

**DOM Structure:**
- `#np-idle-overlay` - Full-screen overlay with backdrop blur
- `#np-idle-clock` - Large time display (12-hour format with AM/PM)
- Updates every 15 seconds via `setInterval`

**Sources:** [scripts/index-ui.js:97-131]()

---

### Pause Screensaver

When playback is paused, the album art slowly drifts around the viewport to prevent burn-in:

**Trigger Conditions:**
- `state === 'pause'` for > `PAUSE_SCREENSAVER_DELAY_MS` (5000ms)
- Not disabled via `window.__DISABLE_PAUSE_SCREENSAVER__`

**Drift Logic:**
- Art repositions every `PAUSE_MOVE_INTERVAL_MS` (8000ms)
- Random position within safe bounds (`PAUSE_ART_MIN_MARGIN_PX` = 20px from edges)
- Uses CSS `translate` for smooth movement

**Sources:** [scripts/index-ui.js:641-651]()

---

## Alexa Mode Integration

The now-playing display can show Alexa-controlled tracks instead of the live MPD queue:

```mermaid
flowchart LR
    Poll["fetchNowPlaying()"]
    Check{ALEXA_MODE_AUTO<br/>or FORCED?}
    
    Poll --> Check
    Check -->|No| ShowMPD["Show MPD track"]
    Check -->|Yes| FetchAlexa["fetchAlexaPayload()"]
    
    FetchAlexa --> AlexaAPI["/alexa/was-playing"]
    AlexaAPI --> Valid{Payload fresh<br/>and active?}
    
    Valid -->|Yes| Merge["Merge Alexa data<br/>into payload"]
    Valid -->|No| ShowMPD
    
    Merge --> UpdateUI["updateUI(merged)"]
    ShowMPD --> UpdateUI
```

**URL Parameters:**

- `?alexa=1` or `?mode=alexa` - Force Alexa mode
- `?alexa=0` or `?mode=normal` - Disable Alexa mode

**Key Variables:**

- `ALEXA_MODE_FORCED` - URL explicitly requests Alexa mode
- `ALEXA_MODE_DISABLED` - URL explicitly disables Alexa mode
- `ALEXA_MODE_AUTO` - Default behavior (enabled unless explicitly disabled)

**Sources:** [scripts/index-ui.js:218-224](), [scripts/index-ui.js:487-507]()

---

## Diagnostic Tools

The `/config/diagnostics/queue` endpoint provides queue inspection for debugging:

```mermaid
graph LR
    subgraph "Diagnostics Endpoint"
        Req["GET /config/diagnostics/queue"]
        MPC["mpc -h moode playlist"]
        Parse["Parse queue items"]
        Enrich["Enrich with YouTube hints"]
        Resp["JSON: items[], count, currentIndex"]
    end
    
    Req --> MPC
    MPC --> Parse
    Parse --> Enrich
    Enrich --> Resp
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `ok` | boolean | Success flag |
| `items[]` | array | Queue tracks with metadata |
| `items[].file` | string | MPD file path or URL |
| `items[].isHead` | boolean | Currently playing track |
| `items[].position` | number | 1-based queue position |
| `items[].thumbUrl` | string | Thumbnail for YouTube tracks |
| `count` | number | Total queue length |
| `currentIndex` | number | 0-based index of playing track |

**Sources:** [src/routes/config.diagnostics.routes.mjs:1-1196]()

---

## Performance Optimizations

### Caching Strategy

| Cache Type | TTL | Purpose |
|------------|-----|---------|
| **Rating cache** | 2.5s | Prevents excessive MPD sticker queries |
| **Podcast maps** | 60s | Reduces file system reads for episode lookups |
| **Motion art cache** | Persistent | In-memory + localStorage for fast video lookups |
| **Radio holdback state** | Per-station | Maintains stable metadata across polls |

### Update Throttling

- **Text updates**: Only when content changes (string comparison)
- **Art updates**: Only when `lastAlbumArtKey` differs
- **Progress updates**: Smooth RAF animation (no polling overhead)
- **Rating updates**: Optimistic UI + 3.5s hold period to prevent server echo

**Sources:** [moode-nowplaying-api.mjs:45-158](), [scripts/index-ui.js:1-2800]()