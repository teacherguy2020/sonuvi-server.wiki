# Podcast Backend

# Podcast Backend

Relevant source files

* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

The podcast backend provides complete RSS-based podcast subscription management, including feed parsing, episode downloads, local indexing, metadata enrichment, and moOde integration. It enables the now-playing system to display rich podcast metadata even when MPD only reports a file path or HTTP stream URL.

For podcast UI and subscription management, see [Podcast Management](/teacherguy2020/now-playing/4.4-podcast-management). For general media library operations, see [Media Library](/teacherguy2020/now-playing/4-media-library).

---

## Architecture Overview

The podcast backend implements a subscription-based model where each show has a dedicated directory on disk. Episodes are downloaded with embedded metadata, and lookup maps enable fast enrichment of now-playing data without querying MPD stickers.

**Diagram: Podcast Backend Data Flow**

**Sources:** [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326) [moode-nowplaying-api.mjs516-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L516-L646) [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) [moode-nowplaying-api.mjs968-1122](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L968-L1122)

---

## RSS Feed Parsing

The `fetchPodcastRSS` function parses podcast RSS feeds using the `fast-xml-parser` library and extracts both show-level and episode-level metadata.

### Feed Structure

| Field | Source | Usage |
| --- | --- | --- |
| `title` | `channel.title` | Show name |
| `imageUrl` | `channel["itunes:image"]["@_href"]` or `channel.image.url` | Show artwork (cover.jpg) |
| `items[].title` | `item.title` | Episode title |
| `items[].enclosure` | `item.enclosure["@_url"]` | Download URL |
| `items[].guid` | `item.guid` | Stable episode ID |
| `items[].episodeImageUrl` | `item["itunes:image"]["@_href"]` | Episode-specific artwork |
| `items[].date` | `item.pubDate` | Publication date |

### Show vs Episode Artwork

The feed parser distinguishes between show-level artwork (used for `cover.jpg`) and episode-level artwork (preferred for embedding):

This separation ensures that `cover.jpg` remains stable while individual episodes can have unique embedded art.

