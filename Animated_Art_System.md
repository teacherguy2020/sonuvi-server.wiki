# Animated Art System

# Animated Art System

Relevant source files

* [scripts/library-health.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js)
* [src/routes/config.library-health-animated-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs)
* [src/routes/config.library-health-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs)
* [src/routes/config.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.routes.mjs)

## Purpose

The Animated Art System discovers and serves motion album artwork for the now-playing display. When Apple Music has released an album with animated cover art, this system locates the motion video, transcodes it to browser-compatible H264, and caches it locally for instant playback. The system operates in two modes: **runtime lookup** (on-demand resolution for the currently playing album) and **discovery jobs** (batch processing of the entire music library).

For static album art management (cover.jpg, embedded FLAC images, iTunes search), see [Static Album Art](/teacherguy2020/now-playing/4.2-static-album-art). For the library health dashboard that hosts the animated art UI, see [Library Health System](/teacherguy2020/now-playing/4.1-library-health-system).

---

## Architecture Overview

The system consists of three major components: a discovery pipeline that queries external APIs, an H264 transcoding pipeline that converts videos to browser-compatible format, and a multi-tier cache that prevents redundant API calls.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs1-842](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L1-L842) [scripts/library-health.js10-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L10-L27)

---

## Discovery Pipeline

### Album Key Generation

The system normalizes artist and album names into a canonical key format to ensure consistent cache lookups across metadata variations:

The `normKeyPart()` function handles Unicode normalization, quote standardization, and whitespace collapsing to ensure "Sob Rock", "Sob Rock", and "Sob Rock " all produce the same key.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs139-151](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L139-L151)

### iTunes Candidate Scoring

The system queries iTunes with multiple search strategies, then scores each candidate album based on artist/album name similarity:

| Match Type | Score Weight | Description |
| --- | --- | --- |
| Exact album match | +8 | Normalized album names are identical |
| Exact artist match | +5 | Normalized artist names are identical |
| Album substring match | +4 | One album name contains the other |
| Related album words | +3 | 2+ significant words overlap |
| Artist substring match | +2 | One artist name contains the other |

The `scoreAlbumCandidate()` function accumulates these scores, and only candidates with score ≥6 proceed to motion art lookup. This threshold prevents false positives while allowing fuzzy matching for albums with deluxe editions or remaster suffixes.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs220-232](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L220-L232) [src/routes/config.library-health-animated-art.routes.mjs337-343](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L337-L343)

### Motion Art Resolution Sequence

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs314-391](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L314-L391) [src/routes/config.library-health-animated-art.routes.mjs234-256](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L234-L256) [src/routes/config.library-health-animated-art.routes.mjs302-312](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L302-L312)

### Known Overrides

The system maintains hardcoded overrides for albums where automated search produces incorrect results or no results. These overrides bypass the iTunes search and candidate scoring entirely:

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs14-41](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L14-L41)

---

## Cache System

The animated art system implements a three-tier caching strategy to minimize external API calls and transcoding operations:

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs10-12](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L10-L12) [src/routes/config.library-health-animated-art.routes.mjs43-48](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L43-L48) [src/routes/config.library-health-animated-art.routes.mjs163-170](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L163-L170)

### Cache Entry Structure

Each entry in `animated-art-cache.json` contains:

| Field | Type | Description |
| --- | --- | --- |
| `key` | string | `"{artist}|{album}"` normalized key |
| `artist` | string | Original artist name from MPD |
| `album` | string | Original album name from MPD |
| `tracks` | number | Track count in album (from MPD) |
| `appleUrl` | string | Apple Music album URL (if found) |
| `mp4` | string | Motion video URL (original or H264) |
| `mp4Source` | string | Original MP4 URL before transcode |
| `mp4H264` | string | Local H264 public URL |
| `sourceCodec` | string | `"h264"` if transcoded locally |
| `hasMotion` | boolean | `true` if motion art available |
| `reason` | string | Error/skip reason if no motion |
| `suppress` | boolean | User disabled for this album |
| `matchDebug` | object | Scoring details for troubleshooting |
| `updatedAt` | string | ISO timestamp of last update |

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs443-454](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L443-L454) [src/routes/config.library-health-animated-art.routes.mjs658-669](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L658-L669)

### Request Deduplication

