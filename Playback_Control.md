# Playback Control

# Playback Control

Relevant source files

* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page provides an overview of the playback control mechanisms available in the now-playing system. It covers the various interfaces for controlling playback, the backend API architecture that processes control commands, and the state synchronization mechanisms that keep all interfaces in sync.

For details on how now-playing data is fetched and enriched, see [Now Playing Display](/teacherguy2020/now-playing/5.1-now-playing-display). For rating and favorite management, see [Ratings & Favorites](/teacherguy2020/now-playing/5.3-ratings-and-favorites). For queue building workflows, see [Queue Management](/teacherguy2020/now-playing/3-queue-management).

---

## Control Interface Locations

The now-playing system exposes playback controls in multiple locations, each optimized for different usage patterns:

| Interface | Location | Primary Actions | Special Features |
| --- | --- | --- | --- |
| Hero Transport | `scripts/hero-transport.js` | Play/pause, next, prev, shuffle, repeat | Progress bar seeking, podcast skip buttons, motion art |
| Mobile Controller | `controller.html` | Full transport controls | Touch gestures, swipe navigation |
| Diagnostics | `config.html` (Diagnostics tab) | All actions + queue manipulation | Position jump, file-level control, metadata inspection |
| Alexa Voice | `alexa.html` configuration | Voice commands via skill | Natural language, "here" mode for local control |
| Radio Drawer | `scripts/hero-transport.js` favorites | Station selection, add to queue | Preview, favorite toggle, live indicator |

**Sources:** [scripts/hero-transport.js1-1500](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L1-L1500) [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html) [alexa.html1-193](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L1-L193) [radio.html1-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L1-L203)

---

## Backend API Architecture

All playback control commands flow through a centralized backend endpoint that translates high-level actions into MPD commands.

**Sources:** [src/routes/config.diagnostics.routes.mjs487-821](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L821) [scripts/hero-transport.js105-127](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L127) [moode-nowplaying-api.mjs208-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L208-L211)

---

## Playback Action Catalog

The `/config/diagnostics/playback` endpoint accepts a JSON payload with an `action` field. The following actions are supported:

### Basic Transport

| Action | MPD Command | Description | Special Behavior |
| --- | --- | --- | --- |
| `play` | `mpc play` | Start playback | Resumes from current position |
| `pause` | `mpc pause` | Pause playback | Maintains position |
| `toggle` | `mpc toggle` | Toggle play/pause | - |
| `next` | `mpc next` | Skip to next track | - |
| `prev` | `mpc prev` | Skip to previous track | - |
| `stop` | `mpc stop` | Stop playback | Resets position to start |

**Sources:** [src/routes/config.diagnostics.routes.mjs487-597](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L597)

### Mode Toggles

The `shuffle` action includes special logic for Alexa continuity. When random mode is turned **off** while an Alexa was-playing lifecycle is active, the system automatically primes MPD's current position to the remembered anchor position, enabling seamless resumption when the user switches back from Alexa to local playback.

**Sources:** [src/routes/config.diagnostics.routes.mjs494-550](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L494-L550)

### Queue Manipulation

| Action | Parameters | Description | Example Payload |
| --- | --- | --- | --- |
| `remove` | `position` (integer) | Remove track at position | `{ action: "remove", position: 3 }` |
| `clear` | - | Clear entire queue | `{ action: "clear" }` |
| `crop` | - | Remove all but current track | `{ action: "crop" }` |
| `playpos` | `position` (integer) | Jump to track position | `{ action: "playpos", position: 5 }` |
| `move` | `fromPosition`, `toPosition` | Reorder queue | `{ action: "move", fromPosition: 2, toPosition: 7 }` |
| `addfile` | `file` (string) | Append single track | `{ action: "addfile", file: "Music/song.flac" }` |
| `playfile` | `file` (string) | Add and play immediately | `{ action: "playfile", file: "Music/song.flac" }` |
| `addalbum` | `album`, `artist`, `mode` | Add full album | `{ action: "addalbum", album: "Continuum", artist: "John Mayer", mode: "replace" }` |

**Sources:** [src/routes/config.diagnostics.routes.mjs565-821](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L565-L821)

