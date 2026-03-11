sqlite3 /var/local/www/db/moode-sqlite3.db \
  "select value from cfg_system where param='wake_display';"
```

**Sources:** [docs/15-moode-remote-display-blanking-fix.md:1-47]()

---

## Integration Summary Table

| Integration | Primary Files | Key API Routes | External Dependencies |
|------------|---------------|----------------|----------------------|
| **Alexa** | `alexa.html`, `alexa/interaction-model.v2.json` | `/alexa/intent`, `/alexa/was-playing` | Amazon Alexa Service |
| **YouTube** | `youtube.html`, YouTube proxy worker | `/youtube/search`, `/youtube/resolve`, `/youtube/proxy/:id` | yt-dlp, ffmpeg, YouTube API |
| **moOde Display** | `display.html`, `player.html`, `peppy.html`, `kiosk.html` | `/config/runtime-admin/push-player`, `/config/runtime-admin/push-peppy`, `/config/runtime-admin/push-kiosk` | SSH access to moOde host |

**Sources:** [README.md:1-153](), [docs/03-alexa.md:1-163](), [docs/17-youtube.md:1-38](), [docs/15-moode-remote-display-blanking-fix.md:1-47]()

# Alexa Voice Control




This page documents the Alexa voice integration system, which allows users to control moOde playback and queue management through Amazon Alexa voice commands. The system includes an Alexa skill that communicates with the now-playing backend API, a correction system for handling voice recognition errors, and state management for seamless transitions between local and voice-controlled playback.

For general playback control concepts (independent of Alexa), see [Playback Control](#5). For queue management concepts, see [Queue Management](#3).

---

## System Purpose

The Alexa integration enables:

- **Voice-controlled playback**: Start albums, artists, playlists, or tracks by voice
- **Queue manipulation**: Build and modify the MPD queue without manual input
- **Playback mode control**: Toggle shuffle/repeat via voice
- **Metadata queries**: Ask "what's playing" to hear current track info
- **AI-powered vibe generation**: Trigger Last.fm vibe builds from current track
- **Correction mapping**: Fix persistent voice recognition errors for library items
- **Continuity preservation**: Maintain queue context when switching between Alexa and local playback

---

## Architecture Overview

```mermaid
graph TB
    User["User<br/>(Voice Command)"]
    AlexaService["Amazon Alexa Service"]
    AlexaSkill["Custom Skill<br/>Invocation: 'mood audio'"]
    SkillEndpoint["Skill Endpoint<br/>(Public Domain)"]
    
    subgraph "now-playing Backend :3101"
        TrackRoute["/track<br/>(GET - gated by ENABLE_ALEXA)"]
        AlexaRoutes["/alexa/*<br/>Routes"]
        WasPlayingGet["/alexa/was-playing<br/>(GET)"]
        WasPlayingPost["/alexa/was-playing<br/>(POST)"]
        HeardRoutes["/alexa/heard/*<br/>(Correction Tracking)"]
        
        CorrectionMaps["Correction Maps<br/>(artistAliases, albumAliases,<br/>playlistAliases)"]
        WasPlayingState["Was-Playing State<br/>(active, removedPos0, token)"]
        HeardHistory["Heard History<br/>(artists, albums, playlists)"]
    end
    
    subgraph "moOde/MPD"
        MPDQueue["MPD Queue"]
        MPDPlayback["MPD Playback State"]
    end
    
    subgraph "Configuration"
        ConfigJSON["now-playing.config.json<br/>(config.alexa)"]
        AlexaHTML["alexa.html<br/>(UI)"]
    end
    
    User --> AlexaService
    AlexaService --> AlexaSkill
    AlexaSkill --> SkillEndpoint
    SkillEndpoint --> TrackRoute
    SkillEndpoint --> AlexaRoutes
    
    TrackRoute --> CorrectionMaps
    TrackRoute --> MPDQueue
    WasPlayingGet --> WasPlayingState
    WasPlayingPost --> WasPlayingState
    HeardRoutes --> HeardHistory
    
    CorrectionMaps --> ConfigJSON
    WasPlayingState --> MPDPlayback
    
    AlexaHTML --> AlexaRoutes
    AlexaHTML --> ConfigJSON
    
    style TrackRoute fill:#e74c3c
    style CorrectionMaps fill:#f39c12
    style WasPlayingState fill:#3498db
