# Diagnostics Interface

# Diagnostics Interface

Relevant source files

* [diagnostics.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html)
* [scripts/diagnostics.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js)

The diagnostics interface (`diagnostics.html`) is a comprehensive development and debugging tool that provides endpoint testing, live UI previews, and queue inspection capabilities. This interface is designed for developers and administrators to test API endpoints, monitor UI rendering, and control playback without switching contexts.

For general system configuration, see [Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management). For service-level administration, see [Service Control](/teacherguy2020/now-playing/9.2-service-control). For API endpoint reference, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference).

---

## Overview

The diagnostics interface serves three primary functions:

1. **Endpoint Testing**: Interactive testing of any backend API endpoint with request customization and response inspection
2. **Live UI Previews**: Real-time embedded previews of all UI variants (index, player, peppy, controller, kiosk) with zoom controls
3. **Queue Management**: Visual queue inspection with playback controls, ratings, and track manipulation

The interface is accessible at `http://<host>:8101/diagnostics.html` and can be embedded within `app.html` as a tab or accessed standalone via `?standalone=1` query parameter.

**Sources:** [diagnostics.html1-24](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L24)

---

## Accessing the Interface

### Shell Redirect Pattern

When accessed as a standalone page without the `?standalone=1` parameter, the interface automatically redirects to `app.html?page=diagnostics.html` to maintain consistent navigation. This behavior is controlled by an inline script that runs before the page fully loads:

**Sources:** [diagnostics.html6-22](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L6-L22)

### Standalone Mode

Adding `?standalone=1` prevents the redirect and adds the `standaloneMode` class to hide certain UI elements like the hero section:

**Sources:** [diagnostics.html27-28](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L27-L28)

---

## Endpoint Testing System

### Endpoint Catalog Architecture

The diagnostics interface maintains a catalog of available endpoints that can be tested. The catalog is loaded dynamically from the backend and merged with a fallback list to ensure new endpoints appear even if the running API server has an older catalog.

**Endpoint Structure:**

| Field | Type | Purpose |
| --- | --- | --- |
| `name` | string | Display name (defaults to `path`) |
| `method` | string | HTTP method (GET, POST) |
| `path` | string | URL path |
| `body` | object | Default JSON body for POST requests |
| `group` | string | Category label (e.g., "Queue Wizard", "Library Health") |

**Sources:** [scripts/diagnostics.js8-96](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L8-L96) [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185)

### Request Configuration UI

The request configuration card uses a responsive grid layout that adapts to viewport width:

**Sources:** [diagnostics.html84-89](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L84-L89)

**UI Controls:**

| Control | Element ID | Function |
| --- | --- | --- |
| Filter | `#endpointFilter` | Search by path/group/method |
| Endpoint | `#endpoint` | Dropdown with favorites + grouped options |
| Method | `#method` | GET or POST selector |
| Path | `#path` | Editable URL path |
| Body | `#body` | JSON editor (shown for POST only) |
| Run | `#runBtn` | Execute request |
| Favorite | `#favBtn` | Toggle favorite status |
| Copy curl | `#copyCurlBtn` | Generate curl command |
| trackKey | `#useTrackKey` | Include x-track-key header |

**Sources:** [diagnostics.html136-174](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L136-L174)

### Favorites System

Favorites are persisted to `localStorage` under the key `diagnostics:favorites:v1` as an array of endpoint keys. The endpoint key format is `"METHOD PATH"` (e.g., `"GET /now-playing"`).

Favorites appear in a separate `<optgroup label="⭐ Favorites">` at the top of the dropdown, sorted alphabetically.

**Sources:** [scripts/diagnostics.js100-102](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L100-L102) [scripts/diagnostics.js122-124](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L122-L124) [scripts/diagnostics.js505-512](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L505-L512)

### Endpoint Filtering

The filter input provides real-time search across endpoint names, paths, methods, and groups:

The filter state is persisted to `localStorage` under `diagnostics:endpointFilter:v1`.

**Sources:** [scripts/diagnostics.js481-490](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L481-L490) [scripts/diagnostics.js134-140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L134-L140)

### Response Display

Responses are rendered in the `#outputCard` which appears after the request card when a request is run. The card handles both JSON and image responses:

**Response Elements:**

| Element | Purpose |
| --- | --- |
| `#meta` | Shows `METHOD url • HTTP status • latency` |
| `#out` | JSON or text response (monospace) |
| `#imageOut` | Image preview for art endpoints |
| `#status` | Request status ("Running…", "Done.", "Request failed.") |

**Sources:** [scripts/diagnostics.js549-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L549-L609) [diagnostics.html289-298](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L289-L298)

### Copy as curl

The "Copy as curl" button generates a shell command that replicates the current request:

