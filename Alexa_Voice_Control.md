# Alexa Voice Control

# Alexa Voice Control

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This page documents the Alexa voice integration system, which allows users to control moOde playback and queue management through Amazon Alexa voice commands. The system includes an Alexa skill that communicates with the now-playing backend API, a correction system for handling voice recognition errors, and state management for seamless transitions between local and voice-controlled playback.

For general playback control concepts (independent of Alexa), see [Playback Control](/teacherguy2020/now-playing/5-playback-control). For queue management concepts, see [Queue Management](/teacherguy2020/now-playing/3-queue-management).

---

## System Purpose

The Alexa integration enables:

* **Voice-controlled playback**: Start albums, artists, playlists, or tracks by voice
* **Queue manipulation**: Build and modify the MPD queue without manual input
* **Playback mode control**: Toggle shuffle/repeat via voice
* **Metadata queries**: Ask "what's playing" to hear current track info
* **AI-powered vibe generation**: Trigger Last.fm vibe builds from current track
* **Correction mapping**: Fix persistent voice recognition errors for library items
* **Continuity preservation**: Maintain queue context when switching between Alexa and local playback

---

## Architecture Overview

**Sources:**

* [moode-nowplaying-api.mjs14-15](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L14-L15)
* [moode-nowplaying-api.mjs199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L199-L199)
* [alexa.html1-192](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L1-L192)
* [docs/03-alexa.md1-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L1-L163)

---

## Voice Command Flow

**Sources:**

* [moode-nowplaying-api.mjs14](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L14-L14)
* [src/routes/config.diagnostics.routes.mjs507-513](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L507-L513)
* [docs/03-alexa.md32-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L32-L163)

---

## Skill Configuration

### Invocation Name

The skill uses the invocation name **`mood audio`**. All commands begin with:

```
"Alexa, ask mood audio to <command>"
```

### Required Configuration Fields

Configuration is stored in `now-playing.config.json` under the `config.alexa` object:

| Field | Type | Purpose |
| --- | --- | --- |
| `enabled` | Boolean | Master toggle for Alexa integration |
| `publicDomain` | String | Public domain name for skill endpoint (e.g., `moode.example.com`) |
| `artistAliases` | Object | Map of misheard names to correct artist names |
| `albumAliases` | Object | Map of misheard names to correct album names |
| `playlistAliases` | Object | Map of misheard names to correct playlist names |

**Sources:**

* [alexa.html76-88](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L76-L88)
* [README.md77](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L77-L77)

---

## Interaction Model

The Alexa skill defines multiple intents for different voice command patterns.

### Core Intents

### Intent Details

| Intent | Primary Slots | Purpose |
| --- | --- | --- |
| `PlayArtistIntent` | `{artist}` | Play all tracks by specified artist |
| `PlayAlbumIntent` | `{album}` | Play specified album |
| `PlayPlaylistIntent` | `{playlist}` | Load and play specified playlist |
| `PlayTrackIntent` | `{track}` | Play specific song/track |
| `PlayAnythingIntent` | `{query}` | Generic query (artist/album/playlist auto-detection) |
| `PlayHereIntent` | `{query}` | Force playback on moOde (not Alexa speakers) |
| `NowPlayingIntent` | None | Report current track metadata |
| `ShuffleIntent` | `{state}` (on/off) | Toggle random mode |
| `RepeatIntent` | `{mode}` (on/off) | Toggle repeat mode |
| `RateTrackIntent` | `{rating}` (1-5) | Set MPD sticker rating for current track |
| `VibeThisSongIntent` | None | Build vibe queue from current track |
| `VibeThisSongHereIntent` | None | Build vibe queue and force play on moOde |
| `PlayMixIntent` | `{mixQuery}` | Create mixed queue from query |

**Sources:**

* [docs/03-alexa.md32-163](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L32-L163)

---

## Correction Maps

The correction system handles voice recognition errors by mapping misheard names to correct library entries.

### Map Structure

Each correction map is a JSON object stored in `config.alexa`:

### Lookup Flow

### UI Management

The `alexa.html` page provides:

* **JSON text areas**: Manual editing of correction maps
* **Save manual JSON edits**: Persist corrections to config file
* **Recently Heard lists**: Show recent voice commands with fix buttons
* **Quick fix workflow**: Click fix button next to misheard name → auto-populates correction → save

**Sources:**

* [alexa.html91-115](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L91-L115)
* [docs/03-alexa.md18-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L18-L27)

---

## Was-Playing State

The was-playing state preserves queue context when transitioning between Alexa-controlled playback and local control.

### State Fields

| Field | Type | Purpose |
| --- | --- | --- |
| `active` | Boolean | Whether Alexa mode is currently active |
| `removedPos0` | Number | Zero-based position in queue before Alexa command |
| `token` | String | Alexa session token (encodes position) |
| `setAt` | Number | Timestamp when state was set (milliseconds) |

### State Lifecycle

### Continuity Anchor Logic

When shuffle is toggled **off** during active Alexa mode, the system restores the pre-Alexa queue position:

### Token Format

Alexa tokens encode queue positions in base64:

```
moode-track:<base64-encoded-json>
```

Example decoding logic:

**Sources:**

* [src/routes/config.diagnostics.routes.mjs174-187](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L174-L187)
* [src/routes/config.diagnostics.routes.mjs507-543](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L507-L543)
* [scripts/hero-transport.js129-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L129-L137)

---

## Local vs Remote Playback

The **"here"** keyword determines playback target.

### Behavior Matrix

