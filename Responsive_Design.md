# Responsive Design

# Responsive Design

Relevant source files

* [controller-now-playing-grid.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html)
* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [player-render.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [styles/controller-modals.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/controller-modals.css)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)

## Purpose and Scope

This page documents the responsive design system used across now-playing UIs to adapt to different screen sizes, orientations, and device types. The system employs multiple strategies: JavaScript-based phone-ui mode detection, CSS size profiles for embedded displays, Waveshare landscape strip optimizations, and grid-based mobile layouts.

For theme customization and visual styling, see [Theme System](/teacherguy2020/now-playing/7.1-theme-system). For Peppy-specific responsive features, see [Peppy Customization](/teacherguy2020/now-playing/7.2-peppy-customization).

---

## Phone-UI Mode Detection

The system uses JavaScript to dynamically detect when a mobile/portrait layout is appropriate, applying a `phone-ui` class to `<body>` that triggers responsive CSS rules.

### Detection Algorithm

**Sources:** [scripts/index-ui.js686-738](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L686-L738)

### Mobile Environment Detection

The `isMobileEnv()` function checks for mobile devices using modern browser APIs:

| Detection Method | Priority | API |
| --- | --- | --- |
| User Agent Data | High | `navigator.userAgentData?.mobile` |
| UA String Sniff | Fallback | `/Android|iPhone|iPad|iPod|Mobile/i.test(ua)` |

**Sources:** [scripts/index-ui.js687-695](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L687-L695)

### Geometry Buckets

The detection logic categorizes viewports into geometry buckets:

| Bucket | Condition | Purpose |
| --- | --- | --- |
| `short` | `h <= 560` | Phones, small tablets, short viewports |
| `portrait` | `aspect <= 0.85` | Portrait orientation |
| `narrow` | `w <= 900` | Narrow screens |
| `landscapeStrip` | `w >= 1100 && h <= 430 && aspect >= 2.4` | Waveshare 1280x400 displays |
| `ultraWideKiosk` | `aspect >= 3.0 && h <= 650` | Legacy kiosk displays |

**Sources:** [scripts/index-ui.js712-720](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L712-L720)

### Scheduling and Application

Detection runs on viewport changes and is coalesced via `requestAnimationFrame`:

**Sources:** [scripts/index-ui.js753-762](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L753-L762) [scripts/index-ui.js740-749](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L740-L749)

### Key Detection Functions

| Function | Purpose | Location |
| --- | --- | --- |
| `isMobileEnv()` | Detect mobile browsers via UA/UAData | [scripts/index-ui.js687-695](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L687-L695) |
| `computePhoneUI()` | Main detection algorithm | [scripts/index-ui.js697-738](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L697-L738) |
| `applyPhoneUIClass()` | Apply class to body | [scripts/index-ui.js740-749](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L740-L749) |
| `schedulePhoneUIUpdate()` | Coalesce updates via RAF | [scripts/index-ui.js753-762](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L753-L762) |

---

## Size Profiles (player-render)

For embedded preview contexts (e.g., in app.html iframes), the system supports fixed-size profiles via query parameter `?size=WxH`. This enables deterministic layouts for specific display resolutions.

### Supported Profiles

| Profile | Query String | Use Case | Grid Layout |
| --- | --- | --- | --- |
| 800x480 | `?size=800x480` | Small kiosk displays | 360px art + 1fr text |
| 1024x600 | `?size=1024x600` | Medium kiosk displays | 470px art + 1fr text |
| 480x320 | `?size=480x320` | Tiny embedded previews | 220px art + 1fr text |
| 320x240 | `?size=320x240` | Minimal embedded previews | 146px art + 1fr text |

**Sources:** [player-render.html53-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L100) [player-render.html556-561](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L556-L561)

### Layout Strategy

Size profiles use CSS Grid with two columns (fixed art + flexible text):

Example for 800x480 profile:

* Grid: `grid-template-columns: 360px 1fr`
* Album art: `344px × 344px` (with padding)
* Gap: `14px`
* Padding: `8px`

