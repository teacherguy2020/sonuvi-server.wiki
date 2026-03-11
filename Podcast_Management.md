# Podcast Management

# Podcast Management

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

The Podcast Management subsystem provides RSS feed subscriptions, episode downloads, metadata enrichment, and seamless integration with moOde's MPD playback. This page documents the subscription workflow, download mechanisms, local indexing, retention policies, and now-playing enrichment.

For RSS station management (radio streams), see [Radio Stations](/teacherguy2020/now-playing/4.5-radio-stations). For general library metadata and album art tools, see [Library Health System](/teacherguy2020/now-playing/4.1-library-health-system).

---

## Overview

The podcast system enables:

* **RSS subscription management**: Add/edit/remove podcast feeds via `podcasts.html`
* **Automatic episode downloads**: Fetch latest episodes with `yt-dlp` fallback for non-direct URLs
* **Metadata tagging**: Embed show/episode info via `ffmpeg` ID3v2.4 tags
* **Local indexing**: Build `pod-*.json` maps for fast episode lookup by URL or ID
* **M3U playlist generation**: Create moOde-compatible playlists via `podcast_playlist.sh`
* **Retention policies**: Nightly cron job to delete episodes older than N days
* **Now-playing enrichment**: Automatically resolve podcast metadata during playback

**Sources:**