The `runtimeLookupInFlight` Map prevents concurrent API calls for the same album:

This pattern ensures that if 10 concurrent requests arrive for "John Mayer - Sob Rock", only one iTunes + Aritra API call executes, and all 10 requests await the same Promise.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs47](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L47-L47) [src/routes/config.library-health-animated-art.routes.mjs653-686](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L653-L686)

---

## H264 Transcoding Pipeline

Motion art videos from Apple Music use codecs optimized for Apple devices but not always compatible with all browsers. The system transcodes them to H264 baseline profile with faststart flag for universal compatibility.

### Transcoding Parameters

```
ffmpeg command:
  -hide_banner
  -loglevel error
  -y                          # Overwrite output
  -i {sourceUrl}
  -an                         # No audio
  -vf scale=720:720:flags=lanczos
  -r 24                       # 24 fps
  -c:v libx264
  -preset veryfast
  -crf 30                     # Constant quality factor
  -pix_fmt yuv420p
  -movflags +faststart        # Enable progressive streaming
  {outputPath}.tmp.mp4
```

The `ensureH264ForSource()` function manages the transcode lifecycle:

1. Check if output file exists → return immediately
2. Check if transcode already in progress → return existing Promise
3. Start new transcode job with 180-second timeout
4. Write to `.tmp.mp4` then atomically rename to final path
5. Clean up temp file in finally block

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs87-129](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L87-L129) [src/routes/config.library-health-animated-art.routes.mjs104-118](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L104-L118)

### File Naming and URL Mapping

The `h264FilenameForSource()` function generates deterministic filenames by SHA-1 hashing the source URL. This ensures:

* Same source URL always maps to same local file (cache reuse)
* No URL length limitations or special character issues
* Collision probability is cryptographically negligible

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs62-73](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L62-L73)

---

## API Endpoints

### Runtime Lookup: `/config/library-health/animated-art/lookup`

**Method:** GET  
**Auth:** `x-track-key` required  
**Query Parameters:**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `artist` | string | (required) | Artist name |
| `album` | string | (required) | Album name |
| `resolve` | string | `"1"` | If `"0"`, return cache only (no external lookup) |
| `h264` | string | `"1"` | If `"1"`, transcode to H264 if needed |

**Response:**

**Source Values:**

* `"cache-hit"` - Served from JSON cache with existing H264
* `"cache-miss-no-resolve"` - Cache miss, resolve=0 parameter
* `"resolved-hit"` - Runtime lookup succeeded
* `"resolved-miss"` - Runtime lookup found no motion art
* `"cache-suppressed"` - User suppressed this album

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs598-710](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L598-L710)

### Discovery Job: `/config/library-health/animated-art/discover`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

Starts a background discovery job that scans the music library and probes for motion art availability. Results are written to `animated-art-discovery.json` (separate from the main cache). Poll `/config/library-health/animated-art/discover-job` for status.

**Job State Structure:**

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs781-806](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L781-L806) [src/routes/config.library-health-animated-art.routes.mjs482-538](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L482-L538)

### Build Job: `/config/library-health/animated-art/build`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

Starts a background build job that populates the main cache (`animated-art-cache.json`). Unlike discovery, this updates the production cache used by the now-playing display.

**Parameters:**

* `limitAlbums` - Limit scan to first N albums (0 = all)
* `force` - Re-process albums even if cached
* `onlyKeys` - Array of specific album keys to process

**Behavior Differences from Discovery:**

* Writes to `animated-art-cache.json` (production cache)
* Skips albums that already have motion art unless `force=true`
* Can target specific albums with `onlyKeys` parameter

Poll `/config/library-health/animated-art/job` for status (same structure as discovery job, but with `matched` and `skipped` counters).

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs808-841](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L808-L841) [src/routes/config.library-health-animated-art.routes.mjs412-480](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L412-L480)

### Cache Read: `/config/library-health/animated-art/cache`

**Method:** GET  
**Auth:** `x-track-key` required

Returns the entire production cache contents with statistics:

Entries are sorted by `updatedAt` descending (most recent first). The UI uses this to display cache statistics and recent activity.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs554-566](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L554-L566)

### Suppression: `/config/library-health/animated-art/suppress`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