```

**Sources:**
- [moode-nowplaying-api.mjs:14-15]()
- [moode-nowplaying-api.mjs:199]()
- [alexa.html:1-192]()
- [docs/03-alexa.md:1-163]()

---

## Voice Command Flow

```mermaid
sequenceDiagram
    participant User
    participant Alexa as "Alexa Service"
    participant Skill as "Custom Skill"
    participant Backend as "/track Endpoint"
    participant Corrections as "Correction Maps"
    participant MPD as "MPD"
    participant WasPlaying as "Was-Playing State"
    
    User->>Alexa: "Alexa, ask mood audio to play artist John Mayer"
    Alexa->>Skill: Intent: PlayArtistIntent<br/>Slot: artist="john mayer"
    Skill->>Backend: GET /track?intent=PlayArtist&artist=john+mayer
    
    Backend->>Corrections: Lookup "john mayer"<br/>in artistAliases
    alt Correction exists
        Corrections-->>Backend: "John Mayer" (canonical)
    else No correction
        Corrections-->>Backend: Use "john mayer" as-is
    end
    
    Backend->>MPD: mpc find artist "John Mayer"
    MPD-->>Backend: Track list
    
    alt Tracks found
        Backend->>WasPlaying: Store removed position<br/>(if replacing queue)
        Backend->>MPD: mpc clear<br/>mpc add <tracks><br/>mpc play
        Backend-->>Skill: 200 OK<br/>{ ok: true, action: "play", found: true }
        Skill-->>Alexa: Response: "Playing John Mayer"
        Alexa-->>User: Voice feedback
    else No tracks found
        Backend-->>Skill: 200 OK<br/>{ ok: false, found: false, heard: "john mayer" }
        Skill-->>Alexa: Response: "Artist not found"
        Alexa-->>User: Voice feedback
    end
```

**Sources:**
- [moode-nowplaying-api.mjs:14]()
- [src/routes/config.diagnostics.routes.mjs:507-513]()
- [docs/03-alexa.md:32-163]()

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
|-------|------|---------|
| `enabled` | Boolean | Master toggle for Alexa integration |
| `publicDomain` | String | Public domain name for skill endpoint (e.g., `moode.example.com`) |
| `artistAliases` | Object | Map of misheard names to correct artist names |
| `albumAliases` | Object | Map of misheard names to correct album names |
| `playlistAliases` | Object | Map of misheard names to correct playlist names |

**Sources:**
- [alexa.html:76-88]()
- [README.md:77]()

---

## Interaction Model

The Alexa skill defines multiple intents for different voice command patterns.

### Core Intents

```mermaid
graph LR
    subgraph "Playback Intents"
        PlayArtist["PlayArtistIntent<br/>play artist {artist}"]
        PlayAlbum["PlayAlbumIntent<br/>play album {album}"]
        PlayPlaylist["PlayPlaylistIntent<br/>play playlist {playlist}"]
        PlayTrack["PlayTrackIntent<br/>play song {track}"]
        PlayAnything["PlayAnythingIntent<br/>play {query}"]
    end
    
    subgraph "Control Intents"
        NowPlaying["NowPlayingIntent<br/>what's playing"]
        Shuffle["ShuffleIntent<br/>shuffle {state}"]
        Repeat["RepeatIntent<br/>repeat {mode}"]
        RateTrack["RateTrackIntent<br/>rate this {rating}"]
    end
    
    subgraph "Advanced Intents"
        PlayHere["PlayHereIntent<br/>play {query} here"]
        Vibe["VibeThisSongIntent<br/>vibe this song"]
        VibeHere["VibeThisSongHereIntent<br/>vibe this song here"]
        PlayMix["PlayMixIntent<br/>play a mix of {mixQuery}"]
    end
    
    PlayArtist --> Backend["/track Endpoint"]
    PlayAlbum --> Backend
    PlayPlaylist --> Backend
    PlayTrack --> Backend
    PlayAnything --> Backend
    NowPlaying --> Backend
    Shuffle --> Backend
    Repeat --> Backend
    RateTrack --> Backend
    PlayHere --> Backend
    Vibe --> Backend
    VibeHere --> Backend
    PlayMix --> Backend
    
    style PlayHere fill:#3498db
    style Vibe fill:#f39c12
    style VibeHere fill:#f39c12
