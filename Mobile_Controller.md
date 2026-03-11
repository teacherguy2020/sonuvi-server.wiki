The mobile controller provides a touch-optimized interface for controlling the now-playing system from smartphones and tablets. It consists of two primary views: `controller.html` (home dashboard) and `controller-now-playing.html` (full player), both designed with mobile-first gestures, PWA capabilities, and responsive layouts.

For desktop dashboard functionality, see [Main Dashboard (app.html)](#2.1). For display-optimized interfaces, see [Display Pages](#2.2).

---

## Architecture & Navigation

The mobile controller implements a dual-view architecture with animated transitions and gesture-driven navigation.

```mermaid
graph TB
    subgraph "Entry Points"
        Controller["controller.html<br/>Home Dashboard"]
        NowPlaying["controller-now-playing.html<br/>Full Player"]
    end
    
    subgraph "Navigation Routes"
        Controller -->|"Tap NP card"| NowPlaying
        Controller -->|"Library rows"| KioskPages["controller-{artists,albums,...}.html<br/>Browsing Pages"]
        NowPlaying -->|"Back button (›)"| Controller
        Controller -->|"Quick search"| QueueActions["Queue Add/Play"]
    end
    
    subgraph "Shared Infrastructure"
        ProfileMgmt["Profile Management<br/>localStorage + backend sync<br/>MOBILE_PROFILE_KEY"]
        ThemeEngine["Theme & Palette Engine<br/>applyPalette()<br/>15 color presets"]
        GestureSystem["Gesture Handlers<br/>Pull-to-refresh<br/>Swipe rail navigation"]
        ModalStack["Modal System<br/>Album/Queue/Artist modals"]
    end
    
    Controller --> ProfileMgmt
    NowPlaying --> ProfileMgmt
    Controller --> ThemeEngine
    NowPlaying --> ThemeEngine
    Controller --> GestureSystem
    NowPlaying --> GestureSystem
    Controller --> ModalStack
    NowPlaying --> ModalStack
    
    subgraph "Backend Integration"
        API["/now-playing<br/>/config/runtime<br/>/config/controller-profile<br/>/config/diagnostics/playback"]
    end
    
    Controller -->|"Poll NP state<br/>3.5s interval"| API
    NowPlaying -->|"Poll NP state<br/>2s interval"| API
```

**Sources:** [controller.html:1-1622](), [controller-now-playing.html:1-1090]()

---

## controller.html — Home Dashboard

The home dashboard provides quick access to all library sections, a compact now-playing card, and a "Recently Added" rail for quick content access.

### UI Structure

```mermaid
graph TB
    subgraph "Main Layout Grid"
        NPCard["Now Playing Card<br/>#art, #line1, #line2<br/>64×64px thumbnail<br/>.npCtrls mini transport"]
        QuickSearch["Quick Search Input<br/>#homeQuickSearch<br/>#homeQuickResults dropdown<br/>quickIndex array"]
        LibList["Library Navigation List<br/>#libraryList<br/>8 navigation rows"]
        RecentRail["Recently Added Rail<br/>#recentRail<br/>Horizontal scroll<br/>recentItems array"]
    end
    
    subgraph "Modal Overlays"
        AlbumModal["Album Modal<br/>#recentAlbumModal<br/>.albumCard<br/>Track listing + actions"]
        MiniMenu["Context Menu<br/>#recentAlbumMenu<br/>Open/Play/Shuffle actions"]
    end
    
    NPCard -->|"Tap"| NowPlayingNav["Navigate to<br/>controller-now-playing.html"]
    NPCard -->|"Long press"| PlaybackToggle["sendPlayback('toggle')"]
    QuickSearch -->|"Type query"| SearchResults["renderHomeQuickResults()<br/>Filter artists/albums/playlists"]
    LibList -->|"Tap row"| PageNav["openPage()<br/>navigateWithSlide()"]
    RecentRail -->|"Tap thumb"| AlbumModal
    RecentRail -->|"Tap ••• button"| MiniMenu
    RecentRail -->|"Swipe up/down"| CycleSource["cycleRecentSource()<br/>albums → podcasts → playlists → radio"]
```

**Sources:** [controller.html:18-191](), [controller.html:207-289](), [controller.html:292-330]()

### Now Playing Card

The compact now-playing card displays current track state with an embedded mini transport control set.

| Element | Purpose | Update Mechanism |
|---------|---------|------------------|
| `#art` | Album art thumbnail (64×64px) | `refreshNowPlayingCard()` every 3.5s |
| `#line1` | Artist • Title | Concatenated from `/now-playing` response |
| `#line2` | Album name | Direct from `/now-playing` response |
| `#eqOverlay` | Animated EQ bars | Shown when `state === 'play'` |
| `#npCtrls` | Mini transport buttons | `.is-awake` class for 3.2s after interaction |

The now-playing card supports tap-to-open and long-press-to-toggle interactions:

**Sources:** [controller.html:207-239](), [controller.html:554-602](), [controller.html:1220-1371]()

### Quick Search System

The quick search provides instant filtering across artists, albums, and playlists using an in-memory index.

```mermaid
sequenceDiagram
    participant User
    participant Input as "#homeQuickSearch"
    participant Index as "quickIndex[]"
    participant Results as "#homeQuickResults"
    participant API as "Backend API"
    
    Note over Index: loadHomeQuickIndex() on startup
    Index->>API: GET /config/queue-wizard/options
    Index->>API: GET /config/queue-wizard/playlists
    Index->>API: GET /config/library-health/albums
    API-->>Index: Merge into unified index
    
    User->>Input: Type query
    Input->>Index: Filter by .search field
    Index-->>Results: Render up to 50 matches
    
    User->>Results: Click ▶ (play) or ＋ (add)
    Results->>API: tracksForQuick(type, value, artist)
    Results->>API: POST /config/queue-wizard/apply
    API-->>Results: Queue updated
    Results-->>User: Visual feedback (.pending → .done)
```

**Quick search index structure:**
- `{ type: 'artist', value: string, search: string }`
- `{ type: 'album', value: string, artist: string, search: string }`
- `{ type: 'playlist', value: string, search: string }`

**Sources:** [controller.html:241-246](), [controller.html:1143-1219]()

### Recently Added Rail

The recently added rail displays horizontal-scrolling thumbnails with four source modes: albums, podcasts, playlists, radio.

**Rail sources and loading:**

| Source | Endpoint | Item Structure | Sorting |
|--------|----------|----------------|---------|
| `albums` | `/config/library-health/albums` | `{ kind:'album', album, artist, art }` | By `addedTs` descending |
| `podcasts` | `/podcasts` | `{ kind:'podcast', title, art, rss }` | By most recent episode added |
| `playlists` | `/config/queue-wizard/playlists` | `{ kind:'playlist', playlist, title, art }` | API order |
| `radio` | `/config/queue-wizard/radio-favorites` | `{ kind:'radio', title, url, art }` | Favorites order |

**Interaction modes:**
- **Tap thumbnail**: Opens album modal (albums/playlists/podcasts) or plays station (radio)
- **Tap ••• button**: Opens context menu with Open/Play/Shuffle actions
- **Swipe up/down**: Cycles to next/previous source mode
- **Peek preview**: Dragging vertically shows ghost preview of next source

**Sources:** [controller.html:259-269](), [controller.html:604-927](), [controller.html:1394-1439]()

### Album Modal

The album modal provides track-level actions for albums, playlists, and podcasts.

```mermaid
graph LR
    Trigger["Rail thumbnail tap<br/>or menu 'Open'"]
    
    Trigger --> FetchTracks["fetchAlbumTracks()<br/>or fetchPlaylistTracks()<br/>or fetchPodcastEpisodeTracks()"]
    
    FetchTracks -->|"POST /config/queue-wizard/preview"| Tracks["recentModalCtx.tracks[]"]
    
    Tracks --> Render["openRecentAlbumModal()<br/>Populate #recentAlbumTracks<br/>Track rows with ▶/＋ buttons"]
    
    Render --> Actions["User Actions"]
    
    Actions --> Append["Append album<br/>sendPlayback('addalbum',{mode:'append'})"]
    Actions --> Crop["Add album (crop)<br/>sendPlayback('addalbum',{mode:'crop'})"]
    Actions --> Replace["Replace with album<br/>sendPlayback('addalbum',{mode:'replace'})"]
    Actions --> TrackPlay["Track ▶<br/>sendPlayback('playfile',{file})"]
    Actions --> TrackAdd["Track ＋<br/>sendPlayback('addfile',{file})"]
```

**Modal context structure:**
- `recentModalCtx.kind`: `'album'` | `'playlist'` | `'podcast'`
- `recentModalCtx.album`, `.artist`: Album identification
- `recentModalCtx.playlist`: Playlist name
- `recentModalCtx.tracks[]`: Array of `{ title, file, date?, downloadedAt? }`

**Sources:** [controller.html:277-289](), [controller.html:929-1010](), [controller.html:1516-1549]()

---

## controller-now-playing.html — Full Player View

The full player provides an immersive now-playing experience optimized for portrait mobile screens.

### Layout System

The phone-ui layout uses CSS Grid to create a scrollable, in-flow design that avoids Safari toolbar issues.

```mermaid
graph TB
    subgraph "CSS Grid Layout (.phone-ui)"
        Back["#cnpBack<br/>Back button (›)<br/>grid-area: back"]
        Art["#album-art-wrapper<br/>min(85vw, 420px)<br/>grid-area: art"]
        Progress["#progress-bar-wrapper<br/>grid-area: progress"]
        Artist["#artist-name<br/>grid-area: artist"]
        Title["#titleLine<br/>grid-area: title"]
        Stars["#ratingRow<br/>grid-area: stars<br/>Conditional on .show-rating-row"]
        Album["#album-link<br/>grid-area: album"]
        File["#file-info<br/>grid-area: file"]
        Controls["#phone-controls<br/>grid-area: controls<br/>Transport buttons"]
        NextUp["#next-up<br/>grid-area: nextup"]
    end
    
    Art --> Video["#album-art-video<br/>Motion art support"]
    Art --> Hotspot["#art-info-hotspot<br/>Personnel modal trigger"]
    Art --> Heart["#fav-heart<br/>Favorite toggle"]
    
    Controls --> Ring["#activeCtlRing<br/>Golden animated ring<br/>Tracks active button"]
    Controls --> Buttons["7 transport buttons<br/>Brass ring styling"]
```

**Landscape adaptation:**  
When `orientation: landscape` and `max-height: 520px`, the grid switches to a two-column layout with art on the left (48% width) and controls/metadata on the right.

**Sources:** [controller-now-playing.html:71-336](), [controller-now-playing.html:498-627]()

### Brass Ring Control Design

Transport controls use a distinctive "brass ring" gradient border treatment with an active ring indicator.

**Control button styling:**
- **Border**: 2px transparent border with conic gradient border-box
- **Background**: Linear gradient `#8f6a2a` with polished metal effect
- **Hover/Active**: Glowing box-shadow with golden color `rgba(255,193,44,0.46)`
- **Tap feedback**: `.tapPulse` class adds enhanced glow for 240ms

**Active Control Ring (`#activeCtlRing`):**
- Animates position to track the active button (usually `#btn-play`)
- Contains three layers:
  - `.glow`: Blurred golden halo
  - `.spin`: Rotating conic gradient border (9s animation)
  - `.plate`: Brass-colored background plate
- `#activeCtlSymbol`: Shows ▶ or ❚❚ based on play state

**Sources:** [controller-now-playing.html:138-305](), [controller-now-playing.html:852-909]()

### Album Interaction Modes

The album line supports two interaction modes based on track type:

```mermaid
graph TB
    AlbumLink["#album-link button"]
    
    AlbumLink --> SyncState["syncAlbumTapState()<br/>Runs every 900ms"]
    
    SyncState --> IsRadio{"isRadio or<br/>isYoutube or<br/>linkUrl exists?"}
    
    IsRadio -->|Yes| ExternalMode["dataset.npTapMode = 'external'<br/>Open shareUrl in new tab"]
    
    IsRadio -->|No| LocalCheck{"hasStreamFlags<br/>and isLocal?"}
    
    LocalCheck -->|Yes| LocalMode["dataset.npTapMode = 'local'<br/>Open album modal"]
    
    LocalCheck -->|No| UnknownMode["dataset.npTapMode = 'unknown'<br/>Prevent accidental tap"]
    
    LocalMode --> FetchAlbum["fetchAlbumTracks(album, artist)<br/>Preview filter by album/artist"]
    FetchAlbum --> Modal["Open #npAlbumModal<br/>Track listing + actions"]
```

**Album modal actions:**
- **Append album**: `sendPlayback('addalbum', {mode:'append'})`
- **Add album (crop)**: `sendPlayback('addalbum', {mode:'crop'})`
- **Replace with album**: `sendPlayback('addalbum', {mode:'replace'})`
- **Track ▶ / ＋**: Individual track play/add

**Sources:** [controller-now-playing.html:939-1087]()

### Next-Up Display

The next-up display shows upcoming track information and doubles as a live queue trigger.

**Display components:**
- `#next-up-img`: Thumbnail with loading spinner (`#nextUpSpin`)
- `#next-up-text`: Marquee text showing artist and title
- Tap action: Opens live queue modal in iframe

**Queue modal integration:**
```javascript
openQueue = (ev) => {
  frame.setAttribute('src', `controller-queue.html?embedded=1&ts=${Date.now()}`);
  modal.classList.add('open');
}
```

**Sources:** [controller-now-playing.html:573-581](), [controller-now-playing.html:676-681](), [controller-now-playing.html:911-936]()

### Podcast Seek Controls

When playing podcasts, inline seek buttons appear for time-skipping.

**Seek button display:**
- `.podSeekInline` class: Golden brass-styled buttons
- `#btn-seek-back-inline`: ↺15 (back 15 seconds)
- `#btn-seek-fwd-inline`: 30↻ (forward 30 seconds)
- Visibility: `body.is-podcast .podSeekInline { display: inline-flex; }`

**Action:**
Both buttons send `/config/diagnostics/playback` requests with `action: 'seekcur'` and appropriate offset values.

**Sources:** [controller-now-playing.html:134-136](), [controller-now-playing.html:562-566]()

---

## Gesture System

Both controller pages implement comprehensive touch gesture handling for mobile-optimized interactions.

### Pull-to-Refresh

Standard pull-to-refresh gesture reloads the page when pulled down from the top.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Tracking: touchstart at scrollTop=0
    Tracking --> Idle: touchcancel
    Tracking --> Armed: touchmove dy > 80px
    Armed --> Idle: touchend
    Armed --> Reload: touchend (pull distance met)
    Reload --> [*]: location.reload()
    
    note right of Armed: Threshold: 80px vertical drag
    note right of Tracking: Resets if scroll position changes
```

**Implementation:**
- Monitors `touchstart` at `scrollTop === 0`
- Arms refresh when vertical drag exceeds 80px
- Executes `location.reload()` on `touchend` if armed

**Sources:** [controller.html:1586-1619](), [controller-now-playing.html:743-776]()

### Rail Swipe Navigation (controller.html)

The recently added rail supports vertical swipe gestures to cycle between content sources.

**Gesture flow:**
1. **touchstart**: Record `__railTouchStartY`, add `.rail-touch-lock` to body
2. **touchmove**: Calculate `dy = clientY - startY`
   - If `|dy| > 12` and `|dy| > |dx| * 1.1`: Enter peek mode
   - Apply `rail.style.transform = translateY(${dy * 0.35}px)`
   - Render peek preview with `renderPeekRow(step)`
3. **touchend**: If `|dy| > 36` and `|dy| > |dx| * 1.2`: Execute `cycleRecentSource()`

**Peek preview:**
Shows ghost thumbnails of the next source mode (albums → podcasts → playlists → radio) during drag.

**Sources:** [controller.html:1397-1439]()

### Now Playing Card Press (controller.html)

The now-playing card supports both tap and long-press interactions.

| Gesture | Duration | Action |
|---------|----------|--------|
| Tap | < 520ms | Navigate to `controller-now-playing.html` |
| Long press | ≥ 520ms | Toggle play/pause via `sendPlayback('toggle')` |
| Tap + move > 12px | N/A | Cancel press (scroll intent) |

**Kiosk mode tap behavior:**
- Single tap: Push player mode to moOde display
- Double tap: Push peppy mode to moOde display

**Sources:** [controller.html:1220-1371]()

---

## Modal System

Both controller pages use a shared modal pattern for overlays.

### Modal Types

```mermaid
graph TB
    subgraph "controller.html Modals"
        AlbumM1["#recentAlbumModal<br/>.albumModal overlay<br/>Album/playlist/podcast details"]
        MiniM["#recentAlbumMenu<br/>.miniMenu dropdown<br/>Context actions"]
        KioskP["#kioskPane<br/>Embedded iframe panel<br/>1280x400 mode only"]
    end
    
    subgraph "controller-now-playing.html Modals"
        AlbumM2["#npAlbumModal<br/>.albumModal overlay<br/>Album details"]
        QueueM["#npQueueModal<br/>.queueModal overlay<br/>Live queue iframe"]
        ArtistM["#artist-details-container<br/>Personnel panel<br/>Triggered by art hotspot"]
        PodcastM["#modalOverlay<br/>.modalOverlay<br/>Podcast episode list"]
    end
    
    AlbumM1 -->|"Shared CSS"| CommonStyles["styles/controller-modals.css<br/>Modal styling"]
    AlbumM2 -->|"Shared CSS"| CommonStyles
```

**Modal lifecycle pattern:**
1. **Open**: `modal.classList.add('open')`, `setAttribute('aria-hidden', 'false')`
2. **Populate**: Set innerHTML for dynamic content (track listings, etc.)
3. **Close**: `modal.classList.remove('open')`, reset iframe src to `about:blank`

**Backdrop dismiss:**
All modals support clicking the backdrop (`ev.target === modal`) to close.

**Sources:** [controller.html:108-125](), [controller-now-playing.html:375-395](), [controller-now-playing.html:442]()

### Album Modal Reuse Pattern

The album modal structure is reused for albums, playlists, and podcasts with context-sensitive labeling.

```javascript
// Modal context drives button labels and actions
recentModalCtx = {
  kind: 'album' | 'playlist' | 'podcast',
  album: string,
  artist: string,
  art: string,
  playlist: string,
  title: string,
  rss: string,
  tracks: Array<{ title, file, date?, downloadedAt? }>
}
```

**Button text adaptation:**
- Album: "Append album" / "Add album (crop)" / "Replace with album"
- Playlist: "Add playlist" / (hide crop) / "Play playlist"
- Podcast: "Add newest episode" / (hide crop) / "Play newest episode"

**Sources:** [controller.html:619-620](), [controller.html:963-1010]()

---

## Kiosk Mode (1280×400 Landscape)

Controller.html supports a specialized kiosk mode for 1280×400 landscape displays.

### Layout Transformation

```mermaid
graph TB
    subgraph "Query Parameter Detection"
        URL["?kiosk=1 or<br/>?profile=1280x400"]
        EditorFlag["?edit=1 (designer mode)"]
    end
    
    subgraph "CSS Grid Layout"
        Grid["#kioskCanvas<br/>3-column grid<br/>332px | 300px | 1fr"]
        NPArea["Now Playing (left)<br/>318×318px art<br/>Mini transport visible"]
        SearchArea["Quick Search (top-mid)<br/>Library list below"]
        RecentArea["Recently Added (right)<br/>4×2 grid layout"]
    end
    
    subgraph "Kiosk Pane System"
        Pane["#kioskPane<br/>Slides over recent area<br/>Embedded iframe"]
        LibRow["Library row click"]
    end
    
    URL --> ApplyClass["body.kiosk1280"]
    EditorFlag --> EditorClass["body.kioskEditor"]
    ApplyClass --> Grid
    LibRow --> Pane
    Pane --> IframeLoad["Load controller-{page}.html<br/>?embedded=1"]
```

**Grid areas:**
- `grid-template-areas: 'np search recent' 'np list recent'`
- `grid-template-columns: 332px 300px minmax(0,1fr)`
- Row gap: 8px, Column gap: 7px

**Recent rail transformation:**
- Switches from horizontal scroll to 4×2 grid
- `grid-auto-columns: calc((100% - 24px)/4)`
- `grid-template-rows: repeat(2, minmax(0,1fr))`

**Sources:** [controller.html:133-189](), [controller.html:296-301]()

### Kiosk Designer Controls

When `?edit=1` is present, designer controls enable preview and push-to-moOde functionality.

**Designer UI (`#kioskCtl`):**
- Size selector: Switch between 1280×400, default, and now-playing
- Push button: Sends display URL to moOde via `/config/moode/browser-url`
- Status indicator: Shows push result or error

**Profile sync on push:**
Current theme and color preset from local profile are mirrored to the pushed display URL.

```javascript
relUrl.searchParams.set('theme', String(profile.theme || 'auto'));
relUrl.searchParams.set('colorPreset', String(profile.colorPreset || 'ocean'));
relUrl.searchParams.set('recentSource', String(profile.recentSource || 'albums'));
```

**Sources:** [controller.html:195-205](), [controller.html:475-523]()

---

## Theme & Customization

Both controller pages share a unified theme and palette system stored in local storage and synced to the backend.

### Profile Structure

```javascript
// localStorage key: 'nowplaying.mobile.profile.v1'
MOBILE_DEFAULT_PROFILE = {
  devicePreset: 'iphone17',
  theme: 'auto',  // 'light' | 'dark' | 'auto'
  layout: 'home-rail',
  showRecent: true,
  recentSource: 'albums',  // 'albums' | 'podcasts' | 'playlists' | 'radio'
  colorPreset: 'ocean',  // 15 preset names
  recentCount: 18
}
```

**Profile persistence flow:**
1. URL parameter `?profile=<base64>` overrides local storage
2. `parseProfile()` merges URL → localStorage → defaults
3. `persistControllerProfile()` writes to localStorage + `POST /config/controller-profile`
4. `loadServerProfile()` syncs from server on page load

**Sources:** [controller.html:292-359]()

### Color Palette System

The `applyPalette(name, themeMode)` function applies one of 15 color presets with light/dark theme support.

**Available presets:**
`ocean`, `violet`, `mint`, `amber`, `black`, `orange`, `midnight`, `slate`, `mono`, `sunset`, `sunrise`, `rose`, `lavender`, `emerald`, `forest`

**CSS custom properties set:**
- `--accent`: Primary accent color
- `--surface`: Background color
- `--line`: Border color
- `--text`: Text color
- `--muted`: Muted text color
- `--quick-bg`: Quick search input background
- `--quick-line`: Quick search border
- `--quick-bg-menu`: Quick search dropdown background (with alpha)

**Light mode adaptation:**
- Detects `prefers-color-scheme: light` when `theme === 'auto'`
- Applies lighter palette from `lightMap` with 20% accent blending via `blendHex()`

**Sources:** [controller.html:387-458]()

---

## State Management

The mobile controller maintains state across three layers: local storage, in-memory runtime, and backend sync.

### Profile Sync Architecture

```mermaid
sequenceDiagram
    participant Page as "Controller Page"
    participant LS as "localStorage"
    participant Mem as "profile object"
    participant API as "Backend API"
    
    Note over Page: Page load
    Page->>Page: parseProfile()
    Page->>LS: Read MOBILE_PROFILE_KEY
    Page->>Mem: Merge with MOBILE_DEFAULT_PROFILE
    Page->>Page: applyProfileUi()
    
    Note over Page: Background sync
    Page->>API: GET /config/controller-profile
    API-->>Page: { ok, profile }
    Page->>Mem: Merge server profile
    Page->>LS: Update localStorage
    Page->>Page: applyProfileUi()
    
    Note over Page: User changes setting
    Page->>Mem: Update profile.recentSource
    Page->>Page: applyProfileUi()
    Page->>Page: loadRecentlyAdded()
    Page->>LS: localStorage.setItem()
    Page->>API: POST /config/controller-profile { profile }
```

**Profile change triggers:**
- Rail swipe gesture: `cycleRecentSource()` updates `recentSource`
- Designer controls: Push button updates theme/color parameters
- URL parameters: Override profile values on navigation

**Sources:** [controller.html:302-385]()

### Caching Strategy

The controller implements aggressive caching for quick startup and smooth rail transitions.

**Recent albums cache:**
```javascript
recentAlbumsCache = {
  ts: number,      // Timestamp of last fetch
  albums: Array    // Full album list
}
// TTL: 120 seconds (2 minutes)
// Background refresh: Triggered if cache exists but is stale
```

**Radio favorites cache:**
```javascript
// localStorage key: 'np.rail.radio.cache.v1'
// Structure: Array of { kind:'radio', title, url, art }
// Displayed immediately on load, then refreshed from backend
```

**Quick search index:**
```javascript
quickIndex = []
// Built on page load from three endpoints:
// - /config/queue-wizard/options (artists)
// - /config/library-health/albums (albums)
// - /config/queue-wizard/playlists (playlists)
// Filtered locally via .includes() on .search field
```

**Sources:** [controller.html:621-669](), [controller.html:808-840](), [controller.html:1143-1166]()

### Animation State Management

Navigation transitions use CSS animations controlled via body classes.

**Navigation animation classes:**
- `.nav-forwarding`: Slide-out animation when navigating forward
- `@keyframes navForwardOut`: `translateX(0→-24px)`, `opacity(1→0.38)`, duration 180ms
- Cleared on `pageshow` and `load` events to handle BFCache

**Now-playing entry/exit animations:**
- `.cnp-hidden`: Initial state (opacity 0, visibility hidden)
- `.cnp-ready`: Entry animation (`@keyframes cnpSlideIn`, 220ms)
- `.cnp-exit`: Exit animation (`@keyframes cnpSlideOut`, 200ms)
- Home reveal card (`#homeRevealCard`) fades in during exit

**Sources:** [controller.html:126-131](), [controller.html:186-189](), [controller.html:1063-1079](), [controller-now-playing.html:408-438]()

---

## Backend Integration

Both controller pages communicate with the backend API for playback control, profile sync, and content retrieval.

### Key Endpoints

| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/now-playing` | GET | Current track state | `{ artist, title, album, state, file, albumArtUrl, ... }` |
| `/config/runtime` | GET | Fetch trackKey + config | `{ config: { trackKey, mpd: { host }, ... } }` |
| `/config/controller-profile` | GET/POST | Sync mobile profile | `{ ok, profile }` |
| `/config/diagnostics/playback` | POST | Playback commands | `{ action, ...extra }` |
| `/config/queue-wizard/preview` | POST | Preview tracks | `{ ok, tracks: [ { file, title, ... } ] }` |
| `/config/queue-wizard/apply` | POST | Update queue | `{ mode, tracks, shuffle, ... }` |
| `/config/library-health/albums` | GET | Album list | `{ ok, albums: [ { album, artist, thumbUrl, addedTs, ... } ] }` |

**Authentication:**
- Fetch `trackKey` from `/config/runtime` on first request
- Include `x-track-key` header in all subsequent authenticated requests
- Stored in `runtimeTrackKey` variable

**Sources:** [controller.html:459-473](), [controller-now-playing.html:949-955]()

### Playback Actions

The `sendPlayback(action, extra)` helper abstracts playback control requests.

**Supported actions:**
- `toggle`: Play/pause toggle
- `prev`, `next`: Track navigation
- `shuffle`, `repeat`: Toggle modes
- `playfile`, `addfile`: Direct file operations
- `addalbum`: Add album with mode (append/crop/replace)
- `seekcur`: Seek offset (for podcast controls)

**Usage pattern:**
```javascript
await sendPlayback('toggle');
await sendPlayback('addalbum', { mode: 'replace', album, artist });
await sendPlayback('playfile', { file: '/path/to/track.flac' });
```

**Sources:** [controller.html:955](), [controller-now-playing.html:954-955]()