**Sources:** [player-render.html53-64](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L64)

### Size-Specific Overrides

Each profile overrides typography, spacing, and positioning:

**Sources:** [player-render.html124-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L124-L128)

### Transport Controls Positioning

Phone controls are positioned over the album art in size profiles:

| Profile | Controls Position | Button Size |
| --- | --- | --- |
| 800x480 | `left: 180px; top: 376px` | 42px (50px big) |
| 1024x600 | `left: 236px; top: 489px` | 42px (50px big) |
| 480x320 | `left: 110px; top: 236px` | 28px (34px big) |
| 320x240 | Spread across width | 30px (36px big) |

**Sources:** [player-render.html258-345](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L258-L345)

### Progress Bar Placement

Progress bars are fixed to the bottom-left, overlaying the album art:

**Sources:** [player-render.html203-212](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L203-L212)

---

## Viewport Centering and CSS Variables

The phone-ui mode uses CSS custom properties to maintain responsive positioning as viewport dimensions change.

### Critical Variables

**Sources:** [styles/index1080.css545-565](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L545-L565)

### Dynamic --artBottom Calculation

JavaScript computes the album art wrapper's bottom edge in viewport coordinates and stores it in a CSS variable:

This enables the progress bar to position itself relative to the art:

**Sources:** [scripts/index-ui.js154-161](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L154-L161) [styles/index1080.css696](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L696-L696)

### Content Padding Calculation

Phone-ui mode calculates bottom padding to ensure content doesn't sit under controls:

This creates a safe zone for:

1. System safe area insets (iOS notch)
2. Transport controls (88px)
3. Gap spacing (45px)
4. Next-up footer (34px)
5. Additional buffer (12px)

**Sources:** [styles/index1080.css630-637](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L630-L637)

---

## Waveshare Landscape Strip Layout

For Waveshare 1280x400 displays (and similar ultrawide kiosks), the system applies a specialized horizontal layout via media query.

### Detection Query

**Sources:** [styles/index1080.css868](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L868-L868)

### Layout Adjustments

**Sources:** [styles/index1080.css868-1046](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L868-L1046)

### Typography Scaling

Waveshare layout uses larger font sizes optimized for viewing distance:

| Element | Font Size Formula | Example (700px art) |
| --- | --- | --- |
| Artist | `clamp(37px, --artSize * 0.107, 78px)` | ~75px |
| Title | `clamp(32px, --artSize * 0.090, 67px)` | ~63px |
| Stars | `clamp(29px, --artSize * 0.084, 59px)` | ~59px |
| Album | `clamp(25px, --artSize * 0.076, 55px)` | ~53px |
| File Info | `clamp(20px, --artSize * 0.056, 40px)` | ~39px |

**Sources:** [styles/index1080.css893-922](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L893-L922)

### Transport Controls Visibility

Controls start with low opacity and become fully visible on interaction:

The `controls-awake` class is added by JavaScript on user interaction (mouse movement, playback changes).

**Sources:** [styles/index1080.css961-969](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L961-L969)

### Personnel Hotspot

The personnel info button is shown in Waveshare layout (same as phone-ui):

This enables access to detailed metadata on space-constrained displays.

**Sources:** [styles/index1080.css929-931](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L929-L931)

### Personnel Sizing Adaptation

For Waveshare displays, personnel text is dynamically shrunk to fit:

**Sources:** [scripts/index-ui.js772-790](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L772-L790)

---

## Controller Grid Layout

The mobile controller (controller-now-playing-grid.html) uses CSS Grid with named areas to create an in-flow, scrollable layout that avoids fixed positioning issues with mobile browser chrome.

### Grid Template

Grid definition:

**Sources:** [controller-now-playing-grid.html75-97](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L75-L97)

### Advantages of Grid Layout

| Aspect | Fixed Positioning | Grid Layout (controller) |
| --- | --- | --- |
| Safari Chrome | Requires `--artBottom` workarounds | Naturally flows below toolbar |
| Scrolling | Can clip content | Scrolls entire layout |
| Safe Areas | Manual calculation needed | `env(safe-area-inset-*)` just works |
| Viewport Resize | Requires JS recalculation | CSS Grid reflows automatically |

