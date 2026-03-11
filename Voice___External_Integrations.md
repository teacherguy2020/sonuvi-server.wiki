# Voice & External Integrations

# Voice & External Integrations

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)

This page covers the three major external integration systems: Alexa voice control, YouTube audio streaming, and moOde display control. These integrations allow the now-playing system to extend beyond traditional web UIs into voice interaction, cloud streaming, and hardware display management.

**Scope:**

* Alexa skill architecture, intent handling, and correction maps
* YouTube proxy system, yt-dlp integration, and playlist expansion
* moOde display push actions, SSH-based configuration, and wake-on-play logic

**Related pages:**

* For radio station integration, see [Radio Stations](/teacherguy2020/now-playing/4.5-radio-stations)
* For podcast RSS integration, see [Podcast Management](/teacherguy2020/now-playing/4.4-podcast-management)
* For API architecture details, see [Backend API](/teacherguy2020/now-playing/8-backend-api)

---

## Alexa Voice Control

The Alexa integration enables voice commands to control moOde playback through an Alexa skill. The skill uses a custom interaction model with multiple intents for playing artists, albums, playlists, and controlling transport.

### Architecture Overview

**Sources:** [README.md5-7](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L5-L7) [alexa.html1-192](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L1-L192) [docs/03-alexa.md1-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L1-L163)

### Interaction Model & Intents

The Alexa skill uses a custom interaction model with multiple intent types. Each intent handles specific voice command patterns.

| Intent Name | Purpose | Example Utterances |
| --- | --- | --- |
| `NowPlayingIntent` | Query current track | "what's playing", "what song is this" |
| `PlayArtistIntent` | Play tracks by artist | "play artist John Mayer", "play music by Diana Krall" |
| `PlayAlbumIntent` | Play specific album | "play album Continuum", "start the album called Blue" |
| `PlayPlaylistIntent` | Load playlist | "play playlist Chill Mix", "start my playlist Jazz" |
| `PlayHereIntent` | Force local playback | "play John Mayer here", "play playlist Chill Mix here" |
| `VibeThisSongIntent` | Generate Last.fm vibe | "vibe this song", "build a vibe from this track" |
| `ShuffleIntent` | Toggle shuffle | "shuffle on", "turn shuffle off" |
| `RepeatIntent` | Toggle repeat | "repeat on", "repeat mode off" |
| `RateTrackIntent` | Rate current track | "rate this five stars", "thumbs up" |

**Sources:** [docs/03-alexa.md32-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L32-L163) [alexa.html144-184](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L144-L184)

### Configuration Interface

The `alexa.html` page provides UI for managing Alexa settings:

**Key configuration fields:**

| Field | Location | Purpose |
| --- | --- | --- |
| `config.alexa.enabled` | Runtime config JSON | Master enable/disable toggle |
| `config.alexa.publicDomain` | Runtime config JSON | Public-facing domain for skill endpoint |
| `config.alexa.corrections.artistAliases` | Runtime config JSON | Map of misheard → correct artist names |
| `config.alexa.corrections.albumAliases` | Runtime config JSON | Map of misheard → correct album names |
| `config.alexa.corrections.playlistAliases` | Runtime config JSON | Map of misheard → correct playlist names |

**Sources:** [alexa.html74-135](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L74-L135) [docs/03-alexa.md7-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L7-L27)

### Correction Maps Workflow

Alexa voice recognition frequently mishears artist/album/playlist names. The correction map system provides manual override mappings.

**Fix workflow:**

1. Voice command fails or plays wrong content
2. Check "Recently Heard" lists in `alexa.html`
3. Add correction entry: `{"heard": "Correct"}`
4. Click "Save manual JSON edits"
5. Retry voice command

**Sources:** [alexa.html91-116](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L91-L116) [docs/03-alexa.md19-23](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L19-L23)

### Was-Playing State

The "was-playing" state enables Alexa to query what was recently playing on the system, even if playback has stopped. This supports follow-up commands like "vibe this song" after the music has paused.

**API endpoint:** `/alexa/was-playing?maxAgeMs=21600000`

**Behavior:**

* Returns the most recent track state within the specified age window (default: 6 hours)
* Used by `loadAlexaWasPlaying()` function in hero transport
* Stores snapshot of track metadata, not live playback state

**Frontend integration:**

**Sources:** [scripts/hero-transport.js129-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L129-L137) [docs/03-alexa.md28-29](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L28-L29)

### Alexa Mode Queue Behavior

