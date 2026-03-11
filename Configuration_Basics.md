# Configuration Basics

# Configuration Basics

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)

## Purpose and Scope

This page documents the `config.html` interface and the system's configuration workflow. It covers network settings, runtime verification, the track key authentication system, feature toggles, and configuration persistence. For detailed information about specific features enabled by these toggles, see their dedicated pages: Alexa ([6.1](/teacherguy2020/now-playing/6.1-alexa-voice-control)), Podcasts ([4.4](/teacherguy2020/now-playing/4.4-podcast-management)), Queue Wizard ([3](/teacherguy2020/now-playing/3-queue-management)), and Library Health ([4.1](/teacherguy2020/now-playing/4.1-library-health-system)).

---

## Configuration Interface Overview

The configuration system is accessed via `config.html`, which provides a guided setup workflow with a **runtime gate pattern**. The interface is organized as a series of cards, where the Network & Runtime card must be completed first before other configuration options become available.

**Sources:** [config.html169-252](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L252) [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102)

The interface features status pills at the top showing API, Web, Alexa, and moOde host connectivity. These pills change color based on verification status (neutral/good/warn/bad).

---

## Network & Runtime Setup

The Network & Runtime card ([config.html169-252](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L252)) is the mandatory first step. It configures the core connectivity parameters between the now-playing system and moOde host.

### Network Configuration Fields

| Field | Purpose | Default | Notes |
| --- | --- | --- | --- |
| **API Node IP** | IP of webserver/API host | Auto-detected from page host | Where this system runs |
| **API Port** | Backend API port | `3101` | Express server port |
| **UI Port** | Frontend web port | `8101` | Static file server port |
| **MPD Host** | moOde player IP/hostname | (user-supplied) | Required, no default |
| **MPD Port** | MPD daemon port | `6600` | Standard MPD port |
| **moOde SSH Host** | SSH target (optional override) | Defaults to MPD host | For remote commands |
| **moOde SSH User** | SSH username | `moode` | Must have sudo access |

**Sources:** [config.html172-207](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L172-L207) [config.html468-492](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L468-L492)

### Path Configuration

Three path fields define filesystem locations:

1. **Music Library Root** (`pathMusicLibraryRoot`) - Where MPD reads music files (default: `/var/lib/mpd/music`)
2. **moOde USB Mount** (`pathMoodeUsbMount`) - Mount point on moOde host (e.g., `/media/SamsungMoode`)
3. **API Host Mount Base** (`pathPiMountBase`) - Corresponding mount on the API host (e.g., `/mnt/SamsungMoode`)

The UI auto-fills field (2) when typing in field (1) to maintain path correspondence.

**Sources:** [config.html229-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L229-L243) [config.html1064-1067](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1064-L1067)

### SSH Key Setup

The system requires passwordless SSH from the API host to moOde. A collapsible help section ([config.html208-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L214)) provides the commands:

The setup uses `ed25519` keys and stores them in the default `~/.ssh/` location. For unattended operation, leave the passphrase empty.

**Sources:** [config.html208-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L214)

---

## Track Key Authentication

The track key is a shared secret used to protect administrative API endpoints. It functions as a simple bearer token sent via the `x-track-key` header.

**Sources:** [config.html224-227](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L224-L227) [config.html892-920](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L892-L920) [config.html953](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L953-L953)

### Track Key Workflow

1. User enters a unique secret in the **Track Key** field ([config.html224-227](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L224-L227))
2. The value is immediately cached to `localStorage.setItem('nowplaying.secret.trackKey', ...)` ([config.html953](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L953-L953))
3. On save, it's written to `now-playing.config.json` via `/config/runtime` POST
4. The `getTrackKey()` function ([config.html912-920](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L912-L920)) retrieves it for API calls, checking:
   * The config field value
   * localStorage cache
   * Legacy input elements (for backward compatibility)

All protected endpoints (save config, runtime checks, service control, etc.) require this header.

---

## Runtime Verification & Feature Gating

