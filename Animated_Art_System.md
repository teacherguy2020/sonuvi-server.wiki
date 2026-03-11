## Purpose

The Animated Art System discovers and serves motion album artwork for the now-playing display. When Apple Music has released an album with animated cover art, this system locates the motion video, transcodes it to browser-compatible H264, and caches it locally for instant playback. The system operates in two modes: **runtime lookup** (on-demand resolution for the currently playing album) and **discovery jobs** (batch processing of the entire music library).

For static album art management (cover.jpg, embedded FLAC images, iTunes search), see [Static Album Art](#4.2). For the library health dashboard that hosts the animated art UI, see [Library Health System](#4.1).

---

## Architecture Overview

The system consists of three major components: a discovery pipeline that queries external APIs, an H264 transcoding pipeline that converts videos to browser-compatible format, and a multi-tier cache that prevents redundant API calls.

```mermaid
graph TB
    subgraph "UI Layer (library-health.js)"
        AnimCard["animatedArtCacheCard<br/>Cache Viewer"]
        DiscoverBtn["Discover Button<br/>Start Discovery Job"]
        SuppressBtn["Suppress Button<br/>Disable per Album"]
        StatusPoll["Status Polling<br/>600ms interval"]
    end
    
    subgraph "Backend API (config.library-health-animated-art.routes.mjs)"
        LookupRoute["/config/library-health/animated-art/lookup<br/>Runtime Resolution"]
        DiscoverRoute["/config/library-health/animated-art/discover<br/>POST: Start Discovery Job"]
        BuildRoute["/config/library-health/animated-art/build<br/>POST: Start Build Job"]
        JobRoute["/config/library-health/animated-art/job<br/>GET: Poll Build Status"]
        DiscoverJobRoute["/config/library-health/animated-art/discover-job<br/>GET: Poll Discovery Status"]
        CacheRoute["/config/library-health/animated-art/cache<br/>GET: Read Cache Contents"]
        MediaRoute["/config/library-health/animated-art/media/:name<br/>GET: Serve H264 Files"]
        SuppressRoute["/config/library-health/animated-art/suppress<br/>POST: Toggle Suppression"]
        ClearRoute["/config/library-health/animated-art/clear<br/>POST: Clear Cache Entry"]
    end
    
    subgraph "Discovery Pipeline"
        ItunesSearch["itunesAlbumCandidates()<br/>iTunes Search API"]
        CandidateScore["scoreAlbumCandidate()<br/>Match Confidence"]
        AritraLookup["lookupMotionForAlbum()<br/>api.aritra.ovh/v1/covers"]
        Mp4Pick["pickMp4FromCovers()<br/>Select Best Stream"]
    end
    
    subgraph "Transcoding Pipeline"
        EnsureH264["ensureH264ForSource()<br/>Transcode Controller"]
        FFmpegExec["execFileP('/usr/bin/ffmpeg')<br/>720x720 24fps H264"]
        H264InFlight["h264TranscodeInFlight<br/>Deduplication Map"]
    end
    
    subgraph "Storage Layer"
        CacheJson["CACHE_FILE<br/>data/animated-art-cache.json"]
        DiscoveryJson["DISCOVERY_FILE<br/>data/animated-art-discovery.json"]
        H264Dir["H264_DIR<br/>data/animated-art-h264/*.mp4"]
    end
    
    subgraph "Job State"
        ActiveJob["activeJob<br/>Build Job State"]
        DiscoverJob["discoverJob<br/>Discovery Job State"]
        RuntimeInFlight["runtimeLookupInFlight<br/>In-Progress Map"]
    end
    
    AnimCard --> CacheRoute
    DiscoverBtn --> DiscoverRoute
    StatusPoll --> JobRoute
    StatusPoll --> DiscoverJobRoute
    SuppressBtn --> SuppressRoute
    
    LookupRoute --> RuntimeInFlight
    LookupRoute --> CacheJson
    LookupRoute --> ItunesSearch
    LookupRoute --> AritraLookup
    LookupRoute --> EnsureH264
    
    DiscoverRoute --> DiscoverJob
    DiscoverJob --> DiscoveryJson
    BuildRoute --> ActiveJob
    ActiveJob --> CacheJson
    
    ItunesSearch --> CandidateScore
    CandidateScore --> AritraLookup
    AritraLookup --> Mp4Pick
    Mp4Pick --> CacheJson
    
    EnsureH264 --> H264InFlight
    EnsureH264 --> FFmpegExec
    FFmpegExec --> H264Dir
    
    MediaRoute --> H264Dir
    ClearRoute --> CacheJson
    ClearRoute --> H264Dir
```

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:1-842](), [scripts/library-health.js:10-27]()

