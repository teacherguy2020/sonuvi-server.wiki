# Overview

## Purpose and Scope

This page introduces the Now Playing system: its purpose, high-level architecture, relationship with moOde audio player, and the main components that implement its functionality. For detailed architectural patterns and component relationships, see [System Architecture](#1.1). For installation procedures, see [Installation & Setup](#1.2). For configuration interface details, see [Configuration Basics](#1.3).

## What is Now Playing?

Now Playing is a moOde-focused enhancement stack that provides:

- **Rich now-playing displays** with multiple renderer options (Peppy VU meters, player views, kiosk mode)
- **Advanced queue management** with filter-based builders, AI-powered vibe generation, and drag-and-drop reordering
- **Library management tools** including album art search, metadata cleanup, animated art discovery, and batch rating operations
- **Podcast management** with RSS subscriptions, automatic downloads, and retention policies
- **Radio station integration** with favorites management, metadata holdback, and logo caching
- **YouTube audio queueing** without AirPlay dependencies
- **Voice control** via Alexa skill with correction maps for misheard names
- **Multi-device interfaces** including desktop dashboard, mobile controller, and display renderers optimized for various screen sizes

The system runs as a separate service stack (web UI + REST API) on a dedicated Raspberry Pi, communicating with moOde via MPD protocol and SSH. This separation allows rich UI/UX features without modifying moOde itself.

**Sources:** [README.md:1-23](), [README.md:76-91]()

---

## Deployment Topology

The recommended topology runs Now Playing on a separate Pi from the moOde audio player. This separation provides isolation, resource distribution, and the ability to restart/update the enhancement stack without affecting audio playback.

### Deployment Diagram

```mermaid
graph TB
    subgraph "Client Devices"
        Browser["Desktop Browser<br/>app.html / index.html"]
        Mobile["Mobile Browser<br/>controller.html"]
        MoodeDisplay["moOde Local Display<br/>Chromium Kiosk"]
        AlexaDevice["Alexa Device"]
    end
    
    subgraph "Now-Playing Host<br/>(e.g., 10.0.0.233)"
        UIServer["HTTP Server :8101<br/>(static HTML/CSS/JS)"]
        APIServer["moode-nowplaying-api.mjs :3101<br/>(Express REST API)"]
        DataDir["data/<br/>(caches, configs, logs)"]
        
        UIServer -->|"serves"| Browser
        UIServer -->|"serves"| Mobile
        UIServer -->|"serves"| MoodeDisplay
        
        APIServer -->|"REST endpoints"| Browser
        APIServer -->|"REST endpoints"| Mobile
        APIServer -->|"REST endpoints"| MoodeDisplay
        APIServer -->|"webhooks"| AlexaDevice
    end
    
    subgraph "moOde Audio Host<br/>(e.g., 10.0.0.254)"
        MPD["Music Player Daemon<br/>:6600"]
        PeppyMeter["PeppyMeter<br/>(VU data source)"]
        MoodeFS["File System<br/>/mnt/SamsungMoode<br/>/var/local/www"]
        MoodeSQLite["moode-sqlite3.db<br/>(radio catalog)"]
    end
    
    subgraph "External Services"
        iTunes["iTunes API<br/>(album metadata)"]
        Aritra["api.aritra.ovh<br/>(motion art)"]
        YouTube["YouTube<br/>(yt-dlp streams)"]
        LastFM["Last.fm<br/>(vibe generation)"]
        Pushover["Pushover<br/>(notifications)"]
    end
    
    APIServer -->|"mpc commands<br/>TCP :6600"| MPD
    APIServer -->|"ssh commands"| MoodeFS
    APIServer -->|"ssh + sqlite3"| MoodeSQLite
    PeppyMeter -->|"POST /peppy/vumeter"| APIServer
    
    APIServer -.->|"optional"| iTunes
    APIServer -.->|"optional"| Aritra
    APIServer -.->|"optional"| YouTube
    APIServer -.->|"optional"| LastFM
    APIServer -.->|"optional"| Pushover
    
    MPD -->|"reads"| MoodeFS
```

**Key Characteristics:**

| Component | Host | Port | Process Manager | Purpose |
|-----------|------|------|-----------------|---------|
| UI Server | Now-Playing Pi | 8101 | PM2 (http-server) | Serve static HTML/CSS/JS |
| API Server | Now-Playing Pi | 3101 | PM2 (node) | REST endpoints, business logic |
| MPD | moOde Pi | 6600 | systemd | Audio playback engine |
| PeppyMeter | moOde Pi | N/A | systemd (optional) | VU data generation |

**Sources:** [README.md:23](), [README.md:101-152](), [moode-nowplaying-api.mjs:1-19]()

---

## System Components

The codebase is organized into three primary layers: **UI Layer** (static HTML/CSS/JS pages), **API Layer** (Express.js backend), and **Integration Layer** (external service adapters).

### Component Diagram

```mermaid
graph TB
    subgraph "UI Layer (port 8101)"
        AppHTML["app.html<br/>(tabbed dashboard shell)"]
        IndexHTML["index.html<br/>(full-featured display)"]
        PeppyHTML["peppy.html<br/>(VU meter display)"]
        ControllerHTML["controller.html<br/>(mobile interface)"]
        ConfigHTML["config.html<br/>(system configuration)"]
        QueueWizardHTML["queue-wizard.html<br/>(queue builder)"]
        LibraryHealthHTML["library-health.html<br/>(library management)"]
        PodcastsHTML["podcasts.html<br/>(podcast manager)"]
        RadioHTML["radio.html<br/>(station browser)"]
        ThemeHTML["theme.html<br/>(theme editor)"]
    end
    
    subgraph "API Layer (port 3101)"
        MainAPI["moode-nowplaying-api.mjs<br/>(Express app entry point)"]
        
        subgraph "Route Modules"
            RatingRoutes["rating.routes.mjs"]
            QueueRoutes["queue.routes.mjs"]
            TrackRoutes["track.routes.mjs"]
            ArtRoutes["art.routes.mjs"]
            ConfigRoutes["config.routes.index.mjs"]
            PodcastRoutes["podcasts-*.routes.mjs"]
        end
        
        subgraph "Service Modules"
            MPDService["mpd.service.mjs<br/>(mpc commands, mpdQueryRaw)"]
            ArtCache["Art Cache System<br/>(sharp processing, SHA-1 keys)"]
            PodcastMgr["Podcast Manager<br/>(RSS parsing, downloads)"]
            YouTubeProxy["YouTube Proxy<br/>(yt-dlp streams, ffmpeg)"]
        end
    end
    
    subgraph "Integration Layer"
        SSHExec["SSH Commands<br/>(systemctl, moodeutl)"]
        ExternalAPIs["External APIs<br/>(iTunes, Aritra, Last.fm, Pushover)"]
    end
    
    AppHTML -->|"fetch()"| MainAPI
    IndexHTML -->|"fetch()"| MainAPI
    PeppyHTML -->|"fetch()"| MainAPI
    ControllerHTML -->|"fetch()"| MainAPI
    ConfigHTML -->|"fetch()"| MainAPI
    QueueWizardHTML -->|"fetch()"| MainAPI
    LibraryHealthHTML -->|"fetch()"| MainAPI
    PodcastsHTML -->|"fetch()"| MainAPI
    RadioHTML -->|"fetch()"| MainAPI
    ThemeHTML -->|"fetch()"| MainAPI
    
    MainAPI --> RatingRoutes
    MainAPI --> QueueRoutes
    MainAPI --> TrackRoutes
    MainAPI --> ArtRoutes
    MainAPI --> ConfigRoutes
    MainAPI --> PodcastRoutes
    
    RatingRoutes --> MPDService
    QueueRoutes --> MPDService
    TrackRoutes --> MPDService
    ArtRoutes --> ArtCache
    PodcastRoutes --> PodcastMgr
    
    ConfigRoutes --> SSHExec
    ArtCache --> ExternalAPIs
    PodcastMgr --> YouTubeProxy
```

**Sources:** [moode-nowplaying-api.mjs:206-221](), [app.html:1-19](), [peppy.html:1-6]()

---

## Entry Points and User Interfaces

The system provides multiple HTML entry points, each optimized for specific use cases and device types. All pages communicate with the same backend API but present different UI paradigms.

### UI Entry Points

```mermaid
graph LR
    subgraph "Desktop Experience"
        AppShell["app.html<br/>Tabbed Dashboard<br/>(embeds other pages via iframe)"]
    end
    
    subgraph "Display Renderers"
        DisplayRouter["display.html<br/>Smart Router<br/>(reads peppy-last-push.json)"]
        IndexPage["index.html<br/>Full-Featured Display"]
        PeppyPage["peppy.html<br/>VU Meter Display"]
        PlayerPage["player-render.html<br/>Player View"]
        MoodeNative["moOde Native UI<br/>(fallback mode)"]
        
        DisplayRouter -->|"mode=peppy"| PeppyPage
        DisplayRouter -->|"mode=player"| PlayerPage
        DisplayRouter -->|"mode=index"| IndexPage
        DisplayRouter -->|"mode=moode"| MoodeNative
    end
    
    subgraph "Mobile Experience"
        ControllerPage["controller.html<br/>Mobile Dashboard<br/>(touch-optimized)"]
    end
    
    subgraph "Admin/Configuration"
        ConfigPage["config.html<br/>System Configuration"]
        DiagnosticsPage["diagnostics.html<br/>API Testing"]
        QueueWizardPage["queue-wizard.html<br/>Queue Builder"]
        LibraryHealthPage["library-health.html<br/>Library Management"]
        PodcastsPage["podcasts.html<br/>Podcast Manager"]
        RadioPage["radio.html<br/>Station Browser"]
        ThemePage["theme.html<br/>Theme Editor"]
    end
    
    AppShell -.->|"embeds via iframe"| ConfigPage
    AppShell -.->|"embeds via iframe"| DiagnosticsPage
    AppShell -.->|"embeds via iframe"| QueueWizardPage
    AppShell -.->|"embeds via iframe"| LibraryHealthPage
    AppShell -.->|"embeds via iframe"| PodcastsPage
    AppShell -.->|"embeds via iframe"| RadioPage
    AppShell -.->|"embeds via iframe"| ThemePage
```

**Entry Point Usage Table:**

| Page | Primary Use Case | Typical Device | Key Features |
|------|------------------|----------------|--------------|
| `app.html` | Desktop admin dashboard | Desktop browser | Tab navigation, iframe embedding, hero transport |
| `index.html` | Standalone rich display | Any browser | Full now-playing UI with queue controls |
| `peppy.html` | VU meter display | moOde local display | Customizable skins, themes, needle animation |
| `player-render.html` | Simplified player view | moOde local display | Clean player UI, multiple size profiles |
| `display.html` | Display mode router | moOde local display | Reads backend config, routes to appropriate renderer |
| `controller.html` | Mobile control interface | Mobile browser | Touch gestures, swipe navigation, compact layout |
| `config.html` | System configuration | Desktop browser | Runtime verification, SSH checks, feature toggles |

**Sources:** [app.html:1-19](), [display.html:1-59](), [peppy.html:1-6](), [README.md:13-21]()

---

## Backend Architecture Overview

The backend is implemented as an Express.js application in [moode-nowplaying-api.mjs:1-948](). It provides RESTful endpoints for all UI operations and maintains persistent state through caching layers and configuration files.

### Core Backend Patterns

```mermaid
graph TB
    subgraph "API Entry Point"
        ExpressApp["Express App<br/>(moode-nowplaying-api.mjs)"]
        Middleware["Middleware<br/>(cors, json parser, trackKey auth)"]
    end
    
    subgraph "Route Registration"
        RegisterRating["registerRatingRoutes()"]
        RegisterQueue["registerQueueRoutes()"]
        RegisterTrack["registerTrackRoutes()"]
        RegisterArt["registerArtRoutes()"]
        RegisterConfig["registerAllConfigRoutes()"]
        RegisterPodcast["registerPodcast*Routes()"]
    end
    
    subgraph "Core Endpoints"
        NowPlaying["GET /now-playing<br/>(poll endpoint, 2s interval)"]
        NextUp["GET /next-up"]
        RatingGet["GET /rating"]
        RatingPost["POST /rating"]
        QueueOps["POST /queue/*<br/>(add, remove, move, clear)"]
        ArtCurrent["GET /art/current.jpg"]
        PeppyVU["PUT /peppy/vumeter<br/>(VU data sink)"]
    end
    
    subgraph "Storage Layer"
        ConfigJSON["now-playing.config.json<br/>(runtime configuration)"]
        ArtCacheDir["data/art-cache/<br/>(SHA-1 keyed images)"]
        PodcastMaps["data/podcast-maps/<br/>(episode metadata)"]
        AnimCache["data/animated-art-cache.json"]
        PeppyLastPush["data/peppy-last-push.json"]
    end
    
    ExpressApp --> Middleware
    Middleware --> RegisterRating
    Middleware --> RegisterQueue
    Middleware --> RegisterTrack
    Middleware --> RegisterArt
    Middleware --> RegisterConfig
    Middleware --> RegisterPodcast
    
    RegisterRating --> RatingGet
    RegisterRating --> RatingPost
    RegisterQueue --> QueueOps
    RegisterArt --> ArtCurrent
    
    NowPlaying --> ConfigJSON
    ArtCurrent --> ArtCacheDir
    RegisterPodcast --> PodcastMaps
    RegisterArt --> AnimCache
    RegisterConfig --> PeppyLastPush
```

**Key Backend Dependencies:**

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| `express` | HTTP server framework | Route handling, middleware |
| `sharp` | Image processing | Album art resizing, format conversion |
| `undici` | HTTP client | External API requests with proxy support |
| `fast-xml-parser` | RSS parsing | Podcast feed processing |
| `child_process` | Command execution | `mpc` commands, `ssh` operations, `ffmpeg` transcoding |

**Sources:** [moode-nowplaying-api.mjs:1-50](), [moode-nowplaying-api.mjs:181-221](), [moode-nowplaying-api.mjs:413-419]()

---

## Integration with moOde

Now Playing integrates with moOde audio player through three primary channels: **MPD Protocol**, **SSH Commands**, and **HTTP API**. It does not modify moOde code directly.

### Integration Points

```mermaid
graph TB
    subgraph "Now-Playing API"
        MPDClient["MPD Client<br/>(mpc commands via execFile)"]
        SSHClient["SSH Client<br/>(bash -lc via ssh)"]
        HTTPClient["HTTP Client<br/>(fetch to MOODE_BASE_URL)"]
    end
    
    subgraph "moOde Host"
        MPDDaemon["MPD :6600<br/>(playback engine)"]
        StickerDB["Sticker Database<br/>(ratings storage)"]
        MoodeWebAPI["moOde HTTP API<br/>(command/?cmd=*)"]
        SystemdServices["systemd Services<br/>(mpdscribble, peppymeter)"]
        MoodeSQLite["moode-sqlite3.db<br/>(radio catalog)"]
        FileSystem["File System<br/>(/mnt/SamsungMoode, /var/local/www)"]
        Xinitrc[".xinitrc<br/>(chromium --app= target)"]
    end
    
    MPDClient -->|"mpc -h HOST -p PORT"| MPDDaemon
    MPDClient -->|"sticker get/set"| StickerDB
    HTTPClient -->|"GET /command/?cmd=status"| MoodeWebAPI
    HTTPClient -->|"GET /command/?cmd=currentsong"| MoodeWebAPI
    SSHClient -->|"systemctl start/stop/restart"| SystemdServices
    SSHClient -->|"sqlite3 SELECT"| MoodeSQLite
    SSHClient -->|"sed -i, install -d"| FileSystem
    SSHClient -->|"modify chromium URL"| Xinitrc
```

**Integration Method Details:**

| Channel | Use Cases | Example Commands |
|---------|-----------|------------------|
| MPD Protocol | Playback control, queue manipulation, status polling, rating stickers | `mpc -h 10.0.0.254 play`, `mpc sticker get song FILE rating` |
| SSH Commands | Service control, moOde display URL updates, path validation, radio catalog queries | `ssh moode@10.0.0.254 'systemctl restart mpdscribble'`, `ssh moode@10.0.0.254 'sqlite3 /var/local/www/db/moode-sqlite3.db "SELECT..."'` |
| HTTP API | Real-time status queries (fallback), current song metadata | `fetch('http://moode.local/command/?cmd=status')` |

**Key Configuration Variables:**

- `MPD_HOST` - moOde hostname/IP for MPD connections
- `MPD_PORT` - MPD port (default 6600)
- `MOODE_SSH_HOST` - moOde hostname for SSH operations
- `MOODE_SSH_USER` - SSH user (default "moode")
- `MOODE_BASE_URL` - moOde HTTP API base URL

**Sources:** [moode-nowplaying-api.mjs:197-211](), [src/config.mjs](), [src/services/mpd.service.mjs:1-50](), [src/routes/config.runtime-admin.routes.mjs:130-149]()

---

## Feature Categories

The system's functionality is organized into distinct feature domains, each with dedicated UI pages and backend routes.

### Feature Matrix

| Feature Domain | UI Entry Point | Primary Endpoints | Description |
|----------------|----------------|-------------------|-------------|
| **Now Playing Display** | `index.html`, `peppy.html`, `player-render.html` | `GET /now-playing`, `GET /next-up`, `GET /art/*` | Real-time track display with album art, progress, transport controls |
| **Queue Management** | `queue-wizard.html`, `app.html` hero queue | `POST /queue/*`, `GET /config/queue-wizard/*` | Filter builder, vibe generation, playlist management, drag-and-drop reordering |
| **Ratings** | All now-playing UIs | `GET /rating`, `POST /rating` | 5-star ratings stored in MPD sticker database, optimistic updates |
| **Library Health** | `library-health.html` | `GET /config/library-health/*`, `POST /config/library-health/album-art-search` | Album art search (iTunes API), genre assignment, metadata cleanup, animated art discovery |
| **Podcasts** | `podcasts.html` | `POST /podcasts/subscribe`, `GET /podcasts/refresh`, `POST /podcasts/download` | RSS subscriptions, automatic episode downloads, retention policies, local M3U playlists |
| **Radio** | `radio.html`, hero radio drawer | `GET /config/radio/*`, `POST /config/radio/favorites` | Station favorites, metadata holdback system, Radio Browser API integration, logo caching |
| **YouTube** | `youtube.html` (in app.html tabs) | `GET /youtube/proxy/:id`, `POST /youtube/resolve` | Search, playlist expansion, yt-dlp proxy streaming, queue integration |
| **Alexa Voice Control** | `alexa.html` | `POST /alexa` (webhook), `GET /track` | Voice command handling, correction maps for misheard names, was-playing state |
| **Theme System** | `theme.html` | `GET /config/runtime`, `POST /config/runtime` | Token-based theming, preset management, live preview via theme bridge |
| **Peppy VU Meters** | `peppy.html` | `PUT /peppy/vumeter`, `GET /peppy/last-profile` | Customizable skins, themes, screen profiles, real-time VU data rendering |
| **Configuration** | `config.html` | `POST /config/runtime/check-env`, `POST /config/services/mpdscribble/action` | Runtime verification, SSH connectivity checks, service control, feature toggles |
| **Diagnostics** | `diagnostics.html` | `GET /config/diagnostics/endpoints`, `POST /config/diagnostics/playback` | API endpoint testing, queue inspection, playback control, live UI previews |

**Sources:** [README.md:76-91](), [moode-nowplaying-api.mjs:1-50](), [src/routes/config.diagnostics.routes.mjs:199-240]()

---

## Authentication and Security

The system uses a simple shared-secret authentication model via the `trackKey` parameter. All write operations (POST/PUT/DELETE) require a valid `trackKey` query parameter or header.

**Authentication Implementation:**

```mermaid
graph LR
    ClientRequest["Client Request<br/>(POST /rating)"]
    RequireTrackKey["requireTrackKey()<br/>(middleware check)"]
    ConfigJSON["now-playing.config.json<br/>(trackKey value)"]
    EnvVar["TRACK_KEY<br/>(environment override)"]
    
    ClientRequest -->|"?trackKey=..."| RequireTrackKey
    RequireTrackKey --> ConfigJSON
    RequireTrackKey --> EnvVar
    RequireTrackKey -->|"match"| RouteHandler["Route Handler<br/>(execute operation)"]
    RequireTrackKey -->|"no match"| Forbidden["403 Forbidden"]
```

**Key Sources:**
- [src/config.mjs]() - `TRACK_KEY` constant
- [src/routes/config.runtime-admin.routes.mjs:1-10]() - `requireTrackKey()` function reference
- [moode-nowplaying-api.mjs:199]() - `TRACK_KEY` import

**Sources:** [src/routes/config.runtime-admin.routes.mjs:195-196](), [moode-nowplaying-api.mjs:199]()

---

## Data Flow Example: Now Playing Update Cycle

Understanding a single complete data flow helps clarify how the layers interact. The most fundamental operation is the now-playing update cycle, which runs every 2 seconds from all UI surfaces.

```mermaid
sequenceDiagram
    participant UI as "UI (index.html, peppy.html, etc)"
    participant API as "moode-nowplaying-api.mjs"
    participant RatingCache as "ratingCache<br/>(in-memory, 2.5s TTL)"
    participant MPD as "MPD on moOde<br/>:6600"
    participant ArtCache as "data/art-cache/<br/>(disk cache)"
    participant iTunes as "iTunes API<br/>(optional)"
    
    Note over UI: Poll timer fires (every 2s)
    
    UI->>API: GET /now-playing
    
    API->>MPD: mpc -h HOST status
    MPD-->>API: state, elapsed, duration, repeat, shuffle
    
    API->>MPD: mpc -h HOST -f %file%\\n%artist%\\n...
    MPD-->>API: current track metadata
    
    API->>RatingCache: Check cache for FILE
    
    alt Cache hit (age < 2.5s)
        RatingCache-->>API: Cached rating value
    else Cache miss
        API->>MPD: mpc sticker get song FILE rating
        MPD-->>API: Rating value
        API->>RatingCache: Store rating (TTL 2.5s)
    end
    
    Note over API: Merge status + metadata + rating
    
    alt Track changed (FILE differs from previous)
        API->>ArtCache: Check artPath640ForKey(FILE)
        
        alt Art cache hit
            ArtCache-->>API: Cached image path
        else Art cache miss
            API->>API: Extract embedded art or fetch external
            
            opt No embedded art and iTunes enabled
                API->>iTunes: Search album metadata
                iTunes-->>API: Album art URL
                API->>API: Download and process with sharp
            end
            
            API->>API: Resize to 640x640 with sharp
            API->>ArtCache: Write artPath640ForKey(FILE)
        end
    end
    
    API-->>UI: JSON {state, file, artist, title, album, rating, artUrl, ...}
    
    Note over UI: Update DOM, art image, progress bar, rating stars
```

**Key Optimization Patterns:**

1. **Rating Cache** - Prevents excessive MPD sticker queries with 2.5s in-memory TTL
2. **Art Cache** - Persistent disk cache using SHA-1(FILE) as key, survives restarts
3. **Lazy Art Fetch** - Only queries external APIs when embedded art missing
4. **Conditional Processing** - Sharp resize only on cache miss

**Sources:** [moode-nowplaying-api.mjs:50-158]() (radio metadata holdback), [moode-nowplaying-api.mjs:367-386]() (art cache key generation), [src/routes/art.routes.mjs]()

---

## Next Steps

For detailed information on specific subsystems:

- **Architecture patterns and caching strategies** → [System Architecture](#1.1)
- **Installation procedures and prerequisites** → [Installation & Setup](#1.2)  
- **Configuration interface and runtime verification** → [Configuration Basics](#1.3)
- **User interface details** → [User Interfaces](#2)
- **Queue management workflows** → [Queue Management](#3)
- **Library tools and art systems** → [Media Library](#4)
- **Backend API structure** → [Backend API](#8)
- **Administrative operations** → [Administration](#9)

# System Architecture

---

Source: https://deepwiki.com/teacherguy2020/now-playing/1-overview
