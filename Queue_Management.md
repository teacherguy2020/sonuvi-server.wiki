# Queue Management

# Queue Management

Relevant source files

* [queue-wizard.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html)
* [scripts/queue-wizard.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js)

## Purpose and Scope

This document describes the Queue Wizard system, which provides tools for building, previewing, and sending track lists to the moOde player queue. The Queue Wizard supports multiple queue construction methods including filter-based selection, AI-powered recommendations, and playlist management.

For information about the Queue Wizard user interface, see [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface). For details on filter-based queue building, see [Filter Builder](/teacherguy2020/now-playing/3.2-filter-builder). For AI-powered recommendations, see [Vibe Builder](/teacherguy2020/now-playing/3.3-vibe-builder). For playlist operations, see [Playlist Management](/teacherguy2020/now-playing/3.4-playlist-management).

---

## System Architecture

The Queue Wizard is a client-side application ([queue-wizard.html1-764](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L1-L764)) with extensive JavaScript logic ([scripts/queue-wizard.js1-3544](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1-L3544)) that communicates with backend API endpoints to build and manipulate queues.

### Queue Wizard Component Diagram

**Sources:** [queue-wizard.html302-452](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L302-L452) [scripts/queue-wizard.js8-111](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L8-L111) [scripts/queue-wizard.js1656-1696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1656-L1696)

---

## Queue Builder Modes

The Queue Wizard supports five distinct builder modes, each designed for different queue construction workflows.

### Builder Mode State Machine

**Sources:** [scripts/queue-wizard.js86-92](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L86-L92) [scripts/queue-wizard.js218-246](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L218-L246) [scripts/queue-wizard.js987-1002](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L987-L1002)

### Builder Mode Details

| Builder Mode | State Value | Primary Function | Key Elements |
| --- | --- | --- | --- |
| **Filter Builder** | `'filters'` | Genre/artist/album filtering | `genres`, `artists`, `albums`, `excludeGenres`, `minRating`, `maxTracks` selects |
| **Vibe Builder** | `'vibe'` | AI-powered recommendations via Last.fm | `vibeBuild` button, async job polling, `vibeProgressWrap` |
| **Existing Playlists** | `'existing'` | Load/edit saved playlists | `existingPlaylistCarousel`, multi-select support |
| **Podcast Builder** | `'podcast'` | Date-range podcast episode selection | `podcastShows`, `podcastDateFrom`, `podcastDateTo` |
| **Radio Builder** | `'radio'` | Radio station selection by genre/favorites | `radioGenres`, `radioFavoritesPreset` |

**Sources:** [scripts/queue-wizard.js987-1002](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L987-L1002) [queue-wizard.html328-375](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L328-L375) [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416) [queue-wizard.html302-326](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L302-L326)

---

## Filter Builder

The Filter Builder constructs queues by applying metadata filters to the music library.

### Filter Builder Data Flow

**Sources:** [scripts/queue-wizard.js1932-1982](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1932-L1982) [scripts/queue-wizard.js1656-1696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1656-L1696) [scripts/queue-wizard.js3383-3423](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3383-L3423)

### Filter Options

The Filter Builder uses multi-select elements populated from the music library:

* **Genres** (`#genres`) - Include these genres
* **Artists** (`#artists`) - Include these artists
* **Albums** (`#albums`) - Include these albums
* **Exclude Genres** (`#excludeGenres`) - Exclude these genres
* **Min Rating** (`#minRating`) - Minimum star rating (0-5)
* **Max Tracks** (`#maxTracks`) - Maximum result count (1-5000)

Preview generation is triggered automatically on filter changes with a 250ms debounce ([scripts/queue-wizard.js1933-1936](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1933-L1936)).

**Sources:** [queue-wizard.html343-361](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L343-L361) [scripts/queue-wizard.js1950-1958](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1950-L1958) [scripts/queue-wizard.js3383-3423](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3383-L3423)

### Quick Search

The Filter Builder includes a quick search feature that provides instant filtering across all metadata:

The quick search index is built from all `<option>` elements in the filter selects ([scripts/queue-wizard.js1138-1153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1138-L1153)) and supports fuzzy matching with relevance scoring ([scripts/queue-wizard.js1165-1174](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1165-L1174)).

**Sources:** [queue-wizard.html336-341](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L336-L341) [scripts/queue-wizard.js1138-1153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1138-L1153) [scripts/queue-wizard.js1157-1222](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1157-L1222) [scripts/queue-wizard.js1276-1337](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1276-L1337)

---

## Vibe Builder

The Vibe Builder uses Last.fm's similar track API to generate AI-powered queue recommendations based on the currently playing track.

### Vibe Job Lifecycle

