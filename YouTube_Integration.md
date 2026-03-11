# YouTube Integration

# YouTube Integration

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

## Purpose and Scope

This page documents the YouTube integration subsystem, which enables YouTube audio playback through MPD without requiring AirPlay. The system provides search, playlist expansion, and stream proxying capabilities that convert YouTube content into MPD-compatible audio streams.

For queue construction workflows that utilize YouTube content, see [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface). For general playlist management, see [Playlist Management](/teacherguy2020/now-playing/3.4-playlist-management).

---

## System Architecture

The YouTube integration consists of three major components: a search/resolution frontend, a stream proxy worker pool, and a metadata persistence layer.

**Diagram: YouTube Integration Data Flow**

**Sources:** [moode-nowplaying-api.mjs524-614](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L524-L614) [docs/17-youtube.md1-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L1-L38)

---

## YouTube Search and Resolution

### Search Workflow

Search queries execute `yt-dlp` with the `ytsearch` prefix to fetch video metadata without downloading streams. Results include title, channel, thumbnail, duration, and webpage URL.

**Key Functions:**

* Search invokes `yt-dlp` with `--get-json --skip-download` flags
* Results are parsed as JSON line-delimited output
* Playlist search uses `ytsearchplaylist` prefix when "Playlists only" is enabled

### URL Resolution

Single video URLs are resolved via `yt-dlp --dump-json` to extract:

* `title`: video title
* `channel` or `uploader`: channel name
* `thumbnail`: highest quality thumbnail URL
* `webpage_url`: canonical YouTube URL
* `id`: YouTube video ID

The resolved metadata is stored in `youtubeQueueHints` for use during playback.

**Sources:** [moode-nowplaying-api.mjs524-552](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L524-L552) [docs/17-youtube.md6-13](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L6-L13)

---

## Playlist Expansion

Playlists are expanded by resolving the playlist URL with `yt-dlp`, which returns an array of video entries. Each entry becomes a selectable row in the UI.

**Diagram: Playlist Expansion Flow**

**Disabled Entry Detection:**

* Entries with titles matching `[Deleted video]` or `[Private video]` are marked `selectable: false`
* UI automatically unchecks these entries and disables their checkboxes

**Sources:** [docs/17-youtube.md29-33](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L29-L33)

---

## Proxy Streaming System

YouTube streams cannot be played directly by MPD because URLs expire and require user-agent handling. The proxy system creates a persistent local URL that MPD can consume.

### Worker Pool Architecture

The system maintains a worker pool with a maximum of 2 concurrent streams to avoid resource exhaustion.

**Diagram: Proxy Worker Pipeline**

**Worker Management:**

* Maximum workers: `YT_PROXY_MAX_WORKERS = 2`
* Worker tracking: `youtubeProxyWorkers` Map stores `{ ytdlp, ff, startedAt }`
* Pruning: `pruneYoutubeProxyWorkers()` runs every 15 seconds to remove dead workers
* Cleanup: `stopYoutubeProxyWorker()` kills both `yt-dlp` and `ffmpeg` processes with `SIGKILL`

**Process Chain:**

1. `yt-dlp` downloads best audio format and writes to stdout
2. `ffmpeg` transcodes stdin to WAV format on stdout
3. Express response streams ffmpeg stdout to MPD

**Sources:** [moode-nowplaying-api.mjs554-574](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L554-L574) [moode-nowplaying-api.mjs614](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L614-L614)

### Stream URL Format

MPD receives URLs in this format:

```
http://<api-host>:3101/youtube/proxy/<id>
```

Where `<id>` is extracted via `youtubeStreamKey()`, which accepts:

* Proxy URLs: extracts 10+ character hex ID from `/youtube/proxy/([a-f0-9]{10,})`
* YouTube URLs: extracts video ID from `/id/([^/]+)`

**Sources:** [moode-nowplaying-api.mjs530-537](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L530-L537)

---

## Metadata and Queue Hints

### Hint Storage

When YouTube content is queued, metadata is stored in two locations:

| Storage Layer | Structure | Persistence | Max Size |
| --- | --- | --- | --- |
| `youtubeQueueHints` Map | In-memory Map | Lost on restart | 300 entries (LRU) |
| `youtube-hints.json` | Disk file | Persistent | 500 entries (sorted by `setAt`) |

