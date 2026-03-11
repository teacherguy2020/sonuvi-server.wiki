# Queue Wizard Interface

# Queue Wizard Interface

Relevant source files

* [queue-wizard.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html)
* [scripts/queue-wizard.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js)

## Purpose and Scope

The Queue Wizard Interface (`queue-wizard.html`) is the primary queue construction tool in the now-playing system. It provides five distinct builder modes for creating track lists, a preview editor for refining selections, and operations for sending queues to moOde or saving them as playlists with generated cover art.

This document covers the UI structure, client-side state management, and user interactions. For backend queue processing logic, see [Filter Builder](/teacherguy2020/now-playing/3.2-filter-builder), [Vibe Builder](/teacherguy2020/now-playing/3.3-vibe-builder), and [Playlist Management](/teacherguy2020/now-playing/3.4-playlist-management). For diagnostic queue inspection, see [Diagnostics Interface](/teacherguy2020/now-playing/9.3-diagnostics-interface).

**Sources:** [queue-wizard.html1-764](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L1-L764) [scripts/queue-wizard.js1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1-L100)

---

## Page Architecture

The Queue Wizard implements a tabbed builder interface with a shared preview/editing area. Each builder section remains mounted in the DOM to avoid layout reflows that cause scroll position jumps.

**Sources:** [queue-wizard.html263-453](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L263-L453) [scripts/queue-wizard.js86-92](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L86-L92)

---

## Builder Modes

### Filter Builder

The Filter Builder uses metadata-based filters (genres, artists, albums) with exclusions and rating thresholds to construct queues.

**Key Functions:**

* `doPreview()` [scripts/queue-wizard.js1938-1982](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1938-L1982) — Fetches filtered tracks from backend
* `schedulePreview(delayMs)` [scripts/queue-wizard.js1933-1936](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1933-L1936) — Debounces preview updates
* `renderFilterQuickResults(qRaw)` [scripts/queue-wizard.js1157-1222](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1157-L1222) — Renders quick search popover
* `quickActionSend(type, value, action)` [scripts/queue-wizard.js1276-1337](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1276-L1337) — Executes quick play/add operations

**Sources:** [queue-wizard.html328-375](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L328-L375) [scripts/queue-wizard.js1933-1982](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1933-L1982) [scripts/queue-wizard.js1138-1337](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1138-L1337)

---

### Vibe Builder

The Vibe Builder queries Last.fm to generate AI-powered track recommendations based on the currently playing track as a seed.

**State Variables:**

* `vibeJobId` [scripts/queue-wizard.js122](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L122-L122) — Current job identifier
* `vibeSince` [scripts/queue-wizard.js123](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L123-L123) — Incremental fetch cursor
* `vibePollTimer` [scripts/queue-wizard.js124](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L124-L124) — Polling interval handle
* `cancelMode` [scripts/queue-wizard.js125](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L125-L125) — Button mode: 'none' | 'cancel' | 'send'

**Key Functions:**

* `doVibeBuild()` [scripts/queue-wizard.js1985-2108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1985-L2108) — Initiates vibe job and polls for completion
* `showVibeProgress()` / `hideVibeProgress()` [scripts/queue-wizard.js127-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L127-L138) — Controls progress UI visibility
* `setCancelButtonMode(mode)` [scripts/queue-wizard.js152-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L152-L175) — Morphs cancel button into send button when complete

**Sources:** [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416) [scripts/queue-wizard.js1985-2108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1985-L2108) [scripts/queue-wizard.js112-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L217)

---

### Existing Playlists Builder

The Existing Playlists Builder displays a carousel of saved playlists with cover thumbnails and supports multi-selection, direct loading, editing, and deletion.

**Multi-Selection Logic:**

The carousel supports selecting multiple playlists. Clicking a cover toggles its selection state [scripts/queue-wizard.js3103-3140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3103-L3140) The send operation loads each playlist sequentially in append mode [scripts/queue-wizard.js1540-1552](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1540-L1552)

**Edit Workflow:**

Clicking "Edit" on a playlist [scripts/queue-wizard.js1598-1623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1598-L1623):

1. Loads playlist into `currentTracks`
2. Sets `existingEditLockName` to lock carousel to that playlist
3. Switches to Filter Builder for adding/removing tracks
4. Pre-fills `playlistName` for overwrite on save

**Direct Load for YouTube Manifests:**

Playlists backed by YouTube manifest files (which contain dynamic stream URLs that expire) bypass the preview path and use the `/load-playlist` endpoint directly [scripts/queue-wizard.js2705-2735](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2705-L2735) This endpoint rebuilds YouTube stream URLs on-the-fly.

**Sources:** [queue-wizard.html302-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L302-L326) [scripts/queue-wizard.js1382-1623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1382-L1623) [scripts/queue-wizard.js1510-1571](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1510-L1571) [scripts/queue-wizard.js2600-2735](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2600-L2735)

---

## Preview & Editing

### Track Table Rendering

The preview table displays built queues with inline controls for removal, rating, and favoriting (for radio streams).

