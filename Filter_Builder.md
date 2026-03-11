# Filter Builder

# Filter Builder

Relevant source files

* [queue-wizard.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html)
* [scripts/queue-wizard.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js)

## Purpose and Scope

The Filter Builder is a metadata-based queue construction tool within the Queue Wizard system. It allows users to select tracks by genre, artist, album, and rating criteria, preview the matching tracks, and send the resulting list to moOde's playback queue. The Filter Builder provides both traditional multi-select filter controls and a modern quick-search interface for rapid filter composition.

For AI-powered queue generation, see [Vibe Builder](/teacherguy2020/now-playing/3.3-vibe-builder). For loading pre-existing playlists, see [Playlist Management](/teacherguy2020/now-playing/3.4-playlist-management). For the overall Queue Wizard interface structure, see [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface).

**Sources:** [queue-wizard.html328-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L328-L374) [scripts/queue-wizard.js1932-1982](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1932-L1982)

---

## Architecture Overview

The Filter Builder operates as a reactive form: user selections trigger preview generation via the backend API, which queries the MPD library for matching tracks. The resulting track list is displayed in a preview table where users can reorder, remove, or rate tracks before sending the final queue to moOde.

**Sources:** [queue-wizard.html328-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L328-L374) [scripts/queue-wizard.js1-3543](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1-L3543)

---

## User Interface Components

### Filter Selection Controls

The Filter Builder presents four multi-select boxes and two scalar controls arranged in a responsive grid:

| Control | Element ID | Purpose | Size |
| --- | --- | --- | --- |
| Genres | `#genres` | Include tracks from selected genres | 8 rows |
| Artists | `#artists` | Include tracks from selected artists | 8 rows |
| Albums | `#albums` | Include tracks from selected albums | 8 rows |
| Exclude Genres | `#excludeGenres` | Exclude tracks from unwanted genres | 8 rows |
| Min Rating | `#minRating` | Filter by minimum star rating (0-5) | Single select |
| Max Tracks | `#maxTracks` | Limit result set size (1-5000) | Number input |

The grid layout uses CSS Grid with `grid-template-columns: repeat(4, minmax(180px, 1fr))` for desktop and collapses to single column on mobile devices (< 900px viewport width).

**Default Behavior:** The "Christmas" genre is pre-selected in the Exclude Genres list on initial load to prevent holiday music from appearing in most filtered results.

**Sources:** [queue-wizard.html356-361](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L356-L361) [scripts/queue-wizard.js1680-1685](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1680-L1685)

---

### Quick Search System

The Quick Search input (`#filterQuickSearch`) provides type-ahead filtering across all available filter options with immediate visual feedback.

**Index Structure:** The `filterQuickIndex` array is built on page load by `rebuildFilterQuickIndex()` and contains objects with:

* `type`: "Genre" | "Artist" | "Album" | "Exclude genre" | "Playlist"
* `value`: The filter value (e.g., "Rock")
* `label`: Display text
* `lower`: Lowercased label for case-insensitive matching

**Scoring:** Search results are scored by substring position: exact prefix match = 0, later match = 10 + position. Results are grouped by type with a maximum of 12 items per type.

**Sources:** [scripts/queue-wizard.js1138-1222](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1138-L1222) [scripts/queue-wizard.js1425-1464](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1425-L1464)

---

### Quick Search Action Buttons

Each quick search result row provides three action buttons:

The toggle button (`data-quick-add`) is only available for multi-selectable items (Genre, Artist, Album, Exclude genre) and visually indicates selection state with a green checkmark.

**Sources:** [scripts/queue-wizard.js1204-1215](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1204-L1215) [scripts/queue-wizard.js1276-1337](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1276-L1337)

---

### Preview Results Table

The preview table (`#results`) displays matching tracks with inline controls for rating, removal, and drag-and-drop reordering.

**Table Columns:**

* **Action:** Remove button
* **Art:** 36×36px album art thumbnail
* **Artist:** Track artist name
* **Title:** Track title
* **Date:** Publication date (podcast episodes only)
* **Album:** Album name
* **Genre:** Genre tag(s)
* **Order:** Drag handle (☰) for reordering

**Row Rendering:** Tracks are rendered up to `MAX_RENDER_ROWS` (1000) by `renderTracksToTable()`. Each row has `data-track-idx` attribute and `draggable="true"` for reorder operations.

**Sources:** [scripts/queue-wizard.js753-783](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L753-L783) [scripts/queue-wizard.js786-819](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L786-L819)

---

## Data Flow

### Loading Filter Options

The `loadOptions()` function executes on page load and populates all filter controls with metadata from the MPD library. The API response includes sorted, deduplicated lists of all genres, artists, and albums available in the music library.

**Error Handling:** If the API request fails, the UI remains in loading state with a status message. No default/fallback values are populated.

**Sources:** [scripts/queue-wizard.js1657-1696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1657-L1696)

---

### Preview Generation Workflow

**Debouncing:** Filter changes trigger `schedulePreview()` which debounces calls to `doPreview()` with a 250ms delay to prevent excessive API requests during rapid selection changes.

**Filter Payload Structure:**

