# Kiosk Mode

# Kiosk Mode

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [controller-now-playing.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html)
* [controller.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

Kiosk Mode provides a dedicated library browsing interface optimized for fixed displays such as touchscreens attached to the moOde audio player. It presents a compact, grid-based layout designed for 1280×400 landscape displays (common in audiophile setups like Waveshare screens) that allows users to browse artists, albums, genres, and playlists without navigating away from the now-playing view.

This page covers the kiosk browser interface, the designer tool, the layout system, and integration with moOde's display. For information about the display router that loads kiosk mode, see [Display Pages](/teacherguy2020/now-playing/2.2-display-pages). For controlling moOde's physical display remotely, see [moOde Display Control](/teacherguy2020/now-playing/6.3-moode-display-control).

---

## System Architecture

**Sources:** [controller.html133-191](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L133-L191) [display.html14-57](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L57) [src/routes/config.runtime-admin.routes.mjs209-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L278)

---

## Kiosk Canvas Layout

The kiosk interface is implemented as a specialized rendering mode within `controller.html` rather than a standalone page. When loaded with `?kiosk=1&edit=1`, the controller enables a 3-column grid layout optimized for landscape displays.

### Grid Structure

| Zone | Purpose | Grid Area | Typical Content |
| --- | --- | --- | --- |
| **Now Playing** | Active track display with album art and controls | `'np'` | 318×318px art, transport buttons, EQ indicator |
| **Quick Search** | Library search input | `'search'` | Text input with autocomplete dropdown |
| **Library List** | Primary navigation menu | `'list'` | Artists, Albums, Genres, Podcasts, Queue Wizard |
| **Recent Rail** | Album thumbnail grid | `'recent'` | 4×2 grid of recent/favorite albums |

The layout uses CSS Grid with named template areas:

```
grid-template-areas:
  'np search recent'
  'np list   recent'
```

**Sources:** [controller.html144](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L144-L144)

---

## Layout Profiles

Kiosk mode supports multiple screen profiles, each with optimized sizing and spacing:

| Profile | Dimensions | Primary Use Case | Grid Columns | Art Size |
| --- | --- | --- | --- | --- |
| **1280×400** | 1280×400px | Waveshare strips, compact landscape displays | 332px / 300px / minmax(0,1fr) | 318×318px |
| **Default** | Responsive | Mobile/tablet fallback | Single column, vertical flow | 64×64px |

The `body.kiosk1280` class applies when the profile is active. This triggers specialized CSS rules for compact spacing, thumbnail sizing, and control button dimensions.

**Sources:** [controller.html135-144](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L135-L144)

### Profile-Specific Styling

**Sources:** [controller.html135-191](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L135-L191)

---

## Kiosk Designer

The kiosk designer is accessible via `controller.html?kiosk=1&edit=1`. It provides a live preview of the kiosk layout with editing controls.

### Designer UI Components

| Component | DOM ID | Purpose |
| --- | --- | --- |
| **Size Selector** | `#kioskSizeSel` | Choose between 1280×400, Default, or Now Playing modes |
| **Push Button** | `#kioskPushBtn` | Send current configuration to moOde display |
| **Status Display** | `#kioskPushStat` | Show push operation status messages |
| **Control Panel** | `#kioskCtl` | Container for all designer controls |

The designer saves configuration to `data/peppy-last-push.json` via the `/peppy/last-profile` endpoint.

**Sources:** [controller.html195-205](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L195-L205) [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

### Push Configuration Flow

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278) [display.html14-57](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L57)

---

## Display Router Integration

The `display.html` file acts as a smart router that determines which UI to load on moOde's physical display. It reads the last pushed profile and routes to the appropriate interface.

### Routing Logic

The router fetches `/peppy/last-profile` and extracts `displayMode`:

| Display Mode | Target | Query Parameters |
| --- | --- | --- |
| `'moode'` | `http://moode.local/index.php` | None (native moOde UI) |
| `'player'` | `player-render.html` | `?kiosk=1&size={playerSize}&ts={timestamp}` |
| `'index'` or `'webui'` | `index.html` | `?kiosk=1&ts={timestamp}` |
| `'peppy'` (default) | `peppy.html` | `?kiosk=1&skin={skin}&theme={theme}&ts={timestamp}` |

The `player` mode is the entry point for kiosk layouts. The `player-render.html` page internally loads `controller.html` with the specified size profile.

**Sources:** [display.html14-57](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L57)

---

## Recent Albums Rail

The recent rail displays a scrollable or pageable grid of album thumbnails. In 1280×400 kiosk mode, it uses a fixed 4×2 grid (4 columns, 2 rows) optimized for the available vertical space.

### Rail Modes

The rail supports two interaction modes, toggled via a button:

| Mode | Display | Interaction |
| --- | --- | --- |
| **Scroll Mode** | Single rail with horizontal scroll | User swipes or scrolls to reveal more albums |
| **Peek Mode** | Two rails (active + dimmed peek) | User taps dots to switch between pages |

The mode is controlled by CSS classes on `.recentWrap`:

* **Peeking:** `.recentWrap.peeking` shows both `#recentRail` (active) and `#recentPeekRail` (dimmed, offset)
* **Rail Lock:** `body.rail-touch-lock` disables page scrolling during rail interaction

**Sources:** [controller.html81-102](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L81-L102)

### Thumbnail Interaction

Each thumbnail (`.thumb`) displays:

* Album art image (128×128px in default mode, 90% width in kiosk mode)
* Album title caption
* "More" button overlay (`.thumbMore`) for additional actions
* Active radio indicator (`.is-active-radio` outline)

Tapping a thumbnail opens the album modal (`.albumModal`) with track listing and playback controls.

**Sources:** [controller.html92-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L92-L103)

---

## Library Navigation

The `#libraryList` zone presents a scrollable list of navigation options:

Each row triggers a pane overlay in the recent rail zone. The pane contains an iframe loading the corresponding controller page (e.g., `controller-artists.html`, `controller-albums.html`).

**Sources:** [controller.html70-79](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L70-L79)

### Kiosk Pane System

When a library row is tapped, the recent rail zone transitions to show a `.kPane` overlay:

| Pane ID | Iframe Source | Purpose |
| --- | --- | --- |
| `#kPaneArtists` | `controller-artists.html?kiosk=1` | Artist list with album counts |
| `#kPaneAlbums` | `controller-albums.html?kiosk=1` | Album grid with art thumbnails |
| `#kPaneGenres` | `controller-genres.html?kiosk=1` | Genre list with track counts |
| `#kPaneRadio` | `controller-radio.html?kiosk=1` | Radio station browser |
| `#kPanePodcasts` | `controller-podcasts.html?kiosk=1` | Podcast subscription manager |

The pane slides in with a transform animation:

* **Closed:** `transform: translateX(108%); opacity: 0; pointer-events: none`
* **Open:** `transform: translateX(0); opacity: 1; pointer-events: auto`

While open, the underlying rail content fades out via `.recentWrap.paneOpen` selectors.

**Sources:** [controller.html152-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L152-L158)

---

## Now Playing Card

The now-playing card in kiosk mode is streamlined compared to the mobile controller:

| Element | Kiosk Mode | Standard Controller |
| --- | --- | --- |
| **Album Art** | 318×318px, centered | 64×64px, left-aligned |
| **Title Display** | Hidden (title removed) | Visible with "Now Playing on moOde" header |
| **Layout** | Vertical flex column | Horizontal grid (art + metadata) |
| **Controls** | Always visible (`.npCtrls`) | Awake on interaction |
| **EQ Indicator** | Visible when playing | Visible when playing |

The card is wrapped in an anchor (`.npTap`) that navigates to `controller-now-playing.html` for a full-screen player experience.

**Sources:** [controller.html178-183](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L178-L183) [controller.html207-255](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L207-L255)

### Transport Controls

The `.npCtrls` container provides 5 playback buttons:

| Button | Action | Icon |
| --- | --- | --- |
| Repeat | `data-np-act="repeat"` | Circular arrows |
| Previous | `data-np-act="prev"` | Skip backward |
| Play/Pause | `data-np-act="toggle"` | Play/pause toggle |
| Next | `data-np-act="next"` | Skip forward |
| Shuffle | `data-np-act="shuffle"` | Shuffle icon |

Each button sends commands to the moOde player via the now-playing API. The play/pause button receives an `.on` class when audio is playing, triggering a green glow effect.

**Sources:** [controller.html215-227](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L215-L227)

---

## Quick Search Integration

The quick search input (`.quickWrap`) provides instant library filtering. As the user types, the `.quickMenu` dropdown displays matching results organized by type.

### Search Result Types

Each result row (`.qRow`) displays:

* **Metadata tag** (`.qMeta`): Type indicator (ARTIST, ALBUM, TRACK, PLAYLIST)
* **Main text** (`.qTxt`): Name of the item
* **Action buttons** (`.qBtns`): Queue (+), Play (▶), Info (i)

Button states:

* **Default:** Gray background `#16253e`, blue border `#35507a`
* **Pending:** Scaled up, bright background `#2b4f86`, cyan border `#74a8ff`
* **Done:** Green background `#1f5d33`, green border `#45b26f`

**Sources:** [controller.html48-68](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L48-L68)

### Search Menu Behavior

The menu opens when `.quickWrap` gains the `.hasText` class (non-empty input). It closes on:

* Clear button (`.quickClear`) click
* Result selection
* Click outside the menu area

Results are fetched from the backend's library search API and filtered client-side for instant feedback.

**Sources:** [controller.html54-68](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L54-L68)

---

## Responsive Adaptations

When the kiosk interface is loaded on a non-kiosk display (e.g., desktop browser preview), it falls back to the standard controller layout:

| Viewport | Layout | Grid |
| --- | --- | --- |
| **1280px wide (kiosk)** | 3-column grid | `332px / 300px / 1fr` |
| **< 1280px** | Single column | Vertical flow, full-width zones |
| **Mobile (< 700px)** | Standard controller | Now-playing card at top, rails below |

The `body.kiosk1280` class only applies when:

1. The `?kiosk=1` query parameter is present
2. The `?edit=1` parameter is present (designer mode), OR
3. The page is loaded in a 1280px-wide viewport

This ensures the designer preview matches the production display exactly.

**Sources:** [controller.html135-191](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L135-L191)

---

## Editor vs. Display Mode

The designer exposes editing controls while the production kiosk hides them:

| Mode | Class | Controls Visible | User Interaction |
| --- | --- | --- | --- |
| **Editor** | `body.kiosk1280.kioskEditor` | Yes (`#kioskCtl` displayed) | Can change size, push to moOde, edit layout |
| **Display** | `body.kiosk1280` (no `.kioskEditor`) | No (`#kioskCtl` hidden) | Touch-only navigation, no text selection |

The production display also applies:

* `-webkit-user-select: none; user-select: none`
* `-webkit-touch-callout: none`
* `padding: 0; margin: 0 auto` (no chrome padding)

This prevents accidental text selection and context menus on touchscreens.

**Sources:** [controller.html137-140](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L137-L140)

---

## Backend Profile Storage

The `/peppy/last-profile` endpoint manages display configuration persistence:

### Profile Schema

| Field | Type | Purpose | Default |
| --- | --- | --- | --- |
| `url` | String | Full URL to load on display | `http://10.0.0.233:8101/display.html?kiosk=1` |
| `displayMode` | String | Mode selector (`peppy`, `player`, `index`, `moode`) | `'peppy'` |
| `playerSize` | String | Screen profile for player mode | `'1280x400'` |
| `skin` | String | Peppy skin name (if displayMode='peppy') | `'blue-1280'` |
| `theme` | String | Peppy theme name | `'midnight-blue'` |
| `ts` | Number | Last update timestamp | `Date.now()` |

The backend merges incoming partial updates with existing values, ensuring fields persist across pushes.

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

### GET /peppy/last-profile

Returns the current profile or `{ ok: true, profile: null }` if none exists.

**Sources:** [src/routes/config.runtime-admin.routes.mjs209-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L217)

### POST /peppy/last-profile

Requires `trackKey` authentication. Accepts partial profile updates and merges with existing data before writing to `data/peppy-last-push.json`.

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

### GET /peppy/live

Convenience redirect endpoint that reads the last profile's `url` field and issues a 302 redirect. Useful for bookmarking the current display configuration.

**Sources:** [src/routes/config.runtime-admin.routes.mjs219-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L219-L231)

---

## moOde Integration Workflow

The complete workflow from designer to physical display:

**Sources:** [display.html14-57](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L57) [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

---

## CSS Architecture

The kiosk styling is self-contained within `controller.html` using scoped selectors:

### Selector Hierarchy

| Selector | Scope | Purpose |
| --- | --- | --- |
| `body.kiosk1280` | Root | Enable all kiosk-specific rules |
| `body.kiosk1280:not(.kioskEditor)` | Production | Hide editor controls, disable selection |
| `body.kiosk1280 #kioskCanvas` | Layout | Define grid structure |
| `body.kiosk1280 .npTap` | Now Playing | Resize art, adjust spacing |
| `body.kiosk1280 .thumb` | Thumbnails | Responsive sizing (90% width) |
| `body.kiosk1280 .row` | Library List | Compact row height and icon sizing |

This ensures kiosk mode doesn't interfere with the standard controller's responsive behavior.

**Sources:** [controller.html135-191](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L135-L191)

### Z-Index Layering

| Layer | Z-Index | Element |
| --- | --- | --- |
| Base | 1 | `#kioskCanvas` content |
| Overlays | 140 | `.miniMenu` (context menu) |
| Modals | 150 | `.albumModal` |
| Pane Modal | 165 | `#recentAlbumModal` (when in pane) |

The pane modal has higher z-index (165) to appear above the album modal (150) when both are open simultaneously in kiosk mode.

**Sources:** [controller.html104-112](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L104-L112)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2.5-kiosk-mode
