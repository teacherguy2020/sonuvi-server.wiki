# Mobile Controller

# Mobile Controller

Relevant source files

* [controller-now-playing.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html)
* [controller.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html)

The mobile controller provides a touch-optimized interface for controlling the now-playing system from smartphones and tablets. It consists of two primary views: `controller.html` (home dashboard) and `controller-now-playing.html` (full player), both designed with mobile-first gestures, PWA capabilities, and responsive layouts.

For desktop dashboard functionality, see [Main Dashboard (app.html)](/teacherguy2020/now-playing/2.1-main-dashboard-(app.html)). For display-optimized interfaces, see [Display Pages](/teacherguy2020/now-playing/2.2-display-pages).

---

## Architecture & Navigation

The mobile controller implements a dual-view architecture with animated transitions and gesture-driven navigation.

**Sources:** [controller.html1-1622](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L1622) [controller-now-playing.html1-1090](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L1090)

---

## controller.html — Home Dashboard

The home dashboard provides quick access to all library sections, a compact now-playing card, and a "Recently Added" rail for quick content access.

### UI Structure

**Sources:** [controller.html18-191](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L18-L191) [controller.html207-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L207-L289) [controller.html292-330](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L292-L330)

### Now Playing Card

The compact now-playing card displays current track state with an embedded mini transport control set.

| Element | Purpose | Update Mechanism |
| --- | --- | --- |
| `#art` | Album art thumbnail (64×64px) | `refreshNowPlayingCard()` every 3.5s |
| `#line1` | Artist • Title | Concatenated from `/now-playing` response |
| `#line2` | Album name | Direct from `/now-playing` response |
| `#eqOverlay` | Animated EQ bars | Shown when `state === 'play'` |
| `#npCtrls` | Mini transport buttons | `.is-awake` class for 3.2s after interaction |

The now-playing card supports tap-to-open and long-press-to-toggle interactions:

**Sources:** [controller.html207-239](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L207-L239) [controller.html554-602](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L554-L602) [controller.html1220-1371](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1220-L1371)

### Quick Search System

The quick search provides instant filtering across artists, albums, and playlists using an in-memory index.

**Quick search index structure:**

* `{ type: 'artist', value: string, search: string }`
* `{ type: 'album', value: string, artist: string, search: string }`
* `{ type: 'playlist', value: string, search: string }`

**Sources:** [controller.html241-246](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L241-L246) [controller.html1143-1219](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1143-L1219)

### Recently Added Rail

The recently added rail displays horizontal-scrolling thumbnails with four source modes: albums, podcasts, playlists, radio.

**Rail sources and loading:**

| Source | Endpoint | Item Structure | Sorting |
| --- | --- | --- | --- |
| `albums` | `/config/library-health/albums` | `{ kind:'album', album, artist, art }` | By `addedTs` descending |
| `podcasts` | `/podcasts` | `{ kind:'podcast', title, art, rss }` | By most recent episode added |
| `playlists` | `/config/queue-wizard/playlists` | `{ kind:'playlist', playlist, title, art }` | API order |
| `radio` | `/config/queue-wizard/radio-favorites` | `{ kind:'radio', title, url, art }` | Favorites order |

**Interaction modes:**

* **Tap thumbnail**: Opens album modal (albums/playlists/podcasts) or plays station (radio)
* **Tap ••• button**: Opens context menu with Open/Play/Shuffle actions
* **Swipe up/down**: Cycles to next/previous source mode
* **Peek preview**: Dragging vertically shows ghost preview of next source

**Sources:** [controller.html259-269](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L259-L269) [controller.html604-927](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L604-L927) [controller.html1394-1439](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1394-L1439)

### Album Modal

The album modal provides track-level actions for albums, playlists, and podcasts.

**Modal context structure:**

* `recentModalCtx.kind`: `'album'` | `'playlist'` | `'podcast'`
* `recentModalCtx.album`, `.artist`: Album identification
* `recentModalCtx.playlist`: Playlist name
* `recentModalCtx.tracks[]`: Array of `{ title, file, date?, downloadedAt? }`

