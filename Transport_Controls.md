# Transport Controls

# Transport Controls

Relevant source files

* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)

## Purpose and Scope

This page documents the transport control systems that allow users to control music playback across different interfaces. Transport controls include standard playback buttons (play/pause, next, previous, shuffle, repeat) as well as specialized controls for podcasts and radio stations. These controls appear in multiple UI contexts: the hero transport section in `app.html`, phone controls in `index.html`, and compact controls on landscape strip displays.

For information about the now-playing data that drives these controls, see [Now Playing Display](/teacherguy2020/now-playing/5.1-now-playing-display). For rating and favorite interactions, see [Ratings & Favorites](/teacherguy2020/now-playing/5.3-ratings-and-favorites).

---

## System Architecture

**Sources:** [scripts/hero-transport.js1-296](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L1-L296) [scripts/index-ui.js525-558](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L558) [index.html149-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L149-L179)

---

## Control Button Types

### Standard Playback Controls

| Button | Icon | Actions | State Tracking |
| --- | --- | --- | --- |
| **Play/Pause** | ▶ / ⏸ | `play`, `pause` | Toggle based on `playbackState` |
| **Previous** | ⏮ | `previous` | No state |
| **Next** | ⏭ | `next` | No state |
| **Shuffle** | 🔀 | `shuffle` | Toggle `.on` class when `randomOn === true` |
| **Repeat** | 🔁 | `repeat` | Toggle `.on` class when `repeatOn === true` |

**Icon Rendering:**

The `icon(name)` function in `hero-transport.js` returns inline SVG path data for each control type. Icons use a `24x24` viewBox for consistent sizing across contexts.

**Sources:** [scripts/hero-transport.js33-41](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L33-L41) [scripts/hero-transport.js260-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L260-L279)

---

### Podcast-Specific Controls

Podcast episodes include additional seek controls that appear only when `isPodcast === true`:

| Button | Action | Behavior |
| --- | --- | --- |
| **↺15** | `seekback15` | Seek backward 15 seconds |
| **30↻** | `seekfwd30` | Seek forward 30 seconds |

These controls are positioned on the left and right sides of the transport row, replacing shuffle/repeat in podcast mode.

**Sources:** [scripts/hero-transport.js444-450](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L444-L450)

---

### Radio Favorites Drawer

The hero transport section includes a slide-out drawer for radio station favorites. This drawer:

* Displays up to 9 favorite stations in a 3x3 grid
* Shows station logos with "live" indicators for the currently playing station
* Allows one-tap switching between favorite stations
* Persists open/closed state to `localStorage` under key `nowplaying.heroFavDrawerOpen.v1`

**Dynamic Sizing:**

The drawer width is dynamically calculated based on the hero art size and stored in `--drawer-w` CSS variable. The favorite tab uses responsive font sizing via `applyFavTabSize()` to maintain readability.

**Sources:** [scripts/hero-transport.js542-685](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L542-L685) [scripts/hero-transport.js619-685](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L619-L685) [scripts/hero-transport.js712-760](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L712-L760)

---

## UI Implementations

### Hero Transport Section (app.html)

The hero transport is rendered server-side and enhanced by `hero-transport.js`. It appears as a persistent section above the main content tabs in `app.html`.

**Rendering Pipeline:**

**Key Functions:**

