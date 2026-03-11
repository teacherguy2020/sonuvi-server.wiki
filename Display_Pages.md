# Display Pages

# Display Pages

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [controller-now-playing-grid.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [player-render.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/controller-modals.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/controller-modals.css)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

Display pages provide full-screen now-playing interfaces optimized for dedicated screens such as Raspberry Pi touchscreens, moOde's built-in display system, or kiosk-mode browsers. These pages are distinct from the main dashboard ([app.html](/teacherguy2020/now-playing/2.1-main-dashboard-(app.html))) and mobile controller ([controller.html](/teacherguy2020/now-playing/2.4-mobile-controller)), focusing on passive display rather than administrative control.

For VU meter displays with PeppyMeter integration, see [Peppy Bridge Display](/teacherguy2020/now-playing/2.3-peppy-bridge-display). For library browsing in kiosk mode, see [Kiosk Mode](/teacherguy2020/now-playing/2.5-kiosk-mode).

---

## Display Router Architecture

The system uses `display.html` as a smart router that reads a stored profile and loads the appropriate display mode. This allows moOde's display to switch between different renderers without manual URL changes.

### Router Flow Diagram

**Sources:** [display.html14-58](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L58)

### Profile Storage

Display profiles are persisted in `data/peppy-last-push.json` and accessed via the runtime admin API. The profile contains:

| Field | Type | Description |
| --- | --- | --- |
| `displayMode` | string | Router target: 'moode', 'player', 'index', 'peppy' |
| `playerSize` | string | Screen profile for player mode: '1280x400', '1024x600', '800x480', '480x320', '320x240' |
| `skin` | string | Peppy meter skin name (only used in peppy mode) |
| `theme` | string | Peppy theme preset (only used in peppy mode) |
| `url` | string | Full URL of current display (informational) |
| `ts` | number | Timestamp of last update |

**Sources:** [src/routes/config.runtime-admin.routes.mjs209-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L231) [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

---

## Display Modes Comparison

**Sources:** [display.html32-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L32-L49)

### Mode Characteristics

| Mode | Primary Use Case | Features | Screen Size Support |
| --- | --- | --- | --- |
| **moode** | Delegate to native UI | Full moOde control panel | All |
| **player** | Size-specific displays | Pre-optimized layouts, fixed dimensions | 5 specific profiles |
| **index** | Universal display | Responsive, phone UI detection, full feature set | All (responsive) |
| **peppy** | VU meter + now-playing | Real-time audio levels, theme system | Screen profiles |

**Sources:** [display.html32-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L32-L49)

---

## Player Render Pages

Two HTML files implement the core display UI: `index.html` (universal) and `player-render.html` (size-optimized). Both share the same structure but differ in CSS approaches.

### Page Structure Diagram

**Sources:** [index.html54-206](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L54-L206) [player-render.html54-436](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L54-L436)

---

## Runtime System Architecture

The `scripts/index-ui.js` module manages all dynamic behavior for display pages. It implements a polling-based architecture with multiple subsystems.

### Core Components

**Sources:** [scripts/index-ui.js450-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L450-L456) [scripts/index-ui.js458-510](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L458-L510) [scripts/index-ui.js656-661](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L656-L661)

### Key State Variables

| Variable | Type | Purpose |
| --- | --- | --- |
| `currentTrackKey` | string | Unique ID for current track (triggers art updates) |
| `bgFront` | 'a' | 'b' | Which background layer is currently visible |
| `bgUrlFront` | string | URL of the currently shown background |
| `bgLoadingUrl` | string | URL being loaded (race guard) |
| `lastAlbumArtKey` | string | Previous track key (change detection) |
| `currentRating` | number | Current track rating (0-5) |
| `pendingRating` | object | null | Optimistic rating update during POST flight |
| `pendingFavorite` | object | null | Optimistic favorite update during POST flight |

**Sources:** [scripts/index-ui.js461-510](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L461-L510)

---

## Size Profiles System

The `player-render.html` page includes CSS overrides for five fixed screen sizes, optimizing layouts for specific hardware targets.

### Size Profile Specifications

**Sources:** [player-render.html53-388](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L388)

### Layout Adaptations by Size

| Size | Album Art | Text Scaling | Controls | Progress Bar Position |
| --- | --- | --- | --- | --- |
| **1280x400** | 344×344px | 40-34-24px | Fixed bottom: 6 buttons row | Below art (fixed) |
| **1024x600** | 452×452px | 48-40-28px | Fixed bottom: 6 buttons row | Below art (fixed) |
| **800x480** | 344×344px | 40-34-24px | Overlay pill at art bottom | Below art (fixed) |
| **480x320** | 208×208px | 24-22-16px | Overlay pill at art bottom | Below art (fixed) |
| **320x240** | 138×138px | 16-14-11px | Overlay pill, full width | Below art (fixed) |

**Sources:** [player-render.html53-267](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L267) [player-render.html280-388](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L280-L388)

### Size Application Flow

**Sources:** [player-render.html53-117](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L117)

---

## Boot Sequence and Gating

Display pages implement a boot gate to prevent white-flash or layout shift. The UI remains hidden until the first background art loads.

### Boot Flow Diagram

**Sources:** [scripts/index-ui.js676-680](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L676-L680) [styles/index1080.css55-70](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L55-L70) [index.html36-44](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L36-L44)

### Boot CSS States

**Sources:** [styles/index1080.css55-70](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L55-L70)

---

## Background Art Crossfade System

The display pages use a double-buffer pattern to smoothly transition backgrounds when tracks change. Two layers (`#background-a` and `#background-b`) alternate as the visible foreground.

### Double-Buffer State Machine

**Sources:** [scripts/index-ui.js474-478](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L474-L478)

### Crossfade Implementation

The system maintains three key variables to manage the double buffer:

When a track changes:

1. **Detect change**: Compare new `trackKey` against `lastAlbumArtKey`
2. **Select buffer**: If `bgFront === 'a'`, load into `#background-b`, else load into `#background-a`
3. **Load image**: Set `backgroundImage` on hidden buffer
4. **Crossfade**: Transition hidden buffer to `opacity: 1` (800ms CSS transition)
5. **Flip state**: Update `bgFront`, `bgUrlFront`

**Sources:** [scripts/index-ui.js1152-1250](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1152-L1250)

### Race Condition Prevention

The `bgLoadingUrl` guard prevents overlapping loads:

**Sources:** [scripts/index-ui.js1183-1186](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1183-L1186)

---

## Now-Playing Data Flow

The display pages poll `/now-playing` every 2 seconds and orchestrate updates across multiple UI elements.

### Polling Cycle

**Sources:** [scripts/index-ui.js656-661](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L656-L661) [scripts/index-ui.js1472-1700](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1472-L1700)

### Payload Processing

Key fields extracted from `/now-playing` response:

| Field | Variable | UI Target | Processing |
| --- | --- | --- | --- |
| `state` | N/A | Transport controls | Sets play/pause icon, control button states |
| `file` | `currentFile` | Track identity | Used for rating/favorite lookups |
| `artist` | N/A | `#artist-name` | Direct text update, truncation handled by CSS |
| `title` | N/A | `#track-title` | Direct text update, truncation handled by CSS |
| `album` | N/A | `#album-text` | Direct text update, may include share icon for Apple Music links |
| `elapsed`, `duration` | `progressAnim.*` | `#progress-fill` | Smooth animation between polls via requestAnimationFrame |
| `rating` | `currentRating` | `#ratingStars` | Rendered as 5 star symbols, optimistic updates for pending POSTs |
| `isFavorite` | `currentIsFavorite` | `#fav-heart` | Heart fill state, optimistic updates for pending POSTs |

**Sources:** [scripts/index-ui.js1508-1700](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1508-L1700)

---

## Motion Art (Video Backgrounds)

When motion art is enabled, the system attempts to load animated album art as video instead of static images.

### Motion Art Resolution Flow

**Sources:** [scripts/index-ui.js304-323](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L304-L323) [scripts/index-ui.js350-389](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L350-L389) [scripts/index-ui.js421-445](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L421-L445)

### Video Element Management

When motion art is available:

* Static `img#album-art` is hidden via `display: none`
* `video#album-art-video` is shown and auto-plays
* Video attributes: `muted`, `loop`, `playsinline`, `preload="metadata"`
* If motion art fails or is unavailable, video is hidden and static image is restored

**Sources:** [scripts/index-ui.js391-445](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L391-L445) [index.html70](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L70-L70) [index.html409](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L409-L409)

---

## Mobile/Phone UI Adaptation

The display pages detect phone/mobile contexts and apply responsive layouts. This differs from size profiles (which are fixed) by using runtime detection.

### Phone UI Detection

**Sources:** [scripts/index-ui.js686-788](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L686-L788)

### Phone UI Layout Changes

When `body.phone-ui` is applied:

| Element | Desktop Layout | Phone UI Layout |
| --- | --- | --- |
| `#content` | Flexbox, horizontal | Vertical scroll, centered column |
| `#album-art-wrapper` | Fixed size with `--artSize` | Scaled to viewport width (max 92vw) |
| `#phone-controls` | Hidden | Visible pill with transport buttons |
| `#progress-bar-wrapper` | Absolute positioned | In-flow below art |
| `.text-column` | Flex column alongside art | Stacked in vertical flow |
| `#next-up` | Fixed bottom-right | In-flow with marquee text |

**Sources:** [styles/index1080.css497-667](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L497-L667)

### Phone Controls Implementation

These buttons are styled as pill-shaped overlays in phone mode and hidden otherwise. They proxy to MPD transport commands via backend API routes.

**Sources:** [index.html149-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L149-L179) [styles/index1080.css579-667](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L579-L667)

---

## API Integration Reference

Display pages communicate with the backend via these primary endpoints:

| Endpoint | Method | Purpose | Poll Frequency |
| --- | --- | --- | --- |
| `/now-playing` | GET | Track state, metadata, playback position | 2000ms |
| `/next-up` | GET | Next track in queue with thumbnail | 8000ms |
| `/rating/current` | GET | Current track rating (0-5) | 2000ms |
| `/rating/current` | POST | Set current track rating | On user action |
| `/favorites/toggle` | POST | Toggle favorite status | On user action |
| `/art/current.jpg` | GET | Current album art (640×640) | On track change |
| `/art/current_bg_640_blur.jpg` | GET | Blurred background version | On track change |
| `/config/library-health/animated-art/lookup` | GET | Motion art MP4 URL | On track change (if enabled) |
| `/config/runtime` | GET | Feature flags (ratings, personnel, etc.) | Once on load |

**Sources:** [scripts/index-ui.js194-200](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L194-L200) [scripts/index-ui.js450-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L450-L456)

---

## Configuration and Push Actions

Display pages can be remotely updated via the runtime admin API:

### Push to moOde Display

This mechanism allows dashboards to push display mode changes to the moOde device without physical access.

**Sources:** [src/routes/config.runtime-admin.routes.mjs481-553](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L481-L553)

### Display Profile Update

The next time `display.html` loads, it reads this profile and routes accordingly.

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

---

**Primary Sources:**

* [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)
* [index.html1-212](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L1-L212)
* [player-render.html1-436](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L1-L436)
* [scripts/index-ui.js1-1700](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1-L1700)
* [styles/index1080.css1-667](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L1-L667)
* [src/routes/config.runtime-admin.routes.mjs194-553](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L194-L553)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2.2-display-pages