### Podcast Seeking

For podcast tracks, the hero transport UI renders special seek buttons:

These buttons appear in place of shuffle/repeat buttons when the current track is identified as a podcast.

**Sources:** [scripts/hero-transport.js444-450](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L444-L450)

---

## Hero Transport Controls

The hero transport section is the primary playback control interface, rendered at the top of `app.html` and `index.html`. It provides a rich, always-visible control surface.

### Transport Button Rendering

The transport controls are dynamically generated based on track type and playback state:

**Sources:** [scripts/hero-transport.js260-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L260-L456)

### Progress Bar and Seeking

For non-radio tracks with valid duration, a seekable progress bar is rendered:

The progress bar supports click-to-seek and drag-to-seek interactions. Position is calculated as a percentage of total duration and updated every 2 seconds during the polling cycle.

**Sources:** [scripts/hero-transport.js283-295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L283-L295) [scripts/hero-transport.js417-420](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L417-L420)

### Dynamic State Updates

The `updateHeroDynamic()` function provides fast state updates without full re-renders, minimizing flicker:

This optimization prevents visual disruption when only playback state (playing vs paused) or progress changes, while still allowing full re-renders when the track changes.

**Sources:** [scripts/hero-transport.js260-296](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L260-L296)

---

## Queue State Synchronization

Playback controls need access to current queue state to display correct button states (random on/off, repeat on/off) and enable queue-dependent features.

### Queue State Endpoint

The `GET /config/diagnostics/queue` endpoint provides a complete snapshot of queue state:

**Sources:** [src/routes/config.diagnostics.routes.mjs199-250](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L199-L250)

### Shared State Pattern

The hero transport maintains cached snapshots to minimize redundant API calls:

When the drawer or hero transport needs queue data, it reuses `lastQ` if still fresh, avoiding duplicate `/queue` fetches within the same polling cycle.

**Sources:** [scripts/hero-transport.js59-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L59-L60)

---

## Radio Favorites Drawer Integration

The hero transport includes an optional radio favorites drawer that provides one-click station playback:

Each station tile shows the station logo and includes buttons for:

* **Play now**: Replace queue and start playback immediately
* **Add to queue**: Append station to queue
* **Toggle favorite**: Add/remove from favorites list

**Sources:** [scripts/hero-transport.js542-751](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L542-L751) [radio.html1-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L1-L203)

---

## Alexa Voice Control Flow

Alexa playback commands follow a different path but ultimately invoke the same backend endpoints:

The "here" keyword forces local moOde playback. Without it, Alexa streams tracks directly to Echo speakers using AudioPlayer directives.

**Sources:** [alexa.html1-193](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L1-L193) [src/routes/config.diagnostics.routes.mjs487-821](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L821)

---

## Diagnostics Interface

The diagnostics page (`diagnostics.html` embedded in `app.html`) provides advanced playback controls for testing and troubleshooting:

| Diagnostic Action | Purpose | Use Case |
| --- | --- | --- |
| `trackmeta` | Fetch full metadata for a file | Inspect personnel, audio format, genre tags |
| `playfile` | Add specific file and play immediately | Jump to arbitrary track by path |
| `addalbum` with mode | Add album with queue strategy | Test append/replace/crop modes |
| Position jump (`playpos`) | Jump to arbitrary queue position | Test queue navigation |
| Queue inspection | View full queue with metadata | Verify queue builder output |

**Sources:** [src/routes/config.diagnostics.routes.mjs620-756](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L620-L756)

---

## Authentication

All playback control endpoints require the `x-track-key` header for authentication. The hero transport automatically fetches and caches the runtime key:

This key is then included in all `playback()` calls as the second parameter.

**Sources:** [scripts/hero-transport.js87-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L87-L103) [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114)

---

## Error Handling and Retry Logic

When a playback command fails with 401/403 (authentication error), the client automatically retries after refreshing the runtime key:

This pattern appears in multiple client-side functions (`playback`, `sendStationToQueue`, `loadRadioFavoritesList`) to handle transient authentication failures gracefully.

**Sources:** [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114) [scripts/hero-transport.js687-751](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L687-L751)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/5-playback-control
