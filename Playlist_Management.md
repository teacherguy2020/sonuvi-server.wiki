# Playlist Management

# Playlist Management

Relevant source files

* [queue-wizard.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html)
* [scripts/queue-wizard.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js)

**Purpose**: This page documents playlist management within the Queue Wizard, including loading existing playlists, creating new playlists with auto-generated covers, and managing YouTube manifest-backed playlists. For information about building queues from filters or vibes, see [Filter Builder](/teacherguy2020/now-playing/3.2-filter-builder) and [Vibe Builder](/teacherguy2020/now-playing/3.3-vibe-builder). For the overall Queue Wizard interface, see [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface).

---

## Overview

The playlist management system provides workflows for:

1. **Loading existing playlists** from moOde into the preview queue
2. **Creating new playlists** by saving current queue contents with auto-generated collage covers
3. **Editing existing playlists** by loading, modifying, and overwriting them
4. **Direct loading** of YouTube manifest-backed playlists to avoid stale stream URLs
5. **Collage generation** that creates 4-up grid covers from album art

**Sources**: [queue-wizard.html302-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L302-L326) [scripts/queue-wizard.js1440-1623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1440-L1623)

---

## Playlist Loading Workflow

### Basic Loading Process

**Sources**: [scripts/queue-wizard.js1440-1508](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1440-L1508) [scripts/queue-wizard.js1510-1571](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1510-L1571)

### Playlist Selection UI

The existing playlist section uses a **carousel-based multi-select interface**:

| Component | Function | Location |
| --- | --- | --- |
| `existingPlaylistCarousel` | Horizontal scrollable grid of playlist covers | [queue-wizard.html313](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L313-L313) |
| `selectedExistingPlaylists` | Set tracking user's multi-select state | [scripts/queue-wizard.js108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L108-L108) |
| `existingEditLockName` | Locks carousel during edit mode | [scripts/queue-wizard.js110](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L110-L110) |
| `renderExistingPlaylistCarousel()` | Renders covers with checkmarks for selected items | [scripts/queue-wizard.js1382-1416](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1382-L1416) |

**Multi-select behavior** (lines 3103-3140):

1. User clicks playlist cover → toggle selection
2. Visual checkmark overlay appears on selected items
3. First selected item syncs to legacy `<select>` element for compatibility
4. Locked-out playlists (during edit) display with reduced opacity

**Sources**: [scripts/queue-wizard.js1382-1416](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1382-L1416) [scripts/queue-wizard.js3103-3140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3103-L3140)

---

## YouTube Manifest Handling

### Why Direct Loading Exists

YouTube playlists backed by manifest files (`.m3u` files with `yt-dlp` URLs) require special handling:

**Problem**: Stream URLs expire after ~45 minutes, so previewing tracks would show stale URLs that fail on playback.

**Solution**: The `load-playlist` endpoint rebuilds YouTube streams on-demand by re-resolving URLs through `yt-dlp`.

### Load-Playlist Endpoint

**Route**: `POST /config/queue-wizard/load-playlist`

**Request body**:

**Response** (lines 1548-1551):

**Backend behavior**: The endpoint distinguishes manifest playlists and triggers YouTube stream rebuilding as needed (see [YouTube Integration](/teacherguy2020/now-playing/6.2-youtube-integration) for details).

**Sources**: [scripts/queue-wizard.js1510-1571](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1510-L1571) [scripts/queue-wizard.js2705-2736](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2705-L2736)

---

## Collage Cover Generation

### 4-Up Grid Algorithm

The system generates **4-up grid covers** (2x2 layout) from album art:

**Sources**: [scripts/queue-wizard.js2109-2295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2109-L2295) [scripts/queue-wizard.js2143-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2143-L2153)

### Collage Preview vs Save

**Preview mode** (lines 2155-2223):

* Called during list building (vibe, filters)
* Returns `dataBase64` for inline display
* Does NOT require playlist name
* Caches result using `lastPreviewSig` to prevent redundant generation

