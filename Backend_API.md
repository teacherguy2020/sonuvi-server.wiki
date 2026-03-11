# Backend API

# Backend API

Relevant source files

* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

The backend API is the core server-side component of the now-playing system, providing RESTful endpoints for all UI clients and external integrations. It runs as an Express.js application on port 3101, handling real-time playback state, MPD communication, art processing, podcast management, and YouTube proxying.

**Scope**: This page covers the overall backend architecture, design patterns, and request flow. For detailed documentation on specific subsystems, see:

* API route organization and authentication patterns → [API Architecture](/teacherguy2020/now-playing/8.1-api-architecture)
* MPD communication and sticker operations → [MPD Integration](/teacherguy2020/now-playing/8.2-mpd-integration)
* Album art caching and image processing → [Art Caching System](/teacherguy2020/now-playing/8.3-art-caching-system)
* RSS feeds and episode downloads → [Podcast Backend](/teacherguy2020/now-playing/8.4-podcast-backend)
* Complete endpoint reference → [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference)

---

## Express Server Foundation

The backend initializes as a standard Express.js application with CORS support and JSON body parsing configured for large payloads (50MB limit) to handle playlist operations and base64-encoded data transfers.

**Server Initialization**

**Sources**: [moode-nowplaying-api.mjs417-420](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L417-L420)

The application uses a modular route registration pattern where specialized route handlers are imported from the `src/routes/` directory and registered with dependency injection to share core services like `requireTrackKey`, `getRatingForFile`, and `setRatingForFile`.

**Route Registration Pattern**

**Sources**: [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220)

---

## Authentication & Request Validation

All API endpoints except public art serving routes require authentication via the `TRACK_KEY` mechanism. This key can be provided either as a query parameter `?k=<key>` or as a custom header `X-Track-Key`.

| Authentication Method | Implementation | Usage |
| --- | --- | --- |
| **Query Parameter** | `?k=<TRACK_KEY>` | Browser-based clients, art URLs |
| **Custom Header** | `X-Track-Key: <TRACK_KEY>` | AJAX requests, programmatic access |
| **Validation** | `requireTrackKey(req, res)` | Returns `true` if valid, sends 403 if invalid |

The `requireTrackKey` function provides a consistent authentication check across all protected routes:

**Sources**: [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054)

When `TRACK_KEY` is not configured (empty or undefined), authentication is bypassed and all endpoints are publicly accessible. This is typical for development environments but should be avoided in production.

---

## Core Service Architecture

The backend orchestrates four primary service modules, each handling a distinct domain of functionality. These services are implemented as collections of functions rather than classes, following a functional programming style.

**Service Module Diagram**

**Sources**: [moode-nowplaying-api.mjs207-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L207-L211) for MPD service imports, [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326) for podcast operations, [moode-nowplaying-api.mjs2068-2203](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2203) for YouTube service, [moode-nowplaying-api.mjs374-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L374-L385) for art service functions

### Service Communication Patterns

Services communicate with external systems using distinct patterns:

| Service | External System | Communication Method | Key Functions |
| --- | --- | --- | --- |
| **MPD** | Music Player Daemon | Raw TCP socket (`mpdQueryRaw`) | Port 6600, text protocol |
| **Podcast** | RSS feeds | HTTP fetch + XML parsing | `XMLParser` from `fast-xml-parser` |
| **YouTube** | yt-dlp CLI | Child process spawn | `execFileP('yt-dlp', ...)` |
| **Art** | Various (iTunes, moOde) | HTTP agents with LAN routing | `agentForUrl()` for LAN vs WAN |

**Sources**: [moode-nowplaying-api.mjs495-512](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L495-L512) for agent routing, [moode-nowplaying-api.mjs1312-1371](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1312-L1371) for podcast RSS parsing

---

## Multi-Tier Caching Strategy

The backend employs a sophisticated multi-tier caching architecture to minimize expensive operations like MPD sticker queries, external API calls, and image processing. Each cache has different characteristics optimized for its use case.

**Caching Layers Diagram**

**Sources**: [moode-nowplaying-api.mjs2068-2069](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2069) for ytResolveCache, [moode-nowplaying-api.mjs522-523](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L522-L523) for \_podcastCache, [moode-nowplaying-api.mjs526-552](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L526-L552) for YouTube hints system, [moode-nowplaying-api.mjs379-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L379-L385) for art cache paths

### Cache Invalidation & Lifecycle

Different caches use different invalidation strategies based on their data volatility:

* **Rating Cache**: 2.5-second TTL ensures recent changes are visible while reducing MPD sticker query load
* **YouTube Resolve Cache**: 45-minute TTL accommodates YouTube's stream URL expiration policies
* **Podcast Maps**: 60-second TTL balances freshness with filesystem read overhead
* **Art Cache**: No TTL (persists indefinitely); uses SHA-1 content addressing for immutability
* **YouTube Hints**: Persists to disk with 250ms debounce to survive server restarts

