# System Architecture

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

This document describes the high-level architecture of the now-playing system, including its client-server design, port structure (8101/3101), physical deployment topology, and separation from the moOde audio player. It focuses on how the major components fit together and communicate.

For configuration details and runtime settings, see [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics). For installation procedures, see [Installation & Setup](/teacherguy2020/now-playing/1.2-installation-and-setup). For specific UI implementations, see [User Interfaces](/teacherguy2020/now-playing/2-user-interfaces).

---

## Dual-Port Architecture

The now-playing system operates on **two independent ports** on the same host machine:

| Port | Server Type | Purpose | Primary Files |
| --- | --- | --- | --- |
| **3101** | Express API Server | RESTful backend, MPD integration, external service proxies | `moode-nowplaying-api.mjs` |
| **8101** | Static File Server | Serves HTML/CSS/JS for all UI variants | `app.html`, `peppy.html`, `controller.html`, etc. |

This separation allows:

* **Independent scaling**: API and UI can be restarted independently
* **Security isolation**: API key (`trackKey`) enforcement at the API layer only
* **Multi-client support**: Multiple UIs (desktop, mobile, kiosk) share the same backend
* **Proxying flexibility**: UI server can be behind Nginx/Caddy without affecting API

**Architecture Diagram: Dual-Port Topology**

**Sources**: [moode-nowplaying-api.mjs1-420](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L420) [app.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L100) [peppy.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L50) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)

---

## Physical Deployment Topology

The now-playing system runs on a **separate Raspberry Pi** from the moOde audio player. This architectural decision provides several benefits:

1. **moOde Isolation**: The audio player remains unmodified and can be updated independently
2. **Resource Separation**: UI/API processing does not compete with audio playback
3. **Network Flexibility**: The now-playing host can be relocated without affecting moOde
4. **SSH-Based Control**: The now-playing system remotely manages moOde via SSH commands

**Deployment Diagram**

**Network Assumptions**:

* Now-playing host typically at `nowplaying.local` (configurable via `LOCAL_ADDRESS`)
* moOde host typically at `moode.local` (configurable via `MOODE_SSH_HOST`, `MPD_HOST`)
* SSH key-based authentication required for remote commands

