# Media Library

# Media Library

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)
* [scripts/library-health.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js)
* [src/routes/config.library-health-animated-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs)
* [src/routes/config.library-health-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs)
* [src/routes/config.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.routes.mjs)

The Media Library subsystem provides tools for auditing, enriching, and managing the MPD music library hosted on the moOde audio player. It encompasses five major functional areas: library health monitoring and metadata repair, static album artwork management, animated cover art discovery and caching, podcast subscription and download automation, and internet radio station management.

For playback control and now-playing display, see [Playback Control](/teacherguy2020/now-playing/5-playback-control). For queue management and playlist construction, see [Queue Management](/teacherguy2020/now-playing/3-queue-management).

---

## Overview and Scope

The now-playing system does not host or store the music library itself—that remains on the moOde host managed by MPD. Instead, the Media Library subsystem provides administrative and enhancement tools that:

1. **Audit library metadata** via MPD queries to identify missing genres, ratings, MBIDs, and album art
2. **Enrich albums** with high-quality artwork from iTunes API and animated covers from Apple Music
3. **Manage podcasts** through RSS subscriptions, automated downloads, and retention policies
4. **Organize radio stations** with favorites management and metadata stabilization
5. **Batch update tags** for genres, ratings, and performer credits using SSH-based file operations

All library modification operations require the `x-track-key` header for authentication. The system accesses the moOde library through three mechanisms:

* **MPD protocol** (`mpc` commands over TCP port 6600) for metadata queries and playback control
* **SSH commands** to moOde host for direct file system access and tag editing (metaflac, ffmpeg)
* **HTTP API** to moOde's web interface for library update triggers and configuration

Sources: [config.html1-10](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1-L10) [library-health.html1-10](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L1-L10) [src/routes/config.library-health-animated-art.routes.mjs1-10](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L1-L10)

---

## System Architecture

**Architecture Pattern**: The Media Library follows a **query-enrich-apply** pattern where the backend queries MPD for library structure, enriches metadata via external APIs, and applies changes through SSH file operations. Each subsystem maintains its own persistent cache to minimize API calls and enable offline operation after initial discovery.