The runtime gate pattern prevents users from configuring features before verifying basic connectivity. This is enforced by the `applyRuntimeGate()` function ([config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890)).

### Runtime Verification Process

**Sources:** [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html1097](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1097-L1097)

The check performs:

1. SSH connectivity test to moOde host
2. Sudo permission verification
3. Path existence validation (music library root, USB mount, podcast root)
4. MPD connectivity test

Results are displayed via:

* Status pills (apiPill, moodePill) color changes ([config.html765-782](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L765-L782))
* Individual path "lights" (colored dots next to each field) ([config.html174-241](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L174-L241))
* Text status in `runtimeCheckStatus` div ([config.html250](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L250-L250))

**Blocked Cards:** All cards with the `gateCard` class ([config.html266-401](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L266-L401)) are styled as `.cfgCard.blocked` until verification succeeds. This applies grayscale filter, reduces opacity, and disables pointer events ([config.html36-37](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L36-L37)).

---

## Feature Toggles

The system uses checkbox toggles to enable/disable major subsystems. Each toggle controls related UI elements, API routes, and background processes.

### Feature Toggle Reference

| Toggle ID | Feature | Related Pages | Config Key |
| --- | --- | --- | --- |
| `featurePodcasts` | Podcast management | [4.4](/teacherguy2020/now-playing/4.4-podcast-management) | `config.features.podcasts` |
| `featureRadio` | Radio artwork behavior | [4.5](/teacherguy2020/now-playing/4.5-radio-stations) | `config.features.radio` |
| `featureRatings` | MPD sticker ratings | [5.3](/teacherguy2020/now-playing/5.3-ratings-and-favorites) | `config.features.ratings` |
| `featureAlexaSkill` | Alexa voice control | [6.1](/teacherguy2020/now-playing/6.1-alexa-voice-control) | `config.alexa.enabled` |
| `featureLastfm` | Vibe queue builder | [3.3](/teacherguy2020/now-playing/3.3-vibe-builder) | `lastfmApiKey` presence |
| `featurePushover` | Track notifications | N/A | `config.notifications.pushover` |
| `featureMpdscribbleControl` | Scrobble controls | N/A | `config.features.mpdscribbleControl` |
| `featureMoodeDisplayTakeover` | Display enhancement | [6.3](/teacherguy2020/now-playing/6.3-moode-display-control) | `config.features.moodeDisplayTakeover` |
| `motionArtToggle` | Animated artwork | [4.3](/teacherguy2020/now-playing/4.3-animated-art-system) | `config.features.motionArt` |
| `featureAlbumPersonnel` | Personnel display | [4.1](/teacherguy2020/now-playing/4.1-library-health-system) | `config.features.albumPersonnel` |

**Sources:** [config.html255-401](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L255-L401) [config.html1020-1033](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1020-L1033)

### Toggle UI Patterns

Each toggle implements a `sync*Ui()` function pattern:

**Example:** `syncPodcastsUi()` ([config.html802-812](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L802-L812)) disables the `pathPodcastRoot` input when podcasts are disabled, and updates hint text to reflect the state.

**Sources:** [config.html784-847](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L784-L847)

### Conditional Feature Loading

Some toggles require additional configuration before activation:

* **Last.fm**: Requires `lastfmApiKey` input and Python dependencies ([config.html291-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L291-L300))
* **Pushover**: Requires `pushoverToken` and `pushoverUser` ([config.html356-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L356-L386))
* **Alexa**: Requires `alexaDomain` and domain verification ([config.html304-336](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L304-L336))

These use a two-stage enable process:

1. Check the feature toggle
2. Fill in the required credentials
3. System validates prerequisites before fully activating

---

## Configuration Persistence

The system uses a **dual-layer storage model** for security and convenience.

**Sources:** [config.html942-956](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L942-L956) [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102) [config.html1143-1245](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1245)

### localStorage Secret Cache

