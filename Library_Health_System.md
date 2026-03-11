# Library Health System

# Library Health System

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)
* [scripts/library-health.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js)
* [src/routes/config.library-health-animated-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs)
* [src/routes/config.library-health-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs)
* [src/routes/config.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.routes.mjs)

## Purpose and Scope

The Library Health System provides comprehensive tools for auditing and maintaining the metadata quality of your music library. It offers full library scans, metadata inspection, batch genre assignment, rating management, and album art tools. This page covers the core scanning infrastructure and metadata operations.

For information about static album art management (iTunes API search, cover.jpg application), see [Static Album Art](/teacherguy2020/now-playing/4.2-static-album-art). For animated art discovery and caching, see [Animated Art System](/teacherguy2020/now-playing/4.3-animated-art-system).

**Sources:** [library-health.html1-242](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L1-L242) [scripts/library-health.js1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L1-L50)

---

## System Architecture

The Library Health System consists of a frontend UI, backend API routes, and persistent cache files. The UI provides a tabbed operations hub for different maintenance tasks, while the backend performs MPD library queries, metadata updates, and manages long-running discovery jobs.

### Component Topology

The system uses a job-based architecture for long-running operations. The UI triggers scan jobs via POST requests, then polls for status updates while the backend processes the library asynchronously.

