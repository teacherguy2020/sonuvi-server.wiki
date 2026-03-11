# API Endpoints Reference

# API Endpoints Reference

Relevant source files

* [diagnostics.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [scripts/diagnostics.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page provides a comprehensive reference for all RESTful API endpoints exposed by the now-playing backend server. Each endpoint is documented with its HTTP method, path, request parameters, response format, and authentication requirements.

For information about the overall API architecture and design patterns, see [API Architecture](/teacherguy2020/now-playing/8.1-api-architecture). For details on MPD integration patterns, see [MPD Integration](/teacherguy2020/now-playing/8.2-mpd-integration).

---

## Overview

The now-playing API server runs on **port 3101** and exposes over 90 RESTful endpoints organized into functional groups. Most endpoints require authentication via the `x-track-key` header, which contains the shared secret configured in `now-playing.config.json`.

**Base URL Format:**

```
http://<server-host>:3101/<endpoint-path>
```

**Common Response Pattern:**

Sources: [moode-nowplaying-api.mjs1-20](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L20) [src/routes/config.diagnostics.routes.mjs199-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L240)

---

## Authentication

### Track Key Header

Most endpoints require the `x-track-key` header for authentication. This is a shared secret string configured in the runtime configuration.

**Header Format:**

```
x-track-key: <your-configured-track-key>
```

**Endpoints Without Authentication:**

* `/peppy/vumeter` (GET) - VU meter data polling
* `/peppy/vumeter` (PUT) - VU meter data submission from PeppyMeter

**Validation Function:**
The `requireTrackKey()` function is used throughout route handlers to enforce authentication.

Sources: [moode-nowplaying-api.mjs197-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L205) [src/routes/config.diagnostics.routes.mjs244](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L244-L244)

---

## Endpoint Categories

Sources: [scripts/diagnostics.js8-96](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L8-L96) [src/routes/config.diagnostics.routes.mjs199-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L240)

---

## Core Playback Endpoints

### GET /now-playing

Returns the current playback state, track metadata, and enriched information from various sources.

**Authentication:** Required

**Response Fields:**

| Field | Type | Description |
| --- | --- | --- |
| `state` | string | `"play"`, `"pause"`, or `"stop"` |
| `file` | string | MPD file path or stream URL |
| `artist` | string | Track artist (enriched for podcasts/radio) |
| `title` | string | Track title |
| `album` | string | Album name or podcast show |
| `elapsed` | number | Elapsed seconds |
| `duration` | number | Total duration in seconds |
| `rating` | number | 0-5 star rating (if enabled) |
| `albumArtUrl` | string | URL to album art |
| `mode` | string | `"airplay"`, `"radio"`, `"podcast"`, or `"library"` |
| `podcast` | boolean | True if track is a podcast episode |
| `holdback` | object | Radio metadata holdback state |

**Mode Detection Logic:**

**Enrichment Pipeline:**

1. Fetch MPD status and current song metadata
2. Apply radio metadata holdback (see [moode-nowplaying-api.mjs71-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L71-L158))
3. Enrich podcast metadata from local maps (see [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739))
4. Fetch rating from sticker cache
5. Resolve album art URLs

Sources: [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) [moode-nowplaying-api.mjs71-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L71-L158)

### GET /next-up

Returns metadata for the next track in the queue.

**Authentication:** Required

**Response Fields:**

| Field | Type | Description |
| --- | --- | --- |
| `ok` | boolean | Success indicator |
| `artist` | string | Next track artist |
| `title` | string | Next track title |
| `album` | string | Next track album |
| `file` | string | MPD file path |

Sources: [scripts/diagnostics.js68](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L68-L68)

### GET /track

Alexa-compatible endpoint that returns current track state. Only available when `ENABLE_ALEXA=0` in environment.

**Authentication:** Required

**Response:** Same format as `/now-playing` but optimized for Alexa skill consumption.

Sources: [moode-nowplaying-api.mjs13-15](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L13-L15)

---

## Art Endpoints

### GET /art/current\_640.jpg

Returns 640x640 JPEG of current track's album art.

**Authentication:** None required

**Response:** JPEG image binary

**Processing Pipeline:**

**Cache Key Generation:**
The cache key is a SHA-1 hash derived from artist, album, and file path to ensure uniqueness while allowing cache hits across identical albums.

Sources: [moode-nowplaying-api.mjs374-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L374-L385)

### GET /art/current\_bg\_640\_blur.jpg

Returns a blurred background version of the current album art (640x640).

**Authentication:** None required

**Response:** JPEG image binary

**Processing:** Applies Gaussian blur (sigma 30) and darkens the image for use as a background element in UI displays.

Sources: [moode-nowplaying-api.mjs383-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L383-L385)

### GET /art/track\_640.jpg

Returns album art for a specific file.

**Authentication:** None required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | string | Yes | MPD file path |

**Response:** JPEG image binary

Sources: [scripts/diagnostics.js14](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L14-L14)

### GET /art/radio-logo.jpg

Returns station logo for radio streams.

**Authentication:** None required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | No\* | Station name |
| `file` | string | No\* | Stream URL |

\*At least one parameter required

**Lookup Strategy:**

Sources: [src/routes/config.diagnostics.routes.mjs930-989](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L930-L989)

---

## Rating Endpoints

### GET /rating

Get rating for a specific file.

**Authentication:** Required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | string | Yes | MPD file path |

**Response:**

Sources: [scripts/diagnostics.js91](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L91-L91)

### POST /rating

Set rating for a specific file.

**Authentication:** Required

**Request Body:**

**Response:**

**Implementation:** Uses MPD sticker database with 2.5-second in-memory cache to prevent excessive sticker queries.

Sources: [scripts/diagnostics.js92](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L92-L92)

### GET /rating/current

Get rating for the currently playing track.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js93](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L93-L93)

### POST /rating/current

Set rating for the currently playing track.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js94](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L94-L94)