---

## Discovery Pipeline

### Album Key Generation

The system normalizes artist and album names into a canonical key format to ensure consistent cache lookups across metadata variations:

```mermaid
graph LR
    Input["Artist: 'John Mayer'<br/>Album: 'Sob Rock'"]
    NormKeyPart["normKeyPart()<br/>NFKC normalize<br/>lowercase<br/>trim whitespace"]
    AlbumKey["albumKey()<br/>Concatenate with '|'"]
    Output["Key: 'john mayer|sob rock'"]
    
    Input --> NormKeyPart
    NormKeyPart --> AlbumKey
    AlbumKey --> Output
```

The `normKeyPart()` function handles Unicode normalization, quote standardization, and whitespace collapsing to ensure "Sob Rock", "Sob  Rock", and "Sob Rock " all produce the same key.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:139-151]()

### iTunes Candidate Scoring

The system queries iTunes with multiple search strategies, then scores each candidate album based on artist/album name similarity:

| Match Type | Score Weight | Description |
|------------|--------------|-------------|
| Exact album match | +8 | Normalized album names are identical |
| Exact artist match | +5 | Normalized artist names are identical |
| Album substring match | +4 | One album name contains the other |
| Related album words | +3 | 2+ significant words overlap |
| Artist substring match | +2 | One artist name contains the other |

The `scoreAlbumCandidate()` function accumulates these scores, and only candidates with score ≥6 proceed to motion art lookup. This threshold prevents false positives while allowing fuzzy matching for albums with deluxe editions or remaster suffixes.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:220-232](), [src/routes/config.library-health-animated-art.routes.mjs:337-343]()

### Motion Art Resolution Sequence

```mermaid
sequenceDiagram
    participant Caller as "Caller (UI or Job)"
    participant Lookup as "lookupMotionForAlbum()"
    participant Override as "pickKnownOverrideUrl()"
    participant iTunes as "itunesAlbumCandidates()"
    participant Score as "scoreAlbumCandidate()"
    participant Aritra as "api.aritra.ovh/v1/covers"
    participant Pick as "pickMp4FromCovers()"
    
    Caller->>Lookup: artist, album
    Lookup->>Override: Check KNOWN_APPLE_URL_OVERRIDES
    
    alt Override exists with pinned MP4
        Override-->>Lookup: appleUrl + mp4 (score 999)
        Lookup-->>Caller: {ok: true, appleUrl, mp4}
    else No pinned MP4
        Lookup->>iTunes: Search term variations
        iTunes-->>Lookup: Up to 10 results per term
        
        loop For each iTunes result
            Lookup->>Score: Compare to target artist/album
            Score-->>Lookup: Confidence score (0-18)
        end
        
        Note over Lookup: Filter candidates with score >= 6
        
        loop For each candidate URL (best score first)
            Lookup->>Aritra: GET /v1/covers?url={appleUrl}
            
            alt HTTP 429 (rate limit)
                Aritra-->>Lookup: 429 Too Many Requests
                Note over Lookup: Set appleLookupBackoffUntil<br/>Wait 45 minutes
                Lookup->>Lookup: Retry after delay
            else Success
                Aritra-->>Lookup: {master_Streams: {square: [...]}}
                Lookup->>Pick: Select best MP4 stream
                Pick-->>Lookup: MP4 URL (720-1200px preferred)
                Lookup-->>Caller: {ok: true, appleUrl, mp4, matchDebug}
            else No motion art
                Note over Lookup: Try next candidate
            end
        end
        
        Lookup-->>Caller: {ok: false, reason: "no-motion"}
    end
```

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:314-391](), [src/routes/config.library-health-animated-art.routes.mjs:234-256](), [src/routes/config.library-health-animated-art.routes.mjs:302-312]()

### Known Overrides

The system maintains hardcoded overrides for albums where automated search produces incorrect results or no results. These overrides bypass the iTunes search and candidate scoring entirely:

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:14-41]()

---

## Cache System

The animated art system implements a three-tier caching strategy to minimize external API calls and transcoding operations:

