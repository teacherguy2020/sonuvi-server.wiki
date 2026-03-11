## Purpose and Scope

Kiosk Mode provides a dedicated library browsing interface optimized for fixed displays such as touchscreens attached to the moOde audio player. It presents a compact, grid-based layout designed for 1280×400 landscape displays (common in audiophile setups like Waveshare screens) that allows users to browse artists, albums, genres, and playlists without navigating away from the now-playing view.

This page covers the kiosk browser interface, the designer tool, the layout system, and integration with moOde's display. For information about the display router that loads kiosk mode, see [Display Pages](#2.2). For controlling moOde's physical display remotely, see [moOde Display Control](#6.3).

---

## System Architecture

```mermaid
graph TB
    subgraph "Design Time"
        Designer["kiosk-designer.html<br/>Layout Editor"]
        DesignerUI["User configures:<br/>- Screen size<br/>- Layout preset<br/>- Zone allocation"]
    end
    
    subgraph "Runtime - Embedded in controller.html"
        KioskCanvas["#kioskCanvas<br/>DOM grid container"]
        NPCard["Now Playing Card<br/>.npTap"]
        QuickSearch["Quick Search<br/>.quickWrap"]
        LibraryList["Library Navigation<br/>#libraryList"]
        RecentRail["Recent Albums Rail<br/>.recentWrap"]
    end
    
    subgraph "Backend Storage"
        LastProfile["data/peppy-last-push.json<br/>displayMode + playerSize"]
    end
    
    subgraph "Display Router"
        DisplayHTML["display.html<br/>Mode switcher"]
        PeppyLastProfileAPI["/peppy/last-profile<br/>GET endpoint"]
    end
    
    subgraph "moOde Physical Display"
        Chromium["Chromium kiosk browser<br/>~/.xinitrc"]
        PhysicalScreen["Waveshare/HDMI display<br/>1280×400 or similar"]
    end
    
    Designer -->|Push to moOde| LastProfile
    Designer -->|Preview| KioskCanvas
    
    LastProfile --> PeppyLastProfileAPI
    DisplayHTML --> PeppyLastProfileAPI
    
    DisplayHTML -->|displayMode='player'<br/>playerSize='1280x400'| KioskCanvas
    
    KioskCanvas --> NPCard
    KioskCanvas --> QuickSearch
    KioskCanvas --> LibraryList
    KioskCanvas --> RecentRail
    
    Chromium -->|loads| DisplayHTML
    Chromium --> PhysicalScreen
```

**Sources:** [controller.html:133-191](), [display.html:14-57](), [src/routes/config.runtime-admin.routes.mjs:209-278]()

---

## Kiosk Canvas Layout

The kiosk interface is implemented as a specialized rendering mode within `controller.html` rather than a standalone page. When loaded with `?kiosk=1&edit=1`, the controller enables a 3-column grid layout optimized for landscape displays.

### Grid Structure

| Zone | Purpose | Grid Area | Typical Content |
|------|---------|-----------|-----------------|
| **Now Playing** | Active track display with album art and controls | `'np'` | 318×318px art, transport buttons, EQ indicator |
| **Quick Search** | Library search input | `'search'` | Text input with autocomplete dropdown |
| **Library List** | Primary navigation menu | `'list'` | Artists, Albums, Genres, Podcasts, Queue Wizard |
| **Recent Rail** | Album thumbnail grid | `'recent'` | 4×2 grid of recent/favorite albums |

The layout uses CSS Grid with named template areas:

```
grid-template-areas:
  'np search recent'
  'np list   recent'
```

**Sources:** [controller.html:144]()

---

## Layout Profiles

Kiosk mode supports multiple screen profiles, each with optimized sizing and spacing:

| Profile | Dimensions | Primary Use Case | Grid Columns | Art Size |
|---------|-----------|------------------|--------------|----------|
| **1280×400** | 1280×400px | Waveshare strips, compact landscape displays | 332px / 300px / minmax(0,1fr) | 318×318px |
| **Default** | Responsive | Mobile/tablet fallback | Single column, vertical flow | 64×64px |

The `body.kiosk1280` class applies when the profile is active. This triggers specialized CSS rules for compact spacing, thumbnail sizing, and control button dimensions.

**Sources:** [controller.html:135-144]()

### Profile-Specific Styling

```mermaid
graph LR
    QueryParam["?kiosk=1&edit=1"] --> BodyClass["body.kiosk1280"]
    
    BodyClass --> GridLayout["CSS Grid<br/>332px | 300px | 1fr"]
    BodyClass --> CompactSpacing["Reduced padding<br/>column-gap: 7px<br/>row-gap: 8px"]
    BodyClass --> ThumbnailSize["Thumbnails<br/>width: 90%<br/>aspect-ratio: 1/1"]
    BodyClass --> RowHeight["Library rows<br/>padding: 6px<br/>grid: 38px | 1fr | 14px"]
    
    GridLayout --> NPTap[".npTap<br/>grid-area: np"]
    GridLayout --> QuickWrap[".quickWrap<br/>grid-area: search"]
    GridLayout --> LibList["#libraryList<br/>grid-area: list"]
    GridLayout --> RecentWrap[".recentWrap<br/>grid-area: recent"]
```

**Sources:** [controller.html:135-191]()

---

## Kiosk Designer

The kiosk designer is accessible via `controller.html?kiosk=1&edit=1`. It provides a live preview of the kiosk layout with editing controls.

### Designer UI Components

| Component | DOM ID | Purpose |
|-----------|--------|---------|
| **Size Selector** | `#kioskSizeSel` | Choose between 1280×400, Default, or Now Playing modes |
| **Push Button** | `#kioskPushBtn` | Send current configuration to moOde display |
| **Status Display** | `#kioskPushStat` | Show push operation status messages |
| **Control Panel** | `#kioskCtl` | Container for all designer controls |

The designer saves configuration to `data/peppy-last-push.json` via the `/peppy/last-profile` endpoint.

**Sources:** [controller.html:195-205](), [src/routes/config.runtime-admin.routes.mjs:233-278]()

### Push Configuration Flow

```mermaid
sequenceDiagram
    participant Designer as kiosk-designer.html
    participant API as POST /peppy/last-profile
    participant Storage as data/peppy-last-push.json
    participant SSH as SSH to moOde
    participant Chromium as moOde Chromium
    participant DisplayRouter as display.html
    
    Designer->>API: { displayMode: 'player', playerSize: '1280x400', url: '...' }
    API->>Storage: Write merged profile
    API-->>Designer: { ok: true, profile: {...} }
    
    Designer->>SSH: moodeutl -m restart_chromium
    SSH->>Chromium: Kill and restart
    
    Chromium->>DisplayRouter: Load display.html?kiosk=1
    DisplayRouter->>API: GET /peppy/last-profile
    API->>Storage: Read profile
    API-->>DisplayRouter: { displayMode: 'player', playerSize: '1280x400' }
    DisplayRouter->>DisplayRouter: Route to player-render.html?kiosk=1&size=1280x400
```

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278](), [display.html:14-57]()

