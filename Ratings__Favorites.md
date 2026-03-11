# Ratings & Favorites

# Ratings & Favorites

Relevant source files

* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)

## Purpose

This page documents the ratings and favorites systems that allow users to rate tracks on a 5-star scale and mark tracks as favorites. Both features use **MPD's sticker database** for persistent storage and implement **optimistic UI updates** with a pending hold pattern to prevent visual flashing during server synchronization.

For information about queue management and track selection, see [Queue Management](/teacherguy2020/now-playing/3-queue-management). For playback transport controls, see [Transport Controls](/teacherguy2020/now-playing/5.2-transport-controls).

---

## System Architecture

The ratings and favorites systems share a common architecture: client-side optimistic updates backed by MPD sticker storage. Both features can be disabled via runtime configuration flags.

**Sources:** [scripts/index-ui.js611-623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L611-L623) [scripts/index-ui.js1091-1158](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1091-L1158) [moode-nowplaying-api.mjs9-11](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L9-L11) [moode-nowplaying-api.mjs212](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L212)

---

## MPD Sticker-Based Storage

Both ratings and favorites persist data using MPD's sticker database, which stores key-value metadata per track file path. The API layer caches sticker reads to minimize MPD queries.

### Storage Schema

| Feature | Sticker Key | Value Format | Example |
| --- | --- | --- | --- |
| Ratings | `rating` | Integer 0-5 | `3` (3 stars) |
| Favorites | `favorite` | Boolean flag | `1` (favorited) |

### Caching Strategy

The rating cache prevents excessive MPD queries during rapid polling cycles. Cache entries expire after 2.5 seconds, ensuring fresh data when tracks change while avoiding redundant queries for the same track.

**Sources:** [moode-nowplaying-api.mjs211](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L211-L211) Diagram 4 in system overview

---

## Frontend Rating UI

The rating interface displays five interactive star elements. Stars can be clicked to set ratings 1-5, and hovering highlights stars up to the cursor position.

### UI Elements

### Rendering Logic

The `renderStars(rating)` function rebuilds the star row based on the current rating value:

The `filled` class applies gold color (`#d4af37`), while `dim` class sets opacity to 0.2. A special `loading` class on the middle star creates a spinning animation during initial fetch.

**Sources:** [scripts/index-ui.js1020-1074](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1020-L1074) [styles/index1080.css341-359](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L341-L359) [index.html110](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L110-L110)

---

## Optimistic Updates & Pending Hold Pattern

To provide instant visual feedback, the UI applies rating changes immediately (optimistically) and then holds that state for 3.5 seconds to prevent flickering if the server response differs slightly from the now-playing poll.

### Update Flow

### Implementation Details

The `setCurrentRating(n)` function executes the following sequence:

1. **Save rollback state** (previous rating/disabled/file)
2. **Optimistic UI update**: `currentRating = n; renderStars(n)`
3. **POST to server** with `{ rating: n }`
4. **Handle server response**:
   * If `disabled === true` or no file: **revert to saved state**
   * If success: **accept server rating** and set `pendingRating = { file, rating, ts }`
5. **Pending hold**: Next poll checks if `Date.now() - pendingRating.ts < 3500`
   * If true: **ignore server rating**, keep optimistic value
   * If false: **accept server rating**, clear `pendingRating`

This prevents the visual "flash" where a star briefly disappears then reappears when the POST completes faster than the polling cycle can catch up.

**Sources:** [scripts/index-ui.js1091-1158](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1091-L1158) [scripts/index-ui.js621-623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L621-L623)

---

## Favorites Heart Toggle

The favorites heart button appears in the bottom-right corner of the album art when the feature is enabled and the current track supports favoriting (not radio/airplay/podcast/pause).

### UI Structure

### Toggle Flow

### Visibility Rules

The heart button is hidden under certain conditions via CSS body classes:

The heart button uses **capture-phase event handling** to intercept pointer events before they propagate to the album art click handler (which triggers kiosk mode navigation on desktop).

**Sources:** [scripts/index-ui.js133-152](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L133-L152) [styles/index1080.css204-262](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L204-L262) [index.html86-101](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L86-L101)

---

## Feature Flags & Runtime Gating

Both ratings and favorites can be disabled via the runtime configuration API. The UI polls `/config/runtime` on boot to load feature flags.

### Configuration Loading

### Runtime Gating

Even when ratings are enabled globally, they are contextually disabled for certain playback modes:

This logic prevents rating UI from appearing on:

* **Pause/stop screens** (static cover art)
* **AirPlay/UPnP streams** (remote source, no file path)
* **Podcast episodes** (separate management system)
* **Radio streams** (unless in Alexa mode override)

**Sources:** [scripts/index-ui.js201-216](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L201-L216) [scripts/index-ui.js603-607](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L603-L607) [scripts/index-ui.js611-616](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L611-L616)

---

## Click Handling & Event Routing

The ratings click handler uses **event delegation** on the star container, while the favorites button uses **capture-phase** handling to prevent event propagation to parent elements.

### Ratings Click Handler

The handler attaches to the container (`#ratingStars`) and uses `ev.target.closest('span')` to find the clicked star, then reads its `data-value` attribute.

### Favorites Event Isolation

The favorites button registers a **capture-phase** listener on the document root to intercept events before they reach the album art wrapper (which triggers navigation to kiosk mode on click):

This ensures the heart button remains functional even when embedded within a larger clickable area.

**Sources:** [scripts/index-ui.js1161-1202](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1161-L1202) [scripts/index-ui.js133-152](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L133-L152)

---

## State Synchronization During Polling

The now-playing poll runs every 2 seconds and must respect pending optimistic updates to prevent visual flashing.

### Synchronization Logic

The same pattern applies to favorites:

| State Variable | Hold Duration | Server Field | UI Element |
| --- | --- | --- | --- |
| `pendingRating` | 3500ms | `data.rating` | `#ratingStars` |
| `pendingFavorite` | 3500ms | `data.isFavorite` | `#fav-heart` |

This "pending hold" pattern is critical for smooth UX—it prevents the brief flicker where a user clicks a star, it lights up, then disappears for 100-200ms before reappearing when the server confirms.

**Sources:** [scripts/index-ui.js508-509](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L508-L509) [scripts/index-ui.js621-623](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L621-L623) [scripts/index-ui.js1142-1146](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1142-L1146)

---

## Diagnostic & Testing Endpoints

The diagnostics interface provides endpoints for testing rating operations without requiring playback.

### Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/rating/current` | Get rating for current track |
| `POST` | `/rating/current` | Set rating for current track |
| `GET` | `/config/ratings/sticker-status` | View sticker database health |
| `GET` | `/config/ratings/sticker-backups` | List available sticker backups |
| `POST` | `/config/ratings/sticker-backup` | Create new sticker backup |

These routes require `x-track-key` authentication when `TRACK_KEY` is set in the server configuration.

**Sources:** [src/routes/config.diagnostics.routes.mjs233-236](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L233-L236) [moode-nowplaying-api.mjs9-11](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L9-L11)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/5.3-ratings-and-favorites
