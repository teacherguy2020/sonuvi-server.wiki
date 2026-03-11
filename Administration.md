# Administration

# Administration

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [diagnostics.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)
* [scripts/diagnostics.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js)

## Purpose and Scope

This document covers the administrative tools and system management capabilities of the now-playing system. It provides an overview of the configuration interfaces, authentication mechanisms, runtime verification, and service control features that enable system administrators to configure, monitor, and maintain the system.

For detailed information about specific administrative subsystems, see:

* Configuration file structure and runtime API: [Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management)
* SSH-based service control (mpdscribble, peppymeter): [Service Control](/teacherguy2020/now-playing/9.2-service-control)
* Endpoint testing and live UI previews: [Diagnostics Interface](/teacherguy2020/now-playing/9.3-diagnostics-interface)
* SSH connectivity and path validation: [Runtime Verification](/teacherguy2020/now-playing/9.4-runtime-verification)

For library management tasks (album art, metadata, genres, ratings), see [Library Health System](/teacherguy2020/now-playing/4.1-library-health-system).

---

## Administrative Interface Hierarchy

The now-playing system provides three primary web-based administrative interfaces, each designed for specific management tasks:

**Sources:** [config.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1-L100) [diagnostics.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L50) [library-health.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L1-L50)

---

## Authentication and Security

Administrative endpoints require authentication via the **trackKey** system. The trackKey is a shared secret configured in [config.html224-227](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L224-L227) and stored in `now-playing.config.json`.

### trackKey Authentication Flow

**Implementation Details:**

* trackKey is sent via the `x-track-key` HTTP header on all `/config/*` requests
* Frontend stores trackKey in a hidden input after initial `/config/runtime` fetch: [config.html1050-1067](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1050-L1067)
* Diagnostics interface includes a checkbox to toggle trackKey inclusion: [diagnostics.html163-166](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L163-L166)
* Backend validates trackKey for all `/config/*` routes requiring authentication

**Sources:** [config.html224-227](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L224-L227) [config.html1050-1067](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1050-L1067) [diagnostics.html163-166](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L163-L166)

---

## Runtime Verification System

The runtime verification system validates SSH connectivity and filesystem paths before enabling advanced administrative features. This implements a **feature gate pattern** where functionality is locked until prerequisites are met.

### Verification Process

**Gate Unlock Logic:**
The configuration interface [config.html169-252](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L252) implements a **runtime gate** where the "Network & Runtime" card must be successfully verified before other administrative cards become interactive. Cards start with the `.blocked` class [config.html36-37](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L36-L37) which applies:

**Status Indicators:**
Each verification check updates a corresponding "light" indicator [config.html174-241](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L174-L241):

* `pathMusicLibraryRootLight` - Music library path verification
* `pathMoodeUsbMountLight` - USB mount path verification
* `pathPiMountBaseLight` - API host mount path verification
* `mpdHostLight` - MPD host connectivity
* `sshHostLight` - SSH host connectivity

**Sources:** [config.html169-252](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L252) [config.html36-37](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L36-L37) [config.html245-251](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L245-L251)

---

## Feature Toggle Architecture

The system uses a centralized feature toggle mechanism in `now-playing.config.json`. Each feature can be independently enabled/disabled, affecting both UI visibility and backend behavior.

### Feature Configuration Map

| Feature ID | Config Path | UI Control | Backend Impact |
| --- | --- | --- | --- |
| `podcasts` | `config.features.podcasts` | [config.html255-264](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L264) | Shows/hides podcast nav link, enables `/podcasts/*` routes |
| `radio` | `config.features.radio` | [config.html266-270](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L266-L270) | Enables radio artwork behavior in now-playing flows |
| `moodeDisplayTakeover` | `config.features.moodeDisplayTakeover` | [config.html272-277](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L272-L277) | Enables Peppy/Player display push-to-moOde tools |
| `mpdscribbleControl` | `config.features.mpdscribbleControl` | [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) | Shows scrobble controls in hero transport |
| `lastfm` | `config.features.lastfm` | [config.html291-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L291-L300) | Enables Vibe tools in Queue Wizard |
| `alexaSkill` | `config.alexa.enabled` | [config.html304-336](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L304-L336) | Enables Alexa voice control endpoints |
| `ratings` | `config.features.ratings` | [config.html339-354](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L339-L354) | Enables MPD sticker-based 5-star ratings |
| `pushover` | `config.features.pushover` | [config.html356-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L356-L386) | Enables track change notifications |
| `motionArt` | `config.features.motionArt` | [config.html388-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L388-L394) | Enables animated Apple Music artwork |
| `albumPersonnel` | `config.features.albumPersonnel` | [config.html396-400](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L396-L400) | Shows/hides personnel block on index page |

### Feature Toggle Synchronization