**Sources:** [controller-now-playing-grid.html74-112](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L74-L112)

### Text Column Contents Decomposition

The `.text-column` div uses `display: contents` to hoist its children into the grid:

This allows individual text elements to occupy their own grid cells while maintaining semantic HTML structure.

**Sources:** [controller-now-playing-grid.html104](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L104-L104)

### Album Link Tap Handling

The controller distinguishes between local album modal and external Apple Music links:

**Sources:** [controller-now-playing-grid.html688-714](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L688-L714)

### Safe Area Handling

Grid layout integrates system safe areas:

This ensures content doesn't sit under the iOS notch or other system UI when running as a web app.

**Sources:** [controller-now-playing-grid.html100-102](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L100-L102)

---

## Responsive Component Patterns

### Next-Up Marquee

On phone-ui, the next-up text uses infinite marquee scrolling for long track names:

The marquee duplicates content in two `.marquee-copy` spans, translating by -50% to create a seamless loop.

**Sources:** [styles/index1080.css606-613](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L606-L613)

### Transport Control Sizing

Phone controls use viewport-relative sizing with safety clamps:

This creates buttons that scale with viewport width (based on 390px reference) but never exceed row height.

**Sources:** [styles/index1080.css755-772](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L755-L772)

### Progress Bar Width

Phone-ui progress bar width is calculated to match album art minus border radius:

This creates a visual alignment where the bar sits snugly below the art corners.

**Sources:** [styles/index1080.css690](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L690-L690)

---

## Key Files and Entities

| File | Primary Responsibility |
| --- | --- |
| [scripts/index-ui.js686-790](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L686-L790) | Phone-UI detection and scheduling |
| [styles/index1080.css545-863](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L545-L863) | Phone-UI CSS rules and variables |
| [styles/index1080.css868-1046](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L868-L1046) | Waveshare landscape strip layout |
| [player-render.html53-389](https://github.com/teacherguy2020/now-playing/blob/8de63591/player-render.html#L53-L389) | Size profile overrides (800x480, 1024x600, etc.) |
| [controller-now-playing-grid.html75-112](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing-grid.html#L75-L112) | Grid-based controller layout |

### Detection Functions

| Function | File | Lines | Purpose |
| --- | --- | --- | --- |
| `isMobileEnv()` | scripts/index-ui.js | 687-695 | Detect mobile browsers |
| `computePhoneUI()` | scripts/index-ui.js | 697-738 | Main detection algorithm |
| `applyPhoneUIClass()` | scripts/index-ui.js | 740-749 | Toggle phone-ui class |
| `schedulePhoneUIUpdate()` | scripts/index-ui.js | 753-762 | Coalesce viewport updates |
| `updatePhoneArtBottomVar()` | scripts/index-ui.js | 154-161 | Calculate --artBottom |
| `fitPersonnelForWaveshare()` | scripts/index-ui.js | 772-790 | Shrink personnel text to fit |
| `isWaveshareStripLayout()` | scripts/index-ui.js | 764-770 | Detect Waveshare displays |

### CSS Variables

| Variable | Scope | Purpose |
| --- | --- | --- |
| `--artSize` | phone-ui | Album art dimensions (responsive) |
| `--artBottom` | phone-ui | Album art bottom edge (dynamic JS) |
| `--controlsH` | phone-ui | Transport controls height |
| `--nextUpH` | phone-ui | Next-up footer height |
| `--bottomGap` | phone-ui | Spacing between controls and next-up |
| `--ctl` / `--ctlBig` | phone-ui | Button sizes (viewport-scaled) |
| `--ctlIcon` / `--ctlIconBig` | phone-ui | Icon sizes within buttons |

**Sources:** [styles/index1080.css545-565](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L545-L565) [styles/index1080.css755-772](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L755-L772)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/7.3-responsive-design