**Save mode** (lines 2224-2295):

* Called during `doSavePlaylistOnly()`
* Writes cover to moOde filesystem: `/imagesw/playlist-covers/{name}.jpg`
* Requires valid playlist name
* Supports `preserveExistingCover` flag for edit overwrites

**Deduplication**: The `lastCollageSig` cache key (lines 2137-2140) prevents regenerating identical collages:

**Sources**: [scripts/queue-wizard.js2155-2295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2155-L2295) [scripts/queue-wizard.js2137-2140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2137-L2140)

### Cover Fallback Logic

moOde stores playlist covers with exact names and "safe" names (sanitized for filesystem):

**Functions**:

* `playlistCoverUrl(name, useSafe)` (lines 280-284): generates URL with optional safe-name encoding
* `setImgPlaylistCoverFallback()` (lines 286-302): sets `img.src` with automatic fallback chain
* `forceReloadCoverUntilItLoads()` (lines 1057-1098): polls with exponential backoff (up to 10 tries) to wait for cover write

**Sources**: [scripts/queue-wizard.js276-302](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L276-L302) [scripts/queue-wizard.js1057-1098](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1057-L1098)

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

**Cover preservation** (lines 2427-2434): When editing existing playlists, the system checks if a cover already exists and preserves it unless user manually refreshed the preview.

**Sources**: [scripts/queue-wizard.js2380-2528](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2380-L2528) [scripts/queue-wizard.js2427-2434](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2427-L2434)

### Name Validation

**Playlist name rules** (lines 634-652):

| Rule | Reason |
| --- | --- |
| No `/` or `\` | Breaks filesystem paths and SSH scripts |
| No `<>:" | ?\*` |
| Max 80 characters | Prevents path length issues |
| Non-empty | Required for save operation |

**Sanitization function** `sanitizePlaylistName()` (lines 654-660):

**Sources**: [scripts/queue-wizard.js634-660](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L634-L660)

---

## Edit Existing Playlist

### Edit Workflow

**Implementation** `editExistingPlaylist()` (lines 1598-1623):

1. Load selected playlist tracks into preview
2. Lock carousel by setting `existingEditLockName` (lines 1606-1616)
3. Enable save mode and prefill playlist name
4. Switch to Filter Builder so user can add more tracks
5. On save, overwrite existing playlist
6. Unlock carousel and clear selection state

**UI indicators**:

* Locked-out playlists display with `opacity: .42` and `pointer-events: none`
* Currently editing playlist shows normal styling
* Visual checkmark remains on edited playlist until save completes

**Sources**: [scripts/queue-wizard.js1598-1623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1598-L1623) [scripts/queue-wizard.js1606-1616](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1606-L1616)

---

## Suggested Playlist Names

### Auto-Naming Algorithm

The `suggestedPlaylistName()` function (lines 662-733) generates context-aware names:

**Priority order**:

1. **Vibe lists**: `"Vibe Mix — {topArtist}"`
2. **Podcast lists**: `"{showName} Picks"`
3. **Existing playlists**: `"{originalName} Rebuild"`
4. **Filter-based**:
   * If artists selected: up to 3 artists joined with hyphens (e.g., `"Mayer-Sting-Clapton"`)
   * Else if albums selected: first album + `" and more"` if multiple
   * Else if genres selected: `"{genre} Mix"`
5. **Fallback**: Track metadata analysis (most frequent artist/genre)
6. **Ultimate fallback**: `"Queue Wizard Mix"`

**Example logic** (lines 711-716):

**Sources**: [scripts/queue-wizard.js662-733](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L662-L733) [scripts/queue-wizard.js711-716](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L711-L716)

---

## API Endpoints Reference

### Playlist Operations