---

## Queue Management Endpoints

### POST /queue/advance

Skip forward N tracks in the queue.

**Authentication:** Required

**Request Body:**

**Response:**

Sources: [scripts/diagnostics.js89](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L89-L89)

### POST /queue/mix

Shuffle and mix the queue to a target size.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js90](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L90-L90)

---

## Diagnostic Endpoints

### GET /config/diagnostics/endpoints

Returns the complete catalog of available endpoints.

**Authentication:** Required

**Response:**

This endpoint is used by `diagnostics.html` to populate its endpoint selector.

Sources: [src/routes/config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L249) [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185)

### GET /config/diagnostics/queue

Returns the complete MPD queue with enriched metadata, ratings, and thumbnail URLs.

**Authentication:** Required

**Response:**

**Enrichment Details:**

Sources: [src/routes/config.diagnostics.routes.mjs991-1122](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L991-L1122)

### POST /config/diagnostics/playback

Execute playback control commands.

**Authentication:** Required

**Request Body:**

**Action-Specific Parameters:**

| Action | Additional Fields | Description |
| --- | --- | --- |
| `remove` | `position: number` | Remove track at position |
| `playpos` | `position: number` | Play track at position |
| `move` | `fromPosition: number` `toPosition: number` | Reorder queue |
| `rate` | `file: string` `rating: number` | Set track rating |
| `seekrel` | `seconds: number` | Seek relative (-600 to +600) |
| `seekpct` | `percent: number` | Seek to percentage (0-100) |
| `addfile` | `file: string` | Add file to queue |
| `playfile` | `file: string` | Add file and play it next |
| `addalbum` | `album: string` `artist?: string` `mode: "append"|"crop"|"replace"` | Add entire album |
| `addartistshuffle` | `artist: string` `mode: "append"|"crop"|"replace"` `minRating: number` `excludeGenre?: string` | Add artist tracks shuffled with rating filter |
| `trackmeta` | `file: string` | Get extended metadata via ffprobe |

**Special Logic - Shuffle Action:**

When `action: "shuffle"` is sent with `randomOn` currently true, the system turns random OFF and attempts to restore playback position from the Alexa "was-playing" anchor if Alexa mode is active. This prevents position loss during voice control sessions.

Sources: [src/routes/config.diagnostics.routes.mjs487-928](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L928)

### GET /config/diagnostics/album-tracks

Get all tracks for a specific album.

**Authentication:** Required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `album` | string | Yes | Album name |
| `artist` | string | No | Artist name (for disambiguation) |

**Response:**

Sources: [src/routes/config.diagnostics.routes.mjs251-292](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L251-L292)

### GET /config/diagnostics/artist-albums

Get all albums for a specific artist.

**Authentication:** Required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `artist` | string | Yes | Artist name |

**Response:**

Sources: [src/routes/config.diagnostics.routes.mjs294-335](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L294-L335)

### POST /config/diagnostics/queue/save-playlist