**Sources:** [scripts/diagnostics.js775-796](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L775-L796)

### State Persistence

The interface persists multiple aspects of state to `localStorage`:

| Key | Content | Purpose |
| --- | --- | --- |
| `diagnostics:favorites:v1` | Array of endpoint keys | Favorite endpoints |
| `diagnostics:endpointFilter:v1` | String | Filter text |
| `diagnostics:lastEndpoint:v1` | Endpoint key | Last selected endpoint |
| `diagnostics:requestState:v1` | Object | `useTrackKey` flag + endpoint overrides |

The `requestState` object stores per-endpoint overrides for method, path, and body, allowing customization to persist across page reloads:

**Sources:** [scripts/diagnostics.js100-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L100-L154) [scripts/diagnostics.js820-834](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L820-L834)

---

## Live UI Previews

### Preview Card Architecture

The interface embeds five UI variants as iframes with individual zoom controls and collapse/expand functionality:

**Preview Cards:**

| Card ID | Page | Default Zoom | Viewport Size | Collapse Key |
| --- | --- | --- | --- | --- |
| `liveCard` | `index.html` | 55% | 1920×1080 | `diagnostics:liveCardCollapsed:v1` |
| `playerCard` | `player.html` | 45% | 1280×400 | `diagnostics:playerCardCollapsed:v1` |
| `peppyCard` | `peppy.html?kiosk=1` | 60% | 1280×400 | `diagnostics:peppyCardCollapsed:v1` |
| `mobileCard` | `controller.html` | 65% | 430×932 | `diagnostics:mobileCardCollapsed:v1` |
| `kioskCard` | `kiosk.html` | 55% | 1280×400 | `diagnostics:kioskCardCollapsed:v1` |

**Sources:** [diagnostics.html179-287](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L179-L287) [scripts/diagnostics.js104-108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L104-L108) [scripts/diagnostics.js214-223](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L214-L223)

### Zoom Implementation

Zoom is implemented using CSS `transform: scale()` applied to a wrapper div that contains the iframe. The iframe itself maintains fixed dimensions matching the target viewport:

**Sources:** [scripts/diagnostics.js225-238](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L225-L238)

### Frame Refresh Logic

The `refreshPreviewFrame()` function handles iframe URL construction with cross-origin considerations:

The `t=${Date.now()}` cache buster ensures the iframe reloads even if the URL is unchanged.

**Sources:** [scripts/diagnostics.js246-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L246-L279)

### Runtime Initialization

During startup, `loadRuntime()` fetches configuration and initializes all preview frames with the correct UI port:

**Sources:** [scripts/diagnostics.js301-344](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L301-L344)

---

## Queue Inspector

### Queue Display

The queue inspector fetches queue data from `/config/diagnostics/queue` and renders an interactive list with thumbnails, metadata, and controls. The rendering logic handles multiple track types (local files, radio streams, YouTube streams, podcasts):

**Sources:** [scripts/diagnostics.js411-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L411-L477)

### Track Rendering Logic

The track rendering function adapts its display based on track type:

**Radio Streams:**

* Artist → Station name
* Title → Current metadata (if head) or empty
* Album → Station genre
* Favorite button (heart) → Toggle favorite status

**YouTube Streams:**

* Artist → Video title (or "YouTube Audio Stream")
* Title → Channel name or "YouTube"
* No favorite button
* No rating stars

**Podcasts:**

* Detected by `/podcast/` path or "podcast" in metadata
* No rating stars (podcasts use different metadata)

**Local Files:**

* Standard artist/title/album display
* 5-star rating interface (if ratings enabled)

**Sources:** [scripts/diagnostics.js376-383](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L376-L383) [scripts/diagnostics.js442-471](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L442-L471)

### Stream Art Enrichment

For the currently-playing radio stream (head item), the queue inspector attempts to fetch enriched album art from `/now-playing` to replace moOde's default question-mark placeholder:

**Sources:** [scripts/diagnostics.js428-439](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L428-L439)

### Rating Interface

Rating stars are rendered as clickable buttons when ratings are enabled and the track is not a stream or podcast:

Clicking a star triggers an optimistic UI update followed by a POST to `/config/diagnostics/playback` with `action: "rate"`:

**Sources:** [scripts/diagnostics.js385-398](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L385-L398) [scripts/diagnostics.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L686-L712)

### Favorite Station Toggle

Radio streams display a heart button that toggles favorite status via `/config/queue-wizard/radio-favorite`:

Clicking the heart triggers a POST with the station file path and desired favorite state, then reloads the queue to reflect the change.

**Sources:** [scripts/diagnostics.js454-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L454-L456) [scripts/diagnostics.js647-671](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L647-L671)