Sources: [library-health.html95-106](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L95-L106) [podcasts.html169-181](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html#L169-L181) [src/routes/config.library-health-animated-art.routes.mjs540-710](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L540-L710) [src/routes/config.library-health-art.routes.mjs1-15](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L1-L15)

---

## Backend Route Organization

**Route Naming Conventions**: All library management routes require `x-track-key` authentication header. Routes under `/config/library-health/*` handle metadata and artwork. Podcast routes use numeric IDs (`/podcasts/:id/*`) generated from RSS URL hashes. Job-based operations (animated art discovery, library scans) use a poll pattern with separate `/job` status endpoints.

Sources: [src/routes/config.library-health-animated-art.routes.mjs540-842](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L540-L842) [src/routes/config.library-health-art.routes.mjs9-319](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L9-L319)

---

## Library Health Scan Flow

**Scan Strategy**: The library health scan is a long-running background job that queries MPD's entire library via `mpc listall` with format strings extracting `%artist%\t%album%\t%genre%\t%file%`. The scan parses tens of thousands of tracks, aggregates statistics (missing genres, unrated tracks, MBID counts), and samples up to 100 tracks per category for the UI to display. The job state persists in memory (not disk) so the UI must poll the `/job` endpoint to track progress. Once complete, the cached results remain available until the next refresh.

Sources: [scripts/library-health.js300-370](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L300-L370) [scripts/library-health.js435-605](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L435-L605)

---

## Album Art Management

The system provides two parallel album art workflows:

### Static Artwork Pipeline

**Mode Options**: The POST `/album-art` endpoint accepts `mode` parameter:

* `cover`: Write `cover.jpg` only (fast, works for all formats)
* `embed`: Use `metaflac` to embed artwork in FLAC files only
* `both`: Combine both operations (recommended for FLAC albums)

The system resolves local file paths by trying multiple mount prefixes (`/mnt/SamsungMoode/`, `/mnt/OSDISK/`) since MPD folder paths are relative. Non-FLAC files are skipped during embed operations.

Sources: [src/routes/config.library-health-art.routes.mjs28-88](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L28-L88) [src/routes/config.library-health-art.routes.mjs174-318](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L174-L318)

### Animated Art Discovery

Animated artwork discovery is a background job system that queries iTunes API for album candidates, then checks `api.aritra.ovh` for Apple Music motion covers. When found, the system transcodes the source MP4 to H264 format for browser compatibility.

**Key Functions**:

* `lookupMotionForAlbum(artist, album)` - Core discovery logic with multi-candidate scoring
* `ensureH264ForSource(sourceUrl)` - FFmpeg transcode with in-flight deduplication
* `runBuildJob({limitAlbums, force, onlyKeys})` - Batch discovery across entire library

**Cache Structure** (`data/animated-art-cache.json`):

The `mp4H264` field points to the locally transcoded file served via `/media/:name` endpoint. The filename is a SHA-1 hash of the source URL, ensuring deduplication.

Sources: [src/routes/config.library-health-animated-art.routes.mjs62-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L62-L128) [src/routes/config.library-health-animated-art.routes.mjs313-391](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L313-L391) [src/routes/config.library-health-animated-art.routes.mjs412-480](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L412-L480)

---

## Rate Limiting and Backoff

**Rate Limit Strategy**: iTunes Search API allows 20 calls/minute. The system enforces a 3.4-second minimum interval via `appleItunesNextAllowedTs` (line 136). On 429 errors, `appleLookupBackoffUntil` pauses all lookups for 45 minutes globally (lines 249, 359). Discovery jobs skip albums during backoff periods to prevent cascading failures.

Sources: [src/routes/config.library-health-animated-art.routes.mjs131-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L131-L137) [src/routes/config.library-health-animated-art.routes.mjs239-255](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L239-L255) [src/routes/config.library-health-animated-art.routes.mjs315-320](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L315-L320)

---

## File Path Resolution

MPD returns relative file paths like `USB/SamsungMoode/Artist/Album/track.flac`. The backend must resolve these to absolute local paths for SSH-based operations. The resolution logic tries multiple prefixes:

The first accessible path wins. This handles:

* Direct `/mnt/` paths (already absolute)
* `USB/SamsungMoode/` prefix (external drive mount)
* `OSDISK/` prefix (SD card/internal storage)
* Relative paths requiring prefix guessing

Sources: [src/routes/config.library-health-art.routes.mjs225-242](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L225-L242)

---

## Storage and Caching

| Cache Type | File Path | Purpose | Format | TTL |
| --- | --- | --- | --- | --- |
| Animated art cache | `data/animated-art-cache.json` | Resolved motion art entries | JSON object keyed by `artist|album` | Persistent until cleared |
| H264 transcodes | `data/animated-art-h264/*.mp4` | Browser-compatible video files | H264 MP4, 720x720, 24fps | Persistent |
| Podcast episode maps | `data/podcast-maps/*.json` | RSS feed metadata and episodes | JSON array | Updated on refresh |
| Podcast downloads | `/mnt/.../Podcasts/ShowName/*.m4a` | Audio files | M4A/MP3 | Retention policy |
| Art cache (static) | `data/art-cache/*.jpg` | Resized album art | JPEG 640x640 | Persistent (SHA-1 keyed) |
| Radio favorites | `data/radio-favorites.json` | User-saved stations | JSON array | Persistent |

**Cache Invalidation**: Animated art entries can be cleared via POST `/clear` with album key. This deletes both the JSON entry and the H264 file. The `suppress` flag allows users to manually block motion art for specific albums without deleting the cache entry.

Sources: [src/routes/config.library-health-animated-art.routes.mjs10-13](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L10-L13) [src/routes/config.library-health-animated-art.routes.mjs743-779](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L743-L779)

---

## Frontend Integration Points

The library health UI (`library-health.html`) uses a tabbed "Operations Hub" pattern to organize related tools:

**UI State Management**: The `buildOperationsHub()` function dynamically moves DOM elements (originally flat `<details>` blocks) into a tabbed interface. Each tab button stores `data-op-tab` attribute and toggles panel visibility. Album context (selected folder) persists in a badge above the hub for cross-tool continuity.

Sources: [scripts/library-health.js486-547](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L486-L547) [scripts/library-health.js666-676](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L666-L676)

---

## Authentication and Security

All library management endpoints require the `x-track-key` header matching the value in `now-playing.config.json`. The backend validates this via the `requireTrackKey(req, res)` middleware function.

**Security Considerations**:

* Track key must be unique and secret (used for all config/admin operations)
* No CORS headers on config routes (same-origin policy enforced)
* SSH operations use key-based authentication (no passwords)
* File system writes are restricted to known mount paths (`/mnt/SamsungMoode/`, `/mnt/OSDISK/`)
* External API calls include user-agent identifying the system

Sources: [src/routes/config.library-health-art.routes.mjs9-10](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L9-L10) [src/routes/config.library-health-art.routes.mjs28-30](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L28-L30) [src/routes/config.library-health-animated-art.routes.mjs540-556](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L540-L556)

---

## Performance Optimizations

### Animated Art Deduplication

Multiple concurrent lookups for the same album are deduplicated using `runtimeLookupInFlight` Map:

This prevents API hammering when multiple UI instances (or rapid track changes) request the same album.

### H264 Transcode Queueing

FFmpeg transcodes are expensive (10-30 seconds per video). The `h264TranscodeInFlight` Map ensures only one transcode runs per source URL:

Multiple requests for the same video wait on the same promise instead of spawning duplicate FFmpeg processes.

Sources: [src/routes/config.library-health-animated-art.routes.mjs47-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L47-L128) [src/routes/config.library-health-animated-art.routes.mjs652-686](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L652-L686)

---

## Configuration Feature Flags

The config UI toggles library features via checkboxes that write to `now-playing.config.json`:

| Feature Flag | Config Path | Effect |
| --- | --- | --- |
| Podcasts | `features.podcasts` | Shows/hides podcast nav link, enables podcast routes |
| Radio artwork | `features.radio` | Enables per-track radio station artwork in now-playing |
| Ratings | `features.ratings` | Shows 5-star UI, enables sticker DB operations |
| Animated art | `motionArtEnabled` | UI-only toggle (localStorage), enables animated covers |
| Album personnel | `features.albumPersonnel` | Shows/hides performer credits on now-playing page |

The frontend reads these flags from `GET /config/runtime` on page load to adjust UI visibility.

Sources: [config.html255-301](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L301) [config.html388-399](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L388-L399)

---

## Related Documentation

* **[Library Health System](/teacherguy2020/now-playing/4.1-library-health-system)**: Detailed documentation of metadata audit, genre assignment, and rating operations
* **[Static Album Art](/teacherguy2020/now-playing/4.2-static-album-art)**: iTunes API integration, cover.jpg vs embedded artwork, ffmpeg operations
* **[Animated Art System](/teacherguy2020/now-playing/4.3-animated-art-system)**: Motion art discovery jobs, H264 transcoding, cache strategy
* **[Podcast Management](/teacherguy2020/now-playing/4.4-podcast-management)**: RSS subscriptions, episode downloads, retention policies
* **[Radio Stations](/teacherguy2020/now-playing/4.5-radio-stations)**: Station search, favorites, metadata holdback system

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4-media-library