Save the current queue as a playlist with optional collage cover generation.

**Authentication:** Required

**Request Body:**

**Response:**

**Special Handling for YouTube Playlists:**

The YouTube manifest allows playlists to be reloaded later without stream URL expiration issues, since YouTube proxy URLs expire but webpage URLs remain valid.

Sources: [src/routes/config.diagnostics.routes.mjs337-485](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L337-L485)

---

## Runtime Configuration Endpoints

### GET /config/runtime

Get the complete runtime configuration.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js56](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L56-L56) [scripts/diagnostics.js301-344](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L301-L344)

### POST /config/runtime

Update runtime configuration.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js57](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L57-L57)

### POST /config/runtime/check-env

Verify SSH connectivity and path accessibility.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js59](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L59-L59)

### POST /config/restart-api

Restart the API server via PM2.

**Authentication:** Required

**Request Body:** `{}`

**Implementation:** Executes `pm2 restart api` command.

Sources: [scripts/diagnostics.js54](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L54-L54)

### POST /config/restart-services

Restart dependent services (mpdscribble, peppymeter).

**Authentication:** Required

**Request Body:** `{}`

Sources: [scripts/diagnostics.js55](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L55-L55)

---

## Queue Wizard Endpoints

### GET /config/queue-wizard/options

Get available genres, artists, and albums for filtering.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js40](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L40-L40)

### GET /config/queue-wizard/playlists

Get list of available playlists.

**Authentication:** Required

**Response:**

The `hasManifest` flag indicates if a `.youtube.json` sidecar exists for the playlist.

Sources: [scripts/diagnostics.js42](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L42-L42)

### POST /config/queue-wizard/preview

Generate a preview of tracks matching filter criteria.

**Authentication:** Required

**Request Body:**

**Response:**

Sources: [scripts/diagnostics.js43](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L43-L43)

### POST /config/queue-wizard/apply

Apply the preview to the live queue.

**Authentication:** Required

**Request Body:**

**Mode Behaviors:**

| Mode | Behavior |
| --- | --- |
| `append` | Add tracks to end of queue |
| `replace` | Clear queue, add tracks |
| `crop` | Remove all but current track, then add |

If `playlistName` is provided, the queue is also saved as a named playlist.

Sources: [scripts/diagnostics.js37](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L37-L37)

### POST /config/queue-wizard/vibe-start

Start an AI-powered vibe generation job using the currently playing track as seed.

**Authentication:** Required

**Request Body:**

**Response:**

**Implementation:** Queries Last.fm for similar tracks, filters by rating, and builds a queue asynchronously.

Sources: [scripts/diagnostics.js47](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L47-L47)

### POST /config/queue-wizard/vibe-seed-start

Start a vibe generation job with explicit seed track.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js48](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L48-L48)

### GET /config/queue-wizard/vibe-status/:jobId

Poll the status of a vibe generation job.

**Authentication:** Required

**Response (In Progress):**

**Response (Complete):**

Sources: [scripts/diagnostics.js49](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L49-L49)

### POST /config/queue-wizard/vibe-cancel/:jobId

Cancel a running vibe job.

**Authentication:** Required

**Request Body:** `{}`

Sources: [scripts/diagnostics.js44](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L44-L44)

### POST /config/queue-wizard/collage-preview

Generate a 4-up grid preview image from album art.

**Authentication:** Required

**Request Body:**

**Response:** JPEG image binary (2x2 grid)

Sources: [scripts/diagnostics.js38](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L38-L38)

---

## Library Health Endpoints

### GET /config/library-health

Get library statistics and health metrics.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js23](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L23-L23)

### GET /config/library-health/missing-artwork

Get list of albums with missing artwork.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js34](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L34-L34)

### GET /config/library-health/albums

Get paginated list of all albums with metadata.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js31](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L31-L31)

### GET /config/library-health/album-tracks

Get tracks for a specific album folder.

**Authentication:** Required