---

## Playback Control Integration

### Playback Actions

The diagnostics interface integrates playback controls by sending POST requests to `/config/diagnostics/playback`:

**Sources:** [scripts/diagnostics.js358-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L358-L374)

### Event Delegation

All queue interactions use event delegation on `#queueWrap` to handle clicks efficiently:

**Click Targets:**

| Selector | Action |
| --- | --- |
| `[data-queue-playback]` | Transport control (play/pause/prev/next/shuffle/repeat) |
| `[data-queue-fav-file]` | Toggle station favorite |
| `[data-queue-play-pos]` | Play track at position |
| `[data-rate-file][data-rate-val]` | Set track rating |
| `[data-move-pos][data-move-dir]` | Move track up/down |
| `[data-remove-pos]` | Remove track from queue |

**Sources:** [scripts/diagnostics.js627-738](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L627-L738)

### Shuffle State Tracking

The interface tracks shuffle (random) state to display it correctly in the UI:

The `/config/diagnostics/playback` and `/config/diagnostics/queue` endpoints both return the current `randomOn` state.

**Sources:** [scripts/diagnostics.js346-356](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L346-L356) [scripts/diagnostics.js370](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L370-L370) [scripts/diagnostics.js423](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L423-L423)

### Auto-refresh on Transport Events

The interface listens for `heroTransport:update` events (dispatched by the hero transport section) and automatically refreshes the queue when playback state changes:

**Sources:** [scripts/diagnostics.js863-867](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L863-L867)

---

## Backend Integration

### Diagnostics Endpoints

The backend provides dedicated diagnostics endpoints that are not part of the main API surface:

**Primary Endpoints:**

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/config/diagnostics/endpoints` | GET | Return endpoint catalog with groups |
| `/config/diagnostics/queue` | GET | Return formatted queue with thumbnails |
| `/config/diagnostics/playback` | POST | Execute playback action (play/pause/move/rate/etc.) |

**Sources:** Backend endpoints are defined in `diagnostics.routes.mjs` (not shown in provided files but referenced throughout the UI code)

### Runtime Configuration

The interface loads runtime configuration to determine API/UI ports and feature flags:

The `ratingsEnabled` flag controls whether rating stars appear in the queue:

**Sources:** [scripts/diagnostics.js301-344](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L301-L344)

### Authentication

The interface respects the `x-track-key` header requirement controlled by the `#useTrackKey` checkbox:

The checkbox state is persisted to `localStorage` so it survives page reloads:

**Sources:** [scripts/diagnostics.js553-566](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L553-L566) [scripts/diagnostics.js817-819](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L817-L819)

---

## Theme Integration

The diagnostics interface uses the unified token mapping system introduced in phase 1 to ensure consistent theming:

The theme toggle button (provided by `scripts/theme-toggle.js`) switches between dark and light modes by adding/removing the `theme-light` class to `<body>`.

**Sources:** [diagnostics.html109-132](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L109-L132) [diagnostics.html306](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L306-L306)

---

## Development Workflow

### Using the Diagnostics Interface

**Common Workflows:**

1. **Testing a new endpoint:**

   * Use filter to find endpoint
   * Click "⭐ Favorite" to pin it
   * Customize path/body if needed
   * Click "Run request"
   * Review JSON output in `#out`
2. **Debugging UI rendering:**

   * Open appropriate preview card (live/player/peppy/controller/kiosk)
   * Adjust zoom to comfortable level
   * Use "Reload" button to refresh after code changes
   * "Open in new tab" for devtools inspection
3. **Testing queue operations:**

   * Load queue inspector
   * Click queue items to jump playback
   * Use move/remove buttons to test queue manipulation
   * Test rating stars for metadata updates
4. **Generating curl commands:**

   * Configure request as desired
   * Click "🧪 Copy as curl"
   * Paste in terminal for scripting/automation

**Sources:** All diagnostics interaction patterns described in [scripts/diagnostics.js1-868](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L1-L868)

---

## Performance Considerations

### Queue Loading Debouncing

The `loadQueue()` function uses an in-flight flag to prevent concurrent requests:

**Sources:** [scripts/diagnostics.js6](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L6-L6) [scripts/diagnostics.js411-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L411-L477)

### Viewport Rendering Optimization

Preview iframes maintain fixed dimensions regardless of zoom level, avoiding expensive layout recalculations. Only the CSS `transform: scale()` changes, which is hardware-accelerated:

**Sources:** [scripts/diagnostics.js232-234](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L232-L234)

### Cache Busting

Frame refreshes append `t=${Date.now()}` to ensure the browser doesn't serve stale content:

**Sources:** [scripts/diagnostics.js257](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L257-L257)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/9.3-diagnostics-interface
