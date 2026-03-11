# Now Playing Display

# Now Playing Display

Relevant source files

* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)

This page documents the real-time now-playing display system, covering the data polling cycle, mode detection, metadata enrichment, and UI rendering. For transport controls (play/pause/next/prev), see [Transport Controls](/teacherguy2020/now-playing/5.2-transport-controls). For the ratings system, see [Ratings & Favorites](/teacherguy2020/now-playing/5.3-ratings-and-favorites).

---

## Purpose and Scope

The now-playing display system is responsible for:

* **Polling** the backend `/now-playing` endpoint every 2 seconds
* **Detecting playback modes** (local track, radio stream, podcast, Airplay, UPnP, YouTube)
* **Enriching metadata** with podcast episode details, radio holdback, and personnel information
* **Updating the UI** with artist, title, album, progress, and album art
* **Managing art display** including static images, motion art, and background crossfades

This system runs in all UI contexts: `index.html`, `app.html`, `controller.html`, and `controller-now-playing.html`.

---

## Architecture Overview

The now-playing display operates as a **poll-render loop**:

**Sources:** [moode-nowplaying-api.mjs1-1324](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L1324) [scripts/index-ui.js450-661](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L450-L661)

---

## Data Flow: Polling Cycle

### Frontend Poll Timer

The UI starts a polling interval on load:

**Key Constants:**

| Constant | Value | Purpose |
| --- | --- | --- |
| `NOW_PLAYING_POLL_MS` | `2000` | Frontend poll interval |
| `RATING_REFRESH_MS` | `2000` | Rating sticker poll interval |
| `NEXT_UP_REFRESH_MS` | `8000` | Next-up track refresh interval |

**Sources:** [scripts/index-ui.js450-661](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L450-L661) [moode-nowplaying-api.mjs1-1324](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L1324)

---

## Backend `/now-playing` Endpoint

### Payload Structure

The `/now-playing` endpoint returns a rich JSON payload with mode-specific fields:

**Sources:** [moode-nowplaying-api.mjs1-1324](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L1324)

---

## Mode Detection

The system detects different playback modes and adjusts the UI accordingly:

### Mode Detection Logic

**Frontend Mode Application:**

The UI applies body classes based on detected modes:

| Mode | Body Class | UI Changes |
| --- | --- | --- |
| Radio | `is-radio` | Hide favorites heart, show station logo |
| Airplay | `is-airplay` | Show Airplay icon, disable ratings |
| UPnP | `is-upnp` | Show UPnP icon, disable ratings |
| Podcast | `is-podcast` | Hide favorites, show episode metadata |
| Pause | `pause` | Show pause screensaver, drift album art |
| Stream | `is-stream` | General streaming mode |

**Sources:** [scripts/index-ui.js562-607](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L562-L607) [moode-nowplaying-api.mjs1-1324](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L1324)

---

## Metadata Enrichment

### Podcast Enrichment

When a podcast track is detected, the backend enriches it with episode metadata:

**Key Functions:**

* [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739) `enrichPodcastNowPlaying()` - Main enrichment function
* [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646) `loadPodcastMaps()` - Loads cached podcast metadata
* `PODCAST_MAP_DIR` = `data/podcast-maps/` - JSON files with episode lookup tables

**Sources:** [moode-nowplaying-api.mjs654-739](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L654-L739)

---

### Radio Metadata Holdback

Radio streams often send rapid metadata changes that stabilize after a few seconds. The holdback system prevents flickering:

**Holdback Configuration:**

| Station Type | Holdback Duration | Reason |
| --- | --- | --- |
| Classical (WFMT, KUSC, BBC Radio 3) | `6000ms` (default) | Frequent composer/work updates |
| Normal stations | `1500ms` | Standard stream metadata delay |

**Key Functions:**

* [moode-nowplaying-api.mjs71-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L71-L158) `applyRadioMetadataHoldback()` - Main holdback logic
* [moode-nowplaying-api.mjs59-69](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L59-L69) `radioHoldbackPolicy()` - Determines holdback duration by station name
* `radioMetaHoldbackState` - Map storing per-station holdback state

**Environment Variables:**

**Sources:** [moode-nowplaying-api.mjs45-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L45-L158)

---

## UI Update Mechanisms

### Main Update Function

The `updateUI(data)` function is the central hub for all UI updates:

**Sources:** [scripts/index-ui.js1-2800](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1-L2800)

---

## Album Art Display

### Art Caching and Display

The system uses a multi-tier art display strategy:

**Key Variables:**