---

## Display Router Integration

The `display.html` file acts as a smart router that determines which UI to load on moOde's physical display. It reads the last pushed profile and routes to the appropriate interface.

### Routing Logic

The router fetches `/peppy/last-profile` and extracts `displayMode`:

| Display Mode | Target | Query Parameters |
|--------------|--------|------------------|
| `'moode'` | `http://moode.local/index.php` | None (native moOde UI) |
| `'player'` | `player-render.html` | `?kiosk=1&size={playerSize}&ts={timestamp}` |
| `'index'` or `'webui'` | `index.html` | `?kiosk=1&ts={timestamp}` |
| `'peppy'` (default) | `peppy.html` | `?kiosk=1&skin={skin}&theme={theme}&ts={timestamp}` |

The `player` mode is the entry point for kiosk layouts. The `player-render.html` page internally loads `controller.html` with the specified size profile.

**Sources:** [display.html:14-57]()

---

## Recent Albums Rail

The recent rail displays a scrollable or pageable grid of album thumbnails. In 1280×400 kiosk mode, it uses a fixed 4×2 grid (4 columns, 2 rows) optimized for the available vertical space.

### Rail Modes

The rail supports two interaction modes, toggled via a button:

| Mode | Display | Interaction |
|------|---------|-------------|
| **Scroll Mode** | Single rail with horizontal scroll | User swipes or scrolls to reveal more albums |
| **Peek Mode** | Two rails (active + dimmed peek) | User taps dots to switch between pages |

The mode is controlled by CSS classes on `.recentWrap`:

- **Peeking:** `.recentWrap.peeking` shows both `#recentRail` (active) and `#recentPeekRail` (dimmed, offset)
- **Rail Lock:** `body.rail-touch-lock` disables page scrolling during rail interaction

**Sources:** [controller.html:81-102]()

### Thumbnail Interaction

Each thumbnail (`.thumb`) displays:
- Album art image (128×128px in default mode, 90% width in kiosk mode)
- Album title caption
- "More" button overlay (`.thumbMore`) for additional actions
- Active radio indicator (`.is-active-radio` outline)

Tapping a thumbnail opens the album modal (`.albumModal`) with track listing and playback controls.

**Sources:** [controller.html:92-103]()

---

## Library Navigation

The `#libraryList` zone presents a scrollable list of navigation options:

```mermaid
graph TD
    LibraryList["#libraryList"]
    
    LibraryList --> Artists[".row .ico-mic<br/>Artists"]
    LibraryList --> Albums[".row .ico-album<br/>Albums"]
    LibraryList --> Genres[".row .ico-genre<br/>Genres"]
    LibraryList --> Radio[".row .ico-radio<br/>Radio Stations"]
    LibraryList --> Podcasts[".row .ico-podcast<br/>Podcasts"]
    LibraryList --> QueueWiz[".row .ico-queuewiz<br/>Queue Wizard"]
    
    Artists --> KPane["#kPaneArtists<br/>Artist list iframe"]
    Albums --> KPane2["#kPaneAlbums<br/>Album grid iframe"]
    Genres --> KPane3["#kPaneGenres<br/>Genre list iframe"]
```

Each row triggers a pane overlay in the recent rail zone. The pane contains an iframe loading the corresponding controller page (e.g., `controller-artists.html`, `controller-albums.html`).

**Sources:** [controller.html:70-79]()

### Kiosk Pane System

When a library row is tapped, the recent rail zone transitions to show a `.kPane` overlay:

| Pane ID | Iframe Source | Purpose |
|---------|--------------|---------|
| `#kPaneArtists` | `controller-artists.html?kiosk=1` | Artist list with album counts |
| `#kPaneAlbums` | `controller-albums.html?kiosk=1` | Album grid with art thumbnails |
| `#kPaneGenres` | `controller-genres.html?kiosk=1` | Genre list with track counts |
| `#kPaneRadio` | `controller-radio.html?kiosk=1` | Radio station browser |
| `#kPanePodcasts` | `controller-podcasts.html?kiosk=1` | Podcast subscription manager |

The pane slides in with a transform animation:

- **Closed:** `transform: translateX(108%); opacity: 0; pointer-events: none`
- **Open:** `transform: translateX(0); opacity: 1; pointer-events: auto`

While open, the underlying rail content fades out via `.recentWrap.paneOpen` selectors.

