# Configuration Management

# Configuration Management

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)

## Purpose and Scope

Configuration Management covers the structure and persistence of the `now-playing.config.json` file, the runtime configuration API endpoints, feature flag system, and environment variable overrides. This page documents the backend configuration architecture and data structures.

For information about the configuration **user interface**, see [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics). For SSH-based service control operations, see [Service Control](/teacherguy2020/now-playing/9.2-service-control). For runtime verification checks, see [Runtime Verification](/teacherguy2020/now-playing/9.4-runtime-verification).

---

## Configuration File Overview

The system uses a single JSON configuration file located at `data/now-playing.config.json` (relative to the API server root). This file is the authoritative source for all runtime settings including network topology, feature toggles, external service credentials, and system paths.

### File Location and Persistence

| Property | Value |
| --- | --- |
| **File Path** | `data/now-playing.config.json` |
| **Format** | JSON |
| **Persistence** | Written atomically on configuration save |
| **Access Method** | `/config/runtime` API endpoint |
| **Authentication** | Requires `x-track-key` header for POST operations |

The configuration is loaded at server startup and cached in memory. Changes via the API are immediately persisted to disk and take effect without requiring a server restart for most settings.

**Sources:** [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102)

---

## Configuration Structure

The configuration file has two conceptual layers: a **compact layer** (subset of commonly-accessed settings) and a **full layer** (complete configuration including all paths, service settings, and credentials).

### Top-Level Schema

**Sources:** [config.html958-1094](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1094)

---

## Network and Runtime Configuration

### Ports Configuration

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `api` | number | `3101` | Port for Express API server |
| `ui` | number | `8101` | Port for static file HTTP server |

### Node Configuration

The `nodes` array defines API server host IPs. Only the first node is currently used:

Auto-detection prefills the current page hostname if the configured IP is the default `10.0.0.233`.

**Sources:** [config.html1035-1044](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1035-L1044)

### MPD Connection

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | string | *required* | IP or hostname of moOde MPD server |
| `port` | number | `6600` | MPD protocol port |

The MPD host is also used as the default SSH host if `moode.sshHost` is not specified.

**Sources:** [config.html1046-1057](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1046-L1057)