When Alexa initiates playback, the system enters "Alexa mode" which changes queue display behavior:

* Queue head (position 0) represents the track queued to play next
* Different from normal mode where queue head is the currently playing track
* UI detects Alexa mode via `np.alexaMode` flag
* Special handling in hero transport for transport controls

**Sources:** [scripts/hero-transport.js326-402](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L326-L402) [docs/03-alexa.md28-29](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L28-L29)

---

## YouTube Integration

The YouTube integration allows queuing YouTube audio streams to MPD without requiring AirPlay or browser-based playback. It uses a proxy system that resolves YouTube URLs via `yt-dlp` and streams audio through the backend.

### YouTube Proxy Architecture

**Sources:** [docs/17-youtube.md1-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L1-L38) [README.md88](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L88-L88)

### YouTube Tab UI Controls

The YouTube tab (`youtube.html` embedded in `app.html`) provides controls for searching, resolving, expanding playlists, and queuing tracks.

| Control | Purpose | Backend Endpoint |
| --- | --- | --- |
| Search field | Query YouTube by text | `POST /youtube/search` |
| "Playlists only" checkbox | Filter search to playlists | `POST /youtube/search?type=playlist` |
| URL input | Direct YouTube URL entry | N/A (client-side) |
| "Resolve" button | Fetch metadata for URL | `POST /youtube/resolve` |
| "Expand" button | Expand playlist into tracks | `POST /youtube/expand` |
| Track checkboxes | Select tracks to queue | N/A (client-side) |
| "Select all" button | Toggle all selectable tracks | N/A (client-side) |
| "Send to moOde" button | Queue selected tracks | `POST /youtube/send` or direct MPD |

**Queue modes:**

* **Append**: Add tracks after current queue
* **Crop**: Keep playing track, remove queue tail, add new tracks
* **Replace**: Clear queue and start from selected tracks

**Sources:** [docs/17-youtube.md14-28](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L14-L28)

### yt-dlp Stream Resolution

The backend uses `yt-dlp` to resolve YouTube video URLs into streamable audio URLs. This process involves:

1. **Resolve request**: Frontend sends YouTube URL to `/youtube/resolve`
2. **Cache check**: Backend checks 45-minute resolve cache
3. **yt-dlp invocation**: If cache miss, spawn `yt-dlp` worker (max 2 concurrent)
4. **Format selection**: Extract audio-only stream URL (prefer opus/m4a)
5. **Cache storage**: Store resolved URL with TTL
6. **Proxy URL generation**: Return proxy URL like `/youtube/proxy/:id`

**Worker concurrency:**

* Maximum 2 concurrent `yt-dlp` processes
* Additional requests queue until worker slot available
* Prevents resource exhaustion from parallel resolve requests

**Sources:** [docs/17-youtube.md1-12](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L1-L12)

### Playlist Expansion Workflow

**Filtered tracks:**

* `[Deleted video]` entries are automatically unchecked and disabled
* `[Private video]` entries are automatically unchecked and disabled
* "Select all" button only toggles selectable rows

**Sources:** [docs/17-youtube.md29-34](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L29-L34)

### Proxy Streaming Flow

When MPD plays a YouTube track, it requests the proxy URL which triggers live stream extraction:

**Caching strategy:**

* Resolved stream URLs cached for 45 minutes
* Avoids repeated `yt-dlp` invocations for same video
* Cache miss triggers fresh resolve on-demand
* TTL prevents stale URL playback failures

**Sources:** [docs/17-youtube.md12-13](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L12-L13)

### Metadata Handling

YouTube tracks queued to MPD carry special metadata that affects now-playing display:

| Metadata Field | Source | Used For |
| --- | --- | --- |
| `title` | YouTube video title | Now-playing title display |
| `artist` | YouTube channel name | Artist field in UI |
| `album` | N/A (empty or "YouTube") | Album field |
| `albumArtUrl` | YouTube thumbnail URL | Album art display |
| `shareUrl` | Original YouTube URL | Share link in now-playing |
| `isYoutube` | Flag set by backend | Special UI behavior |

**UI detection:**

* Frontend detects YouTube tracks via `np.isYoutube` flag or URL pattern matching
* Shows "YouTube Audio Stream" label in hero transport
* Share links point to YouTube page instead of Apple Music

**Sources:** [docs/17-youtube.md35-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L35-L38) [scripts/hero-transport.js327-328](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L327-L328)

---

## moOde Display Control

