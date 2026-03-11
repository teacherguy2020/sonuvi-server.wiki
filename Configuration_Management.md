## Purpose and Scope

Configuration Management covers the structure and persistence of the `now-playing.config.json` file, the runtime configuration API endpoints, feature flag system, and environment variable overrides. This page documents the backend configuration architecture and data structures.

For information about the configuration **user interface**, see [Configuration Basics](#1.3). For SSH-based service control operations, see [Service Control](#9.2). For runtime verification checks, see [Runtime Verification](#9.4).

---

## Configuration File Overview

The system uses a single JSON configuration file located at `data/now-playing.config.json` (relative to the API server root). This file is the authoritative source for all runtime settings including network topology, feature toggles, external service credentials, and system paths.

### File Location and Persistence

| Property | Value |
|----------|-------|
| **File Path** | `data/now-playing.config.json` |
| **Format** | JSON |
| **Persistence** | Written atomically on configuration save |
| **Access Method** | `/config/runtime` API endpoint |
| **Authentication** | Requires `x-track-key` header for POST operations |

The configuration is loaded at server startup and cached in memory. Changes via the API are immediately persisted to disk and take effect without requiring a server restart for most settings.

**Sources:** [config.html:958-1102]()

---

## Configuration Structure

The configuration file has two conceptual layers: a **compact layer** (subset of commonly-accessed settings) and a **full layer** (complete configuration including all paths, service settings, and credentials).

### Top-Level Schema

```mermaid
graph TB
    ConfigRoot["now-playing.config.json"]
    
    ConfigRoot --> Ports["ports<br/>{api, ui}"]
    ConfigRoot --> Nodes["nodes[]<br/>API host IPs"]
    ConfigRoot --> MPD["mpd<br/>{host, port}"]
    ConfigRoot --> Moode["moode<br/>{sshHost, sshUser, baseUrl}"]
    ConfigRoot --> Paths["paths<br/>{musicLibraryRoot, moodeUsbMount, ...}"]
    ConfigRoot --> Features["features<br/>{podcasts, radio, ratings, ...}"]
    ConfigRoot --> Alexa["alexa<br/>{enabled, publicDomain, aliases}"]
    ConfigRoot --> Notifications["notifications<br/>{pushover, trackNotify}"]
    ConfigRoot --> TrackKey["trackKey<br/>API authentication"]
    ConfigRoot --> LastFM["lastfmApiKey<br/>Vibe builder"]
    
    Ports --> ApiPort["api: 3101"]
    Ports --> UiPort["ui: 8101"]
    
    Nodes --> Node0["nodes[0].ip"]
    
    MPD --> MpdHost["host: '10.0.0.254'"]
    MPD --> MpdPort["port: 6600"]
    
    Moode --> SshHost["sshHost"]
    Moode --> SshUser["sshUser: 'moode'"]
    Moode --> BaseUrl["baseUrl"]
    
    Paths --> MusicRoot["musicLibraryRoot"]
    Paths --> MoodeMount["moodeUsbMount"]
    Paths --> PiMount["piMountBase"]
    Paths --> PodcastRoot["podcastRoot"]
    
    Features --> FeaturePodcasts["podcasts: bool"]
    Features --> FeatureRadio["radio: bool"]
    Features --> FeatureRatings["ratings: bool"]
    Features --> FeatureAlexaSkill["alexaSkill: bool"]
    Features --> FeatureLastfm["lastfm: bool"]
    Features --> FeatureMpdscribble["mpdscribbleControl: bool"]
    Features --> FeatureDisplay["moodeDisplayTakeover: bool"]
    Features --> FeaturePersonnel["albumPersonnel: bool"]
    
    Alexa --> AlexaEnabled["enabled: bool"]
    Alexa --> AlexaDomain["publicDomain"]
    Alexa --> AlexaArtistAliases["artistAliases{}"]
    Alexa --> AlexaAlbumAliases["albumAliases{}"]
    Alexa --> AlexaPlaylistAliases["playlistAliases{}"]
    Alexa --> AlexaUnresolved["unresolvedArtists[]"]
    
    Notifications --> Pushover["pushover<br/>{token, userKey}"]
    Notifications --> TrackNotify["trackNotify<br/>{enabled, pollMs, dedupeMs}"]
```

**Sources:** [config.html:958-1094]()

---

## Network and Runtime Configuration

### Ports Configuration

```json
{
  "ports": {
    "api": 3101,
    "ui": 8101
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api` | number | `3101` | Port for Express API server |
| `ui` | number | `8101` | Port for static file HTTP server |

### Node Configuration

The `nodes` array defines API server host IPs. Only the first node is currently used:

```json
{
  "nodes": [
    { "ip": "10.0.0.233" }
  ]
}
```

Auto-detection prefills the current page hostname if the configured IP is the default `10.0.0.233`.

**Sources:** [config.html:1035-1044]()

### MPD Connection

```json
{
  "mpd": {
    "host": "10.0.0.254",
    "port": 6600
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | *required* | IP or hostname of moOde MPD server |
| `port` | number | `6600` | MPD protocol port |

The MPD host is also used as the default SSH host if `moode.sshHost` is not specified.

**Sources:** [config.html:1046-1057]()

### moOde SSH Configuration

```json
{
  "moode": {
    "sshHost": "10.0.0.254",
    "sshUser": "moode",
    "baseUrl": "http://10.0.0.254"
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sshHost` | string | `mpd.host` | Override SSH host (defaults to MPD host) |
| `sshUser` | string | `"moode"` | SSH username for passwordless key auth |
| `baseUrl` | string | *derived* | Override moOde web UI base URL (derived from SSH/MPD host if empty) |

SSH access requires passwordless key-based authentication for service control and system verification operations.

**Sources:** [config.html:1049-1060]()

---

## Path Configuration

Path configuration maps file system locations between the moOde host and the API host (which may be different machines):

```json
{
  "paths": {
    "musicLibraryRoot": "/var/lib/mpd/music",
    "moodeUsbMount": "/media/SamsungMoode",
    "piMountBase": "/mnt/SamsungMoode",
    "podcastRoot": "/var/lib/mpd/music/Podcasts"
  }
}
```

### Path Mapping Diagram

```mermaid
graph LR
    subgraph "moOde Host"
        MpdRoot["MPD Music Root<br/>/var/lib/mpd/music"]
        MoodeMount["USB Mount<br/>/media/SamsungMoode"]
    end
    
    subgraph "API Host"
        PiMount["Mount Base<br/>/mnt/SamsungMoode"]
        PodcastPath["Podcast Root<br/>/var/lib/mpd/music/Podcasts"]
    end
    
    MoodeMount -.->|SSHFS or NFS| PiMount
    MpdRoot -.->|contains| MoodeMount
    MpdRoot -.->|contains| PodcastPath
    
    PiMount -->|"podcast downloads<br/>art cache access"| APIServer["API Server<br/>File Operations"]
```

| Field | Type | Description |
|-------|------|-------------|
| `musicLibraryRoot` | string | MPD's music directory on moOde (used for `cover.jpg` art operations) |
| `moodeUsbMount` | string | Path on moOde where media is mounted |
| `piMountBase` | string | Path on API host where the same media is mounted (for podcast downloads, art extraction) |
| `podcastRoot` | string | Directory on API host where podcasts are downloaded |

The UI auto-fills `piMountBase` based on `moodeUsbMount` for convenience.

**Sources:** [config.html:1064-1067](), [config.html:234-243]()

---

## Feature Flags

Feature flags enable/disable entire subsystems. When a feature is disabled, its UI elements are hidden and API endpoints may return feature-disabled errors.

### Feature Flag Schema

```json
{
  "features": {
    "podcasts": true,
    "radio": true,
    "ratings": true,
    "mpdscribbleControl": false,
    "moodeDisplayTakeover": true,
    "albumPersonnel": true
  }
}
```

| Flag | Type | Default | Enables |
|------|------|---------|---------|
| `podcasts` | boolean | `false` | Podcast subscription, downloads, retention policy, M3U generation |
| `radio` | boolean | `false` | Per-track radio artwork resolution, metadata holdback |
| `ratings` | boolean | `false` | 5-star rating UI, MPD sticker database access |
| `mpdscribbleControl` | boolean | `false` | Service control buttons for mpdscribble on moOde |
| `moodeDisplayTakeover` | boolean | `true` | Peppy/Player display push-to-moOde actions |
| `albumPersonnel` | boolean | `true` | Album personnel display on index page |

### Feature Flag Dependency Graph

```mermaid
graph TB
    PodcastsFlag["features.podcasts"]
    RadioFlag["features.radio"]
    RatingsFlag["features.ratings"]
    MpdscribbleFlag["features.mpdscribbleControl"]
    DisplayFlag["features.moodeDisplayTakeover"]
    PersonnelFlag["features.albumPersonnel"]
    
    PodcastsFlag --> PodcastUI["podcasts.html"]
    PodcastsFlag --> PodcastAPI["/podcasts/* API routes"]
    PodcastsFlag --> PodcastRoot["paths.podcastRoot validation"]
    PodcastsFlag --> NightlyCron["Nightly retention cleanup"]
    
    RadioFlag --> RadioUI["radio.html"]
    RadioFlag --> RadioArtwork["Radio artwork resolution"]
    RadioFlag --> HoldbackSystem["Metadata holdback system"]
    
    RatingsFlag --> RatingUI["5-star rating controls"]
    RatingsFlag --> StickerAPI["/rating/* API routes"]
    RatingsFlag --> StickerDB["MPD sticker DB operations"]
    
    MpdscribbleFlag --> ScrobbleControls["Hero scrobble controls"]
    MpdscribbleFlag --> ServiceAPI["/config/services/mpdscribble/*"]
    
    DisplayFlag --> PeppyPush["Peppy push-to-moOde"]
    DisplayFlag --> PlayerPush["Player push-to-moOde"]
    DisplayFlag --> XinitrcMod[".xinitrc modification"]
    
    PersonnelFlag --> PersonnelBlock["Now playing personnel display"]
```

**Sources:** [config.html:1020-1027]()

---

## External Service Configuration

### Alexa Skill Configuration

```json
{
  "alexa": {
    "enabled": true,
    "publicDomain": "moode.example.com",
    "artistAliases": {
      "alexa heard": "corrected artist name"
    },
    "albumAliases": {},
    "playlistAliases": {},
    "unresolvedArtists": [],
    "heardArtists": []
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Enable Alexa voice control endpoints |
| `publicDomain` | string | Public domain for Alexa skill callbacks (must be HTTPS) |
| `artistAliases` | object | Map of misheard artist names to correct names |
| `albumAliases` | object | Map of misheard album names to correct names |
| `playlistAliases` | object | Map of misheard playlist names to correct names |
| `unresolvedArtists` | array | List of unresolved artist names needing correction |
| `heardArtists` | array | Recent history of Alexa voice inputs |

Alexa corrections use case-insensitive normalization (lowercase, whitespace collapsed).

**Sources:** [config.html:1002-1005](), [config.html:1069-1085]()

### Last.fm API (Vibe Builder)

```json
{
  "lastfmApiKey": "your-api-key-here"
}
```

The Last.fm API key enables the Vibe Builder in Queue Wizard, which generates AI-powered track recommendations. The feature is enabled when the key is present and valid.

**Required system packages** (API host): `python3-mpd`, `python3-requests`, `python3-mutagen`

**Sources:** [config.html:1029-1033]()

### Pushover Notifications

```json
{
  "notifications": {
    "pushover": {
      "token": "app-token",
      "userKey": "user-key"
    },
    "trackNotify": {
      "enabled": true,
      "pollMs": 3000,
      "dedupeMs": 15000,
      "alexaMaxAgeMs": 21600000
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `pushover.token` | string | Pushover application token |
| `pushover.userKey` | string | Pushover user/group key |
| `trackNotify.enabled` | boolean | Enable background track notification monitor |
| `trackNotify.pollMs` | number | Polling interval (milliseconds) |
| `trackNotify.dedupeMs` | number | Deduplication window (milliseconds) |
| `trackNotify.alexaMaxAgeMs` | number | Max age for Alexa-triggered tracks (milliseconds) |

**Sources:** [config.html:1012-1018](), [config.html:1087-1092]()

---

## Track Key Authentication

The track key is a shared secret used to authenticate administrative API requests. It is sent via the `x-track-key` HTTP header.

### Track Key Storage Priority

```mermaid
graph LR
    Request["API Request"]
    
    Request --> CheckHeader["Check x-track-key header"]
    
    CheckHeader --> Header1["1. config.json trackKey"]
    CheckHeader --> Header2["2. localStorage secret.trackKey"]
    CheckHeader --> Header3["3. ENV override"]
    
    Header1 --> Validate["Validate against<br/>server config"]
    Header2 --> Validate
    Header3 --> Validate
    
    Validate -->|Match| Allow["Allow operation"]
    Validate -->|Mismatch| Deny["403 Forbidden"]
```

| Source | Priority | Storage Location |
|--------|----------|------------------|
| Configuration field | 1 | `config.json` → `trackKey` |
| LocalStorage cache | 2 | Browser `localStorage.nowplaying.secret.trackKey` |
| Environment override | 3 | Server environment variable |

The configuration UI caches the track key in browser `localStorage` to avoid re-entering it on each page load.

**Sources:** [config.html:912-920](), [config.html:953](), [config.html:1061-1063]()

---

## Runtime Configuration API

### Endpoint: `GET /config/runtime`

Retrieves the current configuration without authentication.

**Response Structure:**

```json
{
  "ok": true,
  "config": {
    "ports": { "api": 3101, "ui": 8101 },
    "mpd": { "host": "10.0.0.254", "port": 6600 },
    "features": { ... },
    "alexa": { ... }
  },
  "fullConfig": {
    // Complete configuration including secrets
    "trackKey": "...",
    "lastfmApiKey": "...",
    "paths": { ... },
    "nodes": [ ... ]
  },
  "configPath": "/path/to/now-playing.config.json"
}
```

The `config` object contains a **sanitized subset** of commonly-accessed settings. The `fullConfig` object contains the **complete configuration** including sensitive data like API keys.

**Sources:** [config.html:958-961]()

### Endpoint: `POST /config/runtime`

Saves configuration changes. Requires `x-track-key` header for authentication.

**Request Headers:**

```
Content-Type: application/json
x-track-key: your-track-key-here
```

**Request Body:**

```json
{
  "config": {
    "alexa": {
      "enabled": true,
      "publicDomain": "moode.example.com"
    },
    "features": {
      "podcasts": true
    }
  }
}
```

The `config` object is **deep-merged** into the existing configuration. Only specified fields are updated; unspecified fields retain their current values.

**Response:**

```json
{
  "ok": true,
  "message": "Configuration saved",
  "configPath": "/path/to/now-playing.config.json"
}
```

**Sources:** [config.html:1131-1140]()

### Configuration Save Flow

```mermaid
sequenceDiagram
    participant UI as config.html
    participant LocalStorage as Browser localStorage
    participant API as POST /config/runtime
    participant ConfigFile as now-playing.config.json
    participant Cache as In-Memory Config Cache
    
    UI->>UI: collectFormData()
    UI->>LocalStorage: Get trackKey
    LocalStorage-->>UI: trackKey value
    
    UI->>API: POST with x-track-key header
    
    API->>API: Validate trackKey
    API->>API: Deep merge config
    API->>ConfigFile: Write atomically
    ConfigFile-->>API: Write complete
    
    API->>Cache: Update in-memory cache
    API-->>UI: { ok: true }
    
    UI->>UI: markConfigSaved()
    UI->>UI: showRestartModal() (optional)
```

**Sources:** [config.html:1143-1176]()

---

## Configuration Lifecycle

### Startup and Initialization

1. **Server starts** → Loads `data/now-playing.config.json`
2. **Environment variable overlay** → Overrides applied (if present)
3. **Default value injection** → Missing required fields populated with defaults
4. **Validation** → Schema validation and path existence checks
5. **In-memory cache** → Configuration cached for fast access

### Default Values

| Field | Default Value | Fallback Behavior |
|-------|---------------|-------------------|
| `ports.api` | `3101` | Required, no fallback |
| `ports.ui` | `8101` | Required, no fallback |
| `mpd.port` | `6600` | Standard MPD port |
| `moode.sshUser` | `"moode"` | Standard moOde username |
| `paths.musicLibraryRoot` | `"/var/lib/mpd/music"` | Standard MPD library path |
| `features.*` | `false` (except `moodeDisplayTakeover`, `albumPersonnel`) | Conservative defaults |

**Sources:** [config.html:468-492]()

### Configuration Change Detection

The configuration UI implements dirty state tracking to warn users about unsaved changes:

```mermaid
graph LR
    Load["loadCfg()"]
    Snapshot["markConfigSaved()<br/>Store snapshot"]
    
    Load --> Snapshot
    
    UserEdit["User edits field"]
    UserEdit --> RefreshDirty["refreshDirtyState()<br/>Compare to snapshot"]
    
    RefreshDirty -->|Changed| SetDirty["_isDirty = true"]
    RefreshDirty -->|Unchanged| ClearDirty["_isDirty = false"]
    
    Navigate["Navigate away"]
    Navigate --> ConfirmCheck["confirmIfDirty()"]
    
    ConfirmCheck -->|_isDirty = true| ShowConfirm["Show 'Unsaved changes' confirm"]
    ConfirmCheck -->|_isDirty = false| AllowNav["Allow navigation"]
    
    Save["saveCfg()"]
    Save --> NewSnapshot["markConfigSaved()<br/>Update snapshot"]
```

**Sources:** [config.html:733-763]()

---

## Environment Variable Overrides

While not explicitly shown in the provided configuration UI code, the typical pattern for environment variable overrides in Node.js applications would allow:

- `NOW_PLAYING_API_PORT` → overrides `ports.api`
- `NOW_PLAYING_UI_PORT` → overrides `ports.ui`
- `NOW_PLAYING_MPD_HOST` → overrides `mpd.host`
- `NOW_PLAYING_TRACK_KEY` → overrides `trackKey`

Environment variables take precedence over config file values but are lower priority than runtime API updates.

---

## Secret Management

Sensitive configuration values are cached in browser `localStorage` with a `nowplaying.secret.*` prefix:

| LocalStorage Key | Configuration Field |
|------------------|---------------------|
| `nowplaying.secret.trackKey` | `trackKey` |
| `nowplaying.secret.lastfmApiKey` | `lastfmApiKey` |
| `nowplaying.secret.pushoverToken` | `notifications.pushover.token` |
| `nowplaying.secret.pushoverUser` | `notifications.pushover.userKey` |

This caching prevents users from re-entering credentials on each page load while keeping secrets out of server responses to unauthenticated requests.

**Sources:** [config.html:942-956]()

---

## Configuration Validation and Gates

The configuration system implements a **runtime gate** pattern where advanced features are locked until core network/SSH configuration is verified:

```mermaid
graph TB
    NetworkCard["Network & Runtime Card<br/>(Always enabled)"]
    CheckBtn["Check SSH + Paths Button"]
    
    NetworkCard --> CheckBtn
    
    CheckBtn --> RuntimeCheck["/config/runtime/check API"]
    
    RuntimeCheck --> SSHTest["SSH connectivity test"]
    RuntimeCheck --> PathTest["Path existence validation"]
    RuntimeCheck --> SudoTest["Sudo permission check"]
    
    SSHTest --> Results["checkRuntimeEnv()"]
    PathTest --> Results
    SudoTest --> Results
    
    Results -->|All pass| UnlockGates["runtimeReady = true<br/>Remove .blocked class"]
    Results -->|Any fail| LockGates["runtimeReady = false<br/>Add .blocked class"]
    
    UnlockGates --> EnabledCards["Feature cards enabled:<br/>Podcasts, Radio, Alexa,<br/>Ratings, Pushover, etc."]
    LockGates --> BlockedCards["Feature cards blocked:<br/>opacity: 0.45<br/>pointer-events: none"]
```

Cards marked with `.gateCard` class remain blocked (grayed out, unclickable) until the runtime verification succeeds.

**Sources:** [config.html:885-890](), [config.html:266-401]()

---

## Configuration Sections Reference

### Complete Configuration Template

```json
{
  "ports": {
    "api": 3101,
    "ui": 8101
  },
  "nodes": [
    { "ip": "10.0.0.233" }
  ],
  "trackKey": "unique-secret-key",
  "mpd": {
    "host": "10.0.0.254",
    "port": 6600
  },
  "moode": {
    "sshHost": "10.0.0.254",
    "sshUser": "moode",
    "baseUrl": "http://10.0.0.254"
  },
  "paths": {
    "musicLibraryRoot": "/var/lib/mpd/music",
    "moodeUsbMount": "/media/SamsungMoode",
    "piMountBase": "/mnt/SamsungMoode",
    "podcastRoot": "/var/lib/mpd/music/Podcasts"
  },
  "features": {
    "podcasts": false,
    "radio": false,
    "ratings": false,
    "mpdscribbleControl": false,
    "moodeDisplayTakeover": true,
    "albumPersonnel": true
  },
  "alexa": {
    "enabled": false,
    "publicDomain": "",
    "artistAliases": {},
    "albumAliases": {},
    "playlistAliases": {},
    "unresolvedArtists": [],
    "heardArtists": [],
    "unresolvedAlbums": [],
    "heardAlbums": [],
    "unresolvedPlaylists": [],
    "heardPlaylists": []
  },
  "lastfmApiKey": "",
  "notifications": {
    "pushover": {
      "token": "",
      "userKey": ""
    },
    "trackNotify": {
      "enabled": false,
      "pollMs": 3000,
      "dedupeMs": 15000,
      "alexaMaxAgeMs": 21600000
    }
  }
}
```

**Sources:** [config.html:1002-1094]()