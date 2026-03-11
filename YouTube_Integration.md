## Purpose and Scope

This page documents the YouTube integration subsystem, which enables YouTube audio playback through MPD without requiring AirPlay. The system provides search, playlist expansion, and stream proxying capabilities that convert YouTube content into MPD-compatible audio streams.

For queue construction workflows that utilize YouTube content, see [Queue Wizard Interface](#3.1). For general playlist management, see [Playlist Management](#3.4).

---

## System Architecture

The YouTube integration consists of three major components: a search/resolution frontend, a stream proxy worker pool, and a metadata persistence layer.

**Diagram: YouTube Integration Data Flow**

```mermaid
graph TB
    subgraph "Frontend (youtube tab in app.html)"
        SearchUI["Search Interface"]
        ResolveUI["URL Resolver"]
        PlaylistUI["Playlist Expander"]
        QueueUI["Send to moOde Controls"]
    end
    
    subgraph "Backend (moode-nowplaying-api.mjs)"
        SearchAPI["/youtube/search"]
        ResolveAPI["/youtube/resolve"]
        PlaylistAPI["/youtube/playlist"]
        ProxyAPI["/youtube/proxy/:id"]
        HintCache["youtubeQueueHints Map"]
        WorkerPool["youtubeProxyWorkers Map"]
    end
    
    subgraph "External Processes"
        YtDlpSearch["yt-dlp --get-json"]
        YtDlpResolve["yt-dlp --dump-json"]
        YtDlpStream["yt-dlp -f bestaudio"]
        Ffmpeg["ffmpeg transcode"]
    end
    
    subgraph "MPD & Storage"
        MPDQueue["MPD Queue"]
        HintsDisk["youtube-hints.json"]
        PlaylistManifest["*.youtube.json sidecar"]
    end
    
    SearchUI --> SearchAPI
    ResolveUI --> ResolveAPI
    PlaylistUI --> PlaylistAPI
    QueueUI --> MPDQueue
    
    SearchAPI --> YtDlpSearch
    ResolveAPI --> YtDlpResolve
    PlaylistAPI --> YtDlpResolve
    ProxyAPI --> WorkerPool
    
    WorkerPool --> YtDlpStream
    YtDlpStream --> Ffmpeg
    Ffmpeg --> MPDQueue
    
    ResolveAPI --> HintCache
    PlaylistAPI --> HintCache
    HintCache --> HintsDisk
    
    QueueUI --> PlaylistManifest
```

**Sources:** [moode-nowplaying-api.mjs:524-614](), [docs/17-youtube.md:1-38]()

---

## YouTube Search and Resolution

### Search Workflow

Search queries execute `yt-dlp` with the `ytsearch` prefix to fetch video metadata without downloading streams. Results include title, channel, thumbnail, duration, and webpage URL.

**Key Functions:**
- Search invokes `yt-dlp` with `--get-json --skip-download` flags
- Results are parsed as JSON line-delimited output
- Playlist search uses `ytsearchplaylist` prefix when "Playlists only" is enabled

### URL Resolution

Single video URLs are resolved via `yt-dlp --dump-json` to extract:
- `title`: video title
- `channel` or `uploader`: channel name
- `thumbnail`: highest quality thumbnail URL
- `webpage_url`: canonical YouTube URL
- `id`: YouTube video ID

The resolved metadata is stored in `youtubeQueueHints` for use during playback.

**Sources:** [moode-nowplaying-api.mjs:524-552](), [docs/17-youtube.md:6-13]()

---

## Playlist Expansion

Playlists are expanded by resolving the playlist URL with `yt-dlp`, which returns an array of video entries. Each entry becomes a selectable row in the UI.

**Diagram: Playlist Expansion Flow**

```mermaid
sequenceDiagram
    participant UI as "Playlist Expander UI"
    participant API as "/youtube/playlist"
    participant YtDlp as "yt-dlp --flat-playlist"
    participant Hints as "youtubeQueueHints Map"
    
    UI->>API: POST playlist URL
    API->>YtDlp: Execute with --dump-json
    YtDlp-->>API: JSON array of entries
    
    loop For each entry
        API->>API: Extract id, title, channel
        API->>Hints: Store metadata by id
    end
    
    API-->>UI: Array of selectable tracks
    UI->>UI: Render checkboxes
    UI->>UI: Auto-uncheck [Deleted] / [Private]
```

**Disabled Entry Detection:**
- Entries with titles matching `[Deleted video]` or `[Private video]` are marked `selectable: false`
- UI automatically unchecks these entries and disables their checkboxes

**Sources:** [docs/17-youtube.md:29-33]()

---

## Proxy Streaming System

YouTube streams cannot be played directly by MPD because URLs expire and require user-agent handling. The proxy system creates a persistent local URL that MPD can consume.

### Worker Pool Architecture

The system maintains a worker pool with a maximum of 2 concurrent streams to avoid resource exhaustion.

**Diagram: Proxy Worker Pipeline**

```mermaid
graph LR
    MPD["MPD Player"]
    ProxyRoute["/youtube/proxy/:id"]
    WorkerMap["youtubeProxyWorkers Map"]
    YtDlpProc["yt-dlp subprocess<br/>-f bestaudio<br/>-o -"]
    FfmpegProc["ffmpeg subprocess<br/>-i pipe:0<br/>-f wav<br/>pipe:1"]
    
    MPD -->|GET stream| ProxyRoute
    ProxyRoute -->|Spawn worker| WorkerMap
    WorkerMap --> YtDlpProc
    YtDlpProc -->|stdout pipe| FfmpegProc
    FfmpegProc -->|stdout| ProxyRoute
    ProxyRoute -->|Stream response| MPD
```

**Worker Management:**
- Maximum workers: `YT_PROXY_MAX_WORKERS = 2`
- Worker tracking: `youtubeProxyWorkers` Map stores `{ ytdlp, ff, startedAt }`
- Pruning: `pruneYoutubeProxyWorkers()` runs every 15 seconds to remove dead workers
- Cleanup: `stopYoutubeProxyWorker()` kills both `yt-dlp` and `ffmpeg` processes with `SIGKILL`

**Process Chain:**
1. `yt-dlp` downloads best audio format and writes to stdout
2. `ffmpeg` transcodes stdin to WAV format on stdout
3. Express response streams ffmpeg stdout to MPD

**Sources:** [moode-nowplaying-api.mjs:554-574](), [moode-nowplaying-api.mjs:614]()

### Stream URL Format

MPD receives URLs in this format:
```
http://<api-host>:3101/youtube/proxy/<id>
```

Where `<id>` is extracted via `youtubeStreamKey()`, which accepts:
- Proxy URLs: extracts 10+ character hex ID from `/youtube/proxy/([a-f0-9]{10,})`
- YouTube URLs: extracts video ID from `/id/([^/]+)`

**Sources:** [moode-nowplaying-api.mjs:530-537]()

---

## Metadata and Queue Hints

### Hint Storage

When YouTube content is queued, metadata is stored in two locations:

| Storage Layer | Structure | Persistence | Max Size |
|--------------|-----------|-------------|----------|
| `youtubeQueueHints` Map | In-memory Map | Lost on restart | 300 entries (LRU) |
| `youtube-hints.json` | Disk file | Persistent | 500 entries (sorted by `setAt`) |

**Map Entry Schema:**
```javascript
{
  setAt: 1234567890,           // timestamp
  streamUrl: "http://...",     // proxy or original URL
  title: "Video Title",
  channel: "Channel Name",
  thumbnail: "https://...",
  webpageUrl: "https://youtube.com/watch?v=..."
}
```

### Hint Lifecycle

**Diagram: Hint Persistence Flow**

```mermaid
sequenceDiagram
    participant Resolve as "YouTube Resolve API"
    participant HintsMap as "youtubeQueueHints Map"
    participant SaveTimer as "scheduleSaveYoutubeHints()"
    participant Disk as "youtube-hints.json"
    participant Boot as "Startup Loader"
    
    Boot->>Disk: loadYoutubeHintsFromDisk()
    Disk-->>HintsMap: Restore up to 500 entries
    
    Resolve->>HintsMap: setYoutubeQueueHint(url, meta)
    HintsMap->>HintsMap: Check size > 300
    alt Size exceeded
        HintsMap->>HintsMap: Delete oldest entry (FIFO)
    end
    
    HintsMap->>SaveTimer: Trigger debounced save (250ms)
    SaveTimer->>Disk: Write top 500 by setAt desc
```

**Key Functions:**
- `setYoutubeQueueHint(url, meta)`: stores hint with current timestamp
- `getYoutubeQueueHint(url)`: retrieves hint by stream key
- `youtubeStreamKey(url)`: normalizes URLs to lookup keys
- `loadYoutubeHintsFromDisk()`: restores hints on startup
- `scheduleSaveYoutubeHints()`: debounced save (250ms delay)

**Sources:** [moode-nowplaying-api.mjs:538-611]()

### Now-Playing Metadata

When a YouTube track is playing, `/now-playing` endpoint enriches the response with hint data:

```javascript
const hint = getYoutubeQueueHint(currentFile);
if (hint) {
  payload.artist = hint.channel || payload.artist;
  payload.title = hint.title || payload.title;
  payload.albumArtUrl = hint.thumbnail;
  payload.webpageUrl = hint.webpageUrl;  // for share links
}
```

**Sources:** [moode-nowplaying-api.mjs:548-552]()

---

## Playlist Persistence

### Manifest Schema

When saving a queue containing YouTube entries, a sidecar manifest file is created with schema `now-playing.youtube-manifest.v1`:

```json
{
  "schema": "now-playing.youtube-manifest.v1",
  "playlistName": "My Playlist",
  "savedAt": "2024-01-15T12:00:00.000Z",
  "entries": [
    {
      "index": 0,
      "type": "youtube",
      "file": "http://.../youtube/proxy/abc123",
      "sourceUrl": "https://youtube.com/watch?v=abc123",
      "title": "Song Title",
      "channel": "Artist Name",
      "thumbnail": "https://..."
    }
  ]
}
```

**Entry Types:**
- `youtube`: YouTube proxy URL
- `mpd`: regular MPD file path

**Sources:** [src/routes/config.diagnostics.routes.mjs:361-380]()

### M3U Rewriting

The standard `mpc save <playlist>` command creates an M3U file with proxy URLs. Since these URLs become stale when the API restarts, the system rewrites the M3U to use durable YouTube source URLs.

**Diagram: Playlist Save Workflow**

```mermaid
sequenceDiagram
    participant UI as "Queue Save UI"
    participant API as "/config/diagnostics/queue/save-playlist"
    participant MPC as "mpc save"
    participant SSH as "SSH to moOde"
    participant Disk as "moOde /var/lib/mpd/playlists/"
    
    UI->>API: POST { playlistName, generateCollage }
    API->>MPC: mpc save <name>
    MPC->>Disk: Write <name>.m3u (with proxy URLs)
    
    API->>API: Build sourceManifest
    loop For each YouTube entry
        API->>API: Replace proxy URL with sourceUrl
    end
    
    API->>SSH: Write rewritten M3U
    SSH->>Disk: Overwrite <name>.m3u
    
    API->>SSH: Write <name>.youtube.json manifest
    SSH->>Disk: Save sidecar
    
    opt generateCollage
        API->>SSH: curl first thumbnail
        SSH->>Disk: Save /imagesw/playlist-covers/<name>.jpg
    end
```

**M3U Rewrite Logic:**
For each entry:
- If `type === 'youtube'`: use `sourceUrl` (durable YouTube URL)
- Otherwise: use `file` (MPD path)

**Cover Generation:**
- YouTube playlists: fetches first thumbnail with `curl`
- Regular playlists: invokes `moode-playlist-cover.sh` for 4-up collage

**Sources:** [src/routes/config.diagnostics.routes.mjs:393-481]()

---

## API Endpoints

### Search and Resolution

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| `POST` | `/youtube/search` | Search YouTube | `{ query, playlistsOnly }` | `{ results: [...] }` |
| `POST` | `/youtube/resolve` | Resolve single URL | `{ url }` | `{ title, channel, thumbnail, webpageUrl }` |
| `POST` | `/youtube/playlist` | Expand playlist | `{ url }` | `{ entries: [...] }` |

### Streaming

| Method | Endpoint | Purpose | Response |
|--------|----------|---------|----------|
| `GET` | `/youtube/proxy/:id` | Stream audio | Binary WAV stream |

### Queue Integration

| Method | Endpoint | Purpose | Request Body |
|--------|----------|---------|--------------|
| `POST` | `/config/diagnostics/queue/save-playlist` | Save queue with YouTube manifest | `{ playlistName, generateCollage }` |

**Authentication:**
All endpoints require `trackKey` authentication via query parameter or header.

**Sources:** [moode-nowplaying-api.mjs:1-20](), [src/routes/config.diagnostics.routes.mjs:337-484]()

---

## Configuration and Limits

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `YOUTUBE_HINTS_PATH` | `data/youtube-hints.json` | Hint persistence file |
| `YT_PROXY_MAX_WORKERS` | `2` | Max concurrent streams |

### In-Memory Limits

| Structure | Limit | Eviction Policy |
|-----------|-------|-----------------|
| `youtubeQueueHints` | 300 entries | FIFO (oldest removed) |
| `youtubeProxyWorkers` | 2 workers | Oldest worker killed |

### Disk Limits

| File | Limit | Sorting |
|------|-------|---------|
| `youtube-hints.json` | 500 entries | By `setAt` descending |

**Worker Pruning:**
- Interval: 15 seconds
- Dead worker detection: `exitCode !== null` or `killed === true`
- Excess worker removal: oldest by `startedAt` timestamp

**Sources:** [moode-nowplaying-api.mjs:529](), [moode-nowplaying-api.mjs:569](), [moode-nowplaying-api.mjs:604-607]()

---

## Usage Patterns

### Queueing a Single Video

1. Enter YouTube URL in URL box
2. Click **Resolve** to fetch metadata
3. Select queue mode (Append/Crop/Replace)
4. Click **Send to moOde**

### Queueing a Playlist

1. Enter YouTube playlist URL
2. Click **Expand** to load all videos
3. Review checkboxes (disabled entries are auto-unchecked)
4. Optionally click **Select all** to toggle selectable entries
5. Select queue mode
6. Click **Send to moOde**

### Saving YouTube-Heavy Queues

1. Queue YouTube content via standard workflow
2. Open Diagnostics tab
3. Navigate to Queue section
4. Enter playlist name
5. Enable **Generate collage** for thumbnail-based cover
6. Click **Save playlist**

Result: M3U file uses durable YouTube URLs, sidecar manifest enables rebuild

**Sources:** [docs/17-youtube.md:14-28]()