* `lastAlbumArtKey` - Tracks current art URL to prevent redundant updates
* `lastAlbumContinuityKey` - Album identity for motion art continuity
* `motionLockTrackKey` - Prevents motion art from changing mid-playback
* `bgFront` - Which background layer is currently visible ('a' or 'b')
* `bgKeyFront` - Current background art key

**Art Update Rules:**

1. **Static art updates** when `lastAlbumArtKey` changes
2. **Motion art updates** when album changes (not track changes within same album)
3. **Background crossfades** use double-buffering via `#background-a` and `#background-b`
4. **Video playback** hides static `#album-art` once motion source loads

**Sources:** [scripts/index-ui.js458-468](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L458-L468) [scripts/index-ui.js391-445](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L391-L445)

---

## Progress Tracking

### Real-Time Progress Animation

The progress bar animates smoothly between polling intervals using `requestAnimationFrame`:

**Key Variables:**

**Update Logic:**

1. **On each poll**: Update `baseElapsed` and restart timer `t0 = Date.now()`
2. **On each RAF tick**: `currentElapsed = baseElapsed + (now - t0)` (in milliseconds)
3. **Scale progress**: `scaleX = Math.min(1, currentElapsed / duration)`

**Sources:** [scripts/index-ui.js512-518](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L512-L518)

---

## Mode-Specific Display Features

### Idle Overlay

When the queue is empty and playback stops, an idle overlay displays a clock:

**Trigger Conditions:**

* `state === 'stop'`
* Queue is empty (or near end of queue)

**DOM Structure:**

* `#np-idle-overlay` - Full-screen overlay with backdrop blur
* `#np-idle-clock` - Large time display (12-hour format with AM/PM)
* Updates every 15 seconds via `setInterval`

**Sources:** [scripts/index-ui.js97-131](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L97-L131)

---

### Pause Screensaver

When playback is paused, the album art slowly drifts around the viewport to prevent burn-in:

**Trigger Conditions:**

* `state === 'pause'` for > `PAUSE_SCREENSAVER_DELAY_MS` (5000ms)
* Not disabled via `window.__DISABLE_PAUSE_SCREENSAVER__`

**Drift Logic:**

* Art repositions every `PAUSE_MOVE_INTERVAL_MS` (8000ms)
* Random position within safe bounds (`PAUSE_ART_MIN_MARGIN_PX` = 20px from edges)
* Uses CSS `translate` for smooth movement

**Sources:** [scripts/index-ui.js641-651](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L641-L651)

---

## Alexa Mode Integration

The now-playing display can show Alexa-controlled tracks instead of the live MPD queue:

**URL Parameters:**

* `?alexa=1` or `?mode=alexa` - Force Alexa mode
* `?alexa=0` or `?mode=normal` - Disable Alexa mode

**Key Variables:**

* `ALEXA_MODE_FORCED` - URL explicitly requests Alexa mode
* `ALEXA_MODE_DISABLED` - URL explicitly disables Alexa mode
* `ALEXA_MODE_AUTO` - Default behavior (enabled unless explicitly disabled)

**Sources:** [scripts/index-ui.js218-224](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L218-L224) [scripts/index-ui.js487-507](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L487-L507)

---

## Diagnostic Tools

The `/config/diagnostics/queue` endpoint provides queue inspection for debugging:

**Response Fields:**

| Field | Type | Description |
| --- | --- | --- |
| `ok` | boolean | Success flag |
| `items[]` | array | Queue tracks with metadata |
| `items[].file` | string | MPD file path or URL |
| `items[].isHead` | boolean | Currently playing track |
| `items[].position` | number | 1-based queue position |
| `items[].thumbUrl` | string | Thumbnail for YouTube tracks |
| `count` | number | Total queue length |
| `currentIndex` | number | 0-based index of playing track |

**Sources:** [src/routes/config.diagnostics.routes.mjs1-1196](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L1-L1196)

---

## Performance Optimizations

### Caching Strategy

| Cache Type | TTL | Purpose |
| --- | --- | --- |
| **Rating cache** | 2.5s | Prevents excessive MPD sticker queries |
| **Podcast maps** | 60s | Reduces file system reads for episode lookups |
| **Motion art cache** | Persistent | In-memory + localStorage for fast video lookups |
| **Radio holdback state** | Per-station | Maintains stable metadata across polls |

### Update Throttling

* **Text updates**: Only when content changes (string comparison)
* **Art updates**: Only when `lastAlbumArtKey` differs
* **Progress updates**: Smooth RAF animation (no polling overhead)
* **Rating updates**: Optimistic UI + 3.5s hold period to prevent server echo

**Sources:** [moode-nowplaying-api.mjs45-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L45-L158) [scripts/index-ui.js1-2800](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1-L2800)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/5.1-now-playing-display