**Busy State:** The `busy` flag prevents concurrent preview operations. The UI is disabled during preview generation to prevent race conditions.

**Sources:** [scripts/queue-wizard.js1932-1982](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1932-L1982) [scripts/queue-wizard.js1933-1936](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1933-L1936)

---

### Track List State Management

The preview system maintains three synchronized state variables:

| Variable | Type | Purpose |
| --- | --- | --- |
| `currentListSource` | String | Source identifier: 'filters' | 'vibe' | 'existing' | 'podcast' | 'radio' | 'queue' | 'none' |
| `currentTracks` | Array | Full track metadata objects (artist, title, album, file, rating, etc.) |
| `currentFiles` | Array | Extracted file paths from `currentTracks` for queue operations |

**Update Function:**

The `refreshCurrentListMetaAndUi()` function extracts file paths, updates the status display, enables/disables send buttons based on source, and triggers collage preview generation.

**Sources:** [scripts/queue-wizard.js987-1002](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L987-L1002) [scripts/queue-wizard.js928-953](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L928-L953)

---

### Send to moOde Workflow

**Mode Options:**

* **Replace + Clear:** Delete entire queue, add new tracks
* **Replace + Crop:** Keep currently playing track, delete all others, add new tracks
* **Append:** Add new tracks to end of existing queue

**Random Mode Handling:** If the list was shuffled in the preview UI (`listOrderShuffled = true`), the send operation includes `forceRandomOff: true` to disable MPD's random mode, ensuring the user-specified order is preserved.

**Fast Start:** If `#fastStartQueue` is checked (default), the first track begins playing immediately while the remaining queue loads in the background.

**Sources:** [scripts/queue-wizard.js2530-2833](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2530-L2833) [scripts/queue-wizard.js2691-2694](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2691-L2694)

---

## Implementation Details

### Filter State Persistence

The Filter Builder stores two preferences in `localStorage`:

| Key | Value | Purpose |
| --- | --- | --- |
| `nowplaying.queuewizard.maxTracks` | Number | Max tracks limit (persists across sessions) |
| `qw.fastStartQueue` | '0' | '1' | Fast start checkbox state |

The max tracks input is initialized from storage on page load:

**Sources:** [scripts/queue-wizard.js3478-3480](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3478-L3480) [scripts/queue-wizard.js477-482](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L477-L482)

---

### Rating Integration

The Filter Builder respects the global `ratingsEnabled` flag loaded from runtime configuration:

When ratings are disabled:

* The `#minRating` control is hidden (`display: none`)
* Rating filters default to 0 (no filtering)
* Star rating displays are removed from the preview table

**Sources:** [scripts/queue-wizard.js407-475](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L407-L475) [scripts/queue-wizard.js500-507](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L500-L507)

---

### Drag-and-Drop Reordering

Track rows in the preview table support drag-and-drop reordering with visual feedback:

**Event Handlers:**

* `dragstart`: Sets `dragTrackIdx`, adds `.dragging` class, creates custom drag ghost
* `dragover`: Calculates drop position (before/after based on Y coordinate), adds `.drop-before` or `.drop-after` class
* `dragend`: Clears visual indicators
* `drop`: Calls `moveTrack(fromIdx, toIdx)` to reorder `currentTracks` array

**Drop Position Logic:**

The `moveTrack()` function performs an in-place array reorder and re-renders the table to reflect the new order.

**Sources:** [scripts/queue-wizard.js3309-3378](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3309-L3378) [scripts/queue-wizard.js964-973](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L964-L973)

---

### Collage Preview Generation

When a filter preview is generated, the system can automatically generate a collage cover preview if the "Save Playlist" feature is enabled. The collage generation is triggered by `maybeGenerateCollagePreview()` after the track list is built.

**Collage Trigger Conditions:**

* `savePlaylistEnabled = true`
* Valid playlist name (passes `playlistNameProblems()` validation)
* Non-empty `currentFiles` array
* Not within suppression window (`collageSuppressedUntil`)

**Deduplication:** The collage system uses signature-based deduplication to avoid regenerating identical previews:

**Sources:** [scripts/queue-wizard.js2155-2295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2155-L2295) [scripts/queue-wizard.js2137-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2137-L2153)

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

**Sources:** [scripts/queue-wizard.js1101-1136](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1101-L1136)

---

## API Contract

### GET /config/queue-wizard/options

**Purpose:** Load available filter options from MPD library.

**Request Headers:**

* `x-track-key`: Authentication token

**Response:**

---

### POST /config/queue-wizard/preview

**Purpose:** Generate filtered track list based on metadata criteria.

**Request Headers:**

* `Content-Type: application/json`
* `x-track-key`: Authentication token

**Request Body:**

**Response:**

---

### POST /config/queue-wizard/apply

**Purpose:** Apply filtered track list to MPD queue.

**Request Body:**

**Response:**

**Sources:** [scripts/queue-wizard.js1657-1696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1657-L1696) [scripts/queue-wizard.js1960-1964](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1960-L1964) [scripts/queue-wizard.js2753-2774](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2753-L2774)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/3.2-filter-builder