**Sources:** [library-health.html85-195](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L85-L195) [scripts/library-health.js300-370](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L300-L370) [config.library-health-art.routes.mjs1-320](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-art.routes.mjs#L1-L320) [config.library-health-animated-art.routes.mjs1-842](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-animated-art.routes.mjs#L1-L842)

---

## Library Scan Workflow

The library scan is a multi-phase process that queries MPD for all tracks, builds metadata summaries, and caches sample records for UI display.

### Scan Initialization Flow

The scan process distinguishes between a **full scan** (triggered by "Refresh full scan") and loading cached results. Background scan jobs are monitored via `startLibraryScanWatch()`, which polls `/config/library-health/job` every 3 seconds and displays elapsed time.

**Sources:** [scripts/library-health.js300-370](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L300-L370) [scripts/library-health.js435-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L435-L477)

---

## Scan Data Structure

The backend returns a structured payload containing:

| Field | Type | Description |
| --- | --- | --- |
| `summary.totalTracks` | number | Total audio tracks scanned |
| `summary.totalAlbums` | number | Unique album count |
| `summary.unrated` | number | Tracks with rating=0 or missing |
| `summary.missingMbid` | number | Tracks without MusicBrainz ID |
| `summary.missingGenre` | number | Tracks without genre tag |
| `samples.missingGenre` | array | Sample tracks (artist, title, album, file) |
| `samples.unrated` | array | Sample unrated tracks |
| `genreOptions` | array | List of all genres in library |
| `allAlbums` | array | Full album list with metadata |

Sample rows follow the structure: `{artist, title, album, file, rating?, genre?}`. The `allAlbums` array contains enriched entries: `{artist, album, folder, trackCount, addedTs, label, resolvedThumbUrl}`.

**Sources:** [scripts/library-health.js464-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L464-L477) [scripts/library-health.js548-664](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L548-L664)

---

## Operations Hub

The UI organizes maintenance tools into a tabbed interface called "Library Operations". This is dynamically constructed by `buildOperationsHub()` and separates concerns into five categories.

### Hub Architecture

Each tab contains one or more `<details>` modules that are moved into the appropriate panel via DOM manipulation. Tab switching is handled by click listeners that toggle `display` styles.

**Sources:** [scripts/library-health.js486-547](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L486-L547)

---

## Album Browser and Inspector

The Albums tab provides a searchable, sortable browser of all albums in the library, plus a detailed metadata inspector for individual albums.

### Album List Features

The album list supports three sort modes (stored in `localStorage`):

| Sort Mode | Key | Behavior |
| --- | --- | --- |
| `alpha` | Default | Sort by album name, then artist |
| `artistAlbum` | By artist | Sort by artist name, then album |
| `oldest` | By date | Sort by `addedTs` ascending |
| `newest` | By date | Sort by `addedTs` descending |

The list is rendered with album art thumbnails (40×40), track counts, and three action buttons:

Clicking an album title or the "Inspect" button populates the **Album Metadata Inspector** with tracks from that folder.

**Sources:** [scripts/library-health.js548-664](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L548-L664) [library-health.html163-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L163-L179)

---

## Album Metadata Inspector

The inspector loads all tracks for a selected album folder and provides tools for performer metadata, genre editing, and art management.

### Inspector Operations

The **Suggest performers** button uses a heuristic to extract performer metadata from track filenames and artist fields. The **Apply performers** button writes approved performer tags to FLAC files using `metaflac`.

Album art and genre modules are dynamically moved into the inspector via `mountAlbumFixersIntoInspector()`, which ensures they appear directly below the album picker.

**Sources:** [scripts/library-health.js666-675](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L666-L675) [library-health.html163-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L163-L179)

---

## Genre Management

The system provides three approaches to genre management: retag entire folders by current genre, fix missing genres on individual tracks, and view genre distribution.

### Genre Retag Workflow (gfModule)

The "Retag folders by genre" module uses a hierarchical checkbox system: folder-level checkboxes control all child track checkboxes. The `collectSelectedFiles()` function merges both individual track selections and folder-wide selections.

**Sources:** [scripts/library-health.js125-146](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L125-L146) [scripts/library-health.js224-261](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L224-L261)

---

## Genre Distribution Visualization

The genre counts module renders a horizontal bar chart using inline styles. Each genre bar is clickable and opens the retag module with that genre pre-selected.

The bar widths are calculated as percentages of the maximum count: `pct = (count / max) * 100`. Each bar includes the genre name (truncated with ellipsis), a gradient progress bar, and the track count.

**Sources:** [scripts/library-health.js66-96](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L66-L96)

---

## Rating Management

The system integrates with MPD's sticker database to store track ratings (0-5 stars). The rating modules provide batch assignment and distribution visualization.

### Rating Assignment Flow

The rating distribution is visualized using `renderRatingBars()`, which creates a horizontal bar chart sorted by rating value (0 = unrated, 1-5 = rated).

**Sources:** [scripts/library-health.js98-123](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L98-L123)

---

## Artist Cleanup (feat. Removal)

The "Artist cleanup" module identifies tracks where the artist field contains collaborative markers (`feat.`, `featuring`, `with`, `&`, commas) and offers to normalize them to the primary artist name.

### Cleanup Detection

The system scans for patterns:

* `feat.` or `featuring` keywords
* Comma-separated artist lists (e.g., "Artist A, Artist B")
* Ampersand separators (e.g., "Artist A & Artist B")
* `with` keyword

When detected, it extracts the **first artist token** as the primary name. An optional mode can normalize *all* tracks in the album to the album artist, regardless of pattern matching.

**Sources:** [library-health.html181-192](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L181-L192)

---

## MPD Integration

All metadata operations interact with MPD via the `mpc` command-line tool. The system uses SSH to execute commands on the moOde host.

### Common MPD Operations

| Operation | Command | Purpose |
| --- | --- | --- |
| List all tracks | `mpc -h HOST -f '%artist%\t%album%\t%file%' listall` | Full library scan |
| Find by base | `mpc -h HOST find base FOLDER` | Album folder query |
| Update library | `mpc -w -h HOST update` | Trigger MPD rescan |
| Set sticker | `mpc -h HOST sticker set song FILE KEY VALUE` | Write rating/genre |

The `MPD_HOST` configuration value (from `src/config.mjs`) specifies the moOde player's IP address. All commands execute with a `maxBuffer` of 64MB to handle large libraries.

**Sources:** [config.library-health-art.routes.mjs12-24](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-art.routes.mjs#L12-L24) [config.library-health-animated-art.routes.mjs393-410](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-animated-art.routes.mjs#L393-L410)

---

## Update moOde Library

The UI includes a dedicated button to trigger an MPD library update, which is required after metadata changes to make them visible in moOde's database.

The button is positioned in the top-right of the page header, next to the status text that displays "Updating…" or "Last updated: [timestamp]" states.

**Sources:** [library-health.html120-129](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L120-L129)

---

## Feature Gates and Runtime Verification

The library health page respects the runtime verification status from `config.html`. The status pills at the top of the page indicate:

| Pill | Endpoint | Status Indicator |
| --- | --- | --- |
| API | `/config/runtime` | API host connection |
| Web | Current location | UI server connection |
| Alexa | `alexa.publicDomain` | Voice skill availability |
| moOde | `moode.sshHost` | SSH connectivity to moOde |

The `loadRuntimeMeta()` function queries `/config/runtime` to populate these pills with `setPillState(pillId, state)`, where state is `ok`, `warn`, `bad`, or `off`.

**Sources:** [scripts/library-health.js386-433](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L386-L433) [library-health.html85-92](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L85-L92)

---

## Storage and Caching

The library health system uses multiple cache files to persist scan results and avoid expensive re-scans.

### Cache Files

| File | Purpose | Structure |
| --- | --- | --- |
| `data/library-health-cache.json` | Main scan results | `{updatedAt, entries: {summary, samples, allAlbums}}` |
| `data/animated-art-cache.json` | Motion art lookup cache | `{updatedAt, entries: {[key]: {artist, album, mp4, ...}}}` |
| `data/animated-art-discovery.json` | Discovery job results | Same as animated-art-cache |
| `data/animated-art-h264/` | Transcoded H264 videos | `{sha1hash}.mp4` files |

The cache is read via `readCache()` and written via `writeCache()` helper functions. Cache entries include an `updatedAt` timestamp for staleness detection.

**Sources:** [config.library-health-animated-art.routes.mjs10-13](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-animated-art.routes.mjs#L10-L13) [config.library-health-animated-art.routes.mjs163-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.library-health-animated-art.routes.mjs#L163-L179)

---

## Theme Integration

The library health page supports the theme toggle system. The `theme-toggle.js` script synchronizes theme state across all pages using `localStorage` and `postMessage` for iframe communication.

Light mode applies overrides for:

* Card backgrounds → `rgba(233,226,246,.80)`
* Text colors → `#1f1833` (dark purple-black)
* Muted text → `#4b3e6f` (medium purple)
* Border colors → `rgba(137,138,196,.36)` (light purple-gray)

The theme token mapping uses CSS custom properties: `--np-bg`, `--np-text`, `--np-card-bg`, etc., which override the default dark theme values.

**Sources:** [library-health.html48-82](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L48-L82) [library-health.html196-197](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L196-L197)

---

## Embedded Shell Mode

When embedded in `app.html` as an iframe, the library health page strips its own header chrome (status pills, navigation tabs, hero transport) to avoid duplication.

The `embedded-shell-strip` script:

1. Detects iframe context: `window.top !== window.self`
2. Removes `.preHeroStatusWrap`, `.topTabs`, `header`, `.heroTransportRow`
3. Injects CSS to remove margins and maximize content width
4. Preserves the `.heroRail` container (which holds page content on this page)

This pattern is shared across all admin pages and ensures a seamless tabbed experience in the main dashboard.

**Sources:** [library-health.html213-240](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html#L213-L240)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4.1-library-health-system
