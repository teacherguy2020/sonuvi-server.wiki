# Radio Stations

# Radio Stations

Relevant source files

* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

## Purpose and Scope

This document covers the radio station management system in the now-playing codebase, including:

* The **radio.html** interface for browsing and adding stations
* Integration with **Radio Browser** global directory
* **Favorites management** with heart icons and quick-access drawer
* **Metadata holdback system** for stabilizing rapidly-changing stream metadata
* Station logo resolution and caching
* Integration with the moOde radio catalog

For information about how radio streams are displayed during playback, see [Now Playing Display](/teacherguy2020/now-playing/5.1-now-playing-display). For podcast management (which shares similar UI patterns), see [Podcast Management](/teacherguy2020/now-playing/4.4-podcast-management).

---

## Radio Stations Interface Overview

The radio stations system provides two primary interfaces for station management:

1. **Radio.html** - A full-featured station browser and manager
2. **Hero Favorites Drawer** - A quick-access side panel for favorite stations

The radio.html page supports three main workflows:

| Workflow | Description | Primary Use Case |
| --- | --- | --- |
| **Global Directory Search** | Browse Radio Browser API with filters | Discovering new stations worldwide |
| **Manual Stream Addition** | Add custom stream URLs with optional metadata | Adding unlisted or private streams |
| **Catalog Management** | Filter and organize moOde's existing stations | Managing your station library |

Sources: [radio.html1-202](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L1-L202)

---

## Radio Browser Integration

The system integrates with the Radio Browser API (api.radio-browser.info) to provide access to a global directory of internet radio stations.

### Search and Filter Parameters

Sources: [radio.html140-147](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L140-L147)

### Manual Stream Addition

The interface also supports adding arbitrary stream URLs with automatic or manual metadata:

Sources: [radio.html149-161](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L149-L161)

---

## Station Display and Clustering

Stations are displayed in collapsible clusters organized by genre or station group. Each cluster supports expand/collapse functionality for better organization.

### Station Card Structure

The station card UI includes visual feedback for active stations and loading states:

| CSS Class | Purpose | Visual Effect |
| --- | --- | --- |
| `.stationCard.isActive` | Currently playing station | Green border with glow |
| `.stationAction.isOn` | Active action button | Green color with shadow |
| `.stationAction .spin` | Loading indicator | Rotating spinner icon |
| `.heartBtn.on` | Favorited station | Red heart color (#ef4444) |

Sources: [radio.html70-101](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L70-L101)

---

## Metadata Holdback System

Radio streams often broadcast rapidly-changing metadata (especially classical stations with movement-by-movement updates). The holdback system prevents metadata thrashing by stabilizing updates.

### Holdback Architecture

### Holdback Policy Implementation

The system applies different holdback durations based on station type:

Sources: [moode-nowplaying-api.mjs59-69](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L59-L69)

### Holdback State Machine

The holdback system maintains per-station state in `radioMetaHoldbackState` Map:

| State Field | Type | Purpose |
| --- | --- | --- |
| `stableSig` | string | Lowercase signature of stable metadata |
| `stable` | object | Current stable metadata with timestamp |
| `pendingSig` | string | Signature of pending (unconfirmed) metadata |
| `pending` | object | Pending metadata with first/last seen timestamps |
| `lastElapsedSec` | number | Previous elapsed time (for reset detection) |

The signature format is: `${artist}||${title}||${album}||${radioPerformers}`.

**Promotion Conditions** (when pending metadata becomes stable):

1. **Elapsed Time Reset**: Previous elapsed > 0 and current elapsed causes delta >= `RADIO_META_NEW_STREAM_RESET_DELTA_S` (default 3s)
2. **Holdback Timeout**: Pending metadata age >= holdback duration (1500ms or 6000ms)

Sources: [moode-nowplaying-api.mjs71-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L71-L158)

### Metadata Evaluation Logging

The system optionally logs all metadata changes for analysis:

Each log entry includes: timestamp, station name, raw metadata, applied metadata, holdback status.

Sources: [moode-nowplaying-api.mjs160-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L160-L175)

---

## Station Logo Resolution

The system implements a multi-tier logo resolution strategy with caching to minimize external requests.

### Logo Resolution Flow

Sources: [src/routes/config.diagnostics.routes.mjs41-67](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L41-L67) [src/routes/config.diagnostics.routes.mjs108-117](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L108-L117)

### Safe Key Generation

Logo cache keys are sanitized to prevent filesystem issues:

This ensures cache filenames are:

* Lowercase for case-insensitive filesystems
* Limited to alphanumeric + `.` `_` `-`
* Max 120 characters to avoid path length limits

Sources: [src/routes/config.diagnostics.routes.mjs43-45](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L43-L45)

---

## moOde Radio Catalog Integration

The system integrates with moOde's native radio station catalog stored in SQLite.

### Catalog Loading Architecture

**Map Key Strategies**:

1. **Full URL**: Exact match for direct lookups
2. **Station Key**: Normalized URL without query params/trailing slashes via `stationKey()` function
3. **Host-based**: Single-entry hosts get `host:hostname` key for fallback matching

Sources: [src/routes/config.diagnostics.routes.mjs125-160](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L125-L160)

### Station Key Normalization

The `stationKey()` function creates stable identifiers for stations:

This normalization ensures that URLs with different query parameters or trailing slashes are treated as the same station.

Sources: [src/routes/config.diagnostics.routes.mjs69-79](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L69-L79)

---

## Queue Integration

Stations can be sent to the moOde queue through multiple pathways.

### Queue Application Modes

The system automatically disables random mode when sending stations to ensure they play in the selected order.

Sources: [radio.html183-186](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L183-L186)

### iHeart Radio Metadata Cleanup

The system includes special handling for iHeart Radio streams which embed metadata in non-standard formats:

This cleanup removes technical metadata fields and extracts human-readable artist/title information plus artwork URLs.

Sources: [src/routes/config.diagnostics.routes.mjs8-29](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L8-L29)

---

## Hero Transport Favorites Drawer

A persistent favorites drawer provides quick access to favorite stations from any page displaying the hero transport.

### Drawer Architecture

Sources: [scripts/hero-transport.js619-685](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L619-L685)

### Drawer State Management

The drawer state persists in localStorage via `HERO_FAV_DRAWER_OPEN_KEY` ('nowplaying.heroFavDrawerOpen.v1').

Sources: [scripts/hero-transport.js542-617](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L542-L617)

### Favorites List Management

Favorites are loaded from the backend and cached for quick drawer rendering:

**Tile States**:

| CSS Class | Visual Effect | Trigger |
| --- | --- | --- |
| `.tile.isLive` | Green border (2px) + glow | Station is currently playing |
| `.tile.isLoading` | Spinning icon top-right | Station is being loaded |
| `.tile:hover` | Blue border + box-shadow | Mouse hover |

Sources: [scripts/hero-transport.js687-710](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L687-L710)

### Live Station Tracking

The drawer tracks which station is actively playing to highlight it:

When a user clicks a favorite tile, the system:

1. Sets `loadingStationKey` to show spinner
2. Calls `sendStationToQueue()` with `playNow: true`
3. Updates `stickyLiveStationKey` on success
4. Applies `.isLive` class to highlight the active tile

Sources: [scripts/hero-transport.js573-577](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L573-L577)

---

## Configuration and Environment Variables

The radio system supports extensive configuration through environment variables:

### Metadata Holdback Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `RADIO_META_HOLDBACK_ENABLED` | `1` | Enable/disable holdback system |
| `RADIO_META_HOLDBACK_MS` | `6000` | Strict mode holdback duration (ms) |
| `RADIO_META_HOLDBACK_MS_NORMAL` | `1500` | Normal mode holdback duration (ms) |
| `RADIO_META_NEW_STREAM_RESET_DELTA_S` | `3` | Elapsed time delta for stream reset detection (s) |

### Metadata Evaluation Logging

| Variable | Default | Purpose |
| --- | --- | --- |
| `RADIO_META_EVAL_ENABLED` | `1` | Enable metadata change logging |
| `RADIO_META_EVAL_LOG` | `data/radio-metadata-eval.jsonl` | Log file path |
| `RADIO_META_EVAL_MIN_INTERVAL_MS` | `45000` | Min time between duplicate log entries (ms) |

Sources: [moode-nowplaying-api.mjs41-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L41-L49)

---

## Private Stream Metadata Integration

The system supports optional private integration for enhanced stream metadata via the "Mother Earth" module pattern:

This pattern allows proprietary or private stream metadata enrichment without requiring it in public builds.

Sources: [moode-nowplaying-api.mjs388-411](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L388-L411)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4.5-radio-stations