```

### Intent Details

| Intent | Primary Slots | Purpose |
|--------|--------------|---------|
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
- [docs/03-alexa.md:32-163]()

---

## Correction Maps

The correction system handles voice recognition errors by mapping misheard names to correct library entries.

### Map Structure

Each correction map is a JSON object stored in `config.alexa`:

```javascript
{
  "config": {
    "alexa": {
      "artistAliases": {
        "john mayor": "John Mayer",
        "diana crawl": "Diana Krall"
      },
      "albumAliases": {
        "continuum": "Continuum",
        "look of love": "The Look of Love"
      },
      "playlistAliases": {
        "chill mix": "Chill Mix"
      }
    }
  }
}
```

### Lookup Flow

```mermaid
graph TB
    VoiceInput["Voice Input<br/>(e.g., 'john mayor')"]
    NormalizeHeard["Normalize Heard Name<br/>(lowercase, trim)"]
    CheckAlias["Check Correction Map<br/>(artistAliases, albumAliases,<br/>playlistAliases)"]
    
    AliasFound{Alias Found?}
    UseCanonical["Use Canonical Name<br/>(e.g., 'John Mayer')"]
    UseAsIs["Use As-Is<br/>(e.g., 'john mayor')"]
    
    QueryMPD["Query MPD<br/>(mpc find artist/album)"]
    RecordHeard["Record to Heard History<br/>(/alexa/heard/*)"]
    
    VoiceInput --> NormalizeHeard
    NormalizeHeard --> CheckAlias
    CheckAlias --> AliasFound
    
    AliasFound -->|Yes| UseCanonical
    AliasFound -->|No| UseAsIs
    
    UseCanonical --> QueryMPD
    UseAsIs --> QueryMPD
    QueryMPD --> RecordHeard
    
    style CheckAlias fill:#f39c12
    style UseCanonical fill:#2ecc71
```

### UI Management

The `alexa.html` page provides:

- **JSON text areas**: Manual editing of correction maps
- **Save manual JSON edits**: Persist corrections to config file
- **Recently Heard lists**: Show recent voice commands with fix buttons
- **Quick fix workflow**: Click fix button next to misheard name → auto-populates correction → save

**Sources:**
- [alexa.html:91-115]()
- [docs/03-alexa.md:18-27]()

---

## Was-Playing State

The was-playing state preserves queue context when transitioning between Alexa-controlled playback and local control.

### State Fields

| Field | Type | Purpose |
|-------|------|---------|
| `active` | Boolean | Whether Alexa mode is currently active |
| `removedPos0` | Number | Zero-based position in queue before Alexa command |
| `token` | String | Alexa session token (encodes position) |
| `setAt` | Number | Timestamp when state was set (milliseconds) |

### State Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Inactive: System start
    
    Inactive --> Active: Alexa command<br/>(play artist/album/playlist)
    Active --> Active: Additional Alexa commands
    Active --> Inactive: User toggles shuffle off<br/>(triggers continuity restore)
    Active --> Inactive: State expires<br/>(maxAgeMs exceeded)
    
    note right of Active
        State stored:
        - removedPos0
        - token
        - setAt timestamp
    end note
    
    note right of Inactive
        Queue restored to
        remembered position
    end note
```

### Continuity Anchor Logic