```mermaid
graph TB
    Request["Lookup Request<br/>artist + album"]
    
    subgraph "Tier 1: In-Memory Maps"
        RuntimeMap["runtimeLookupInFlight<br/>Deduplicates concurrent requests"]
        TranscodeMap["h264TranscodeInFlight<br/>Deduplicates transcode jobs"]
    end
    
    subgraph "Tier 2: JSON File Cache"
        CacheFile["animated-art-cache.json<br/>{updatedAt, entries: {...}}"]
        EntryStructure["Entry: {key, artist, album,<br/>appleUrl, mp4, mp4Source,<br/>mp4H264, hasMotion, reason,<br/>suppress, sourceCodec, updatedAt}"]
    end
    
    subgraph "Tier 3: H264 Video Files"
        H264Files["data/animated-art-h264/<br/>{sha1}.mp4"]
        Naming["Filename = SHA-1(sourceUrl) + '.mp4'"]
    end
    
    Request --> RuntimeMap
    RuntimeMap -->|Miss| CacheFile
    CacheFile -->|Hit with mp4| H264Files
    CacheFile -->|Miss| Discovery["External API Lookup"]
    Discovery --> CacheFile
    
    H264Files -->|File exists| Response["Return public URL"]
    H264Files -->|File missing| TranscodeMap
    TranscodeMap -->|In progress| Wait["Await existing transcode"]
    TranscodeMap -->|Not started| FFmpeg["Start ffmpeg transcode"]
    FFmpeg --> H264Files
```

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:10-12](), [src/routes/config.library-health-animated-art.routes.mjs:43-48](), [src/routes/config.library-health-animated-art.routes.mjs:163-170]()

### Cache Entry Structure

Each entry in `animated-art-cache.json` contains:

| Field | Type | Description |
|-------|------|-------------|
| `key` | string | `"{artist}\|{album}"` normalized key |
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

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:443-454](), [src/routes/config.library-health-animated-art.routes.mjs:658-669]()

### Request Deduplication

The `runtimeLookupInFlight` Map prevents concurrent API calls for the same album:

```javascript
// Pseudocode from lookup route logic
const key = albumKey(artist, album);
let promise = runtimeLookupInFlight.get(key);
if (!promise) {
  promise = (async () => {
    // Perform expensive lookup
    const hit = await lookupMotionForAlbum(artist, album);
    // Update cache
    await writeCache(updatedCache);
    return hit;
  })().finally(() => {
    runtimeLookupInFlight.delete(key);
  });
  runtimeLookupInFlight.set(key, promise);
}
const result = await promise;
```

This pattern ensures that if 10 concurrent requests arrive for "John Mayer - Sob Rock", only one iTunes + Aritra API call executes, and all 10 requests await the same Promise.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:47](), [src/routes/config.library-health-animated-art.routes.mjs:653-686]()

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

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:87-129](), [src/routes/config.library-health-animated-art.routes.mjs:104-118]()

### File Naming and URL Mapping

```mermaid
graph LR
    SourceURL["Source MP4 URL<br/>https://mvod.itunes...mp4"]
    Hash["hashUrl()<br/>SHA-1 digest"]
    Filename["Filename<br/>{hash}.mp4"]
    LocalPath["File Path<br/>data/animated-art-h264/<br/>{hash}.mp4"]
    PublicURL["Public URL<br/>{protocol}://{host}/config/<br/>library-health/animated-art/<br/>media/{hash}.mp4"]
    
    SourceURL --> Hash
    Hash --> Filename
    Filename --> LocalPath
    Filename --> PublicURL
```

The `h264FilenameForSource()` function generates deterministic filenames by SHA-1 hashing the source URL. This ensures:
- Same source URL always maps to same local file (cache reuse)
- No URL length limitations or special character issues
- Collision probability is cryptographically negligible

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:62-73]()

---

## API Endpoints

### Runtime Lookup: `/config/library-health/animated-art/lookup`

**Method:** GET  
**Auth:** `x-track-key` required  
**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `artist` | string | (required) | Artist name |
| `album` | string | (required) | Album name |
| `resolve` | string | `"1"` | If `"0"`, return cache only (no external lookup) |
| `h264` | string | `"1"` | If `"1"`, transcode to H264 if needed |

**Response:**

```json
{
  "ok": true,
  "key": "john mayer|sob rock",
  "hit": {
    "key": "john mayer|sob rock",
    "artist": "John Mayer",
    "album": "Sob Rock",
    "appleUrl": "https://music.apple.com/us/album/sob-rock/1568819304",
    "mp4": "http://10.0.0.233:3101/config/library-health/animated-art/media/{hash}.mp4",
    "mp4Source": "https://mvod.itunes.apple.com/...",
    "mp4H264": "http://10.0.0.233:3101/config/library-health/animated-art/media/{hash}.mp4",
    "hasMotion": true,
    "sourceCodec": "h264",
    "updatedAt": "2024-01-15T12:34:56.789Z"
  },
  "source": "cache-hit"
}
```

