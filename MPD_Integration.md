# MPD Integration

# MPD Integration

Relevant source files

* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page documents how the now-playing backend communicates with Music Player Daemon (MPD) running on the moOde audio player. MPD is the core playback engine that manages the queue, audio output, and track metadata.

For information about rating UI and caching strategies, see [Ratings & Favorites](/teacherguy2020/now-playing/5.3-ratings-and-favorites). For queue manipulation from the UI perspective, see [Queue Management](/teacherguy2020/now-playing/3-queue-management).

---

## Integration Architecture

The backend uses **three distinct methods** to communicate with MPD, each optimized for different use cases:

1. **`mpc` command-line tool**: Queue operations, playback control, metadata queries
2. **Direct TCP protocol (`mpdQueryRaw`)**: Sticker database access (ratings persistence)
3. **moOde HTTP API**: Status queries via moOde's web endpoints

**Sources**: [moode-nowplaying-api.mjs207-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L207-L211) [src/config.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs)

---

## Environment Configuration

MPD connection parameters are read from environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MPD_HOST` | `127.0.0.1` | MPD server hostname or IP |
| `MPD_PORT` | `6600` | MPD server port |
| `MOODE_BASE_URL` | `http://10.0.0.254` | moOde HTTP API base URL |

The system assumes MPD is running on a separate host (typically the moOde player) accessible over the network.

**Sources**: [src/config.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs) [moode-nowplaying-api.mjs197-199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L199)

---

## Method 1: mpc Command-Line Tool

The `mpc` utility is the primary interface for queue and playback operations. It is invoked via `execFileP` (promisified `execFile`) with the `-h` and `-p` flags to specify the remote MPD host.

### Common mpc Invocation Pattern

### Queue Operations via mpc

**Key Routes Using mpc**:

* **Queue retrieval**: [config.diagnostics.routes.mjs996-1000](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L996-L1000) uses `mpc playlist` with custom format
* **Add track**: [config.diagnostics.routes.mjs611-618](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L611-L618) uses `mpc add`
* **Remove track**: [config.diagnostics.routes.mjs565-573](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L565-L573) uses `mpc del`
* **Move track**: [config.diagnostics.routes.mjs599-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L599-L609) uses `mpc move`
* **Clear queue**: [config.diagnostics.routes.mjs575-580](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L575-L580) uses `mpc clear`
* **Crop to current**: [config.diagnostics.routes.mjs582-587](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L582-L587) uses `mpc crop`

**Sources**: [config.diagnostics.routes.mjs991-1121](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L991-L1121) [moode-nowplaying-api.mjs30-31](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L30-L31)

---

## Method 2: Direct Protocol via mpdQueryRaw

For **sticker operations** (per-track key-value metadata), the system uses a direct TCP connection to MPD via `mpdQueryRaw`. This avoids the overhead of spawning `mpc` processes for high-frequency rating reads/writes.

### MPD Sticker Protocol

### Sticker Functions

The system provides three sticker operations:

| Function | Purpose | Returns |
| --- | --- | --- |
| `mpdStickerGetSong(file, key)` | Read sticker value | String value or `''` |
| `mpdStickerSetSong(file, key, value)` | Write sticker value | `true` on success |
| `mpdStickerDeleteSong(file, key)` | Remove sticker | `boolean` |

**Implementation**:

* **Get**: [moode-nowplaying-api.mjs2464-2473](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2464-L2473) reads via `sticker get song`
* **Set**: [moode-nowplaying-api.mjs2475-2488](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2475-L2488) writes via `sticker set song`
* **Delete**: [moode-nowplaying-api.mjs2490-2499](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2490-L2499) removes via `sticker delete song`
* **Parser**: [moode-nowplaying-api.mjs2446-2462](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2446-L2462) extracts `rating=N` from response

### Rating Persistence

The `setRatingForFile` function [moode-nowplaying-api.mjs2501-2519](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2501-L2519) implements special logic:

* **Rating 0**: Attempts `DELETE` (true unrated), falls back to `SET 0`
* **Rating 1-5**: `SET` to sticker database
* **Streams/Airplay**: Silently skipped (no file path to persist)

**Sources**: [moode-nowplaying-api.mjs2443-2519](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2443-L2519) [src/services/mpd.service.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/services/mpd.service.mjs)

---

## Method 3: moOde HTTP API Bridge

For **status queries** and **current song metadata**, the system can query moOde's HTTP API instead of parsing `mpc` output. This provides JSON-formatted responses.

### moOde API Endpoints

**Normalization Helpers**:

* **`moodeValByKey(raw, keyOrIndex)`**: [moode-nowplaying-api.mjs1975-1995](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1975-L1995) extracts field from moOde response
* **`normalizeMoodeStatus(raw)`**: [moode-nowplaying-api.mjs1997-2025](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1997-L2025) parses elapsed/duration/percent
* **`normalizeCoverUrl(coverurl)`**: [moode-nowplaying-api.mjs2027-2039](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2027-L2039) resolves relative URLs

**Sources**: [moode-nowplaying-api.mjs1512-1531](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1512-L1531) [moode-nowplaying-api.mjs1975-2039](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1975-L2039)

---

## Status and Metadata Queries

### Playback State Detection

MPD reports state as `play`, `pause`, or `stop`. The diagnostics route parses this from `mpc status`:

**Position Tracking**:

* Pattern: `#5/42` indicates position 5 of 42 tracks
* Regex: `/#(\d+)\/(\d+)/` [config.diagnostics.routes.mjs1002-1003](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L1002-L1003)

**Sources**: [config.diagnostics.routes.mjs996-1010](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L996-L1010)

### Current Track Metadata

The diagnostics route uses `mpc current` with tab-delimited format:

**Available Format Tokens**:

* `%file%`, `%artist%`, `%title%`, `%album%`, `%track%`, `%date%`
* `%genre%`, `%composer%`, `%performer%`, `%albumartist%`
* `%time%` (duration), `%position%`, `%name%` (stream title)
* `%audio%` (codec info from MPD's audio format detection)

**Sources**: [config.diagnostics.routes.mjs997-1000](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L997-L1000) [config.diagnostics.routes.mjs623-624](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L623-L624)

---

## Queue Management Operations

### Metadata Search Commands

MPD supports `find` (exact match) and `search` (substring match) with field filters:

**Album Track Retrieval**: [config.diagnostics.routes.mjs251-288](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L251-L288)

**Artist Album Discovery**: [config.diagnostics.routes.mjs294-334](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L294-L334)

**Sources**: [config.diagnostics.routes.mjs251-334](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L251-L334)

### Queue Modification Actions

**Key Actions**:

* **`addfile`**: [config.diagnostics.routes.mjs611-618](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L611-L618) appends single track
* **`remove`**: [config.diagnostics.routes.mjs565-573](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L565-L573) deletes by position (1-indexed)
* **`move`**: [config.diagnostics.routes.mjs599-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L599-L609) reorders queue
* **`clear`**: [config.diagnostics.routes.mjs575-580](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L575-L580) empties entire queue
* **`crop`**: [config.diagnostics.routes.mjs582-587](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L582-L587) removes all except current
* **`addalbum`**: [config.diagnostics.routes.mjs791-822](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L791-L822) bulk-adds album tracks
* **`addartistshuffle`**: [config.diagnostics.routes.mjs824-868](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L824-L868) adds artist tracks with rating filter

**Position Indexing**: MPD uses **1-based** positions. Position `1` is the first track.

**Sources**: [config.diagnostics.routes.mjs487-928](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L487-L928)

---

## Playback Control Commands

### Transport Controls

| Action | mpc Command | Implementation |
| --- | --- | --- |
| Play | `mpc play` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Pause | `mpc pause` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Toggle | `mpc toggle` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Stop | `mpc stop` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Next | `mpc next` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Previous | `mpc prev` | [config.diagnostics.routes.mjs921-924](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L921-L924) |
| Play Position | `mpc play N` | [config.diagnostics.routes.mjs589-597](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L589-L597) |

### Mode Toggles

**Shuffle (Random Mode)**: [config.diagnostics.routes.mjs494-538](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L494-L538)

**Special Alexa Continuity Logic**: When turning shuffle OFF while Alexa mode is active, the system primes MPD's current position to the remembered "removed position" without starting playback:

This allows seamless return to the user's place after Alexa interruption.

**Repeat Mode**: [config.diagnostics.routes.mjs541-550](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L541-L550)
**Consume Mode**: [config.diagnostics.routes.mjs552-563](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L552-L563)

**Sources**: [config.diagnostics.routes.mjs487-563](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L487-L563)

### Seek Operations

**Relative Seek**: [config.diagnostics.routes.mjs885-905](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L885-L905)

* Tries `seekcur` (newer mpc versions)
* Falls back to `seek` if command not recognized
* Clamped to ±600 seconds

**Percentage Seek**: [config.diagnostics.routes.mjs907-917](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L907-L917)

* Uses `seek N%` syntax
* Clamped to 0-100%

**Sources**: [config.diagnostics.routes.mjs885-917](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L885-L917)

---

## Playlist Operations

### Saving Queue as Playlist

The diagnostics route implements atomic playlist save with collage generation:

**Key Features**:

1. **YouTube manifest preservation**: [config.diagnostics.routes.mjs393-415](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L393-L415) rewrites `.m3u` to use durable `youtube.com` URLs instead of ephemeral proxy URLs
2. **Sidecar JSON**: [config.diagnostics.routes.mjs417-430](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L417-L430) saves track metadata for later reconstruction
3. **Collage generation**: [config.diagnostics.routes.mjs432-474](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L432-L474) creates playlist cover art

**Sources**: [config.diagnostics.routes.mjs337-485](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L337-L485)

---

## Stream and File Detection

The system distinguishes between local files, radio streams, and special sources:

**Implementation**:

* **Stream detection**: [config.diagnostics.routes.mjs31-33](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L31-L33) checks for `://` protocol separator
* **Airplay detection**: [moode-nowplaying-api.mjs1960-1962](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1960-L1962) exact string match
* **UPnP detection**: [moode-nowplaying-api.mjs1964-1967](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1964-L1967) port 8200 path pattern
* **Sticker guards**: [moode-nowplaying-api.mjs2468-2469](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2468-L2469) [moode-nowplaying-api.mjs2481-2482](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2481-L2482) prevent sticker operations on non-files

**Sources**: [moode-nowplaying-api.mjs1956-1973](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1956-L1973) [config.diagnostics.routes.mjs31-33](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L31-L33)

---

## Error Handling and Resilience

### Command Timeout Configuration

All `mpc` invocations use timeouts to prevent hung operations:

### Graceful Degradation

* **Sticker failures**: Return empty string instead of throwing [moode-nowplaying-api.mjs2471-2472](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2471-L2472)
* **Missing metadata**: Use empty defaults instead of failing [config.diagnostics.routes.mjs715-716](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L715-L716)
* **Version differences**: Detect old `mpc` versions and use fallback commands [config.diagnostics.routes.mjs894-899](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L894-L899)

### ACK Error Detection

MPD protocol errors (ACK responses) are detected via `mpdHasACK`:

**Sources**: [moode-nowplaying-api.mjs2470-2472](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2470-L2472) [config.diagnostics.routes.mjs885-905](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L885-L905)

---

## Performance Optimizations

### Rating Cache Strategy

To avoid excessive sticker queries, ratings are cached in-memory with a **2.5-second TTL**. This is managed by a higher-level caching layer (not shown in these files, but referenced via `getRatingForFileCached`).

### Bulk Operations

For artist/album operations, the system:

1. Queries all matching files once via `mpc find`
2. Filters in memory (rating checks, genre exclusions)
3. Bulk-adds to queue

**Example**: [config.diagnostics.routes.mjs838-863](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L838-L863) retrieves all artist tracks in two queries (artist + albumartist fields), then filters locally.

### Format String Optimization

Custom format strings reduce parsing overhead:

* Tab-delimited: `%file%\t%artist%\t%title%` [config.diagnostics.routes.mjs997-998](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L997-L998)
* Single-field: `-f '%file%'` when only file paths needed [config.diagnostics.routes.mjs802](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L802-L802)

**Sources**: [config.diagnostics.routes.mjs838-868](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L838-L868) [config.diagnostics.routes.mjs997-1000](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L997-L1000)

---

## Integration with Other Subsystems

### Podcast Enrichment

When MPD reports a podcast file, the system enriches metadata from cached podcast maps:

* Detection: Path contains `/Podcasts/` or filename matches `NPR*.mp3` pattern
* Enrichment: [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) replaces generic metadata with episode/show info

### YouTube Proxy Hints

For YouTube proxy streams, the system stores metadata hints:

* Storage: `youtubeQueueHints` Map [moode-nowplaying-api.mjs525-526](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L525-L526)
* Retrieval: `getYoutubeQueueHint(url)` [moode-nowplaying-api.mjs548-552](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L548-L552)
* Usage: [config.diagnostics.routes.mjs1085-1093](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L1085-L1093) injects title/channel into queue display

### Radio Station Metadata

Stream URLs are enriched via multiple sources:

1. **Radio queue map**: Recent playback cache [config.diagnostics.routes.mjs84-106](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L84-L106)
2. **moOde catalog**: SQLite query via SSH [config.diagnostics.routes.mjs125-160](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L125-L160)
3. **Logo aliases**: Manual station name mappings [config.diagnostics.routes.mjs108-117](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L108-L117)

**Sources**: [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) [config.diagnostics.routes.mjs1019-1024](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.diagnostics.routes.mjs#L1019-L1024)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/8.2-mpd-integration