**Map Entry Schema:**

### Hint Lifecycle

**Diagram: Hint Persistence Flow**

**Key Functions:**

* `setYoutubeQueueHint(url, meta)`: stores hint with current timestamp
* `getYoutubeQueueHint(url)`: retrieves hint by stream key
* `youtubeStreamKey(url)`: normalizes URLs to lookup keys
* `loadYoutubeHintsFromDisk()`: restores hints on startup
* `scheduleSaveYoutubeHints()`: debounced save (250ms delay)

**Sources:** [moode-nowplaying-api.mjs538-611](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L538-L611)

### Now-Playing Metadata

When a YouTube track is playing, `/now-playing` endpoint enriches the response with hint data:

**Sources:** [moode-nowplaying-api.mjs548-552](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L548-L552)

---

## Playlist Persistence

### Manifest Schema

When saving a queue containing YouTube entries, a sidecar manifest file is created with schema `now-playing.youtube-manifest.v1`:

**Entry Types:**

* `youtube`: YouTube proxy URL
* `mpd`: regular MPD file path

**Sources:** [src/routes/config.diagnostics.routes.mjs361-380](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L361-L380)

### M3U Rewriting

The standard `mpc save <playlist>` command creates an M3U file with proxy URLs. Since these URLs become stale when the API restarts, the system rewrites the M3U to use durable YouTube source URLs.

**Diagram: Playlist Save Workflow**

**M3U Rewrite Logic:**
For each entry:

* If `type === 'youtube'`: use `sourceUrl` (durable YouTube URL)
* Otherwise: use `file` (MPD path)

**Cover Generation:**

* YouTube playlists: fetches first thumbnail with `curl`
* Regular playlists: invokes `moode-playlist-cover.sh` for 4-up collage

**Sources:** [src/routes/config.diagnostics.routes.mjs393-481](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L393-L481)

---

## API Endpoints

### Search and Resolution

| Method | Endpoint | Purpose | Request Body | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/youtube/search` | Search YouTube | `{ query, playlistsOnly }` | `{ results: [...] }` |
| `POST` | `/youtube/resolve` | Resolve single URL | `{ url }` | `{ title, channel, thumbnail, webpageUrl }` |
| `POST` | `/youtube/playlist` | Expand playlist | `{ url }` | `{ entries: [...] }` |

### Streaming

| Method | Endpoint | Purpose | Response |
| --- | --- | --- | --- |
| `GET` | `/youtube/proxy/:id` | Stream audio | Binary WAV stream |

### Queue Integration

| Method | Endpoint | Purpose | Request Body |
| --- | --- | --- | --- |
| `POST` | `/config/diagnostics/queue/save-playlist` | Save queue with YouTube manifest | `{ playlistName, generateCollage }` |

**Authentication:**
All endpoints require `trackKey` authentication via query parameter or header.

**Sources:** [moode-nowplaying-api.mjs1-20](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L20) [src/routes/config.diagnostics.routes.mjs337-484](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L337-L484)

---

## Configuration and Limits

### Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `YOUTUBE_HINTS_PATH` | `data/youtube-hints.json` | Hint persistence file |
| `YT_PROXY_MAX_WORKERS` | `2` | Max concurrent streams |

### In-Memory Limits

| Structure | Limit | Eviction Policy |
| --- | --- | --- |
| `youtubeQueueHints` | 300 entries | FIFO (oldest removed) |
| `youtubeProxyWorkers` | 2 workers | Oldest worker killed |

### Disk Limits

| File | Limit | Sorting |
| --- | --- | --- |
| `youtube-hints.json` | 500 entries | By `setAt` descending |

**Worker Pruning:**

* Interval: 15 seconds
* Dead worker detection: `exitCode !== null` or `killed === true`
* Excess worker removal: oldest by `startedAt` timestamp

**Sources:** [moode-nowplaying-api.mjs529](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L529-L529) [moode-nowplaying-api.mjs569](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L569-L569) [moode-nowplaying-api.mjs604-607](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L604-L607)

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

**Sources:** [docs/17-youtube.md14-28](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L14-L28)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/6.2-youtube-integration