**Sources:** [controller.html:152-158]()

---

## Now Playing Card

The now-playing card in kiosk mode is streamlined compared to the mobile controller:

| Element | Kiosk Mode | Standard Controller |
|---------|------------|---------------------|
| **Album Art** | 318×318px, centered | 64×64px, left-aligned |
| **Title Display** | Hidden (title removed) | Visible with "Now Playing on moOde" header |
| **Layout** | Vertical flex column | Horizontal grid (art + metadata) |
| **Controls** | Always visible (`.npCtrls`) | Awake on interaction |
| **EQ Indicator** | Visible when playing | Visible when playing |

The card is wrapped in an anchor (`.npTap`) that navigates to `controller-now-playing.html` for a full-screen player experience.

**Sources:** [controller.html:178-183](), [controller.html:207-255]()

### Transport Controls

The `.npCtrls` container provides 5 playback buttons:

| Button | Action | Icon |
|--------|--------|------|
| Repeat | `data-np-act="repeat"` | Circular arrows |
| Previous | `data-np-act="prev"` | Skip backward |
| Play/Pause | `data-np-act="toggle"` | Play/pause toggle |
| Next | `data-np-act="next"` | Skip forward |
| Shuffle | `data-np-act="shuffle"` | Shuffle icon |

Each button sends commands to the moOde player via the now-playing API. The play/pause button receives an `.on` class when audio is playing, triggering a green glow effect.

**Sources:** [controller.html:215-227]()

---

## Quick Search Integration

The quick search input (`.quickWrap`) provides instant library filtering. As the user types, the `.quickMenu` dropdown displays matching results organized by type.

### Search Result Types

Each result row (`.qRow`) displays:
- **Metadata tag** (`.qMeta`): Type indicator (ARTIST, ALBUM, TRACK, PLAYLIST)
- **Main text** (`.qTxt`): Name of the item
- **Action buttons** (`.qBtns`): Queue (+), Play (▶), Info (i)

Button states:
- **Default:** Gray background `#16253e`, blue border `#35507a`
- **Pending:** Scaled up, bright background `#2b4f86`, cyan border `#74a8ff`
- **Done:** Green background `#1f5d33`, green border `#45b26f`

**Sources:** [controller.html:48-68]()

### Search Menu Behavior

The menu opens when `.quickWrap` gains the `.hasText` class (non-empty input). It closes on:
- Clear button (`.quickClear`) click
- Result selection
- Click outside the menu area

Results are fetched from the backend's library search API and filtered client-side for instant feedback.

**Sources:** [controller.html:54-68]()

---

## Responsive Adaptations

When the kiosk interface is loaded on a non-kiosk display (e.g., desktop browser preview), it falls back to the standard controller layout:

| Viewport | Layout | Grid |
|----------|--------|------|
| **1280px wide (kiosk)** | 3-column grid | `332px / 300px / 1fr` |
| **< 1280px** | Single column | Vertical flow, full-width zones |
| **Mobile (< 700px)** | Standard controller | Now-playing card at top, rails below |

The `body.kiosk1280` class only applies when:
1. The `?kiosk=1` query parameter is present
2. The `?edit=1` parameter is present (designer mode), OR
3. The page is loaded in a 1280px-wide viewport

This ensures the designer preview matches the production display exactly.

**Sources:** [controller.html:135-191]()

---

## Editor vs. Display Mode

The designer exposes editing controls while the production kiosk hides them:

| Mode | Class | Controls Visible | User Interaction |
|------|-------|------------------|------------------|
| **Editor** | `body.kiosk1280.kioskEditor` | Yes (`#kioskCtl` displayed) | Can change size, push to moOde, edit layout |
| **Display** | `body.kiosk1280` (no `.kioskEditor`) | No (`#kioskCtl` hidden) | Touch-only navigation, no text selection |

The production display also applies:
- `-webkit-user-select: none; user-select: none`
- `-webkit-touch-callout: none`
- `padding: 0; margin: 0 auto` (no chrome padding)

This prevents accidental text selection and context menus on touchscreens.

**Sources:** [controller.html:137-140]()

---

## Backend Profile Storage

The `/peppy/last-profile` endpoint manages display configuration persistence:

### Profile Schema

| Field | Type | Purpose | Default |
|-------|------|---------|---------|
| `url` | String | Full URL to load on display | `http://10.0.0.233:8101/display.html?kiosk=1` |
| `displayMode` | String | Mode selector (`peppy`, `player`, `index`, `moode`) | `'peppy'` |
| `playerSize` | String | Screen profile for player mode | `'1280x400'` |
| `skin` | String | Peppy skin name (if displayMode='peppy') | `'blue-1280'` |
| `theme` | String | Peppy theme name | `'midnight-blue'` |
| `ts` | Number | Last update timestamp | `Date.now()` |

The backend merges incoming partial updates with existing values, ensuring fields persist across pushes.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278]()

### GET /peppy/last-profile

Returns the current profile or `{ ok: true, profile: null }` if none exists.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:209-217]()

### POST /peppy/last-profile

Requires `trackKey` authentication. Accepts partial profile updates and merges with existing data before writing to `data/peppy-last-push.json`.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278]()

### GET /peppy/live

Convenience redirect endpoint that reads the last profile's `url` field and issues a 302 redirect. Useful for bookmarking the current display configuration.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:219-231]()

---

## moOde Integration Workflow

The complete workflow from designer to physical display:

