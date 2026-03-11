## Purpose and Scope

The Filter Builder is a metadata-based queue construction tool within the Queue Wizard system. It allows users to select tracks by genre, artist, album, and rating criteria, preview the matching tracks, and send the resulting list to moOde's playback queue. The Filter Builder provides both traditional multi-select filter controls and a modern quick-search interface for rapid filter composition.

For AI-powered queue generation, see [Vibe Builder](#3.3). For loading pre-existing playlists, see [Playlist Management](#3.4). For the overall Queue Wizard interface structure, see [Queue Wizard Interface](#3.1).

**Sources:** [queue-wizard.html:328-374](), [scripts/queue-wizard.js:1932-1982]()

---

## Architecture Overview

```mermaid
graph TB
    subgraph "Filter Builder UI (queue-wizard.html)"
        FilterCard["Filter Queue Builder Card<br/>#filterSection"]
        GenreSelect["Genres Multi-Select<br/>#genres"]
        ArtistSelect["Artists Multi-Select<br/>#artists"]
        AlbumSelect["Albums Multi-Select<br/>#albums"]
        ExcludeSelect["Exclude Genres<br/>#excludeGenres"]
        RatingSelect["Min Rating Selector<br/>#minRating"]
        MaxTracksInput["Max Tracks Input<br/>#maxTracks"]
        QuickSearch["Quick Search Input<br/>#filterQuickSearch"]
        QuickResults["Quick Results Popover<br/>#filterQuickSearchResults"]
        PreviewTable["Preview Results Table<br/>#results"]
        SendBtn["Send to moOde Button<br/>#sendFilteredToMoode"]
    end
    
    subgraph "State Management (queue-wizard.js)"
        CurrentList["currentTracks[]<br/>currentFiles[]<br/>currentListSource"]
        FilterIndex["filterQuickIndex[]<br/>Quick search metadata"]
    end
    
    subgraph "Backend API (:3101)"
        OptionsEP["/config/queue-wizard/options<br/>GET: genres, artists, albums"]
        PreviewEP["/config/queue-wizard/preview<br/>POST: filter → tracks"]
        ApplyEP["/config/queue-wizard/apply<br/>POST: tracks → MPD queue"]
    end
    
    subgraph "MPD on moOde"
        MpdQueue["MPD Queue"]
    end
    
    FilterCard --> GenreSelect
    FilterCard --> ArtistSelect
    FilterCard --> AlbumSelect
    FilterCard --> ExcludeSelect
    FilterCard --> RatingSelect
    FilterCard --> MaxTracksInput
    FilterCard --> QuickSearch
    FilterCard --> SendBtn
    
    QuickSearch --> QuickResults
    GenreSelect --> CurrentList
    ArtistSelect --> CurrentList
    AlbumSelect --> CurrentList
    ExcludeSelect --> CurrentList
    
    GenreSelect --> PreviewEP
    ArtistSelect --> PreviewEP
    AlbumSelect --> PreviewEP
    ExcludeSelect --> PreviewEP
    RatingSelect --> PreviewEP
    MaxTracksInput --> PreviewEP
    
    PreviewEP --> CurrentList
    CurrentList --> PreviewTable
    SendBtn --> ApplyEP
    ApplyEP --> MpdQueue
    
    OptionsEP --> GenreSelect
    OptionsEP --> ArtistSelect
    OptionsEP --> AlbumSelect
    OptionsEP --> ExcludeSelect
    OptionsEP --> FilterIndex
    FilterIndex --> QuickResults
```

The Filter Builder operates as a reactive form: user selections trigger preview generation via the backend API, which queries the MPD library for matching tracks. The resulting track list is displayed in a preview table where users can reorder, remove, or rate tracks before sending the final queue to moOde.

**Sources:** [queue-wizard.html:328-374](), [scripts/queue-wizard.js:1-3543]()

---

## User Interface Components

### Filter Selection Controls

The Filter Builder presents four multi-select boxes and two scalar controls arranged in a responsive grid:

| Control | Element ID | Purpose | Size |
|---------|-----------|---------|------|
| Genres | `#genres` | Include tracks from selected genres | 8 rows |
| Artists | `#artists` | Include tracks from selected artists | 8 rows |
| Albums | `#albums` | Include tracks from selected albums | 8 rows |
| Exclude Genres | `#excludeGenres` | Exclude tracks from unwanted genres | 8 rows |
| Min Rating | `#minRating` | Filter by minimum star rating (0-5) | Single select |
| Max Tracks | `#maxTracks` | Limit result set size (1-5000) | Number input |

The grid layout uses CSS Grid with `grid-template-columns: repeat(4, minmax(180px, 1fr))` for desktop and collapses to single column on mobile devices (< 900px viewport width).

**Default Behavior:** The "Christmas" genre is pre-selected in the Exclude Genres list on initial load to prevent holiday music from appearing in most filtered results.

**Sources:** [queue-wizard.html:356-361](), [scripts/queue-wizard.js:1680-1685]()

---

### Quick Search System

The Quick Search input (`#filterQuickSearch`) provides type-ahead filtering across all available filter options with immediate visual feedback.

```mermaid
sequenceDiagram
    participant User
    participant QuickInput["#filterQuickSearch"]
    participant IndexArr["filterQuickIndex[]"]
    participant Results["#filterQuickSearchResults"]
    participant Filters["Filter Multi-Selects"]
    
    User->>QuickInput: Type "rock"
    QuickInput->>IndexArr: Filter by "rock" substring
    IndexArr-->>Results: Return scored matches
    Results->>Results: Render grouped results (Genre/Artist/Album)
    Results->>User: Display popover menu
    
    User->>Results: Click "Rock" genre + button
    Results->>Filters: Select "Rock" in #genres
    Filters->>Filters: Keep Quick Search open for multi-add
    
    User->>Results: Click "Classic Rock" play button (▶)
    Results->>Results: quickActionSend('Genre', 'Classic Rock', 'play')
    Results->>Results: Replace queue & start playback
```

**Index Structure:** The `filterQuickIndex` array is built on page load by `rebuildFilterQuickIndex()` and contains objects with:
- `type`: "Genre" | "Artist" | "Album" | "Exclude genre" | "Playlist"
- `value`: The filter value (e.g., "Rock")
- `label`: Display text
- `lower`: Lowercased label for case-insensitive matching

**Scoring:** Search results are scored by substring position: exact prefix match = 0, later match = 10 + position. Results are grouped by type with a maximum of 12 items per type.

**Sources:** [scripts/queue-wizard.js:1138-1222](), [scripts/queue-wizard.js:1425-1464]()

---

### Quick Search Action Buttons

Each quick search result row provides three action buttons:

```mermaid
graph LR
    Result["Quick Search Result Row"]
    ToggleBtn["+ Button<br/>(or ✓ if selected)<br/>Add to filter & keep searching"]
    PlayBtn["▶ Button<br/>Replace queue & play immediately"]
    EnqueueBtn["＋ Button<br/>Add to queue without playback"]
    
    Result --> ToggleBtn
    Result --> PlayBtn
    Result --> EnqueueBtn
    
    ToggleBtn --> Selects["Updates multi-select<br/>applyQuickPick()"]
    PlayBtn --> Play["quickActionSend(..., 'play')"]
    EnqueueBtn --> Add["quickActionSend(..., 'add')"]
```

The toggle button (`data-quick-add`) is only available for multi-selectable items (Genre, Artist, Album, Exclude genre) and visually indicates selection state with a green checkmark.

**Sources:** [scripts/queue-wizard.js:1204-1215](), [scripts/queue-wizard.js:1276-1337]()

---

### Preview Results Table

The preview table (`#results`) displays matching tracks with inline controls for rating, removal, and drag-and-drop reordering.

**Table Columns:**
- **Action:** Remove button
- **Art:** 36×36px album art thumbnail
- **Artist:** Track artist name
- **Title:** Track title
- **Date:** Publication date (podcast episodes only)
- **Album:** Album name
- **Genre:** Genre tag(s)
- **Order:** Drag handle (☰) for reordering

**Row Rendering:** Tracks are rendered up to `MAX_RENDER_ROWS` (1000) by `renderTracksToTable()`. Each row has `data-track-idx` attribute and `draggable="true"` for reorder operations.

**Sources:** [scripts/queue-wizard.js:753-783](), [scripts/queue-wizard.js:786-819]()

---

## Data Flow

### Loading Filter Options

```mermaid
sequenceDiagram
    participant UI as "Filter Builder UI"
    participant Loader as "loadOptions()"
    participant API as "/config/queue-wizard/options"
    participant MPD as "MPD Library"
    
    UI->>Loader: Page load
    Loader->>API: GET with x-track-key header
    API->>MPD: Query library metadata
    MPD-->>API: {genres[], artists[], albums[]}
    API-->>Loader: JSON response
    Loader->>Loader: setOptions(#genres, genres)
    Loader->>Loader: setOptions(#artists, artists)
    Loader->>Loader: setOptions(#albums, albums)
    Loader->>Loader: setOptions(#excludeGenres, genres)
    Loader->>Loader: Pre-select "Christmas" in excludeGenres
    Loader->>Loader: rebuildFilterQuickIndex()
    Loader-->>UI: Options populated
```

The `loadOptions()` function executes on page load and populates all filter controls with metadata from the MPD library. The API response includes sorted, deduplicated lists of all genres, artists, and albums available in the music library.

**Error Handling:** If the API request fails, the UI remains in loading state with a status message. No default/fallback values are populated.

**Sources:** [scripts/queue-wizard.js:1657-1696]()

---

### Preview Generation Workflow

```mermaid
sequenceDiagram
    participant User
    participant Select as "Filter Controls"
    participant Scheduler as "schedulePreview()"
    participant DoPreview as "doPreview()"
    participant API as "/config/queue-wizard/preview"
    participant State as "currentTracks[]"
    participant Table as "renderTracksToTable()"
    
    User->>Select: Change genre/artist/album selection
    Select->>Scheduler: Debounced trigger (250ms)
    Scheduler->>DoPreview: Execute preview build
    DoPreview->>DoPreview: Construct filter payload
    DoPreview->>API: POST {genres, artists, albums, excludeGenres, minRating, maxTracks}
    API-->>DoPreview: {ok: true, tracks: [...]}
    DoPreview->>DoPreview: Apply shuffle if checked
    DoPreview->>State: setCurrentList('filters', tracks)
    State->>Table: Render preview table
    DoPreview->>DoPreview: maybeGenerateCollagePreview()
    DoPreview-->>User: Preview ready
```

**Debouncing:** Filter changes trigger `schedulePreview()` which debounces calls to `doPreview()` with a 250ms delay to prevent excessive API requests during rapid selection changes.

**Filter Payload Structure:**
```javascript
{
  genres: ["Rock", "Blues"],           // Selected genre values
  artists: ["John Mayer"],             // Selected artist values
  albums: [],                          // Selected album values
  excludeGenres: ["Christmas"],        // Excluded genre values
  minRating: 2,                        // Minimum star rating (0-5)
  maxTracks: 25                        // Result limit
}
```

**Busy State:** The `busy` flag prevents concurrent preview operations. The UI is disabled during preview generation to prevent race conditions.

**Sources:** [scripts/queue-wizard.js:1932-1982](), [scripts/queue-wizard.js:1933-1936]()

---

### Track List State Management

The preview system maintains three synchronized state variables:

| Variable | Type | Purpose |
|----------|------|---------|
| `currentListSource` | String | Source identifier: 'filters' \| 'vibe' \| 'existing' \| 'podcast' \| 'radio' \| 'queue' \| 'none' |
| `currentTracks` | Array | Full track metadata objects (artist, title, album, file, rating, etc.) |
| `currentFiles` | Array | Extracted file paths from `currentTracks` for queue operations |

**Update Function:**
```javascript
function setCurrentList(source, tracks) {
  currentListSource = source || 'none';
  currentTracks = Array.isArray(tracks) ? tracks.slice() : [];
  listOrderShuffled = false;
  
  renderTracksToTable(currentTracks);
  renderPlaylistThumbStrip(currentTracks);
  refreshCurrentListMetaAndUi();
}
```

The `refreshCurrentListMetaAndUi()` function extracts file paths, updates the status display, enables/disables send buttons based on source, and triggers collage preview generation.

**Sources:** [scripts/queue-wizard.js:987-1002](), [scripts/queue-wizard.js:928-953]()

---

### Send to moOde Workflow

```mermaid
sequenceDiagram
    participant User
    participant SendBtn as "#sendFilteredToMoode"
    participant DoSend as "doSendToMoode('filters')"
    participant Confirm as "User Confirmation"
    participant API as "/config/queue-wizard/apply"
    participant MPD as "MPD Queue"
    
    User->>SendBtn: Click "Send queue to moOde"
    SendBtn->>DoSend: Initiate send operation
    DoSend->>DoSend: Check currentListSource
    
    alt Source is not 'filters'
        DoSend->>DoSend: Call doPreview() to rebuild list
    end
    
    DoSend->>DoSend: Read mode (replace/append)
    DoSend->>DoSend: Read keepNowPlaying (crop checkbox)
    
    alt Mode is 'replace' and not keepNowPlaying
        DoSend->>Confirm: confirm("Replace queue by CLEARING...")
        Confirm-->>DoSend: User confirms or cancels
    end
    
    DoSend->>DoSend: Prepare payload {mode, keepNowPlaying, tracks, shuffle, forceRandomOff, fastStart}
    DoSend->>API: POST to /config/queue-wizard/apply
    API->>MPD: Update queue (clear/crop/append)
    API->>MPD: Optional: Start playback
    API->>MPD: Optional: Turn off random mode
    API-->>DoSend: {ok: true, added: N, requested: M, ...}
    DoSend->>DoSend: showSendConfirmation()
    DoSend-->>User: Status message + notification
```

**Mode Options:**
- **Replace + Clear:** Delete entire queue, add new tracks
- **Replace + Crop:** Keep currently playing track, delete all others, add new tracks
- **Append:** Add new tracks to end of existing queue

**Random Mode Handling:** If the list was shuffled in the preview UI (`listOrderShuffled = true`), the send operation includes `forceRandomOff: true` to disable MPD's random mode, ensuring the user-specified order is preserved.

**Fast Start:** If `#fastStartQueue` is checked (default), the first track begins playing immediately while the remaining queue loads in the background.

**Sources:** [scripts/queue-wizard.js:2530-2833](), [scripts/queue-wizard.js:2691-2694]()

---

## Implementation Details

### Filter State Persistence

The Filter Builder stores two preferences in `localStorage`:

| Key | Value | Purpose |
|-----|-------|---------|
| `nowplaying.queuewizard.maxTracks` | Number | Max tracks limit (persists across sessions) |
| `qw.fastStartQueue` | '0' \| '1' | Fast start checkbox state |

The max tracks input is initialized from storage on page load:
```javascript
const savedMax = Number(localStorage.getItem(MAX_TRACKS_STORAGE) || '');
if ($('maxTracks') && Number.isFinite(savedMax) && savedMax > 0) {
  $('maxTracks').value = String(savedMax);
}
```

**Sources:** [scripts/queue-wizard.js:3478-3480](), [scripts/queue-wizard.js:477-482]()

---

### Rating Integration

The Filter Builder respects the global `ratingsEnabled` flag loaded from runtime configuration:

```javascript
async function loadRuntimeMeta() {
  const r = await fetch(`${apiBase}/config/runtime`, { cache: 'no-store' });
  const cfg = (await r.json()).config;
  ratingsEnabled = Boolean(cfg?.features?.ratings ?? true);
  syncRatingsUi();  // Hide/show rating controls
}
```

When ratings are disabled:
- The `#minRating` control is hidden (`display: none`)
- Rating filters default to 0 (no filtering)
- Star rating displays are removed from the preview table

**Sources:** [scripts/queue-wizard.js:407-475](), [scripts/queue-wizard.js:500-507]()

---

### Drag-and-Drop Reordering

Track rows in the preview table support drag-and-drop reordering with visual feedback:

**Event Handlers:**
- `dragstart`: Sets `dragTrackIdx`, adds `.dragging` class, creates custom drag ghost
- `dragover`: Calculates drop position (before/after based on Y coordinate), adds `.drop-before` or `.drop-after` class
- `dragend`: Clears visual indicators
- `drop`: Calls `moveTrack(fromIdx, toIdx)` to reorder `currentTracks` array

**Drop Position Logic:**
```javascript
const rect = row.getBoundingClientRect();
const mid = rect.top + (rect.height / 2);
const after = (ev.clientY > mid);  // Drop after if below midpoint
```

The `moveTrack()` function performs an in-place array reorder and re-renders the table to reflect the new order.

**Sources:** [scripts/queue-wizard.js:3309-3378](), [scripts/queue-wizard.js:964-973]()

---

### Collage Preview Generation

When a filter preview is generated, the system can automatically generate a collage cover preview if the "Save Playlist" feature is enabled. The collage generation is triggered by `maybeGenerateCollagePreview()` after the track list is built.

**Collage Trigger Conditions:**
- `savePlaylistEnabled = true`
- Valid playlist name (passes `playlistNameProblems()` validation)
- Non-empty `currentFiles` array
- Not within suppression window (`collageSuppressedUntil`)

**Deduplication:** The collage system uses signature-based deduplication to avoid regenerating identical previews:
```javascript
const sig = computeCollageSig(playlistName, collageCandidateFiles());
if (sig === lastCollageSig) return;  // Skip redundant generation
```

**Sources:** [scripts/queue-wizard.js:2155-2295](), [scripts/queue-wizard.js:2137-2153]()

---

## Filter Summary Display

The `#filtersSummary` element displays a real-time summary of all active filter settings:

**Summary Format:**
```
List source: filters · Genres: Rock, Blues · Artists: John Mayer · 
Albums: Any · Excluding: Christmas · Min rating: ★★☆☆☆ · Max: 25 · 
Mode: replace (crop) · Shuffle: No · Save playlist: No
```

This summary updates on every filter change and provides a compact view of the current filter state without requiring users to scroll through multi-select boxes.

**Sources:** [scripts/queue-wizard.js:1101-1136]()

---

## API Contract

### GET /config/queue-wizard/options

**Purpose:** Load available filter options from MPD library.

**Request Headers:**
- `x-track-key`: Authentication token

**Response:**
```json
{
  "ok": true,
  "genres": ["Rock", "Jazz", "Classical", ...],
  "artists": ["John Mayer", "Miles Davis", ...],
  "albums": ["Continuum", "Kind of Blue", ...],
  "moodeHost": "10.0.0.254"
}
```

---

### POST /config/queue-wizard/preview

**Purpose:** Generate filtered track list based on metadata criteria.

**Request Headers:**
- `Content-Type: application/json`
- `x-track-key`: Authentication token

**Request Body:**
```json
{
  "genres": ["Rock", "Blues"],
  "artists": ["John Mayer"],
  "albums": [],
  "excludeGenres": ["Christmas"],
  "minRating": 2,
  "maxTracks": 25
}
```

**Response:**
```json
{
  "ok": true,
  "tracks": [
    {
      "file": "MUSIC/John Mayer/Continuum/01 Waiting On The World To Change.flac",
      "artist": "John Mayer",
      "title": "Waiting On The World To Change",
      "album": "Continuum",
      "genre": "Rock",
      "rating": 4,
      "date": "2006"
    },
    ...
  ]
}
```

---

### POST /config/queue-wizard/apply

**Purpose:** Apply filtered track list to MPD queue.

**Request Body:**
```json
{
  "mode": "replace",
  "keepNowPlaying": true,
  "tracks": ["file/path/1.flac", "file/path/2.flac", ...],
  "shuffle": false,
  "forceRandomOff": true,
  "fastStart": true,
  "playlistName": "My Rock Mix",
  "generateCollage": true,
  "previewCoverBase64": "...",
  "previewCoverMimeType": "image/jpeg"
}
```

**Response:**
```json
{
  "ok": true,
  "added": 25,
  "requested": 25,
  "randomTurnedOff": true,
  "playStarted": true,
  "fastStart": true,
  "playlistSaved": true,
  "collageGenerated": true,
  "failedFiles": []
}
```

**Sources:** [scripts/queue-wizard.js:1657-1696](), [scripts/queue-wizard.js:1960-1964](), [scripts/queue-wizard.js:2753-2774]()

# Vibe Builder




The Vibe Builder is an AI-powered queue generation feature within the Queue Wizard that uses Last.fm's music recommendation API to discover tracks similar to a seed song. It implements an asynchronous job system with real-time progress tracking, allowing users to build personalized playlists based on musical similarity rather than manual genre/artist filtering.

**Scope**: This document covers the Vibe Builder UI, async job polling system, Last.fm integration, and discovery methods. For general Queue Wizard operations and playlist management, see [Queue Wizard Interface](#3.1). For static filter-based queue building, see [Filter Builder](#3.2). For playlist save operations, see [Playlist Management](#3.4).

---

## Purpose and Capabilities

The Vibe Builder generates queue recommendations by:

- Using the **currently playing track** as a seed for similarity search
- Querying Last.fm API for similar artists and tracks
- Running discovery as a **background job** with real-time progress updates
- Applying rating filters and track limits
- Providing per-track **provenance** (method used to discover each track)

Unlike the Filter Builder which uses static metadata criteria, the Vibe Builder uses algorithmic similarity to create cohesive listening experiences.

**Sources**: [queue-wizard.html:377-416](), [scripts/queue-wizard.js:112-266](), [README.md:85]()

---

## Configuration Requirements

### Last.fm API Key

The Vibe Builder requires a configured Last.fm API key. The feature is **automatically disabled** if the API key is missing.

| Configuration Field | Location | Purpose |
|---------------------|----------|---------|
| `lastfm.configured` | `now-playing.config.json` | Boolean flag indicating Last.fm setup |
| `lastfm.apiKey` | `now-playing.config.json` | Last.fm API authentication token |

The UI checks availability via `GET /config/runtime`:

```javascript
// scripts/queue-wizard.js:247-266
async function syncVibeAvailability() {
  const r = await fetch(`${apiBase}/config/runtime`, { cache: 'no-store' });
  const j = await r.json().catch(() => ({}));
  enabled = !!j?.ok && !!j?.config?.lastfm?.configured;
  vibeEnabled = enabled;
  applyBuilderVisibility();
}
```

When disabled, the UI displays a warning message and hides the builder card.

**Sources**: [queue-wizard.html:416](), [scripts/queue-wizard.js:247-266]()

---

## User Interface Components

### Builder Card Layout

```mermaid
graph TB
    subgraph VibeCard["#vibeSection card"]
        Header["Header: 'Vibe Queue Builder'<br/>Subtitle: seed explanation"]
        ActionBar["Action Bar"]
        ProgressWrap["#vibeProgressWrap (hidden)"]
    end
    
    subgraph ActionBar
        ModeRadios["Radio buttons: Replace/Append"]
        CropCheckbox["#cropVibe checkbox"]
        MinRating["#minRatingVibe select"]
        MaxTracks["#vibeMaxTracks input"]
        BuildBtn["#vibeBuild button"]
        SendBtn["#sendVibeToMoode button"]
    end
    
    subgraph ProgressWrap
        ProgressText["#vibeProgressText label"]
        ProgressBar["#vibeProgressBar progress"]
        ProgressDetail["#vibeProgressDetail status"]
        CancelBtn["#vibeCancelBtn button"]
    end
    
    Header --> ActionBar
    ActionBar --> ProgressWrap
    
    BuildBtn -.->|click| StartJob["Start vibe job"]
    SendBtn -.->|click| SendQueue["Send to moOde"]
    CancelBtn -.->|mode: cancel| AbortJob["Abort job"]
    CancelBtn -.->|mode: send| SendQueue
```

**Sources**: [queue-wizard.html:377-416](), [scripts/queue-wizard.js:112-175]()

### Control Elements

| Element ID | Type | Purpose | Default |
|-----------|------|---------|---------|
| `#vibeBuild` | button | Initiates vibe discovery job | enabled |
| `#sendVibeToMoode` | button | Sends completed vibe list to queue | disabled until complete |
| `#cropVibe` | checkbox | Keep current track when replacing queue | checked |
| `#minRatingVibe` | select | Minimum star rating filter (0-5) | 0 (Any) |
| `#vibeMaxTracks` | number input | Maximum tracks to discover | 25 |
| `input[name="modeVibe"]` | radio group | Replace or Append queue mode | replace |

**Sources**: [queue-wizard.html:383-406](), [scripts/queue-wizard.js:479-527]()

---

## Vibe Job Lifecycle

### State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Building: vibeBuild click
    Building --> Polling: jobId received
    Polling --> Polling: poll /vibe-status/:jobId<br/>every 600ms
    Polling --> Complete: status === 'complete'
    Polling --> Failed: status === 'failed'
    Polling --> Cancelled: user clicks cancel
    Complete --> Idle: tracks loaded
    Failed --> Idle: error shown
    Cancelled --> Idle: partial results loaded
    
    note right of Polling
        Progress updates:
        - current/total counters
        - detail messages
        - cancel button visible
    end note
    
    note right of Complete
        Cancel button becomes
        "Send vibe list to moOde"
    end note
```

**Sources**: [scripts/queue-wizard.js:112-217]()

### Job Start Sequence

```mermaid
sequenceDiagram
    participant User
    participant UI as queue-wizard.js
    participant API as Backend /vibe-start
    participant LastFM as Last.fm API
    participant DB as Local Music DB
    
    User->>UI: Click "Build vibe queue"
    UI->>UI: Get now-playing track (seed)
    UI->>UI: showVibeProgress()
    UI->>UI: startFakeVibeProgress(12s)
    
    UI->>API: POST /vibe-start<br/>{artist, title, maxTracks, minRating}
    
    API->>LastFM: getSimilarArtists(artist)
    API->>DB: Check local tracks by similar artists
    API->>LastFM: getTopTracks(artist)
    API->>DB: Match tracks in library
    
    API-->>UI: {jobId, status: 'running'}
    
    UI->>UI: Start polling loop (600ms)
    
    loop Every 600ms
        UI->>API: GET /vibe-status/:jobId
        API-->>UI: {status, current, total, tracks, detail}
        UI->>UI: setVibeProgress({current, total, label, detail})
    end
    
    API->>LastFM: Continue discovery...
    
    API-->>UI: {status: 'complete', tracks: [...]}
    UI->>UI: stopFakeVibeProgress()
    UI->>UI: Load tracks into preview table
    UI->>UI: setCancelButtonMode('send')
```

**Sources**: [scripts/queue-wizard.js:112-217]()

### Progress Display States

The progress system uses a tri-layered state model:

| State Variable | Values | Purpose |
|----------------|--------|---------|
| `vibeProgressWrap.hidden` | true/false | Show/hide entire progress area |
| `cancelMode` | 'none', 'cancel', 'send' | Cancel button behavior |
| `vibeJobId` | empty or UUID | Active job identifier |

**Cancel Button Modes**:

```javascript
// scripts/queue-wizard.js:152-175
function setCancelButtonMode(mode) {
  if (mode === 'none') {
    vibeCancelBtn.classList.add('hidden');
    vibeCancelBtn.disabled = true;
    vibeCancelBtn.textContent = 'Cancel';
  } else if (mode === 'cancel') {
    vibeCancelBtn.classList.remove('hidden');
    vibeCancelBtn.textContent = 'Cancel';
    vibeCancelBtn.title = 'Cancel building the vibe list';
  } else { // 'send'
    vibeCancelBtn.textContent = 'Send vibe list to moOde';
    vibeCancelBtn.title = 'Send the currently built vibe list to moOde';
  }
}
```

**Sources**: [scripts/queue-wizard.js:112-175]()

---

## Discovery Methods and Provenance

The backend employs multiple discovery strategies and tags each track with its discovery `method`. This provides transparency about recommendation logic.

### Discovery Method Hierarchy

```mermaid
graph TD
    Seed["Seed Track<br/>(currently playing)"]
    
    Seed --> Method1["getSimilarArtists()"]
    Seed --> Method2["getTopTracks(artist)"]
    Seed --> Method3["getArtistInfo()"]
    
    Method1 --> Similar1["Similar Artist 1"]
    Method1 --> Similar2["Similar Artist 2"]
    Method1 --> SimilarN["Similar Artist N"]
    
    Similar1 --> TopTracks1["getTopTracks(similar1)"]
    Similar2 --> TopTracks2["getTopTracks(similar2)"]
    
    Method2 --> ArtistTopTracks["Top tracks by seed artist"]
    
    TopTracks1 --> Match1["Match in local library"]
    TopTracks2 --> Match2["Match in local library"]
    ArtistTopTracks --> Match3["Match in local library"]
    
    Match1 --> Result1["Track {method: 'similar-artist-top'}"]
    Match2 --> Result2["Track {method: 'similar-artist-top'}"]
    Match3 --> Result3["Track {method: 'artist-top'}"]
```

### Method Display

Each discovered track includes a `method` field that is displayed in the UI:

```javascript
// scripts/queue-wizard.js:205-211
function describeVibePick(track = {}) {
  const artist = String(track.artist || '').trim();
  const title = String(track.title || '').trim();
  const method = String(track.method || '').trim();
  const core = `${artist}${artist && title ? ' — ' : ''}${title}`.trim();
  return core ? `${core}${method ? ` (${method})` : ''}` : '';
}
```

Example methods returned by backend:
- `similar-artist-top` - Top track from a similar artist
- `artist-top` - Top track from the seed artist
- `similar-direct` - Direct similar track recommendation
- `related-album` - Track from a related album

**Sources**: [scripts/queue-wizard.js:205-211]()

---

## Polling and Progress Updates

### Polling Parameters

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Interval | 600ms | Balance between responsiveness and server load |
| Endpoint | `GET /vibe-status/:jobId` | Job status check |
| Timeout | None (polls until complete/failed) | Handles long-running jobs |

### Progress Bar Updates

```javascript
// scripts/queue-wizard.js:140-150
function setVibeProgress({ current = 0, total = 0, label = '', detail = '' } = {}) {
  if (vibeProgressText) vibeProgressText.textContent = label || '';
  if (vibeProgressDetail) vibeProgressDetail.textContent = detail || '';
  
  if (vibeProgressBar) {
    const max = Math.max(1, Number(total) || 1);
    const val = Math.min(Math.max(0, Number(current) || 0), max);
    vibeProgressBar.max = max;
    vibeProgressBar.value = val;
  }
}
```

The progress bar receives:
- `current`: Number of tracks discovered so far
- `total`: Target track count (from `vibeMaxTracks`)
- `label`: High-level status message (e.g., "Building vibe list…")
- `detail`: Per-phase detail (e.g., "Checking similar artists…")

**Sources**: [scripts/queue-wizard.js:140-150]()

### Fake Progress Smoothing

To improve perceived performance during network latency, a fake progress animation runs:

```javascript
// scripts/queue-wizard.js:181-198
function startFakeVibeProgress({ seconds = 12, label = 'Building vibe list…' } = {}) {
  stopFakeVibeProgress();
  
  const total = Math.max(3, Number(seconds) || 12) * 2;
  let i = 0;
  
  showVibeProgress();
  setVibeProgress({ current: 0, total, label, detail: 'Working…' });
  
  vibeFakeTimer = setInterval(() => {
    i += 1;
    if (i >= total) {
      setVibeProgress({ current: total - 1, total, label, detail: 'Still working…' });
      return;
    }
    setVibeProgress({ current: i, total, label, detail: `Working… (${i}s)` });
  }, 1000);
}
```

This "fake" progress:
- Advances 1 tick per second
- Holds at 90% if job hasn't completed
- Stops when real progress data arrives
- Provides visual feedback during initial API latency

**Sources**: [scripts/queue-wizard.js:181-203]()

---

## Integration with Queue Preview

### Track List Loading

When the job completes, discovered tracks populate the shared preview table:

```javascript
// scripts/queue-wizard.js:89-92
let currentListSource = 'none'; // 'filters' | 'vibe' | 'podcast' | 'existing'
let currentTracks = [];         // array of {artist, title, album, genre, file, method}
let currentFiles = [];          // array of file paths
```

The completion handler:
1. Sets `currentListSource = 'vibe'`
2. Populates `currentTracks` with discovered tracks (including `method` field)
3. Extracts file paths to `currentFiles`
4. Calls `renderTracksToTable(currentTracks)` to display results
5. Updates `#sendVibeToMoode` button to enabled state
6. Changes cancel button mode to `'send'`

**Sources**: [scripts/queue-wizard.js:89-92](), [scripts/queue-wizard.js:152-175]()

### Send to moOde

The "Send vibe queue to moOde" button uses the same queue application logic as other builders:

```mermaid
graph LR
    SendBtn["#sendVibeToMoode<br/>button click"]
    
    SendBtn --> GetParams["Gather parameters"]
    GetParams --> Mode["getModeVibe()<br/>(replace/append)"]
    GetParams --> Crop["getKeepNowPlayingVibe()<br/>(crop checkbox)"]
    GetParams --> FastStart["getFastStartQueue()"]
    
    Mode --> BuildPayload["Build POST payload"]
    Crop --> BuildPayload
    FastStart --> BuildPayload
    currentFiles --> BuildPayload
    
    BuildPayload --> API["POST /config/queue-wizard/apply"]
    
    API --> MPD["MPD queue operations:<br/>- clear/crop if replace<br/>- add files<br/>- play if fastStart"]
```

**Sources**: [scripts/queue-wizard.js:509-551]()

---

## Error Handling and Cancellation

### Job Cancellation

The cancel button (in `'cancel'` mode) aborts the polling loop:

```javascript
// scripts/queue-wizard.js:118-126
let vibeCancelled = false;
let vibeAbortController = null;

vibeCancelBtn.addEventListener('click', () => {
  if (cancelMode === 'cancel') {
    vibeCancelled = true;
    stopVibePolling();
    hideVibeProgress();
    // Partial results may still be loaded
  } else if (cancelMode === 'send') {
    // Triggers same send-to-moOde as sendVibeBtn
  }
});
```

Cancellation:
- Stops polling timer via `stopVibePolling()`
- Sets `vibeCancelled = true` flag
- Hides progress UI
- **Preserves** any tracks discovered before cancellation (partial results)
- Does not send abort signal to backend (job continues in background)

**Sources**: [scripts/queue-wizard.js:112-138]()

### Failure States

If the backend returns `status: 'failed'`:
1. Polling stops
2. Error message displays in `#vibeProgressDetail`
3. Progress area remains visible with error styling
4. User must manually dismiss or retry

Network errors during polling trigger exponential backoff (implementation in job polling loop).

**Sources**: [scripts/queue-wizard.js:205-217]()

---

## Rating and Track Limit Filters

### Rating Filter

The `#minRatingVibe` dropdown (0-5 stars) is passed to the backend job:

| Value | Display | Behavior |
|-------|---------|----------|
| 0 | Any | No rating filter applied |
| 1 | ★☆☆☆☆ | Exclude unrated and 0-star tracks |
| 2 | ★★☆☆☆ | Require at least 2 stars |
| 3 | ★★★☆☆ | Require at least 3 stars |
| 4 | ★★★★☆ | Require at least 4 stars |
| 5 | ★★★★★ | Require exactly 5 stars |

Rating visibility is controlled by the `ratingsEnabled` runtime flag:

```javascript
// scripts/queue-wizard.js:500-507
function syncRatingsUi() {
  const min1 = $('minRating');
  const min2 = $('minRatingVibe');
  const l1 = min1 ? min1.closest('label') : null;
  const l2 = min2 ? min2.closest('label') : null;
  if (l1) l1.style.display = ratingsEnabled ? '' : 'none';
  if (l2) l2.style.display = ratingsEnabled ? '' : 'none';
}
```

**Sources**: [queue-wizard.html:388-396](), [scripts/queue-wizard.js:492-507]()

### Max Tracks Limit

The `#vibeMaxTracks` input (default: 25) controls discovery scope:
- Backend uses this as a **target** track count
- Actual results may be fewer if library is small or filters are strict
- Value persists to localStorage: `nowplaying.queuewizard.vibeMaxTracks`

**Sources**: [queue-wizard.html:398-401](), [scripts/queue-wizard.js:477-486]()

---

## Comparison: Vibe vs. Filter Builder

| Aspect | Vibe Builder | Filter Builder |
|--------|--------------|----------------|
| **Selection Method** | Algorithmic similarity via Last.fm | Manual genre/artist/album selection |
| **Execution** | Async background job with polling | Synchronous preview API call |
| **Seed** | Currently playing track | User-selected metadata filters |
| **Progress UI** | Real-time progress bar with per-phase detail | Instant preview (< 1s) |
| **Provenance** | Each track tagged with discovery method | No per-track provenance |
| **Dependencies** | Requires Last.fm API key | No external dependencies |
| **Use Case** | Discovery of new/similar tracks | Curated selection from known metadata |

**Sources**: [queue-wizard.html:328-375](), [queue-wizard.html:377-416]()

---

## Summary Table: Key Elements

| Element | Type | File Location | Purpose |
|---------|------|---------------|---------|
| `#vibeSection` | card | [queue-wizard.html:377]() | Container for vibe builder UI |
| `#vibeBuild` | button | [queue-wizard.html:404]() | Initiates vibe discovery job |
| `#sendVibeToMoode` | button | [queue-wizard.html:405]() | Sends completed vibe list to queue |
| `#vibeProgressWrap` | div | [queue-wizard.html:409]() | Progress bar container (toggleable) |
| `#vibeProgressBar` | progress | [queue-wizard.html:411]() | Visual progress indicator |
| `#vibeCancelBtn` | button | [queue-wizard.html:413]() | Cancel job or send (dual mode) |
| `showVibeProgress()` | function | [scripts/queue-wizard.js:127]() | Displays progress UI |
| `setVibeProgress()` | function | [scripts/queue-wizard.js:140]() | Updates progress values |
| `setCancelButtonMode()` | function | [scripts/queue-wizard.js:152]() | Switches cancel button behavior |
| `startFakeVibeProgress()` | function | [scripts/queue-wizard.js:181]() | Fake progress during network wait |
| `describeVibePick()` | function | [scripts/queue-wizard.js:205]() | Formats track with discovery method |
| `syncVibeAvailability()` | function | [scripts/queue-wizard.js:247]() | Checks Last.fm config, hides if disabled |

**Sources**: [queue-wizard.html:377-416](), [scripts/queue-wizard.js:112-266]()