* `render(el, q, np)` - Full re-render of hero transport HTML ([lines 298-502](https://github.com/teacherguy2020/now-playing/blob/8de63591/lines 298-502))
* `updateHeroDynamic(el, q, np)` - Lightweight state updates without re-render ([lines 260-296](https://github.com/teacherguy2020/now-playing/blob/8de63591/lines 260-296))
* `playback(action, key, payload)` - POST to `/config/diagnostics/playback` ([lines 105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/lines 105-114))

**State-Dependent Rendering:**

**Sources:** [scripts/hero-transport.js260-502](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L260-L502) [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114)

---

### Phone Controls (Portrait / Mobile Mode)

Phone controls are hidden by default and shown when `body.phone-ui` class is applied. This class is managed by `computePhoneUI()` in `index-ui.js` based on viewport dimensions, orientation, and device capabilities.

**HTML Structure:**

**CSS Sizing Strategy:**

Phone controls use a responsive sizing system based on viewport width:

**State Management:**

* `setPlayIcon(isPlaying)` - Toggles play/pause SVG path ([lines 535-541](https://github.com/teacherguy2020/now-playing/blob/8de63591/lines 535-541))
* `setTransportToggleState(data)` - Updates shuffle/repeat `.on` class ([lines 548-553](https://github.com/teacherguy2020/now-playing/blob/8de63591/lines 548-553))

**Sources:** [index.html149-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L149-L179) [styles/index1080.css751-863](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L751-L863) [scripts/index-ui.js525-558](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L558)

---

### Waveshare Strip Controls (Landscape Kiosk)

On landscape strip displays (1280x400 and similar), phone controls are shown in desktop mode with compact sizing and reduced opacity. These controls appear in the top-right corner and fade in on hover.

**Detection Query:**

**Visual Treatment:**

* Default opacity: `0.22` (unobtrusive)
* Hover opacity: `1.0` (via `.controls-awake` class)
* Pill-shaped background with `backdrop-filter: blur(6px)`
* Fixed positioning at `right: 18px; top: 14px`

**Sources:** [styles/index1080.css868-1046](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L868-L1046)

---

## Button State Management

### State Update Flow

### Playback State Mapping

| `playbackState` | Play/Pause Button | Icon | Behavior |
| --- | --- | --- | --- |
| `"playing"` | Shows pause icon | `M6 5h4v14H6zM14 5h4v14h-4z` | Button has `.on` class, spin animation active |
| `"pause"` | Shows play icon | `M8 5v14l11-7z` | Button removes `.on` class, no animation |
| `"stop"` | Shows play icon | `M8 5v14l11-7z` | Same as pause |

**Sources:** [scripts/hero-transport.js260-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L260-L279) [scripts/index-ui.js532-558](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L532-L558)

---

### Toggle State Classes

Shuffle and repeat buttons use a persistent `.on` class to indicate enabled state:

**CSS Visual Treatment:**

**Sources:** [scripts/hero-transport.js275-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L275-L278) [styles/index1080.css854-858](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L854-L858)

---

## API Integration

### Playback Endpoint

All transport control actions are sent to `/config/diagnostics/playback` via POST:

**Function Signature:**

**Supported Actions:**

| Action | Description | Payload |
| --- | --- | --- |
| `play` | Resume playback | None |
| `pause` | Pause playback | None |
| `next` | Skip to next track | None |
| `previous` | Skip to previous track | None |
| `shuffle` | Toggle shuffle mode | None |
| `repeat` | Toggle repeat mode | None |
| `seekback15` | Seek backward 15 seconds | None |
| `seekfwd30` | Seek forward 30 seconds | None |

**Authentication:**

The `x-track-key` header provides authentication. If missing or invalid, the function attempts to fetch it via `ensureRuntimeKey()` before retrying.

**Sources:** [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114) [scripts/hero-transport.js87-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L87-L103)

---

### Queue State Loading

Transport controls rely on periodic queue state polling:

**Response Shape:**

**Sources:** [scripts/hero-transport.js116-121](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L116-L121)

---

## Mode-Specific Behavior

### Alexa Mode

When `alexaMode === true`, transport controls are simplified:

* **Show:** Shuffle button only
* **Hide:** Previous, next, repeat buttons
* **Reasoning:** Alexa controls the queue remotely; local controls would create confusion

**Sources:** [scripts/hero-transport.js439-442](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L439-L442)

---

### Radio / Stream Mode

For radio stations and non-YouTube streams:

* **Hide:** Shuffle and repeat buttons (not applicable to live streams)
* **Show:** Standard play/pause, next, previous
* **Progress Bar:** Hidden (radio has no duration)

**Sources:** [scripts/hero-transport.js328-362](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L328-L362) [scripts/hero-transport.js445-449](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L445-L449)

---

### Podcast Mode

Podcasts receive specialized seek controls:

**Detection:**

Podcast episodes also retain full progress bar functionality (unlike radio streams).

**Sources:** [scripts/hero-transport.js368-369](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L368-L369) [scripts/hero-transport.js444-450](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L444-L450)

---

## Progress Bar Integration

Transport controls are tightly coupled with the progress bar display. The progress bar:

* Shows elapsed time as a percentage: `(elapsed / duration) * 100`
* Hides automatically for radio/stream/Alexa modes
* Updates continuously via `progressAnim` animation loop in `index-ui.js`

**Hero Transport Progress Bar:**

**Phone UI Progress Bar:**

Positioned below the album art with fixed positioning and calculated top offset based on `--artBottom` CSS variable.

**Sources:** [scripts/hero-transport.js280-295](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L280-L295) [scripts/hero-transport.js417-420](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L417-L420) [styles/index1080.css687-709](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L687-L709)

---

## Event Handling

### Hero Transport Click Delegation

The hero transport uses event delegation on the `heroTransport` container:

**Data Attribute Pattern:**

All control buttons use `data-a="action"` to specify their action:

* `data-a="play"` or `data-a="pause"`
* `data-a="next"`
* `data-a="previous"`
* `data-a="shuffle"`
* `data-a="repeat"`
* `data-a="seekback15"`
* `data-a="seekfwd30"`

**Sources:** [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114)

---

### Phone Controls Event Handlers

Phone controls use direct button ID selectors in `index-ui.js`:

**Sources:** [scripts/index-ui.js525-558](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L558)

---

## Hero Transport Art Background

The hero transport supports an optional blurred album art background:

**Enable/Disable:**

Controlled by `localStorage` key `nowplaying.hero.artbg.v1`:

* `"1"` = enabled (show blurred art background)
* `"0"` = disabled (transparent background)

**Implementation:**

The backend serves a pre-blurred 640px version of the current album art via `/art/current_bg_640_blur.jpg`.

**Sources:** [scripts/hero-transport.js61-85](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L61-L85)

---

## Summary Table

| UI Context | Visibility | Button Set | Special Features |
| --- | --- | --- | --- |
| **Hero Transport (app.html)** | Always visible on dashboard | Full set (mode-dependent) | Radio favorites drawer, art background |
| **Phone Controls (portrait)** | Only when `body.phone-ui` | Standard 5-button layout | Fixed bottom positioning, touch-optimized |
| **Waveshare Strip (landscape)** | Kiosk displays 1280x400 | Compact 5-button pill | Top-right fade-in, reduced opacity |
| **Alexa Mode** | All contexts | Shuffle only | Minimal controls for remote queue |
| **Podcast Mode** | All contexts | Standard + seek buttons | ↺15 and 30↻ replace shuffle/repeat |
| **Radio Mode** | All contexts | Play/pause/prev/next only | No shuffle/repeat, favorites drawer |

**Sources:** [scripts/hero-transport.js1-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L1-L900) [scripts/index-ui.js525-863](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L863) [styles/index1080.css751-1046](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L751-L1046)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/5.2-transport-controls
