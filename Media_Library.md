The Media Library subsystem provides tools for auditing, enriching, and managing the MPD music library hosted on the moOde audio player. It encompasses five major functional areas: library health monitoring and metadata repair, static album artwork management, animated cover art discovery and caching, podcast subscription and download automation, and internet radio station management.

For playback control and now-playing display, see [Playback Control](#5). For queue management and playlist construction, see [Queue Management](#3).

---

## Overview and Scope

The now-playing system does not host or store the music library itself—that remains on the moOde host managed by MPD. Instead, the Media Library subsystem provides administrative and enhancement tools that:

1. **Audit library metadata** via MPD queries to identify missing genres, ratings, MBIDs, and album art
2. **Enrich albums** with high-quality artwork from iTunes API and animated covers from Apple Music
3. **Manage podcasts** through RSS subscriptions, automated downloads, and retention policies
4. **Organize radio stations** with favorites management and metadata stabilization
5. **Batch update tags** for genres, ratings, and performer credits using SSH-based file operations

All library modification operations require the `x-track-key` header for authentication. The system accesses the moOde library through three mechanisms:

- **MPD protocol** (`mpc` commands over TCP port 6600) for metadata queries and playback control
- **SSH commands** to moOde host for direct file system access and tag editing (metaflac, ffmpeg)
- **HTTP API** to moOde's web interface for library update triggers and configuration

Sources: [config.html:1-10](), [library-health.html:1-10](), [src/routes/config.library-health-animated-art.routes.mjs:1-10]()

---

## System Architecture

```mermaid
graph TB
    subgraph "Frontend UIs"
        LibUI["library-health.html<br/>Audit & Repair Tools"]
        PodUI["podcasts.html<br/>Subscription Manager"]
        RadioUI["radio.html<br/>Station Browser"]
    end
    
    subgraph "Backend API :3101"
        LibHealthRoutes["/config/library-health/*<br/>Scan & Metadata Routes"]
        ArtRoutes["/config/library-health/album-art*<br/>Static Art Search/Apply"]
        AnimRoutes["/config/library-health/animated-art/*<br/>Motion Art Discovery"]
        PodRoutes["/podcasts/*<br/>RSS & Download Routes"]
        RadioRoutes["/radio/*<br/>Station & Metadata Routes"]
    end
    
    subgraph "External APIs"
        iTunes["iTunes Search API<br/>Album Candidates"]
        Aritra["api.aritra.ovh/v1/covers<br/>Motion Art MP4"]
        RadioBrowser["Radio Browser API<br/>Station Search"]
    end
    
    subgraph "Storage Layer"
        AnimCache["data/animated-art-cache.json<br/>H264 Transcodes: data/animated-art-h264/"]
        PodCache["data/podcast-maps/<br/>RSS Metadata & Episodes"]
        ArtCache["data/art-cache/<br/>SHA-1 Keyed Images"]
        RadioFavs["data/radio-favorites.json<br/>User Stations"]
    end
    
    subgraph "moOde Host"
        MPD["MPD :6600<br/>listall, find base, sticker"]
        FileSystem["/mnt/SamsungMoode/<br/>/mnt/OSDISK/<br/>Music Files"]
        MoodeAPI["moOde HTTP API<br/>/command/?cmd=update"]
    end
    
    LibUI --> LibHealthRoutes
    LibUI --> ArtRoutes
    LibUI --> AnimRoutes
    PodUI --> PodRoutes
    RadioUI --> RadioRoutes
    
    LibHealthRoutes --> MPD
    ArtRoutes --> iTunes
    ArtRoutes --> FileSystem
    AnimRoutes --> iTunes
    AnimRoutes --> Aritra
    AnimRoutes --> AnimCache
    PodRoutes --> PodCache
    PodRoutes --> FileSystem
    RadioRoutes --> RadioBrowser
    RadioRoutes --> RadioFavs
    
    LibHealthRoutes --> FileSystem
    LibHealthRoutes --> MoodeAPI
```

**Architecture Pattern**: The Media Library follows a **query-enrich-apply** pattern where the backend queries MPD for library structure, enriches metadata via external APIs, and applies changes through SSH file operations. Each subsystem maintains its own persistent cache to minimize API calls and enable offline operation after initial discovery.

Sources: [library-health.html:95-106](), [podcasts.html:169-181](), [src/routes/config.library-health-animated-art.routes.mjs:540-710](), [src/routes/config.library-health-art.routes.mjs:1-15]()

---

## Backend Route Organization

```mermaid
graph LR
    subgraph "Library Health Routes"
        LHBase["/config/library-health"]
        LHRefresh["/config/library-health/refresh<br/>POST: Start full scan job"]
        LHJob["/config/library-health/job<br/>GET: Poll scan status"]
        
        LHBase --> LHRefresh
        LHBase --> LHJob
    end
    
    subgraph "Static Art Routes"
        ArtSearch["/config/library-health/album-art-search<br/>GET: iTunes API query"]
        ArtFetch["/config/library-health/album-art-fetch<br/>GET: Download remote image"]
        ArtGet["/config/library-health/album-art<br/>GET: Read local cover.jpg"]
        ArtPost["/config/library-health/album-art<br/>POST: Apply art (cover/embed)"]
        
        ArtSearch --> ArtFetch
        ArtFetch --> ArtGet
        ArtGet --> ArtPost
    end
    
    subgraph "Animated Art Routes"
        AnimCache["/config/library-health/animated-art/cache<br/>GET: Read cached entries"]
        AnimLookup["/config/library-health/animated-art/lookup<br/>GET: Resolve motion art"]
        AnimBuild["/config/library-health/animated-art/build<br/>POST: Start discovery job"]
        AnimJob["/config/library-health/animated-art/job<br/>GET: Poll job status"]
        AnimMedia["/config/library-health/animated-art/media/:name<br/>GET: Serve H264 file"]
        AnimSuppress["/config/library-health/animated-art/suppress<br/>POST: Blacklist album"]
        AnimClear["/config/library-health/animated-art/clear<br/>POST: Remove cache entry"]
        
        AnimCache --> AnimLookup
        AnimLookup --> AnimBuild
        AnimBuild --> AnimJob
        AnimJob --> AnimMedia
        AnimLookup --> AnimMedia
        AnimSuppress --> AnimCache
        AnimClear --> AnimCache
    end
    
    subgraph "Podcast Routes"
        PodList["/podcasts<br/>GET: List subscriptions"]
        PodSub["/podcasts/subscribe<br/>POST: Add RSS feed"]
        PodEps["/podcasts/:id/episodes<br/>GET: Fetch episode list"]
        PodDl["/podcasts/:id/download<br/>POST: Download episode"]
        PodReten["/podcasts/retention<br/>POST: Set cleanup policy"]
        
        PodList --> PodSub
        PodSub --> PodEps
        PodEps --> PodDl
        PodDl --> PodReten
    end
```

**Route Naming Conventions**: All library management routes require `x-track-key` authentication header. Routes under `/config/library-health/*` handle metadata and artwork. Podcast routes use numeric IDs (`/podcasts/:id/*`) generated from RSS URL hashes. Job-based operations (animated art discovery, library scans) use a poll pattern with separate `/job` status endpoints.

Sources: [src/routes/config.library-health-animated-art.routes.mjs:540-842](), [src/routes/config.library-health-art.routes.mjs:9-319]()

---

## Library Health Scan Flow

```mermaid
sequenceDiagram
    participant UI as library-health.html
    participant API as /config/library-health
    participant MPD as mpc commands
    participant Cache as Job State
    
    UI->>API: POST /refresh (sampleLimit=100)
    API->>Cache: Initialize activeJob state
    API-->>UI: 202 {ok: true, jobId}
    
    Note over API,MPD: Background job starts
    
    loop Poll every 3s
        UI->>API: GET /job
        API->>Cache: Read activeJob
        API-->>UI: {status: "running", processed, message}
    end
    
    API->>MPD: mpc listall (fetch all files)
    Note over API: Parse artist/album/genre/rating
    
    API->>MPD: mpdQueryRaw sticker queries
    Note over MPD: Batch read ratings from sticker DB
    
    API->>Cache: Build summary stats
    Note over Cache: totalTracks, missingGenre, unrated, etc.
    
    API->>Cache: Update activeJob {status: "done"}
    
    UI->>API: GET /job
    API-->>UI: {status: "done", cache: {...}}
    
    UI->>UI: Render summary cards
    UI->>UI: Build genre bars, rating distribution
    UI->>UI: Populate album picker dropdown
```

**Scan Strategy**: The library health scan is a long-running background job that queries MPD's entire library via `mpc listall` with format strings extracting `%artist%\t%album%\t%genre%\t%file%`. The scan parses tens of thousands of tracks, aggregates statistics (missing genres, unrated tracks, MBID counts), and samples up to 100 tracks per category for the UI to display. The job state persists in memory (not disk) so the UI must poll the `/job` endpoint to track progress. Once complete, the cached results remain available until the next refresh.

Sources: [scripts/library-health.js:300-370](), [scripts/library-health.js:435-605]()

---

## Album Art Management

The system provides two parallel album art workflows:

### Static Artwork Pipeline

```mermaid
graph TB
    Select["User selects album<br/>from dropdown"]
    LoadArt["GET /album-art?folder="]
    
    Search["Click 'Find HQ art'<br/>GET /album-art-search?folder="]
    iTunes["iTunes Search API<br/>entity=album&limit=10"]
    Preview["Display candidates<br/>100x100 thumbnails"]
    
    Fetch["Click suggested art<br/>GET /album-art-fetch?url="]
    Remote["Fetch 3000x3000bb.jpg"]
    Base64["Return dataBase64"]
    
    Apply["Select mode & click Apply<br/>POST /album-art"]
    Embed["metaflac --import-picture-from"]
    Cover["Write cover.jpg to folder"]
    Update["mpc update trigger"]
    
    Select --> LoadArt
    Select --> Search
    Search --> iTunes
    iTunes --> Preview
    Preview --> Fetch
    Fetch --> Remote
    Remote --> Base64
    Base64 --> Apply
    Apply --> Embed
    Apply --> Cover
    Cover --> Update
```

**Mode Options**: The POST `/album-art` endpoint accepts `mode` parameter:
- `cover`: Write `cover.jpg` only (fast, works for all formats)
- `embed`: Use `metaflac` to embed artwork in FLAC files only
- `both`: Combine both operations (recommended for FLAC albums)

The system resolves local file paths by trying multiple mount prefixes (`/mnt/SamsungMoode/`, `/mnt/OSDISK/`) since MPD folder paths are relative. Non-FLAC files are skipped during embed operations.

Sources: [src/routes/config.library-health-art.routes.mjs:28-88](), [src/routes/config.library-health-art.routes.mjs:174-318]()

### Animated Art Discovery

Animated artwork discovery is a background job system that queries iTunes API for album candidates, then checks `api.aritra.ovh` for Apple Music motion covers. When found, the system transcodes the source MP4 to H264 format for browser compatibility.

**Key Functions**:
- `lookupMotionForAlbum(artist, album)` - Core discovery logic with multi-candidate scoring
- `ensureH264ForSource(sourceUrl)` - FFmpeg transcode with in-flight deduplication
- `runBuildJob({limitAlbums, force, onlyKeys})` - Batch discovery across entire library

**Cache Structure** (`data/animated-art-cache.json`):
```json
{
  "updatedAt": "2024-01-15T10:30:00.000Z",
  "entries": {
    "john mayer|sob rock": {
      "key": "john mayer|sob rock",
      "artist": "John Mayer",
      "album": "Sob Rock",
      "appleUrl": "https://music.apple.com/us/album/sob-rock/1568819304",
      "mp4": "http://10.0.0.233:3101/config/library-health/animated-art/media/abc123...def.mp4",
      "mp4Source": "https://mvod.itunes.apple.com/...",
      "mp4H264": "http://10.0.0.233:3101/config/library-health/animated-art/media/abc123...def.mp4",
      "sourceCodec": "h264",
      "hasMotion": true,
      "matchDebug": {"source": "candidate", "score": 13},
      "updatedAt": "2024-01-15T10:30:45.000Z"
    }
  }
}
```

The `mp4H264` field points to the locally transcoded file served via `/media/:name` endpoint. The filename is a SHA-1 hash of the source URL, ensuring deduplication.

Sources: [src/routes/config.library-health-animated-art.routes.mjs:62-128](), [src/routes/config.library-health-animated-art.routes.mjs:313-391](), [src/routes/config.library-health-animated-art.routes.mjs:412-480]()

---

## Rate Limiting and Backoff

```mermaid
graph TD
    API["API Request"]
    Check["Check appleLookupBackoffUntil"]
    
    Decision{"Backoff active?"}
    Wait["Return {ok: false, reason: 'backoff-active'}"]
    
    Slot["waitForAppleItunesSlot()"]
    Throttle["Wait if needed<br/>appleItunesNextAllowedTs"]
    SetNext["appleItunesNextAllowedTs = now + 3400ms"]
    
    Fetch["Fetch iTunes/Aritra"]
    Status{"HTTP Status"}
    
    OK["Process response"]
    RateLimit["429 Rate Limit"]
    SetBackoff["appleLookupBackoffUntil = now + 45 min"]
    Retry["Retry with exponential delay"]
    
    API --> Check
    Check --> Decision
    Decision -->|Yes| Wait
    Decision -->|No| Slot
    Slot --> Throttle
    Throttle --> SetNext
    SetNext --> Fetch
    Fetch --> Status
    Status -->|200| OK
    Status -->|429| RateLimit
    RateLimit --> SetBackoff
    SetBackoff --> Retry
    Status -->|Other| Wait
```

**Rate Limit Strategy**: iTunes Search API allows 20 calls/minute. The system enforces a 3.4-second minimum interval via `appleItunesNextAllowedTs` (line 136). On 429 errors, `appleLookupBackoffUntil` pauses all lookups for 45 minutes globally (lines 249, 359). Discovery jobs skip albums during backoff periods to prevent cascading failures.

Sources: [src/routes/config.library-health-animated-art.routes.mjs:131-137](), [src/routes/config.library-health-animated-art.routes.mjs:239-255](), [src/routes/config.library-health-animated-art.routes.mjs:315-320]()

---

## File Path Resolution

MPD returns relative file paths like `USB/SamsungMoode/Artist/Album/track.flac`. The backend must resolve these to absolute local paths for SSH-based operations. The resolution logic tries multiple prefixes:

```javascript
// From config.library-health-art.routes.mjs:229-236
const candidates = [
  file.startsWith('/mnt/') ? file : '',
  file.startsWith('mnt/') ? '/' + file : '',
  file.startsWith('USB/SamsungMoode/') ? '/mnt/SamsungMoode/' + file.slice('USB/SamsungMoode/'.length) : '',
  file.startsWith('OSDISK/') ? '/mnt/OSDISK/' + file.slice('OSDISK/'.length) : '',
  '/mnt/SamsungMoode/' + file,
  '/mnt/OSDISK/' + file,
].map((x) => String(x || '').replace(/\/+/g, '/')).filter(Boolean);
```

The first accessible path wins. This handles:
- Direct `/mnt/` paths (already absolute)
- `USB/SamsungMoode/` prefix (external drive mount)
- `OSDISK/` prefix (SD card/internal storage)
- Relative paths requiring prefix guessing

Sources: [src/routes/config.library-health-art.routes.mjs:225-242]()

---

## Storage and Caching

| Cache Type | File Path | Purpose | Format | TTL |
|------------|-----------|---------|--------|-----|
| Animated art cache | `data/animated-art-cache.json` | Resolved motion art entries | JSON object keyed by `artist\|album` | Persistent until cleared |
| H264 transcodes | `data/animated-art-h264/*.mp4` | Browser-compatible video files | H264 MP4, 720x720, 24fps | Persistent |
| Podcast episode maps | `data/podcast-maps/*.json` | RSS feed metadata and episodes | JSON array | Updated on refresh |
| Podcast downloads | `/mnt/.../Podcasts/ShowName/*.m4a` | Audio files | M4A/MP3 | Retention policy |
| Art cache (static) | `data/art-cache/*.jpg` | Resized album art | JPEG 640x640 | Persistent (SHA-1 keyed) |
| Radio favorites | `data/radio-favorites.json` | User-saved stations | JSON array | Persistent |

**Cache Invalidation**: Animated art entries can be cleared via POST `/clear` with album key. This deletes both the JSON entry and the H264 file. The `suppress` flag allows users to manually block motion art for specific albums without deleting the cache entry.

Sources: [src/routes/config.library-health-animated-art.routes.mjs:10-13](), [src/routes/config.library-health-animated-art.routes.mjs:743-779]()

---

## Frontend Integration Points

The library health UI (`library-health.html`) uses a tabbed "Operations Hub" pattern to organize related tools:

```mermaid
graph TD
    Hub["Library Operations Hub<br/>(details element)"]
    
    Tabs["Tab Bar (buttons)"]
    AlbumsTab["Albums"]
    ArtTab["Artwork"]
    GenreTab["Genres"]
    RatingsTab["Ratings"]
    CleanupTab["Cleanup"]
    
    AlbumsPanel["Albums Panel"]
    AllAlbums["All Albums Module<br/>Sortable list with search"]
    Inspector["Album Metadata Inspector<br/>Performer suggestions"]
    
    ArtPanel["Artwork Panel"]
    MissingArt["Missing Artwork Module<br/>Search on-demand"]
    AnimCache["Animated Art Cache<br/>Preview grid"]
    
    GenrePanel["Genres Panel"]
    GenreRetag["Retag Folders by Genre"]
    GenreCounts["Genre Distribution Bars"]
    
    Hub --> Tabs
    Tabs --> AlbumsTab
    Tabs --> ArtTab
    Tabs --> GenreTab
    Tabs --> RatingsTab
    Tabs --> CleanupTab
    
    AlbumsTab --> AlbumsPanel
    AlbumsPanel --> AllAlbums
    AlbumsPanel --> Inspector
    
    ArtTab --> ArtPanel
    ArtPanel --> MissingArt
    ArtPanel --> AnimCache
    
    GenreTab --> GenrePanel
    GenrePanel --> GenreRetag
    GenrePanel --> GenreCounts
```

**UI State Management**: The `buildOperationsHub()` function dynamically moves DOM elements (originally flat `<details>` blocks) into a tabbed interface. Each tab button stores `data-op-tab` attribute and toggles panel visibility. Album context (selected folder) persists in a badge above the hub for cross-tool continuity.

Sources: [scripts/library-health.js:486-547](), [scripts/library-health.js:666-676]()

---

## Authentication and Security

All library management endpoints require the `x-track-key` header matching the value in `now-playing.config.json`. The backend validates this via the `requireTrackKey(req, res)` middleware function.

```javascript
// Typical route protection pattern
app.post('/config/library-health/album-art', async (req, res) => {
  try {
    if (!requireTrackKey(req, res)) return;
    // ... handle request
  } catch (e) {
    return res.status(500).json({ ok: false, error: e?.message || String(e) });
  }
});
```

**Security Considerations**:
- Track key must be unique and secret (used for all config/admin operations)
- No CORS headers on config routes (same-origin policy enforced)
- SSH operations use key-based authentication (no passwords)
- File system writes are restricted to known mount paths (`/mnt/SamsungMoode/`, `/mnt/OSDISK/`)
- External API calls include user-agent identifying the system

Sources: [src/routes/config.library-health-art.routes.mjs:9-10](), [src/routes/config.library-health-art.routes.mjs:28-30](), [src/routes/config.library-health-animated-art.routes.mjs:540-556]()

---

## Performance Optimizations

### Animated Art Deduplication

Multiple concurrent lookups for the same album are deduplicated using `runtimeLookupInFlight` Map:

```javascript
// From config.library-health-animated-art.routes.mjs:652-686
let p = runtimeLookupInFlight.get(key);
if (!p) {
  p = (async () => {
    // Perform lookup
    return nextEntry;
  })().finally(() => {
    runtimeLookupInFlight.delete(key);
  });
  runtimeLookupInFlight.set(key, p);
}
let resolved = await p;
```

This prevents API hammering when multiple UI instances (or rapid track changes) request the same album.

### H264 Transcode Queueing

FFmpeg transcodes are expensive (10-30 seconds per video). The `h264TranscodeInFlight` Map ensures only one transcode runs per source URL:

```javascript
// From config.library-health-animated-art.routes.mjs:100-127
let p = h264TranscodeInFlight.get(src);
if (!p) {
  p = (async () => {
    await execFileP('/usr/bin/ffmpeg', [/* args */]);
    await fs.rename(tmpPath, outPath);
    return outPath;
  })().finally(async () => {
    h264TranscodeInFlight.delete(src);
    try { await fs.unlink(tmpPath); } catch {}
  });
  h264TranscodeInFlight.set(src, p);
}
return p;
```

Multiple requests for the same video wait on the same promise instead of spawning duplicate FFmpeg processes.

Sources: [src/routes/config.library-health-animated-art.routes.mjs:47-128](), [src/routes/config.library-health-animated-art.routes.mjs:652-686]()

---

## Configuration Feature Flags

The config UI toggles library features via checkboxes that write to `now-playing.config.json`:

| Feature Flag | Config Path | Effect |
|--------------|-------------|--------|
| Podcasts | `features.podcasts` | Shows/hides podcast nav link, enables podcast routes |
| Radio artwork | `features.radio` | Enables per-track radio station artwork in now-playing |
| Ratings | `features.ratings` | Shows 5-star UI, enables sticker DB operations |
| Animated art | `motionArtEnabled` | UI-only toggle (localStorage), enables animated covers |
| Album personnel | `features.albumPersonnel` | Shows/hides performer credits on now-playing page |

The frontend reads these flags from `GET /config/runtime` on page load to adjust UI visibility.

Sources: [config.html:255-301](), [config.html:388-399]()

---

## Related Documentation

- **[Library Health System](#4.1)**: Detailed documentation of metadata audit, genre assignment, and rating operations
- **[Static Album Art](#4.2)**: iTunes API integration, cover.jpg vs embedded artwork, ffmpeg operations
- **[Animated Art System](#4.3)**: Motion art discovery jobs, H264 transcoding, cache strategy
- **[Podcast Management](#4.4)**: RSS subscriptions, episode downloads, retention policies
- **[Radio Stations](#4.5)**: Station search, favorites, metadata holdback system

# Library Health System




## Purpose and Scope

The Library Health System provides comprehensive tools for auditing and maintaining the metadata quality of your music library. It offers full library scans, metadata inspection, batch genre assignment, rating management, and album art tools. This page covers the core scanning infrastructure and metadata operations.

For information about static album art management (iTunes API search, cover.jpg application), see [Static Album Art](#4.2). For animated art discovery and caching, see [Animated Art System](#4.3).

**Sources:** [library-health.html:1-242](), [scripts/library-health.js:1-50]()

---

## System Architecture

The Library Health System consists of a frontend UI, backend API routes, and persistent cache files. The UI provides a tabbed operations hub for different maintenance tasks, while the backend performs MPD library queries, metadata updates, and manages long-running discovery jobs.

### Component Topology

```mermaid
graph TB
    subgraph "Frontend UI :8101"
        LibHTML["library-health.html<br/>Main Interface"]
        LibJS["library-health.js<br/>Operations Logic"]
    end
    
    subgraph "Backend API :3101"
        HealthRoute["/config/library-health<br/>Main Scan Endpoint"]
        JobRoute["/config/library-health/job<br/>Job Status Polling"]
        RefreshRoute["/config/library-health/refresh<br/>Trigger Scan"]
        ArtRoutes["config.library-health-art.routes.mjs<br/>Static Art Operations"]
        AnimRoutes["config.library-health-animated-art.routes.mjs<br/>Motion Art Operations"]
    end
    
    subgraph "Storage Layer"
        MPD["MPD on moOde<br/>Music Library Source"]
        StickerDB["MPD Sticker Database<br/>Ratings Storage"]
        CacheFile["data/library-health-cache.json<br/>Scan Results Cache"]
        AnimCache["data/animated-art-cache.json<br/>Motion Art Cache"]
    end
    
    LibHTML --> LibJS
    LibJS --> HealthRoute
    LibJS --> JobRoute
    LibJS --> RefreshRoute
    LibJS --> ArtRoutes
    LibJS --> AnimRoutes
    
    HealthRoute --> MPD
    HealthRoute --> StickerDB
    HealthRoute --> CacheFile
    RefreshRoute --> MPD
    AnimRoutes --> AnimCache
    ArtRoutes --> MPD
```

The system uses a job-based architecture for long-running operations. The UI triggers scan jobs via POST requests, then polls for status updates while the backend processes the library asynchronously.

**Sources:** [library-health.html:85-195](), [scripts/library-health.js:300-370](), [config.library-health-art.routes.mjs:1-320](), [config.library-health-animated-art.routes.mjs:1-842]()

---

## Library Scan Workflow

The library scan is a multi-phase process that queries MPD for all tracks, builds metadata summaries, and caches sample records for UI display.

### Scan Initialization Flow

```mermaid
sequenceDiagram
    participant UI as library-health.js
    participant API as Backend API
    participant Job as Active Job State
    participant MPD as MPD on moOde
    participant Cache as library-health-cache.json
    
    UI->>API: POST /config/library-health/refresh<br/>sampleLimit=100
    API->>Job: Create activeJob object<br/>{status: 'running', total: 0, ...}
    API->>MPD: mpc listall (full library)
    MPD-->>API: All track metadata
    API->>API: Parse tracks, group by album<br/>Count missing genre/MBID/ratings
    API->>Cache: Write scan results + samples
    API->>Job: Update status to 'done'
    API-->>UI: {ok: true, jobId}
    
    loop Every 3 seconds
        UI->>API: GET /config/library-health/job
        API-->>UI: {running: false, cache: {...}}
        Note over UI: Stop polling when complete
    end
    
    UI->>API: GET /config/library-health?sampleLimit=100
    API->>Cache: Read cached scan results
    API-->>UI: {summary, samples, genreOptions}
    UI->>UI: Render metric cards + operations hub
```

The scan process distinguishes between a **full scan** (triggered by "Refresh full scan") and loading cached results. Background scan jobs are monitored via `startLibraryScanWatch()`, which polls `/config/library-health/job` every 3 seconds and displays elapsed time.

**Sources:** [scripts/library-health.js:300-370](), [scripts/library-health.js:435-477]()

---

## Scan Data Structure

The backend returns a structured payload containing:

| Field | Type | Description |
|-------|------|-------------|
| `summary.totalTracks` | number | Total audio tracks scanned |
| `summary.totalAlbums` | number | Unique album count |
| `summary.unrated` | number | Tracks with rating=0 or missing |
| `summary.missingMbid` | number | Tracks without MusicBrainz ID |
| `summary.missingGenre` | number | Tracks without genre tag |
| `samples.missingGenre` | array | Sample tracks (artist, title, album, file) |
| `samples.unrated` | array | Sample unrated tracks |
| `genreOptions` | array | List of all genres in library |
| `allAlbums` | array | Full album list with metadata |

Sample rows follow the structure: `{artist, title, album, file, rating?, genre?}`. The `allAlbums` array contains enriched entries: `{artist, album, folder, trackCount, addedTs, label, resolvedThumbUrl}`.

**Sources:** [scripts/library-health.js:464-477](), [scripts/library-health.js:548-664]()

---

## Operations Hub

The UI organizes maintenance tools into a tabbed interface called "Library Operations". This is dynamically constructed by `buildOperationsHub()` and separates concerns into five categories.

### Hub Architecture

```mermaid
graph LR
    Hub["Library Operations Hub<br/>(details element)"]
    
    Hub --> Albums["Albums Tab<br/>allAlbumsModule<br/>albumMetaInspector"]
    Hub --> Art["Artwork Tab<br/>mawModule<br/>animatedArtCacheCard"]
    Hub --> Genre["Genres Tab<br/>gfModule<br/>mgModule<br/>genreCountsModule"]
    Hub --> Ratings["Ratings Tab<br/>urModule<br/>lowRatedModule<br/>ratingsModule"]
    Hub --> Cleanup["Cleanup Tab<br/>mbidModule<br/>featCleanupCard"]
    
    Albums --> AlbumList["Album Browser<br/>sortAllAlbumsRows()"]
    Albums --> Inspector["Metadata Inspector<br/>Album-specific tools"]
    
    Genre --> GenreFolder["Retag Folders<br/>By Current Genre"]
    Genre --> MissingGenre["Missing Genre Fix<br/>Track/Folder Selection"]
    Genre --> GenreCounts["Genre Distribution<br/>Bar Chart"]
    
    Ratings --> Unrated["Unrated Tracks<br/>Batch Assignment"]
    Ratings --> LowRated["Low-Rated Tracks<br/>Filter by Rating"]
    Ratings --> RatingDist["Rating Distribution<br/>Bar Chart"]
```

Each tab contains one or more `<details>` modules that are moved into the appropriate panel via DOM manipulation. Tab switching is handled by click listeners that toggle `display` styles.

**Sources:** [scripts/library-health.js:486-547]()

---

## Album Browser and Inspector

The Albums tab provides a searchable, sortable browser of all albums in the library, plus a detailed metadata inspector for individual albums.

### Album List Features

The album list supports three sort modes (stored in `localStorage`):

| Sort Mode | Key | Behavior |
|-----------|-----|----------|
| `alpha` | Default | Sort by album name, then artist |
| `artistAlbum` | By artist | Sort by artist name, then album |
| `oldest` | By date | Sort by `addedTs` ascending |
| `newest` | By date | Sort by `addedTs` descending |

The list is rendered with album art thumbnails (40×40), track counts, and three action buttons:

```mermaid
graph LR
    Row["Album Row"]
    Row --> Inspect["Inspect Button<br/>Opens inspector panel"]
    Row --> Queue["+ Button<br/>Add to MPD queue"]
    Row --> Play["▶ Button<br/>Play album now"]
```

Clicking an album title or the "Inspect" button populates the **Album Metadata Inspector** with tracks from that folder.

**Sources:** [scripts/library-health.js:548-664](), [library-health.html:163-179]()

---

## Album Metadata Inspector

The inspector loads all tracks for a selected album folder and provides tools for performer metadata, genre editing, and art management.

### Inspector Operations

```mermaid
graph TB
    Inspector["Album Metadata Inspector<br/>albumMetaInspector details"]
    
    Inspector --> Picker["Album Picker Dropdown<br/>albumPick select"]
    Inspector --> Performers["Performer Tools<br/>suggestPerformersBtn<br/>applyPerformersBtn"]
    Inspector --> ArtBtn["Album Art Tools<br/>inspectOpenArtBtn"]
    Inspector --> GenreBtn["Genre Tools<br/>inspectOpenGenreBtn"]
    
    Performers --> PerformerInput["performersInput textarea<br/>PERFORMER=Name (instrument)"]
    
    ArtBtn --> ArtModule["aaModule<br/>Album Art Update"]
    GenreBtn --> GenreModule["agModule<br/>Album Genre Update"]
    
    Inspector --> Output["albumMetaOut div<br/>Track Listing Display"]
```

The **Suggest performers** button uses a heuristic to extract performer metadata from track filenames and artist fields. The **Apply performers** button writes approved performer tags to FLAC files using `metaflac`.

Album art and genre modules are dynamically moved into the inspector via `mountAlbumFixersIntoInspector()`, which ensures they appear directly below the album picker.

**Sources:** [scripts/library-health.js:666-675](), [library-health.html:163-179]()

---

## Genre Management

The system provides three approaches to genre management: retag entire folders by current genre, fix missing genres on individual tracks, and view genre distribution.

### Genre Retag Workflow (gfModule)

```mermaid
sequenceDiagram
    participant UI as library-health.js
    participant API as Backend API
    participant MPD as MPD on moOde
    
    UI->>UI: User selects "Current genre" from dropdown<br/>gfSourceGenre
    UI->>API: POST /config/library-health/genre-folders<br/>{genre: "Jazz"}
    API->>MPD: mpc find genre "Jazz"
    API->>API: Group tracks by folder<br/>Extract album artist
    API-->>UI: {folders: [{folder, artist, trackCount}]}
    UI->>UI: Render folder checkboxes<br/>gfFolderChk + gfTrackChk
    
    UI->>UI: User selects folders/tracks<br/>Picks "New genre" from dropdown
    UI->>API: POST /config/library-health/apply-genre<br/>{genre: "Smooth Jazz", files: [...]}
    API->>MPD: Loop tracks: mpc sticker set song "genre" "Smooth Jazz"
    API-->>UI: {ok: true, updated: 47}
    UI->>UI: Refresh display
```

The "Retag folders by genre" module uses a hierarchical checkbox system: folder-level checkboxes control all child track checkboxes. The `collectSelectedFiles()` function merges both individual track selections and folder-wide selections.

**Sources:** [scripts/library-health.js:125-146](), [scripts/library-health.js:224-261]()

---

## Genre Distribution Visualization

The genre counts module renders a horizontal bar chart using inline styles. Each genre bar is clickable and opens the retag module with that genre pre-selected.

```mermaid
graph LR
    GenreCounts["Genre Counts Module"]
    GenreCounts --> Bars["Bar Chart Visualization<br/>renderGenreBars()"]
    Bars --> QuickBtn["gfQuickGenre buttons<br/>Click to retag"]
    QuickBtn --> Retag["Opens gfModule with<br/>genre pre-filled"]
```

The bar widths are calculated as percentages of the maximum count: `pct = (count / max) * 100`. Each bar includes the genre name (truncated with ellipsis), a gradient progress bar, and the track count.

**Sources:** [scripts/library-health.js:66-96]()

---

## Rating Management

The system integrates with MPD's sticker database to store track ratings (0-5 stars). The rating modules provide batch assignment and distribution visualization.

### Rating Assignment Flow

```mermaid
sequenceDiagram
    participant UI as library-health.js
    participant API as Backend API
    participant MPD as MPD Sticker DB
    
    UI->>UI: User selects tracks from urModule<br/>(unrated tracks)
    UI->>UI: Picks rating value (1-5 stars)
    UI->>API: POST /config/library-health/apply-rating<br/>{rating: 4, files: [...]}<br/>x-track-key header
    API->>MPD: Loop tracks: mpc sticker set song "rating" "4"
    MPD-->>API: Sticker updated
    API-->>UI: {ok: true, updated: 23}
    UI->>UI: Refresh unrated count<br/>setCardValue(/Unrated/, ...)
```

The rating distribution is visualized using `renderRatingBars()`, which creates a horizontal bar chart sorted by rating value (0 = unrated, 1-5 = rated).

**Sources:** [scripts/library-health.js:98-123]()

---

## Artist Cleanup (feat. Removal)

The "Artist cleanup" module identifies tracks where the artist field contains collaborative markers (`feat.`, `featuring`, `with`, `&`, commas) and offers to normalize them to the primary artist name.

### Cleanup Detection

The system scans for patterns:
- `feat.` or `featuring` keywords
- Comma-separated artist lists (e.g., "Artist A, Artist B")
- Ampersand separators (e.g., "Artist A & Artist B")
- `with` keyword

When detected, it extracts the **first artist token** as the primary name. An optional mode can normalize *all* tracks in the album to the album artist, regardless of pattern matching.

```mermaid
graph TB
    FeatCard["featCleanupCard<br/>Feature Cleanup Module"]
    
    FeatCard --> AlbumPick["featAlbumPick<br/>Select album"]
    FeatCard --> Scan["featScanBtn<br/>Find candidate tracks"]
    FeatCard --> Apply["featApplyBtn<br/>Apply cleanup"]
    FeatCard --> Mode["featNormalizeAll checkbox<br/>Normalize all tracks"]
    
    Scan --> Detect["Pattern Detection:<br/>feat., featuring, with, &, comma"]
    Apply --> API["POST /config/library-health/feat-cleanup<br/>{folder, normalizeAll}"]
    API --> MPD["mpc sticker set song 'artist'"]
```

**Sources:** [library-health.html:181-192]()

---

## MPD Integration

All metadata operations interact with MPD via the `mpc` command-line tool. The system uses SSH to execute commands on the moOde host.

### Common MPD Operations

| Operation | Command | Purpose |
|-----------|---------|---------|
| List all tracks | `mpc -h HOST -f '%artist%\t%album%\t%file%' listall` | Full library scan |
| Find by base | `mpc -h HOST find base FOLDER` | Album folder query |
| Update library | `mpc -w -h HOST update` | Trigger MPD rescan |
| Set sticker | `mpc -h HOST sticker set song FILE KEY VALUE` | Write rating/genre |

The `MPD_HOST` configuration value (from `src/config.mjs`) specifies the moOde player's IP address. All commands execute with a `maxBuffer` of 64MB to handle large libraries.

**Sources:** [config.library-health-art.routes.mjs:12-24](), [config.library-health-animated-art.routes.mjs:393-410]()

---

## Update moOde Library

The UI includes a dedicated button to trigger an MPD library update, which is required after metadata changes to make them visible in moOde's database.

```mermaid
graph LR
    Btn["Update moOde Library Button<br/>updateMoodeLibraryBtn"]
    Btn --> API["POST /config/update-moode-library<br/>x-track-key"]
    API --> SSH["SSH to moOde host<br/>mpc -w update"]
    SSH --> Status["Poll for completion<br/>updateMoodeLibraryStatus span"]
```

The button is positioned in the top-right of the page header, next to the status text that displays "Updating…" or "Last updated: [timestamp]" states.

**Sources:** [library-health.html:120-129]()

---

## Feature Gates and Runtime Verification

The library health page respects the runtime verification status from `config.html`. The status pills at the top of the page indicate:

| Pill | Endpoint | Status Indicator |
|------|----------|------------------|
| API | `/config/runtime` | API host connection |
| Web | Current location | UI server connection |
| Alexa | `alexa.publicDomain` | Voice skill availability |
| moOde | `moode.sshHost` | SSH connectivity to moOde |

The `loadRuntimeMeta()` function queries `/config/runtime` to populate these pills with `setPillState(pillId, state)`, where state is `ok`, `warn`, `bad`, or `off`.

**Sources:** [scripts/library-health.js:386-433](), [library-health.html:85-92]()

---

## Storage and Caching

The library health system uses multiple cache files to persist scan results and avoid expensive re-scans.

### Cache Files

| File | Purpose | Structure |
|------|---------|-----------|
| `data/library-health-cache.json` | Main scan results | `{updatedAt, entries: {summary, samples, allAlbums}}` |
| `data/animated-art-cache.json` | Motion art lookup cache | `{updatedAt, entries: {[key]: {artist, album, mp4, ...}}}` |
| `data/animated-art-discovery.json` | Discovery job results | Same as animated-art-cache |
| `data/animated-art-h264/` | Transcoded H264 videos | `{sha1hash}.mp4` files |

The cache is read via `readCache()` and written via `writeCache()` helper functions. Cache entries include an `updatedAt` timestamp for staleness detection.

**Sources:** [config.library-health-animated-art.routes.mjs:10-13](), [config.library-health-animated-art.routes.mjs:163-179]()

---

## Theme Integration

The library health page supports the theme toggle system. The `theme-toggle.js` script synchronizes theme state across all pages using `localStorage` and `postMessage` for iframe communication.

Light mode applies overrides for:
- Card backgrounds → `rgba(233,226,246,.80)`
- Text colors → `#1f1833` (dark purple-black)
- Muted text → `#4b3e6f` (medium purple)
- Border colors → `rgba(137,138,196,.36)` (light purple-gray)

The theme token mapping uses CSS custom properties: `--np-bg`, `--np-text`, `--np-card-bg`, etc., which override the default dark theme values.

**Sources:** [library-health.html:48-82](), [library-health.html:196-197]()

---

## Embedded Shell Mode

When embedded in `app.html` as an iframe, the library health page strips its own header chrome (status pills, navigation tabs, hero transport) to avoid duplication.

The `embedded-shell-strip` script:
1. Detects iframe context: `window.top !== window.self`
2. Removes `.preHeroStatusWrap`, `.topTabs`, `header`, `.heroTransportRow`
3. Injects CSS to remove margins and maximize content width
4. Preserves the `.heroRail` container (which holds page content on this page)

This pattern is shared across all admin pages and ensures a seamless tabbed experience in the main dashboard.

**Sources:** [library-health.html:213-240]()

# Static Album Art




## Purpose and Scope

This page documents the static album artwork management system, which handles searching, retrieving, and applying traditional album cover images. Static art is stored either as standalone `cover.jpg` files in album folders or embedded directly into audio file metadata. For animated/motion album art, see [Animated Art System](#4.3).

**Sources:** [src/routes/config.library-health-art.routes.mjs:1-320](), [scripts/library-health.js:686-712]()

---

## System Overview

The static album art system provides two storage mechanisms for album artwork, each serving different use cases in the MPD/moOde ecosystem:

| Storage Mode | Location | Format | Use Case |
|--------------|----------|--------|----------|
| **Standalone File** | `cover.jpg` in album folder | JPEG/PNG | Displayed by moOde UI, cached by MPD |
| **Embedded Metadata** | PICTURE block in FLAC files | JPEG | Portable with audio files, survives folder moves |

The system can operate in three modes when applying artwork:
- **cover** - Write `cover.jpg` only
- **embed** - Embed into FLAC tracks only
- **both** - Write `cover.jpg` and embed (default)

**Sources:** [src/routes/config.library-health-art.routes.mjs:173-186](), [scripts/library-health.js:700-704]()

---

## Architecture: API Routes and Data Flow

```mermaid
graph TB
    subgraph "Frontend (library-health.js)"
        AlbumSelect["Album Selector<br/>(aaAlbum dropdown)"]
        LoadBtn["Load Art Button<br/>(aaLoad)"]
        FindHQBtn["Find HQ Art Button<br/>(aaFindHq)"]
        UseHQBtn["Use Suggested Art<br/>(aaUseHq)"]
        FileInput["File Upload<br/>(aaFile)"]
        ModeRadios["Mode Selection<br/>(cover/embed/both)"]
        ApplyBtn["Apply Art Button<br/>(aaApply)"]
        Preview["Preview Image<br/>(aaPreview)"]
    end
    
    subgraph "Backend API Routes"
        GetArt["GET /config/library-health/album-art<br/>Retrieve existing art"]
        SearchArt["GET /config/library-health/album-art-search<br/>iTunes candidate search"]
        FetchArt["GET /config/library-health/album-art-fetch<br/>Download remote URL"]
        PostArt["POST /config/library-health/album-art<br/>Apply artwork"]
    end
    
    subgraph "External Services"
        iTunes["iTunes Search API<br/>itunes.apple.com/search"]
    end
    
    subgraph "Storage Layer"
        CoverFile["cover.jpg<br/>/mnt/SamsungMoode/..."]
        EmbeddedArt["FLAC PICTURE Block<br/>metaflac --import-picture"]
        MPDUpdate["MPD Database<br/>mpc -w update"]
    end
    
    subgraph "Processing Tools"
        FFmpegCrop["ffmpeg<br/>Square crop to min(iw,ih)"]
        FFmpegExtract["ffmpeg -vframes 1<br/>Extract embedded art"]
        Metaflac["metaflac<br/>Embed/remove PICTURE"]
    end
    
    AlbumSelect --> LoadBtn
    LoadBtn --> GetArt
    GetArt --> FFmpegExtract
    FFmpegExtract --> Preview
    
    AlbumSelect --> FindHQBtn
    FindHQBtn --> SearchArt
    SearchArt --> iTunes
    iTunes --> UseHQBtn
    UseHQBtn --> FetchArt
    FetchArt --> Preview
    
    FileInput --> Preview
    
    Preview --> ApplyBtn
    ModeRadios --> ApplyBtn
    ApplyBtn --> PostArt
    
    PostArt --> FFmpegCrop
    FFmpegCrop --> CoverFile
    FFmpegCrop --> Metaflac
    Metaflac --> EmbeddedArt
    PostArt --> MPDUpdate
```

**Sources:** [src/routes/config.library-health-art.routes.mjs:9-319](), [scripts/library-health.js:686-712](), [scripts/library-health.js:953-990]()

---

## Album Art Search via iTunes API

The `album-art-search` endpoint queries the iTunes Search API to find high-quality album artwork candidates. It uses artist and album metadata extracted from the first track in the target folder.

### Candidate Discovery Process

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as /album-art-search
    participant Helper as getAlbumSeedFromFolder
    participant MPC as mpc find base
    participant iTunes as iTunes Search API
    
    UI->>API: GET ?folder=USB/SamsungMoode/Artist/Album
    API->>Helper: getAlbumSeedFromFolder(folder)
    Helper->>MPC: mpc -f '%artist%\t%albumartist%\t%album%' find base
    MPC-->>Helper: "John Mayer\t\tSob Rock"
    Helper-->>API: {artist: "John Mayer", album: "Sob Rock"}
    
    API->>iTunes: GET /search?entity=album&limit=10&term=John+Mayer+Sob+Rock
    iTunes-->>API: {results: [{artworkUrl100: "...100x100bb.jpg", ...}]}
    
    API->>API: Transform 100x100bb.jpg → 3000x3000bb.jpg
    API->>API: Filter by artist/album substring match
    API-->>UI: {ok: true, candidates: [{hiResUrl: "...3000x3000bb.jpg"}]}
```

**Key Implementation Details:**

1. **Metadata Extraction**: Uses `mpc find base <folder>` with format string `%artist%\t%albumartist%\t%album%` to get album identity from the first track [src/routes/config.library-health-art.routes.mjs:12-25]()

2. **URL Transformation**: iTunes returns thumbnails like `https://.../100x100bb.jpg`. The system transforms these to high-resolution URLs by replacing the dimensions: `100x100bb` → `3000x3000bb` [src/routes/config.library-health-art.routes.mjs:51-54]()

3. **Candidate Filtering**: Results are filtered to ensure artist name contains the first word of the query artist and album name contains the first word of the query album (case-insensitive) [src/routes/config.library-health-art.routes.mjs:58-62]()

4. **Rate Limiting**: Respects iTunes API guidelines by including a user-agent header [src/routes/config.library-health-art.routes.mjs:41]()

**Sources:** [src/routes/config.library-health-art.routes.mjs:28-68]()

---

## Art Retrieval: Loading Existing Artwork

The `GET /album-art` endpoint retrieves existing artwork from an album folder, supporting both standalone cover files and embedded artwork extraction.

### File Search Strategy

The system searches for cover files in the following priority order:

| Priority | Filename | Format |
|----------|----------|--------|
| 1 | `cover.jpg` | JPEG |
| 2 | `folder.jpg` | JPEG |
| 3 | `front.jpg` | JPEG |
| 4 | `cover.jpeg` | JPEG |
| 5 | `folder.jpeg` | JPEG |
| 6 | `front.jpeg` | JPEG |
| 7 | `cover.png` | PNG |
| 8 | `folder.png` | PNG |
| 9 | `front.png` | PNG |

**Path Resolution Strategy:**

The system attempts multiple mount point prefixes to resolve MPD paths to filesystem paths:

```javascript
const localCandidates = [
  folder.startsWith('USB/SamsungMoode/') ? '/mnt/SamsungMoode/' + folder.slice('USB/SamsungMoode/'.length) : '',
  folder.startsWith('OSDISK/') ? '/mnt/OSDISK/' + folder.slice('OSDISK/'.length) : '',
  '/mnt/SamsungMoode/' + folder,
  '/mnt/OSDISK/' + folder,
]
```

**Sources:** [src/routes/config.library-health-art.routes.mjs:98-122]()

### Fallback: Embedded Art Extraction

If no standalone cover file exists, the system attempts to extract embedded artwork from the first audio track in the folder using FFmpeg:

```mermaid
graph LR
    A["mpc find base folder"] --> B["Get first track path"]
    B --> C["Resolve to filesystem path"]
    C --> D["ffmpeg -y -i track.flac<br/>-an -vframes 1<br/>/tmp/library-health-embedded-*.jpg"]
    D --> E["Read JPEG buffer"]
    E --> F["Return base64-encoded image"]
```

**FFmpeg Command:**
```bash
ffmpeg -y -i <track> -an -vframes 1 <output.jpg>
```

- `-y` - Overwrite output file
- `-i <track>` - Input audio file
- `-an` - Disable audio stream
- `-vframes 1` - Extract only the first video frame (album art)

**Sources:** [src/routes/config.library-health-art.routes.mjs:124-156]()

---

## Art Application: Writing Artwork to Files

The `POST /album-art` endpoint applies artwork to an album folder in one of three modes. The process involves image preprocessing, path resolution, and selective application based on file type.

### Image Preprocessing Pipeline

Before applying artwork, the system performs square cropping to ensure consistent aspect ratios:

```mermaid
graph LR
    A["Base64 Input"] --> B["Decode to Buffer"]
    B --> C["Write /tmp/library-health-art-*.jpg"]
    C --> D["ffmpeg -vf crop='min(iw,ih)':'min(iw,ih)'"]
    D --> E["Read /tmp/library-health-art-square-*.jpg"]
    E --> F["Apply to target(s)"]
```

**FFmpeg Crop Filter:**
```bash
ffmpeg -y -i input.jpg -vf "crop='min(iw,ih)':'min(iw,ih)'" -q:v 2 output.jpg
```

The crop filter uses `min(iw,ih)` for both width and height, centering the crop automatically. The `-q:v 2` flag sets JPEG quality level (2 = high quality).

**Sources:** [src/routes/config.library-health-art.routes.mjs:192-208]()

### Mode: Cover File Only

When `mode=cover`, the system writes `cover.jpg` to the album folder:

1. **Path Resolution**: Attempts multiple mount point prefixes (same strategy as retrieval) [src/routes/config.library-health-art.routes.mjs:275-280]()
2. **Update or Create**: Checks if `cover.jpg` exists and overwrites, or creates new [src/routes/config.library-health-art.routes.mjs:283-297]()
3. **MPD Update**: Triggers `mpc -w update` to refresh the MPD database [src/routes/config.library-health-art.routes.mjs:302]()

**Sources:** [src/routes/config.library-health-art.routes.mjs:274-298]()

### Mode: Embed Only

When `mode=embed`, the system embeds artwork into FLAC files using `metaflac`:

```mermaid
sequenceDiagram
    participant API as POST /album-art
    participant MPC as mpc find base
    participant Resolve as resolveLocalPath
    participant Metaflac as metaflac
    
    API->>MPC: Get all tracks in folder
    MPC-->>API: ["USB/SamsungMoode/.../01.flac", ...]
    
    loop For each track
        API->>API: Check if FLAC file
        alt Is FLAC
            API->>Resolve: Resolve MPD path to filesystem
            Resolve-->>API: /mnt/SamsungMoode/.../01.flac
            API->>Metaflac: --remove --block-type=PICTURE
            Metaflac-->>API: PICTURE blocks removed
            API->>Metaflac: --import-picture-from=/tmp/art.jpg
            Metaflac-->>API: PICTURE embedded
        else Not FLAC
            API->>API: Skip (add to skipped list)
        end
    end
```

**Metaflac Commands:**
```bash
# Remove existing artwork
metaflac --remove --block-type=PICTURE <file>

# Embed new artwork
metaflac --import-picture-from=<image> <file>
```

**Limitations:**
- Only FLAC files are supported for embedding
- MP3, M4A, and other formats are skipped [src/routes/config.library-health-art.routes.mjs:246-268]()

**Sources:** [src/routes/config.library-health-art.routes.mjs:252-268]()

### Mode: Both (Default)

When `mode=both`, the system performs both cover file writing and FLAC embedding sequentially. This is the recommended mode as it provides maximum compatibility.

**Response Format:**
```json
{
  "ok": true,
  "folder": "USB/SamsungMoode/Artist/Album",
  "mode": "both",
  "totalFiles": 12,
  "updatedTracks": 12,
  "skippedTracks": 0,
  "skipped": [],
  "coverUpdated": true,
  "coverCreated": false
}
```

**Sources:** [src/routes/config.library-health-art.routes.mjs:304-314]()

---

## Path Resolution Logic

The system handles multiple mount point scenarios because MPD paths differ from filesystem paths. The `resolveLocalPath` helper function attempts path candidates in priority order:

### Resolution Algorithm

```mermaid
graph TD
    A["MPD File Path<br/>(e.g., 'USB/SamsungMoode/Artist/Album/01.flac')"] --> B{Starts with '/mnt/'?}
    B -->|Yes| C["Return as-is"]
    B -->|No| D{Starts with 'mnt/'?}
    D -->|Yes| E["Prepend '/'"]
    D -->|No| F{Starts with 'USB/SamsungMoode/'?}
    F -->|Yes| G["Replace with '/mnt/SamsungMoode/'"]
    F -->|No| H{Starts with 'OSDISK/'?}
    H -->|Yes| I["Replace with '/mnt/OSDISK/'"]
    H -->|No| J["Try '/mnt/SamsungMoode/' prefix"]
    J --> K["Try '/mnt/OSDISK/' prefix"]
    
    C --> L{File exists?}
    E --> L
    G --> L
    I --> L
    K --> L
    
    L -->|Yes| M["Return resolved path"]
    L -->|No| N["Return empty string"]
```

**Implementation:**

For each candidate path, the system uses `fs.access()` to test existence before returning the path. This handles various MPD configuration scenarios where the music library may be mounted at different locations.

**Sources:** [src/routes/config.library-health-art.routes.mjs:225-242]()

---

## UI Workflow in Library Health Interface

The album art management UI is part of the library health module and provides a multi-step workflow for applying artwork.

### Module Structure

```mermaid
graph TB
    subgraph "Album Art Module (aaModule)"
        Select["Album Dropdown<br/>(aaAlbum)<br/>Populated from allAlbumsRows"]
        LoadBtn["Load Art Button<br/>(aaLoad)"]
        FindBtn["Find HQ Art<br/>(aaFindHq)"]
        UseBtn["Use Suggested Art<br/>(aaUseHq)"]
        FileInput["File Upload<br/>(aaFile)"]
        ModeRadios["Mode Radios<br/>cover/embed/both"]
        ApplyBtn["Apply Art<br/>(aaApply)"]
        Preview["Preview Image<br/>(aaPreview)<br/>180x180px"]
        Meta["Metadata Display<br/>(aaMeta)"]
        Status["Status Text<br/>(aaStatus)"]
    end
    
    Select --> LoadBtn
    Select --> FindBtn
    LoadBtn --> Preview
    LoadBtn --> Meta
    FindBtn --> UseBtn
    UseBtn --> Preview
    FileInput --> Preview
    Preview --> ApplyBtn
    ModeRadios --> ApplyBtn
    ApplyBtn --> Status
```

**Sources:** [scripts/library-health.js:686-712]()

### Step-by-Step User Flow

1. **Album Selection**: User picks an album from the dropdown, which is populated from the full library scan [scripts/library-health.js:692]()

2. **Load Existing Art**: Click "Load art" to fetch current artwork (if any) via `GET /album-art` [scripts/library-health.js:696]()

3. **Find High-Quality Art**: Click "Find HQ art" to search iTunes API for better quality candidates [scripts/library-health.js:697]()

4. **Use Suggested Art**: If iTunes returns candidates, click "Use suggested art" to download the selected candidate via `GET /album-art-fetch` [scripts/library-health.js:698]()

5. **Alternative: Upload Custom Art**: Use the file input to upload a custom image [scripts/library-health.js:699-701]()

6. **Select Mode**: Choose whether to create `cover.jpg`, embed into FLACs, or both [scripts/library-health.js:702-704]()

7. **Apply**: Click "Apply art" to execute the operation via `POST /album-art` [scripts/library-health.js:705]()

8. **MPD Refresh**: The backend automatically triggers `mpc update` after successful application [src/routes/config.library-health-art.routes.mjs:302]()

**Sources:** [scripts/library-health.js:686-712](), [scripts/library-health.js:953-990]()

---

## Integration with Library Health System

The album art module is mounted into the album inspector detail view and accessed through the Library Operations hub's "Artwork" tab.

### Module Mounting

The `mountAlbumFixersIntoInspector` function relocates the album art module (`aaModule`) from its initial position in the sections container into the `albumMetaInspector` detail view:

```javascript
function mountAlbumFixersIntoInspector() {
  const inspector = $('albumMetaInspector');
  const anchor = $('albumMetaOut');
  const art = $('aaModule');
  if (!inspector || !anchor) return;
  if (art && art.parentElement !== inspector) 
    inspector.insertBefore(art, anchor);
}
```

This allows users to inspect and update album art while viewing detailed metadata for a specific album.

**Sources:** [scripts/library-health.js:666-675](), [scripts/library-health.js:829]()

### Cross-Module Preloading

The `preloadAlbumAcrossModules` function synchronizes album selection across multiple modules (art, genre, metadata) and can trigger preloading of art, genre data, or track metadata:

```javascript
async function preloadAlbumAcrossModules(folder, { 
  preloadMeta = false, 
  preloadArt = false, 
  preloadGenre = false 
} = {}) {
  const f = String(folder || '').trim();
  if (!f) return;
  
  const albumPick = $('albumPick');
  if (albumPick) albumPick.value = f;
  if (aaAlbum) aaAlbum.value = f;
  if (agAlbum) agAlbum.value = f;
  setAlbumContext(f);
  
  const jobs = [];
  if (preloadMeta && typeof loadAlbumMetadata === 'function') 
    jobs.push(loadAlbumMetadata());
  if (preloadArt && typeof loadAlbumArt === 'function') 
    jobs.push(loadAlbumArt(f));
  if (preloadGenre && typeof loadAlbumGenres === 'function') 
    jobs.push(loadAlbumGenres());
  
  if (jobs.length) await Promise.allSettled(jobs);
}
```

This function is called when clicking album inspection buttons in the album inventory list, providing a seamless transition to detailed management.

**Sources:** [scripts/library-health.js:972-990](), [scripts/library-health.js:1001-1006]()

---

## Error Handling and Edge Cases

The static album art system handles several edge cases:

### Missing Album Metadata

If `getAlbumSeedFromFolder` fails to extract artist/album from the first track, the search endpoint returns a 404:

```json
{
  "ok": false,
  "error": "Could not resolve album artist/name from folder"
}
```

**Sources:** [src/routes/config.library-health-art.routes.mjs:36]()

### No Cover File Found

When retrieving art, if no standalone cover file exists and embedded art extraction fails, the endpoint returns:

```json
{
  "ok": true,
  "folder": "USB/SamsungMoode/Artist/Album",
  "hasCover": false
}
```

**Sources:** [src/routes/config.library-health-art.routes.mjs:158]()

### Partial Embedding Success

When embedding art into tracks, non-FLAC files are skipped. The response includes detailed skip information:

```json
{
  "ok": true,
  "folder": "USB/SamsungMoode/Artist/Album",
  "mode": "embed",
  "totalFiles": 15,
  "updatedTracks": 12,
  "skippedTracks": 3,
  "skipped": [
    "USB/SamsungMoode/Artist/Album/bonus.mp3",
    "USB/SamsungMoode/Artist/Album/cover.jpg",
    "USB/SamsungMoode/Artist/Album/lyrics.txt"
  ],
  "coverUpdated": false,
  "coverCreated": false
}
```

The `skipped` array is truncated to 200 entries to prevent excessive response sizes.

**Sources:** [src/routes/config.library-health-art.routes.mjs:304-314]()

### FFmpeg Failures

If FFmpeg operations fail (e.g., image cropping or embedded art extraction), the system falls back gracefully:

- **Crop failure**: Uses the original uncropped image [src/routes/config.library-health-art.routes.mjs:206-208]()
- **Extraction failure**: Returns `hasCover: false` instead of erroring [src/routes/config.library-health-art.routes.mjs:152]()

**Sources:** [src/routes/config.library-health-art.routes.mjs:196-208](), [src/routes/config.library-health-art.routes.mjs:145-156]()

---

## API Reference Summary

| Endpoint | Method | Purpose | Auth Required |
|----------|--------|---------|---------------|
| `/config/library-health/album-art-search` | GET | Search iTunes for album art candidates | Yes (trackKey) |
| `/config/library-health/album-art-fetch` | GET | Download remote artwork URL to base64 | Yes (trackKey) |
| `/config/library-health/album-art` | GET | Retrieve existing artwork from folder | Yes (trackKey) |
| `/config/library-health/album-art` | POST | Apply artwork to folder (cover/embed/both) | Yes (trackKey) |

All endpoints require the `x-track-key` header for authentication.

**Sources:** [src/routes/config.library-health-art.routes.mjs:9-319]()