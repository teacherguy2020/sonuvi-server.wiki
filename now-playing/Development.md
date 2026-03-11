This page provides an overview of development practices, tools, and architectural patterns for extending the now-playing system. It covers the development environment, debugging tools, API structure, and common workflows.

For specific tutorials on implementation tasks, see [Development Workflow](#10.1), [Adding Custom Endpoints](#10.2), or [UI Extension Patterns](#10.3). For system administration and configuration, see [Configuration Management](#9.1).

---

## Development Environment

The now-playing system runs as two independent Node.js processes on separate ports:

| Service | Port | Purpose | Entry Point |
|---------|------|---------|-------------|
| API Server | 3101 | RESTful API, MPD communication, caching | `moode-nowplaying-api.mjs` |
| Web UI Server | 8101 | Static HTML/CSS/JS, iframes, assets | `./public/` directory |

Both servers must be running for full system functionality. The API server communicates with MPD on the moOde host (typically port 6600), while the web UI loads pages that make XHR requests back to the API server.

```mermaid
graph LR
    subgraph "Development Machine :8101 & :3101"
        UI[Web UI Server<br/>:8101<br/>Static Files]
        API[API Server<br/>:3101<br/>moode-nowplaying-api.mjs]
    end
    
    subgraph "Browser"
        Browser[diagnostics.html]
    end
    
    subgraph "moOde Host :6600"
        MPD[MPD Daemon]
    end
    
    Browser -->|Load HTML/JS/CSS| UI
    Browser -->|XHR /now-playing<br/>/queue/*<br/>/config/*| API
    API -->|mpc commands<br/>mpdQueryRaw| MPD
    
    style API fill:#e8e8e8
    style UI fill:#e8e8e8
```

**Sources:** [moode-nowplaying-api.mjs:1-420]()

---

## Diagnostics Interface

The primary development tool is `diagnostics.html`, a comprehensive testing interface accessible at `http://localhost:8101/diagnostics.html`. This interface provides endpoint testing, live UI previews, queue inspection, and playback control without requiring external tools like Postman or curl.

```mermaid
graph TB
    subgraph "diagnostics.html Layout"
        Request["Request Card<br/>endpoint selector + filter<br/>method + path + body<br/>favorites + curl export"]
        Live["Live Preview Cards<br/>index.html iframe<br/>player.html iframe<br/>peppy.html iframe<br/>controller.html iframe<br/>kiosk.html iframe"]
        Queue["Queue Card<br/>position + metadata<br/>transport controls<br/>ratings + favorites"]
        Output["Output Card<br/>JSON response<br/>image preview<br/>metadata + timing"]
    end
    
    Request -->|Run endpoint| Output
    Request -->|Auto-refresh| Live
    Queue -->|Playback actions| Request
    
    style Request fill:#e8e8e8
    style Live fill:#e8e8e8
    style Queue fill:#e8e8e8
```

### Endpoint Testing

The request card displays an endpoint catalog loaded from `/config/diagnostics/endpoints`, which includes all registered API routes with their HTTP methods, paths, and sample request bodies. The catalog supports:

- **Filtering**: Live search across endpoint paths, methods, and groups
- **Favorites**: Star frequently-used endpoints for quick access
- **State persistence**: Last endpoint, request body, and settings saved in `localStorage`
- **curl export**: Copy button generates equivalent curl command

The endpoint catalog is generated server-side to ensure accuracy and is organized into groups like "Now Playing", "Queue Wizard", "Library Health", and "Runtime/Admin".

**Sources:** [diagnostics.html:136-176](), [scripts/diagnostics.js:156-185](), [src/routes/config.diagnostics.routes.mjs:199-249]()

### Live UI Previews

Five collapsible cards embed live iframes of the main UI pages, each with independent zoom controls and reload buttons:

| Preview | Viewport Size | Default Zoom | Purpose |
|---------|--------------|--------------|---------|
| index.html | 1920×1080 | 55% | Desktop now-playing display |
| player.html | 1280×400 | 45% | Minimal player renderer |
| peppy.html | 1280×400 | 60% | VU meter display (kiosk mode) |
| controller.html | 430×932 | 65% | Mobile interface |
| kiosk.html | 1280×400 | 55% | Library browser |

Each preview maintains the native viewport dimensions and scales the content using CSS transforms. The refresh logic detects whether the diagnostics page is embedded in `app.html` (same-origin) or standalone, and adjusts the iframe source URLs accordingly.

**Sources:** [diagnostics.html:179-287](), [scripts/diagnostics.js:225-299]()

### Queue Inspection

The queue card displays the current MPD queue with enriched metadata including:

- Position, artist, title, album
- Stream type detection (radio, YouTube, podcast)
- Station name and genre from radio catalog
- Album art thumbnails
- Rating stars (if ratings enabled)
- Favorite station toggle
- Transport controls (play/pause/next/prev)
- Inline playback (click any track to play)
- Move up/down and remove buttons

The queue endpoint `/config/diagnostics/queue` performs several enrichment steps:

1. Fetches MPD queue via `mpc playlist`
2. Loads radio station metadata from moOde's SQLite database via SSH
3. Matches stream URLs to station names using catalog and recent queue maps
4. Resolves YouTube video metadata from cached hints
5. Applies iHeartRadio metadata cleaning for blob-encoded tags
6. Fetches ratings from MPD sticker database

**Sources:** [scripts/diagnostics.js:411-477](), [src/routes/config.diagnostics.routes.mjs:991-1122]()

---

## API Architecture

The backend API uses Express.js with a modular route registration pattern. All routes are registered in the main file via functions imported from `src/routes/*.routes.mjs`.

```mermaid
graph TB
    Main["moode-nowplaying-api.mjs<br/>Express app<br/>CORS middleware<br/>JSON body parser"]
    
    Main --> R1["registerRatingRoutes<br/>/rating<br/>/rating/current"]
    Main --> R2["registerQueueRoutes<br/>/queue/*"]
    Main --> R3["registerTrackRoutes<br/>/track"]
    Main --> R4["registerArtRoutes<br/>/art/*"]
    Main --> R5["registerAllConfigRoutes<br/>/config/*"]
    Main --> R6["Podcast Routes<br/>/podcasts/*"]
    
    R5 --> C1["diagnostics.routes.mjs<br/>/config/diagnostics/*"]
    R5 --> C2["runtime-admin.routes.mjs<br/>/config/runtime<br/>/config/runtime/*"]
    R5 --> C3["library-health*.routes.mjs<br/>/config/library-health/*"]
    R5 --> C4["queue-wizard.routes.mjs<br/>/config/queue-wizard/*"]
    
    style Main fill:#e8e8e8
    style R5 fill:#e8e8e8
```

### Route Registration Pattern

Each route module exports a function that accepts the Express app and a dependencies object:

```javascript
export function registerDiagnosticsRoutes(app, deps) {
  const { requireTrackKey, getRatingForFile, setRatingForFile } = deps;
  
  app.get('/config/diagnostics/endpoints', async (req, res) => {
    if (!requireTrackKey(req, res)) return;
    // endpoint catalog generation...
  });
  
  app.post('/config/diagnostics/playback', async (req, res) => {
    if (!requireTrackKey(req, res)) return;
    // playback control logic...
  });
}
```

This pattern enables:
- **Dependency injection**: Functions like `getRatingForFile` are passed as parameters
- **Authentication gating**: `requireTrackKey` enforces the `x-track-key` header requirement
- **Isolated testing**: Routes can be tested independently by mocking dependencies
- **Lazy loading**: Heavy dependencies (e.g., podcast operations) can be conditionally loaded

**Sources:** [moode-nowplaying-api.mjs:212-220](), [src/routes/config.diagnostics.routes.mjs:170-249]()

### Authentication

The `x-track-key` header is required for all mutation endpoints and some read endpoints. The `requireTrackKey` function validates the header against the configured `TRACK_KEY`:

- Returns `false` and sends HTTP 403 if missing or invalid
- Returns `true` if valid or authentication is disabled
- Optional endpoints can call `requireTrackKey` conditionally

The diagnostics interface stores the track key in a hidden input field and automatically includes it in requests when the "send x-track-key" checkbox is enabled.

**Sources:** [diagnostics.html:163-166](), [scripts/diagnostics.js:553-567]()

---

## Development Workflow Patterns

### 1. Endpoint Development Cycle

The typical workflow for adding a new API endpoint:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Routes as Route Module
    participant API as API Server
    participant Diag as diagnostics.html
    participant MPD as MPD/moOde
    
    Dev->>Routes: Add route handler
    Dev->>API: Restart API server
    API->>API: Load route modules
    Dev->>Diag: Open diagnostics.html
    Diag->>API: GET /config/diagnostics/endpoints
    API-->>Diag: Endpoint catalog
    Diag->>Diag: Render endpoint dropdown
    Dev->>Diag: Select new endpoint
    Dev->>Diag: Fill request body
    Dev->>Diag: Click "Run request"
    Diag->>API: POST /new-endpoint
    API->>MPD: mpc commands
    MPD-->>API: Response
    API-->>Diag: JSON response
    Diag->>Diag: Display in output card
```

### 2. State Persistence

The diagnostics interface persists development state in `localStorage`:

| Key | Content | Purpose |
|-----|---------|---------|
| `diagnostics:favorites:v1` | Array of endpoint keys | Starred endpoints |
| `diagnostics:endpointFilter:v1` | Filter string | Search query |
| `diagnostics:lastEndpoint:v1` | Endpoint key | Last selected endpoint |
| `diagnostics:requestState:v1` | Object with overrides | Custom method/path/body per endpoint |
| `diagnostics:*CardCollapsed:v1` | Boolean flags | UI collapse states |

This enables seamless context switching between endpoints during development.

**Sources:** [scripts/diagnostics.js:100-154]()

### 3. Queue Manipulation Testing

The diagnostics queue card provides comprehensive playback control for testing queue-related features:

- **Playback actions**: play, pause, stop, next, prev, shuffle, repeat, consume
- **Position control**: move tracks up/down, remove, play specific position
- **Ratings**: Inline star rating buttons (if ratings feature enabled)
- **Station favorites**: Toggle favorite status for radio streams
- **Album operations**: Add album, add artist shuffle with filters

All actions return updated MPD status and automatically refresh the queue display.

**Sources:** [src/routes/config.diagnostics.routes.mjs:487-928](), [scripts/diagnostics.js:356-374]()

---

## Debugging Tools

### Runtime Verification

The diagnostics interface displays system health pills at the top:

- **API Pill**: Confirms API server reachability and port
- **Web Pill**: Confirms web UI server port
- **Alexa Pill**: Shows Alexa feature state and domain status
- **moOde Pill**: Indicates SSH connectivity to moOde host

Pills change color based on state:
- Green: Operational
- Yellow: Warning (e.g., missing Alexa domain)
- Red: Failed (e.g., API unreachable)
- Gray: Disabled

**Sources:** [scripts/diagnostics.js:187-194, 301-344]()

### Request Inspection

Every API request displays:
- HTTP method and full URL
- Response status code
- Response time in milliseconds
- Response body (formatted JSON or raw text)
- For image responses: inline preview with dimensions

The "Copy as curl" button generates an equivalent curl command for sharing or debugging outside the browser.

**Sources:** [scripts/diagnostics.js:775-797]()

### Console Logging

The diagnostics interface includes a debug logger (disabled by default) that can be enabled by changing `dbg = () => {}` to `dbg = console.log`:

```javascript
const dbg = console.log; // Enable debugging
```

This logs:
- Frame reload events with URLs
- Runtime configuration loading
- Endpoint catalog loading
- Queue refresh cycles

**Sources:** [scripts/diagnostics.js:3]()

---

## Project Structure

### Backend API Files

```
moode-nowplaying-api.mjs          # Main entry point, Express setup
src/
  config.mjs                      # Environment variables and constants
  lib/
    log.mjs                       # Logging utilities
    exec.mjs                      # Command execution helpers
  services/
    mpd.service.mjs               # MPD command wrappers
  routes/
    rating.routes.mjs             # /rating endpoints
    queue.routes.mjs              # /queue endpoints
    art.routes.mjs                # /art endpoints
    track.routes.mjs              # /track endpoints
    config.routes.index.mjs       # Aggregates all /config/* routes
    config.diagnostics.routes.mjs # /config/diagnostics/*
    config.runtime-admin.routes.mjs # /config/runtime/*
    podcasts-*.routes.mjs         # /podcasts/* (4 modules)
```

### Frontend Development Files

```
diagnostics.html                  # Primary development interface
scripts/
  diagnostics.js                  # Diagnostics UI logic
  theme-toggle.js                 # Dark/light theme switching
styles/
  podcasts.css                    # Shared component styles
  podcasts2.css                   # Additional layout styles
```

**Sources:** [moode-nowplaying-api.mjs:1-220](), [diagnostics.html:1-325]()

---

## Common Development Tasks

### Adding a Diagnostic Endpoint

1. Add the endpoint to the catalog in `config.diagnostics.routes.mjs`:

```javascript
const endpointCatalog = [
  { group: 'My Group', method: 'POST', path: '/config/my-feature/test', 
    body: { param: 'value' } },
  // ...
];
```

2. Implement the handler:

```javascript
app.post('/config/my-feature/test', async (req, res) => {
  if (!requireTrackKey(req, res)) return;
  const param = String(req.body?.param || '').trim();
  // implementation...
  return res.json({ ok: true, result: 'data' });
});
```

3. Restart the API server
4. Open diagnostics.html and filter for your new endpoint

**Sources:** [src/routes/config.diagnostics.routes.mjs:199-240]()

### Testing MPD Commands

Use the diagnostics playback actions or add a custom endpoint:

```javascript
app.post('/config/diagnostics/playback', async (req, res) => {
  const action = String(req.body?.action || '').trim();
  if (action === 'myaction') {
    await execFileP('mpc', ['-h', mpdHost, 'custom', 'args']);
    const { stdout } = await execFileP('mpc', ['-h', mpdHost, 'status']);
    return res.json({ ok: true, status: stdout });
  }
  // other actions...
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:487-928]()

### Debugging UI Communication

Enable the console logger in diagnostics.js and watch the browser console for:
- Frame load events
- Runtime configuration fetches
- Endpoint catalog loads
- Queue refresh cycles

Set breakpoints in the request execution flow (`run()` function) to inspect headers, bodies, and responses.

**Sources:** [scripts/diagnostics.js:549-609]()

# Development Workflow




This page covers the local development workflow for the now-playing system, including setup, debugging tools, and testing patterns. The primary development tool is the diagnostics interface (`diagnostics.html`), which provides endpoint testing, live UI previews, and queue inspection capabilities.

For information about adding new API endpoints, see [Adding Custom Endpoints](#10.2). For UI extension patterns including modals and iframe communication, see [UI Extension Patterns](#10.3).

---

## Development Environment Setup

The now-playing system runs as two separate servers that must both be active during development:

| Server | Port | Purpose | Start Command |
|--------|------|---------|---------------|
| API Server | 3101 | Backend Express.js application | `npm run api` |
| UI Server | 8101 | Static file server for HTML/CSS/JS | `npm run ui` |

The development workflow assumes both servers are running on `localhost`. The diagnostics interface automatically detects the correct ports by querying `/config/runtime` on startup.

**Sources:** [diagnostics.js:196-199](), [diagnostics.js:301-344]()

---

## The Diagnostics Interface

The diagnostics interface (`diagnostics.html`) is the primary development tool. It can be accessed standalone at `http://localhost:8101/diagnostics.html?standalone=1` or embedded in `app.html` as a tab.

### Architecture Overview

```mermaid
graph TB
    subgraph "Diagnostics Interface (diagnostics.html)"
        EndpointTester["Endpoint Tester Card<br/>#requestCard"]
        LiveCard["Live Preview Card<br/>#liveCard (index.html)"]
        PlayerCard["Player Preview Card<br/>#playerCard (player.html)"]
        PeppyCard["Peppy Preview Card<br/>#peppyCard (peppy.html)"]
        MobileCard["Mobile Preview Card<br/>#mobileCard (controller.html)"]
        KioskCard["Kiosk Preview Card<br/>#kioskCard (kiosk.html)"]
        OutputCard["Response Card<br/>#outputCard"]
    end
    
    subgraph "Backend Integration"
        RuntimeAPI["/config/runtime<br/>loadRuntime()"]
        EndpointCatalog["/config/diagnostics/endpoints<br/>loadEndpointCatalog()"]
        QueueAPI["/config/diagnostics/queue<br/>loadQueue()"]
        PlaybackAPI["/config/diagnostics/playback<br/>sendPlayback()"]
    end
    
    subgraph "LocalStorage Persistence"
        Favorites["diagnostics:favorites:v1"]
        FilterText["diagnostics:endpointFilter:v1"]
        LastEndpoint["diagnostics:lastEndpoint:v1"]
        RequestState["diagnostics:requestState:v1"]
        CollapsedStates["*CardCollapsed keys"]
    end
    
    EndpointTester --> RuntimeAPI
    EndpointTester --> EndpointCatalog
    EndpointTester --> OutputCard
    
    LiveCard --> RuntimeAPI
    PlayerCard --> RuntimeAPI
    PeppyCard --> RuntimeAPI
    MobileCard --> RuntimeAPI
    KioskCard --> RuntimeAPI
    
    EndpointTester --> Favorites
    EndpointTester --> FilterText
    EndpointTester --> LastEndpoint
    EndpointTester --> RequestState
    
    LiveCard --> CollapsedStates
    PlayerCard --> CollapsedStates
    
    EndpointTester --> QueueAPI
    EndpointTester --> PlaybackAPI
```

**Sources:** [diagnostics.html:136-298](), [diagnostics.js:1-99](), [diagnostics.js:839-861]()

---

## Endpoint Testing

The endpoint tester card provides a searchable catalog of all API endpoints with automatic body generation for POST requests.

### Endpoint Catalog Structure

The endpoint catalog is dynamically loaded from `/config/diagnostics/endpoints` at startup. If the API is unavailable, a fallback catalog (`ENDPOINTS_FALLBACK`) is used.

```mermaid
graph LR
    subgraph "Endpoint Organization"
        FilterInput["Filter Input<br/>#endpointFilter"]
        EndpointDropdown["Endpoint Dropdown<br/>#endpoint"]
        MethodSelect["Method Select<br/>#method"]
        PathInput["Path Input<br/>#path"]
        BodyTextarea["JSON Body<br/>#body"]
    end
    
    subgraph "Actions"
        RunBtn["Run Request<br/>#runBtn"]
        FavBtn["Toggle Favorite<br/>#favBtn"]
        CopyCurl["Copy as curl<br/>#copyCurlBtn"]
        CopyResponse["Copy Response<br/>#copyBtn"]
    end
    
    subgraph "Grouping System"
        Favorites["⭐ Favorites Group"]
        ConfigGroup["Config Group"]
        QueueGroup["Queue Wizard Group"]
        LibraryGroup["Library Health Group"]
        PodcastGroup["Podcast Group"]
        OtherGroup["Other Group"]
    end
    
    FilterInput --> EndpointDropdown
    EndpointDropdown --> Favorites
    EndpointDropdown --> ConfigGroup
    EndpointDropdown --> QueueGroup
    EndpointDropdown --> LibraryGroup
    EndpointDropdown --> PodcastGroup
    EndpointDropdown --> OtherGroup
    
    EndpointDropdown --> MethodSelect
    EndpointDropdown --> PathInput
    EndpointDropdown --> BodyTextarea
    
    RunBtn --> OutputCard["Response Display<br/>#out"]
    CopyCurl --> Clipboard["System Clipboard"]
    CopyResponse --> Clipboard
```

Each endpoint entry contains:

| Property | Description | Example |
|----------|-------------|---------|
| `name` | Display name | `/now-playing` |
| `method` | HTTP method | `GET` or `POST` |
| `path` | API path | `/now-playing` |
| `body` | Default POST body | `{ rating: 3 }` |
| `group` | Category | `Playback`, `Config`, `Queue Wizard` |

**Sources:** [diagnostics.js:8-96](), [diagnostics.js:156-185](), [diagnostics.js:479-547]()

### Endpoint Favorites

Endpoints can be marked as favorites by clicking the "⭐ Favorite" button. Favorites appear in a separate `<optgroup>` at the top of the dropdown and persist across sessions in `localStorage` under the key `diagnostics:favorites:v1`.

```mermaid
graph TB
    UserClick["User clicks #favBtn"] --> GetCurrent["Get current endpoint<br/>visibleEndpoints[index]"]
    GetCurrent --> GenerateKey["Generate key<br/>endpointKey(e)<br/>'METHOD path'"]
    GenerateKey --> LoadFavs["Load favorites set<br/>loadFavorites()"]
    LoadFavs --> Toggle{Is favorite?}
    Toggle -->|Yes| Remove["favs.delete(key)"]
    Toggle -->|No| Add["favs.add(key)"]
    Remove --> Save["saveFavorites(favs)<br/>localStorage"]
    Add --> Save
    Save --> Refresh["hydrateEndpoints()<br/>Rebuild dropdown"]
```

**Sources:** [diagnostics.js:100-132](), [diagnostics.js:799-807]()

### Request Execution

When the "Run request" button is clicked, the `run()` function executes the request and displays the response:

```mermaid
sequenceDiagram
    participant User
    participant run["run() function"]
    participant API["Backend API :3101"]
    participant OutputCard["#outputCard"]
    
    User->>run: Click #runBtn
    run->>run: Build request from form:<br/>base + path, headers, body
    run->>OutputCard: Show loading spinner
    run->>API: fetch(url, {method, headers, body})
    
    alt Image Response
        API-->>run: Content-Type: image/*
        run->>run: Create Blob URL
        run->>OutputCard: Display in #imageOut
    else JSON/Text Response
        API-->>run: Content-Type: application/json
        run->>run: Parse JSON or use raw text
        run->>OutputCard: Pretty-print in #out
    end
    
    run->>OutputCard: Update #meta with status + timing
    run->>OutputCard: Update #status
```

**Sources:** [diagnostics.js:549-609]()

### Copy as curl

The "🧪 Copy as curl" button generates a command-line curl command that replicates the current request configuration. This is useful for sharing API examples or running requests outside the browser.

**Sources:** [diagnostics.js:775-797]()

---

## Live UI Previews

The diagnostics interface embeds five different UI views in collapsible iframe cards. Each preview has independent zoom controls and collapse state persistence.

### Preview Frame Architecture

```mermaid
graph TB
    subgraph "Preview Frame Lifecycle"
        RuntimeLoad["loadRuntime()<br/>Fetch /config/runtime"]
        RuntimeLoad --> GetPorts["Extract uiPort<br/>(default: 8101)"]
        GetPorts --> RefreshFrames["Refresh all frames"]
        
        RefreshFrames --> LiveRefresh["refreshLiveFrame(uiPort)"]
        RefreshFrames --> PlayerRefresh["refreshPlayerFrame(uiPort)"]
        RefreshFrames --> PeppyRefresh["refreshPeppyFrame(uiPort)"]
        RefreshFrames --> MobileRefresh["refreshMobileFrame(uiPort)"]
        RefreshFrames --> KioskRefresh["refreshKioskFrame(uiPort)"]
    end
    
    subgraph "Frame Configuration"
        LiveRefresh --> LiveIframe["#liveFrame<br/>1920x1080<br/>index.html"]
        PlayerRefresh --> PlayerIframe["#playerFrame<br/>1280x400<br/>player.html"]
        PeppyRefresh --> PeppyIframe["#peppyFrame<br/>1280x400<br/>peppy.html?kiosk=1"]
        MobileRefresh --> MobileIframe["#mobileFrame<br/>430x932<br/>controller.html"]
        KioskRefresh --> KioskIframe["#kioskFrame<br/>1280x400<br/>kiosk.html"]
    end
    
    subgraph "Zoom System"
        ZoomSlider["<input type='range'><br/>35-100%"]
        ZoomSlider --> ApplyZoom["applyZoom(prefix, baseW, baseH)"]
        ApplyZoom --> ScaleWrap["CSS transform: scale()"]
        ApplyZoom --> UpdateLabel["Update %label"]
    end
```

**Sources:** [diagnostics.html:179-287](), [diagnostics.js:225-299]()

### Zoom Control Implementation

Each preview card has a zoom slider that scales the iframe using CSS transforms while maintaining the base viewport dimensions:

| Preview | Base Dimensions | Default Zoom | Element IDs |
|---------|-----------------|--------------|-------------|
| Live (index.html) | 1920×1080 | 55% | `#liveFrame`, `#liveZoom`, `#liveFrameScaleWrap` |
| Player (player.html) | 1280×400 | 45% | `#playerFrame`, `#playerZoom`, `#playerFrameScaleWrap` |
| Peppy (peppy.html) | 1280×400 | 60% | `#peppyFrame`, `#peppyZoom`, `#peppyFrameScaleWrap` |
| Mobile (controller.html) | 430×932 | 65% | `#mobileFrame`, `#mobileZoom`, `#mobileFrameScaleWrap` |
| Kiosk (kiosk.html) | 1280×400 | 55% | `#kioskFrame`, `#kioskZoom`, `#kioskFrameScaleWrap` |

The `applyZoom()` function applies the scale transform and updates the wrapper dimensions:

```javascript
// Example: applyZoom('live', 1920, 1080, 55)
const scale = Math.max(0.35, Math.min(1, zoom / 100));
wrap.style.transform = `scale(${scale})`;
wrap.style.width = `${Math.round(1920 * scale)}px`;
wrap.style.height = `${Math.round(1080 * scale)}px`;
```

**Sources:** [diagnostics.js:225-244]()

### Collapse State Persistence

Each preview card's collapse state is stored in `localStorage` with keys like `diagnostics:liveCardCollapsed:v1`. This ensures the UI remembers which previews you've collapsed across page reloads.

**Sources:** [diagnostics.js:104-223]()

---

## Queue Inspector

The queue inspector displays the current MPD queue with interactive controls for playback manipulation, track reordering, and rating assignment.

### Queue Data Flow

```mermaid
graph TB
    LoadQueue["loadQueue()"] --> FetchQueue["GET /config/diagnostics/queue"]
    FetchQueue --> ProcessItems["Process items array"]
    
    ProcessItems --> CheckHead{Is head stream?}
    CheckHead -->|Yes| FetchNP["GET /now-playing<br/>for enriched art"]
    CheckHead -->|No| RenderItems
    FetchNP --> RenderItems["Render queue HTML"]
    
    RenderItems --> ThumbGen["Generate thumbnail<br/>(art or placeholder)"]
    RenderItems --> StarsGen["Generate star rating UI<br/>starsHtml()"]
    RenderItems --> ControlsGen["Generate move/remove buttons"]
    
    subgraph "User Interactions"
        ClickRow["Click queue row"] --> PlayPos["sendPlayback('playpos')"]
        ClickStar["Click star"] --> Rate["sendPlayback('rate')"]
        ClickMove["Click move button"] --> Move["sendPlayback('move')"]
        ClickRemove["Click remove button"] --> Remove["sendPlayback('remove')"]
        ClickFav["Click favorite"] --> ToggleFav["POST /config/queue-wizard/radio-favorite"]
    end
    
    PlayPos --> Refresh["loadQueue() refresh"]
    Rate --> Refresh
    Move --> Refresh
    Remove --> Refresh
    ToggleFav --> Refresh
```

**Sources:** [diagnostics.js:411-477](), [diagnostics.js:627-738]()

### Queue Item Rendering

Each queue item is rendered with:

1. **Thumbnail**: Album art (from `thumbUrl`) or placeholder
2. **Position indicator**: Queue position number + ▶️ for currently playing
3. **Metadata display**: Artist/title for tracks, station name for streams
4. **Favorite button**: ♥ for radio streams (not YouTube)
5. **Star rating**: 5-star UI for non-podcast tracks (when ratings enabled)
6. **Move buttons**: ↑/↓ for reordering
7. **Remove button**: Remove from queue

```mermaid
graph LR
    subgraph "Queue Item Structure"
        Thumb["Album Art<br/>36×36px"]
        Position["Position #<br/>+ Play Indicator"]
        Metadata["Artist + Title<br/>Album info"]
        FavButton["Favorite ♥<br/>(streams only)"]
        Stars["Star Rating UI<br/>(non-podcasts)"]
        MoveButtons["Move ↑↓<br/>+ Remove"]
    end
    
    Thumb --> Container["Queue Row Container<br/>data-queue-play-pos"]
    Position --> Container
    Metadata --> Container
    FavButton --> Container
    Stars --> Container
    MoveButtons --> Container
```

**Sources:** [diagnostics.js:442-471]()

### Transport Controls Integration

The queue inspector integrates with playback controls through the `sendPlayback()` function:

| Action | API Call | Refresh Queue |
|--------|----------|---------------|
| `play` | `POST /config/diagnostics/playback {"action":"play"}` | Yes |
| `pause` | `POST /config/diagnostics/playback {"action":"pause"}` | Yes |
| `next` | `POST /config/diagnostics/playback {"action":"next"}` | Yes |
| `prev` | `POST /config/diagnostics/playback {"action":"prev"}` | Yes |
| `playpos` | `POST /config/diagnostics/playback {"action":"playpos","position":N}` | Yes |
| `move` | `POST /config/diagnostics/playback {"action":"move","fromPosition":N,"toPosition":M}` | Yes |
| `remove` | `POST /config/diagnostics/playback {"action":"remove","position":N}` | Yes |
| `rate` | `POST /config/diagnostics/playback {"action":"rate","file":"...","rating":N}` | No |
| `shuffle` | `POST /config/diagnostics/playback {"action":"shuffle"}` | Yes |

**Sources:** [diagnostics.js:358-374](), [diagnostics.js:627-738]()

---

## Local Development Patterns

### File Structure for Development

When developing, you'll primarily work with these file categories:

| Category | Path Pattern | Hot Reload |
|----------|--------------|------------|
| HTML pages | `*.html` | Yes (browser refresh) |
| JavaScript modules | `scripts/*.js` | Yes (browser refresh) |
| Stylesheets | `styles/*.css` | Yes (browser refresh) |
| Backend API | `moode-nowplaying-api.mjs` | No (requires restart) |
| Backend routes | `lib/routes/*.routes.mjs` | No (requires restart) |
| Backend services | `lib/services/*.mjs` | No (requires restart) |

**Note:** The UI server (port 8101) serves static files, so HTML/CSS/JS changes are immediately visible on browser refresh. The API server (port 3101) requires manual restart after code changes.

**Sources:** [diagnostics.html:304](), [diagnostics.html:306]()

### Development Workflow Loop

```mermaid
graph TB
    StartServers["Start both servers<br/>npm run api + npm run ui"]
    StartServers --> OpenDiag["Open diagnostics.html"]
    
    OpenDiag --> DevCycle{What to test?}
    
    DevCycle -->|API| ModifyAPI["Edit backend code"]
    ModifyAPI --> RestartAPI["Restart API server"]
    RestartAPI --> TestEndpoint["Test in endpoint tester"]
    TestEndpoint --> Verify
    
    DevCycle -->|UI| ModifyUI["Edit HTML/CSS/JS"]
    ModifyUI --> RefreshBrowser["Refresh browser/iframe"]
    RefreshBrowser --> InspectPreview["Inspect live preview"]
    InspectPreview --> Verify
    
    DevCycle -->|Both| ModifyBoth["Edit both layers"]
    ModifyBoth --> RestartAndRefresh["Restart API + refresh browser"]
    RestartAndRefresh --> TestIntegration["Test full integration"]
    TestIntegration --> Verify
    
    Verify{Working?}
    Verify -->|No| Debug["Debug with DevTools<br/>Check console/network"]
    Debug --> DevCycle
    Verify -->|Yes| Done["Commit changes"]
```

**Sources:** [diagnostics.js:839-861]()

---

## Debugging Tools

### Browser DevTools Integration

The diagnostics interface works seamlessly with browser DevTools:

1. **Console logging**: Each preview iframe has its own console context
2. **Network panel**: View all API requests from the endpoint tester
3. **Elements panel**: Inspect the scaled iframe DOM structures
4. **Application panel**: View `localStorage` persistence data

### API Response Inspection

The response card (`#outputCard`) provides:

- **Pretty-printed JSON**: Automatic formatting with 2-space indentation
- **Response metadata**: HTTP status, timing, and content type
- **Image preview**: Inline display for image responses
- **Copy to clipboard**: Quick copy for sharing or documentation

```mermaid
graph LR
    APIResponse["API Response"] --> ContentType{Content-Type?}
    
    ContentType -->|"image/*"| CreateBlob["Create Blob URL"]
    CreateBlob --> DisplayImage["Display in #imageOut"]
    DisplayImage --> MetaText["Show size + type in #out"]
    
    ContentType -->|"application/json"| ParseJSON["JSON.parse()"]
    ParseJSON --> PrettyPrint["JSON.stringify(obj, null, 2)"]
    PrettyPrint --> DisplayCode["Display in #out (monospace)"]
    
    ContentType -->|Other| RawText["Use raw text"]
    RawText --> DisplayCode
    
    DisplayImage --> MetaCard["#meta: method + url + status + timing"]
    DisplayCode --> MetaCard
```

**Sources:** [diagnostics.js:549-609]()

### Network Analysis

The diagnostics interface displays request timing in the `#meta` element:

```javascript
const t0 = performance.now();
const r = await fetch(url, {...});
const ms = Math.round(performance.now() - t0);
meta.textContent = `${method} ${url}  •  HTTP ${r.status}  •  ${ms} ms`;
```

This helps identify slow endpoints during development.

**Sources:** [diagnostics.js:583-602]()

---

## Testing Patterns

### Manual Testing Workflow

The diagnostics interface supports comprehensive manual testing:

```mermaid
graph TB
    TestCase["Define test case"] --> SelectEndpoint["Select endpoint<br/>from catalog"]
    SelectEndpoint --> ConfigureBody["Edit JSON body<br/>(if POST)"]
    ConfigureBody --> RunRequest["Click Run request"]
    
    RunRequest --> VerifyResponse{Response OK?}
    
    VerifyResponse -->|No| InspectError["Read error in #out"]
    InspectError --> CheckNetwork["Open DevTools Network"]
    CheckNetwork --> FixCode["Fix backend code"]
    FixCode --> RestartAPI["Restart API"]
    RestartAPI --> RunRequest
    
    VerifyResponse -->|Yes| CheckUI["Inspect live preview"]
    CheckUI --> VerifyUI{UI updated?}
    
    VerifyUI -->|No| CheckPolling["Wait for polling cycle<br/>(2s for /now-playing)"]
    CheckPolling --> RefreshFrame["Reload preview frame"]
    RefreshFrame --> CheckUI
    
    VerifyUI -->|Yes| TestQueue["Test queue operations"]
    TestQueue --> VerifyQueue{Queue correct?}
    
    VerifyQueue -->|No| DebugQueue["Inspect queue HTML"]
    DebugQueue --> FixCode
    
    VerifyQueue -->|Yes| TestComplete["Test case passed"]
```

**Sources:** [diagnostics.js:549-609](), [diagnostics.js:411-477]()

### Endpoint Validation Pattern

To validate a new or modified endpoint:

1. **Add to catalog**: Ensure it appears in `/config/diagnostics/endpoints` response
2. **Filter search**: Use the filter input to quickly find the endpoint
3. **Configure request**: Set method, path, and body
4. **Execute**: Click "Run request"
5. **Verify response**: Check JSON structure and values
6. **Copy curl**: Export as curl for documentation/examples
7. **Favorite**: Mark as favorite if frequently used

**Sources:** [diagnostics.js:479-547]()

### UI Regression Checks

For UI changes, use the live preview cards:

1. **Baseline**: Open all relevant preview cards before making changes
2. **Modify**: Edit HTML/CSS/JS files
3. **Refresh**: Use the "Reload" button for each affected preview
4. **Compare**: Verify visual changes match expectations
5. **Zoom test**: Test at different zoom levels (35%-100%)
6. **Responsive test**: Use the mobile preview for mobile changes

**Sources:** [diagnostics.html:179-287](), [diagnostics.js:246-299]()

### Rating System Testing

When testing the rating system:

1. Load a queue with non-podcast tracks
2. Click stars to assign ratings (1-5)
3. Verify optimistic UI update (stars fill immediately)
4. Wait for API confirmation (`sendPlayback('rate')`)
5. Reload queue to verify persistence

**Note:** Ratings are disabled for podcast tracks and stream URLs.

**Sources:** [diagnostics.js:385-398](), [diagnostics.js:686-712]()

---

## Persistence and State Management

The diagnostics interface persists several types of state across sessions:

| Key | Stored Data | Purpose |
|-----|-------------|---------|
| `diagnostics:favorites:v1` | Set of favorite endpoint keys | Quick access to frequently used endpoints |
| `diagnostics:endpointFilter:v1` | Filter input text | Remember search term |
| `diagnostics:lastEndpoint:v1` | Last selected endpoint key | Restore endpoint on reload |
| `diagnostics:requestState:v1` | Request overrides + useTrackKey flag | Remember custom paths/bodies |
| `diagnostics:liveCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:playerCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:peppyCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:mobileCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:kioskCardCollapsed:v1` | Collapse state boolean | UI preference |

All persistence uses `localStorage` and gracefully handles errors (e.g., private browsing mode).

**Sources:** [diagnostics.js:100-154](), [diagnostics.js:200-223]()

---

## Advanced Features

### Endpoint Overrides

The diagnostics interface allows customizing endpoint configurations. When you change the method, path, or body for an endpoint, these overrides are stored in `diagnostics:requestState:v1` under the endpoint key:

```json
{
  "overrides": {
    "POST /rating": {
      "method": "POST",
      "path": "/rating",
      "body": {"file": "custom.flac", "rating": 5}
    }
  },
  "useTrackKey": true
}
```

This allows testing modified payloads without losing the default configuration.

**Sources:** [diagnostics.js:820-838]()

### Theme Integration

The diagnostics interface inherits theme tokens from the parent `app.html` when embedded as a tab. The CSS variables follow the unified token mapping system:

```css
:root {
  --np-bg: var(--npb-bg, #0c1526);
  --np-text: var(--npb-text, #e7eefc);
  --np-card-bg: var(--npb-card-bg, rgba(10,18,34,.45));
  --np-tab-active-bg: var(--npb-tab-active-bg, #3357d6);
}
```

**Sources:** [diagnostics.html:109-132]()

### Shell Redirect Logic

When accessed directly (not in an iframe), `diagnostics.html` redirects to `app.html?page=diagnostics.html` unless `?standalone=1` is in the URL. This ensures consistent navigation while allowing standalone development access.

**Sources:** [diagnostics.html:6-22]()

# Adding Custom Endpoints




This document guides developers through the process of creating new API endpoints in the now-playing backend. It covers the route module architecture, registration patterns, dependency injection, authentication, and best practices for extending the API.

For information about the overall backend architecture and existing endpoints, see [API Architecture](#8.1). For a complete reference of existing endpoints, see [API Endpoints Reference](#8.5).

---

## Route Module Architecture

The now-playing API uses a modular route organization pattern where endpoints are grouped into separate route files that export registration functions. This pattern keeps the main API file lean and organizes endpoints by functional area.

**Diagram: Route Module System**

```mermaid
graph TB
    Main["moode-nowplaying-api.mjs<br/>Express App Creation"]
    
    subgraph "Route Modules"
        Rating["src/routes/rating.routes.mjs<br/>registerRatingRoutes()"]
        Queue["src/routes/queue.routes.mjs<br/>registerQueueRoutes()"]
        Track["src/routes/track.routes.mjs<br/>registerTrackRoutes()"]
        Art["src/routes/art.routes.mjs<br/>registerArtRoutes()"]
        ConfigIndex["src/routes/config.routes.index.mjs<br/>registerAllConfigRoutes()"]
        Diagnostics["src/routes/config.diagnostics.routes.mjs<br/>registerConfigDiagnosticsRoutes()"]
    end
    
    subgraph "Dependency Providers"
        MPD["MPD Service<br/>mpdQueryRaw, mpdStickerSetSong"]
        Auth["Authentication<br/>requireTrackKey()"]
        Rating2["Rating Functions<br/>getRatingForFile, setRatingForFile"]
        YT["YouTube Hints<br/>getYoutubeQueueHint()"]
    end
    
    Main -->|"import & call"| Rating
    Main -->|"import & call"| Queue
    Main -->|"import & call"| Track
    Main -->|"import & call"| Art
    Main -->|"import & call"| ConfigIndex
    
    ConfigIndex -->|"delegates to"| Diagnostics
    
    Rating -->|"uses"| Auth
    Rating -->|"uses"| Rating2
    Queue -->|"uses"| Auth
    Diagnostics -->|"uses"| Auth
    Diagnostics -->|"uses"| Rating2
    Diagnostics -->|"uses"| YT
    
    Rating -->|"registers routes on"| Main
    Queue -->|"registers routes on"| Main
    Diagnostics -->|"registers routes on"| Main
```

**Sources:** [moode-nowplaying-api.mjs:212-220](), [src/routes/config.diagnostics.routes.mjs:170-171]()

---

## File Organization

Route modules follow a consistent file naming and location pattern:

| Route Type | File Pattern | Example |
|------------|-------------|---------|
| Top-level features | `src/routes/{feature}.routes.mjs` | `rating.routes.mjs` |
| Config subsections | `src/routes/config.{subsection}.routes.mjs` | `config.diagnostics.routes.mjs` |
| Nested modules | `src/routes/{parent}-{child}.routes.mjs` | `podcasts-episodes.routes.mjs` |
| Aggregator | `src/routes/{parent}.routes.index.mjs` | `config.routes.index.mjs` |

**Sources:** [moode-nowplaying-api.mjs:212-220]()

---

## Route Registration Pattern

All route modules export a single registration function that accepts the Express app instance and a dependencies object.

**Diagram: Route Registration Flow**

```mermaid
sequenceDiagram
    participant Main as moode-nowplaying-api.mjs
    participant Module as Route Module
    participant Express as Express App
    participant Deps as Dependencies
    
    Main->>Main: Create Express app
    Main->>Main: Build dependencies object
    Main->>Module: import registerXxxRoutes
    Main->>Module: registerXxxRoutes(app, deps)
    
    Module->>Deps: Destructure needed dependencies
    Module->>Express: app.get('/endpoint', handler)
    Module->>Express: app.post('/endpoint', handler)
    Module-->>Main: Registration complete
    
    Note over Main: Server starts on port 3101
```

**Sources:** [moode-nowplaying-api.mjs:212-220](), [src/routes/config.diagnostics.routes.mjs:170-171]()

**Basic Route Module Template:**

```javascript
// src/routes/my-feature.routes.mjs

export function registerMyFeatureRoutes(app, deps) {
  // Destructure dependencies you need
  const { requireTrackKey, someService } = deps;

  // Define route handlers
  app.get('/my-feature/items', async (req, res) => {
    try {
      if (!requireTrackKey(req, res)) return;
      
      // Your logic here
      const items = await someService.getItems();
      
      return res.json({ ok: true, items });
    } catch (e) {
      return res.status(500).json({ ok: false, error: e?.message || String(e) });
    }
  });

  app.post('/my-feature/action', async (req, res) => {
    try {
      if (!requireTrackKey(req, res)) return;
      
      const param = String(req.body?.param || '').trim();
      if (!param) {
        return res.status(400).json({ ok: false, error: 'param is required' });
      }
      
      // Your logic here
      const result = await someService.doAction(param);
      
      return res.json({ ok: true, result });
    } catch (e) {
      return res.status(500).json({ ok: false, error: e?.message || String(e) });
    }
  });
}
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:170-198](), [src/routes/config.diagnostics.routes.mjs:242-249]()

---

## Dependency Injection

Dependencies are passed to route modules via the `deps` object in the registration function. This pattern allows route modules to access shared functionality without tight coupling.

**Common Dependencies:**

| Dependency | Type | Purpose | Example Usage |
|------------|------|---------|---------------|
| `requireTrackKey` | Function | Authentication guard | `if (!requireTrackKey(req, res)) return;` |
| `getRatingForFile` | Function | Read MPD sticker rating | `const rating = await getRatingForFile(file);` |
| `setRatingForFile` | Function | Write MPD sticker rating | `await setRatingForFile(file, 4);` |
| `getYoutubeQueueHint` | Function | Get cached YouTube metadata | `const hint = getYoutubeQueueHint(url);` |
| `getAlexaWasPlaying` | Function | Get Alexa state snapshot | `const wp = getAlexaWasPlaying();` |

**Sources:** [src/routes/config.diagnostics.routes.mjs:171](), [src/routes/config.diagnostics.routes.mjs:854](), [src/routes/config.diagnostics.routes.mjs:1034]()

**Defining Dependencies in Main API:**

In `moode-nowplaying-api.mjs`, you'll need to add your new dependencies to the deps object passed to route registration functions. Look for the pattern where existing routes are registered:

```javascript
// In moode-nowplaying-api.mjs, around where other routes are registered
registerMyFeatureRoutes(app, {
  requireTrackKey,
  getRatingForFile,
  setRatingForFile,
  myNewDependency: someFunction,
  // ... other deps
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:170-171]()

---

## Authentication Pattern

All authenticated endpoints must call `requireTrackKey(req, res)` as the first action in the handler. This function returns `false` and sends a 403 response if authentication fails, allowing early return.

**Authentication Flow:**

```mermaid
graph LR
    Request["Client Request"]
    Auth["requireTrackKey(req, res)"]
    Forbidden["403 Forbidden<br/>res sent"]
    Handler["Route Handler Logic"]
    Response["200 OK<br/>JSON Response"]
    
    Request --> Auth
    Auth -->|"false"| Forbidden
    Auth -->|"true"| Handler
    Handler --> Response
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:244](), [moode-nowplaying-api.mjs:2046-2054]()

The `requireTrackKey` function checks for the track key in two locations:
- Query parameter: `?k=your-track-key`
- HTTP header: `X-Track-Key: your-track-key`

If `TRACK_KEY` is not configured in the environment, authentication is bypassed (returns `true`).

**Sources:** [moode-nowplaying-api.mjs:2046-2054]()

---

## Standard Response Patterns

All endpoints should follow consistent response patterns for success and error cases.

**Success Response:**

```javascript
return res.json({
  ok: true,
  // ... payload fields
  count: items.length,
  items: items
});
```

**Error Response Patterns:**

| Error Type | Status Code | Pattern |
|------------|-------------|---------|
| Validation error | 400 | `{ ok: false, error: 'param is required' }` |
| Authentication failure | 403 | Handled by `requireTrackKey` |
| Feature disabled | 403 | `{ ok: false, error: 'Feature is disabled' }` |
| Not found | 404 | `{ ok: false, error: 'Resource not found' }` |
| Dependency missing | 501 | `{ ok: false, error: 'dependency not wired' }` |
| Unexpected error | 500 | `{ ok: false, error: e?.message \|\| String(e) }` |

**Sources:** [src/routes/config.diagnostics.routes.mjs:245-248](), [src/routes/config.diagnostics.routes.mjs:252-256](), [src/routes/config.diagnostics.routes.mjs:872-873]()

**Error Handling Template:**

```javascript
app.post('/my-feature/action', async (req, res) => {
  try {
    // Auth check
    if (!requireTrackKey(req, res)) return;
    
    // Input validation
    const param = String(req.body?.param || '').trim();
    if (!param) {
      return res.status(400).json({ ok: false, error: 'param is required' });
    }
    
    // Feature gate check
    const enabled = await isFeatureEnabled('myFeature');
    if (!enabled) {
      return res.status(403).json({ ok: false, error: 'Feature is disabled' });
    }
    
    // Business logic
    const result = await doSomething(param);
    
    // Success
    return res.json({ ok: true, result });
    
  } catch (e) {
    // Unexpected errors
    return res.status(500).json({ ok: false, error: e?.message || String(e) });
  }
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:487-528](), [src/routes/config.diagnostics.routes.mjs:870-883]()

---

## Complete Example: Adding a Playlist Stats Endpoint

This example demonstrates creating a new endpoint that returns statistics about saved playlists.

**Step 1: Create Route Module File**

Create `src/routes/playlist-stats.routes.mjs`:

```javascript
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
import { MPD_HOST } from '../config.mjs';

const execFileP = promisify(execFile);

export function registerPlaylistStatsRoutes(app, deps) {
  const { requireTrackKey } = deps;

  app.get('/playlist-stats', async (req, res) => {
    try {
      if (!requireTrackKey(req, res)) return;
      
      const mpdHost = String(MPD_HOST || '10.0.0.254');
      
      // Get playlist list
      const { stdout: lsOut } = await execFileP('mpc', [
        '-h', mpdHost,
        'lsplaylists'
      ], { maxBuffer: 4 * 1024 * 1024 });
      
      const playlists = String(lsOut || '')
        .split(/\r?\n/)
        .map(line => line.trim())
        .filter(Boolean);
      
      // Get track count for each playlist
      const stats = [];
      for (const name of playlists) {
        try {
          const { stdout: plOut } = await execFileP('mpc', [
            '-h', mpdHost,
            'playlist', name
          ], { maxBuffer: 8 * 1024 * 1024 });
          
          const tracks = String(plOut || '')
            .split(/\r?\n/)
            .map(line => line.trim())
            .filter(Boolean);
          
          stats.push({
            name,
            trackCount: tracks.length
          });
        } catch {
          stats.push({ name, trackCount: 0 });
        }
      }
      
      return res.json({ 
        ok: true, 
        count: stats.length,
        playlists: stats 
      });
      
    } catch (e) {
      return res.status(500).json({ 
        ok: false, 
        error: e?.message || String(e) 
      });
    }
  });
}
```

**Step 2: Register in Main API File**

In `moode-nowplaying-api.mjs`, add the import at the top with other route imports:

```javascript
import { registerPlaylistStatsRoutes } from './src/routes/playlist-stats.routes.mjs';
```

Then register the routes after the app is created (around line 417-420):

```javascript
registerPlaylistStatsRoutes(app, { requireTrackKey });
```

**Step 3: Restart API Server**

```bash
pm2 restart api --update-env && pm2 logs api --lines 20
```

**Sources:** [moode-nowplaying-api.mjs:212-220](), [src/routes/config.diagnostics.routes.mjs:170-198](), [moode-nowplaying-api.mjs:18]()

---

## Request Parameter Patterns

**Query Parameters (GET requests):**

```javascript
app.get('/my-endpoint', async (req, res) => {
  const searchTerm = String(req.query?.search || '').trim();
  const limitRaw = Number(req.query?.limit);
  const limit = Number.isFinite(limitRaw) ? Math.max(1, Math.min(100, limitRaw)) : 10;
  
  // Use searchTerm and limit...
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:254](), [src/routes/config.diagnostics.routes.mjs:827-828]()

**Body Parameters (POST requests):**

```javascript
app.post('/my-endpoint', async (req, res) => {
  const name = String(req.body?.name || '').trim();
  const enabled = !!req.body?.enabled;
  const countRaw = Number(req.body?.count);
  const count = Number.isFinite(countRaw) ? Math.max(0, countRaw) : 0;
  
  // Validate required fields
  if (!name) {
    return res.status(400).json({ ok: false, error: 'name is required' });
  }
  
  // Use parameters...
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:340](), [src/routes/config.diagnostics.routes.mjs:490]()

---

## Working with MPD Commands

The diagnostics routes demonstrate common patterns for executing MPD commands via `mpc`.

**Diagram: MPD Command Execution Pattern**

```mermaid
graph TB
    Handler["Route Handler"]
    ExecFile["execFileP('mpc', args)"]
    MPC["mpc CLI<br/>on Pi4"]
    MPD["MPD Server<br/>:6600 on moOde"]
    Parse["Parse stdout"]
    Response["JSON Response"]
    
    Handler -->|"await"| ExecFile
    ExecFile -->|"spawns"| MPC
    MPC -->|"TCP socket"| MPD
    MPD -->|"results"| MPC
    MPC -->|"stdout"| ExecFile
    ExecFile -->|"returns { stdout, stderr }"| Handler
    Handler --> Parse
    Parse --> Response
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:259-268](), [src/routes/config.diagnostics.routes.mjs:348-350]()

**Common MPC Command Patterns:**

```javascript
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
import { MPD_HOST } from '../config.mjs';

const execFileP = promisify(execFile);

// Get current track metadata
const { stdout } = await execFileP('mpc', [
  '-h', String(MPD_HOST || '10.0.0.254'),
  '-f', '%file%\t%artist%\t%title%\t%album%',
  'current'
], { maxBuffer: 4 * 1024 * 1024 });

// Search library
const { stdout } = await execFileP('mpc', [
  '-h', String(MPD_HOST || '10.0.0.254'),
  '-f', '%file%',
  'find',
  'artist', 'John Mayer',
  'album', 'Continuum'
], { maxBuffer: 16 * 1024 * 1024 });

// Playback control
await execFileP('mpc', [
  '-h', String(MPD_HOST || '10.0.0.254'),
  'play'
]);

// Queue manipulation
await execFileP('mpc', [
  '-h', String(MPD_HOST || '10.0.0.254'),
  'add',
  'USB/Music/Artist/Album/track.flac'
]);
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:259-268](), [src/routes/config.diagnostics.routes.mjs:348-350](), [src/routes/config.diagnostics.routes.mjs:491-498](), [src/routes/config.diagnostics.routes.mjs:813-814]()

---

## Configuration File Access

Some endpoints may need to read or modify the runtime configuration file.

```javascript
import fs from 'node:fs/promises';

export function registerMyConfigRoutes(app, deps) {
  const { requireTrackKey } = deps;
  
  const configPath = process.env.NOW_PLAYING_CONFIG_PATH || 
    `${process.cwd()}/config/now-playing.config.json`;
  
  app.get('/my-config', async (req, res) => {
    try {
      if (!requireTrackKey(req, res)) return;
      
      const raw = await fs.readFile(configPath, 'utf8');
      const cfg = JSON.parse(raw);
      
      const mySetting = cfg?.features?.mySetting ?? false;
      
      return res.json({ ok: true, mySetting });
      
    } catch (e) {
      return res.status(500).json({ ok: false, error: e?.message || String(e) });
    }
  });
  
  app.post('/my-config', async (req, res) => {
    try {
      if (!requireTrackKey(req, res)) return;
      
      const value = !!req.body?.value;
      
      const raw = await fs.readFile(configPath, 'utf8');
      const cfg = JSON.parse(raw);
      
      if (!cfg.features) cfg.features = {};
      cfg.features.mySetting = value;
      
      await fs.writeFile(configPath, JSON.stringify(cfg, null, 2), 'utf8');
      
      return res.json({ ok: true, mySetting: value });
      
    } catch (e) {
      return res.status(500).json({ ok: false, error: e?.message || String(e) });
    }
  });
}
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:172](), [src/routes/config.diagnostics.routes.mjs:189-197]()

---

## SSH Command Execution

For operations that require SSH access to the moOde host (e.g., executing `moodeutl`, controlling systemd services):

```javascript
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
import { MOODE_SSH_HOST, MOODE_SSH_USER } from '../config.mjs';

const execFileP = promisify(execFile);

// Execute a remote command via SSH
app.post('/remote-action', async (req, res) => {
  try {
    if (!requireTrackKey(req, res)) return;
    
    const sshHost = String(MOODE_SSH_HOST || '10.0.0.254').trim();
    const sshUser = String(MOODE_SSH_USER || 'moode').trim();
    
    // Example: Check a service status
    const cmd = `sudo systemctl is-active mpd`;
    
    const { stdout } = await execFileP('ssh', [
      '-o', 'BatchMode=yes',
      '-o', 'ConnectTimeout=6',
      `${sshUser}@${sshHost}`,
      cmd
    ], { timeout: 10000, maxBuffer: 1024 * 1024 });
    
    const active = String(stdout || '').trim() === 'active';
    
    return res.json({ ok: true, serviceActive: active });
    
  } catch (e) {
    return res.status(500).json({ ok: false, error: e?.message || String(e) });
  }
});
```

**Sources:** [src/routes/config.diagnostics.routes.mjs:128-132](), [src/routes/config.diagnostics.routes.mjs:390-392](), [src/routes/config.diagnostics.routes.mjs:421-426]()

---

## Testing Your Endpoint

**Using the Diagnostics Interface:**

The diagnostics UI ([diagnostics.html](#9.3)) provides a live API testing tool at `http://your-pi:8101/diagnostics.html`.

**Manual Testing with curl:**

```bash