**Source Values:**
- `"cache-hit"` - Served from JSON cache with existing H264
- `"cache-miss-no-resolve"` - Cache miss, resolve=0 parameter
- `"resolved-hit"` - Runtime lookup succeeded
- `"resolved-miss"` - Runtime lookup found no motion art
- `"cache-suppressed"` - User suppressed this album

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:598-710]()

### Discovery Job: `/config/library-health/animated-art/discover`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

```json
{
  "limitAlbums": 500
}
```

Starts a background discovery job that scans the music library and probes for motion art availability. Results are written to `animated-art-discovery.json` (separate from the main cache). Poll `/config/library-health/animated-art/discover-job` for status.

**Job State Structure:**

```typescript
{
  status: "running" | "done" | "error" | "idle",
  startedAt: string,        // ISO timestamp
  updatedAt: string,
  total: number,            // Total albums to process
  processed: number,        // Albums processed so far
  found: number,            // Albums with motion art
  misses: number,           // Albums without motion art
  errors: number,           // Lookup errors
  message: string           // Current album being processed
}
```

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:781-806](), [src/routes/config.library-health-animated-art.routes.mjs:482-538]()

### Build Job: `/config/library-health/animated-art/build`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

```json
{
  "limitAlbums": 0,
  "force": false,
  "onlyKeys": []
}
```

Starts a background build job that populates the main cache (`animated-art-cache.json`). Unlike discovery, this updates the production cache used by the now-playing display.

**Parameters:**
- `limitAlbums` - Limit scan to first N albums (0 = all)
- `force` - Re-process albums even if cached
- `onlyKeys` - Array of specific album keys to process

**Behavior Differences from Discovery:**
- Writes to `animated-art-cache.json` (production cache)
- Skips albums that already have motion art unless `force=true`
- Can target specific albums with `onlyKeys` parameter

Poll `/config/library-health/animated-art/job` for status (same structure as discovery job, but with `matched` and `skipped` counters).

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:808-841](), [src/routes/config.library-health-animated-art.routes.mjs:412-480]()

### Cache Read: `/config/library-health/animated-art/cache`

**Method:** GET  
**Auth:** `x-track-key` required  

Returns the entire production cache contents with statistics:

```json
{
  "ok": true,
  "updatedAt": "2024-01-15T12:34:56.789Z",
  "total": 1247,
  "matched": 203,
  "entries": [
    {
      "key": "john mayer|sob rock",
      "artist": "John Mayer",
      "album": "Sob Rock",
      "tracks": 11,
      "hasMotion": true,
      "mp4": "http://...",
      "updatedAt": "2024-01-15T12:34:56.789Z"
    }
  ]
}
```

Entries are sorted by `updatedAt` descending (most recent first). The UI uses this to display cache statistics and recent activity.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:554-566]()

### Suppression: `/config/library-health/animated-art/suppress`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

```json
{
  "key": "artist|album",
  "suppress": true
}
```

Marks an album as suppressed, preventing motion art from displaying even if available. The lookup endpoint returns `hasMotion: false` and `reason: "suppressed-by-user"` for suppressed albums.

Use cases:
- Motion art is distracting for a particular album
- Motion art doesn't match the audio version (e.g., remaster vs original)
- User prefers static art for specific albums

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:712-741]()

### Cache Clear: `/config/library-health/animated-art/clear`

**Method:** POST  
**Auth:** `x-track-key` required  
**Body:**

```json
{
  "key": "artist|album"
}
```

Removes an album's cache entry and deletes its local H264 file. Forces a fresh lookup the next time the album is played.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:743-779]()

### Media Serving: `/config/library-health/animated-art/media/:name`

**Method:** GET  
**Auth:** None (public)  
**Path Parameter:** `name` - SHA-1 hash filename (40 hex chars + `.mp4`)

Serves H264 video files with immutable caching headers:

```
Cache-Control: public, max-age=604800, immutable
```

The route validates that filenames match the pattern `^[a-f0-9]{40}\.mp4$` to prevent directory traversal.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:543-552]()

---

## Job System

Both discovery and build jobs run asynchronously in the background. The system maintains global job state objects (`discoverJob` and `activeJob`) that track progress and are polled by the UI.

### Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> idle: Initial state
    idle --> running: POST /discover or /build
    running --> running: Processing albums
    running --> done: All albums processed
    running --> error: Exception thrown
    done --> idle: 409 Conflict on new start
    error --> idle: 409 Conflict on new start
    
    note right of running
      Job state updates every album:
      - processed++
      - message = "Artist — Album"
      - updatedAt = now()
      
      Cache written every 25 albums
    end note
