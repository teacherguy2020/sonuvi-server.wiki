# Overview

# Overview

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

This page introduces the Now Playing system: its purpose, high-level architecture, relationship with moOde audio player, and the main components that implement its functionality. For detailed architectural patterns and component relationships, see [System Architecture](/teacherguy2020/now-playing/1.1-system-architecture). For installation procedures, see [Installation & Setup](/teacherguy2020/now-playing/1.2-installation-and-setup). For configuration interface details, see [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics).

## What is Now Playing?

Now Playing is a moOde-focused enhancement stack that provides:

* **Rich now-playing displays** with multiple renderer options (Peppy VU meters, player views, kiosk mode)
* **Advanced queue management** with filter-based builders, AI-powered vibe generation, and drag-and-drop reordering
* **Library management tools** including album art search, metadata cleanup, animated art discovery, and batch rating operations
* **Podcast management** with RSS subscriptions, automatic downloads, and retention policies
* **Radio station integration** with favorites management, metadata holdback, and logo caching
* **YouTube audio queueing** without AirPlay dependencies
* **Voice control** via Alexa skill with correction maps for misheard names
* **Multi-device interfaces** including desktop dashboard, mobile controller, and display renderers optimized for various screen sizes

The system runs as a separate service stack (web UI + REST API) on a dedicated Raspberry Pi, communicating with moOde via MPD protocol and SSH. This separation allows rich UI/UX features without modifying moOde itself.

**Sources:** [README.md1-23](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L1-L23) [README.md76-91](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L76-L91)

---

## Deployment Topology

The recommended topology runs Now Playing on a separate Pi from the moOde audio player. This separation provides isolation, resource distribution, and the ability to restart/update the enhancement stack without affecting audio playback.

### Deployment Diagram

**Key Characteristics:**

| Component | Host | Port | Process Manager | Purpose |
| --- | --- | --- | --- | --- |
| UI Server | Now-Playing Pi | 8101 | PM2 (http-server) | Serve static HTML/CSS/JS |
| API Server | Now-Playing Pi | 3101 | PM2 (node) | REST endpoints, business logic |
| MPD | moOde Pi | 6600 | systemd | Audio playback engine |
| PeppyMeter | moOde Pi | N/A | systemd (optional) | VU data generation |

**Sources:** [README.md23](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L23-L23) [README.md101-152](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L101-L152) [moode-nowplaying-api.mjs1-19](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L19)

---

## System Components

The codebase is organized into three primary layers: **UI Layer** (static HTML/CSS/JS pages), **API Layer** (Express.js backend), and **Integration Layer** (external service adapters).

### Component Diagram

**Sources:** [moode-nowplaying-api.mjs206-221](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L206-L221) [app.html1-19](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L19) [peppy.html1-6](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L6)

---

## Entry Points and User Interfaces

The system provides multiple HTML entry points, each optimized for specific use cases and device types. All pages communicate with the same backend API but present different UI paradigms.

### UI Entry Points

**Entry Point Usage Table:**

| Page | Primary Use Case | Typical Device | Key Features |
| --- | --- | --- | --- |
| `app.html` | Desktop admin dashboard | Desktop browser | Tab navigation, iframe embedding, hero transport |
| `index.html` | Standalone rich display | Any browser | Full now-playing UI with queue controls |
| `peppy.html` | VU meter display | moOde local display | Customizable skins, themes, needle animation |
| `player-render.html` | Simplified player view | moOde local display | Clean player UI, multiple size profiles |
| `display.html` | Display mode router | moOde local display | Reads backend config, routes to appropriate renderer |
| `controller.html` | Mobile control interface | Mobile browser | Touch gestures, swipe navigation, compact layout |
| `config.html` | System configuration | Desktop browser | Runtime verification, SSH checks, feature toggles |

**Sources:** [app.html1-19](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L19) [display.html1-59](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L59) [peppy.html1-6](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L6) [README.md13-21](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L13-L21)

---

## Backend Architecture Overview

The backend is implemented as an Express.js application in [moode-nowplaying-api.mjs1-948](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L948) It provides RESTful endpoints for all UI operations and maintains persistent state through caching layers and configuration files.

### Core Backend Patterns

**Key Backend Dependencies:**

| Module | Purpose | Key Functions |
| --- | --- | --- |
| `express` | HTTP server framework | Route handling, middleware |
| `sharp` | Image processing | Album art resizing, format conversion |
| `undici` | HTTP client | External API requests with proxy support |
| `fast-xml-parser` | RSS parsing | Podcast feed processing |
| `child_process` | Command execution | `mpc` commands, `ssh` operations, `ffmpeg` transcoding |

**Sources:** [moode-nowplaying-api.mjs1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L50) [moode-nowplaying-api.mjs181-221](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L181-L221) [moode-nowplaying-api.mjs413-419](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L413-L419)

---

## Integration with moOde

Now Playing integrates with moOde audio player through three primary channels: **MPD Protocol**, **SSH Commands**, and **HTTP API**. It does not modify moOde code directly.

### Integration Points

**Integration Method Details:**

| Channel | Use Cases | Example Commands |
| --- | --- | --- |
| MPD Protocol | Playback control, queue manipulation, status polling, rating stickers | `mpc -h 10.0.0.254 play`, `mpc sticker get song FILE rating` |
| SSH Commands | Service control, moOde display URL updates, path validation, radio catalog queries | `ssh moode@10.0.0.254 'systemctl restart mpdscribble'`, `ssh moode@10.0.0.254 'sqlite3 /var/local/www/db/moode-sqlite3.db "SELECT..."'` |
| HTTP API | Real-time status queries (fallback), current song metadata | `fetch('http://moode.local/command/?cmd=status')` |