Marks an album as suppressed, preventing motion art from displaying even if available. The lookup endpoint returns `hasMotion: false` and `reason: "suppressed-by-user"` for suppressed albums.

Use cases:

* Motion art is distracting for a particular album
* Motion art doesn't match the audio version (e.g., remaster vs original)
* User prefers static art for specific albums

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs712-741](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L712-L741)

### Cache Clear: `/config/library-health/animated-art/clear`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

Removes an album's cache entry and deletes its local H264 file. Forces a fresh lookup the next time the album is played.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs743-779](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L743-L779)

### Media Serving: `/config/library-health/animated-art/media/:name`

**Method:** GET  
**Auth:** None (public)  
**Path Parameter:** `name` - SHA-1 hash filename (40 hex chars + `.mp4`)

Serves H264 video files with immutable caching headers:

```
Cache-Control: public, max-age=604800, immutable
```

The route validates that filenames match the pattern `^[a-f0-9]{40}\.mp4$` to prevent directory traversal.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs543-552](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L543-L552)

---

## Job System

Both discovery and build jobs run asynchronously in the background. The system maintains global job state objects (`discoverJob` and `activeJob`) that track progress and are polled by the UI.

### Job Lifecycle

### Concurrent Job Prevention

The POST endpoints check if a job is already running before starting a new one:

This prevents resource exhaustion and conflicting cache writes. The UI should poll the job status endpoint and disable the start button when `status === 'running'`.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs784-786](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L784-L786) [src/routes/config.library-health-animated-art.routes.mjs811-813](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L811-L813)

### Rate Limiting and Backoff

The system implements two rate limiting mechanisms:

**iTunes API (20 requests/minute limit):**

**Aritra API (HTTP 429 response):**

When backoff is active, the lookup endpoint checks `appleLookupBackoffUntil` before making external API calls and returns `{ok: false, reason: 'backoff-active'}` if still within the backoff window.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs131-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L131-L137) [src/routes/config.library-health-animated-art.routes.mjs248-250](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L248-L250) [src/routes/config.library-health-animated-art.routes.mjs358-361](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L358-L361) [src/routes/config.library-health-animated-art.routes.mjs45-46](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L45-L46) [src/routes/config.library-health-animated-art.routes.mjs315-317](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L315-L317)

---

## UI Features

The animated art UI is integrated into the library health page as the `animatedArtCacheCard` card.

### Cache Statistics Display

The UI polls `/config/library-health/animated-art/cache` to display:

* Total albums in cache
* Albums with motion art available
* Recent cache updates (sorted by `updatedAt`)
* Per-album actions (suppress, clear, view)

**UI Visibility Toggle:**

The card respects the `nowplaying.ui.motionArtEnabled` localStorage flag. If motion art is globally disabled in the config, the card is hidden to reduce clutter.

**Sources:** [scripts/library-health.js10-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L10-L27) [scripts/library-health.js23-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L23-L27)

### Discovery Job UI

The polling interval of 600ms balances responsiveness with server load. The status display shows the current album being processed, which helps users understand the job isn't frozen.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs589-596](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L589-L596)

### Album Actions

Each cache entry in the UI displays action buttons:

| Action | Endpoint | Purpose |
| --- | --- | --- |
| **Suppress** | POST /suppress | Disable motion art for this album |
| **Clear** | POST /clear | Delete cache entry and H264 file |
| **View Apple URL** | (external) | Open Apple Music page in new tab |

The suppress action is particularly useful when motion art exists but is undesirable (e.g., strobing effects, incorrect version).

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs712-741](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L712-L741) [src/routes/config.library-health-animated-art.routes.mjs743-779](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L743-L779)

---

## Integration with Now-Playing Display

When the now-playing display detects a track change, it calls the lookup endpoint with the new album:

The `h264=1` parameter ensures the returned URL is browser-compatible. The endpoint handles transcoding automatically if needed, though the initial request may take 10-30 seconds for the transcode to complete.

**Performance Characteristics:**

* **Cache hit with H264:** <50ms response time
* **Cache hit, transcode needed:** 10-30s (one-time cost)
* **Cache miss, motion available:** 2-8s (iTunes + Aritra lookup)
* **Cache miss, no motion:** 2-8s (search exhausted)

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs598-710](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs#L598-L710)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4.3-animated-art-system