```

### Concurrent Job Prevention

The POST endpoints check if a job is already running before starting a new one:

```javascript
if (activeJob && activeJob.status === 'running') {
  return res.status(409).json({ 
    ok: false, 
    error: 'build already running', 
    job: activeJob 
  });
}
```

This prevents resource exhaustion and conflicting cache writes. The UI should poll the job status endpoint and disable the start button when `status === 'running'`.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:784-786](), [src/routes/config.library-health-animated-art.routes.mjs:811-813]()

### Rate Limiting and Backoff

The system implements two rate limiting mechanisms:

**iTunes API (20 requests/minute limit):**
```javascript
// Wait for slot, then reserve next slot 3.4s in the future
await waitForAppleItunesSlot();
appleItunesNextAllowedTs = Date.now() + 3400;
```

**Aritra API (HTTP 429 response):**
```javascript
if (response.status === 429) {
  appleLookupBackoffUntil = Date.now() + (45 * 60 * 1000); // 45 min
  // All subsequent requests return immediately with cache-only results
}
```

When backoff is active, the lookup endpoint checks `appleLookupBackoffUntil` before making external API calls and returns `{ok: false, reason: 'backoff-active'}` if still within the backoff window.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:131-137](), [src/routes/config.library-health-animated-art.routes.mjs:248-250](), [src/routes/config.library-health-animated-art.routes.mjs:358-361](), [src/routes/config.library-health-animated-art.routes.mjs:45-46](), [src/routes/config.library-health-animated-art.routes.mjs:315-317]()

---

## UI Features

The animated art UI is integrated into the library health page as the `animatedArtCacheCard` card.

### Cache Statistics Display

The UI polls `/config/library-health/animated-art/cache` to display:
- Total albums in cache
- Albums with motion art available
- Recent cache updates (sorted by `updatedAt`)
- Per-album actions (suppress, clear, view)

**UI Visibility Toggle:**

The card respects the `nowplaying.ui.motionArtEnabled` localStorage flag. If motion art is globally disabled in the config, the card is hidden to reduce clutter.

**Sources:** [scripts/library-health.js:10-27](), [scripts/library-health.js:23-27]()

### Discovery Job UI

```mermaid
sequenceDiagram
    participant User
    participant UI as "library-health.js"
    participant DiscoverBtn as "Discover Button"
    participant StatusDiv as "Status Display"
    participant API as "Backend API"
    
    User->>DiscoverBtn: Click "Start Discovery"
    DiscoverBtn->>API: POST /animated-art/discover
    API-->>DiscoverBtn: {ok: true, started: true}
    DiscoverBtn->>DiscoverBtn: Disable button
    
    loop Every 600ms
        UI->>API: GET /animated-art/discover-job
        API-->>UI: {status: "running", processed: 42, total: 500, message: "..."}
        UI->>StatusDiv: Update progress text
        
        alt status === "done"
            UI->>StatusDiv: "Completed: 203 found, 297 misses"
            UI->>DiscoverBtn: Re-enable button
        end
        
        alt status === "error"
            UI->>StatusDiv: "Error: {message}"
            UI->>DiscoverBtn: Re-enable button
        end
    end
```

The polling interval of 600ms balances responsiveness with server load. The status display shows the current album being processed, which helps users understand the job isn't frozen.

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:589-596]()

### Album Actions

Each cache entry in the UI displays action buttons:

| Action | Endpoint | Purpose |
|--------|----------|---------|
| **Suppress** | POST /suppress | Disable motion art for this album |
| **Clear** | POST /clear | Delete cache entry and H264 file |
| **View Apple URL** | (external) | Open Apple Music page in new tab |

The suppress action is particularly useful when motion art exists but is undesirable (e.g., strobing effects, incorrect version).

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:712-741](), [src/routes/config.library-health-animated-art.routes.mjs:743-779]()

---

## Integration with Now-Playing Display

When the now-playing display detects a track change, it calls the lookup endpoint with the new album:

```javascript
// Pseudocode from now-playing UI logic
const response = await fetch(
  `/config/library-health/animated-art/lookup?artist=${encodeURIComponent(artist)}&album=${encodeURIComponent(album)}&h264=1`
);
const data = await response.json();