**Sources:** [controller.html277-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L277-L289) [controller.html929-1010](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L929-L1010) [controller.html1516-1549](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1516-L1549)

---

## controller-now-playing.html — Full Player View

The full player provides an immersive now-playing experience optimized for portrait mobile screens.

### Layout System

The phone-ui layout uses CSS Grid to create a scrollable, in-flow design that avoids Safari toolbar issues.

**Landscape adaptation:**  
When `orientation: landscape` and `max-height: 520px`, the grid switches to a two-column layout with art on the left (48% width) and controls/metadata on the right.

**Sources:** [controller-now-playing.html71-336](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L71-L336) [controller-now-playing.html498-627](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L498-L627)

### Brass Ring Control Design

Transport controls use a distinctive "brass ring" gradient border treatment with an active ring indicator.

**Control button styling:**

* **Border**: 2px transparent border with conic gradient border-box
* **Background**: Linear gradient `#8f6a2a` with polished metal effect
* **Hover/Active**: Glowing box-shadow with golden color `rgba(255,193,44,0.46)`
* **Tap feedback**: `.tapPulse` class adds enhanced glow for 240ms

**Active Control Ring (`#activeCtlRing`):**

* Animates position to track the active button (usually `#btn-play`)
* Contains three layers:
  + `.glow`: Blurred golden halo
  + `.spin`: Rotating conic gradient border (9s animation)
  + `.plate`: Brass-colored background plate
* `#activeCtlSymbol`: Shows ▶ or ❚❚ based on play state

**Sources:** [controller-now-playing.html138-305](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L138-L305) [controller-now-playing.html852-909](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L852-L909)

### Album Interaction Modes

The album line supports two interaction modes based on track type:

**Album modal actions:**

* **Append album**: `sendPlayback('addalbum', {mode:'append'})`
* **Add album (crop)**: `sendPlayback('addalbum', {mode:'crop'})`
* **Replace with album**: `sendPlayback('addalbum', {mode:'replace'})`
* **Track ▶ / ＋**: Individual track play/add

**Sources:** [controller-now-playing.html939-1087](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L939-L1087)

### Next-Up Display

The next-up display shows upcoming track information and doubles as a live queue trigger.

**Display components:**

* `#next-up-img`: Thumbnail with loading spinner (`#nextUpSpin`)
* `#next-up-text`: Marquee text showing artist and title
* Tap action: Opens live queue modal in iframe

**Queue modal integration:**

**Sources:** [controller-now-playing.html573-581](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L573-L581) [controller-now-playing.html676-681](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L676-L681) [controller-now-playing.html911-936](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L911-L936)

### Podcast Seek Controls

When playing podcasts, inline seek buttons appear for time-skipping.

**Seek button display:**

* `.podSeekInline` class: Golden brass-styled buttons
* `#btn-seek-back-inline`: ↺15 (back 15 seconds)
* `#btn-seek-fwd-inline`: 30↻ (forward 30 seconds)
* Visibility: `body.is-podcast .podSeekInline { display: inline-flex; }`

**Action:**
Both buttons send `/config/diagnostics/playback` requests with `action: 'seekcur'` and appropriate offset values.

**Sources:** [controller-now-playing.html134-136](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L134-L136) [controller-now-playing.html562-566](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L562-L566)

---

## Gesture System

Both controller pages implement comprehensive touch gesture handling for mobile-optimized interactions.

### Pull-to-Refresh

Standard pull-to-refresh gesture reloads the page when pulled down from the top.

**Implementation:**

* Monitors `touchstart` at `scrollTop === 0`
* Arms refresh when vertical drag exceeds 80px
* Executes `location.reload()` on `touchend` if armed

**Sources:** [controller.html1586-1619](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1586-L1619) [controller-now-playing.html743-776](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L743-L776)

### Rail Swipe Navigation (controller.html)

The recently added rail supports vertical swipe gestures to cycle between content sources.

**Gesture flow:**

1. **touchstart**: Record `__railTouchStartY`, add `.rail-touch-lock` to body
2. **touchmove**: Calculate `dy = clientY - startY`
   * If `|dy| > 12` and `|dy| > |dx| * 1.1`: Enter peek mode
   * Apply `rail.style.transform = translateY(${dy * 0.35}px)`
   * Render peek preview with `renderPeekRow(step)`