When shuffle is toggled **off** during active Alexa mode, the system restores the pre-Alexa queue position:

```mermaid
sequenceDiagram
    participant User
    participant UI as "UI (hero-transport.js)"
    participant API as "/config/diagnostics/playback"
    participant WasPlaying as "Was-Playing State"
    participant MPD
    
    User->>UI: Click shuffle button<br/>(toggle off)
    UI->>API: POST { action: "shuffle" }
    
    API->>WasPlaying: getAlexaWasPlaying()
    WasPlaying-->>API: { active: true, removedPos0: 5 }
    
    alt Alexa mode active and shuffle -> off
        API->>MPD: mpc random off
        API->>MPD: mpc play <removedPos0 + 1>
        Note over API,MPD: Prime queue position<br/>without starting playback
        API-->>UI: { randomOn: false, primedPos: 6 }
    else Normal toggle
        API->>MPD: mpc random off
        API-->>UI: { randomOn: false }
    end
```

### Token Format

Alexa tokens encode queue positions in base64:

```
moode-track:<base64-encoded-json>
```

Example decoding logic:

```javascript
function pos0FromAlexaToken(tokenRaw) {
  const s = String(tokenRaw || '').trim();
  if (!s || !s.startsWith('moode-track:')) return null;
  
  const b64 = s.slice('moode-track:'.length);
  const pad = b64.length % 4 ? '='.repeat(4 - (b64.length % 4)) : '';
  const json = Buffer.from((b64 + pad).replace(/-/g, '+').replace(/_/g, '/'), 'base64').toString('utf8');
  const obj = JSON.parse(json || '{}');
  const n = Number(obj?.pos0);
  
  return Number.isFinite(n) ? Math.max(0, Math.floor(n)) : null;
}
```

**Sources:**
- [src/routes/config.diagnostics.routes.mjs:174-187]()
- [src/routes/config.diagnostics.routes.mjs:507-543]()
- [scripts/hero-transport.js:129-137]()

---

## Local vs Remote Playback

The **"here"** keyword determines playback target.

### Behavior Matrix

| Command Pattern | Effect |
|-----------------|--------|
| `"play artist John Mayer"` | Builds queue, Alexa decides playback target (may use Alexa speakers) |
| `"play artist John Mayer here"` | Builds queue **and forces MPD playback** on moOde system |
| `"vibe this song"` | Builds vibe queue, Alexa decides playback target |
| `"vibe this song here"` | Builds vibe queue **and forces MPD playback** |

### Intent Routing

```mermaid
graph TB
    VoiceCommand["Voice Command"]
    
    WithHere{Contains<br/>'here'?}
    PlayHereIntent["PlayHereIntent<br/>(force local)"]
    VibeHereIntent["VibeThisSongHereIntent<br/>(force local)"]
    
    StandardIntent["Standard Intent<br/>(Alexa decides)"]
    
    VoiceCommand --> WithHere
    WithHere -->|Yes| PlayHereIntent
    WithHere -->|Yes| VibeHereIntent
    WithHere -->|No| StandardIntent
    
    PlayHereIntent --> ForceLocal["Force Local Playback<br/>(mpc play)"]
    VibeHereIntent --> ForceLocal
    StandardIntent --> AlexaControl["Alexa Controls Target"]
    
    style ForceLocal fill:#2ecc71
```

**Sources:**
- [docs/03-alexa.md:153-160]()
- [docs/03-alexa.md:108-119]()

---

## API Endpoints

### Primary Endpoint: `/track`

**Gated by:** `ENABLE_ALEXA` environment variable

**Method:** GET

**Query Parameters:**

| Parameter | Type | Required | Purpose |
|-----------|------|----------|---------|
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

```json
{
  "ok": true,
  "action": "play",
  "found": true,
  "artist": "John Mayer",
  "trackCount": 42,
  "heard": "john mayer"
}
```

### Was-Playing Endpoints

#### GET `/alexa/was-playing`

**Query Parameters:**