**Podcast Feature Gate Example:**
All admin pages include a script [podcasts.html285-298](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html#L285-L298) that checks the podcast feature flag on page load:

**Sources:** [config.html255-400](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L400) [podcasts.html285-298](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html#L285-L298) [diagnostics.html309-321](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L309-L321) [library-health.html200-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L200-L211)

---

## Service Control Capabilities

The administration interface provides SSH-based control of services running on the moOde host, particularly `mpdscribble` (Last.fm scrobbling) and `peppymeter` (VU meter data source).

### Service Control Architecture

### mpdscribble Service Control

The mpdscribble card [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) provides:

* **Status display**: Shows current service state (active/inactive)
* **Refresh button**: Re-checks service status
* **Start button**: Executes `sudo systemctl start mpdscribble` on moOde host
* **Stop button**: Executes `sudo systemctl stop mpdscribble` on moOde host

**Status Refresh Logic:**
The status check [config.html1193-1221](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1193-L1221) queries the service state and updates the UI:

**Sources:** [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) [config.html1193-1221](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1193-L1221)

---

## Diagnostics Interface

The diagnostics interface [diagnostics.html1-325](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L325) provides endpoint testing, live UI previews, and queue inspection tools. See [Diagnostics Interface](/teacherguy2020/now-playing/9.3-diagnostics-interface) for detailed documentation.

### Diagnostics Features Overview

**Endpoint Catalog System:**
Diagnostics loads an endpoint catalog [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185) from `/config/diagnostics/endpoints`, which includes metadata for all available API routes (method, path, sample body, group). This catalog powers the endpoint dropdown with intelligent grouping and search.

**Live Preview Scaling:**
Each UI preview uses a scaled iframe [scripts/diagnostics.js225-244](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L225-L244) with zoom controls. The scaling system maintains native resolution (e.g., 1920x1080 for index.html) while displaying at reduced size via CSS `transform: scale()`.

**Sources:** [diagnostics.html1-325](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L325) [scripts/diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L156-L185) [scripts/diagnostics.js225-244](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js#L225-L244)

---

## Configuration Persistence and Restart Workflow

Administrative changes follow a **change → save → restart** workflow:

### Configuration Update Flow

**Configuration Save Logic:**
The save operation [config.html1117-1162](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1117-L1162) collects all form values and sends them to `/config/runtime`:

**Restart Modal:**
After successful save, a modal [config.html435-444](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L435-L444) prompts the user to restart services immediately or defer:

* **Restart services now**: Calls `/config/restart-services`, which executes `process.exit(0)` causing systemd/pm2 to restart the API
* **Later**: Closes modal; changes take effect on next manual restart

**Sources:** [config.html1117-1162](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1117-L1162) [config.html435-444](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L435-L444) [config.html1163-1191](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1163-L1191)

---

## Admin Route Structure

Administrative API routes are organized under `/config/*` with trackKey authentication required for most operations:

### Admin Endpoint Categories

| Route Pattern | Purpose | Examples |
| --- | --- | --- |
| `/config/runtime` | Config CRUD operations | `GET` returns current config `POST` updates config |
| `/config/runtime/*` | Runtime validation | `/check-env` - SSH/path verification `/resolve-host` - hostname resolution |
| `/config/diagnostics/*` | Testing and inspection | `/playback` - transport control `/queue` - queue inspection `/endpoints` - endpoint catalog |
| `/config/library-health/*` | Library management | `/albums` - album list `/album-art` - art tools `/rating-batch` - bulk ratings |
| `/config/queue-wizard/*` | Queue building | `/preview` - filter preview `/vibe-start` - AI queue gen `/apply` - queue update |
| `/config/ratings/*` | Sticker DB management | `/sticker-backup` - backup ratings `/sticker-restore` - restore backup `/sticker-backups` - list backups |
| `/config/service/*` | Service control | `/mpdscribble` - scrobbler control `/peppymeter` - VU meter control |
| `/config/restart-*` | Process management | `/restart-api` - restart API process `/restart-services` - full restart |
| `/config/alexa/*` | Alexa integration | `/check-domain` - public domain health |
| `/config/library-health/animated-art/*` | Motion art management | `/lookup` - motion art cache `/discover-start` - discovery job |

**Authentication Requirements:**
All `/config/*` routes require the `x-track-key` header matching the configured trackKey, with the exception of public health check endpoints.

**Sources:** [config.html1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1-L700) [diagnostics.html1-325](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L1-L325) [library-health.html1-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L1-L243)

---

## Pill Status Indicators

The administrative interfaces use **pill indicators** [config.html132-139](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L132-L139) to display system health at a glance:

**Pill State Colors:**
The `setPillState()` function [config.html1030-1042](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1030-L1042) applies color coding:

* **ok** (green `#22c55e`): Service healthy, verification passed
* **warn** (yellow `#f59e0b`): Service accessible but incomplete/missing config
* **bad** (red `#ef4444`): Service unreachable or verification failed
* **off** (gray `#64748b`): Feature disabled by user

**Pill Update Triggers:**

* **On page load**: All pills initialize to "neutral" then update after `/config/runtime` fetch [config.html1050-1100](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1050-L1100)
* **After SSH check**: moOde pill updates to reflect SSH connectivity result [config.html1227-1256](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1227-L1256)
* **After Alexa domain check**: Alexa pill updates to show domain health [config.html1277-1301](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1277-L1301)

**Sources:** [config.html132-139](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L132-L139) [config.html1030-1042](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1030-L1042) [config.html1050-1100](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1050-L1100)

---

## Summary

The administration system provides a comprehensive web-based interface for configuring, monitoring, and controlling the now-playing system. Key architectural patterns include:

1. **trackKey authentication** for all admin endpoints
2. **Runtime verification gates** that lock features until prerequisites are met
3. **Feature toggles** stored in `now-playing.config.json` that control both UI and backend behavior
4. **SSH-based service control** for managing moOde host services
5. **Pill status indicators** providing at-a-glance system health
6. **Diagnostics interface** for endpoint testing and queue inspection
7. **Change → save → restart workflow** for configuration persistence

For detailed information about specific administrative capabilities, see the child pages under this section.

---

Source: https://deepwiki.com/teacherguy2020/now-playing/9-administration