| Endpoint | Method | Purpose | Key Parameters |
| --- | --- | --- | --- |
| `/config/queue-wizard/playlists` | GET | Fetch all playlist names | `x-track-key` header |
| `/config/queue-wizard/playlist-preview` | GET | Preview playlist tracks (non-manifest) | `?playlist={name}` |
| `/config/queue-wizard/load-playlist` | POST | Direct load (rebuilds YouTube) | `{playlist, mode, play}` |
| `/config/queue-wizard/delete-playlist` | POST | Delete playlist + cover | `{playlist}` |
| `/config/queue-wizard/apply` | POST | Save playlist + generate collage | `{playlistName, tracks, generateCollage, saveOnly}` |
| `/config/queue-wizard/collage-preview` | POST | Generate collage preview | `{playlistName, tracks, forceSingle}` |

**Sources**: [scripts/queue-wizard.js1440-1596](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1440-L1596) [scripts/queue-wizard.js2380-2528](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2380-L2528)

### Apply Endpoint Parameters

The `/apply` endpoint serves multiple purposes (send to queue, save playlist, or both):

**Key flags**:

| Parameter | Type | Purpose |
| --- | --- | --- |
| `mode` | `"replace"` | `"append"` | Queue insertion mode |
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

**Sources**: [scripts/queue-wizard.js2476-2491](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2476-L2491) [scripts/queue-wizard.js2777-2796](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2777-L2796)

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

* Requires explicit confirmation: `Delete playlist "{name}"? This cannot be undone.`
* No undo mechanism available
* Immediate visual feedback (removed from carousel)

**Sources**: [scripts/queue-wizard.js1573-1596](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1573-L1596)

---

## Preview vs Direct Load Decision Tree

**Detection logic** (lines 2600-2630):

* Backend returns empty track array for manifest playlists
* Frontend checks `tracks.length === 0` but `names.length > 0`
* Sets `existingNeedsDirectLoad = true` flag
* Bypasses preview table and calls load-playlist endpoint

**Sources**: [scripts/queue-wizard.js2600-2630](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2600-L2630)

---

## State Management

### Key State Variables

| Variable | Type | Purpose | Location |
| --- | --- | --- | --- |
| `selectedExistingPlaylists` | Set | Multi-select state | [scripts/queue-wizard.js108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L108-L108) |
| `existingEditLockName` | string | Playlist being edited | [scripts/queue-wizard.js110](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L110-L110) |
| `existingCarouselSavedScrollLeft` | number | Preserve scroll position | [scripts/queue-wizard.js109](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L109-L109) |
| `currentListSource` | string | Active builder (`'existing'`, etc.) | [scripts/queue-wizard.js90](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L90-L90) |
| `lastCollageSig` | string | Collage cache key | [scripts/queue-wizard.js95](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L95-L95) |
| `lastPreviewDataBase64` | string | Cached preview image data | [scripts/queue-wizard.js98](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L98-L98) |

**Source list synchronization** (lines 987-1002):

**Sources**: [scripts/queue-wizard.js87-110](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L87-L110) [scripts/queue-wizard.js987-1002](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L987-L1002)

---

## Cover Preview Suppression

### UI Responsiveness Optimization

The system suppresses collage generation during rapid UI interactions (lines 239-241):

**Triggered by** (lines 2972-3021):

* Mode radio button changes (`replace`/`append`)
* Crop checkbox toggles
* Shuffle operations

**Purpose**: Prevent expensive collage API calls while user is still adjusting queue settings. Generation resumes after 1200ms of no changes.

**Sources**: [scripts/queue-wizard.js239-241](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L239-L241) [scripts/queue-wizard.js2972-3021](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2972-L3021)

---

## Integration Points

### Coordination with Other Builders

Playlist management interacts with other queue builders:

**Edit workflow bridge** (lines 1617-1621):

* Edit starts in Existing Playlists builder
* Switches to Filter Builder: `activateBuilder('filters')`
* User adds more tracks via filters
* Save overwrites original playlist with expanded content

**Sources**: [scripts/queue-wizard.js1617-1621](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1617-L1621)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/3.4-playlist-management