| Parameter | Type | Default | Purpose |
|-----------|------|---------|---------|
| `maxAgeMs` | Number | 21600000 (6 hours) | Max age for active state |

**Response:**

```json
{
  "active": true,
  "removedPos0": 5,
  "token": "moode-track:eyJwb3MwIjo1fQ",
  "setAt": 1709876543210
}
```

#### POST `/alexa/was-playing`

**Body:**

```json
{
  "active": true,
  "removedPos0": 5,
  "token": "moode-track:eyJwb3MwIjo1fQ"
}
```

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
- [moode-nowplaying-api.mjs:14-15]()
- [scripts/hero-transport.js:129-137]()

---

## Configuration UI (`alexa.html`)

### Page Layout

```mermaid
graph TB
    subgraph "Settings Card"
        EnableToggle["Enable Alexa Integration<br/>(checkbox)"]
        PublicDomain["Public Domain<br/>(text input)"]
        SaveSettings["Save Settings<br/>(button)"]
    end
    
    subgraph "Corrections Card"
        ArtistJSON["Artist Aliases<br/>(JSON textarea)"]
        AlbumJSON["Album Aliases<br/>(JSON textarea)"]
        PlaylistJSON["Playlist Aliases<br/>(JSON textarea)"]
        SaveAliases["Save Manual JSON Edits<br/>(button)"]
    end
    
    subgraph "Recently Heard Card"
        HeardArtists["Heard Artists<br/>(list with fix buttons)"]
        HeardAlbums["Heard Albums<br/>(list with fix buttons)"]
        HeardPlaylists["Heard Playlists<br/>(list with fix buttons)"]
        ClearButtons["Clear Buttons"]
    end
    
    subgraph "Helpers Card"
        CommandList["Command Examples<br/>(documentation)"]
    end
    
    EnableToggle --> SaveSettings
    PublicDomain --> SaveSettings
    SaveSettings --> ConfigAPI["/config/runtime<br/>(POST)"]
    
    ArtistJSON --> SaveAliases
    AlbumJSON --> SaveAliases
    PlaylistJSON --> SaveAliases
    SaveAliases --> ConfigAPI
    
    HeardArtists --> FixButton["Fix Button<br/>(auto-populates correction)"]
    FixButton --> ArtistJSON
```

### Workflow: Fixing Misheard Names

1. **Trigger Alexa command**: "Alexa, ask mood audio to play artist john mayor"
2. **Check Recently Heard**: Open `alexa.html` → Recently Heard → Artists section
3. **Click fix button**: Next to "john mayor" entry
4. **Review correction**: Artist Aliases textarea now shows: `"john mayor": "John Mayer"`
5. **Save**: Click "Save manual JSON edits"
6. **Retry**: Issue same voice command → now correctly resolves

**Sources:**
- [alexa.html:73-187]()
- [docs/03-alexa.md:18-27]()

---

## UI State: Alexa Mode

When Alexa is active, UI surfaces adjust their behavior:

### Hero Transport Changes

| Normal Mode | Alexa Mode |
|-------------|------------|
| Progress bar visible | Progress bar hidden |
| Full transport controls | Shuffle button only |
| Queue head is "now playing" | Queue head is "queued next" |
| Star ratings visible | Star ratings hidden |

### Detection Logic

```javascript
const isAlexaMode = !!np?.alexaMode;

if (isAlexaMode) {
  // Simplified controls
  const controls = `
    <button class="tbtn tbtnFar ${randomOn ? 'on' : ''}" 
            data-a="shuffle" 
            title="Random">
      ${icon('shuffle')}
    </button>
  `;
  
  // Hide stars
  const starsRow = '';
  
  // Change live label
  const liveLabel = 'Alexa Mode';
}
```

**Sources:**
- [scripts/hero-transport.js:326-328]()
- [scripts/hero-transport.js:399-401]()
- [scripts/hero-transport.js:439-442]()

---

## Common Patterns

### Pattern: Voice Command with Correction

