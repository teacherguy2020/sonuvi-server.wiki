Display pages provide full-screen now-playing interfaces optimized for dedicated screens such as Raspberry Pi touchscreens, moOde's built-in display system, or kiosk-mode browsers. These pages are distinct from the main dashboard ([app.html](#2.1)) and mobile controller ([controller.html](#2.4)), focusing on passive display rather than administrative control.

For VU meter displays with PeppyMeter integration, see [Peppy Bridge Display](#2.3). For library browsing in kiosk mode, see [Kiosk Mode](#2.5).

---

## Display Router Architecture

The system uses `display.html` as a smart router that reads a stored profile and loads the appropriate display mode. This allows moOde's display to switch between different renderers without manual URL changes.

### Router Flow Diagram

```mermaid
graph TB
    Start["Browser loads display.html"]
    Fetch["GET /peppy/last-profile<br/>(from runtime-admin.routes.mjs)"]
    Parse["Parse displayMode field"]
    
    ModeMoode["displayMode === 'moode'"]
    ModePlayer["displayMode === 'player'"]
    ModeIndex["displayMode === 'index' or 'webui'"]
    ModePeppy["default / 'peppy'"]
    
    IframeMoode["iframe.src = 'http://moode.local/index.php'"]
    IframePlayer["iframe.src = 'player-render.html?kiosk=1&size={playerSize}&ts={now}'"]
    IframeIndex["iframe.src = 'index.html?kiosk=1&ts={now}'"]
    IframePeppy["iframe.src = 'peppy.html?kiosk=1&skin={skin}&theme={theme}&ts={now}'"]
    
    Start --> Fetch
    Fetch --> Parse
    Parse --> ModeMoode
    Parse --> ModePlayer
    Parse --> ModeIndex
    Parse --> ModePeppy
    
    ModeMoode --> IframeMoode
    ModePlayer --> IframePlayer
    ModeIndex --> IframeIndex
    ModePeppy --> IframePeppy
```

**Sources:** [display.html:14-58]()

### Profile Storage

Display profiles are persisted in `data/peppy-last-push.json` and accessed via the runtime admin API. The profile contains:

| Field | Type | Description |
|-------|------|-------------|
| `displayMode` | string | Router target: 'moode', 'player', 'index', 'peppy' |
| `playerSize` | string | Screen profile for player mode: '1280x400', '1024x600', '800x480', '480x320', '320x240' |
| `skin` | string | Peppy meter skin name (only used in peppy mode) |
| `theme` | string | Peppy theme preset (only used in peppy mode) |
| `url` | string | Full URL of current display (informational) |
| `ts` | number | Timestamp of last update |

**Sources:** [src/routes/config.runtime-admin.routes.mjs:209-231](), [src/routes/config.runtime-admin.routes.mjs:233-278]()

---

## Display Modes Comparison

```mermaid
graph LR
    Router["display.html<br/>Router"]
    
    subgraph "Display Mode Options"
        Moode["moode<br/>Native moOde UI<br/>http://moode.local/index.php"]
        Player["player<br/>Player Render<br/>player-render.html<br/>Size-optimized layouts"]
        Index["index<br/>Full Featured<br/>index.html<br/>Desktop + phone UI"]
        Peppy["peppy<br/>VU Meter Display<br/>peppy.html<br/>Real-time audio visualization"]
    end
    
    Router -->|"reads profile.displayMode"| Moode
    Router --> Player
    Router --> Index
    Router --> Peppy
```

**Sources:** [display.html:32-49]()

### Mode Characteristics

| Mode | Primary Use Case | Features | Screen Size Support |
|------|------------------|----------|---------------------|
| **moode** | Delegate to native UI | Full moOde control panel | All |
| **player** | Size-specific displays | Pre-optimized layouts, fixed dimensions | 5 specific profiles |
| **index** | Universal display | Responsive, phone UI detection, full feature set | All (responsive) |
| **peppy** | VU meter + now-playing | Real-time audio levels, theme system | Screen profiles |

**Sources:** [display.html:32-49]()

---

## Player Render Pages

Two HTML files implement the core display UI: `index.html` (universal) and `player-render.html` (size-optimized). Both share the same structure but differ in CSS approaches.

### Page Structure Diagram

```mermaid
graph TB
    subgraph "HTML Structure (index.html / player-render.html)"
        BgA["div#background-a<br/>(double-buffer layer A)"]
        BgB["div#background-b<br/>(double-buffer layer B)"]
        Content["div#content<br/>(main layout grid)"]
        
        subgraph "Album Art Column"
            ArtWrap["div#album-art-wrapper"]
            ArtBg["div#album-art-bg<br/>(blurred halo)"]
            ArtImg["img#album-art<br/>(static image)"]
            ArtVid["video#album-art-video<br/>(motion art)"]
            ArtInfo["button#art-info-hotspot<br/>(personnel modal trigger)"]
            FavHeart["button#fav-heart<br/>(favorite toggle)"]
        end
        
        subgraph "Text Column"
            Artist["div#artist-name"]
            TitleLine["div#titleLine"]
            TrackTitle["span#track-title"]
            Stars["span#ratingStars"]
            AlbumLink["a#album-link"]
            FileInfo["div#file-info"]
            Personnel["div#personnel-info"]
            NextUp["div#next-up"]
            Progress["div#progress-bar-wrapper"]
            ModeLogo["img#mode-logo"]
        end
        
        Controls["div#phone-controls<br/>(transport buttons)"]
        Modal["div#artist-details-container<br/>(personnel modal)"]
    end
    
    BgA -.-> Content
    BgB -.-> Content
    Content --> ArtWrap
    Content --> Artist
    ArtWrap --> ArtBg
    ArtWrap --> ArtImg
    ArtWrap --> ArtVid
    ArtWrap --> ArtInfo
    ArtWrap --> FavHeart
    Content --> Controls
    Content --> Modal
```

**Sources:** [index.html:54-206](), [player-render.html:54-436]()

---

## Runtime System Architecture

The `scripts/index-ui.js` module manages all dynamic behavior for display pages. It implements a polling-based architecture with multiple subsystems.

### Core Components

```mermaid
graph TB
    subgraph "Polling Timers"
        NowPlayingPoll["NOW_PLAYING_POLL_MS<br/>2000ms<br/>fetchNowPlaying()"]
        NextUpPoll["NEXT_UP_REFRESH_MS<br/>8000ms<br/>fetchNextUp()"]
        RatingPoll["RATING_REFRESH_MS<br/>2000ms<br/>refreshRating()"]
    end
    
    subgraph "State Management"
        TrackState["currentTrackKey<br/>lastAlbumArtKey<br/>currentFile"]
        BgState["bgFront (a/b)<br/>bgUrlFront<br/>bgLoadingUrl"]
        RatingState["currentRating<br/>pendingRating<br/>lastRatingFile"]
        FavState["currentIsFavorite<br/>pendingFavorite"]
    end
    
    subgraph "Rendering Engines"
        BgCrossfade["Background Art Crossfade<br/>updateAlbumArtBackground()"]
        FgArt["Foreground Art<br/>updateAlbumArt()"]
        MotionArt["Motion Art (Video)<br/>setMotionArtVideo()"]
        ProgressAnim["Progress Animation<br/>progressAnim object"]
        PhoneUI["Phone UI Detection<br/>computePhoneUI()"]
    end
    
    subgraph "API Endpoints"
        NPEndpoint["/now-playing"]
        NextEndpoint["/next-up"]
        RatingEndpoint["/rating/current"]
        FavEndpoint["/favorites/toggle"]
        ArtEndpoint["/art/current.jpg"]
        MotionEndpoint["/config/library-health/animated-art/lookup"]
    end
    
    NowPlayingPoll --> NPEndpoint
    NextUpPoll --> NextEndpoint
    RatingPoll --> RatingEndpoint
    
    NPEndpoint --> TrackState
    TrackState --> BgCrossfade
    TrackState --> FgArt
    TrackState --> MotionArt
    
    BgCrossfade --> BgState
    FgArt --> ArtEndpoint
    MotionArt --> MotionEndpoint
    
    RatingPoll --> RatingState
    FavEndpoint --> FavState
```

**Sources:** [scripts/index-ui.js:450-456](), [scripts/index-ui.js:458-510](), [scripts/index-ui.js:656-661]()

### Key State Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `currentTrackKey` | string | Unique ID for current track (triggers art updates) |
| `bgFront` | 'a' \| 'b' | Which background layer is currently visible |
| `bgUrlFront` | string | URL of the currently shown background |
| `bgLoadingUrl` | string | URL being loaded (race guard) |
| `lastAlbumArtKey` | string | Previous track key (change detection) |
| `currentRating` | number | Current track rating (0-5) |
| `pendingRating` | object \| null | Optimistic rating update during POST flight |
| `pendingFavorite` | object \| null | Optimistic favorite update during POST flight |

**Sources:** [scripts/index-ui.js:461-510]()

---

## Size Profiles System

The `player-render.html` page includes CSS overrides for five fixed screen sizes, optimizing layouts for specific hardware targets.

### Size Profile Specifications

```mermaid
graph LR
    subgraph "Size Profiles"
        P1["1280x400<br/>(default)<br/>LED strip displays<br/>Waveshare 12.3inch"]
        P2["1024x600<br/>Raspberry Pi 7inch<br/>Common tablet size"]
        P3["800x480<br/>5inch touchscreen<br/>Budget displays"]
        P4["480x320<br/>3.5inch display<br/>Compact kiosk"]
        P5["320x240<br/>2.8inch display<br/>Minimal footprint"]
    end
    
    Router["player-render.html?size=..."] --> P1
    Router --> P2
    Router --> P3
    Router --> P4
    Router --> P5
```

**Sources:** [player-render.html:53-388]()

### Layout Adaptations by Size

| Size | Album Art | Text Scaling | Controls | Progress Bar Position |
|------|-----------|--------------|----------|-----------------------|
| **1280x400** | 344×344px | 40-34-24px | Fixed bottom: 6 buttons row | Below art (fixed) |
| **1024x600** | 452×452px | 48-40-28px | Fixed bottom: 6 buttons row | Below art (fixed) |
| **800x480** | 344×344px | 40-34-24px | Overlay pill at art bottom | Below art (fixed) |
| **480x320** | 208×208px | 24-22-16px | Overlay pill at art bottom | Below art (fixed) |
| **320x240** | 138×138px | 16-14-11px | Overlay pill, full width | Below art (fixed) |

**Sources:** [player-render.html:53-267](), [player-render.html:280-388]()

### Size Application Flow

```mermaid
sequenceDiagram
    participant Browser
    participant PlayerRender as player-render.html
    participant CSS as Size Profile CSS
    participant Body as body.player-size-*
    
    Browser->>PlayerRender: Load with ?size=800x480
    PlayerRender->>CSS: Parse size parameter
    CSS->>Body: Add class body.player-size-800x480
    Body->>CSS: Apply profile overrides
    Note over CSS,Body: Art: 344×344px<br/>Grid: 360px + 1fr<br/>Text: scaled<br/>Controls: overlay
```

**Sources:** [player-render.html:53-117]()

---

## Boot Sequence and Gating

Display pages implement a boot gate to prevent white-flash or layout shift. The UI remains hidden until the first background art loads.

### Boot Flow Diagram

```mermaid
sequenceDiagram
    participant Browser
    participant HTML as HTML Body
    participant CSS as CSS Layers
    participant JS as index-ui.js
    participant API as Backend
    
    Note over HTML: Initial state: body.booting
    Note over CSS: #content: opacity 0<br/>#background-a/b: opacity 0
    
    Browser->>JS: DOMContentLoaded
    JS->>API: GET /now-playing
    API-->>JS: First track data
    JS->>JS: Extract trackKey
    JS->>API: GET /art/current.jpg
    API-->>JS: Album art blob
    JS->>CSS: Set background-a URL
    JS->>CSS: background-a opacity: 1 (fade in)
    JS->>HTML: Remove body.booting
    JS->>HTML: Add body.ready
    Note over CSS: #content opacity: 1<br/>(UI fades in)
```

**Sources:** [scripts/index-ui.js:676-680](), [styles/index1080.css:55-70](), [index.html:36-44]()

### Boot CSS States

```css
/* Boot gating classes in styles/index1080.css */
body.booting #content {
  opacity: 0;
  transition: opacity 500ms ease;
}

body.booting #background-a,
body.booting #background-b {
  opacity: 0;
}

body.ready #content {
  opacity: 1;
  transition: none;
}
```

**Sources:** [styles/index1080.css:55-70]()

---

## Background Art Crossfade System

The display pages use a double-buffer pattern to smoothly transition backgrounds when tracks change. Two layers (`#background-a` and `#background-b`) alternate as the visible foreground.

### Double-Buffer State Machine

```mermaid
stateDiagram-v2
    [*] --> BufferA_Visible
    
    BufferA_Visible: Front = 'a'<br/>background-a: opacity 1<br/>background-b: opacity 0
    BufferB_Visible: Front = 'b'<br/>background-b: opacity 1<br/>background-a: opacity 0
    
    BufferA_Visible --> LoadingToB: Track change detected<br/>Load new art into background-b
    LoadingToB --> BufferB_Visible: background-b.backgroundImage = newUrl<br/>Fade background-b to opacity 1
    
    BufferB_Visible --> LoadingToA: Track change detected<br/>Load new art into background-a
    LoadingToA --> BufferA_Visible: background-a.backgroundImage = newUrl<br/>Fade background-a to opacity 1
```

**Sources:** [scripts/index-ui.js:474-478]()

### Crossfade Implementation

The system maintains three key variables to manage the double buffer:

```javascript
// State variables from index-ui.js
let bgFront = 'a';      // Which layer is currently visible: 'a' or 'b'
let bgUrlFront = '';    // URL currently shown
let bgLoadingUrl = '';  // URL being loaded (prevents race conditions)
```

When a track changes:
1. **Detect change**: Compare new `trackKey` against `lastAlbumArtKey`
2. **Select buffer**: If `bgFront === 'a'`, load into `#background-b`, else load into `#background-a`
3. **Load image**: Set `backgroundImage` on hidden buffer
4. **Crossfade**: Transition hidden buffer to `opacity: 1` (800ms CSS transition)
5. **Flip state**: Update `bgFront`, `bgUrlFront`

**Sources:** [scripts/index-ui.js:1152-1250]()

### Race Condition Prevention

The `bgLoadingUrl` guard prevents overlapping loads:

```mermaid
graph TB
    TrackA["Track A plays<br/>bgUrlFront = 'urlA'"]
    TrackB["Track B starts<br/>bgLoadingUrl = 'urlB'"]
    TrackC["Track C starts immediately<br/>(rapid skip)"]
    
    CheckLoading{"bgLoadingUrl === 'urlC'?"}
    Load["Load and crossfade to urlC"]
    Skip["Skip (already loading C)"]
    
    TrackA --> TrackB
    TrackB --> TrackC
    TrackC --> CheckLoading
    CheckLoading -->|No| Load
    CheckLoading -->|Yes| Skip
```

**Sources:** [scripts/index-ui.js:1183-1186]()

---

## Now-Playing Data Flow

The display pages poll `/now-playing` every 2 seconds and orchestrate updates across multiple UI elements.

### Polling Cycle

```mermaid
sequenceDiagram
    participant Timer as setInterval(2000ms)
    participant JS as index-ui.js
    participant API as /now-playing
    participant UI as DOM Elements
    
    loop Every 2 seconds
        Timer->>JS: fetchNowPlaying()
        JS->>API: GET /now-playing
        API-->>JS: Payload {state, file, artist, title, album, ...}
        
        JS->>JS: Detect trackKey change
        
        alt Track changed
            JS->>API: GET /art/current.jpg
            API-->>JS: Album art
            JS->>UI: Update foreground art
            JS->>UI: Crossfade background
            JS->>JS: Check motion art enabled
            
            opt Motion art enabled
                JS->>API: GET /config/library-health/animated-art/lookup
                API-->>JS: {hit: {mp4: 'url'}}
                JS->>UI: Load video#album-art-video
            end
        end
        
        JS->>UI: Update artist-name
        JS->>UI: Update track-title
        JS->>UI: Update album-text
        JS->>UI: Update file-info
        JS->>UI: Update progress-bar (animated)
        JS->>UI: Update phone-controls state
    end
```

**Sources:** [scripts/index-ui.js:656-661](), [scripts/index-ui.js:1472-1700]()

### Payload Processing

Key fields extracted from `/now-playing` response:

| Field | Variable | UI Target | Processing |
|-------|----------|-----------|------------|
| `state` | N/A | Transport controls | Sets play/pause icon, control button states |
| `file` | `currentFile` | Track identity | Used for rating/favorite lookups |
| `artist` | N/A | `#artist-name` | Direct text update, truncation handled by CSS |
| `title` | N/A | `#track-title` | Direct text update, truncation handled by CSS |
| `album` | N/A | `#album-text` | Direct text update, may include share icon for Apple Music links |
| `elapsed`, `duration` | `progressAnim.*` | `#progress-fill` | Smooth animation between polls via requestAnimationFrame |
| `rating` | `currentRating` | `#ratingStars` | Rendered as 5 star symbols, optimistic updates for pending POSTs |
| `isFavorite` | `currentIsFavorite` | `#fav-heart` | Heart fill state, optimistic updates for pending POSTs |

**Sources:** [scripts/index-ui.js:1508-1700]()

---

## Motion Art (Video Backgrounds)

When motion art is enabled, the system attempts to load animated album art as video instead of static images.

### Motion Art Resolution Flow

```mermaid
graph TB
    NowPlaying["Now-Playing payload received"]
    CheckEnabled{"motionArtEnabled() ?"}
    CheckApple{"Has appleMusicUrl?"}
    
    CheckLocal["Check local cache<br/>/config/library-health/animated-art/lookup<br/>?artist=...&album=..."]
    LocalHit{"Local H264 exists?"}
    
    CheckRemote["Query api.aritra.ovh<br/>/v1/covers?url={appleMusicUrl}"]
    RemoteHit{"Motion video found?"}
    
    LoadVideo["setMotionArtVideo(mp4Url)<br/>video#album-art-video.src = mp4<br/>video.play()"]
    FallbackStatic["Clear video<br/>Show img#album-art"]
    
    NowPlaying --> CheckEnabled
    CheckEnabled -->|Yes| CheckApple
    CheckEnabled -->|No| FallbackStatic
    
    CheckApple -->|Yes| CheckLocal
    CheckApple -->|No| FallbackStatic
    
    CheckLocal --> LocalHit
    LocalHit -->|Yes| LoadVideo
    LocalHit -->|No| CheckRemote
    
    CheckRemote --> RemoteHit
    RemoteHit -->|Yes| LoadVideo
    RemoteHit -->|No| FallbackStatic
```

**Sources:** [scripts/index-ui.js:304-323](), [scripts/index-ui.js:350-389](), [scripts/index-ui.js:421-445]()

### Video Element Management

When motion art is available:
- Static `img#album-art` is hidden via `display: none`
- `video#album-art-video` is shown and auto-plays
- Video attributes: `muted`, `loop`, `playsinline`, `preload="metadata"`
- If motion art fails or is unavailable, video is hidden and static image is restored

**Sources:** [scripts/index-ui.js:391-445](), [index.html:70](), [index.html:409]()

---

## Mobile/Phone UI Adaptation

The display pages detect phone/mobile contexts and apply responsive layouts. This differs from size profiles (which are fixed) by using runtime detection.

### Phone UI Detection

```mermaid
graph TB
    Detect["computePhoneUI()"]
    
    CheckLock{"window.__PLAYER_RENDER_LOCK_DESKTOP__ ?"}
    GetDims["Read visualViewport dimensions<br/>width, height, aspect ratio"]
    
    CheckEnv["isMobileEnv()<br/>Check userAgentData.mobile<br/>or UA string for iOS/Android"]
    
    CheckSigs["Input signals:<br/>• pointer: coarse<br/>• hover: none<br/>• maxTouchPoints >= 2"]
    
    CheckPort{"Portrait orientation?"}
    CheckNarrow{"Width < 700px?"}
    CheckShort{"Height < 660px?"}
    CheckUltraWide{"Aspect > 2.4 (kiosk)?"}
    CheckVeryShort{"Height < 380px (kiosk)?"}
    
    ResultPhone["body.phone-ui = true"]
    ResultDesktop["body.phone-ui = false"]
    
    Detect --> CheckLock
    CheckLock -->|Yes| ResultDesktop
    CheckLock -->|No| GetDims
    
    GetDims --> CheckEnv
    CheckEnv --> CheckSigs
    CheckSigs --> CheckPort
    
    CheckPort -->|Yes + Mobile| ResultPhone
    CheckPort -->|Yes + Desktop| CheckNarrow
    CheckPort -->|No| CheckUltraWide
    
    CheckNarrow -->|Yes| ResultPhone
    CheckNarrow -->|No| ResultDesktop
    
    CheckUltraWide -->|Yes| ResultPhone
    CheckUltraWide -->|No| CheckVeryShort
    
    CheckVeryShort -->|Yes| ResultPhone
    CheckVeryShort -->|No| ResultDesktop
```

**Sources:** [scripts/index-ui.js:686-788]()

### Phone UI Layout Changes

When `body.phone-ui` is applied:

| Element | Desktop Layout | Phone UI Layout |
|---------|----------------|-----------------|
| `#content` | Flexbox, horizontal | Vertical scroll, centered column |
| `#album-art-wrapper` | Fixed size with `--artSize` | Scaled to viewport width (max 92vw) |
| `#phone-controls` | Hidden | Visible pill with transport buttons |
| `#progress-bar-wrapper` | Absolute positioned | In-flow below art |
| `.text-column` | Flex column alongside art | Stacked in vertical flow |
| `#next-up` | Fixed bottom-right | In-flow with marquee text |

**Sources:** [styles/index1080.css:497-667]()

### Phone Controls Implementation

```html
<!-- Phone controls structure in index.html -->
<div id="phone-controls" aria-label="Playback controls">
  <button class="ctl" id="btn-repeat">...</button>
  <button class="ctl" id="btn-prev">...</button>
  <button class="ctl big" id="btn-play">...</button>
  <button class="ctl" id="btn-next">...</button>
  <button class="ctl" id="btn-shuffle">...</button>
</div>
```

These buttons are styled as pill-shaped overlays in phone mode and hidden otherwise. They proxy to MPD transport commands via backend API routes.

**Sources:** [index.html:149-179](), [styles/index1080.css:579-667]()

---

## API Integration Reference

Display pages communicate with the backend via these primary endpoints:

| Endpoint | Method | Purpose | Poll Frequency |
|----------|--------|---------|----------------|
| `/now-playing` | GET | Track state, metadata, playback position | 2000ms |
| `/next-up` | GET | Next track in queue with thumbnail | 8000ms |
| `/rating/current` | GET | Current track rating (0-5) | 2000ms |
| `/rating/current` | POST | Set current track rating | On user action |
| `/favorites/toggle` | POST | Toggle favorite status | On user action |
| `/art/current.jpg` | GET | Current album art (640×640) | On track change |
| `/art/current_bg_640_blur.jpg` | GET | Blurred background version | On track change |
| `/config/library-health/animated-art/lookup` | GET | Motion art MP4 URL | On track change (if enabled) |
| `/config/runtime` | GET | Feature flags (ratings, personnel, etc.) | Once on load |

**Sources:** [scripts/index-ui.js:194-200](), [scripts/index-ui.js:450-456]()

---

## Configuration and Push Actions

Display pages can be remotely updated via the runtime admin API:

### Push to moOde Display

```mermaid
sequenceDiagram
    participant Client as app.html / peppy.html
    participant API as /config/moode/browser-url
    participant SSH as SSH to moOde
    participant XInit as ~/.xinitrc
    participant Chromium as moOde Display Chromium
    
    Client->>API: POST /config/moode/browser-url<br/>{url: "http://host:8101/display.html?..."}
    API->>SSH: SSH into moOde host
    SSH->>XInit: Rewrite chromium-browser --app=...
    SSH->>Chromium: Refresh browser (various methods)
    Chromium->>Client: Load new display URL
```

This mechanism allows dashboards to push display mode changes to the moOde device without physical access.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:481-553]()