**Rendering Logic:**

`renderTracksToTable(tracks)` [scripts/queue-wizard.js786-819](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L786-L819) builds HTML rows for each track. For podcasts, it detects the genre/album/file path containing "podcast" and formats the date column [scripts/queue-wizard.js821-836](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L821-L836) For radio streams (file contains `://`), it displays a favorite heart button [scripts/queue-wizard.js810](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L810-L810)

**Star Rating UI:**

Rating buttons are rendered only when `ratingsEnabled` is true [scripts/queue-wizard.js838-851](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L838-L851) Clicking a star sends an immediate rating update to `/diagnostics/playback` with action `'rate'` [scripts/queue-wizard.js3252-3270](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3252-L3270)

**Drag-and-Drop Implementation:**

Row reordering uses native HTML5 drag-and-drop [scripts/queue-wizard.js3309-3378](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3309-L3378):

1. `dragstart`: Sets `dragTrackIdx` and creates a custom drag ghost
2. `dragover`: Calculates drop position (before/after based on mouse Y) and shows visual indicator
3. `drop`: Calls `moveTrack(fromIdx, toIdx)` which splices the array and re-renders

**Sources:** [scripts/queue-wizard.js786-904](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L786-L904) [scripts/queue-wizard.js955-973](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L955-L973) [scripts/queue-wizard.js3309-3378](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3309-L3378)

---

### Shuffle Operation

The shuffle control applies Fisher-Yates in-place shuffle to `currentTracks` and sets the `listOrderShuffled` flag.

**Important:** The shuffle operation reorders the client-side preview list but does **not** enable MPD's random mode. When sending to moOde, `doSendToMoode()` sets `shuffle: false` and `forceRandomOff` based on `listOrderShuffled` [scripts/queue-wizard.js2652-2653](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2652-L2653)

**Sources:** [scripts/queue-wizard.js975-985](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L975-L985) [scripts/queue-wizard.js3010-3017](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3010-L3017)

---

## Collage Generation

The Queue Wizard generates 4-up grid collages for playlist covers by selecting diverse album art from the track list.

**Signature-Based Caching:**

`computeCollageSig(name, files)` [scripts/queue-wizard.js2137-2140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2137-L2140) creates a cache key from the playlist name, track count, and first 50 file paths. This prevents redundant collage generation for identical lists.

**Single vs. Grid Mode:**

`shouldForceSingleCover(tracks)` [scripts/queue-wizard.js2142-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2142-L2153) returns true if all tracks share the same album+artist. In single mode, the backend uses the first track's album art instead of generating a grid.

**Vibe Preview Special Case:**

Vibe builds always generate collage previews [scripts/queue-wizard.js2168-2223](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2168-L2223) even when "Save Playlist" is disabled. This preview-only path omits `playlistName` from the API request to prevent accidental playlist creation.

**Sources:** [scripts/queue-wizard.js2109-2295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2109-L2295) [scripts/queue-wizard.js2137-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2137-L2153)

---

## Send & Save Operations

### Send to moOde Flow

**Mode Parameter:**

* `replace`: Deletes queue content before adding tracks
* `append`: Adds tracks to end of queue

**keepNowPlaying (Crop):**

When `mode === 'replace'` and `keepNowPlaying === true`, the backend performs a "crop" operation: keeps the currently playing track at position 0 and deletes everything else before appending the new list [scripts/queue-wizard.js2780-2782](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2780-L2782)

**forceRandomOff:**

If the user shuffled the preview list (setting `listOrderShuffled = true`), the send operation instructs MPD to disable random mode [scripts/queue-wizard.js2653](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2653-L2653) This ensures the custom shuffle order is respected.

**Fast Start:**

When `fastStart === true`, the backend starts playback as soon as the first track is added, then continues loading the rest of the queue in the background. This provides instant feedback for large playlists.

**Sources:** [scripts/queue-wizard.js2530-2833](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2530-L2833) [scripts/queue-wizard.js2640-2775](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2640-L2775)

---

### Save Playlist Flow

**Playlist Name Validation:**

`playlistNameProblems(nameRaw)` [scripts/queue-wizard.js639-652](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L639-L652) checks for:

* Empty name
* Slash characters (`/` or `\`) which break filesystem paths
* Invalid characters: `<>:"|?*`
* Length > 80 characters

**Cover Preparation Fallbacks:**

The save operation attempts multiple strategies [scripts/queue-wizard.js2413-2456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2413-L2456):

1. Use cached `lastPreviewDataBase64` if signature matches
2. Extract from visible `img.src` data URI
3. If overwriting and no preview, check `hasMoodePlaylistCover(name)` and preserve existing
4. Force-generate new preview via `maybeGenerateCollagePreview(force: true)`

**saveOnly Flag:**

Setting `saveOnly: true` in the API request [scripts/queue-wizard.js2489](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2489-L2489) instructs the backend to save the playlist file and cover without modifying the MPD queue. This allows building and saving playlists for later use.

**Sources:** [scripts/queue-wizard.js2380-2528](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2380-L2528) [scripts/queue-wizard.js634-660](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L634-L660) [scripts/queue-wizard.js2413-2456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2413-L2456)

---

## State Management

### List Source Tracking

The `currentListSource` variable determines which builder created the current preview and controls button availability.

**Button Visibility Rules:**

Send button availability [scripts/queue-wizard.js600-607](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L600-L607):

* `#sendVibeToMoode`: Enabled only when `currentListSource === 'vibe'`
* `#sendRadioToMoode`: Enabled only when `currentListSource === 'radio'`
* `#sendPodcastToMoode`: Enabled only when `currentListSource === 'podcast'`
* `#sendExistingToMoode`: Enabled only when `currentListSource === 'existing'`

**Sources:** [scripts/queue-wizard.js86-92](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L86-L92) [scripts/queue-wizard.js987-1002](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L987-L1002) [scripts/queue-wizard.js600-607](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L600-L607)

---

### Builder Activation

The `activeBuilder` variable controls UI visibility and prevents layout thrashing from mounting/unmounting cards.

**Anti-Pattern Prevention:**

Early versions toggled `display: none` on inactive builders, causing the page height to change dramatically and resetting scroll position. The current implementation keeps all cards mounted and uses `classList.toggle('hidden', ...)` sparingly [scripts/queue-wizard.js218-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L218-L230) The comment explicitly notes: "Keep cards mounted/visible to avoid large layout reflows causing scroll jumps."

**Sources:** [scripts/queue-wizard.js232-237](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L232-L237) [scripts/queue-wizard.js218-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L218-L230)

---

## API Communication

### Primary Endpoints

| Endpoint | Method | Purpose | Key Parameters |
| --- | --- | --- | --- |
| `/config/queue-wizard/options` | GET | Fetch genres/artists/albums for filters | — |
| `/config/queue-wizard/preview` | POST | Generate filtered track list | `{genres[], artists[], albums[], excludeGenres[], minRating, maxTracks}` |
| `/config/queue-wizard/vibe-start` | POST | Initiate vibe job | `{targetQueue, minRating}` |
| `/config/queue-wizard/vibe-status/:jobId` | GET | Poll vibe progress | `?since=N` (incremental) |
| `/config/queue-wizard/vibe-cancel/:jobId` | POST | Cancel running vibe job | — |
| `/config/queue-wizard/playlists` | GET | List saved playlists | — |
| `/config/queue-wizard/playlist-preview` | GET | Preview playlist tracks | `?playlist=name` |
| `/config/queue-wizard/load-playlist` | POST | Load playlist directly to queue | `{playlist, mode, play}` |
| `/config/queue-wizard/delete-playlist` | POST | Delete saved playlist | `{playlist}` |
| `/config/queue-wizard/apply` | POST | Send queue or save playlist | `{mode, keepNowPlaying, tracks[], shuffle, forceRandomOff, fastStart, playlistName?, generateCollage?, previewCoverBase64?, saveOnly?}` |
| `/config/queue-wizard/collage-preview` | POST | Generate playlist cover | `{tracks[], playlistName?, forceSingle?, randomize?}` |
| `/config/queue-wizard/radio-favorite` | POST | Toggle radio station favorite | `{station, favorite}` |

**Authentication:**

All requests include the `x-track-key` header [scripts/queue-wizard.js389-391](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L389-L391):

**Sources:** [scripts/queue-wizard.js1657-1695](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1657-L1695) [scripts/queue-wizard.js1985-2108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1985-L2108) [scripts/queue-wizard.js2530-2833](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2530-L2833)

---

## Theme System Integration

The Queue Wizard implements a light/dark theme toggle with localStorage persistence.

**Initialization:**

On page load, `initTheme()` [scripts/queue-wizard.js317-321](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L317-L321) reads `localStorage.getItem('np-theme')` and applies the saved theme.

**Light Theme Overrides:**

The light theme uses a purple gradient background (`#8e79b6`) with semi-transparent cards and adjusted border colors [queue-wizard.html32-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L32-L76) Buttons use a blue gradient (`linear-gradient(180deg, #7c6cff, #6b5be8)`) [queue-wizard.html65](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L65-L65)

**Sources:** [queue-wizard.html237-260](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L237-L260) [queue-wizard.html32-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L32-L76) [scripts/queue-wizard.js304-321](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L304-L321) [scripts/queue-wizard.js2838-2842](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2838-L2842)

---

## Embedded Mode Stripping

When loaded in an iframe (e.g., from `app.html`), the Queue Wizard strips shell chrome elements to avoid duplication.

**iframe Height Synchronization:**

The Queue Wizard posts its computed height to the parent via `postMessage()` [queue-wizard.html588-622](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L588-L622) A MutationObserver watches for DOM changes and triggers height recalculation [queue-wizard.html615-616](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L615-L616)

**Sources:** [queue-wizard.html734-762](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L734-L762) [queue-wizard.html588-622](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L588-L622)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/3.1-queue-wizard-interface