```mermaid
sequenceDiagram
    participant User
    participant Alexa
    participant Backend as "/track"
    participant Corrections
    participant MPD
    participant UI as "alexa.html"
    
    User->>Alexa: "play artist john mayor"
    Alexa->>Backend: PlayArtistIntent<br/>artist="john mayor"
    Backend->>Corrections: Lookup "john mayor"
    Corrections-->>Backend: Not found (use as-is)
    Backend->>MPD: mpc find artist "john mayor"
    MPD-->>Backend: Empty result
    Backend-->>Alexa: { ok: false, found: false, heard: "john mayor" }
    Alexa-->>User: "Artist not found"
    
    Note over UI: User opens alexa.html
    UI->>Backend: GET /alexa/heard/artists
    Backend-->>UI: [{ heard: "john mayor", found: false }]
    
    Note over UI: User clicks Fix button
    Note over UI: Correction added:<br/>"john mayor": "John Mayer"
    
    UI->>Backend: POST /config/runtime<br/>(save corrections)
    Backend-->>UI: { ok: true }
    
    Note over User: Retry voice command
    User->>Alexa: "play artist john mayor"
    Alexa->>Backend: PlayArtistIntent<br/>artist="john mayor"
    Backend->>Corrections: Lookup "john mayor"
    Corrections-->>Backend: "John Mayer"
    Backend->>MPD: mpc find artist "John Mayer"
    MPD-->>Backend: [42 tracks]
    Backend->>MPD: mpc clear<br/>mpc add <tracks><br/>mpc play
    Backend-->>Alexa: { ok: true, found: true, trackCount: 42 }
    Alexa-->>User: "Playing John Mayer"
```

### Pattern: Continuity Restore on Shuffle Off

```mermaid
sequenceDiagram
    participant User
    participant Alexa
    participant Backend
    participant WasPlaying
    participant MPD
    
    Note over MPD: Queue position: 5<br/>Playing track 6
    
    User->>Alexa: "play artist John Mayer"
    Alexa->>Backend: PlayArtistIntent
    Backend->>WasPlaying: Set { active: true, removedPos0: 5 }
    Backend->>MPD: mpc clear<br/>mpc add <john-mayer-tracks><br/>mpc random on<br/>mpc play
    
    Note over MPD: Queue replaced<br/>Random mode on
    
    Note over User: User wants original queue back
    
    User->>Backend: Click shuffle off (UI)
    Backend->>WasPlaying: getAlexaWasPlaying()
    WasPlaying-->>Backend: { active: true, removedPos0: 5 }
    
    alt Alexa active + shuffle->off
        Backend->>MPD: mpc random off<br/>mpc play 6 (pos0=5 -> pos1=6)
        Backend->>WasPlaying: Clear state
        Note over MPD: Queue restored to position 6<br/>Ready to resume
    end
```

**Sources:**
- [src/routes/config.diagnostics.routes.mjs:494-543]()
- [scripts/hero-transport.js:129-137]()

---

## Environment Configuration

### Required Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ENABLE_ALEXA` | `0` | Enable Alexa integration (set to `1` to activate) |

### Runtime Configuration Path

The system reads and writes Alexa config at:

```
config/now-playing.config.json
```

Under the `config.alexa` key:

```json
{
  "config": {
    "alexa": {
      "enabled": true,
      "publicDomain": "moode.example.com",
      "artistAliases": {},
      "albumAliases": {},
      "playlistAliases": {}
    }
  }
}
```

**Sources:**
- [moode-nowplaying-api.mjs:199]()
- [src/routes/config.diagnostics.routes.mjs:172]()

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
3. Check that shuffle toggle triggers continuity logic in [src/routes/config.diagnostics.routes.mjs:507-543]()

### Symptom: Alexa plays on Echo instead of moOde

**Fix:**
Add **"here"** to voice command:
- ❌ "Alexa, ask mood audio to play artist John Mayer"
- ✅ "Alexa, ask mood audio to play artist John Mayer **here**"

**Sources:**
- [docs/03-alexa.md:153-160]()
- [README.md:77-91]()