**Query Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folder` | string | Yes | Album folder path |

Sources: [scripts/diagnostics.js30](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L30-L30)

### POST /config/library-health/album-genre

Set genre for an entire album.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js27](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L27-L27) [scripts/diagnostics.js30](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L30-L30)

### POST /config/library-health/rating-batch

Set rating for multiple tracks.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js35](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L35-L35)

### POST /config/library-health/genre-batch

Set genre for multiple tracks.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js32](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L32-L32)

---

## Podcast Endpoints

### GET /podcasts/list

Get all podcast subscriptions.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js79](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L79-L79)

### POST /podcasts/subscribe

Subscribe to a new podcast feed.

**Authentication:** Required

**Request Body:**

**Process:**

Sources: [scripts/diagnostics.js86](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L86-L86)

### POST /podcasts/download-latest

Download N newest episodes for a subscription.

**Authentication:** Required

**Request Body:**

**Response:**

Sources: [moode-nowplaying-api.mjs222-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L222-L326) [scripts/diagnostics.js74](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L74-L74)

### POST /podcasts/episodes/list

Get episodes for a subscription.

**Authentication:** Required

**Request Body:**

**Response:**

Sources: [scripts/diagnostics.js77](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L77-L77)

### POST /podcasts/download-one

Download a specific episode by GUID.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js75](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L75-L75)

### POST /podcasts/episodes/delete

Delete a downloaded episode.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js76](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L76-L76)

### POST /podcasts/cleanup-older-than

Delete episodes older than N days.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js73](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L73-L73)

### POST /podcasts/nightly-retention

Configure automatic retention policy.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js80](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L80-L80)

### GET /podcasts/nightly-status

Get current retention policy status.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js81](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L81-L81)

---

## PeppyMeter Integration

### PUT /peppy/vumeter

Submit VU meter data from PeppyMeter or external analyzers.

**Authentication:** None required

**Request Body (JSON or Query Parameters):**

**Alternate Field Names Accepted:**

| Primary | Alternates |
| --- | --- |
| `spectrum` | `fft`, `bands`, `bins`, `values`, `spectrumBins`, `spectrumData` |

**Dual-Channel Format:**

The endpoint automatically averages dual-channel arrays into a mono spectrum.

**Value Normalization:**
All values are clamped to 0-100 range.

Sources: [moode-nowplaying-api.mjs423-484](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L423-L484)

### GET /peppy/vumeter

Poll current VU meter data.

**Authentication:** None required

**Response:**

The `fresh` flag is true if data is less than 4 seconds old.

Sources: [moode-nowplaying-api.mjs486-490](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L486-L490)

---

## Ratings Sticker Management

### GET /config/ratings/sticker-status

Get MPD sticker database status.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js53](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L53-L53)

### GET /config/ratings/sticker-backups

List available sticker database backups.

**Authentication:** Required

**Response:**

Sources: [scripts/diagnostics.js51](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L51-L51)

### POST /config/ratings/sticker-backup

Create a backup of the sticker database.

**Authentication:** Required

**Request Body:** `{}`

**Response:**

Sources: [scripts/diagnostics.js50](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L50-L50)

### POST /config/ratings/sticker-restore

Restore from a backup.

**Authentication:** Required

**Request Body:**

Sources: [scripts/diagnostics.js52](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L52-L52)

---

## Endpoint Testing with diagnostics.html

The system provides a built-in diagnostics interface at `http://<host>:8101/diagnostics.html` that enables interactive endpoint testing.

**Key Features:**

**Persistent State:**

The diagnostics interface persists the following in `localStorage`:

* Last selected endpoint (`diagnostics:lastEndpoint:v1`)
* Favorite endpoints (`diagnostics:favorites:v1`)
* Filter text (`diagnostics:endpointFilter:v1`)
* Request state overrides (`diagnostics:requestState:v1`)
* Collapsed card states (`diagnostics:*CardCollapsed:v1`)

**Endpoint Catalog Hydration:**

Sources: [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185) [scripts/diagnostics.js479-547](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L479-L547)

---

## Response Format Standards

### Success Response

### Error Response

### HTTP Status Codes

| Code | Usage |
| --- | --- |
| 200 | Success |
| 400 | Bad request (missing/invalid parameters) |
| 403 | Forbidden (ratings disabled, feature gated) |
| 404 | Not found (art, logo, file) |
| 500 | Internal server error |
| 501 | Not implemented (dependency not wired) |

Sources: [src/routes/config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L249) [src/routes/config.diagnostics.routes.mjs991-1122](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L991-L1122)

---

## Endpoint Organization by Route File

**Route Registration Pattern:**

All routes are registered in [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) using dedicated registration functions:

Each registration function receives the Express `app` instance and a `deps` object containing shared dependencies like `requireTrackKey`, `getRatingForFile`, `setRatingForFile`, etc.

Sources: [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) [src/routes/config.diagnostics.routes.mjs170](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L170)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/8.5-api-endpoints-reference