**Sources:** [moode-nowplowing-api.mjs1312-1371](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplowing-api.mjs#L1312-L1371)

---

## Episode Download Pipeline

### Download Workflow

**Diagram: Episode Download Sequence**

**Sources:** [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326) [moode-nowplaying-api.mjs1252-1287](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1252-L1287)

### Download Function

The `downloadWithFetch` function handles HTTP downloads with manual redirect following to preserve headers across redirects (critical for signed URLs):

* **Manual redirect handling:** Uses `redirect: 'manual'` and follows `Location` headers manually
* **Header persistence:** Re-sends `User-Agent` and `Range: bytes=0-` on each redirect hop
* **Retry logic:** Configurable retries (default 3) with exponential backoff
* **Streaming:** Uses Node.js streams to avoid loading entire file in memory

**Sources:** [moode-nowplaying-api.mjs1226-1250](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1226-L1250) [moode-nowplaying-api.mjs1252-1287](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1252-L1287)

### Audio Tagging

The `tagAudioFileWithFfmpeg` function embeds ID3 tags using ffmpeg's `-c copy` mode (no re-encoding):

| Tag | Metadata Field | Purpose |
| --- | --- | --- |
| `title` | Episode title | Display name |
| `artist` | Show title | Show name |
| `album` | Show title | Show name (duplicate for compatibility) |
| `date` | Publication date (YYYY-MM-DD) | Sorting and display |
| `genre` | `"Podcast"` | Category filtering |
| `comment` | Enclosure URL | Source tracking |

**Sources:** [moode-nowplaying-api.mjs1568-1594](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1568-L1594)

---

## Local Index & Lookup Maps

### Index Rebuild Process

The `rebuildPodcastLocalIndex` function is the **single writer** for pod-*.json and pod-*.m3u files. It scans the filesystem and builds lookup maps that enable fast now-playing enrichment without querying MPD.

**Diagram: Index Rebuild Flow**

**Sources:** [moode-nowplaying-api.mjs968-1122](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L968-L1122)

### Lookup Map Structure

The pod-\*.json files use a flat `itemsByUrl` object with multiple keys per episode:

The `id:` prefix creates a stable key that works for both local files and HTTP streams.

**Sources:** [moode-nowplaying-api.mjs1089-1108](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1089-L1108)

### Map Loading & Caching

The `loadPodcastMaps` function loads all pod-\*.json files from `PODCAST_MAP_DIR` with a 60-second in-memory cache:

**Sources:** [moode-nowplaying-api.mjs522-523](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L522-L523) [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646)

---

## Now-Playing Enrichment

The `enrichPodcastNowPlaying` function enhances now-playing payloads with podcast metadata when MPD reports minimal information (e.g., just a file path or HTTP URL).

### Enrichment Strategy

**Diagram: Enrichment Lookup Flow**

**Sources:** [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739)

### URL Canonicalization

The `canonicalizePodcastUrl` function normalizes Megaphone CDN URLs to stable keys:

| Input Pattern | Output |
| --- | --- |
| `https://dcs.megaphone.fm/NPR123.mp3` | `https://traffic.megaphone.fm/NPR123.mp3` |
| `https://...redirect.../dcs.megaphone.fm/NPR123.mp3` | `https://traffic.megaphone.fm/NPR123.mp3` |
| `https://any-host/megaphone.fm/NPR456.mp3` | `https://traffic.megaphone.fm/NPR456.mp3` |

This ensures that episodes referenced via different CDN hosts or redirect chains map to the same canonical key.

**Sources:** [moode-nowplaying-api.mjs1373-1407](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1373-L1407)

### ID Extraction

The `extractMegaphoneId` and `extractNprId` functions extract stable IDs from file paths or URLs:

These IDs provide a bridge between HTTP streams (which resolve through redirects) and local files (which are named after the original episode ID).

**Sources:** [moode-nowplaying-api.mjs2353-2373](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2353-L2373)

---

## Subscription Management

### Subscription Data Structure

Subscriptions are stored in a JSON file with the following schema:

| Field | Purpose |
| --- | --- |
| `rss` | Feed URL (unique identifier) |
| `title` | Show name |
| `dir` | Local filesystem path (Pi4 view) |
| `mpdPrefix` | MPD library path (moOde view) |
| `limit` | Max episodes to keep |
| `imageUrl` | Show artwork URL |
| `mapJson` | Lookup map output path |
| `outM3u` | Playlist output path |

**Sources:** [moode-nowplaying-api.mjs222-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L230)

### Synchronization Workflow

The `syncSubscriptionInitial` function orchestrates a complete sync:

This single entry point ensures consistent state across all three layers (disk, maps, moOde playlists).

**Sources:** [moode-nowplaying-api.mjs1139-1162](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1139-L1162)

---

## Integration with moOde

### Playlist Generation

The `buildLocalPlaylistForRss` function calls an SSH script on the moOde host to generate a properly-formatted M3U playlist:

The script:

1. Scans `showDir` for audio files
2. Writes `/var/lib/mpd/playlists/{plName}.m3u`
3. Sets ownership to `root:audio` with mode `644`
4. Triggers MPD database update if needed

**Sources:** [moode-nowplaying-api.mjs331-359](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L331-L359)

### Cover Art Push

The `pushPlaylistCoverToMoode` function copies show artwork to moOde's playlist cover cache:

This makes the show artwork available in moOde's playlist browser UI.

**Sources:** [moode-nowplaying-api.mjs1199-1224](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1199-L1224)

### Path Translation

Since the now-playing API runs on a separate Pi4 that mounts moOde's storage via Samba, paths must be translated:

| Pi4 View | moOde View |
| --- | --- |
| `/mnt/SamsungMoode/Podcasts/Show/` | `/media/SamsungMoode/Podcasts/Show/` |
| Used for file operations | Used in SSH commands |

The `moodePathFromPi4Mount` function performs this translation:

**Sources:** [moode-nowplaying-api.mjs1189-1192](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1189-L1192)

---

## API Routes

The podcast routes are registered in separate modules and provide subscription management, episode control, and refresh operations:

| Route Module | Purpose |
| --- | --- |
| `podcasts-subscriptions.routes.mjs` | Add/remove/list subscriptions |
| `podcasts-refresh.routes.mjs` | Trigger RSS refresh and downloads |
| `podcasts-episodes.routes.mjs` | List local episodes, check status |
| `podcasts-download.routes.mjs` | Manual episode download triggers |

These routes are registered in the main API file:

For complete endpoint documentation, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference).

**Sources:** [moode-nowplaying-api.mjs217-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L217-L220)

---

## Configuration

### Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `PODCAST_DL_LOG` | `${TRACK_CACHE_DIR}/podcast-downloads.jsonl` | Download attempt log |
| `PODCAST_MAP_DIR` | `${TRACK_CACHE_DIR}/maps` | Lookup map storage |
| `PODCAST_ROOT` | `/mnt/SamsungMoode/Podcasts` | Base directory for shows |

### Directory Structure

```
/mnt/SamsungMoode/Podcasts/
├── ShowName1/
│   ├── cover.jpg           # Show artwork
│   ├── NPR1234567890.mp3   # Episode files
│   └── NPR9876543210.mp3
└── ShowName2/
    ├── cover.jpg
    └── ...

data/podcast-maps/
├── pod-ShowName1.json      # Lookup map
├── pod-ShowName1.m3u       # Local playlist
├── pod-ShowName2.json
└── pod-ShowName2.m3u
```

**Sources:** [moode-nowplaying-api.mjs520-521](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L520-L521)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/8.4-podcast-backend