```mermaid
sequenceDiagram
    participant User
    participant Designer as controller.html?kiosk=1&edit=1
    participant API as Backend API
    participant Storage as peppy-last-push.json
    participant moOde as moOde SSH
    participant Chromium as moOde Chromium Browser
    participant Router as display.html
    participant Kiosk as player-render.html
    
    User->>Designer: Select size: 1280×400
    User->>Designer: Click "Push to moOde"
    
    Designer->>API: POST /peppy/last-profile<br/>{ displayMode: 'player', playerSize: '1280x400' }
    API->>Storage: Write profile
    API-->>Designer: { ok: true }
    
    Designer->>moOde: SSH: moodeutl -m restart_chromium
    moOde->>Chromium: Kill chromium process
    moOde->>Chromium: Restart via .xinitrc
    
    Chromium->>Router: Load http://10.0.0.233:8101/display.html
    Router->>API: GET /peppy/last-profile
    API->>Storage: Read profile
    API-->>Router: { displayMode: 'player', playerSize: '1280x400' }
    
    Router->>Kiosk: Navigate to player-render.html?kiosk=1&size=1280x400
    Kiosk->>Kiosk: Load controller.html with kiosk layout
    Kiosk->>User: Display 1280×400 kiosk interface
```

**Sources:** [display.html:14-57](), [src/routes/config.runtime-admin.routes.mjs:233-278]()

---

## CSS Architecture

The kiosk styling is self-contained within `controller.html` using scoped selectors:

### Selector Hierarchy

| Selector | Scope | Purpose |
|----------|-------|---------|
| `body.kiosk1280` | Root | Enable all kiosk-specific rules |
| `body.kiosk1280:not(.kioskEditor)` | Production | Hide editor controls, disable selection |
| `body.kiosk1280 #kioskCanvas` | Layout | Define grid structure |
| `body.kiosk1280 .npTap` | Now Playing | Resize art, adjust spacing |
| `body.kiosk1280 .thumb` | Thumbnails | Responsive sizing (90% width) |
| `body.kiosk1280 .row` | Library List | Compact row height and icon sizing |

This ensures kiosk mode doesn't interfere with the standard controller's responsive behavior.

**Sources:** [controller.html:135-191]()

### Z-Index Layering

| Layer | Z-Index | Element |
|-------|---------|---------|
| Base | 1 | `#kioskCanvas` content |
| Overlays | 140 | `.miniMenu` (context menu) |
| Modals | 150 | `.albumModal` |
| Pane Modal | 165 | `#recentAlbumModal` (when in pane) |

The pane modal has higher z-index (165) to appear above the album modal (150) when both are open simultaneously in kiosk mode.

**Sources:** [controller.html:104-112]()

# Queue Management




## Purpose and Scope

This document describes the Queue Wizard system, which provides tools for building, previewing, and sending track lists to the moOde player queue. The Queue Wizard supports multiple queue construction methods including filter-based selection, AI-powered recommendations, and playlist management.

