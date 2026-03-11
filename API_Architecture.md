# API Architecture

# API Architecture

Relevant source files

* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page documents the backend API server architecture, including the Express application structure, route organization, authentication mechanisms, and caching strategies. For information about specific API endpoints and their parameters, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference). For MPD integration details, see [MPD Integration](/teacherguy2020/now-playing/8.2-mpd-integration).

---

## Express Application Structure

The API server runs on port **3101** as a standalone Express application. The main entry point initializes the app with CORS support and JSON body parsing up to 50MB.

**Sources:** [moode-nowplaying-api.mjs417-419](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L417-L419)

**Sources:** [moode-nowplaying-api.mjs417-419](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L417-L419)

### Port and Environment Configuration

The API server listens on port 3101 (configurable via `PORT` environment variable). This separation from the UI server (port 8101) allows independent scaling and restart without affecting static file serving.

| Configuration | Source | Default |
| --- | --- | --- |
| `PORT` | Environment variable | 3101 |
| `LOCAL_ADDRESS` | Environment variable | LAN-bound interface |
| `TRACK_KEY` | Environment variable | Optional auth token |
| `HTTPS_PROXY` / `HTTP_PROXY` | Environment variable | Optional proxy URL |

**Sources:** [moode-nowplaying-api.mjs197-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L205)

---

## Route Organization

Routes are organized into modular registration functions, each handling a distinct feature domain. The main API file imports and registers these route modules.

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220)

### Route Registration Pattern

Each route module exports a `register*Routes(app, deps)` function that receives the Express app instance and a dependency injection object. This pattern allows routes to access shared services without circular dependencies.

**Example registration in main API file:**

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220)

### Route Naming Conventions

| Prefix | Purpose | Example |
| --- | --- | --- |
| `/now-playing` | Real-time playback state | `GET /now-playing` |
| `/rating/*` | MPD sticker-based ratings | `GET /rating`, `POST /rating` |
| `/queue/*` | Queue operations | `POST /queue/add`, `POST /queue/clear` |
| `/art/*` | Album art serving | `GET /art/current.jpg` |
| `/peppy/*` | VU meter data | `GET /peppy/vumeter`, `PUT /peppy/vumeter` |
| `/alexa/*` | Voice control state | `GET /alexa/was-playing` |
| `/config/*` | Admin and diagnostics | `GET /config/runtime` |
| `/config/diagnostics/*` | Queue inspection | `GET /config/diagnostics/queue` |
| `/config/library-health/*` | Library management | `GET /config/library-health` |
| `/config/queue-wizard/*` | Queue builder | `POST /config/queue-wizard/preview` |

**Sources:** [moode-nowplaying-api.mjs5-15](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L5-L15) [config.diagnostics.routes.mjs199-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L199-L240)

---

## Authentication and Security

### trackKey Mechanism

The API uses an optional shared secret token (`TRACK_KEY`) for authentication. When enabled, protected endpoints require the key to be passed either as a query parameter `k` or as a custom header `x-track-key`.

**Implementation:**

**Sources:** [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054)

### Protected vs Public Endpoints

| Endpoint Pattern | Authentication Required | Purpose |
| --- | --- | --- |
| `GET /now-playing` | No | Public read access |
| `GET /art/*` | No | Public art serving |
| `POST /rating` | Yes | Write operations |
| `POST /queue/*` | Yes | Queue modifications |
| `GET /config/*` | Yes | Admin interfaces |
| `POST /mpd/*` | Yes | Direct MPD control |

**Sources:** [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054) [config.diagnostics.routes.mjs244-248](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L244-L248)

---

## Caching Strategies

The API implements multiple caching layers to optimize performance and reduce load on MPD, external APIs, and the filesystem.

**Sources:** [moode-nowplaying-api.mjs369-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L369-L385) [moode-nowplaying-api.mjs2068-2112](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2112) [moode-nowplaying-api.mjs520-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L520-L646)

### Rating Cache (2.5s TTL)

The rating cache prevents excessive MPD sticker database queries. Each file's rating is cached in memory for 2.5 seconds.

**Implementation details:**

* Cache key: file path (string)
* Cache value: `{ rating: number, ts: number }`
* Eviction: Time-based (2.5s) + LRU fallback
* Cache miss: Falls back to `mpdStickerGetSong(file, 'rating')`

**Sources:** [moode-nowplaying-api.mjs2464-2473](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2464-L2473)

### Art Cache (Persistent Disk)

Album art images are cached on disk using SHA-1 hashes of the art source URL as keys. Two sizes are maintained:

* `{sha1}_640.jpg` - 640x640 resized image via `sharp`
* `{sha1}_bg_640_blur.jpg` - Background blur variant

**Key generation function:**

**Sources:** [moode-nowplaying-api.mjs374-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L374-L385) [moode-nowplaying-api.mjs1631-1658](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1631-L1658)