if (data.ok && data.hit?.hasMotion && data.hit?.mp4) {
  // Replace static <img> with <video> element
  videoElement.src = data.hit.mp4;
  videoElement.play();
}
```

The `h264=1` parameter ensures the returned URL is browser-compatible. The endpoint handles transcoding automatically if needed, though the initial request may take 10-30 seconds for the transcode to complete.

**Performance Characteristics:**
- **Cache hit with H264:** <50ms response time
- **Cache hit, transcode needed:** 10-30s (one-time cost)
- **Cache miss, motion available:** 2-8s (iTunes + Aritra lookup)
- **Cache miss, no motion:** 2-8s (search exhausted)

**Sources:** [src/routes/config.library-health-animated-art.routes.mjs:598-710]()

# Podcast Management




The Podcast Management subsystem provides RSS feed subscriptions, episode downloads, metadata enrichment, and seamless integration with moOde's MPD playback. This page documents the subscription workflow, download mechanisms, local indexing, retention policies, and now-playing enrichment.

For RSS station management (radio streams), see [Radio Stations](#4.5). For general library metadata and album art tools, see [Library Health System](#4.1).

---

## Overview

The podcast system enables:

- **RSS subscription management**: Add/edit/remove podcast feeds via `podcasts.html`
- **Automatic episode downloads**: Fetch latest episodes with `yt-dlp` fallback for non-direct URLs
- **Metadata tagging**: Embed show/episode info via `ffmpeg` ID3v2.4 tags
- **Local indexing**: Build `pod-*.json` maps for fast episode lookup by URL or ID
- **M3U playlist generation**: Create moOde-compatible playlists via `podcast_playlist.sh`
- **Retention policies**: Nightly cron job to delete episodes older than N days
- **Now-playing enrichment**: Automatically resolve podcast metadata during playback

**Sources:**
- [moode-nowplaying-api.mjs:222-326]()
- [podcasts.html:1-330]()
- [config.html:255-263]()

---

## Architecture Overview

```mermaid
graph TB
    subgraph "Frontend UI"
        PodcastsHTML["podcasts.html<br/>RSS + Download UI"]
        ConfigHTML["config.html<br/>Feature Toggle + Path"]
        EpisodeModal["Episode Modal<br/>Browse/Download/Delete"]
    end
    
    subgraph "Backend API Routes"
        SubRoutes["podcasts-subscriptions.routes.mjs<br/>GET/POST/DELETE /podcasts/subscriptions"]
        RefreshRoutes["podcasts-refresh.routes.mjs<br/>POST /podcasts/subscriptions/refresh"]
        EpisodeRoutes["podcasts-episodes.routes.mjs<br/>GET /podcasts/subscriptions/episodes"]
        DownloadRoutes["podcasts-download.routes.mjs<br/>POST /podcasts/download"]
    end
    
    subgraph "Core Functions"
        DownloadLatest["downloadLatestForRss()<br/>Fetch + Tag + Index"]
        FetchRSS["fetchPodcastRSS()<br/>Parse XML"]
        DownloadFile["downloadToFile()<br/>curl/fetch fallback"]
        TagAudio["tagAudioFileWithFfmpeg()<br/>ID3v2.4 embedding"]
        RebuildIndex["rebuildPodcastLocalIndex()<br/>Scan disk + RSS enrich"]
        BuildPlaylist["buildLocalPlaylistForRss()<br/>Call podcast_playlist.sh"]
    end
    
    subgraph "Storage"
        SubsJSON["data/podcast-subscriptions.json<br/>Master subscription list"]
        MapDir["data/podcast-maps/pod-*.json<br/>Episode lookup maps"]
        EpisodeFiles["PODCAST_ROOT/ShowName/*.mp3<br/>Downloaded episodes"]
        M3UFiles["/var/lib/mpd/playlists/*.m3u<br/>moOde playlists"]
    end
    
    subgraph "Now-Playing Integration"
        EnrichNP["enrichPodcastNowPlaying()<br/>Match by URL or ID"]
        LoadMaps["loadPodcastMaps()<br/>60s cache"]
        NowPlayingAPI["GET /now-playing<br/>Returns enriched podcast data"]
    end
    
    PodcastsHTML -->|Subscribe| SubRoutes
    PodcastsHTML -->|Refresh| RefreshRoutes
    PodcastsHTML -->|View Episodes| EpisodeRoutes
    EpisodeModal -->|Download| DownloadRoutes
    
    SubRoutes --> SubsJSON
    RefreshRoutes --> DownloadLatest
    DownloadRoutes --> DownloadLatest
    
    DownloadLatest --> FetchRSS
    DownloadLatest --> DownloadFile
    DownloadLatest --> TagAudio
    DownloadLatest --> EpisodeFiles
    DownloadLatest --> RebuildIndex
    
    RebuildIndex --> MapDir
    RebuildIndex --> BuildPlaylist
    BuildPlaylist --> M3UFiles
    
    NowPlayingAPI --> EnrichNP
    EnrichNP --> LoadMaps
    LoadMaps --> MapDir
    
    ConfigHTML -->|Enable/Disable| SubRoutes
    ConfigHTML -->|Set PODCAST_ROOT| DownloadLatest
