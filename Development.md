# Development

# Development

Relevant source files

* [diagnostics.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [scripts/diagnostics.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page provides an overview of development practices, tools, and architectural patterns for extending the now-playing system. It covers the development environment, debugging tools, API structure, and common workflows.

For specific tutorials on implementation tasks, see [Development Workflow](/teacherguy2020/now-playing/10.1-development-workflow), [Adding Custom Endpoints](/teacherguy2020/now-playing/10.2-adding-custom-endpoints), or [UI Extension Patterns](/teacherguy2020/now-playing/10.3-ui-extension-patterns). For system administration and configuration, see [Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management).

---

## Development Environment

The now-playing system runs as two independent Node.js processes on separate ports:

| Service | Port | Purpose | Entry Point |
| --- | --- | --- | --- |
| API Server | 3101 | RESTful API, MPD communication, caching | `moode-nowplaying-api.mjs` |
| Web UI Server | 8101 | Static HTML/CSS/JS, iframes, assets | `./public/` directory |

Both servers must be running for full system functionality. The API server communicates with MPD on the moOde host (typically port 6600), while the web UI loads pages that make XHR requests back to the API server.

**Sources:** [moode-nowplaying-api.mjs1-420](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L420)

---

## Diagnostics Interface

The primary development tool is `diagnostics.html`, a comprehensive testing interface accessible at `http://localhost:8101/diagnostics.html`. This interface provides endpoint testing, live UI previews, queue inspection, and playback control without requiring external tools like Postman or curl.

### Endpoint Testing

The request card displays an endpoint catalog loaded from `/config/diagnostics/endpoints`, which includes all registered API routes with their HTTP methods, paths, and sample request bodies. The catalog supports:

* **Filtering**: Live search across endpoint paths, methods, and groups
* **Favorites**: Star frequently-used endpoints for quick access
* **State persistence**: Last endpoint, request body, and settings saved in `localStorage`
* **curl export**: Copy button generates equivalent curl command

The endpoint catalog is generated server-side to ensure accuracy and is organized into groups like "Now Playing", "Queue Wizard", "Library Health", and "Runtime/Admin".

**Sources:** [diagnostics.html136-176](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L136-L176) [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185) [src/routes/config.diagnostics.routes.mjs199-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L249)

### Live UI Previews

Five collapsible cards embed live iframes of the main UI pages, each with independent zoom controls and reload buttons:

| Preview | Viewport Size | Default Zoom | Purpose |
| --- | --- | --- | --- |
| index.html | 1920×1080 | 55% | Desktop now-playing display |
| player.html | 1280×400 | 45% | Minimal player renderer |
| peppy.html | 1280×400 | 60% | VU meter display (kiosk mode) |
| controller.html | 430×932 | 65% | Mobile interface |
| kiosk.html | 1280×400 | 55% | Library browser |

Each preview maintains the native viewport dimensions and scales the content using CSS transforms. The refresh logic detects whether the diagnostics page is embedded in `app.html` (same-origin) or standalone, and adjusts the iframe source URLs accordingly.

**Sources:** [diagnostics.html179-287](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L179-L287) [scripts/diagnostics.js225-299](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L225-L299)

### Queue Inspection

The queue card displays the current MPD queue with enriched metadata including:

* Position, artist, title, album
* Stream type detection (radio, YouTube, podcast)
* Station name and genre from radio catalog
* Album art thumbnails
* Rating stars (if ratings enabled)
* Favorite station toggle
* Transport controls (play/pause/next/prev)
* Inline playback (click any track to play)
* Move up/down and remove buttons

The queue endpoint `/config/diagnostics/queue` performs several enrichment steps:

1. Fetches MPD queue via `mpc playlist`
2. Loads radio station metadata from moOde's SQLite database via SSH
3. Matches stream URLs to station names using catalog and recent queue maps
4. Resolves YouTube video metadata from cached hints
5. Applies iHeartRadio metadata cleaning for blob-encoded tags
6. Fetches ratings from MPD sticker database

**Sources:** [scripts/diagnostics.js411-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L411-L477) [src/routes/config.diagnostics.routes.mjs991-1122](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L991-L1122)

---

## API Architecture

The backend API uses Express.js with a modular route registration pattern. All routes are registered in the main file via functions imported from `src/routes/*.routes.mjs`.

### Route Registration Pattern

Each route module exports a function that accepts the Express app and a dependencies object:

This pattern enables:

* **Dependency injection**: Functions like `getRatingForFile` are passed as parameters
* **Authentication gating**: `requireTrackKey` enforces the `x-track-key` header requirement
* **Isolated testing**: Routes can be tested independently by mocking dependencies
* **Lazy loading**: Heavy dependencies (e.g., podcast operations) can be conditionally loaded

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) [src/routes/config.diagnostics.routes.mjs170-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L249)

### Authentication

The `x-track-key` header is required for all mutation endpoints and some read endpoints. The `requireTrackKey` function validates the header against the configured `TRACK_KEY`:

* Returns `false` and sends HTTP 403 if missing or invalid
* Returns `true` if valid or authentication is disabled
* Optional endpoints can call `requireTrackKey` conditionally

The diagnostics interface stores the track key in a hidden input field and automatically includes it in requests when the "send x-track-key" checkbox is enabled.

**Sources:** [diagnostics.html163-166](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L163-L166) [scripts/diagnostics.js553-567](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L553-L567)

---

## Development Workflow Patterns

### 1. Endpoint Development Cycle

The typical workflow for adding a new API endpoint:

### 2. State Persistence

The diagnostics interface persists development state in `localStorage`:

| Key | Content | Purpose |
| --- | --- | --- |
| `diagnostics:favorites:v1` | Array of endpoint keys | Starred endpoints |
| `diagnostics:endpointFilter:v1` | Filter string | Search query |
| `diagnostics:lastEndpoint:v1` | Endpoint key | Last selected endpoint |
| `diagnostics:requestState:v1` | Object with overrides | Custom method/path/body per endpoint |
| `diagnostics:*CardCollapsed:v1` | Boolean flags | UI collapse states |

This enables seamless context switching between endpoints during development.

**Sources:** [scripts/diagnostics.js100-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L100-L154)

### 3. Queue Manipulation Testing

The diagnostics queue card provides comprehensive playback control for testing queue-related features:

* **Playback actions**: play, pause, stop, next, prev, shuffle, repeat, consume
* **Position control**: move tracks up/down, remove, play specific position
* **Ratings**: Inline star rating buttons (if ratings feature enabled)
* **Station favorites**: Toggle favorite status for radio streams
* **Album operations**: Add album, add artist shuffle with filters

All actions return updated MPD status and automatically refresh the queue display.

**Sources:** [src/routes/config.diagnostics.routes.mjs487-928](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L928) [scripts/diagnostics.js356-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L356-L374)

---

## Debugging Tools

### Runtime Verification

The diagnostics interface displays system health pills at the top:

* **API Pill**: Confirms API server reachability and port
* **Web Pill**: Confirms web UI server port
* **Alexa Pill**: Shows Alexa feature state and domain status
* **moOde Pill**: Indicates SSH connectivity to moOde host

Pills change color based on state:

* Green: Operational
* Yellow: Warning (e.g., missing Alexa domain)
* Red: Failed (e.g., API unreachable)
* Gray: Disabled

**Sources:** [scripts/diagnostics.js187-344](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L187-L344)

### Request Inspection

Every API request displays:

* HTTP method and full URL
* Response status code
* Response time in milliseconds
* Response body (formatted JSON or raw text)
* For image responses: inline preview with dimensions

The "Copy as curl" button generates an equivalent curl command for sharing or debugging outside the browser.

**Sources:** [scripts/diagnostics.js775-797](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L775-L797)

### Console Logging

The diagnostics interface includes a debug logger (disabled by default) that can be enabled by changing `dbg = () => {}` to `dbg = console.log`:

This logs:

* Frame reload events with URLs
* Runtime configuration loading
* Endpoint catalog loading
* Queue refresh cycles

**Sources:** [scripts/diagnostics.js3](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L3-L3)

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

**Sources:** [moode-nowplaying-api.mjs1-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L220) [diagnostics.html1-325](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L325)

---

## Common Development Tasks

### Adding a Diagnostic Endpoint

1. Add the endpoint to the catalog in `config.diagnostics.routes.mjs`:

2. Implement the handler:

3. Restart the API server
4. Open diagnostics.html and filter for your new endpoint

**Sources:** [src/routes/config.diagnostics.routes.mjs199-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L240)

### Testing MPD Commands

Use the diagnostics playback actions or add a custom endpoint:

**Sources:** [src/routes/config.diagnostics.routes.mjs487-928](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L928)

### Debugging UI Communication

Enable the console logger in diagnostics.js and watch the browser console for:

* Frame load events
* Runtime configuration fetches
* Endpoint catalog loads
* Queue refresh cycles

Set breakpoints in the request execution flow (`run()` function) to inspect headers, bodies, and responses.

**Sources:** [scripts/diagnostics.js549-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L549-L609)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/10-development
