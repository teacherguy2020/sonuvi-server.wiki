## Purpose

This page documents the ratings and favorites systems that allow users to rate tracks on a 5-star scale and mark tracks as favorites. Both features use **MPD's sticker database** for persistent storage and implement **optimistic UI updates** with a pending hold pattern to prevent visual flashing during server synchronization.

For information about queue management and track selection, see [Queue Management](#3). For playback transport controls, see [Transport Controls](#5.2).

---

## System Architecture

The ratings and favorites systems share a common architecture: client-side optimistic updates backed by MPD sticker storage. Both features can be disabled via runtime configuration flags.

```mermaid
graph TB
    subgraph "Frontend UI"
        StarRow["#ratingStars<br/>(5 star elements)"]
        HeartBtn["#fav-heart<br/>(SVG button)"]
        PendingRating["pendingRating<br/>{ file, rating, ts }"]
        PendingFav["pendingFavorite<br/>{ file, isFavorite, ts }"]
    end
    
    subgraph "API Layer :3101"
        RatingAPI["/rating/current<br/>GET/POST"]
        FavAPI["/favorites/toggle<br/>POST"]
        RatingCache["ratingCache<br/>(2.5s TTL)"]
    end
    
    subgraph "Storage (MPD)"
        StickerDB["MPD Sticker Database<br/>mpdQueryRaw('sticker get song')"]
        FavPlaylist["Favorites Playlist<br/>(optional M3U)"]
    end
    
    StarRow -->|"click star N"| SetRating["setCurrentRating(N)"]
    SetRating -->|"1. optimistic: renderStars(N)"| StarRow
    SetRating -->|"2. POST { rating: N }"| RatingAPI
    SetRating -->|"3. hold truth 3.5s"| PendingRating
    
    RatingAPI --> RatingCache
    RatingCache --> StickerDB
    
    HeartBtn -->|"pointerdown"| ToggleFav["onToggleFavorite()"]
    ToggleFav -->|"1. optimistic: toggle class"| HeartBtn
    ToggleFav -->|"2. POST { file }"| FavAPI
    ToggleFav -->|"3. hold truth 3.5s"| PendingFav
    
    FavAPI --> StickerDB
    FavAPI --> FavPlaylist
    
    StickerDB -.->|"poll sync"| RatingAPI
    StickerDB -.->|"poll sync"| FavAPI
```

**Sources:** [scripts/index-ui.js:611-623](), [scripts/index-ui.js:1091-1158](), [moode-nowplaying-api.mjs:9-11](), [moode-nowplaying-api.mjs:212]()

---

## MPD Sticker-Based Storage

Both ratings and favorites persist data using MPD's sticker database, which stores key-value metadata per track file path. The API layer caches sticker reads to minimize MPD queries.

### Storage Schema

| Feature | Sticker Key | Value Format | Example |
|---------|-------------|--------------|---------|
| Ratings | `rating` | Integer 0-5 | `3` (3 stars) |
| Favorites | `favorite` | Boolean flag | `1` (favorited) |

### Caching Strategy

```mermaid
graph LR
    NPPoll["Now-Playing Poll<br/>(every 2s)"] -->|"file changed?"| CheckCache["Check ratingCache<br/>(2.5s TTL)"]
    CheckCache -->|"cache miss"| MPDQuery["mpdQueryRaw()<br/>'sticker get song'"]
    CheckCache -->|"cache hit"| UseCache["Return cached value"]
    MPDQuery --> StoreCache["Store in ratingCache<br/>ttl = 2500ms"]
    StoreCache --> Return["Return to UI"]
    UseCache --> Return
```

The rating cache prevents excessive MPD queries during rapid polling cycles. Cache entries expire after 2.5 seconds, ensuring fresh data when tracks change while avoiding redundant queries for the same track.

**Sources:** [moode-nowplaying-api.mjs:211](), Diagram 4 in system overview

---

## Frontend Rating UI

The rating interface displays five interactive star elements. Stars can be clicked to set ratings 1-5, and hovering highlights stars up to the cursor position.

### UI Elements

```mermaid
graph TB
    TitleLine["#titleLine<br/>(flex container)"]
    TrackTitle["#track-title<br/>(song name)"]
    RatingStars["#ratingStars.rating-stars<br/>(star container)"]
    
    TitleLine --> TrackTitle
    TitleLine --> RatingStars
    
    RatingStars --> Star1["span[data-value='1']<br/>★"]
    RatingStars --> Star2["span[data-value='2']<br/>★"]
    RatingStars --> Star3["span[data-value='3']<br/>★"]
    RatingStars --> Star4["span[data-value='4']<br/>★"]
    RatingStars --> Star5["span[data-value='5']<br/>★"]
    
    Star1 -.->|".filled or .dim"| CSS1["CSS class state"]
    Star2 -.->|".filled or .dim"| CSS2["CSS class state"]
    Star3 -.->|".filled or .dim"| CSS3["CSS class state"]
    Star4 -.->|".filled or .dim"| CSS4["CSS class state"]
    Star5 -.->|".filled or .dim"| CSS5["CSS class state"]
```

### Rendering Logic

The `renderStars(rating)` function rebuilds the star row based on the current rating value:

```mermaid
graph TB
    Start["renderStars(rating)"] --> Check1["RATINGS_ENABLED?"]
    Check1 -->|false| Hide["innerHTML = ''<br/>display = 'none'"]
    Check1 -->|true| Check2["ratingDisabled?"]
    
    Check2 -->|true + ratingsAllowedNow| Loading["renderStarsLoading()<br/>(middle star pulses)"]
    Check2 -->|true + !ratingsAllowedNow| Hide
    Check2 -->|false| Build["Build 5 span elements"]
    
    Build --> Loop["For i = 1 to 5"]
    Loop --> SetClass["span.className =<br/>(i <= rating) ? 'filled' : 'dim'"]
    SetClass --> Append["el.appendChild(span)"]
```

The `filled` class applies gold color (`#d4af37`), while `dim` class sets opacity to 0.2. A special `loading` class on the middle star creates a spinning animation during initial fetch.

**Sources:** [scripts/index-ui.js:1020-1074](), [styles/index1080.css:341-359](), [index.html:110]()

---

## Optimistic Updates & Pending Hold Pattern

To provide instant visual feedback, the UI applies rating changes immediately (optimistically) and then holds that state for 3.5 seconds to prevent flickering if the server response differs slightly from the now-playing poll.

### Update Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as "Frontend UI"
    participant State as "pendingRating State"
    participant API as "/rating/current"
    participant Poll as "Now-Playing Poll"
    
    User->>UI: Click 4th star
    
    Note over UI: OPTIMISTIC UPDATE
    UI->>UI: currentRating = 4<br/>renderStars(4)
    
    UI->>API: POST /rating/current<br/>{ rating: 4 }
    
    Note over API: Validate & write to MPD
    API-->>UI: 200 OK<br/>{ file, rating: 4 }
    
    UI->>State: pendingRating = {<br/>  file: "...",<br/>  rating: 4,<br/>  ts: Date.now()<br/>}
    
    Note over State: HOLD OPTIMISTIC TRUTH
    
    loop Every 2s
        Poll->>API: GET /now-playing
        API-->>Poll: { rating: 3 }
        
        Poll->>State: Check pendingRating
        
        alt ts < 3500ms ago
            State-->>Poll: Ignore server value,<br/>keep UI at rating=4
        else ts >= 3500ms ago
            State-->>Poll: Accept server value,<br/>update UI to rating=3
        end
    end
```

### Implementation Details

The `setCurrentRating(n)` function executes the following sequence:

1. **Save rollback state** (previous rating/disabled/file)
2. **Optimistic UI update**: `currentRating = n; renderStars(n)`
3. **POST to server** with `{ rating: n }`
4. **Handle server response**:
   - If `disabled === true` or no file: **revert to saved state**
   - If success: **accept server rating** and set `pendingRating = { file, rating, ts }`
5. **Pending hold**: Next poll checks if `Date.now() - pendingRating.ts < 3500`
   - If true: **ignore server rating**, keep optimistic value
   - If false: **accept server rating**, clear `pendingRating`

This prevents the visual "flash" where a star briefly disappears then reappears when the POST completes faster than the polling cycle can catch up.

**Sources:** [scripts/index-ui.js:1091-1158](), [scripts/index-ui.js:621-623]()

---

## Favorites Heart Toggle

The favorites heart button appears in the bottom-right corner of the album art when the feature is enabled and the current track supports favoriting (not radio/airplay/podcast/pause).

### UI Structure

```mermaid
graph TB
    ArtWrapper["#album-art-wrapper<br/>(position: relative)"]
    ArtImg["#album-art<br/>(album image)"]
    Heart["#fav-heart<br/>(button, z-index: 9999)"]
    HeartSVG["SVG path<br/>(heart shape)"]
    
    ArtWrapper --> ArtImg
    ArtWrapper --> Heart
    Heart --> HeartSVG
    
    Heart -.->|"class: .on"| StateFilled["fill: rgba(210,210,210,0.92)<br/>stroke: rgba(210,210,210,0.92)"]
    Heart -.->|"class: (none)"| StateEmpty["fill: transparent<br/>stroke: rgba(210,210,210,0.92)"]
    Heart -.->|"class: .busy"| StateBusy["opacity: 0.55<br/>pointer-events: none"]
```

### Toggle Flow

```mermaid
sequenceDiagram
    participant User
    participant HeartBtn as "#fav-heart"
    participant Handler as "onToggleFavorite()"
    participant API as "/favorites/toggle"
    participant State as "pendingFavorite"
    
    User->>HeartBtn: pointerdown (capture phase)
    HeartBtn->>Handler: ev.preventDefault()<br/>ev.stopPropagation()
    
    Handler->>HeartBtn: classList.add('busy')
    Handler->>HeartBtn: classList.toggle('on')
    
    Note over Handler: OPTIMISTIC TOGGLE
    
    Handler->>API: POST /favorites/toggle<br/>{ file: currentFile }
    
    API-->>Handler: 200 OK<br/>{ isFavorite: true }
    
    Handler->>State: pendingFavorite = {<br/>  file,<br/>  isFavorite: true,<br/>  ts: Date.now()<br/>}
    
    Handler->>HeartBtn: classList.remove('busy')
    
    Note over State: Hold optimistic state<br/>for 3500ms
```

### Visibility Rules

The heart button is hidden under certain conditions via CSS body classes:

```mermaid
graph TB
    Check["Heart visibility<br/>decision"]
    
    Check --> IsRadio{"body.is-radio?"}
    Check --> IsStream{"body.is-stream?"}
    Check --> IsAirplay{"body.is-airplay?"}
    Check --> IsUpnp{"body.is-upnp?"}
    Check --> IsPodcast{"body.is-podcast?"}
    Check --> IsPause{"body.pause?"}
    
    IsRadio -->|yes| Hide["display: none !important"]
    IsStream -->|yes| Hide
    IsAirplay -->|yes| Hide
    IsUpnp -->|yes| Hide
    IsPodcast -->|yes| Hide
    IsPause -->|yes| Hide
    
    IsRadio -->|no| Show
    IsStream -->|no| Show
    IsAirplay -->|no| Show
    IsUpnp -->|no| Show
    IsPodcast -->|no| Show
    IsPause -->|no| Show
    
    Show["display: inline-flex<br/>(visible)"]
```

The heart button uses **capture-phase event handling** to intercept pointer events before they propagate to the album art click handler (which triggers kiosk mode navigation on desktop).

**Sources:** [scripts/index-ui.js:133-152](), [styles/index1080.css:204-262](), [index.html:86-101]()

---

## Feature Flags & Runtime Gating

Both ratings and favorites can be disabled via the runtime configuration API. The UI polls `/config/runtime` on boot to load feature flags.

### Configuration Loading

```mermaid
graph TB
    Boot["window.load event"] --> LoadFlags["loadRatingsFeatureFlag()"]
    
    LoadFlags --> Fetch["fetch(/config/runtime)"]
    Fetch --> Parse["j.config.features.ratings"]
    
    Parse -->|"undefined"| Default["RATINGS_ENABLED = true<br/>(default)"]
    Parse -->|"false"| Disable["RATINGS_ENABLED = false<br/>ratingDisabled = true<br/>renderStars(0)"]
    Parse -->|"true"| Enable["RATINGS_ENABLED = true"]
    
    Disable --> HideStars["#ratingStars<br/>innerHTML = ''<br/>display = 'none'"]
```

### Runtime Gating

Even when ratings are enabled globally, they are contextually disabled for certain playback modes:

```mermaid
graph TB
    Allowed["ratingsAllowedNow()"] --> CheckPause{"pauseMode?"}
    CheckPause -->|yes| No["return false"]
    CheckPause -->|no| CheckAirplay{"currentIsAirplay?"}
    
    CheckAirplay -->|yes| No
    CheckAirplay -->|no| CheckPodcast{"currentIsPodcast?"}
    
    CheckPodcast -->|yes| No
    CheckPodcast -->|no| CheckStream{"currentIsStream?"}
    
    CheckStream -->|yes| CheckAlexa{"currentAlexaMode?"}
    CheckAlexa -->|yes| Yes["return true<br/>(Alexa mode allows)"]
    CheckAlexa -->|no| No
    
    CheckStream -->|no| Yes
```

This logic prevents rating UI from appearing on:
- **Pause/stop screens** (static cover art)
- **AirPlay/UPnP streams** (remote source, no file path)
- **Podcast episodes** (separate management system)
- **Radio streams** (unless in Alexa mode override)

**Sources:** [scripts/index-ui.js:201-216](), [scripts/index-ui.js:603-607](), [scripts/index-ui.js:611-616]()

---

## Click Handling & Event Routing

The ratings click handler uses **event delegation** on the star container, while the favorites button uses **capture-phase** handling to prevent event propagation to parent elements.

### Ratings Click Handler

```mermaid
graph TB
    Container["#ratingStars"] --> Listener["addEventListener('pointerdown')"]
    
    Listener --> CheckEnabled{"RATINGS_ENABLED?"}
    CheckEnabled -->|no| Ignore["return (do nothing)"]
    CheckEnabled -->|yes| CheckAllowed{"ratingsAllowedNow()?"}
    
    CheckAllowed -->|no| Ignore
    CheckAllowed -->|yes| CheckDisabled{"ratingDisabled?"}
    
    CheckDisabled -->|yes| Ignore
    CheckDisabled -->|no| GetTarget["ev.target.closest('span')"]
    
    GetTarget --> HasValue{"span[data-value]?"}
    HasValue -->|no| Ignore
    HasValue -->|yes| ReadValue["n = Number(data-value)"]
    
    ReadValue --> Validate["n = Math.max(1, Math.min(5, n))"]
    Validate --> Call["setCurrentRating(n)"]
```

The handler attaches to the container (`#ratingStars`) and uses `ev.target.closest('span')` to find the clicked star, then reads its `data-value` attribute.

### Favorites Event Isolation

The favorites button registers a **capture-phase** listener on the document root to intercept events before they reach the album art wrapper (which triggers navigation to kiosk mode on click):

```javascript
document.addEventListener('pointerdown', (ev) => {
  const btn = ev.target?.closest?.('#fav-heart');
  if (!btn) return;
  
  ev.preventDefault();
  ev.stopPropagation();
  if (ev.stopImmediatePropagation) ev.stopImmediatePropagation();
  
  onToggleFavorite(ev);
}, { passive: false, capture: true });
```

This ensures the heart button remains functional even when embedded within a larger clickable area.

**Sources:** [scripts/index-ui.js:1161-1202](), [scripts/index-ui.js:133-152]()

---

## State Synchronization During Polling

The now-playing poll runs every 2 seconds and must respect pending optimistic updates to prevent visual flashing.

### Synchronization Logic

```mermaid
graph TB
    Poll["fetchNowPlaying()<br/>every 2s"] --> GetData["data = await fetch(/now-playing)"]
    
    GetData --> CheckPending{"pendingRating?"}
    CheckPending -->|no| Direct["currentRating = data.rating<br/>renderStars(data.rating)"]
    CheckPending -->|yes| CheckAge{"Date.now() - pendingRating.ts<br/>< PENDING_RATING_HOLD_MS?"}
    
    CheckAge -->|yes (< 3500ms)| Hold["Keep currentRating<br/>(ignore server value)"]
    CheckAge -->|no (>= 3500ms)| Accept["currentRating = data.rating<br/>pendingRating = null<br/>renderStars(data.rating)"]
    
    Direct --> Update["Update UI"]
    Hold --> Update
    Accept --> Update
```

The same pattern applies to favorites:

| State Variable | Hold Duration | Server Field | UI Element |
|----------------|---------------|--------------|------------|
| `pendingRating` | 3500ms | `data.rating` | `#ratingStars` |
| `pendingFavorite` | 3500ms | `data.isFavorite` | `#fav-heart` |

This "pending hold" pattern is critical for smooth UX—it prevents the brief flicker where a user clicks a star, it lights up, then disappears for 100-200ms before reappearing when the server confirms.

**Sources:** [scripts/index-ui.js:508-509](), [scripts/index-ui.js:621-623](), [scripts/index-ui.js:1142-1146]()

---

## Diagnostic & Testing Endpoints

The diagnostics interface provides endpoints for testing rating operations without requiring playback.

### Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/rating/current` | Get rating for current track |
| `POST` | `/rating/current` | Set rating for current track |
| `GET` | `/config/ratings/sticker-status` | View sticker database health |
| `GET` | `/config/ratings/sticker-backups` | List available sticker backups |
| `POST` | `/config/ratings/sticker-backup` | Create new sticker backup |

These routes require `x-track-key` authentication when `TRACK_KEY` is set in the server configuration.

**Sources:** [src/routes/config.diagnostics.routes.mjs:233-236](), [moode-nowplaying-api.mjs:9-11]()

# Voice & External Integrations




This page covers the three major external integration systems: Alexa voice control, YouTube audio streaming, and moOde display control. These integrations allow the now-playing system to extend beyond traditional web UIs into voice interaction, cloud streaming, and hardware display management.

**Scope:**
- Alexa skill architecture, intent handling, and correction maps
- YouTube proxy system, yt-dlp integration, and playlist expansion
- moOde display push actions, SSH-based configuration, and wake-on-play logic

**Related pages:**
- For radio station integration, see [Radio Stations](#4.5)
- For podcast RSS integration, see [Podcast Management](#4.4)
- For API architecture details, see [Backend API](#8)

---

## Alexa Voice Control

The Alexa integration enables voice commands to control moOde playback through an Alexa skill. The skill uses a custom interaction model with multiple intents for playing artists, albums, playlists, and controlling transport.

### Architecture Overview

```mermaid
graph TB
    AlexaDevice["Alexa Device<br/>(Echo, etc)"]
    AlexaService["Amazon Alexa Service"]
    PublicEndpoint["Public Domain<br/>(configured in alexa.html)"]
    
    subgraph "Now-Playing Backend :3101"
        AlexaRoutes["/alexa/* Routes"]
        AlexaWasPlaying["/alexa/was-playing<br/>State Snapshot"]
        AlexaIntent["/alexa/intent<br/>Intent Handler"]
        AlexaCorrectionMaps["Correction Maps<br/>(artist/album/playlist aliases)"]
    end
    
    subgraph "Runtime Config"
        ConfigJSON["now-playing.config.json"]
        AlexaConfig["config.alexa<br/>- enabled<br/>- publicDomain"]
        AliasMaps["config.alexa.corrections<br/>- artistAliases<br/>- albumAliases<br/>- playlistAliases"]
    end
    
    subgraph "MPD Integration"
        MPDClient["MPD Client<br/>(mpc commands)"]
        MPDStickers["MPD Sticker DB<br/>(ratings)"]
    end
    
    AlexaDevice -->|"Voice command"| AlexaService
    AlexaService -->|"HTTPS request"| PublicEndpoint
    PublicEndpoint -->|"Proxy to :3101"| AlexaRoutes
    
    AlexaRoutes --> AlexaIntent
    AlexaRoutes --> AlexaWasPlaying
    
    AlexaIntent --> AlexaCorrectionMaps
    AlexaIntent --> MPDClient
    AlexaIntent --> MPDStickers
    
    AlexaCorrectionMaps --> AliasMaps
    AliasMaps --> ConfigJSON
    AlexaConfig --> ConfigJSON
    
    AlexaWasPlaying -->|"Stores last state"| ConfigJSON
```

**Sources:** [README.md:5-7](), [alexa.html:1-192](), [docs/03-alexa.md:1-163]()

### Interaction Model & Intents

The Alexa skill uses a custom interaction model with multiple intent types. Each intent handles specific voice command patterns.

| Intent Name | Purpose | Example Utterances |
|------------|---------|-------------------|
| `NowPlayingIntent` | Query current track | "what's playing", "what song is this" |
| `PlayArtistIntent` | Play tracks by artist | "play artist John Mayer", "play music by Diana Krall" |
| `PlayAlbumIntent` | Play specific album | "play album Continuum", "start the album called Blue" |
| `PlayPlaylistIntent` | Load playlist | "play playlist Chill Mix", "start my playlist Jazz" |
| `PlayHereIntent` | Force local playback | "play John Mayer here", "play playlist Chill Mix here" |
| `VibeThisSongIntent` | Generate Last.fm vibe | "vibe this song", "build a vibe from this track" |
| `ShuffleIntent` | Toggle shuffle | "shuffle on", "turn shuffle off" |
| `RepeatIntent` | Toggle repeat | "repeat on", "repeat mode off" |
| `RateTrackIntent` | Rate current track | "rate this five stars", "thumbs up" |

**Sources:** [docs/03-alexa.md:32-163](), [alexa.html:144-184]()

### Configuration Interface

The `alexa.html` page provides UI for managing Alexa settings:

```mermaid
graph LR
    subgraph "alexa.html UI Controls"
        EnableToggle["Enable Alexa<br/>checkbox"]
        PublicDomain["Public Domain<br/>input field"]
        SaveSettings["Save Settings<br/>button"]
        
        ArtistAliases["Artist Aliases<br/>JSON textarea"]
        AlbumAliases["Album Aliases<br/>JSON textarea"]
        PlaylistAliases["Playlist Aliases<br/>JSON textarea"]
        SaveAliases["Save Manual Edits<br/>button"]
        
        HeardArtists["Recently Heard Artists<br/>display + clear"]
        HeardAlbums["Recently Heard Albums<br/>display + clear"]
        HeardPlaylists["Recently Heard Playlists<br/>display + clear"]
    end
    
    subgraph "Backend Persistence"
        RuntimeAPI["/config/runtime<br/>GET/POST"]
        ConfigStore["config.alexa in JSON"]
        CorrectionsStore["config.alexa.corrections"]
        HeardCache["In-memory cache"]
    end
    
    EnableToggle --> SaveSettings
    PublicDomain --> SaveSettings
    SaveSettings -->|"POST"| RuntimeAPI
    RuntimeAPI --> ConfigStore
    
    ArtistAliases --> SaveAliases
    AlbumAliases --> SaveAliases
    PlaylistAliases --> SaveAliases
    SaveAliases -->|"POST"| RuntimeAPI
    RuntimeAPI --> CorrectionsStore
    
    HeardArtists --> HeardCache
    HeardAlbums --> HeardCache
    HeardPlaylists --> HeardCache
```

**Key configuration fields:**

| Field | Location | Purpose |
|-------|----------|---------|
| `config.alexa.enabled` | Runtime config JSON | Master enable/disable toggle |
| `config.alexa.publicDomain` | Runtime config JSON | Public-facing domain for skill endpoint |
| `config.alexa.corrections.artistAliases` | Runtime config JSON | Map of misheard → correct artist names |
| `config.alexa.corrections.albumAliases` | Runtime config JSON | Map of misheard → correct album names |
| `config.alexa.corrections.playlistAliases` | Runtime config JSON | Map of misheard → correct playlist names |

**Sources:** [alexa.html:74-135](), [docs/03-alexa.md:7-27]()

### Correction Maps Workflow

Alexa voice recognition frequently mishears artist/album/playlist names. The correction map system provides manual override mappings.

```mermaid
sequenceDiagram
    participant User as "User Voice Command"
    participant Alexa as "Alexa Service"
    participant Intent as "/alexa/intent Handler"
    participant Corrections as "Correction Maps"
    participant MPD as "MPD Search"
    
    User->>Alexa: "play artist John Mayor"
    Alexa->>Intent: PlayArtistIntent (artist: "john mayor")
    Intent->>Corrections: Lookup "john mayor" in artistAliases
    
    alt Correction exists
        Corrections-->>Intent: "John Mayer"
        Intent->>MPD: Search for "John Mayer"
    else No correction
        Intent->>MPD: Search for "john mayor"
        MPD-->>Intent: Not found
        Intent-->>User: "Artist not found"
        Note over Intent: Add to heardArtists cache
    end
    
    Note over User: Admin reviews heardArtists
    Note over User: Adds alias: {"john mayor": "John Mayer"}
    User->>Intent: Save correction map
```

**Fix workflow:**

1. Voice command fails or plays wrong content
2. Check "Recently Heard" lists in `alexa.html`
3. Add correction entry: `{"heard": "Correct"}`
4. Click "Save manual JSON edits"
5. Retry voice command

**Sources:** [alexa.html:91-116](), [docs/03-alexa.md:19-23]()

### Was-Playing State

The "was-playing" state enables Alexa to query what was recently playing on the system, even if playback has stopped. This supports follow-up commands like "vibe this song" after the music has paused.

**API endpoint:** `/alexa/was-playing?maxAgeMs=21600000`

**Behavior:**
- Returns the most recent track state within the specified age window (default: 6 hours)
- Used by `loadAlexaWasPlaying()` function in hero transport
- Stores snapshot of track metadata, not live playback state

**Frontend integration:**

```javascript
// hero-transport.js calls this to retrieve recent context
async function loadAlexaWasPlaying() {
  try {
    const r = await fetch(`${apiBase}/alexa/was-playing?maxAgeMs=21600000`, 
                          { cache: 'no-store' });
    if (!r.ok) return null;
    return await r.json().catch(() => null);
  } catch {
    return null;
  }
}
```

**Sources:** [scripts/hero-transport.js:129-137](), [docs/03-alexa.md:28-29]()

### Alexa Mode Queue Behavior

When Alexa initiates playback, the system enters "Alexa mode" which changes queue display behavior:

- Queue head (position 0) represents the track queued to play next
- Different from normal mode where queue head is the currently playing track
- UI detects Alexa mode via `np.alexaMode` flag
- Special handling in hero transport for transport controls

**Sources:** [scripts/hero-transport.js:326-328,399-402](), [docs/03-alexa.md:28-29]()

---

## YouTube Integration

The YouTube integration allows queuing YouTube audio streams to MPD without requiring AirPlay or browser-based playback. It uses a proxy system that resolves YouTube URLs via `yt-dlp` and streams audio through the backend.

### YouTube Proxy Architecture

```mermaid
graph TB
    subgraph "Frontend UI"
        YouTubeTab["youtube.html<br/>(embedded in app.html)"]
        SearchInput["Search Input"]
        URLInput["Direct URL Input"]
        ExpandBtn["Expand Playlist Button"]
        SendBtn["Send to moOde Button"]
    end
    
    subgraph "Backend API :3101"
        YouTubeRoutes["/youtube/* Routes"]
        SearchEndpoint["/youtube/search"]
        ResolveEndpoint["/youtube/resolve"]
        ExpandEndpoint["/youtube/expand"]
        ProxyEndpoint["/youtube/proxy/:id"]
        
        YTDLPWorker["yt-dlp Worker Process<br/>(max 2 concurrent)"]
        ResolveCache["Resolve Cache<br/>(45-minute TTL)"]
        FFmpeg["ffmpeg Transcoder<br/>(audio extraction)"]
    end
    
    subgraph "MPD Integration"
        MPDAdd["mpc add command"]
        MPDQueue["MPD Queue"]
    end
    
    subgraph "External"
        YouTubeAPI["YouTube API<br/>(via yt-dlp)"]
    end
    
    YouTubeTab --> SearchInput
    YouTubeTab --> URLInput
    YouTubeTab --> ExpandBtn
    YouTubeTab --> SendBtn
    
    SearchInput -->|"POST"| SearchEndpoint
    URLInput -->|"POST"| ResolveEndpoint
    ExpandBtn -->|"POST"| ExpandEndpoint
    
    SearchEndpoint --> YTDLPWorker
    ResolveEndpoint --> ResolveCache
    ResolveEndpoint --> YTDLPWorker
    ExpandEndpoint --> YTDLPWorker
    
    YTDLPWorker --> YouTubeAPI
    
    SendBtn -->|"Queue proxy URLs"| MPDAdd
    MPDAdd --> MPDQueue
    
    MPDQueue -->|"Playback request"| ProxyEndpoint
    ProxyEndpoint --> ResolveCache
    ProxyEndpoint --> YTDLPWorker
    YTDLPWorker --> FFmpeg
    FFmpeg -->|"Audio stream"| MPDQueue
```

**Sources:** [docs/17-youtube.md:1-38](), [README.md:88]()

### YouTube Tab UI Controls

The YouTube tab (`youtube.html` embedded in `app.html`) provides controls for searching, resolving, expanding playlists, and queuing tracks.

| Control | Purpose | Backend Endpoint |
|---------|---------|------------------|
| Search field | Query YouTube by text | `POST /youtube/search` |
| "Playlists only" checkbox | Filter search to playlists | `POST /youtube/search?type=playlist` |
| URL input | Direct YouTube URL entry | N/A (client-side) |
| "Resolve" button | Fetch metadata for URL | `POST /youtube/resolve` |
| "Expand" button | Expand playlist into tracks | `POST /youtube/expand` |
| Track checkboxes | Select tracks to queue | N/A (client-side) |
| "Select all" button | Toggle all selectable tracks | N/A (client-side) |
| "Send to moOde" button | Queue selected tracks | `POST /youtube/send` or direct MPD |

**Queue modes:**
- **Append**: Add tracks after current queue
- **Crop**: Keep playing track, remove queue tail, add new tracks
- **Replace**: Clear queue and start from selected tracks

**Sources:** [docs/17-youtube.md:14-28]()

### yt-dlp Stream Resolution

The backend uses `yt-dlp` to resolve YouTube video URLs into streamable audio URLs. This process involves:

1. **Resolve request**: Frontend sends YouTube URL to `/youtube/resolve`
2. **Cache check**: Backend checks 45-minute resolve cache
3. **yt-dlp invocation**: If cache miss, spawn `yt-dlp` worker (max 2 concurrent)
4. **Format selection**: Extract audio-only stream URL (prefer opus/m4a)
5. **Cache storage**: Store resolved URL with TTL
6. **Proxy URL generation**: Return proxy URL like `/youtube/proxy/:id`

**Worker concurrency:**
- Maximum 2 concurrent `yt-dlp` processes
- Additional requests queue until worker slot available
- Prevents resource exhaustion from parallel resolve requests

**Sources:** [docs/17-youtube.md:1-12]()

### Playlist Expansion Workflow

```mermaid
sequenceDiagram
    participant UI as "youtube.html"
    participant API as "/youtube/expand"
    participant YTDLP as "yt-dlp Process"
    participant YouTube as "YouTube API"
    
    UI->>API: POST /youtube/expand<br/>{url: "playlist_url"}
    API->>YTDLP: Spawn yt-dlp --flat-playlist
    YTDLP->>YouTube: Fetch playlist metadata
    YouTube-->>YTDLP: Video list + metadata
    YTDLP-->>API: JSON array of tracks
    
    API->>API: Filter out [Deleted]/[Private]
    API->>API: Mark selectable tracks
    API-->>UI: Track array with metadata
    
    UI->>UI: Render checkboxes
    Note over UI: [Deleted video] rows disabled
    Note over UI: [Private video] rows disabled
    
    UI->>UI: User selects tracks
    UI->>API: POST /youtube/send<br/>{tracks: [...]}
    API->>API: Generate proxy URLs
    API->>API: Call mpc add for each
```

**Filtered tracks:**
- `[Deleted video]` entries are automatically unchecked and disabled
- `[Private video]` entries are automatically unchecked and disabled
- "Select all" button only toggles selectable rows

**Sources:** [docs/17-youtube.md:29-34]()

### Proxy Streaming Flow

When MPD plays a YouTube track, it requests the proxy URL which triggers live stream extraction:

```mermaid
graph LR
    MPD["MPD Playback Engine"]
    ProxyRoute["/youtube/proxy/:id"]
    ResolveCache["Resolve Cache<br/>(45m TTL)"]
    YTDLP["yt-dlp Worker"]
    FFmpeg["ffmpeg<br/>Audio Extraction"]
    Stream["HTTP Audio Stream"]
    
    MPD -->|"GET /youtube/proxy/abc123"| ProxyRoute
    ProxyRoute --> ResolveCache
    
    ResolveCache -->|"Cache hit"| Stream
    ResolveCache -->|"Cache miss"| YTDLP
    
    YTDLP -->|"Resolve stream URL"| FFmpeg
    FFmpeg -->|"Transcode audio"| Stream
    Stream -->|"Audio packets"| MPD
```

**Caching strategy:**
- Resolved stream URLs cached for 45 minutes
- Avoids repeated `yt-dlp` invocations for same video
- Cache miss triggers fresh resolve on-demand
- TTL prevents stale URL playback failures

**Sources:** [docs/17-youtube.md:12-13]()

### Metadata Handling

YouTube tracks queued to MPD carry special metadata that affects now-playing display:

| Metadata Field | Source | Used For |
|---------------|--------|----------|
| `title` | YouTube video title | Now-playing title display |
| `artist` | YouTube channel name | Artist field in UI |
| `album` | N/A (empty or "YouTube") | Album field |
| `albumArtUrl` | YouTube thumbnail URL | Album art display |
| `shareUrl` | Original YouTube URL | Share link in now-playing |
| `isYoutube` | Flag set by backend | Special UI behavior |

**UI detection:**
- Frontend detects YouTube tracks via `np.isYoutube` flag or URL pattern matching
- Shows "YouTube Audio Stream" label in hero transport
- Share links point to YouTube page instead of Apple Music

**Sources:** [docs/17-youtube.md:35-38](), [scripts/hero-transport.js:327-328]()

---

## moOde Display Control

The moOde display control system enables pushing display configurations from the now-playing UI to the moOde hardware display. This uses SSH to modify the moOde `.xinitrc` file, which controls what URL the Chromium kiosk browser loads.

### Push-to-moOde Architecture

```mermaid
graph TB
    subgraph "Now-Playing UI :8101"
        AppHTML["app.html Dashboard"]
        PushPlayerBtn["Push Player to moOde"]
        PushPeppyBtn["Push Peppy to moOde"]
        KioskDesigner["kiosk-designer.html"]
        PushKioskBtn["Push to moOde"]
    end
    
    subgraph "Backend API :3101"
        RuntimeAdmin["/config/runtime-admin Routes"]
        PushPlayerRoute["/config/runtime-admin/push-player"]
        PushPeppyRoute["/config/runtime-admin/push-peppy"]
        PushKioskRoute["/config/runtime-admin/push-kiosk"]
        
        SSHClient["SSH Client<br/>(to moOde host)"]
        XinitrcMod["Modify /home/moode/.xinitrc"]
    end
    
    subgraph "moOde Host :6600"
        Xinitrc["/home/moode/.xinitrc<br/>(chromium --app=URL)"]
        ChromiumKiosk["Chromium Browser<br/>(local display)"]
        DisplayRouter["display.html Router"]
    end
    
    subgraph "Display Modes"
        PlayerHTML["player.html"]
        PeppyHTML["peppy.html"]
        KioskHTML["kiosk.html"]
    end
    
    PushPlayerBtn -->|"POST"| PushPlayerRoute
    PushPeppyBtn -->|"POST"| PushPeppyRoute
    PushKioskBtn -->|"POST"| PushKioskRoute
    
    PushPlayerRoute --> SSHClient
    PushPeppyRoute --> SSHClient
    PushKioskRoute --> SSHClient
    
    SSHClient --> XinitrcMod
    XinitrcMod --> Xinitrc
    
    Xinitrc -->|"Restart X/Chromium"| ChromiumKiosk
    ChromiumKiosk -->|"Load URL"| DisplayRouter
    
    DisplayRouter -->|"Route to Player"| PlayerHTML
    DisplayRouter -->|"Route to Peppy"| PeppyHTML
    DisplayRouter -->|"Route to Kiosk"| KioskHTML
```

**Sources:** [README.md:32-55](), [docs/14-display-enhancement.md:1-50]()

### Display Router (display.html)

The `display.html` page acts as a smart router that reads stored state and switches between different display modes.

**Router behavior:**
1. `display.html` loads in Chromium on moOde display
2. Reads last-pushed mode from backend (Player/Peppy/Kiosk)
3. Redirects to appropriate renderer HTML
4. Applies `?kiosk=1` query parameter for fullscreen layout

**URL patterns:**
- **Router entry point:** `http://<host>:8101/display.html?kiosk=1`
- **Player mode:** Redirects to `player.html?kiosk=1`
- **Peppy mode:** Redirects to `peppy.html?kiosk=1`
- **Kiosk mode:** Redirects to `kiosk.html`

**moOde configuration path:**
- Navigate to: **Configure → Peripherals → Local display → Web UI target URL**
- Set to: `http://<now-playing-host>:8101/display.html?kiosk=1`

**Sources:** [README.md:32-48]()

### SSH-Based .xinitrc Modification

The backend uses SSH to remotely modify the `.xinitrc` file on the moOde host. This file controls which URL Chromium loads at startup.

**Target file:** `/home/moode/.xinitrc` on moOde host

**Modification pattern:**
```bash
# Original line:
chromium-browser --app=http://old-url.com/page.html

# Modified to:
chromium-browser --app=http://<now-playing-host>:8101/display.html?kiosk=1&mode=player
```

**SSH command sequence:**
1. Backup current `.xinitrc` to `.xinitrc.bak.<timestamp>`
2. Read current file contents
3. Replace `--app=` line with new URL
4. Write modified contents back to `.xinitrc`
5. Kill existing Chromium process (moOde will auto-restart it)

**Verification commands:**
```bash