**Sources**: [src/config.mjs6-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs#L6-L50) [src/routes/config.runtime-admin.routes.mjs130-148](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L130-L148)

---

## Separation from moOde

The now-playing system **does not modify moOde's codebase**. Instead, it:

1. **Reads** MPD state via `mpc` commands and HTTP API calls to moOde's web UI
2. **Writes** MPD commands via `mpc` (play, pause, queue manipulation)
3. **Controls** moOde services via SSH `systemctl` commands (mpdscribble, peppymeter)
4. **Configures** moOde settings via SSH `moodeutl` commands (SQLite writes)
5. **Takeover** moOde's browser display by modifying `.xinitrc` via SSH to point to now-playing URLs

**Integration Points**

**Sources**: [moode-nowplaying-api.mjs197-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L205) [src/routes/config.runtime-admin.routes.mjs161-192](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L161-L192) [src/services/mpd.service.mjs1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/services/mpd.service.mjs#L1-L100)

---

## Backend API Architecture

The API server is built on **Express.js** with a modular route structure. The main entry point `moode-nowplaying-api.mjs` registers route modules that handle specific domains.

**Core API Structure**

**Key Backend Services** (not HTTP routes, but internal modules):

| Service Module | Purpose | Used By |
| --- | --- | --- |
| `mpd.service.mjs` | MPD communication via `mpc` and raw socket queries | All routes needing playback state |
| `rating.service.mjs` | MPD sticker database operations | `/rating/*`, `/now-playing` |
| `art.service.mjs` | Image caching, sharp processing, blur generation | `/art/*`, `/now-playing` |
| `podcast.service.mjs` | RSS parsing, episode downloads | `/podcasts/*` |
| `youtube.service.mjs` | yt-dlp proxy, stream resolution | `/youtube/*`, queue operations |

**Sources**: [moode-nowplaying-api.mjs181-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L181-L220) [src/routes/config.routes.index.mjs1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.routes.index.mjs#L1-L50)

---

## Frontend Architecture

The UI layer consists of **multiple HTML entry points**, each optimized for different use cases. All UIs share the same backend API but provide dramatically different experiences.

**UI Variants**

**UI Selection Logic** (`display.html` router):

1. Fetch `/peppy/last-profile` to read saved display mode
2. Route to appropriate HTML based on `displayMode` field:
   * `"peppy"` → `peppy.html?kiosk=1&skin=...&theme=...`
   * `"player"` → `player-render.html?kiosk=1&size=...`
   * `"index"` → `index.html?kiosk=1`
   * `"moode"` → `http://moode.local/index.php`

**Sources**: [app.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L100) [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56) [peppy.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L100) [controller.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L50)

---

## Data Flow: Now-Playing Update Cycle

The most critical data path is the **now-playing polling cycle**, which runs every 2 seconds from all active UIs.

**Sequence Diagram: /now-playing Request Flow**

**Caching Layers** (optimization strategy):

| Cache | Type | TTL | Purpose |
| --- | --- | --- | --- |
| `ratingCache` | In-memory Map | 2.5 seconds | Avoid repeated MPD sticker queries |
| `artCache` | Disk (SHA-1 keys) | Persistent | Store resized 640x640 JPEGs |
| `podcastCache` | In-memory + disk JSON | 60 seconds | Episode metadata lookup maps |
| `youtubeQueueHints` | In-memory Map | Persistent (saved to disk) | YouTube title/thumbnail cache |
| `radioMetaHoldbackState` | In-memory Map | Stateful | Stabilize rapidly-changing stream metadata |

**Sources**: [moode-nowplaying-api.mjs41-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L41-L158) [moode-nowplaying-api.mjs616-646](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L616-L646) [moode-nowplaying-api.mjs423-484](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L423-L484)

---

## Authentication and Security

The API uses a **shared secret key** called `trackKey` for write operations.

**Authentication Flow**

**Protected Operations**:

* Queue manipulation (`POST /queue/*`)
* Rating updates (`POST /rating`)
* Configuration changes (`POST /config/runtime`)
* Service control (`POST /config/services/mpdscribble/action`)
* Display takeover (`POST /config/moode-display/push`)

**Public Operations** (no auth):

* Now-playing state (`GET /now-playing`)
* Album art (`GET /art/*`)
* Diagnostics endpoints (`GET /config/diagnostics/*`)
* Peppy VU meter data (`GET /peppy/vumeter`)

**Sources**: [moode-nowplaying-api.mjs199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L199-L199) [src/routes/config.runtime-admin.routes.mjs235](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L235-L235)

---

## Configuration Storage

The system uses a **hybrid configuration approach**:

1. **Primary Config File**: `config/now-playing.config.json` (JSON structure)
2. **Environment Overrides**: `.env` or process environment variables take precedence
3. **Runtime State**: Ephemeral files in `data/` directory (e.g., `peppy-last-push.json`)

**Configuration Hierarchy**

**Key Configuration Domains**:

| Section | Fields | Purpose |
| --- | --- | --- |
| `ports` | `api`, `ui` | Server ports (default 3101, 8101) |
| `moode` | `sshHost`, `sshUser`, `baseUrl` | moOde connection settings |
| `mpd` | `host`, `port` | MPD connection (default moode.local:6600) |
| `paths` | `musicLibraryRoot`, `podcastRoot` | File system paths |
| `features` | `podcasts`, `ratings`, `radio`, `albumPersonnel`, `mpdscribbleControl`, `moodeDisplayTakeover` | Feature flags |
| `alexa` | `enabled`, `publicDomain`, `artistAliases` | Alexa skill configuration |
| `notifications` | `trackNotify`, `pushover` | Notification settings |

**Sources**: [src/routes/config.runtime-admin.routes.mjs10-116](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L10-L116) [src/config.mjs1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs#L1-L100)

---

## External Service Integrations

The now-playing system integrates with multiple external APIs to enrich functionality:

**External Dependencies**

**Integration Patterns**:

1. **Caching First**: All external API calls cache responses to minimize network hits
   * iTunes search: 12-hour hit cache (`ITUNES_TTL_HIT_MS`) and 10-minute miss cache (`ITUNES_TTL_MISS_MS`)
   * YouTube stream URLs: 45-minute cache
   * Animated art: Persistent H264 file cache
2. **Timeout Protection**: All fetch calls use `AbortController` with 5-15 second timeouts
3. **Graceful Degradation**: External API failures never block core now-playing functionality
4. **User-Agent Spoofing**: Some services require browser-like UA strings

**Sources**: [moode-nowplaying-api.mjs38-40](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L38-L40) [moode-nowplaying-api.mjs196-204](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L196-L204)

---

## Summary

The now-playing system architecture achieves its goals through:

1. **Dual-port separation**: UI (8101) and API (3101) run independently
2. **Physical isolation**: Runs on separate Pi from moOde to avoid conflicts
3. **SSH-based control**: Remotely manages moOde without modifying its codebase
4. **Modular routing**: Express routes organized by domain (config, library, queue, etc.)
5. **Multi-UI support**: Single backend serves desktop, mobile, and kiosk interfaces
6. **Layered caching**: In-memory, disk, and external API caching minimize latency
7. **Graceful integration**: All external services degrade gracefully on failure

For details on individual UI implementations, see [User Interfaces](/teacherguy2020/now-playing/2-user-interfaces). For backend API endpoints, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference). For administrative features, see [Administration](/teacherguy2020/now-playing/9-administration).

**Sources**: [moode-nowplaying-api.mjs1-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L900) [app.html1-400](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L400) [src/routes/config.runtime-admin.routes.mjs1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L1-L500) [src/routes/config.diagnostics.routes.mjs1-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L1-L300)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/1.1-system-architecture