For information about the Queue Wizard user interface, see [Queue Wizard Interface](#3.1). For details on filter-based queue building, see [Filter Builder](#3.2). For AI-powered recommendations, see [Vibe Builder](#3.3). For playlist operations, see [Playlist Management](#3.4).

---

## System Architecture

The Queue Wizard is a client-side application ([queue-wizard.html:1-764]()) with extensive JavaScript logic ([scripts/queue-wizard.js:1-3544]()) that communicates with backend API endpoints to build and manipulate queues.

### Queue Wizard Component Diagram

```mermaid
graph TB
    subgraph "UI Layer (queue-wizard.html)"
        ExistingSection["existingSection<br/>Existing Playlists Builder"]
        FilterSection["filterSection<br/>Filter Builder"]
        VibeSection["vibeSection<br/>Vibe Builder"]
        PodcastSection["podcastSection<br/>Podcast Builder"]
        ResultsArea["resultsEl<br/>Track Preview Table"]
        CoverCard["coverCardEl<br/>Collage Preview"]
    end
    
    subgraph "State Management (queue-wizard.js)"
        CurrentList["currentListSource<br/>currentTracks<br/>currentFiles"]
        BuilderState["activeBuilder<br/>busy<br/>sendBusy"]
    end
    
    subgraph "API Routes (/config/queue-wizard/*)"
        OptionsAPI["/options<br/>GET genres/artists/albums"]
        PreviewAPI["/preview<br/>POST filter tracks"]
        VibeStartAPI["/vibe-start<br/>POST start job"]
        VibeStatusAPI["/vibe-status/:jobId<br/>GET poll progress"]
        ApplyAPI["/apply<br/>POST send to moOde"]
        PlaylistsAPI["/playlists<br/>GET list playlists"]
        PlaylistPreviewAPI["/playlist-preview<br/>GET tracks"]
        LoadPlaylistAPI["/load-playlist<br/>POST direct load"]
        CollageAPI["/collage-preview<br/>POST generate cover"]
    end
    
    ExistingSection --> PlaylistsAPI
    ExistingSection --> PlaylistPreviewAPI
    ExistingSection --> LoadPlaylistAPI
    
    FilterSection --> OptionsAPI
    FilterSection --> PreviewAPI
    
    VibeSection --> VibeStartAPI
    VibeSection --> VibeStatusAPI
    
    ResultsArea --> CurrentList
    CoverCard --> CollageAPI
    
    FilterSection --> CurrentList
    VibeSection --> CurrentList
    ExistingSection --> CurrentList
    PodcastSection --> CurrentList
    
    CurrentList --> ApplyAPI
```

**Sources:** [queue-wizard.html:302-452](), [scripts/queue-wizard.js:8-111](), [scripts/queue-wizard.js:1656-1696]()

---

## Queue Builder Modes

The Queue Wizard supports five distinct builder modes, each designed for different queue construction workflows.

### Builder Mode State Machine

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Filters: User selects genres/artists
    None --> Vibe: User clicks "Build vibe"
    None --> Existing: User selects playlist
    None --> Podcast: User configures podcast filters
    None --> Radio: User selects radio genres
    
    Filters --> Filters: Adjust filters
    Filters --> Vibe: Switch to vibe
    Filters --> None: Clear list
    
    Vibe --> Vibe: Poll job status
    Vibe --> Filters: Edit vibe list
    Vibe --> None: Cancel
    
    Existing --> Existing: Select more playlists
    Existing --> Filters: Edit playlist
    Existing --> None: Deselect all
    
    Podcast --> Podcast: Adjust date/shows
    Podcast --> None: Clear
    
    Radio --> Radio: Adjust genres
    Radio --> None: Clear
    
    Filters --> Send: Apply to moOde
    Vibe --> Send: Apply to moOde
    Existing --> Send: Load to moOde
    Podcast --> Send: Apply to moOde
    Radio --> Send: Apply to moOde
    
    Send --> [*]
```

**Sources:** [scripts/queue-wizard.js:86-92](), [scripts/queue-wizard.js:218-246](), [scripts/queue-wizard.js:987-1002]()

### Builder Mode Details

| Builder Mode | State Value | Primary Function | Key Elements |
|--------------|-------------|------------------|--------------|
| **Filter Builder** | `'filters'` | Genre/artist/album filtering | `genres`, `artists`, `albums`, `excludeGenres`, `minRating`, `maxTracks` selects |
| **Vibe Builder** | `'vibe'` | AI-powered recommendations via Last.fm | `vibeBuild` button, async job polling, `vibeProgressWrap` |
| **Existing Playlists** | `'existing'` | Load/edit saved playlists | `existingPlaylistCarousel`, multi-select support |
| **Podcast Builder** | `'podcast'` | Date-range podcast episode selection | `podcastShows`, `podcastDateFrom`, `podcastDateTo` |
| **Radio Builder** | `'radio'` | Radio station selection by genre/favorites | `radioGenres`, `radioFavoritesPreset` |

**Sources:** [scripts/queue-wizard.js:987-1002](), [queue-wizard.html:328-375](), [queue-wizard.html:377-416](), [queue-wizard.html:302-326]()

---

## Filter Builder

The Filter Builder constructs queues by applying metadata filters to the music library.

### Filter Builder Data Flow

```mermaid
sequenceDiagram
    participant UI as Filter Builder UI
    participant State as currentTracks State
    participant API as /config/queue-wizard/preview
    participant Backend as Library Query Engine
    
    Note over UI: Page load
    UI->>API: GET /options
    API-->>UI: {genres, artists, albums}
    
    Note over UI: User selects filters
    UI->>UI: schedulePreview(250ms)
    
    Note over UI: After debounce delay
    UI->>State: Set busy=true
    UI->>API: POST /preview<br/>{genres, artists, albums,<br/>excludeGenres, minRating, maxTracks}
    API->>Backend: Query library with filters
    Backend-->>API: Matching tracks array
    API-->>UI: {ok: true, tracks: [...]}
    
    UI->>State: setCurrentList('filters', tracks)
    State-->>UI: Update currentTracks, currentFiles
    UI->>UI: renderTracksToTable(tracks)
    UI->>State: Set busy=false
```

**Sources:** [scripts/queue-wizard.js:1932-1982](), [scripts/queue-wizard.js:1656-1696](), [scripts/queue-wizard.js:3383-3423]()

### Filter Options

The Filter Builder uses multi-select elements populated from the music library:

- **Genres** (`#genres`) - Include these genres
- **Artists** (`#artists`) - Include these artists  
- **Albums** (`#albums`) - Include these albums
- **Exclude Genres** (`#excludeGenres`) - Exclude these genres
- **Min Rating** (`#minRating`) - Minimum star rating (0-5)
- **Max Tracks** (`#maxTracks`) - Maximum result count (1-5000)

Preview generation is triggered automatically on filter changes with a 250ms debounce ([scripts/queue-wizard.js:1933-1936]()).

**Sources:** [queue-wizard.html:343-361](), [scripts/queue-wizard.js:1950-1958](), [scripts/queue-wizard.js:3383-3423]()

### Quick Search

The Filter Builder includes a quick search feature that provides instant filtering across all metadata:

```mermaid
graph LR
    Input["filterQuickSearch<br/>input field"]
    Index["filterQuickIndex<br/>in-memory search index"]
    Results["filterQuickSearchResults<br/>popover menu"]
    
    Input -->|"input event"| Search["renderFilterQuickResults()"]
    Index --> Search
    Search --> Results
    
    Results -->|"click: add filter"| Apply["applyQuickPick()"]
    Results -->|"click: play"| QuickPlay["quickActionSend('play')"]
    Results -->|"click: enqueue"| QuickEnqueue["quickActionSend('add')"]
```

The quick search index is built from all `<option>` elements in the filter selects ([scripts/queue-wizard.js:1138-1153]()) and supports fuzzy matching with relevance scoring ([scripts/queue-wizard.js:1165-1174]()).

**Sources:** [queue-wizard.html:336-341](), [scripts/queue-wizard.js:1138-1153](), [scripts/queue-wizard.js:1157-1222](), [scripts/queue-wizard.js:1276-1337]()

---

## Vibe Builder

The Vibe Builder uses Last.fm's similar track API to generate AI-powered queue recommendations based on the currently playing track.

### Vibe Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Starting: User clicks "Build vibe"
    
    Starting --> Polling: vibeJobId received
    
    Polling --> Polling: Poll every 600ms
    Polling --> Complete: job.done=true
    Polling --> Cancelled: User cancels
    Polling --> Error: API error
    
    Complete --> ReadyToSend: tracks.length > 0
    Complete --> NoMatches: tracks.length = 0
    
    ReadyToSend --> Idle: Send to moOde
    NoMatches --> Idle: User dismisses
    Cancelled --> Idle: Cleanup
    Error --> Idle: User dismisses
```

**Sources:** [scripts/queue-wizard.js:1984-2108](), [scripts/queue-wizard.js:2031-2097]()

### Vibe Progress UI

The Vibe Builder provides real-time progress feedback through a multi-state progress system:

| State | UI Component | Purpose |
|-------|--------------|---------|
| **Hidden** | `vibeProgressWrap.hidden` | Default state, no vibe job active |
| **Building** | `vibeProgressBar` + `vibeProgressText` | Shows current/total tracks with percentage |
| **Building Detail** | `vibeProgressDetail` | Shows latest picked track with method |
| **Cancel Button** | `vibeCancelBtn` mode='cancel' | Allows user to abort job |
| **Send Button** | `vibeCancelBtn` mode='send' | Quick-send completed vibe list |

The cancel button dynamically switches between "Cancel" and "Send vibe list to moOde" based on job state ([scripts/queue-wizard.js:152-175]()).

**Sources:** [scripts/queue-wizard.js:113-175](), [queue-wizard.html:409-414](), [scripts/queue-wizard.js:2008-2072]()

### Vibe API Polling

```mermaid
sequenceDiagram
    participant UI as Vibe Builder UI
    participant State as Vibe Job State
    participant StartAPI as /vibe-start
    participant StatusAPI as /vibe-status/:jobId
    participant LastFM as Last.fm API (backend)
    
    UI->>StartAPI: POST {targetQueue, minRating}
    StartAPI->>LastFM: Get similar tracks for seed
    StartAPI-->>UI: {ok, jobId, seedArtist, seedTitle}
    
    UI->>State: Store vibeJobId, vibeSince=0
    UI->>UI: showVibeProgress()
    
    loop Poll every 600ms until done
        UI->>StatusAPI: GET ?since=vibeSince
        StatusAPI-->>UI: {ok, builtCount, targetQueue,<br/>phase, added, done, tracks}
        UI->>UI: setVibeProgress(builtCount/targetQueue)
        UI->>UI: Update vibeProgressDetail with latest pick
        UI->>State: Update vibeSince for incremental updates
        
        alt Job complete
            UI->>UI: setCurrentList('vibe', tracks)
            UI->>UI: setCancelButtonMode('send')
            UI->>UI: maybeGenerateCollagePreview()
        end
    end
```

**Sources:** [scripts/queue-wizard.js:2016-2024](), [scripts/queue-wizard.js:2031-2082]()

The vibe status endpoint supports incremental updates via the `since` parameter to avoid re-sending the entire track list on every poll ([scripts/queue-wizard.js:2032-2034]()).

**Sources:** [scripts/queue-wizard.js:2031-2082]()

---

## Track Preview and Manipulation

After any builder generates a track list, it is stored in the `currentTracks` state array and rendered to a preview table.

### Track List State

```mermaid
graph TB
    subgraph "Track List State (queue-wizard.js:89-93)"
        Source["currentListSource<br/>'none'|'filters'|'vibe'|'existing'|'podcast'|'radio'"]
        Tracks["currentTracks<br/>Array of track objects"]
        Files["currentFiles<br/>Array of file paths"]
    end
    
    subgraph "Operations"
        Remove["removeTrackAt(idx)<br/>Remove single track"]
        Move["moveTrack(fromIdx, toIdx)<br/>Reorder tracks"]
        Shuffle["shuffleCurrentTracksInPlace()<br/>Randomize order"]
    end
    
    subgraph "UI Rendering"
        Table["renderTracksToTable()<br/>resultsEl innerHTML"]
        Summary["refreshCurrentListMetaAndUi()<br/>Update count & summary"]
    end
    
    Tracks --> Files
    Remove --> Tracks
    Move --> Tracks
    Shuffle --> Tracks
    
    Tracks --> Table
    Tracks --> Summary
```

**Sources:** [scripts/queue-wizard.js:89-93](), [scripts/queue-wizard.js:955-973](), [scripts/queue-wizard.js:975-985](), [scripts/queue-wizard.js:928-953]()

### Track Preview Table

The preview table supports multiple interaction modes:

**Drag-and-Drop Reordering:**
- Tracks are rendered with `draggable="true"` ([scripts/queue-wizard.js:769]())
- Drag events update `dragTrackIdx`, `dragOverTrackIdx`, and `dragInsertAfter` state ([scripts/queue-wizard.js:101-104]())
- Drop handler calls `moveTrack()` to reorder the list ([scripts/queue-wizard.js:3359-3378]())

**Remove Button:**
- Each row includes a remove button ([scripts/queue-wizard.js:775]())
- Click handler calls `removeTrackAt(idx)` ([scripts/queue-wizard.js:3181-3187]())

**Rating Stars (if enabled):**
- Each non-stream track shows 5 clickable stars ([scripts/queue-wizard.js:838-851]())
- Click sends rating update via diagnostics API ([scripts/queue-wizard.js:3253-3270]())

**Sources:** [scripts/queue-wizard.js:749-851](), [scripts/queue-wizard.js:3304-3378]()

---

## Sending Queues to moOde

The Queue Wizard supports multiple strategies for applying track lists to the moOde queue.

### Apply Modes

| Mode | `mode` Value | `keepNowPlaying` | Behavior |
|------|-------------|------------------|----------|
| **Clear** | `'replace'` | `false` | Delete entire queue, add new tracks |
| **Crop** | `'replace'` | `true` | Keep currently playing track only, delete others, add new tracks |
| **Append** | `'append'` | N/A | Add new tracks to end of existing queue |

The mode is controlled by radio buttons in each builder section ([queue-wizard.html:365-367](), [queue-wizard.html:385-387](), [queue-wizard.html:317-319]()).

**Sources:** [scripts/queue-wizard.js:2641-2653](), [queue-wizard.html:365-368]()

### Apply Request Flow

```mermaid
sequenceDiagram
    participant UI as Queue Wizard UI
    participant ApplyAPI as /config/queue-wizard/apply
    participant MPD as MPD Server
    participant FileSystem as moOde Filesystem
    
    Note over UI: User clicks "Send to moOde"
    
    UI->>UI: Validate currentFiles.length > 0
    
    alt mode='replace' && !keepNowPlaying
        UI->>UI: confirm('Clear entire queue?')
    end
    
    UI->>ApplyAPI: POST {mode, keepNowPlaying,<br/>tracks, shuffle, forceRandomOff,<br/>fastStart, playlistName?,<br/>generateCollage?, previewCoverBase64?}
    
    alt mode='replace' && !keepNowPlaying
        ApplyAPI->>MPD: mpc clear
    else mode='replace' && keepNowPlaying
        ApplyAPI->>MPD: mpc crop (keep current track)
    end
    
    loop For each track in tracks
        ApplyAPI->>MPD: mpc add <file>
    end
    
    alt forceRandomOff
        ApplyAPI->>MPD: mpc random off
    end
    
    alt fastStart && mode='replace'
        ApplyAPI->>MPD: mpc play 1
    end
    
    opt playlistName provided
        ApplyAPI->>FileSystem: Save .m3u playlist
        opt generateCollage
            ApplyAPI->>FileSystem: Save playlist cover jpg
        end
    end
    
    ApplyAPI-->>UI: {ok, added, requested,<br/>randomTurnedOff, playStarted,<br/>playlistSaved, collageGenerated}
    
    UI->>UI: showSendConfirmation()
```

**Sources:** [scripts/queue-wizard.js:2530-2833](), [scripts/queue-wizard.js:2753-2779]()

### Fast Start Mode

When `fastStart` is enabled ([queue-wizard.html:423]()), the Queue Wizard begins playback immediately after adding the first track to the queue, then continues loading remaining tracks in the background. This provides instant feedback for large queue operations.

**Sources:** [scripts/queue-wizard.js:537-539](), [scripts/queue-wizard.js:2769]()

---

## Playlist Management

The Queue Wizard provides complete playlist lifecycle management including creation, editing, and deletion.

### Playlist Save Workflow

```mermaid
graph TB
    subgraph "Save Workflow"
        BuildList["Build track list<br/>(any builder)"]
        NamePlaylist["Enter playlist name<br/>playlistNameEl"]
        Preview["Generate collage preview<br/>maybeGenerateCollagePreview()"]
        Validate["Validate name<br/>playlistNameProblems()"]
        CheckExisting["Check if name exists<br/>existingPlaylistsEl.options"]
        Confirm["confirm('Overwrite?')"]
        Save["POST /apply with<br/>saveOnly=true"]
        
        BuildList --> NamePlaylist
        NamePlaylist --> Preview
        Preview --> Validate
        Validate -->|valid| CheckExisting
        Validate -->|invalid| Error["Show error hint"]
        CheckExisting -->|exists| Confirm
        CheckExisting -->|new| Save
        Confirm -->|ok| Save
        Confirm -->|cancel| Cancel["Cancel save"]
        Save --> Success["Playlist saved<br/>Clear preview list"]
    end
```

**Sources:** [scripts/queue-wizard.js:2380-2528](), [scripts/queue-wizard.js:634-660]()

### Playlist Name Validation

Playlist names are validated to prevent filesystem and shell injection issues:

```javascript
// From scripts/queue-wizard.js:639-652
function playlistNameProblems(nameRaw) {
  const name = String(nameRaw || '').trim();
  if (!name) return { ok: false, msg: 'Playlist name is required.' };
  
  // Must warn/block on slash because it breaks paths/remote scripts
  if (/[\/\\]/.test(name)) return { ok: false, msg: 'Playlist name cannot contain / or \\.' };
  
  // Other characters that commonly cause trouble with shells/filesystems
  if (/[\0<>:"|?*]/.test(name)) return { ok: false, msg: 'Playlist name contains invalid characters (<>:"|?*).' };
  
  if (name.length > 80) return { ok: false, msg: 'Playlist name is too long (max ~80 characters).' };
  
  return { ok: true, msg: '' };
}
```

**Sources:** [scripts/queue-wizard.js:639-652]()

### Collage Cover Generation

When saving a playlist, the Queue Wizard can automatically generate a 4-up grid collage from album art:

```mermaid
sequenceDiagram
    participant UI as Queue Wizard UI
    participant State as Cover Preview State
    participant CollageAPI as /collage-preview
    participant Sharp as sharp Image Library
    
    Note over UI: User builds track list
    UI->>UI: maybeGenerateCollagePreview('filters-preview')
    
    UI->>UI: Compute collageSig from tracks
    
    alt Sig matches lastCollageSig
        UI->>UI: Skip (already generated)
    else New sig
        UI->>State: Set collageBusy=true
        UI->>CollageAPI: POST {tracks, forceSingle, playlistName?}
        
        CollageAPI->>Sharp: Extract album art from tracks
        CollageAPI->>Sharp: Compose 2x2 or 3x3 grid
        CollageAPI->>Sharp: Resize to 640x640
        CollageAPI->>Sharp: Encode as JPEG base64
        
        CollageAPI-->>UI: {ok, dataBase64, mimeType}
        
        UI->>State: Store lastPreviewDataBase64
        UI->>UI: coverImgEl.src = data URL
        UI->>State: Set collageBusy=false
    end
```

The collage generation logic supports two modes:
- **Multi-album collage:** 4-up grid from different albums ([scripts/queue-wizard.js:2143-2153]())
- **Single-album mode:** Uses one album art when `shouldForceSingleCover()` detects uniform album metadata ([scripts/queue-wizard.js:2142-2153]())

**Sources:** [scripts/queue-wizard.js:2155-2295](), [scripts/queue-wizard.js:2142-2153](), [queue-wizard.html:72]()

### Existing Playlist Carousel

The existing playlists builder displays playlists as a scrollable carousel of cover thumbnails:

```mermaid
graph LR
    subgraph "Playlist Carousel (existingPlaylistCarousel)"
        P1["Playlist 1<br/>Cover + Edit/Delete"]
        P2["Playlist 2<br/>Cover + Edit/Delete"]
        P3["Playlist 3<br/>Cover + Edit/Delete"]
        PN["..."]
    end
    
    Click["Click cover"] --> Toggle["Toggle selectedExistingPlaylists Set"]
    Toggle --> Preview["previewExistingPlaylistSelection()"]
    
    EditBtn["Click Edit"] --> EditFlow["editExistingPlaylist()"]
    EditFlow --> LoadTracks["Load playlist tracks"]
    EditFlow --> LockCarousel["Set existingEditLockName"]
    EditFlow --> PrefillName["playlistNameEl = name"]
    
    DeleteBtn["Click Delete"] --> ConfirmDelete["confirm('Delete?')"]
    ConfirmDelete --> DeleteAPI["POST /delete-playlist"]
    DeleteAPI --> Reload["loadExistingPlaylists()"]
```

The carousel supports multi-selection ([scripts/queue-wizard.js:107-111]()) and maintains scroll position across re-renders ([scripts/queue-wizard.js:1384-1415]()).

**Sources:** [scripts/queue-wizard.js:1382-1416](), [scripts/queue-wizard.js:1598-1623](), [scripts/queue-wizard.js:1573-1596](), [queue-wizard.html:313]()

### Manifest-Backed YouTube Playlists

Some playlists are backed by YouTube manifest files instead of static file lists. These playlists use a direct load path:

```mermaid
graph TB
    Select["Select YouTube playlist"]
    Preview["fetchExistingSelectedTracks()"]
    CheckEmpty["tracks.length === 0?"]
    SetFlag["existingNeedsDirectLoad = true"]
    DirectLoad["POST /load-playlist<br/>(rebuilds from manifest)"]
    
    Select --> Preview
    Preview --> CheckEmpty
    CheckEmpty -->|yes| SetFlag
    CheckEmpty -->|no| NormalFlow["Normal preview flow"]
    SetFlag --> DirectLoad
    DirectLoad --> RebuildYT["Backend runs yt-dlp<br/>to resolve stream URLs"]
```

This avoids stale stream URLs by rebuilding the playlist on-demand ([scripts/queue-wizard.js:2600-2611](), [scripts/queue-wizard.js:2705-2736]()).

**Sources:** [scripts/queue-wizard.js:2600-2611](), [scripts/queue-wizard.js:2705-2736](), [scripts/queue-wizard.js:1510-1571]()

---

## API Endpoint Reference

All Queue Wizard endpoints are mounted under `/config/queue-wizard/`:

| Endpoint | Method | Purpose | Request Body | Response |
|----------|--------|---------|--------------|----------|
| `/options` | GET | Get filter options | N/A | `{ok, genres[], artists[], albums[], moodeHost}` |
| `/preview` | POST | Preview filtered tracks | `{genres[], artists[], albums[], excludeGenres[], minRating, maxTracks}` | `{ok, tracks[]}` |
| `/vibe-start` | POST | Start vibe job | `{targetQueue, minRating}` | `{ok, jobId, seedArtist, seedTitle}` |
| `/vibe-status/:jobId` | GET | Poll vibe progress | Query: `?since=N` | `{ok, builtCount, targetQueue, phase, added[], done, tracks[]}` |
| `/vibe-cancel/:jobId` | POST | Cancel vibe job | N/A | `{ok}` |
| `/apply` | POST | Send queue to moOde | `{mode, keepNowPlaying, tracks[], shuffle, forceRandomOff, fastStart, playlistName?, generateCollage?, previewCoverBase64?, saveOnly?}` | `{ok, added, requested, randomTurnedOff?, playStarted?, playlistSaved?, collageGenerated?}` |
| `/playlists` | GET | List saved playlists | N/A | `{ok, playlists[]}` |
| `/playlist-preview` | GET | Get playlist tracks | Query: `?playlist=name` | `{ok, tracks[]}` |
| `/load-playlist` | POST | Direct playlist load | `{playlist, mode, play}` | `{ok, added, rebuiltYoutube?}` |
| `/delete-playlist` | POST | Delete playlist | `{playlist}` | `{ok}` |
| `/collage-preview` | POST | Generate playlist cover | `{tracks[], forceSingle?, randomize?, playlistName?}` | `{ok, dataBase64, mimeType}` |
| `/radio-preview` | POST | Build radio station list | `{genres[], favoritesOnly, hqOnly, favoriteStations[], maxStations}` | `{ok, tracks[]}` |
| `/radio-favorites` | POST | Update station favorite | `{station, favorite}` | `{ok}` |

All endpoints require `x-track-key` authentication header.

**Sources:** [scripts/queue-wizard.js:1656-1696](), [scripts/queue-wizard.js:1960-1964](), [scripts/queue-wizard.js:2016-2024](), [scripts/queue-wizard.js:2753-2779](), [scripts/queue-wizard.js:1444-1451](), [scripts/queue-wizard.js:1470-1481](), [scripts/queue-wizard.js:1540-1552](), [scripts/queue-wizard.js:2256-2260]()