```

**Sources:**
- [moode-nowplaying-api.mjs:217-220]()
- [moode-nowplaying-api.mjs:520-524]()
- [moode-nowplaying-api.mjs:616-646]()

---

## Subscription Management

### Subscription Storage

Subscriptions are stored in `data/podcast-subscriptions.json` as an array of subscription objects:

| Field | Type | Description |
|-------|------|-------------|
| `rss` | string | RSS feed URL (normalized) |
| `title` | string | Show title (from RSS `<channel><title>`) |
| `imageUrl` | string | Show artwork URL |
| `download` | number | Number of latest episodes to auto-download (default: 5) |
| `limit` | number | Feed scan limit (default: 50) |
| `dir` | string | Local directory for episodes (e.g., `/mnt/SamsungMoode/Podcasts/ShowName`) |
| `mpdPrefix` | string | MPD path prefix (e.g., `USB/SamsungMoode/Podcasts/ShowName`) |
| `mapJson` | string | Path to `pod-*.json` index file |
| `outM3u` | string | Path to generated `.m3u` playlist |
| `autoDl` | boolean | Enable auto-download on refresh |
| `createdAt` | string | ISO timestamp |
| `updatedAt` | string | ISO timestamp |

**Sources:**
- [moode-nowplaying-api.mjs:1143-1177]()

### API Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/podcasts/subscriptions` | List all subscriptions |
| POST | `/podcasts/subscriptions` | Add new subscription (validates RSS) |
| POST | `/podcasts/subscriptions/:id` | Update subscription settings |
| DELETE | `/podcasts/subscriptions/:id` | Remove subscription (optionally delete files) |
| POST | `/podcasts/subscriptions/refresh` | Refresh single subscription |
| POST | `/podcasts/refresh-all` | Refresh all subscriptions with `autoDl: true` |

**Sources:**
- [moode-nowplaying-api.mjs:217]()

### URL Normalization

Function `normUrl()` canonicalizes RSS URLs to prevent duplicate subscriptions:

1. Strip query parameters: `?utm_source=...` → removed
2. Lowercase hostname and path
3. Remove trailing slashes
4. Replace `http://` with `https://` (if feed supports HTTPS)

**Sources:**
- [moode-nowplaying-api.mjs:1179-1190]()

---

## Episode Download Workflow

### Download Process

```mermaid
sequenceDiagram
    participant UI as podcasts.html
    participant API as POST /podcasts/download
    participant DL as downloadLatestForRss()
    participant RSS as fetchPodcastRSS()
    participant Fetch as downloadToFile()
    participant Tag as tagAudioFileWithFfmpeg()
    participant Index as rebuildPodcastLocalIndex()
    participant Playlist as buildLocalPlaylistForRss()
    
    UI->>API: {rss, count}
    API->>DL: {rss, count: 10}
    DL->>RSS: Fetch + parse XML
    RSS-->>DL: {items: [...]}
    
    loop For each episode (limit: count)
        DL->>DL: Generate stem = sha1(guid|url).slice(0,12)
        DL->>DL: Check if file exists (skip if present)
        DL->>Fetch: enclosureUrl, outPath
        Fetch->>Fetch: Try fetch(), fallback to curl
        Fetch-->>DL: Downloaded file
        DL->>Tag: outPath, {title, album, artist, date, genre}
        Tag->>Tag: ffmpeg -i in.mp3 -i art.jpg -metadata ... out.mp3
        Tag-->>DL: Tagged file
        DL->>DL: Store metadata in localItems[]
    end
    
    DL->>Index: sub, localItems
    Index->>Index: Scan disk, match by stem
    Index->>Index: Enrich from RSS (title, date, published)
    Index-->>DL: pod-*.json written
    DL->>Playlist: sub
    Playlist->>Playlist: Call podcast_playlist.sh
    Playlist-->>DL: .m3u written
    DL-->>API: {ok, downloaded, skipped, failed}
    API-->>UI: Response JSON
```

**Sources:**
- [moode-nowplaying-api.mjs:222-326]()
- [moode-nowplaying-api.mjs:745-892]()
- [moode-nowplaying-api.mjs:968-1111]()

### Episode ID Generation

Function `shortId()` creates stable 12-character IDs:

```
stem = sha1(guid || enclosureUrl).slice(0, 12)
filename = `${stem}.mp3`
```

This ensures:
- Same episode always gets same filename (even if URL changes)
- Collision-resistant (12 hex chars = 48 bits)
- Filesystem-safe (no special characters)