### moOde SSH Configuration

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sshHost` | string | `mpd.host` | Override SSH host (defaults to MPD host) |
| `sshUser` | string | `"moode"` | SSH username for passwordless key auth |
| `baseUrl` | string | *derived* | Override moOde web UI base URL (derived from SSH/MPD host if empty) |

SSH access requires passwordless key-based authentication for service control and system verification operations.

**Sources:** [config.html1049-1060](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1049-L1060)

---

## Path Configuration

Path configuration maps file system locations between the moOde host and the API host (which may be different machines):

### Path Mapping Diagram

| Field | Type | Description |
| --- | --- | --- |
| `musicLibraryRoot` | string | MPD's music directory on moOde (used for `cover.jpg` art operations) |
| `moodeUsbMount` | string | Path on moOde where media is mounted |
| `piMountBase` | string | Path on API host where the same media is mounted (for podcast downloads, art extraction) |
| `podcastRoot` | string | Directory on API host where podcasts are downloaded |

The UI auto-fills `piMountBase` based on `moodeUsbMount` for convenience.

**Sources:** [config.html1064-1067](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1064-L1067) [config.html234-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L234-L243)

---

## Feature Flags

Feature flags enable/disable entire subsystems. When a feature is disabled, its UI elements are hidden and API endpoints may return feature-disabled errors.

### Feature Flag Schema

| Flag | Type | Default | Enables |
| --- | --- | --- | --- |
| `podcasts` | boolean | `false` | Podcast subscription, downloads, retention policy, M3U generation |
| `radio` | boolean | `false` | Per-track radio artwork resolution, metadata holdback |
| `ratings` | boolean | `false` | 5-star rating UI, MPD sticker database access |
| `mpdscribbleControl` | boolean | `false` | Service control buttons for mpdscribble on moOde |
| `moodeDisplayTakeover` | boolean | `true` | Peppy/Player display push-to-moOde actions |
| `albumPersonnel` | boolean | `true` | Album personnel display on index page |

### Feature Flag Dependency Graph

**Sources:** [config.html1020-1027](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1020-L1027)

---

## External Service Configuration

### Alexa Skill Configuration

| Field | Type | Description |
| --- | --- | --- |
| `enabled` | boolean | Enable Alexa voice control endpoints |
| `publicDomain` | string | Public domain for Alexa skill callbacks (must be HTTPS) |
| `artistAliases` | object | Map of misheard artist names to correct names |
| `albumAliases` | object | Map of misheard album names to correct names |
| `playlistAliases` | object | Map of misheard playlist names to correct names |
| `unresolvedArtists` | array | List of unresolved artist names needing correction |
| `heardArtists` | array | Recent history of Alexa voice inputs |

Alexa corrections use case-insensitive normalization (lowercase, whitespace collapsed).

**Sources:** [config.html1002-1005](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1002-L1005) [config.html1069-1085](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1069-L1085)

### Last.fm API (Vibe Builder)

The Last.fm API key enables the Vibe Builder in Queue Wizard, which generates AI-powered track recommendations. The feature is enabled when the key is present and valid.

**Required system packages** (API host): `python3-mpd`, `python3-requests`, `python3-mutagen`

**Sources:** [config.html1029-1033](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1029-L1033)

### Pushover Notifications

| Field | Type | Description |
| --- | --- | --- |
| `pushover.token` | string | Pushover application token |
| `pushover.userKey` | string | Pushover user/group key |
| `trackNotify.enabled` | boolean | Enable background track notification monitor |
| `trackNotify.pollMs` | number | Polling interval (milliseconds) |
| `trackNotify.dedupeMs` | number | Deduplication window (milliseconds) |
| `trackNotify.alexaMaxAgeMs` | number | Max age for Alexa-triggered tracks (milliseconds) |

**Sources:** [config.html1012-1018](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1012-L1018) [config.html1087-1092](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1087-L1092)

---

## Track Key Authentication

The track key is a shared secret used to authenticate administrative API requests. It is sent via the `x-track-key` HTTP header.

### Track Key Storage Priority

| Source | Priority | Storage Location |
| --- | --- | --- |
| Configuration field | 1 | `config.json` → `trackKey` |
| LocalStorage cache | 2 | Browser `localStorage.nowplaying.secret.trackKey` |
| Environment override | 3 | Server environment variable |

The configuration UI caches the track key in browser `localStorage` to avoid re-entering it on each page load.

**Sources:** [config.html912-920](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L912-L920) [config.html953](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L953-L953) [config.html1061-1063](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1061-L1063)

---

## Runtime Configuration API

### Endpoint: `GET /config/runtime`

Retrieves the current configuration without authentication.

**Response Structure:**

The `config` object contains a **sanitized subset** of commonly-accessed settings. The `fullConfig` object contains the **complete configuration** including sensitive data like API keys.

**Sources:** [config.html958-961](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L961)

### Endpoint: `POST /config/runtime`

Saves configuration changes. Requires `x-track-key` header for authentication.

**Request Headers:**

```
Content-Type: application/json
x-track-key: your-track-key-here
```

**Request Body:**

The `config` object is **deep-merged** into the existing configuration. Only specified fields are updated; unspecified fields retain their current values.

**Response:**

**Sources:** [config.html1131-1140](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1131-L1140)

### Configuration Save Flow

**Sources:** [config.html1143-1176](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1176)

---

## Configuration Lifecycle

### Startup and Initialization

1. **Server starts** → Loads `data/now-playing.config.json`
2. **Environment variable overlay** → Overrides applied (if present)
3. **Default value injection** → Missing required fields populated with defaults
4. **Validation** → Schema validation and path existence checks
5. **In-memory cache** → Configuration cached for fast access

### Default Values

| Field | Default Value | Fallback Behavior |
| --- | --- | --- |
| `ports.api` | `3101` | Required, no fallback |
| `ports.ui` | `8101` | Required, no fallback |
| `mpd.port` | `6600` | Standard MPD port |
| `moode.sshUser` | `"moode"` | Standard moOde username |
| `paths.musicLibraryRoot` | `"/var/lib/mpd/music"` | Standard MPD library path |
| `features.*` | `false` (except `moodeDisplayTakeover`, `albumPersonnel`) | Conservative defaults |

**Sources:** [config.html468-492](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L468-L492)

### Configuration Change Detection

The configuration UI implements dirty state tracking to warn users about unsaved changes:

**Sources:** [config.html733-763](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L733-L763)

---

## Environment Variable Overrides

While not explicitly shown in the provided configuration UI code, the typical pattern for environment variable overrides in Node.js applications would allow:

* `NOW_PLAYING_API_PORT` → overrides `ports.api`
* `NOW_PLAYING_UI_PORT` → overrides `ports.ui`
* `NOW_PLAYING_MPD_HOST` → overrides `mpd.host`
* `NOW_PLAYING_TRACK_KEY` → overrides `trackKey`

Environment variables take precedence over config file values but are lower priority than runtime API updates.

---

## Secret Management

Sensitive configuration values are cached in browser `localStorage` with a `nowplaying.secret.*` prefix:

| LocalStorage Key | Configuration Field |
| --- | --- |
| `nowplaying.secret.trackKey` | `trackKey` |
| `nowplaying.secret.lastfmApiKey` | `lastfmApiKey` |
| `nowplaying.secret.pushoverToken` | `notifications.pushover.token` |
| `nowplaying.secret.pushoverUser` | `notifications.pushover.userKey` |

This caching prevents users from re-entering credentials on each page load while keeping secrets out of server responses to unauthenticated requests.

**Sources:** [config.html942-956](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L942-L956)

---

## Configuration Validation and Gates

The configuration system implements a **runtime gate** pattern where advanced features are locked until core network/SSH configuration is verified:

Cards marked with `.gateCard` class remain blocked (grayed out, unclickable) until the runtime verification succeeds.

**Sources:** [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html266-401](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L266-L401)

---

## Configuration Sections Reference

### Complete Configuration Template

**Sources:** [config.html1002-1094](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1002-L1094)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/9.1-configuration-management