**Sources**: Cache TTL constants defined throughout [moode-nowplaying-api.mjs41-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L41-L49) for radio metadata, [moode-nowplaying-api.mjs522-523](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L522-L523) for podcast cache, [moode-nowplaying-api.mjs2068-2069](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2069) for YouTube resolve cache

---

## Request/Response Flow

A typical API request flows through authentication, caching layers, service invocation, and response formatting. The following sequence illustrates a `/now-playing` request, which is the most frequently polled endpoint (every 2 seconds from all connected clients).

**Now-Playing Request Sequence**

**Sources**: [moode-nowplaying-api.mjs71-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L71-L158) for radio metadata holdback, [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) for podcast enrichment

### Error Handling Patterns

The API uses consistent error handling across all routes:

1. **Try-catch wrappers**: All route handlers wrap logic in try-catch blocks
2. **JSON error responses**: Errors return `{ok: false, error: "message"}` structure
3. **HTTP status codes**: 400 for validation errors, 403 for auth failures, 500 for server errors
4. **Partial failure tolerance**: Services continue with degraded functionality when optional features fail

**Sources**: Error handling pattern visible in [src/routes/config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L249) (representative example showing standard try-catch-json pattern used throughout)

---

## Storage & Persistence

The backend maintains several persistent data stores on the filesystem, organized by function and access pattern.

**Storage Layout**

| Path | Type | Purpose | Update Frequency |
| --- | --- | --- | --- |
| `ART_CACHE_DIR/` | Binary (JPEG) | Processed album art (640x640, blurred backgrounds) | On demand, persists indefinitely |
| `PODCAST_MAP_DIR/` | JSON | Episode metadata lookup tables (`pod-*.json`) | Per RSS refresh (manual/scheduled) |
| `data/youtube-hints.json` | JSON | YouTube stream metadata for queue reconstruction | Every 250ms (debounced writes) |
| `data/animated-art-cache.json` | JSON | Motion art discovery results | On successful API query |
| `data/animated-art-h264/` | Binary (MP4) | Transcoded motion videos | On successful download + transcode |
| `config/now-playing.config.json` | JSON | Runtime configuration | Admin UI writes |
| `data/radio-queue-map.json` | JSON | Recent radio station metadata | Queue updates |

**Sources**: [moode-nowplaying-api.mjs197-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L205) for path constants, [moode-nowplaying-api.mjs520](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L520-L520) for podcast map directory, [moode-nowplaying-api.mjs529](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L529-L529) for YouTube hints path

### File I/O Patterns

The backend uses atomic write patterns for critical files to prevent corruption during concurrent access or server crashes:

**Atomic Write Implementation**

**Sources**: [moode-nowplaying-api.mjs1596-1629](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1596-L1629) for `writeFileAtomic()` implementation

---

## Configuration & Environment

The backend loads configuration from multiple sources with a defined precedence order:

1. **Environment variables** (highest priority)
2. **now-playing.config.json** (runtime configuration)
3. **Hard-coded defaults** (fallback values)

**Key Environment Variables**

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3101` | API server listen port |
| `MPD_HOST` | `10.0.0.254` | MPD server address |
| `MPD_PORT` | `6600` | MPD server port |
| `MOODE_SSH_HOST` | (from MPD\_HOST) | SSH target for moOde commands |
| `MOODE_SSH_USER` | `moode` | SSH username |
| `TRACK_KEY` | (empty) | API authentication key |
| `ENABLE_ALEXA` | `1` | Enable Alexa integration |
| `TRANSCODE_TRACKS` | `0` | Enable audio transcoding |

**Sources**: Configuration loading from [src/config.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs) (imported in [moode-nowplaying-api.mjs196-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L196-L205)), environment variable checks throughout main API file

---

## Performance Characteristics

The backend is optimized for low-latency responses to support 2-second polling from multiple concurrent clients:

* **Rating queries**: < 5ms (cache hit), < 50ms (cache miss with MPD sticker query)
* **Now-playing**: < 100ms typical (includes MPD status + currentsong + rating lookup)
* **Art serving**: < 10ms (cache hit), < 500ms (cache miss with sharp processing)
* **YouTube resolve**: < 2s (yt-dlp execution), 45-minute cache prevents frequent delays
* **Podcast RSS fetch**: < 3s typically, 60-second cache minimizes load

These targets are achieved through the multi-tier caching strategy, connection pooling (keepAlive HTTP agents), and local filesystem caching of processed assets.

**Sources**: Performance-critical caching TTLs defined in [moode-nowplaying-api.mjs2068-2069](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2068-L2069) for YouTube, [moode-nowplaying-api.mjs522-523](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L522-L523) for podcasts, rating cache TTL logic in sticker handling functions

---

Source: https://deepwiki.com/teacherguy2020/now-playing/8-backend-api
