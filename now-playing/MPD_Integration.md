This page documents how the now-playing backend communicates with Music Player Daemon (MPD) running on the moOde audio player. MPD is the core playback engine that manages the queue, audio output, and track metadata.

For information about rating UI and caching strategies, see [Ratings & Favorites](#5.3). For queue manipulation from the UI perspective, see [Queue Management](#3).

---

## Integration Architecture

The backend uses **three distinct methods** to communicate with MPD, each optimized for different use cases:

1. **`mpc` command-line tool**: Queue operations, playback control, metadata queries
2. **Direct TCP protocol (`mpdQueryRaw`)**: Sticker database access (ratings persistence)
3. **moOde HTTP API**: Status queries via moOde's web endpoints

```mermaid
graph TB
    subgraph "now-playing Backend :3101"
        API["moode-nowplaying-api.mjs"]
        DiagRoutes["diagnostics.routes.mjs"]
        MPDService["mpd.service.mjs"]
    end
    
    subgraph "MPD Communication Methods"
        MPC["mpc command-line<br/>queue + playback"]
        RawTCP["mpdQueryRaw TCP<br/>sticker operations"]
        MoodeHTTP["fetchJson HTTP<br/>status queries"]
    end
    
    subgraph "moOde Host :6600"
        MPD["MPD Daemon<br/>port 6600"]
        StickerDB["Sticker Database<br/>rating=0..5"]
        Queue["Play Queue<br/>in-memory"]
        MoodeAPI["moOde HTTP API<br/>/command/?cmd=..."]
    end
    
    API --> MPC
    API --> RawTCP
    API --> MoodeHTTP
    DiagRoutes --> MPC
    MPDService --> RawTCP
    
    MPC --> MPD
    RawTCP --> MPD
    MoodeHTTP --> MoodeAPI
    
    MPD --> StickerDB
    MPD --> Queue
    MoodeAPI --> MPD
    
    style MPC fill:#e8f4f8
    style RawTCP fill:#f4e8f8
    style MoodeHTTP fill:#f8f4e8
```

**Sources**: [moode-nowplaying-api.mjs:207-211](), [src/config.mjs]()

---

## Environment Configuration

MPD connection parameters are read from environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `MPD_HOST` | `127.0.0.1` | MPD server hostname or IP |
| `MPD_PORT` | `6600` | MPD server port |
| `MOODE_BASE_URL` | `http://10.0.0.254` | moOde HTTP API base URL |

The system assumes MPD is running on a separate host (typically the moOde player) accessible over the network.

**Sources**: [src/config.mjs](), [moode-nowplaying-api.mjs:197-199]()

---

## Method 1: mpc Command-Line Tool

The `mpc` utility is the primary interface for queue and playback operations. It is invoked via `execFileP` (promisified `execFile`) with the `-h` and `-p` flags to specify the remote MPD host.

### Common mpc Invocation Pattern

```javascript
const { stdout } = await execFileP('mpc', [
  '-h', MPD_HOST,
  '-p', MPD_PORT,
  'command', ...args
], { timeout: 15000, maxBuffer: 16 * 1024 * 1024 });
```

### Queue Operations via mpc

```mermaid
graph LR
    subgraph "Queue Commands"
        Add["add file"]
        Del["del position"]
        Clear["clear"]
        Crop["crop"]
        Move["move from to"]
        Playlist["playlist"]
    end
    
    subgraph "mpc Format Strings"
        FormatFile["-f '%file%'"]
        FormatMeta["-f '%artist%\t%title%\t%album%'"]
        FormatPos["-f '%position%\t%file%'"]
    end
    
    subgraph "Diagnostics Routes"
        QueueGet["GET /config/diagnostics/queue"]
        PlaybackPost["POST /config/diagnostics/playback"]
        SavePL["POST .../save-playlist"]
    end
    
    QueueGet --> Playlist
    QueueGet --> FormatPos
    PlaybackPost --> Add
    PlaybackPost --> Del
    PlaybackPost --> Move
    SavePL --> Playlist
    
    Playlist --> FormatMeta
    Add --> FormatFile
```

**Key Routes Using mpc**:
- **Queue retrieval**: [config.diagnostics.routes.mjs:996-1000]() uses `mpc playlist` with custom format
- **Add track**: [config.diagnostics.routes.mjs:611-618]() uses `mpc add`
- **Remove track**: [config.diagnostics.routes.mjs:565-573]() uses `mpc del`
- **Move track**: [config.diagnostics.routes.mjs:599-609]() uses `mpc move`
- **Clear queue**: [config.diagnostics.routes.mjs:575-580]() uses `mpc clear`
- **Crop to current**: [config.diagnostics.routes.mjs:582-587]() uses `mpc crop`

**Sources**: [config.diagnostics.routes.mjs:991-1121](), [moode-nowplaying-api.mjs:30-31]()

---

## Method 2: Direct Protocol via mpdQueryRaw

For **sticker operations** (per-track key-value metadata), the system uses a direct TCP connection to MPD via `mpdQueryRaw`. This avoids the overhead of spawning `mpc` processes for high-frequency rating reads/writes.

### MPD Sticker Protocol

```mermaid
sequenceDiagram
    participant API as moode-nowplaying-api.mjs
    participant MPDService as mpd.service.mjs
    participant MPD as MPD :6600 TCP
    participant StickerDB as Sticker Database
    
    Note over API: Rating read (GET /rating)
    API->>MPDService: mpdQueryRaw("sticker get song ...")
    MPDService->>MPD: TCP command
    MPD->>StickerDB: Query rating key
    StickerDB-->>MPD: "sticker: rating=4"
    MPD-->>MPDService: Response lines
    MPDService->>API: parseStickerGetValue()
    API-->>API: Cache rating (2.5s TTL)
    
    Note over API: Rating write (POST /rating)
    API->>MPDService: mpdQueryRaw("sticker set song ...")
    MPDService->>MPD: TCP command
    MPD->>StickerDB: Write rating=5
    StickerDB-->>MPD: OK
    MPD-->>MPDService: OK
    API->>API: Invalidate cache
```

### Sticker Functions

The system provides three sticker operations:

| Function | Purpose | Returns |
|----------|---------|---------|
| `mpdStickerGetSong(file, key)` | Read sticker value | String value or `''` |
| `mpdStickerSetSong(file, key, value)` | Write sticker value | `true` on success |
| `mpdStickerDeleteSong(file, key)` | Remove sticker | `boolean` |

**Implementation**:
- **Get**: [moode-nowplaying-api.mjs:2464-2473]() reads via `sticker get song`
- **Set**: [moode-nowplaying-api.mjs:2475-2488]() writes via `sticker set song`
- **Delete**: [moode-nowplaying-api.mjs:2490-2499]() removes via `sticker delete song`
- **Parser**: [moode-nowplaying-api.mjs:2446-2462]() extracts `rating=N` from response

### Rating Persistence

The `setRatingForFile` function [moode-nowplaying-api.mjs:2501-2519]() implements special logic:
- **Rating 0**: Attempts `DELETE` (true unrated), falls back to `SET 0`
- **Rating 1-5**: `SET` to sticker database
- **Streams/Airplay**: Silently skipped (no file path to persist)

**Sources**: [moode-nowplaying-api.mjs:2443-2519](), [src/services/mpd.service.mjs]()

---

## Method 3: moOde HTTP API Bridge

For **status queries** and **current song metadata**, the system can query moOde's HTTP API instead of parsing `mpc` output. This provides JSON-formatted responses.

### moOde API Endpoints

```mermaid
graph TB
    subgraph "moOde HTTP API"
        CmdStatus["/command/?cmd=status"]
        CmdCurrent["/command/?cmd=currentsong"]
        Coverart["/coverart.php/..."]
    end
    
    subgraph "Backend Functions"
        FetchJson["fetchJson(url)"]
        NowPlaying["GET /now-playing"]
        ArtRoutes["Art Routes"]
    end
    
    subgraph "Response Format"
        StatusJSON["{ state, elapsed, duration,<br/>volume, random, repeat }"]
        SongJSON["{ file, artist, title,<br/>album, date, track }"]
    end
    
    NowPlaying --> FetchJson
    FetchJson --> CmdStatus
    FetchJson --> CmdCurrent
    ArtRoutes --> Coverart
    
    CmdStatus --> StatusJSON
    CmdCurrent --> SongJSON
```

**Normalization Helpers**:
- **`moodeValByKey(raw, keyOrIndex)`**: [moode-nowplaying-api.mjs:1975-1995]() extracts field from moOde response
- **`normalizeMoodeStatus(raw)`**: [moode-nowplaying-api.mjs:1997-2025]() parses elapsed/duration/percent
- **`normalizeCoverUrl(coverurl)`**: [moode-nowplaying-api.mjs:2027-2039]() resolves relative URLs

**Sources**: [moode-nowplaying-api.mjs:1512-1531](), [moode-nowplaying-api.mjs:1975-2039]()

---

## Status and Metadata Queries

### Playback State Detection

MPD reports state as `play`, `pause`, or `stop`. The diagnostics route parses this from `mpc status`:

```javascript
const { stdout } = await execFileP('mpc', ['-h', mpdHost, 'status']);
const playbackState = /\[playing\]/i.test(stdout) ? 'playing'
  : (/\[paused\]/i.test(stdout) ? 'paused' : 'stopped');
const randomOn = /random:\s*on/i.test(stdout);
const repeatOn = /repeat:\s*on/i.test(stdout);
const consumeOn = /consume:\s*on/i.test(stdout);
```

**Position Tracking**:
- Pattern: `#5/42` indicates position 5 of 42 tracks
- Regex: `/#(\d+)\/(\d+)/` [config.diagnostics.routes.mjs:1002-1003]()

**Sources**: [config.diagnostics.routes.mjs:996-1010]()

### Current Track Metadata

The diagnostics route uses `mpc current` with tab-delimited format:

```javascript
const { stdout } = await execFileP('mpc', [
  '-h', mpdHost,
  '-f', '%artist%\t%title%',
  'current'
]);
```

**Available Format Tokens**:
- `%file%`, `%artist%`, `%title%`, `%album%`, `%track%`, `%date%`
- `%genre%`, `%composer%`, `%performer%`, `%albumartist%`
- `%time%` (duration), `%position%`, `%name%` (stream title)
- `%audio%` (codec info from MPD's audio format detection)

**Sources**: [config.diagnostics.routes.mjs:997-1000](), [config.diagnostics.routes.mjs:623-624]()

---

## Queue Management Operations

### Metadata Search Commands

MPD supports `find` (exact match) and `search` (substring match) with field filters:

```mermaid
graph TB
    subgraph "Search Commands"
        Find["mpc find<br/>(exact match)"]
        Search["mpc search<br/>(substring)"]
    end
    
    subgraph "Filter Fields"
        Artist["artist 'John Mayer'"]
        Album["album 'Continuum'"]
        File["file 'USB/...'"]
        Filename["filename 'track.mp3'"]
        Genre["genre 'Rock'"]
    end
    
    subgraph "Use Cases"
        AlbumTracks["GET .../album-tracks"]
        ArtistAlbums["GET .../artist-albums"]
        TrackMeta["POST .../trackmeta"]
    end
    
    AlbumTracks --> Find
    ArtistAlbums --> Find
    TrackMeta --> Find
    TrackMeta --> Search
    
    Find --> Artist
    Find --> Album
    Find --> File
    Search --> Filename
```

**Album Track Retrieval**: [config.diagnostics.routes.mjs:251-288]()
```javascript
const args = ['-h', mpdHost, '-f', '%file%\t%track%\t%title%\t%artist%\t%album%',
              'find', 'album', album];
if (artist) args.push('artist', artist);
const { stdout } = await execFileP('mpc', args);
```

**Artist Album Discovery**: [config.diagnostics.routes.mjs:294-334]()
```javascript
// Query both artist and albumartist fields
const rows = [...(await pull('artist')), ...(await pull('albumartist'))];
```

**Sources**: [config.diagnostics.routes.mjs:251-334]()

### Queue Modification Actions

```mermaid
graph LR
    subgraph "POST /config/diagnostics/playback"
        ActionAdd["action: addfile"]
        ActionDel["action: remove"]
        ActionMove["action: move"]
        ActionClear["action: clear"]
        ActionCrop["action: crop"]
        ActionAlbum["action: addalbum"]
        ActionShuffle["action: addartistshuffle"]
    end
    
    subgraph "MPD Commands"
        MpcAdd["mpc add file"]
        MpcDel["mpc del position"]
        MpcMove["mpc move from to"]
        MpcClear["mpc clear"]
        MpcCrop["mpc crop"]
    end
    
    ActionAdd --> MpcAdd
    ActionDel --> MpcDel
    ActionMove --> MpcMove
    ActionClear --> MpcClear
    ActionCrop --> MpcCrop
    ActionAlbum --> MpcAdd
    ActionShuffle --> MpcAdd
```

**Key Actions**:
- **`addfile`**: [config.diagnostics.routes.mjs:611-618]() appends single track
- **`remove`**: [config.diagnostics.routes.mjs:565-573]() deletes by position (1-indexed)
- **`move`**: [config.diagnostics.routes.mjs:599-609]() reorders queue
- **`clear`**: [config.diagnostics.routes.mjs:575-580]() empties entire queue
- **`crop`**: [config.diagnostics.routes.mjs:582-587]() removes all except current
- **`addalbum`**: [config.diagnostics.routes.mjs:791-822]() bulk-adds album tracks
- **`addartistshuffle`**: [config.diagnostics.routes.mjs:824-868]() adds artist tracks with rating filter

**Position Indexing**: MPD uses **1-based** positions. Position `1` is the first track.

**Sources**: [config.diagnostics.routes.mjs:487-928]()

---

## Playback Control Commands

### Transport Controls

| Action | mpc Command | Implementation |
|--------|-------------|----------------|
| Play | `mpc play` | [config.diagnostics.routes.mjs:921-924]() |
| Pause | `mpc pause` | [config.diagnostics.routes.mjs:921-924]() |
| Toggle | `mpc toggle` | [config.diagnostics.routes.mjs:921-924]() |
| Stop | `mpc stop` | [config.diagnostics.routes.mjs:921-924]() |
| Next | `mpc next` | [config.diagnostics.routes.mjs:921-924]() |
| Previous | `mpc prev` | [config.diagnostics.routes.mjs:921-924]() |
| Play Position | `mpc play N` | [config.diagnostics.routes.mjs:589-597]() |

### Mode Toggles

**Shuffle (Random Mode)**: [config.diagnostics.routes.mjs:494-538]()
```javascript
const { stdout: beforeStatus } = await execFileP('mpc', ['-h', mpdHost, 'status']);
const wasOn = /random:\s*on/i.test(beforeStatus);
const setTo = wasOn ? 'off' : 'on';
await execFileP('mpc', ['-h', mpdHost, 'random', setTo]);
```

**Special Alexa Continuity Logic**: When turning shuffle OFF while Alexa mode is active, the system primes MPD's current position to the remembered "removed position" without starting playback:
```javascript
await execFileP('mpc', ['-h', mpdHost, 'play', String(targetPos)]);
await execFileP('mpc', ['-h', mpdHost, 'stop']);
```
This allows seamless return to the user's place after Alexa interruption.

**Repeat Mode**: [config.diagnostics.routes.mjs:541-550]()
**Consume Mode**: [config.diagnostics.routes.mjs:552-563]()

**Sources**: [config.diagnostics.routes.mjs:487-563]()

### Seek Operations

```mermaid
graph TB
    subgraph "Seek Actions"
        SeekRel["seekrel<br/>seconds: +/-N"]
        SeekPct["seekpct<br/>percent: 0-100"]
    end
    
    subgraph "MPD Commands"
        SeekCur["mpc seekcur +30"]
        SeekFallback["mpc seek +30<br/>(older mpc)"]
        SeekPercent["mpc seek 50%"]
    end
    
    subgraph "Error Handling"
        DetectOld["Catch 'unknown command'"]
    end
    
    SeekRel --> SeekCur
    SeekCur --> DetectOld
    DetectOld --> SeekFallback
    SeekPct --> SeekPercent
```

**Relative Seek**: [config.diagnostics.routes.mjs:885-905]()
- Tries `seekcur` (newer mpc versions)
- Falls back to `seek` if command not recognized
- Clamped to ±600 seconds

**Percentage Seek**: [config.diagnostics.routes.mjs:907-917]()
- Uses `seek N%` syntax
- Clamped to 0-100%

**Sources**: [config.diagnostics.routes.mjs:885-917]()

---

## Playlist Operations

### Saving Queue as Playlist

The diagnostics route implements atomic playlist save with collage generation:

```mermaid
sequenceDiagram
    participant Client
    participant API as diagnostics.routes.mjs
    participant MPD
    participant SSH as moOde SSH
    participant FileSystem as /var/lib/mpd/playlists/
    
    Client->>API: POST save-playlist
    API->>MPD: mpc playlist
    MPD-->>API: Queue entries
    API->>MPD: mpc rm playlistName
    API->>MPD: mpc save playlistName
    MPD-->>FileSystem: Write .m3u
    
    Note over API,SSH: Rewrite with source URLs
    API->>SSH: echo base64 | base64 -d > file.m3u
    SSH-->>FileSystem: Overwrite with YouTube URLs
    
    Note over API,SSH: Save manifest sidecar
    API->>SSH: echo base64 | base64 -d > file.youtube.json
    SSH-->>FileSystem: Write metadata
    
    Note over API,SSH: Generate collage cover
    API->>SSH: curl thumbnail OR moode-playlist-cover.sh
    SSH-->>FileSystem: Write to /var/local/www/imagesw/
```

**Key Features**:
1. **YouTube manifest preservation**: [config.diagnostics.routes.mjs:393-415]() rewrites `.m3u` to use durable `youtube.com` URLs instead of ephemeral proxy URLs
2. **Sidecar JSON**: [config.diagnostics.routes.mjs:417-430]() saves track metadata for later reconstruction
3. **Collage generation**: [config.diagnostics.routes.mjs:432-474]() creates playlist cover art

**Sources**: [config.diagnostics.routes.mjs:337-485]()

---

## Stream and File Detection

The system distinguishes between local files, radio streams, and special sources:

```mermaid
graph TB
    subgraph "Detection Functions"
        IsStream["isStreamUrl(file)<br/>contains '://'"]
        IsAirplay["isAirplayFile(file)<br/>== 'Airplay Active'"]
        IsUpnp["isUpnpMediaItemUrl(file)<br/>contains ':8200/MediaItems/'"]
        IsYoutube["isLikelyYouTubeUrl(file)<br/>domain check"]
    end
    
    subgraph "Sticker Behavior"
        LocalFile["Local File<br/>✓ Stickers allowed"]
        Stream["Stream<br/>✗ Stickers skipped"]
        Airplay["Airplay<br/>✗ Stickers skipped"]
    end
    
    IsStream --> Stream
    IsAirplay --> Airplay
    IsStream --> LocalFile
```

**Implementation**:
- **Stream detection**: [config.diagnostics.routes.mjs:31-33]() checks for `://` protocol separator
- **Airplay detection**: [moode-nowplaying-api.mjs:1960-1962]() exact string match
- **UPnP detection**: [moode-nowplaying-api.mjs:1964-1967]() port 8200 path pattern
- **Sticker guards**: [moode-nowplaying-api.mjs:2468-2469](), [moode-nowplaying-api.mjs:2481-2482]() prevent sticker operations on non-files

**Sources**: [moode-nowplaying-api.mjs:1956-1973](), [config.diagnostics.routes.mjs:31-33]()

---

## Error Handling and Resilience

### Command Timeout Configuration

All `mpc` invocations use timeouts to prevent hung operations:

```javascript
await execFileP('mpc', args, {
  timeout: 15000,        // 15 seconds
  maxBuffer: 16 * 1024 * 1024  // 16 MB for large libraries
});
```

### Graceful Degradation

- **Sticker failures**: Return empty string instead of throwing [moode-nowplaying-api.mjs:2471-2472]()
- **Missing metadata**: Use empty defaults instead of failing [config.diagnostics.routes.mjs:715-716]()
- **Version differences**: Detect old `mpc` versions and use fallback commands [config.diagnostics.routes.mjs:894-899]()

### ACK Error Detection

MPD protocol errors (ACK responses) are detected via `mpdHasACK`:

```javascript
const raw = await mpdQueryRaw(`sticker get song ...`);
if (!raw || mpdHasACK(raw)) return '';
```

**Sources**: [moode-nowplaying-api.mjs:2470-2472](), [config.diagnostics.routes.mjs:885-905]()

---

## Performance Optimizations

### Rating Cache Strategy

To avoid excessive sticker queries, ratings are cached in-memory with a **2.5-second TTL**. This is managed by a higher-level caching layer (not shown in these files, but referenced via `getRatingForFileCached`).

### Bulk Operations

For artist/album operations, the system:
1. Queries all matching files once via `mpc find`
2. Filters in memory (rating checks, genre exclusions)
3. Bulk-adds to queue

**Example**: [config.diagnostics.routes.mjs:838-863]() retrieves all artist tracks in two queries (artist + albumartist fields), then filters locally.

### Format String Optimization

Custom format strings reduce parsing overhead:
- Tab-delimited: `%file%\t%artist%\t%title%` [config.diagnostics.routes.mjs:997-998]()
- Single-field: `-f '%file%'` when only file paths needed [config.diagnostics.routes.mjs:802]()

**Sources**: [config.diagnostics.routes.mjs:838-868](), [config.diagnostics.routes.mjs:997-1000]()

---

## Integration with Other Subsystems

### Podcast Enrichment

When MPD reports a podcast file, the system enriches metadata from cached podcast maps:
- Detection: Path contains `/Podcasts/` or filename matches `NPR*.mp3` pattern
- Enrichment: [moode-nowplaying-api.mjs:654-739]() replaces generic metadata with episode/show info

### YouTube Proxy Hints

For YouTube proxy streams, the system stores metadata hints:
- Storage: `youtubeQueueHints` Map [moode-nowplaying-api.mjs:525-526]()
- Retrieval: `getYoutubeQueueHint(url)` [moode-nowplaying-api.mjs:548-552]()
- Usage: [config.diagnostics.routes.mjs:1085-1093]() injects title/channel into queue display

### Radio Station Metadata

Stream URLs are enriched via multiple sources:
1. **Radio queue map**: Recent playback cache [config.diagnostics.routes.mjs:84-106]()
2. **moOde catalog**: SQLite query via SSH [config.diagnostics.routes.mjs:125-160]()
3. **Logo aliases**: Manual station name mappings [config.diagnostics.routes.mjs:108-117]()

**Sources**: [moode-nowplaying-api.mjs:654-739](), [config.diagnostics.routes.mjs:1019-1024]()