The moOde display control system enables pushing display configurations from the now-playing UI to the moOde hardware display. This uses SSH to modify the moOde `.xinitrc` file, which controls what URL the Chromium kiosk browser loads.

### Push-to-moOde Architecture

**Sources:** [README.md32-55](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L55) [docs/14-display-enhancement.md1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/14-display-enhancement.md#L1-L50)

### Display Router (display.html)

The `display.html` page acts as a smart router that reads stored state and switches between different display modes.

**Router behavior:**

1. `display.html` loads in Chromium on moOde display
2. Reads last-pushed mode from backend (Player/Peppy/Kiosk)
3. Redirects to appropriate renderer HTML
4. Applies `?kiosk=1` query parameter for fullscreen layout

**URL patterns:**

* **Router entry point:** `http://<host>:8101/display.html?kiosk=1`
* **Player mode:** Redirects to `player.html?kiosk=1`
* **Peppy mode:** Redirects to `peppy.html?kiosk=1`
* **Kiosk mode:** Redirects to `kiosk.html`

**moOde configuration path:**

* Navigate to: **Configure → Peripherals → Local display → Web UI target URL**
* Set to: `http://<now-playing-host>:8101/display.html?kiosk=1`

**Sources:** [README.md32-48](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L48)

### SSH-Based .xinitrc Modification

The backend uses SSH to remotely modify the `.xinitrc` file on the moOde host. This file controls which URL Chromium loads at startup.

**Target file:** `/home/moode/.xinitrc` on moOde host

**Modification pattern:**

**SSH command sequence:**

1. Backup current `.xinitrc` to `.xinitrc.bak.<timestamp>`
2. Read current file contents
3. Replace `--app=` line with new URL
4. Write modified contents back to `.xinitrc`
5. Kill existing Chromium process (moOde will auto-restart it)

**Verification commands:**

**Sources:** [README.md49-54](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L49-L54)

### Mode Persistence

Each push action stores the selected mode in backend state so `display.html` can restore it across reboots.

**Storage locations:**

| Mode | Storage File | Key Field |
| --- | --- | --- |
| Player | `data/player-last-push.json` | `{ mode: "player", timestamp: ... }` |
| Peppy | `data/peppy-last-push.json` | `{ profile: {...}, timestamp: ... }` |
| Kiosk | `data/kiosk-last-push.json` | `{ layout: {...}, timestamp: ... }` |

**Push button actions:**

**Sources:** [README.md32-48](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L48)

### Wake-on-Play Fix

The moOde watchdog monitors playback state to wake the display when music starts. When using an external now-playing URL, the default watchdog logic breaks because it queries a non-existent endpoint.

**Problem:**

* moOde watchdog script: `/var/www/daemon/watchdog.sh`
* Original query: `http://<local_display_host>/command/?cmd=get_output_format`
* For external host (e.g., `10.0.0.233:8101`), this returns `404`
* False-positive wake triggers or inconsistent blanking

**Fix applied:**

* Patched watchdog to query: `http://<host>:3101/now-playing`
* Wake logic checks: `state == "play"`
* Preserves wake-on-play with external display URL

**Patch location:**

* File: `/var/www/daemon/watchdog.sh` on moOde host
* Backup: `/var/www/daemon/watchdog.sh.bak.<timestamp>`

**Verification:**

**Sources:** [docs/15-moode-remote-display-blanking-fix.md1-47](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md#L1-L47)

---

## Integration Summary Table

| Integration | Primary Files | Key API Routes | External Dependencies |
| --- | --- | --- | --- |
| **Alexa** | `alexa.html`, `alexa/interaction-model.v2.json` | `/alexa/intent`, `/alexa/was-playing` | Amazon Alexa Service |
| **YouTube** | `youtube.html`, YouTube proxy worker | `/youtube/search`, `/youtube/resolve`, `/youtube/proxy/:id` | yt-dlp, ffmpeg, YouTube API |
| **moOde Display** | `display.html`, `player.html`, `peppy.html`, `kiosk.html` | `/config/runtime-admin/push-player`, `/config/runtime-admin/push-peppy`, `/config/runtime-admin/push-kiosk` | SSH access to moOde host |

**Sources:** [README.md1-153](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L1-L153) [docs/03-alexa.md1-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L1-L163) [docs/17-youtube.md1-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md#L1-L38) [docs/15-moode-remote-display-blanking-fix.md1-47](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md#L1-L47)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/6-voice-and-external-integrations