* [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326)
* [podcasts.html1-330](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html#L1-L330)
* [config.html255-263](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L263)

---

## Architecture Overview

**Sources:**

* [moode-nowplaying-api.mjs217-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L217-L220)
* [moode-nowplaying-api.mjs520-524](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L520-L524)
* [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646)

---

## Subscription Management

### Subscription Storage

Subscriptions are stored in `data/podcast-subscriptions.json` as an array of subscription objects:

| Field | Type | Description |
| --- | --- | --- |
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

* [moode-nowplaying-api.mjs1143-1177](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1143-L1177)

### API Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/podcasts/subscriptions` | List all subscriptions |
| POST | `/podcasts/subscriptions` | Add new subscription (validates RSS) |
| POST | `/podcasts/subscriptions/:id` | Update subscription settings |
| DELETE | `/podcasts/subscriptions/:id` | Remove subscription (optionally delete files) |
| POST | `/podcasts/subscriptions/refresh` | Refresh single subscription |
| POST | `/podcasts/refresh-all` | Refresh all subscriptions with `autoDl: true` |

**Sources:**

* [moode-nowplaying-api.mjs217](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L217-L217)

### URL Normalization

Function `normUrl()` canonicalizes RSS URLs to prevent duplicate subscriptions:

1. Strip query parameters: `?utm_source=...` → removed
2. Lowercase hostname and path
3. Remove trailing slashes
4. Replace `http://` with `https://` (if feed supports HTTPS)

**Sources:**

* [moode-nowplaying-api.mjs1179-1190](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1179-L1190)

---

## Episode Download Workflow

### Download Process

**Sources:**

* [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326)
* [moode-nowplaying-api.mjs745-892](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L745-L892)
* [moode-nowplaying-api.mjs968-1111](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L968-L1111)

### Episode ID Generation

Function `shortId()` creates stable 12-character IDs:

```
stem = sha1(guid || enclosureUrl).slice(0, 12)
filename = `${stem}.mp3`
```

This ensures:

* Same episode always gets same filename (even if URL changes)
* Collision-resistant (12 hex chars = 48 bits)
* Filesystem-safe (no special characters)

**Sources:**

* [moode-nowplaying-api.mjs232-236](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L232-L236)
* [moode-nowplaying-api.mjs268-269](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L268-L269)

### Download Fallback Strategy

Function `downloadToFile()` implements retry logic with dual methods:

1. **Primary: `fetch()` + Node 18 streams**

   * Timeout: 120 seconds (configurable)
   * Follows redirects
   * User-Agent: `Mozilla/5.0 (X11; Linux x86_64) ...`
2. **Fallback: `curl` subprocess**

   * Triggered on HTTP 403/404 or AccessDenied errors
   * Useful for URLs that block `fetch()` user-agent
   * Args: `-fLsS --max-time 120 -A "Mozilla/5.0" -o out.mp3 URL`
3. **Retry logic**: 3 attempts with 750ms \* attempt backoff

**Sources:**

* [moode-nowplaying-api.mjs745-892](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L745-L892)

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
| --- | --- |
| `-map_metadata -1` | Strip all source tags (prevents junk metadata) |
| `-id3v2_version 4` | Use ID3v2.4 (supports full `YYYY-MM-DD` dates) |
| `-metadata TDRC=...` | Recording date (v2.4 frame, not v2.3 TYER) |

**Sources:**

* [moode-nowplaying-api.mjs1268-1306](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1268-L1306)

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

* [moode-nowplaying-api.mjs1308-1340](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1308-L1340)

---

## Local Index & Playlists

### Index Structure (pod-\*.json)

Each subscription generates a `pod-{safeShowName}.json` file with this schema:

**Lookup keys:**

1. **Full enclosure URL**: `https://media.example.com/ep1.mp3`
2. **Canonical URL**: Resolved redirects, stripped query
3. **ID-based keys**: `id:NPR-123456` for NPR episodes, `id:megaphone-xyz` for Megaphone

**Sources:**

* [moode-nowplaying-api.mjs968-1111](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L968-L1111)

### Index Rebuild Process

Function `rebuildPodcastLocalIndex()` performs a disk-first scan:

1. **Scan local directory**: Find all `*.mp3`, `*.m4a`, `*.aac` files
2. **Extract stems**: Get base filename without extension
3. **Optional RSS enrichment**: Fetch feed, match by GUID/URL → stem
4. **Build `itemsByUrl` map**: Create entries for all lookup keys
5. **Sort by published timestamp**: Newest first
6. **Write atomic**: Use temp file + rename for crash safety

**Sources:**

* [moode-nowplaying-api.mjs968-1111](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L968-L1111)

### M3U Playlist Generation

Function `buildLocalPlaylistForRss()` calls the shell script `podcast_playlist.sh`:

The generated `.m3u` is visible in moOde's playlist browser.

**Sources:**

* [moode-nowplaying-api.mjs331-359](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L331-L359)

---

## Retention Policies

### Nightly Cleanup Job

Route `POST /podcasts/retention/run` executes cleanup logic:

1. Read `podcast-retention.json`: `{enabled: true, days: 30}`
2. For each subscription:
   * Scan episode files
   * Check `mtime` (modification time)
   * Delete files older than `days`
3. Rebuild index after deletion
4. Regenerate playlists

### Cron Integration

The retention job is typically called via cron:

This runs at 3:00 AM daily.

**Sources:**

* Referenced in system design (not in provided file excerpts, but implied by [config.html225-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L225-L230))

---

## Now-Playing Integration

### Enrichment Flow

**Sources:**

* [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739)
* [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646)

### Candidate Key Strategy

Function `enrichPodcastNowPlaying()` generates multiple lookup keys:

**For HTTP URLs:**

1. Raw URL: `https://media.example.com/ep1.mp3?utm_source=...`
2. Raw without query: `https://media.example.com/ep1.mp3`
3. Canonical URL: Resolved redirects
4. Canonical without query
5. Megaphone ID: `id:megaphone-abc123` (if extractable)

**For local files:**

1. NPR ID: `id:NPR-123456` (if filename matches pattern)
2. Megaphone ID: `id:megaphone-xyz`

**Sources:**

* [moode-nowplaying-api.mjs671-687](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L671-L687)

### ID Extraction Patterns

**Sources:**

* [moode-nowplaying-api.mjs1192-1207](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1192-L1207)

### Podcast Detection

Function `looksUnknownArtist()` triggers enrichment when:

This ensures podcast metadata replaces MPD's default "Unknown Artist" tags.

**Sources:**

* [moode-nowplaying-api.mjs648-652](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L648-L652)

---

## Configuration

### Feature Toggle

Podcasts feature is controlled in `config.html`:

**Config path:** `now-playing.config.json`

**Sources:**

* [config.html255-263](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L263)

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PODCAST_MAP_DIR` | `data/podcast-maps/` | Directory for `pod-*.json` files |
| `PODCAST_DL_LOG` | `data/podcast-download.log` | Download attempt log (JSONL) |
| `PODCAST_ROOT` | (from config) | Root directory for episode storage |

**Sources:**

* [moode-nowplaying-api.mjs520](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L520-L520)
* [moode-nowplaying-api.mjs201-202](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L201-L202)

### Path Mapping

The system maps between three path representations:

1. **Local filesystem (API host):** `/mnt/SamsungMoode/Podcasts/ShowName/ep1.mp3`
2. **MPD path (moOde host):** `USB/SamsungMoode/Podcasts/ShowName/ep1.mp3`
3. **M3U absolute path (moOde):** `/media/SamsungMoode/Podcasts/ShowName/ep1.mp3`

Subscription objects store both `dir` (local) and `mpdPrefix` (MPD) to enable correct resolution.

**Sources:**

* [moode-nowplaying-api.mjs1143-1177](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1143-L1177)

---

## Diagnostics & Troubleshooting

### Common Issues

| Issue | Cause | Solution |
| --- | --- | --- |
| "Download failed: 403" | Host blocks user-agent | Use curl fallback (automatic) |
| "RSS parse error" | Malformed XML | Check RSS validator, report to podcast host |
| "Episode not enriching" | No match in `pod-*.json` | Rebuild index: refresh subscription |
| "Playlist empty" | `podcast_playlist.sh` not executable | `chmod +x /usr/local/bin/podcast_playlist.sh` |
| "Wrong metadata shown" | Multiple shows in same directory | Use separate directories per show |

### Manual Index Rebuild

To force a full rebuild:

This will re-scan disk, re-fetch RSS, and regenerate both `pod-*.json` and `.m3u`.

**Sources:**

* [moode-nowplaying-api.mjs217](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L217-L217)

### Download Log Analysis

The system logs all download attempts to `data/podcast-download.log` (JSONL):

Use `grep` or `jq` to analyze patterns:

**Sources:**

* [moode-nowplaying-api.mjs834-860](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L834-L860)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4.4-podcast-management
