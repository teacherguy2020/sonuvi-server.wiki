**Purpose**: This page documents playlist management within the Queue Wizard, including loading existing playlists, creating new playlists with auto-generated covers, and managing YouTube manifest-backed playlists. For information about building queues from filters or vibes, see [Filter Builder](#3.2) and [Vibe Builder](#3.3). For the overall Queue Wizard interface, see [Queue Wizard Interface](#3.1).

---

## Overview

The playlist management system provides workflows for:

1. **Loading existing playlists** from moOde into the preview queue
2. **Creating new playlists** by saving current queue contents with auto-generated collage covers
3. **Editing existing playlists** by loading, modifying, and overwriting them
4. **Direct loading** of YouTube manifest-backed playlists to avoid stale stream URLs
5. **Collage generation** that creates 4-up grid covers from album art

**Sources**: [queue-wizard.html:302-326](), [scripts/queue-wizard.js:1440-1623]()

---

## Playlist Loading Workflow

### Basic Loading Process

```mermaid
graph TB
    FetchList["GET /config/queue-wizard/playlists<br/>fetch playlist names"]
    RenderCarousel["renderExistingPlaylistCarousel()<br/>display playlist covers"]
    UserSelect["User clicks playlist cover(s)<br/>multi-select enabled"]
    PreviewCheck{"Is manifest-backed<br/>YouTube playlist?"}
    PreviewPath["fetchExistingSelectedTracks()<br/>GET /playlist-preview"]
    DirectPath["loadPlaylistToQueueNow()<br/>POST /load-playlist"]
    DisplayPreview["setCurrentList('existing', tracks)<br/>show in preview table"]
    QueueLoad["Direct to moOde queue<br/>rebuild YouTube streams"]
    
    FetchList --> RenderCarousel
    RenderCarousel --> UserSelect
    UserSelect --> PreviewCheck
    PreviewCheck -->|"No, regular playlist"| PreviewPath
    PreviewCheck -->|"Yes, has manifest"| DirectPath
    PreviewPath --> DisplayPreview
    DirectPath --> QueueLoad
    
    style PreviewPath fill:#e8f4f8
    style DirectPath fill:#f8e8e8
```

**Sources**: [scripts/queue-wizard.js:1440-1508](), [scripts/queue-wizard.js:1510-1571]()

### Playlist Selection UI

The existing playlist section uses a **carousel-based multi-select interface**:

| Component | Function | Location |
|-----------|----------|----------|
| `existingPlaylistCarousel` | Horizontal scrollable grid of playlist covers | [queue-wizard.html:313]() |
| `selectedExistingPlaylists` | Set tracking user's multi-select state | [scripts/queue-wizard.js:108]() |
| `existingEditLockName` | Locks carousel during edit mode | [scripts/queue-wizard.js:110]() |
| `renderExistingPlaylistCarousel()` | Renders covers with checkmarks for selected items | [scripts/queue-wizard.js:1382-1416]() |

**Multi-select behavior** (lines 3103-3140):
1. User clicks playlist cover → toggle selection
2. Visual checkmark overlay appears on selected items
3. First selected item syncs to legacy `<select>` element for compatibility
4. Locked-out playlists (during edit) display with reduced opacity

**Sources**: [scripts/queue-wizard.js:1382-1416](), [scripts/queue-wizard.js:3103-3140]()

---

## YouTube Manifest Handling

### Why Direct Loading Exists

YouTube playlists backed by manifest files (`.m3u` files with `yt-dlp` URLs) require special handling:

**Problem**: Stream URLs expire after ~45 minutes, so previewing tracks would show stale URLs that fail on playback.

**Solution**: The `load-playlist` endpoint rebuilds YouTube streams on-demand by re-resolving URLs through `yt-dlp`.

```mermaid
graph LR
    PlaylistFile["playlist.m3u<br/>Contains YouTube URLs"]
    CheckExpiry{"URLs expired?"}
    Rebuild["yt-dlp resolve<br/>fresh stream URLs"]
    LoadQueue["Add to MPD queue<br/>with fresh URLs"]
    
    PlaylistFile --> CheckExpiry
    CheckExpiry -->|"Yes, stale"| Rebuild
    CheckExpiry -->|"No, valid"| LoadQueue
    Rebuild --> LoadQueue
    
    style Rebuild fill:#f8e8e8
```

### Load-Playlist Endpoint

**Route**: `POST /config/queue-wizard/load-playlist`

**Request body**:
```json
{
  "playlist": "YouTube Playlist Name",
  "mode": "replace",
  "play": true
}
```

**Response** (lines 1548-1551):
```json
{
  "ok": true,
  "added": 25,
  "rebuiltYoutube": 12
}
```

**Backend behavior**: The endpoint distinguishes manifest playlists and triggers YouTube stream rebuilding as needed (see [YouTube Integration](#6.2) for details).

**Sources**: [scripts/queue-wizard.js:1510-1571](), [scripts/queue-wizard.js:2705-2736]()

---

## Collage Cover Generation

### 4-Up Grid Algorithm

The system generates **4-up grid covers** (2x2 layout) from album art:

```mermaid
graph TB
    Input["currentTracks array<br/>up to 240 candidates"]
    Extract["collageCandidateFiles()<br/>deduplicate files"]
    Analyze["shouldForceSingleCover()<br/>check if all same album"]
    ForceSingle{"Single album<br/>detected?"}
    SinglePath["Use first track art<br/>full-size cover"]
    GridPath["Select 4 unique covers<br/>compose 2x2 grid"]
    Sharp["sharp resize/composite<br/>640x640 output"]
    Base64["dataBase64 response<br/>or save to moOde"]
    
    Input --> Extract
    Extract --> Analyze
    Analyze --> ForceSingle
    ForceSingle -->|"Yes"| SinglePath
    ForceSingle -->|"No"| GridPath
    SinglePath --> Sharp
    GridPath --> Sharp
    Sharp --> Base64
    
    style Sharp fill:#e8f4f8
```

**Sources**: [scripts/queue-wizard.js:2109-2295](), [scripts/queue-wizard.js:2143-2153]()

### Collage Preview vs Save

**Preview mode** (lines 2155-2223):
- Called during list building (vibe, filters)
- Returns `dataBase64` for inline display
- Does NOT require playlist name
- Caches result using `lastPreviewSig` to prevent redundant generation

**Save mode** (lines 2224-2295):
- Called during `doSavePlaylistOnly()`
- Writes cover to moOde filesystem: `/imagesw/playlist-covers/{name}.jpg`
- Requires valid playlist name
- Supports `preserveExistingCover` flag for edit overwrites

**Deduplication**: The `lastCollageSig` cache key (lines 2137-2140) prevents regenerating identical collages:
```javascript
function computeCollageSig(name, files) {
  const head = files.slice(0, 50).join('|');
  return `${name}::${files.length}::${head}`;
}
```

**Sources**: [scripts/queue-wizard.js:2155-2295](), [scripts/queue-wizard.js:2137-2140]()

### Cover Fallback Logic

moOde stores playlist covers with exact names and "safe" names (sanitized for filesystem):

```mermaid
graph LR
    Request["Load cover for<br/>'My Playlist (2024)'"]
    TryExact["Try exact:<br/>My Playlist (2024).jpg"]
    TrySafe["Try safe:<br/>My_Playlist_2024.jpg"]
    Fallback["Fallback:<br/>default-cover.jpg"]
    
    Request --> TryExact
    TryExact -->|"404"| TrySafe
    TrySafe -->|"404"| Fallback
    TryExact -->|"200"| Display["Display cover"]
    TrySafe -->|"200"| Display
    
    style Fallback fill:#f8e8e8
```

**Functions**:
- `playlistCoverUrl(name, useSafe)` (lines 280-284): generates URL with optional safe-name encoding
- `setImgPlaylistCoverFallback()` (lines 286-302): sets `img.src` with automatic fallback chain
- `forceReloadCoverUntilItLoads()` (lines 1057-1098): polls with exponential backoff (up to 10 tries) to wait for cover write

**Sources**: [scripts/queue-wizard.js:276-302](), [scripts/queue-wizard.js:1057-1098]()

---

## Save Playlist Workflow

### Save-Only Operation

The `doSavePlaylistOnly()` function (lines 2380-2528) creates or overwrites playlists **without modifying the active queue**:

**Atomic operation**:
1. Validate playlist name (no `/` or `\` characters)
2. Confirm overwrite if name exists
3. Generate or preserve cover image
4. Send to `POST /config/queue-wizard/apply` with `saveOnly: true`
5. Clear preview queue after successful save
6. Reload playlist carousel with updated list

**Request payload** (lines 2476-2491):
```json
{
  "mode": "append",
  "keepNowPlaying": true,
  "tracks": ["file1.flac", "file2.mp3"],
  "shuffle": false,
  "forceRandomOff": false,
  "playlistName": "My New Playlist",
  "generateCollage": true,
  "previewCoverBase64": "...",
  "previewCoverMimeType": "image/jpeg",
  "saveOnly": true
}
```

**Cover preservation** (lines 2427-2434): When editing existing playlists, the system checks if a cover already exists and preserves it unless user manually refreshed the preview.

**Sources**: [scripts/queue-wizard.js:2380-2528](), [scripts/queue-wizard.js:2427-2434]()

### Name Validation

**Playlist name rules** (lines 634-652):

| Rule | Reason |
|------|--------|
| No `/` or `\` | Breaks filesystem paths and SSH scripts |
| No `<>:"|?*` | Invalid filesystem characters |
| Max 80 characters | Prevents path length issues |
| Non-empty | Required for save operation |

**Sanitization function** `sanitizePlaylistName()` (lines 654-660):
```javascript
return String(raw || '')
  .replace(/[\/\\\0<>:"|?*]/g, ' ')
  .replace(/\s+/g, ' ')
  .trim()
  .slice(0, 80);
```

**Sources**: [scripts/queue-wizard.js:634-660]()

---

## Edit Existing Playlist

### Edit Workflow

```mermaid
sequenceDiagram
    participant User
    participant Carousel
    participant Preview as "Preview Queue"
    participant Input as "Playlist Name Input"
    participant Save as "Save Button"
    
    User->>Carousel: Click "Edit" button
    Carousel->>Preview: Load tracks into preview
    Carousel->>Input: Prefill with playlist name
    Note over Carousel: Lock carousel to this playlist
    User->>Preview: Add/remove/reorder tracks
    User->>Save: Click "Save Playlist + Cover"
    Save->>API: POST /apply with saveOnly
    API-->>Save: Success (overwrite)
    Save->>Carousel: Unlock carousel
    Save->>Preview: Clear preview queue
```

**Implementation** `editExistingPlaylist()` (lines 1598-1623):

1. Load selected playlist tracks into preview
2. Lock carousel by setting `existingEditLockName` (lines 1606-1616)
3. Enable save mode and prefill playlist name
4. Switch to Filter Builder so user can add more tracks
5. On save, overwrite existing playlist
6. Unlock carousel and clear selection state

**UI indicators**:
- Locked-out playlists display with `opacity: .42` and `pointer-events: none`
- Currently editing playlist shows normal styling
- Visual checkmark remains on edited playlist until save completes

**Sources**: [scripts/queue-wizard.js:1598-1623](), [scripts/queue-wizard.js:1606-1616]()

---

## Suggested Playlist Names

### Auto-Naming Algorithm

The `suggestedPlaylistName()` function (lines 662-733) generates context-aware names:

**Priority order**:

1. **Vibe lists**: `"Vibe Mix — {topArtist}"`
2. **Podcast lists**: `"{showName} Picks"`
3. **Existing playlists**: `"{originalName} Rebuild"`
4. **Filter-based**:
   - If artists selected: up to 3 artists joined with hyphens (e.g., `"Mayer-Sting-Clapton"`)
   - Else if albums selected: first album + `" and more"` if multiple
   - Else if genres selected: `"{genre} Mix"`
5. **Fallback**: Track metadata analysis (most frequent artist/genre)
6. **Ultimate fallback**: `"Queue Wizard Mix"`

**Example logic** (lines 711-716):
```javascript
if (selectedArtists.length) {
  const names = selectedArtists.slice(0, 3);
  const base = names.join('-');
  if (selectedGenres.length || selectedAlbums.length) 
    return sanitizePlaylistName(`${base} Mix`);
  return sanitizePlaylistName(base);
}
```

**Sources**: [scripts/queue-wizard.js:662-733](), [scripts/queue-wizard.js:711-716]()

---

## API Endpoints Reference

### Playlist Operations

| Endpoint | Method | Purpose | Key Parameters |
|----------|--------|---------|----------------|
| `/config/queue-wizard/playlists` | GET | Fetch all playlist names | `x-track-key` header |
| `/config/queue-wizard/playlist-preview` | GET | Preview playlist tracks (non-manifest) | `?playlist={name}` |
| `/config/queue-wizard/load-playlist` | POST | Direct load (rebuilds YouTube) | `{playlist, mode, play}` |
| `/config/queue-wizard/delete-playlist` | POST | Delete playlist + cover | `{playlist}` |
| `/config/queue-wizard/apply` | POST | Save playlist + generate collage | `{playlistName, tracks, generateCollage, saveOnly}` |
| `/config/queue-wizard/collage-preview` | POST | Generate collage preview | `{playlistName, tracks, forceSingle}` |

**Sources**: [scripts/queue-wizard.js:1440-1596](), [scripts/queue-wizard.js:2380-2528]()

### Apply Endpoint Parameters

The `/apply` endpoint serves multiple purposes (send to queue, save playlist, or both):

**Key flags**:

| Parameter | Type | Purpose |
|-----------|------|---------|
| `mode` | `"replace"` \| `"append"` | Queue insertion mode |
| `keepNowPlaying` | boolean | If `mode=replace`, keep current track (crop) |
| `tracks` | string[] | File paths to add/save |
| `shuffle` | boolean | Enable MPD random mode |
| `forceRandomOff` | boolean | Disable MPD random mode |
| `fastStart` | boolean | Start playback ASAP (queue loads in background) |
| `playlistName` | string? | If provided, save as playlist |
| `generateCollage` | boolean | Create 4-up grid cover |
| `previewCoverBase64` | string? | Inline cover data (skip generation) |
| `saveOnly` | boolean | Save playlist without modifying queue |

**Response** (example from lines 2777-2796):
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
  "failedFiles": [],
  "playlistError": null,
  "collageError": null
}
```

**Sources**: [scripts/queue-wizard.js:2476-2491](), [scripts/queue-wizard.js:2777-2796]()

---

## Delete Playlist

### Delete Workflow

**Function**: `deleteExistingPlaylist()` (lines 1573-1596)

**Steps**:
1. Confirm deletion via `confirm()` dialog
2. POST to `/config/queue-wizard/delete-playlist`
3. Remove from `selectedExistingPlaylists` set
4. Reload playlist carousel to reflect deletion
5. Backend deletes both `.m3u` file and cover image

**UI safety**:
- Requires explicit confirmation: `Delete playlist "{name}"? This cannot be undone.`
- No undo mechanism available
- Immediate visual feedback (removed from carousel)

**Sources**: [scripts/queue-wizard.js:1573-1596]()

---

## Preview vs Direct Load Decision Tree

```mermaid
graph TB
    Start["User selects playlist(s)"]
    MultiCheck{"Multiple playlists<br/>selected?"}
    ManifestCheck{"Playlist has<br/>YouTube manifest?"}
    Preview["Preview Mode:<br/>fetchExistingSelectedTracks()<br/>Show in table"]
    DirectLoad["Direct Load Mode:<br/>loadPlaylistToQueueNow()<br/>Rebuild + send to queue"]
    
    Start --> MultiCheck
    MultiCheck -->|"Yes, 2+"| DirectLoad
    MultiCheck -->|"No, single"| ManifestCheck
    ManifestCheck -->|"Yes"| DirectLoad
    ManifestCheck -->|"No"| Preview
    
    style Preview fill:#e8f4f8
    style DirectLoad fill:#f8e8e8
```

**Detection logic** (lines 2600-2630):
- Backend returns empty track array for manifest playlists
- Frontend checks `tracks.length === 0` but `names.length > 0`
- Sets `existingNeedsDirectLoad = true` flag
- Bypasses preview table and calls load-playlist endpoint

**Sources**: [scripts/queue-wizard.js:2600-2630]()

---

## State Management

### Key State Variables

| Variable | Type | Purpose | Location |
|----------|------|---------|----------|
| `selectedExistingPlaylists` | Set<string> | Multi-select state | [scripts/queue-wizard.js:108]() |
| `existingEditLockName` | string | Playlist being edited | [scripts/queue-wizard.js:110]() |
| `existingCarouselSavedScrollLeft` | number | Preserve scroll position | [scripts/queue-wizard.js:109]() |
| `currentListSource` | string | Active builder (`'existing'`, etc.) | [scripts/queue-wizard.js:90]() |
| `lastCollageSig` | string | Collage cache key | [scripts/queue-wizard.js:95]() |
| `lastPreviewDataBase64` | string | Cached preview image data | [scripts/queue-wizard.js:98]() |

**Source list synchronization** (lines 987-1002):
```javascript
function setCurrentList(source, tracks) {
  currentListSource = source || 'none';
  currentTracks = Array.isArray(tracks) ? tracks.slice() : [];
  listOrderShuffled = false;
  
  renderTracksToTable(currentTracks);
  if (coverCardEl) {
    coverCardEl.style.display = 
      (source === 'podcast' || source === 'radio') ? 'none' : '';
  }
  lastCollageSig = '';
  refreshCurrentListMetaAndUi();
}
```

**Sources**: [scripts/queue-wizard.js:87-110](), [scripts/queue-wizard.js:987-1002]()

---

## Cover Preview Suppression

### UI Responsiveness Optimization

The system suppresses collage generation during rapid UI interactions (lines 239-241):

```javascript
function suppressCollageForUi(ms = 1200) {
  collageSuppressedUntil = Date.now() + Number(ms || 1200);
}
```

**Triggered by** (lines 2972-3021):
- Mode radio button changes (`replace`/`append`)
- Crop checkbox toggles
- Shuffle operations

**Purpose**: Prevent expensive collage API calls while user is still adjusting queue settings. Generation resumes after 1200ms of no changes.

**Sources**: [scripts/queue-wizard.js:239-241](), [scripts/queue-wizard.js:2972-3021]()

---

## Integration Points

### Coordination with Other Builders

Playlist management interacts with other queue builders:

```mermaid
graph LR
    Existing["Existing Playlists<br/>Builder"]
    Filter["Filter Builder<br/>(3.2)"]
    Vibe["Vibe Builder<br/>(3.3)"]
    Preview["Preview Queue<br/>currentTracks[]"]
    Save["Save Playlist<br/>+ Cover"]
    
    Existing -->|"Load tracks"| Preview
    Filter -->|"Add/modify"| Preview
    Vibe -->|"Generate"| Preview
    Preview -->|"Any source"| Save
    
    style Preview fill:#e8f4f8
    style Save fill:#f8e8e8
```

**Edit workflow bridge** (lines 1617-1621):
- Edit starts in Existing Playlists builder
- Switches to Filter Builder: `activateBuilder('filters')`
- User adds more tracks via filters
- Save overwrites original playlist with expanded content

**Sources**: [scripts/queue-wizard.js:1617-1621]()