**Sources:** [scripts/queue-wizard.js1984-2108](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1984-L2108) [scripts/queue-wizard.js2031-2097](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2031-L2097)

### Vibe Progress UI

The Vibe Builder provides real-time progress feedback through a multi-state progress system:

| State | UI Component | Purpose |
| --- | --- | --- |
| **Hidden** | `vibeProgressWrap.hidden` | Default state, no vibe job active |
| **Building** | `vibeProgressBar` + `vibeProgressText` | Shows current/total tracks with percentage |
| **Building Detail** | `vibeProgressDetail` | Shows latest picked track with method |
| **Cancel Button** | `vibeCancelBtn` mode='cancel' | Allows user to abort job |
| **Send Button** | `vibeCancelBtn` mode='send' | Quick-send completed vibe list |

The cancel button dynamically switches between "Cancel" and "Send vibe list to moOde" based on job state ([scripts/queue-wizard.js152-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L152-L175)).

**Sources:** [scripts/queue-wizard.js113-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L113-L175) [queue-wizard.html409-414](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L409-L414) [scripts/queue-wizard.js2008-2072](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2008-L2072)

### Vibe API Polling

**Sources:** [scripts/queue-wizard.js2016-2024](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2016-L2024) [scripts/queue-wizard.js2031-2082](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2031-L2082)

The vibe status endpoint supports incremental updates via the `since` parameter to avoid re-sending the entire track list on every poll ([scripts/queue-wizard.js2032-2034](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2032-L2034)).

**Sources:** [scripts/queue-wizard.js2031-2082](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2031-L2082)

---

## Track Preview and Manipulation

After any builder generates a track list, it is stored in the `currentTracks` state array and rendered to a preview table.

### Track List State

**Sources:** [scripts/queue-wizard.js89-93](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L89-L93) [scripts/queue-wizard.js955-973](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L955-L973) [scripts/queue-wizard.js975-985](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L975-L985) [scripts/queue-wizard.js928-953](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L928-L953)

### Track Preview Table

The preview table supports multiple interaction modes:

**Drag-and-Drop Reordering:**

* Tracks are rendered with `draggable="true"` ([scripts/queue-wizard.js769](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L769-L769))
* Drag events update `dragTrackIdx`, `dragOverTrackIdx`, and `dragInsertAfter` state ([scripts/queue-wizard.js101-104](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L101-L104))
* Drop handler calls `moveTrack()` to reorder the list ([scripts/queue-wizard.js3359-3378](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3359-L3378))

**Remove Button:**

* Each row includes a remove button ([scripts/queue-wizard.js775](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L775-L775))
* Click handler calls `removeTrackAt(idx)` ([scripts/queue-wizard.js3181-3187](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3181-L3187))

**Rating Stars (if enabled):**

* Each non-stream track shows 5 clickable stars ([scripts/queue-wizard.js838-851](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L838-L851))
* Click sends rating update via diagnostics API ([scripts/queue-wizard.js3253-3270](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3253-L3270))

**Sources:** [scripts/queue-wizard.js749-851](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L749-L851) [scripts/queue-wizard.js3304-3378](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L3304-L3378)

---

## Sending Queues to moOde

The Queue Wizard supports multiple strategies for applying track lists to the moOde queue.

### Apply Modes

| Mode | `mode` Value | `keepNowPlaying` | Behavior |
| --- | --- | --- | --- |
| **Clear** | `'replace'` | `false` | Delete entire queue, add new tracks |
| **Crop** | `'replace'` | `true` | Keep currently playing track only, delete others, add new tracks |
| **Append** | `'append'` | N/A | Add new tracks to end of existing queue |

The mode is controlled by radio buttons in each builder section ([queue-wizard.html365-367](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L365-L367) [queue-wizard.html385-387](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L385-L387) [queue-wizard.html317-319](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L317-L319)).

**Sources:** [scripts/queue-wizard.js2641-2653](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2641-L2653) [queue-wizard.html365-368](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L365-L368)

### Apply Request Flow

**Sources:** [scripts/queue-wizard.js2530-2833](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2530-L2833) [scripts/queue-wizard.js2753-2779](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2753-L2779)

### Fast Start Mode

When `fastStart` is enabled ([queue-wizard.html423](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L423-L423)), the Queue Wizard begins playback immediately after adding the first track to the queue, then continues loading remaining tracks in the background. This provides instant feedback for large queue operations.

**Sources:** [scripts/queue-wizard.js537-539](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L537-L539) [scripts/queue-wizard.js2769](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2769-L2769)

---

## Playlist Management

The Queue Wizard provides complete playlist lifecycle management including creation, editing, and deletion.

### Playlist Save Workflow

**Sources:** [scripts/queue-wizard.js2380-2528](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2380-L2528) [scripts/queue-wizard.js634-660](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L634-L660)