The `bindSecretCache()` function ([config.html942-951](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L942-L951)) establishes automatic caching for sensitive fields:

This provides:

* **Instant restore** on page reload (no API call needed for secrets)
* **Privacy** (secrets never transmitted unless explicitly saved)
* **Convenience** (user doesn't re-type secrets every session)

**Sources:** [config.html942-956](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L942-L956)

### Server-Side Config JSON

The `saveCfg()` function ([config.html1143-1245](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1245)) constructs a hierarchical payload and POSTs to `/config/runtime`:

The backend writes this to `now-playing.config.json` and reloads the runtime configuration.

**Sources:** [config.html1143-1245](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1245)

### Configuration Load Sequence

On page load, `loadCfg()` ([config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102)) executes:

1. Fetch `GET /config/runtime`
2. Parse `j.config` (sanitized) and `j.fullConfig` (complete)
3. Populate network fields with server values or page-host defaults
4. Check localStorage for cached secrets; if found, use those instead
5. Render Alexa correction tables
6. Load ratings backup dropdown
7. Auto-run runtime verification check
8. Take a configuration snapshot via `markConfigSaved()` for dirty tracking

**Sources:** [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102)

---

## Save & Restart Workflow

The configuration save process includes optional service restart to apply changes immediately.

**Sources:** [config.html691-731](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L691-L731) [config.html1143-1245](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1245)

### Dirty State Tracking

The system tracks unsaved changes via snapshot comparison ([config.html733-763](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L733-L763)):

* `collectConfigSnapshot()` serializes all form fields to JSON
* `markConfigSaved()` stores this snapshot as `_savedConfigSnapshot`
* `refreshDirtyState()` compares current state to snapshot, sets `_isDirty` flag
* `confirmIfDirty()` prompts user before navigation if changes exist

This prevents accidental loss of configuration edits.

**Sources:** [config.html733-763](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L733-L763)

### Restart Modal

The modal ([config.html435-444](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L435-L444) [config.html691-731](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L691-L731)) offers two paths:

* **Restart services now**: POSTs to `/config/services/restart`, triggers `systemctl restart` via SSH
* **Later**: Closes modal; user must manually restart or changes take effect on next natural restart

For embedded contexts (when `config.html` is loaded in an iframe), the modal attempts to render in the parent window ([config.html694-717](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L694-L717)) to ensure visibility.

---

## Advanced Configuration: Full JSON Editor

An expandable "Advanced JSON" section ([config.html406-417](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L406-L417)) allows direct editing of the complete `now-playing.config.json` structure. This is useful for:

* Editing nested properties not exposed in the UI
* Bulk edits via copy/paste
* Debugging configuration issues

The **Format JSON** button ([config.html413](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L413-L413)) prettifies the JSON for readability. The **Save Full JSON** button ([config.html414](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L414-L414)) writes the entire textarea content to the config file without validation, so it requires caution.

**Sources:** [config.html406-417](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L406-L417)

---

## Service Control Examples

Several features provide direct service control via SSH:

### mpdscribble Control

When `featureMpdscribbleControl` is enabled ([config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289)):

* **Refresh** button checks service status via `systemctl is-active mpdscribble.service`
* **Start** button runs `systemctl start mpdscribble.service`
* **Stop** button runs `systemctl stop mpdscribble.service`

These actions execute on the moOde host via SSH ([config.html849-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L849-L883)).

**Sources:** [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) [config.html849-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L849-L883)

### Ratings Database Control

When `featureRatings` is enabled ([config.html339-354](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L339-L354)):

* **Check Ratings DB** verifies MPD sticker database exists
* **Backup Ratings DB** creates timestamped backup via SSH
* **Restore** applies selected backup to moOde

All operations use the track key for authentication ([config.html867-868](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L867-L868)).

**Sources:** [config.html339-354](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L339-L354)

---

## Configuration Flow Summary

**Sources:** [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102) [config.html1143-1245](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1245) [config.html691-731](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L691-L731)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/1.3-configuration-basics