| Command Pattern | Effect |
| --- | --- |
| `"play artist John Mayer"` | Builds queue, Alexa decides playback target (may use Alexa speakers) |
| `"play artist John Mayer here"` | Builds queue **and forces MPD playback** on moOde system |
| `"vibe this song"` | Builds vibe queue, Alexa decides playback target |
| `"vibe this song here"` | Builds vibe queue **and forces MPD playback** |

### Intent Routing

**Sources:**

* [docs/03-alexa.md153-160](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L153-L160)
* [docs/03-alexa.md108-119](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L108-L119)

---

## API Endpoints

### Primary Endpoint: `/track`

**Gated by:** `ENABLE_ALEXA` environment variable

**Method:** GET

**Query Parameters:**

| Parameter | Type | Required | Purpose |
| --- | --- | --- | --- |
| `intent` | String | Yes | Alexa intent name |
| `artist` | String | Conditional | Artist slot value (for PlayArtistIntent) |
| `album` | String | Conditional | Album slot value (for PlayAlbumIntent) |
| `playlist` | String | Conditional | Playlist slot value (for PlayPlaylistIntent) |
| `track` | String | Conditional | Track slot value (for PlayTrackIntent) |
| `query` | String | Conditional | Generic query (for PlayAnythingIntent) |
| `rating` | String | Conditional | Rating value 1-5 (for RateTrackIntent) |
| `state` | String | Conditional | on/off (for ShuffleIntent) |
| `mode` | String | Conditional | on/off (for RepeatIntent) |

**Response Format:**

### Was-Playing Endpoints

#### GET `/alexa/was-playing`

**Query Parameters:**

| Parameter | Type | Default | Purpose |
| --- | --- | --- | --- |
| `maxAgeMs` | Number | 21600000 (6 hours) | Max age for active state |

**Response:**

#### POST `/alexa/was-playing`

**Body:**

### Heard History Endpoints

#### GET `/alexa/heard/artists`

#### GET `/alexa/heard/albums`

#### GET `/alexa/heard/playlists`

Returns recent voice command results for correction UI.

#### POST `/alexa/heard/clear-artists`

#### POST `/alexa/heard/clear-albums`

#### POST `/alexa/heard/clear-playlists`

Clears respective heard history.

**Sources:**

* [moode-nowplaying-api.mjs14-15](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L14-L15)
* [scripts/hero-transport.js129-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L129-L137)

---

## Configuration UI (`alexa.html`)

### Page Layout

### Workflow: Fixing Misheard Names

1. **Trigger Alexa command**: "Alexa, ask mood audio to play artist john mayor"
2. **Check Recently Heard**: Open `alexa.html` → Recently Heard → Artists section
3. **Click fix button**: Next to "john mayor" entry
4. **Review correction**: Artist Aliases textarea now shows: `"john mayor": "John Mayer"`
5. **Save**: Click "Save manual JSON edits"
6. **Retry**: Issue same voice command → now correctly resolves

**Sources:**

* [alexa.html73-187](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L73-L187)
* [docs/03-alexa.md18-27](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L18-L27)

---

## UI State: Alexa Mode

When Alexa is active, UI surfaces adjust their behavior:

### Hero Transport Changes

| Normal Mode | Alexa Mode |
| --- | --- |
| Progress bar visible | Progress bar hidden |
| Full transport controls | Shuffle button only |
| Queue head is "now playing" | Queue head is "queued next" |
| Star ratings visible | Star ratings hidden |

### Detection Logic

**Sources:**

* [scripts/hero-transport.js326-328](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L326-L328)
* [scripts/hero-transport.js399-401](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L399-L401)
* [scripts/hero-transport.js439-442](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L439-L442)

---

## Common Patterns

### Pattern: Voice Command with Correction

### Pattern: Continuity Restore on Shuffle Off

**Sources:**

* [src/routes/config.diagnostics.routes.mjs494-543](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L494-L543)
* [scripts/hero-transport.js129-137](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L129-L137)

---

## Environment Configuration

### Required Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `ENABLE_ALEXA` | `0` | Enable Alexa integration (set to `1` to activate) |

### Runtime Configuration Path

The system reads and writes Alexa config at:

```
config/now-playing.config.json
```

Under the `config.alexa` key:

**Sources:**

* [moode-nowplaying-api.mjs199](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L199-L199)
* [src/routes/config.diagnostics.routes.mjs172](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L172-L172)

---

## Troubleshooting

### Symptom: Voice commands not working

**Check:**

1. Verify `ENABLE_ALEXA=1` in environment
2. Confirm public domain is accessible from internet
3. Test `/track` endpoint manually: `curl -v http://localhost:3101/track?intent=NowPlayingIntent`
4. Check PM2 logs for authentication errors

### Symptom: Artist/album not found

**Fix:**

1. Open `alexa.html`
2. Check "Recently Heard" → Artists/Albums section
3. Find failed command entry
4. Click "Fix" button to add correction
5. Retry voice command

### Symptom: Queue position not restored after Alexa

**Check:**

1. Verify was-playing state exists: `curl http://localhost:3101/alexa/was-playing`
2. Confirm `active: true` and `removedPos0` field present
3. Check that shuffle toggle triggers continuity logic in [src/routes/config.diagnostics.routes.mjs507-543](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L507-L543)

### Symptom: Alexa plays on Echo instead of moOde

**Fix:**
Add **"here"** to voice command:

* ❌ "Alexa, ask mood audio to play artist John Mayer"
* ✅ "Alexa, ask mood audio to play artist John Mayer **here**"

**Sources:**

* [docs/03-alexa.md153-160](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md#L153-L160)
* [README.md77-91](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L77-L91)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/6.1-alexa-voice-control