3. **touchend**: If `|dy| > 36` and `|dy| > |dx| * 1.2`: Execute `cycleRecentSource()`

**Peek preview:**
Shows ghost thumbnails of the next source mode (albums → podcasts → playlists → radio) during drag.

**Sources:** [controller.html1397-1439](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1397-L1439)

### Now Playing Card Press (controller.html)

The now-playing card supports both tap and long-press interactions.

| Gesture | Duration | Action |
| --- | --- | --- |
| Tap | < 520ms | Navigate to `controller-now-playing.html` |
| Long press | ≥ 520ms | Toggle play/pause via `sendPlayback('toggle')` |
| Tap + move > 12px | N/A | Cancel press (scroll intent) |

**Kiosk mode tap behavior:**

* Single tap: Push player mode to moOde display
* Double tap: Push peppy mode to moOde display

**Sources:** [controller.html1220-1371](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1220-L1371)

---

## Modal System

Both controller pages use a shared modal pattern for overlays.

### Modal Types

**Modal lifecycle pattern:**

1. **Open**: `modal.classList.add('open')`, `setAttribute('aria-hidden', 'false')`
2. **Populate**: Set innerHTML for dynamic content (track listings, etc.)
3. **Close**: `modal.classList.remove('open')`, reset iframe src to `about:blank`

**Backdrop dismiss:**
All modals support clicking the backdrop (`ev.target === modal`) to close.

**Sources:** [controller.html108-125](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L108-L125) [controller-now-playing.html375-395](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L375-L395) [controller-now-playing.html442](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L442-L442)

### Album Modal Reuse Pattern

The album modal structure is reused for albums, playlists, and podcasts with context-sensitive labeling.

**Button text adaptation:**

* Album: "Append album" / "Add album (crop)" / "Replace with album"
* Playlist: "Add playlist" / (hide crop) / "Play playlist"
* Podcast: "Add newest episode" / (hide crop) / "Play newest episode"

**Sources:** [controller.html619-620](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L619-L620) [controller.html963-1010](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L963-L1010)

---

## Kiosk Mode (1280×400 Landscape)

Controller.html supports a specialized kiosk mode for 1280×400 landscape displays.

### Layout Transformation

**Grid areas:**

* `grid-template-areas: 'np search recent' 'np list recent'`
* `grid-template-columns: 332px 300px minmax(0,1fr)`
* Row gap: 8px, Column gap: 7px

**Recent rail transformation:**

* Switches from horizontal scroll to 4×2 grid
* `grid-auto-columns: calc((100% - 24px)/4)`
* `grid-template-rows: repeat(2, minmax(0,1fr))`

**Sources:** [controller.html133-189](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L133-L189) [controller.html296-301](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L296-L301)

### Kiosk Designer Controls

When `?edit=1` is present, designer controls enable preview and push-to-moOde functionality.

**Designer UI (`#kioskCtl`):**

* Size selector: Switch between 1280×400, default, and now-playing
* Push button: Sends display URL to moOde via `/config/moode/browser-url`
* Status indicator: Shows push result or error

**Profile sync on push:**
Current theme and color preset from local profile are mirrored to the pushed display URL.

**Sources:** [controller.html195-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L195-L205) [controller.html475-523](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L475-L523)

---

## Theme & Customization

Both controller pages share a unified theme and palette system stored in local storage and synced to the backend.

### Profile Structure

**Profile persistence flow:**

1. URL parameter `?profile=<base64>` overrides local storage
2. `parseProfile()` merges URL → localStorage → defaults
3. `persistControllerProfile()` writes to localStorage + `POST /config/controller-profile`
4. `loadServerProfile()` syncs from server on page load

**Sources:** [controller.html292-359](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L292-L359)

### Color Palette System

The `applyPalette(name, themeMode)` function applies one of 15 color presets with light/dark theme support.

**Available presets:**
`ocean`, `violet`, `mint`, `amber`, `black`, `orange`, `midnight`, `slate`, `mono`, `sunset`, `sunrise`, `rose`, `lavender`, `emerald`, `forest`