### Playlist Name Validation

Playlist names are validated to prevent filesystem and shell injection issues:

**Sources:** [scripts/queue-wizard.js639-652](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L639-L652)

### Collage Cover Generation

When saving a playlist, the Queue Wizard can automatically generate a 4-up grid collage from album art:

The collage generation logic supports two modes:

* **Multi-album collage:** 4-up grid from different albums ([scripts/queue-wizard.js2143-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2143-L2153))
* **Single-album mode:** Uses one album art when `shouldForceSingleCover()` detects uniform album metadata ([scripts/queue-wizard.js2142-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2142-L2153))

**Sources:** [scripts/queue-wizard.js2155-2295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2155-L2295) [scripts/queue-wizard.js2142-2153](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2142-L2153) [queue-wizard.html72](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L72-L72)

### Existing Playlist Carousel

The existing playlists builder displays playlists as a scrollable carousel of cover thumbnails:

The carousel supports multi-selection ([scripts/queue-wizard.js107-111](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L107-L111)) and maintains scroll position across re-renders ([scripts/queue-wizard.js1384-1415](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1384-L1415)).

**Sources:** [scripts/queue-wizard.js1382-1416](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1382-L1416) [scripts/queue-wizard.js1598-1623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1598-L1623) [scripts/queue-wizard.js1573-1596](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1573-L1596) [queue-wizard.html313](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L313-L313)

### Manifest-Backed YouTube Playlists

Some playlists are backed by YouTube manifest files instead of static file lists. These playlists use a direct load path:

This avoids stale stream URLs by rebuilding the playlist on-demand ([scripts/queue-wizard.js2600-2611](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2600-L2611) [scripts/queue-wizard.js2705-2736](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2705-L2736)).

**Sources:** [scripts/queue-wizard.js2600-2611](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2600-L2611) [scripts/queue-wizard.js2705-2736](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2705-L2736) [scripts/queue-wizard.js1510-1571](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1510-L1571)

---

## API Endpoint Reference

All Queue Wizard endpoints are mounted under `/config/queue-wizard/`:

| Endpoint | Method | Purpose | Request Body | Response |
| --- | --- | --- | --- | --- |
| `/options` | GET | Get filter options | N/A | `{ok, genres[], artists[], albums[], moodeHost}` |
| `/preview` | POST | Preview filtered tracks | `{genres[], artists[], albums[], excludeGenres[], minRating, maxTracks}` | `{ok, tracks[]}` |
| `/vibe-start` | POST | Start vibe job | `{targetQueue, minRating}` | `{ok, jobId, seedArtist, seedTitle}` |
| `/vibe-status/:jobId` | GET | Poll vibe progress | Query: `?since=N` | `{ok, builtCount, targetQueue, phase, added[], done, tracks[]}` |
| `/vibe-cancel/:jobId` | POST | Cancel vibe job | N/A | `{ok}` |
| `/apply` | POST | Send queue to moOde | `{mode, keepNowPlaying, tracks[], shuffle, forceRandomOff, fastStart, playlistName?, generateCollage?, previewCoverBase64?, saveOnly?}` | `{ok, added, requested, randomTurnedOff?, playStarted?, playlistSaved?, collageGenerated?}` |
| `/playlists` | GET | List saved playlists | N/A | `{ok, playlists[]}` |
| `/playlist-preview` | GET | Get playlist tracks | Query: `?playlist=name` | `{ok, tracks[]}` |
| `/load-playlist` | POST | Direct playlist load | `{playlist, mode, play}` | `{ok, added, rebuiltYoutube?}` |
| `/delete-playlist` | POST | Delete playlist | `{playlist}` | `{ok}` |
| `/collage-preview` | POST | Generate playlist cover | `{tracks[], forceSingle?, randomize?, playlistName?}` | `{ok, dataBase64, mimeType}` |
| `/radio-preview` | POST | Build radio station list | `{genres[], favoritesOnly, hqOnly, favoriteStations[], maxStations}` | `{ok, tracks[]}` |
| `/radio-favorites` | POST | Update station favorite | `{station, favorite}` | `{ok}` |

All endpoints require `x-track-key` authentication header.

**Sources:** [scripts/queue-wizard.js1656-1696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1656-L1696) [scripts/queue-wizard.js1960-1964](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1960-L1964) [scripts/queue-wizard.js2016-2024](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2016-L2024) [scripts/queue-wizard.js2753-2779](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2753-L2779) [scripts/queue-wizard.js1444-1451](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1444-L1451) [scripts/queue-wizard.js1470-1481](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1470-L1481) [scripts/queue-wizard.js1540-1552](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L1540-L1552) [scripts/queue-wizard.js2256-2260](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L2256-L2260)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/3-queue-management