**Sources:**
- [moode-nowplaying-api.mjs:232-236]()
- [moode-nowplaying-api.mjs:268-269]()

### Download Fallback Strategy

Function `downloadToFile()` implements retry logic with dual methods:

1. **Primary: `fetch()` + Node 18 streams**
   - Timeout: 120 seconds (configurable)
   - Follows redirects
   - User-Agent: `Mozilla/5.0 (X11; Linux x86_64) ...`

2. **Fallback: `curl` subprocess**
   - Triggered on HTTP 403/404 or AccessDenied errors
   - Useful for URLs that block `fetch()` user-agent
   - Args: `-fLsS --max-time 120 -A "Mozilla/5.0" -o out.mp3 URL`

3. **Retry logic**: 3 attempts with 750ms * attempt backoff

**Sources:**
- [moode-nowplaying-api.mjs:745-892]()

---

## Metadata & Tagging

### FFmpeg ID3v2.4 Tagging

Function `tagAudioFileWithFfmpeg()` embeds metadata using FFmpeg:

```
ffmpeg -hide_banner -y -loglevel error \
  -i input.mp3 \
  -map 0:a \
  -c copy \
  -map_metadata -1 \
  -id3v2_version 4 \
  -metadata title="Episode Title" \
  -metadata artist="Show Name" \
  -metadata album="Show Name" \
  -metadata genre="Podcast" \
  -metadata TDRC="2024-03-15" \
  output.mp3
```

**Key parameters:**

| Flag | Purpose |
|------|---------|
| `-map_metadata -1` | Strip all source tags (prevents junk metadata) |
| `-id3v2_version 4` | Use ID3v2.4 (supports full `YYYY-MM-DD` dates) |
| `-metadata TDRC=...` | Recording date (v2.4 frame, not v2.3 TYER) |

**Sources:**
- [moode-nowplaying-api.mjs:1268-1306]()

### Album Art Embedding

If show artwork is available, embed it as `attached_pic`:

```
ffmpeg -i in.mp3 -i cover.jpg \
  -map 0:a -map 1:v \
  -c copy \
  -metadata:s:v title="Cover (front)" \
  -metadata:s:v comment="Cover (front)" \
  -disposition:v:0 attached_pic \
  out.mp3
```

Function `embedArtWithFfmpeg()` handles this workflow.

**Sources:**
- [moode-nowplaying-api.mjs:1308-1340]()

---

## Local Index & Playlists

### Index Structure (pod-*.json)

Each subscription generates a `pod-{safeShowName}.json` file with this schema:

```json
{
  "schema": "now-playing.podcast-lookup-map.v1",
  "subscription": {
    "rss": "https://...",
    "title": "Show Name",
    "imageUrl": "https://...",
    "dir": "/mnt/SamsungMoode/Podcasts/ShowName",
    "mpdPrefix": "USB/SamsungMoode/Podcasts/ShowName"
  },
  "generatedAt": "2024-03-15T12:00:00.000Z",
  "localCount": 42,
  "itemsByUrl": {
    "https://media.example.com/ep1.mp3": {
      "filename": "abc123def456.mp3",
      "title": "Episode 1",
      "date": "2024-03-01",
      "published": 1709251200000,
      "enclosureUrl": "https://..."
    },
    "id:NPR-123456": {
      "filename": "abc123def456.mp3",
      ...
    }
  }
}
```

**Lookup keys:**

1. **Full enclosure URL**: `https://media.example.com/ep1.mp3`
2. **Canonical URL**: Resolved redirects, stripped query
3. **ID-based keys**: `id:NPR-123456` for NPR episodes, `id:megaphone-xyz` for Megaphone

**Sources:**
- [moode-nowplaying-api.mjs:968-1111]()

### Index Rebuild Process

Function `rebuildPodcastLocalIndex()` performs a disk-first scan:

1. **Scan local directory**: Find all `*.mp3`, `*.m4a`, `*.aac` files
2. **Extract stems**: Get base filename without extension
3. **Optional RSS enrichment**: Fetch feed, match by GUID/URL → stem
4. **Build `itemsByUrl` map**: Create entries for all lookup keys
5. **Sort by published timestamp**: Newest first
6. **Write atomic**: Use temp file + rename for crash safety

**Sources:**
- [moode-nowplaying-api.mjs:968-1111]()

### M3U Playlist Generation

Function `buildLocalPlaylistForRss()` calls the shell script `podcast_playlist.sh`:

```bash
#!/bin/bash
SHOW_DIR="$1"  # /media/SamsungMoode/Podcasts/ShowName
PLAYLIST_NAME="$2"  # ShowName