**Key Configuration Variables:**

* `MPD_HOST` - moOde hostname/IP for MPD connections
* `MPD_PORT` - MPD port (default 6600)
* `MOODE_SSH_HOST` - moOde hostname for SSH operations
* `MOODE_SSH_USER` - SSH user (default "moode")
* `MOODE_BASE_URL` - moOde HTTP API base URL

**Sources:** [moode-nowplaying-api.mjs197-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L197-L211) [src/config.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs) [src/services/mpd.service.mjs1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/services/mpd.service.mjs#L1-L50) [src/routes/config.runtime-admin.routes.mjs130-149](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L130-L149)

---

## Feature Categories

The system's functionality is organized into distinct feature domains, each with dedicated UI pages and backend routes.

### Feature Matrix

| Feature Domain | UI Entry Point | Primary Endpoints | Description |
| --- | --- | --- | --- |
| **Now Playing Display** | `index.html`, `peppy.html`, `player-render.html` | `GET /now-playing`, `GET /next-up`, `GET /art/*` | Real-time track display with album art, progress, transport controls |
| **Queue Management** | `queue-wizard.html`, `app.html` hero queue | `POST /queue/*`, `GET /config/queue-wizard/*` | Filter builder, vibe generation, playlist management, drag-and-drop reordering |
| **Ratings** | All now-playing UIs | `GET /rating`, `POST /rating` | 5-star ratings stored in MPD sticker database, optimistic updates |
| **Library Health** | `library-health.html` | `GET /config/library-health/*`, `POST /config/library-health/album-art-search` | Album art search (iTunes API), genre assignment, metadata cleanup, animated art discovery |
| **Podcasts** | `podcasts.html` | `POST /podcasts/subscribe`, `GET /podcasts/refresh`, `POST /podcasts/download` | RSS subscriptions, automatic episode downloads, retention policies, local M3U playlists |
| **Radio** | `radio.html`, hero radio drawer | `GET /config/radio/*`, `POST /config/radio/favorites` | Station favorites, metadata holdback system, Radio Browser API integration, logo caching |
| **YouTube** | `youtube.html` (in app.html tabs) | `GET /youtube/proxy/:id`, `POST /youtube/resolve` | Search, playlist expansion, yt-dlp proxy streaming, queue integration |
| **Alexa Voice Control** | `alexa.html` | `POST /alexa` (webhook), `GET /track` | Voice command handling, correction maps for misheard names, was-playing state |
| **Theme System** | `theme.html` | `GET /config/runtime`, `POST /config/runtime` | Token-based theming, preset management, live preview via theme bridge |
| **Peppy VU Meters** | `peppy.html` | `PUT /peppy/vumeter`, `GET /peppy/last-profile` | Customizable skins, themes, screen profiles, real-time VU data rendering |
| **Configuration** | `config.html` | `POST /config/runtime/check-env`, `POST /config/services/mpdscribble/action` | Runtime verification, SSH connectivity checks, service control, feature toggles |
| **Diagnostics** | `diagnostics.html` | `GET /config/diagnostics/endpoints`, `POST /config/diagnostics/playback` | API endpoint testing, queue inspection, playback control, live UI previews |

**Sources:** [README.md76-91](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L76-L91) [moode-nowplaying-api.mjs1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L1-L50) [src/routes/config.diagnostics.routes.mjs199-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L240)

---

## Authentication and Security

The system uses a simple shared-secret authentication model via the `trackKey` parameter. All write operations (POST/PUT/DELETE) require a valid `trackKey` query parameter or header.

**Authentication Implementation:**

**Key Sources:**

* [src/config.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/config.mjs) - `TRACK_KEY` constant
* [src/routes/config.runtime-admin.routes.mjs1-10](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L1-L10) - `requireTrackKey()` function reference
* [moode-nowplaying-api.mjs199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L199-L199) - `TRACK_KEY` import

**Sources:** [src/routes/config.runtime-admin.routes.mjs195-196](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L195-L196) [moode-nowplaying-api.mjs199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L199-L199)

---

## Data Flow Example: Now Playing Update Cycle

Understanding a single complete data flow helps clarify how the layers interact. The most fundamental operation is the now-playing update cycle, which runs every 2 seconds from all UI surfaces.

**Key Optimization Patterns:**

1. **Rating Cache** - Prevents excessive MPD sticker queries with 2.5s in-memory TTL
2. **Art Cache** - Persistent disk cache using SHA-1(FILE) as key, survives restarts
3. **Lazy Art Fetch** - Only queries external APIs when embedded art missing
4. **Conditional Processing** - Sharp resize only on cache miss

**Sources:** [moode-nowplaying-api.mjs50-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L50-L158) (radio metadata holdback), [moode-nowplaying-api.mjs367-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L367-L386) (art cache key generation), [src/routes/art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/art.routes.mjs)

---

## Next Steps

For detailed information on specific subsystems:

* **Architecture patterns and caching strategies** → [System Architecture](/teacherguy2020/now-playing/1.1-system-architecture)
* **Installation procedures and prerequisites** → [Installation & Setup](/teacherguy2020/now-playing/1.2-installation-and-setup)
* **Configuration interface and runtime verification** → [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics)
* **User interface details** → [User Interfaces](/teacherguy2020/now-playing/2-user-interfaces)
* **Queue management workflows** → [Queue Management](/teacherguy2020/now-playing/3-queue-management)
* **Library tools and art systems** → [Media Library](/teacherguy2020/now-playing/4-media-library)
* **Backend API structure** → [Backend API](/teacherguy2020/now-playing/8-backend-api)
* **Administrative operations** → [Administration](/teacherguy2020/now-playing/9-administration)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/1-overview