### YouTube Resolve Cache (45min TTL)

YouTube stream URL resolution via `yt-dlp` is expensive (~3-5s per call). The API caches resolved stream URLs and metadata for 45 minutes.

**Cache structure:**

**Sources:** [moode-nowplaying-api.mjs2068-2112](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2112)

### Podcast Map Cache (60s TTL)

Podcast episode metadata maps are loaded from disk and cached in memory for 60 seconds to avoid repeated filesystem reads during now-playing enrichment.

**Sources:** [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646)

### Radio Metadata Holdback

Radio stream metadata changes frequently (sometimes multiple times per second). The holdback system stabilizes metadata by requiring it to remain unchanged for 1.5-6 seconds (longer for classical stations) before promoting to "stable" state.

**Holdback policy:**

* Normal stations: 1.5s holdback
* Classical stations (WFMT, KDFC, BBC Radio 3): 6s holdback
* Reset trigger: `elapsed` counter jumps backward >3s (stream change)

**Sources:** [moode-nowplaying-api.mjs41-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L41-L158)

---

## Network Configuration

### Agent Selection (LAN vs External)

The API uses different HTTP agents for LAN-bound requests (to moOde) versus external API calls. This ensures traffic to moOde uses a specific local network interface while external traffic uses the default route.

**Sources:** [moode-nowplaying-api.mjs495-512](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L495-L512)

**Implementation:**

**Sources:** [moode-nowplaying-api.mjs501-512](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L501-L512)

### Proxy Support

The API supports HTTP/HTTPS proxies via `undici` for external requests. Proxy configuration is read from environment variables and applied globally.

**Sources:** [moode-nowplaying-api.mjs369-372](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L369-L372)

---

## Specialized Endpoints

### PeppyMeter Bridge

The API acts as a bridge between PeppyMeter (running on moOde) and the UI. PeppyMeter POSTs VU meter data ~10 times per second to `/peppy/vumeter`, which the API stores in memory. UI clients poll `GET /peppy/vumeter` to retrieve the latest data.

**Data structure:**

**PUT endpoint** (accepts data from PeppyMeter):

* Validates and clamps numeric values to 0-100 range
* Supports multiple field name variations (`fft`, `bands`, `bins`, `spectrum`)
* Handles per-channel spectrum arrays
* Updates timestamp for freshness detection

**GET endpoint** (serves data to UI):

* Returns latest VU data + age in milliseconds
* Includes `fresh: boolean` flag (true if age < 4s)

**Sources:** [moode-nowplaying-api.mjs422-490](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L422-L490)

### YouTube Proxy Workers

The API spawns on-demand `yt-dlp` + `ffmpeg` workers to proxy YouTube streams. This is necessary because YouTube stream URLs expire quickly (typically 6 hours). Workers are limited to a maximum of 2 concurrent instances.

**Worker lifecycle:**

1. Client requests `/youtube/proxy/{id}`
2. API spawns `yt-dlp` to resolve stream URL
3. `yt-dlp` stdout pipes to `ffmpeg` stdin
4. `ffmpeg` transcodes and streams to HTTP response
5. Worker is tracked in `youtubeProxyWorkers` map
6. Dead/excess workers are pruned every 15 seconds

**Pruning logic:**

* Remove workers with `exitCode !== null` or `killed === true`
* If `> YT_PROXY_MAX_WORKERS`, kill oldest worker

**Sources:** [moode-nowplaying-api.mjs526-574](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L526-L574)

---

## Dependency Injection Pattern

Route modules receive dependencies via a `deps` object rather than importing them directly. This improves testability and avoids circular dependencies.

**Example from diagnostics routes:**

**Sources:** [config.diagnostics.routes.mjs170-172](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L170-L172)

**Common injected dependencies:**

| Dependency | Purpose |
| --- | --- |
| `requireTrackKey` | Authentication check |
| `getRatingForFile` | Read rating from MPD stickers |
| `setRatingForFile` | Write rating to MPD stickers |
| `getAlexaWasPlaying` | Retrieve Alexa state snapshot |
| `getYoutubeNowPlayingHint` | Get current YouTube metadata |
| `getYoutubeQueueHint` | Get queued YouTube metadata |

**Sources:** [config.diagnostics.routes.mjs170-172](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L170-L172)

---

## Error Handling Strategy

The API uses per-route try/catch blocks with standardized JSON error responses. There is no global error handler; each route is responsible for catching and formatting its own errors.

**Standard error response format:**

**HTTP status code conventions:**

* `200` - Success
* `400` - Bad request (missing/invalid parameters)
* `403` - Forbidden (trackKey authentication failure)
* `404` - Not found (art/resource missing)
* `500` - Internal server error (unexpected exception)

**Sources:** [config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L242-L249) [config.diagnostics.routes.mjs486-485](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L486-L485)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/8.1-api-architecture