**CSS custom properties set:**

* `--accent`: Primary accent color
* `--surface`: Background color
* `--line`: Border color
* `--text`: Text color
* `--muted`: Muted text color
* `--quick-bg`: Quick search input background
* `--quick-line`: Quick search border
* `--quick-bg-menu`: Quick search dropdown background (with alpha)

**Light mode adaptation:**

* Detects `prefers-color-scheme: light` when `theme === 'auto'`
* Applies lighter palette from `lightMap` with 20% accent blending via `blendHex()`

**Sources:** [controller.html387-458](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L387-L458)

---

## State Management

The mobile controller maintains state across three layers: local storage, in-memory runtime, and backend sync.

### Profile Sync Architecture

**Profile change triggers:**

* Rail swipe gesture: `cycleRecentSource()` updates `recentSource`
* Designer controls: Push button updates theme/color parameters
* URL parameters: Override profile values on navigation

**Sources:** [controller.html302-385](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L302-L385)

### Caching Strategy

The controller implements aggressive caching for quick startup and smooth rail transitions.

**Recent albums cache:**

**Radio favorites cache:**

**Quick search index:**

**Sources:** [controller.html621-669](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L621-L669) [controller.html808-840](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L808-L840) [controller.html1143-1166](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1143-L1166)

### Animation State Management

Navigation transitions use CSS animations controlled via body classes.

**Navigation animation classes:**

* `.nav-forwarding`: Slide-out animation when navigating forward
* `@keyframes navForwardOut`: `translateX(0→-24px)`, `opacity(1→0.38)`, duration 180ms
* Cleared on `pageshow` and `load` events to handle BFCache

**Now-playing entry/exit animations:**

* `.cnp-hidden`: Initial state (opacity 0, visibility hidden)
* `.cnp-ready`: Entry animation (`@keyframes cnpSlideIn`, 220ms)
* `.cnp-exit`: Exit animation (`@keyframes cnpSlideOut`, 200ms)
* Home reveal card (`#homeRevealCard`) fades in during exit

**Sources:** [controller.html126-131](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L126-L131) [controller.html186-189](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L186-L189) [controller.html1063-1079](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1063-L1079) [controller-now-playing.html408-438](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L408-L438)

---

## Backend Integration

Both controller pages communicate with the backend API for playback control, profile sync, and content retrieval.

### Key Endpoints

| Endpoint | Method | Purpose | Response |
| --- | --- | --- | --- |
| `/now-playing` | GET | Current track state | `{ artist, title, album, state, file, albumArtUrl, ... }` |
| `/config/runtime` | GET | Fetch trackKey + config | `{ config: { trackKey, mpd: { host }, ... } }` |
| `/config/controller-profile` | GET/POST | Sync mobile profile | `{ ok, profile }` |
| `/config/diagnostics/playback` | POST | Playback commands | `{ action, ...extra }` |
| `/config/queue-wizard/preview` | POST | Preview tracks | `{ ok, tracks: [ { file, title, ... } ] }` |
| `/config/queue-wizard/apply` | POST | Update queue | `{ mode, tracks, shuffle, ... }` |
| `/config/library-health/albums` | GET | Album list | `{ ok, albums: [ { album, artist, thumbUrl, addedTs, ... } ] }` |

**Authentication:**

* Fetch `trackKey` from `/config/runtime` on first request
* Include `x-track-key` header in all subsequent authenticated requests
* Stored in `runtimeTrackKey` variable

**Sources:** [controller.html459-473](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L459-L473) [controller-now-playing.html949-955](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L949-L955)

### Playback Actions

The `sendPlayback(action, extra)` helper abstracts playback control requests.

**Supported actions:**

* `toggle`: Play/pause toggle
* `prev`, `next`: Track navigation
* `shuffle`, `repeat`: Toggle modes
* `playfile`, `addfile`: Direct file operations
* `addalbum`: Add album with mode (append/crop/replace)
* `seekcur`: Seek offset (for podcast controls)

**Usage pattern:**

**Sources:** [controller.html955](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L955-L955) [controller-now-playing.html954-955](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L954-L955)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2.4-mobile-controller