### Display Profile Update

```javascript
// POST /peppy/last-profile updates stored profile
{
  "displayMode": "player",
  "playerSize": "800x480",
  "url": "http://10.0.0.233:8101/player-render.html?kiosk=1&size=800x480&ts=...",
  "ts": 1234567890123
}
```

The next time `display.html` loads, it reads this profile and routes accordingly.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278]()

---

**Primary Sources:**
- [display.html:1-60]()
- [index.html:1-212]()
- [player-render.html:1-436]()
- [scripts/index-ui.js:1-1700]()
- [styles/index1080.css:1-667]()
- [src/routes/config.runtime-admin.routes.mjs:194-553]()

# Peppy Bridge Display




The Peppy Bridge Display is a VU meter visualization system that integrates PeppyMeter audio level data from moOde with a highly customizable now-playing display. It provides real-time needle-based or linear audio visualization combined with track metadata, album art, and transport controls. This page documents the Peppy display architecture, configuration system, rendering pipeline, and integration with moOde.

For general display configuration and push-to-moOde workflows, see [moOde Display Control](#6.3). For theme customization across all interfaces, see [Theme System](#7.1).

---

## System Architecture

The Peppy Bridge consists of three major components: the frontend UI (`peppy.html`), the backend API routes (`/peppy/*`), and the display router (`display.html`) that initializes the correct mode based on stored profile.

### Component Topology

```mermaid
graph TB
    subgraph "moOde Host"
        PeppyMeter["PeppyMeter Service<br/>POST /peppy/vumeter"]
        MPD["MPD :6600"]
    end
    
    subgraph "Now-Playing API :3101"
        VuEndpoint["/peppy/vumeter<br/>Receives VU data"]
        ProfileGet["/peppy/last-profile<br/>GET profile"]
        ProfilePost["/peppy/last-profile<br/>POST profile"]
        LiveRedirect["/peppy/live<br/>302 redirect"]
        NowPlayingAPI["/now-playing<br/>Track metadata"]
    end
    
    subgraph "Web UI :8101"
        DisplayRouter["display.html<br/>Smart router"]
        PeppyHtml["peppy.html<br/>Main UI"]
        AppHtml["app.html<br/>Shell iframe"]
    end
    
    subgraph "Browser Storage"
        LocalStorage["localStorage<br/>peppy.presets.v1"]
    end
    
    subgraph "Filesystem"
        LastPush["data/peppy-last-push.json<br/>Profile persistence"]
    end
    
    PeppyMeter -->|"POST VU levels<br/>~10Hz"| VuEndpoint
    
    DisplayRouter -->|"Fetch profile"| ProfileGet
    ProfileGet -->|"Read"| LastPush
    DisplayRouter -->|"Load peppy.html?skin=...&theme=..."| PeppyHtml
    
    PeppyHtml -->|"Poll VU data<br/>~100ms"| VuEndpoint
    PeppyHtml -->|"Poll track info<br/>2s"| NowPlayingAPI
    PeppyHtml -->|"Save preset"| LocalStorage
    PeppyHtml -->|"Push to moOde"| ProfilePost
    
    ProfilePost -->|"Write profile"| LastPush
    
    AppHtml -->|"Embed or preview"| PeppyHtml
    AppHtml -->|"Push action"| ProfilePost
    
    NowPlayingAPI -->|"Query"| MPD
```

**Sources**: [peppy.html:1-10000](), [display.html:1-60](), [config.runtime-admin.routes.mjs:209-278]()

---

## Configuration Hierarchy

The Peppy system uses a multi-layered configuration model where URL parameters, localStorage presets, and backend-persisted profiles interact to determine the final rendered state.

### Configuration Precedence

```mermaid
graph LR
    UrlParams["URL Query Params<br/>?skin=...&theme=..."]
    LocalPresets["localStorage<br/>peppy.presets.v1"]
    BackendProfile["Backend JSON<br/>peppy-last-push.json"]
    RuntimeState["JavaScript Runtime<br/>currentProfile object"]
    
    UrlParams -->|"Override on load"| RuntimeState
    LocalPresets -->|"Restore on init"| RuntimeState
    BackendProfile -->|"Initialize display.html"| RuntimeState
    RuntimeState -->|"Save preset"| LocalPresets
    RuntimeState -->|"Push to moOde"| BackendProfile
```

**Sources**: [peppy.html:409-461](), [peppy.html:500-589](), [config.runtime-admin.routes.mjs:233-278]()

### Preset System

Presets are named skin/theme/layout combinations stored in `localStorage` under key `peppy.presets.v1`. Each preset contains a complete profile snapshot.

**Built-in Presets** (seeded on first load):
- `builtin:0` - Modern Blue Circular
- `builtin:1` - Matrix Classic Needle
- `builtin:2` - Red Neon Studio
- `builtin:3` - Cassette Linear Classic
- `builtin:4` - Obsidian Ember Matrix
- `builtin:5` - Gray Ghost
- `builtin:6` - Modern Condensed Linear Theme (S)
- `builtin:7` - Inter Tight Studio Linear (L)
- `builtin:8` - Montserrat Circular Clean
- `builtin:9` - Warm Parchment Gold Circular

**Sources**: [peppy.html:245-257](), [peppy.html:590-700]()

---

## Screen Profiles

Screen profiles define stage dimensions, layout mode, and control positioning for different display resolutions.

### Supported Profiles

| Profile Key | Dimensions | Left Column Width | Layout Mode |
|-------------|-----------|-------------------|-------------|
| `1280x400` | 1280×400 | 320px | Compact (art top-left, LED strip, single-row controls) |
| `1024x320` | 1024×320 | 256px | Compact |
| `800x480` | 800×480 | 200px | Standard 2×3 controls |
| `480x320` | 480×320 | 160px | Standard 2×3 controls |

**Profile Application**: The `applyScreenProfile()` function updates CSS custom properties (`--stage-w`, `--stage-h`, `--stage-left-col`) and toggles body class names (`screen-1280x400`, `screen-compact`, etc.).

**Sources**: [peppy.html:413-461](), [peppy.html:79-138]()

### Screen Profile CSS Rules

Compact profiles (1280×400, 1024×320) apply special layout overrides:

- Art frame pinned to top-left with `aspect-ratio: 1 / 1`
- Metadata canvases moved to right column
- Format LED strip repositioned
- Controls condensed to single horizontal row

**CSS Selectors**:
- `body.screen-1280x400` - [peppy.html:79-103]()
- `body.screen-1024x320` - [peppy.html:120-135]()
- `body.screen-compact` - [peppy.html:57-58]()

**Sources**: [peppy.html:79-138]()

---

## Meter Types and Skins

The Peppy system supports two fundamental meter types: **circular** (polar coordinate needle) and **linear** (horizontal bar graph).

### Meter Type Architecture

```mermaid
graph TB
    MeterTypeRadio["Radio Buttons<br/>meterTypeCircular<br/>meterTypeLinear"]
    
    MeterTypeRadio -->|"meterType='circular'"| CircularMode["Circular Mode"]
    MeterTypeRadio -->|"meterType='linear'"| LinearMode["Linear Mode"]
    
    CircularMode --> SkinSelector["Skin Selector<br/>circular skins filtered"]
    LinearMode --> LinearStyleSelector["Linear Style Selector<br/>cassette/continuous/continuous-theme"]
    
    SkinSelector --> ApplyCircularSkin["applyCircularSkin()<br/>Polar transforms"]
    LinearStyleSelector --> ApplyLinearSkin["applyLinearSkin()<br/>Horizontal bar"]
    
    ApplyCircularSkin --> NeedleCanvas["needleCanvas<br/>Render needle arc"]
    ApplyLinearSkin --> LinearCanvas["needleCanvas<br/>Render bar graph"]
```

**Sources**: [peppy.html:266-271](), [peppy.html:1050-1350]()

### Circular Skins

Circular skins define needle geometry, scale markings, and visual style. Key properties:

- `needleLength` - radius from center to tip
- `needleBaseWidth` - width at pivot point
- `needleColor` - fill color
- `scaleStart`, `scaleEnd` - angular range (radians)
- `tickMarks` - array of scale divisions
- `centerX`, `centerY` - pivot coordinates

**Rendering Pipeline**:
1. Clear canvas
2. Draw background gradient or solid fill
3. Draw scale arc/circle
4. Draw tick marks
5. Compute needle angle from VU value
6. Apply polar transform: `x = centerX + cos(angle) * needleLength`
7. Draw needle path

**Sources**: [peppy.html:1050-1250]()

### Linear Skins

Linear skins define horizontal bar appearance and gradient/segmentation behavior.

**Linear Styles** (selected via `#linearStyle` dropdown):
- `cassette` - Segmented bars with gap spacing
- `continuous` - Smooth gradient (green→yellow→red)
- `continuous-theme` - Smooth gradient using theme accent colors

**Rendering Pipeline**:
1. Clear canvas
2. Draw background
3. Compute bar width from VU value
4. If cassette: draw individual segments
5. If continuous: draw gradient-filled rect

**Sources**: [peppy.html:1250-1350](), [peppy.html:286-295]()

---

## VU Meter Integration

The VU meter visualization depends on PeppyMeter running on moOde posting audio level data to the now-playing API.

### VU Data Flow

```mermaid
sequenceDiagram
    participant PeppyMeter as PeppyMeter<br/>moOde Service
    participant API as API :3101<br/>/peppy/vumeter
    participant PeppyUI as peppy.html
    participant Canvas as needleCanvas
    
    Note over PeppyMeter: Audio playback active
    
    loop Every ~100ms
        PeppyMeter->>API: POST /peppy/vumeter<br/>{left, right, timestamp}
        API->>API: Store in memory<br/>vuMeterData object
    end
    
    loop Every ~100ms
        PeppyUI->>API: GET /peppy/vumeter
        API-->>PeppyUI: {left, right, fresh, age}
        PeppyUI->>PeppyUI: Apply sensitivity scaling<br/>applyNeedleSensitivity()
        PeppyUI->>PeppyUI: Apply smoothing filter<br/>averageVuHistory()
        PeppyUI->>Canvas: Render needle position<br/>drawNeedle()
    end
```

**Sources**: [peppy.html:1600-1750](), [README.md:56-76]()

### VU Endpoint Configuration

PeppyMeter must be configured on moOde to POST to the correct endpoint:

**File**: `/etc/peppymeter/config.txt` (on moOde host)

**Required Setting**:
```
data.source = http
http.target = http://<now-playing-host>:3101/peppy/vumeter
```

**Verification**:
```bash
curl -s http://127.0.0.1:3101/peppy/vumeter
```

Expected response when music is playing:
```json
{
  "left": 45,
  "right": 42,
  "fresh": true,
  "age": 83
}
```

**Sources**: [README.md:56-76](), [peppy.html:371-390]()

### Sensitivity Profiles

Sensitivity profiles scale the VU input values to produce appropriate needle deflection for different audio sources.

| Profile | Multiplier | Use Case |
|---------|-----------|----------|
| `low` | 0.6× | High-output devices, loud masters |
| `medium` | 1.0× | Standard (default) |
| `high` | 1.5× | Quiet sources, classical music |

**Implementation**: `applyNeedleSensitivity()` multiplies raw VU values by the selected multiplier before rendering.

**Sources**: [peppy.html:296-306]()

### Smoothing Filters

Smoothing reduces needle jitter by averaging recent VU samples.

| Mode | Window Size | Behavior |
|------|------------|----------|
| `off` | N/A | Direct passthrough |
| `low` | 3 samples | Slight smoothing |
| `medium` | 5 samples | Standard (default) |
| `high` | 8 samples | Heavy smoothing, slower response |

**Implementation**: `averageVuHistory()` maintains a circular buffer and computes rolling average.

**Sources**: [peppy.html:301-306]()

---

## Font Modes and Text Rendering

Peppy supports two rendering pipelines: standard HTML text and canvas-based dot-matrix fonts.

### Font Mode Pipeline

```mermaid
graph TB
    FontModeSelect["Font Mode Selector<br/>#fontMode"]
    
    FontModeSelect -->|"ui-sans"| StandardFonts["Standard Fonts<br/>Inter/System UI"]
    FontModeSelect -->|"ui-sans-condensed"| StandardFonts
    FontModeSelect -->|"inter-tight"| StandardFonts
    FontModeSelect -->|"montserrat"| StandardFonts
    FontModeSelect -->|"dot-matrix"| DotMatrixMode["Dot Matrix Mode"]
    
    StandardFonts --> HtmlText["HTML Text Rendering<br/>.title, .sub elements"]
    
    DotMatrixMode --> ApplyFontMode["applyFontMode('dot-matrix')<br/>body.font-dot class"]
    ApplyFontMode --> CanvasElements["Canvas Elements<br/>artistCanvas<br/>titleCanvas<br/>albumYearCanvas"]
    CanvasElements --> DrawDotMatrix["drawDotMatrixText()<br/>Pixel-perfect 5×7 glyphs"]
```

**Sources**: [peppy.html:273-279](), [peppy.html:1400-1600]()

### Dot Matrix Rendering

Dot-matrix mode uses `DotGothic16Local` web font and custom canvas drawing to simulate LED/LCD pixel aesthetics.

**Canvas Setup**:
- Canvas elements: `#artistCanvas`, `#titleCanvas`, `#albumYearCanvas`, `#fileMetaCanvas`, `#fileMetaCanvas2`
- Background: `--dot-bg` CSS variable
- Dot color: `--dot-dim` (inactive), `--fg` (active)
- Glyph pitch: 2px spacing between characters

**Rendering Steps**:
1. Clear canvas with `--dot-bg`
2. Measure text with `measureText()`
3. Center horizontally
4. Draw each character using loaded font
5. Apply outline effect if `body.font-dot.warm-parchment`

**Sources**: [peppy.html:8-12](), [peppy.html:56-64](), [peppy.html:1400-1600]()

### Font Size Scaling

Font size is controlled by `#fontSize` selector with values `s`, `m`, `l`, `xl`.

| Size | Title Font | Metadata Font |
|------|-----------|---------------|
| `s` | 24px | 14px |
| `m` | 28px | 17px |
| `l` | 32px | 19px |
| `xl` | 36px | 21px |

**Implementation**: `applyFontSize()` updates `.title` and `.sub` CSS rules.

**Sources**: [peppy.html:280-285]()

---

## Theme System

Themes define the complete color palette for the Peppy display, including background, foreground, card fills, and accent colors.

### Theme Token Structure

```javascript
{
  bg: '#05070d',          // Background
  fg: '#e6efff',          // Foreground text
  muted: '#9bb0d3',       // Secondary text
  card: '#0d1422',        // Card primary fill
  card2: '#08101a',       // Card secondary fill
  line: '#22324a',        // Border color
  accent: '#7dd3fc',      // Primary accent
  accent2: '#22c55e',     // Secondary accent
  dotBg: '#06101a',       // Dot matrix background
  dotDim: '#3a516f'       // Dot matrix inactive pixels
}
```

**Built-in Themes**:
- `midnight-blue` (default)
- `blue-neon`, `chill-blue`
- `matrix-green`, `green-neon`
- `red-neon`, `muted-merlot`
- `warm-parchment`, `morning-paper`
- `silver-black`, `obsidian-black`

**Sources**: [peppy.html:474-489]()

### Theme Application

The `applyTheme()` function updates CSS custom properties on `:root`:

```javascript
document.documentElement.style.setProperty('--bg', theme.bg);
document.documentElement.style.setProperty('--fg', theme.fg);
// ... etc
```

Theme changes propagate immediately to all styled elements using `var(--bg)`, `var(--fg)`, etc.

**Sources**: [peppy.html:700-750]()

---

## State Persistence

Peppy profile state is persisted in three locations for different use cases:

### Persistence Architecture

```mermaid
graph LR
    RuntimeState["JavaScript Runtime<br/>currentProfile object"]
    
    RuntimeState -->|"localStorage.setItem()<br/>peppy.presets.v1"| LocalStorage["Browser localStorage"]
    RuntimeState -->|"POST /peppy/last-profile"| BackendAPI["Backend API"]
    BackendAPI -->|"fs.writeFile()"| JsonFile["data/peppy-last-push.json"]
    
    JsonFile -->|"display.html reads"| DisplayRouter["Display Router"]
    LocalStorage -->|"peppy.html init"| RuntimeState
```

**Sources**: [peppy.html:458-460](), [config.runtime-admin.routes.mjs:233-278]()

### localStorage Schema

**Key**: `peppy.presets.v1`

**Value**: Object mapping preset names to profile objects
```json
{
  "My Custom Preset": {
    "skin": "blue-1280",
    "theme": "midnight-blue",
    "meterType": "circular",
    "fontMode": "ui-sans",
    "screenProfile": "1280x400",
    ...
  }
}
```

**Sources**: [peppy.html:500-550]()

### Backend Profile Schema

**Endpoint**: `POST /peppy/last-profile`

**Payload**:
```json
{
  "url": "http://10.0.0.233:8101/display.html?kiosk=1",
  "skin": "blue-1280",
  "theme": "midnight-blue",
  "meterType": "circular",
  "fontMode": "ui-sans",
  "fontSize": "m",
  "linearStyle": "cassette",
  "linearSize": "m",
  "displayMode": "peppy",
  "playerSize": "1280x400",
  "ts": 1709876543210
}
```

**File Path**: `data/peppy-last-push.json`

**Sources**: [config.runtime-admin.routes.mjs:233-278]()

---

## Push-to-moOde Workflow

The "Push skin to moOde" action updates moOde's display URL and persists the current Peppy profile so `display.html` initializes correctly.

### Push Workflow Sequence

```mermaid
sequenceDiagram
    participant User as User<br/>Browser
    participant PeppyUI as peppy.html
    participant API as API :3101
    participant SSH as SSH<br/>moode@moode.local
    participant moOdeDB as moOde SQLite DB
    participant xinitrc as .xinitrc
    participant Chromium as Chromium Kiosk
    
    User->>PeppyUI: Click "Push skin to moOde"
    PeppyUI->>API: POST /peppy/last-profile<br/>{skin, theme, ...}
    API->>API: Write peppy-last-push.json
    
    PeppyUI->>API: POST /config/moode-display/set-url<br/>{url: "...display.html?kiosk=1"}
    API->>SSH: ssh moode@moode.local
    SSH->>moOdeDB: UPDATE cfg_system<br/>SET value='...'<br/>WHERE param='local_display_url'
    SSH->>xinitrc: sed -i 's|--app=.*|--app=...|'
    SSH->>Chromium: pkill chromium-browser
    
    Note over Chromium: moOde watchdog restarts Chromium<br/>with new --app URL
    
    Chromium->>API: GET display.html?kiosk=1
    API->>API: Read peppy-last-push.json
    API-->>Chromium: Redirect to peppy.html?skin=...&theme=...
```

**Sources**: [config.runtime-admin.routes.mjs:550-700](), [peppy.html:2000-2100]()

### SSH Command Details

The push workflow executes these commands via SSH:

1. **Update moOde database**:
   ```bash
   moodeutl -a "local_display_url=$(cat <<EOF
   http://10.0.0.233:8101/display.html?kiosk=1
   EOF
   )"
   ```

2. **Update .xinitrc**:
   ```bash
   sed -i 's|--app=.*|--app=http://10.0.0.233:8101/display.html?kiosk=1|' /home/moode/.xinitrc
   ```

3. **Restart Chromium**:
   ```bash
   pkill chromium-browser
   ```

**Sources**: [config.runtime-admin.routes.mjs:550-650]()

---

## Display Router Logic

The `display.html` router determines which UI to load based on the `displayMode` field in `peppy-last-push.json`.

### Router Decision Tree

```mermaid
graph TB
    Router["display.html<br/>Fetch /peppy/last-profile"]
    
    Router -->|"displayMode='moode'"| MoodeNative["iframe.src =<br/>http://moode.local/index.php"]
    Router -->|"displayMode='player'"| PlayerRender["iframe.src =<br/>player-render.html?kiosk=1&size=..."]
    Router -->|"displayMode='index'"| IndexHtml["iframe.src =<br/>index.html?kiosk=1"]
    Router -->|"displayMode='peppy'"| PeppyHtml["iframe.src =<br/>peppy.html?kiosk=1&skin=...&theme=..."]
    
    PeppyHtml --> LoadSkin["Load skin from profile.skin"]
    PeppyHtml --> LoadTheme["Apply theme from profile.theme"]
```

**Sources**: [display.html:15-56]()

### Fallback Behavior

If `/peppy/last-profile` fetch fails or returns no profile, the router defaults to:
- `displayMode = 'peppy'`
- No skin/theme URL params (peppy.html uses its own defaults)

**Sources**: [display.html:24-31]()

---

## API Endpoints

### GET /peppy/last-profile

**Purpose**: Retrieve the most recently pushed Peppy profile.

**Response**:
```json
{
  "ok": true,
  "profile": {
    "url": "http://10.0.0.233:8101/display.html?kiosk=1",
    "skin": "blue-1280",
    "theme": "midnight-blue",
    "meterType": "circular",
    "fontMode": "ui-sans",
    "ts": 1709876543210
  }
}
```

**Sources**: [config.runtime-admin.routes.mjs:209-217]()

### POST /peppy/last-profile

**Purpose**: Save a new Peppy profile to backend storage.

**Request Body**:
```json
{
  "url": "http://10.0.0.233:8101/display.html?kiosk=1",
  "skin": "blue-1280",
  "theme": "midnight-blue",
  "meterType": "circular",
  "fontMode": "dot-matrix",
  "fontSize": "l",
  "linearStyle": "continuous",
  "linearSize": "m",
  "displayMode": "peppy",
  "playerSize": "1280x400"
}
```

**Response**:
```json
{
  "ok": true,
  "profile": { ... }
}
```

**Sources**: [config.runtime-admin.routes.mjs:233-278]()

### GET /peppy/live

**Purpose**: Redirect to the current display URL (for QR code/shortcut purposes).

**Response**: `302 Found` redirect to the URL stored in `peppy-last-push.json`.

**Fallback**: If no profile exists, redirects to `http://<host>:8101/display.html?kiosk=1`.

**Sources**: [config.runtime-admin.routes.mjs:219-231]()

### GET /peppy/vumeter

**Purpose**: Poll VU meter data posted by PeppyMeter.

**Response**:
```json
{
  "left": 45,
  "right": 42,
  "fresh": true,
  "age": 83
}
```

**Fields**:
- `left`, `right`: VU levels (0-100)
- `fresh`: `true` if data is < 500ms old
- `age`: milliseconds since last update

**Sources**: [peppy.html:371-390](), VU endpoint implementation in main API file

---

## Canvas Rendering Pipeline

All visual elements in Peppy (except HTML text mode) are rendered to canvas elements for pixel-perfect control.

### Canvas Elements

| Canvas ID | Purpose | Default Size |
|-----------|---------|-------------|
| `needleCanvas` | VU meter visualization | 900×208 |
| `artistCanvas` | Artist name | 1200×88 |
| `titleCanvas` | Track title | 1200×88 |
| `albumYearCanvas` | Album + year | 1200×88 |
| `fileMetaCanvas` | File format 1 | 640×24 |
| `fileMetaCanvas2` | File format 2 | 640×24 |

**Sources**: [peppy.html:210-230](), [peppy.html:353-355]()

### Rendering Loop

```mermaid
graph TB
    PollVU["Poll VU endpoint<br/>~100ms interval"]
    PollNP["Poll now-playing<br/>2s interval"]
    
    PollVU --> UpdateVU["Update VU history buffer"]
    UpdateVU --> Smooth["Apply smoothing filter"]
    Smooth --> Sensitivity["Apply sensitivity scaling"]
    Sensitivity --> DrawNeedle["drawNeedle(left, right)<br/>Clear + render"]
    
    PollNP --> CheckTrackChange["Track changed?"]
    CheckTrackChange -->|"Yes"| UpdateText["Update text canvases"]
    CheckTrackChange -->|"No"| Skip["Skip"]
    
    UpdateText --> ClearCanvas["Clear canvas"]
    ClearCanvas --> DrawDotMatrix["drawDotMatrixText()<br/>or measureText()"]
```

**Sources**: [peppy.html:1600-1800]()

---

## Kiosk Mode

When loaded with `?kiosk=1` query parameter, Peppy hides configuration UI elements and displays only the VU meter, album art, metadata, and transport controls.

**Hidden Elements**:
- `#peppySetupCard`
- `#skinOps`
- `#iframeScale`

**CSS Rule**: [peppy.html:65]() - `.heroWrap.kiosk .skinOps { display: none; }`

**Sources**: [peppy.html:411-412](), [peppy.html:234-321]()

---

## Progress Bar Rendering

The progress bar displays track elapsed time using either segmented LED-style bars or a smooth gradient fill.

### Progress Modes

**Segmented Mode**: 24 individual segments with tail pulse animation
```html
<div class="progressSegbar">
  <div class="pseg"></div>
  <div class="pseg"></div>
  ...
  <div class="pseg active tail"></div>
</div>
```

**Gradient Mode** (linear meter): Smooth scaleX transform
```html
<div class="progressSegbar">
  <div class="pfill"></div>
</div>
```

**CSS Classes**:
- `.pseg.active` - Lit segment
- `.pseg.tail` - Last active segment with pulse animation
- `.pfill` - Gradient overlay (linear mode)

**Sources**: [peppy.html:167-179](), [peppy.html:208]()

---

## Integration with App Shell

When embedded in `app.html`, Peppy communicates with the parent shell via `postMessage()` for theme synchronization.

### Theme Bridge

```mermaid
sequenceDiagram
    participant Shell as app.html<br/>Parent window
    participant Peppy as peppy.html<br/>Iframe
    
    Shell->>Shell: User changes theme
    Shell->>Peppy: postMessage({type:'themeChange', tokens:...})
    Peppy->>Peppy: Receive message event
    Peppy->>Peppy: applyThemeTokens(tokens)
    Peppy->>Peppy: Update CSS variables
    
    Note over Peppy: Theme applied without reload
```

**Message Format**:
```javascript
{
  type: 'themeChange',
  tokens: {
    '--theme-bg': '#0c1526',
    '--theme-text': '#e7eefc',
    ...
  }
}
```

**Sources**: [peppy.html:2200-2300]()

---

## Format Indicators

The format indicator strip displays audio file metadata using LED-style indicators.

### Indicator Types

| Indicator | Activates When | CSS Class |
|-----------|---------------|-----------|
| FLAC | `audio` field contains "flac" | `.fmtItem[data-fmt="flac"]` |
| MP3 | `audio` field contains "mp3" | `.fmtItem[data-fmt="mp3"]` |
| DSD | `audio` field contains "dsd" | `.fmtItem[data-fmt="dsd"]` |
| AAC | `audio` field contains "aac" | `.fmtItem[data-fmt="aac"]` |
| HQ | Sample rate ≥ 96kHz | `.fmtItem[data-fmt="hq"]` |
| Lossless | FLAC/DSD/ALAC detected | `.fmtItem[data-fmt="lossless"]` |
| 44.1 | Sample rate = 44.1kHz | `.fmtItem[data-fmt="sr44"]` |
| 48 | Sample rate = 48kHz | `.fmtItem[data-fmt="sr48"]` |
| 96+ | Sample rate ≥ 96kHz | `.fmtItem[data-fmt="sr96"]` |
| 16B | Bit depth = 16 | `.fmtItem[data-fmt="b16"]` |
| 24B+ | Bit depth ≥ 24 | `.fmtItem[data-fmt="b24"]` |
| LIVE | Radio/stream mode | `.fmtItem[data-fmt="live"]` |

**LED States**:
- `.fmtLed` - Inactive (dim)
- `.fmtItem.on .fmtLed` - Active (glowing)

**Sources**: [peppy.html:104-114](), [peppy.html:328-343]()

---

## Transport Controls

Peppy includes full playback controls when not in pure VU-only mode.

### Control Buttons

| Button ID | Function | Icon |
|-----------|----------|------|
| `ctrlRepeat` | Toggle repeat mode | Repeat arrows |
| `ctrlPrev` | Previous track | Double arrow left |
| `ctrlPlay` | Play | Triangle right |
| `ctrlPause` | Pause | Two bars |
| `ctrlNext` | Next track | Double arrow right |
| `ctrlShuffle` | Toggle shuffle | Shuffle icon |

**State Indicators**:
- `.ctrlBtn.lit` - Active state (shuffle on, repeat on)
- `.ctrlBtn.tap` - Touch feedback animation

**Sources**: [peppy.html:344-351](), [peppy.html:154-158]()

---

## Troubleshooting

### VU Needles Not Moving

**Symptoms**: Album art loads, metadata updates, but needles stay at zero.

**Diagnosis**:
1. Check `/peppy/vumeter` response:
   ```bash
   curl http://127.0.0.1:3101/peppy/vumeter
   ```
2. Verify `fresh: true` and non-zero levels during playback
3. Check PeppyMeter config on moOde:
   ```bash
   ssh moode@moode.local
   grep http.target /etc/peppymeter/config.txt
   ```

**Fix**: Update `/etc/peppymeter/config.txt` to point to correct API host.

**Sources**: [README.md:56-76](), [peppy.html:234-238]()

### Profile Not Persisting After Push

**Symptoms**: Display reverts to old profile after moOde reboot.

**Diagnosis**: Check `data/peppy-last-push.json` exists and is readable by API process.

**Fix**: Ensure data directory has correct permissions:
```bash
mkdir -p data
chmod 755 data
```

**Sources**: [config.runtime-admin.routes.mjs:197-198]()

### Canvas Text Not Rendering

**Symptoms**: Metadata canvases appear blank.

**Diagnosis**: Check browser console for font loading errors or canvas context errors.

**Fix**: Ensure `assets/fonts/DotGothic16-Regular.ttf` is accessible and CORS headers allow font loading.

**Sources**: [peppy.html:8-12]()