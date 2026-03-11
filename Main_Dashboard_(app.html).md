# Main Dashboard (app.html)

# Main Dashboard (app.html)

Relevant source files

* [alexa.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html)
* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [radio.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html)
* [scripts/hero-transport.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

The Main Dashboard (`app.html`) is the primary desktop interface for the now-playing system. It serves as a container shell that provides persistent controls and embeds specialized admin/management tools via iframe navigation. The dashboard combines a sticky hero transport section displaying current playback state with a tabbed interface for accessing configuration, diagnostics, library management, and other subsystems.

This page documents the shell architecture, hero transport section, tab navigation, and queue management features. For the individual tools accessible via tabs, see [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics), [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface), [Library Health System](/teacherguy2020/now-playing/4.1-library-health-system), [Podcast Management](/teacherguy2020/now-playing/4.4-podcast-management), and [Theme System](/teacherguy2020/now-playing/7.1-theme-system). For display-optimized interfaces, see [Display Pages](/teacherguy2020/now-playing/2.2-display-pages) and [Peppy Bridge Display](/teacherguy2020/now-playing/2.3-peppy-bridge-display).

---

## Architecture Overview

### Shell Design Pattern

The dashboard implements a **persistent shell + iframe content** pattern:

**Sources:** [app.html1-409](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L409)

The shell remains constant while navigation changes only the iframe content. This provides:

* Persistent playback controls
* Continuous now-playing updates
* Consistent status monitoring
* Unified queue access

### URL Routing

Navigation uses query parameter routing:

| URL Pattern | Loaded Page | Tab Highlight |
| --- | --- | --- |
| `app.html?page=config.html` | config.html in iframe | Config tab active |
| `app.html?page=queue-wizard.html` | queue-wizard.html in iframe | Queue Wizard tab active |
| `app.html?page=library-health.html` | library-health.html in iframe | Library tab active |
| `app.html` (no page param) | about:blank or last visited | No tab active |

**Sources:** [app.html399-409](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L409) [app.html410-510](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L410-L510)

The routing logic in the shell script validates page names against a whitelist:

**Sources:** [app.html399](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L399)

### Standalone Redirect Pattern

Pages loaded directly (not in iframe) auto-redirect to the shell:

This redirect logic appears in every embeddable page's `<head>`:

**Sources:** [radio.html6-22](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L6-L22) [alexa.html6-22](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L6-L22) [theme.html1-80](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L80)

---

## Hero Transport Section

### Component Structure

The hero transport section displays now-playing information and playback controls:

**Sources:** [app.html299-301](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L299-L301) [scripts/hero-transport.js298-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L298-L456)

### Data Flow

The hero transport polls `/now-playing` every 2 seconds and dynamically renders the UI:

**Sources:** [scripts/hero-transport.js1-127](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L1-L127) [scripts/hero-transport.js298-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L298-L456)

### Album Art Rendering

The hero section supports both static images and motion art (H.264 video):

| Condition | Rendered Element |
| --- | --- |
| Motion art available (`_motionMp4` present) | `<video class="heroArtVid">` with fallback `<img class="heroArtFallback">` |
| Static art only | `<img>` element |
| Apple Music URL available | Wrapped in `<a class="heroArtLink">` |
| Album clickable (library track) | `data-hero-open-album` attribute triggers modal |

**Sources:** [scripts/hero-transport.js425-432](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L425-L432)

Motion art resolution happens via `resolveMotionMp4()` which queries the animated art cache:

**Sources:** [scripts/hero-transport.js212-258](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L212-L258)

### Transport Controls

The control buttons invoke the diagnostics playback API:

**Sources:** [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114)

The `playback()` function sends actions to the backend:

**Sources:** [scripts/hero-transport.js105-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L114)

---

## Tab Navigation System

### Tab Bar Layout

The tab navigation bar is positioned directly above the iframe:

**Sources:** [app.html344-384](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L344-L384)

### Tab Definitions

Tabs are defined as anchor elements with `data-page` attributes:

**Sources:** [app.html347-358](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L347-L358)

### Active Tab Highlighting

The shell script synchronizes tab highlighting with iframe URL:

**Sources:** [app.html410-550](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L410-L550)

The synchronization logic:

**Sources:** [app.html410-550](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L410-L550)

---

## Status Pills

### Pill Inventory

The dashboard displays system health via status pills:

| Pill ID | Title | Purpose |
| --- | --- | --- |
| `#apiPill` | Active API endpoint | Shows API connection status and host |
| `#webPill` | Active web UI endpoint | Shows web server status |
| `#alexaPill` | Alexa public domain health | Indicates Alexa skill reachability |
| `#peppyPill` | moOde display mode | Shows active display mode (peppy/player/moOde) |
| `#peppyAlsaPill` | PeppyALSA driver status | PeppyMeter ALSA driver state |
| `#moodePill` | Restart moOde | moOde host connectivity |
| `#notifyPill` | Pushover track notifications | Track notification toggle |
| `#scrobblePill` | mpdscribble scrobble service | Scrobbling service status |

**Sources:** [app.html366-375](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L366-L375)

### Pill States

Pills use CSS classes to indicate state:

**Sources:** [app.html69-72](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L69-L72)

### Pill Update Mechanism

Pills are updated by JavaScript that polls configuration endpoints:

The shell loads runtime configuration to populate pill states:

**Sources:** [app.html550-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L550-L900)

Pills can be clickable (e.g., `#moodePill` triggers moOde restart, `#scrobblePill` toggles scrobbling):

**Sources:** [app.html366-375](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L366-L375) [src/routes/config.runtime-admin.routes.mjs367-413](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L367-L413)

---

## Queue Management Card

### Queue Card Structure

The queue card is an expandable section below the hero transport:

**Sources:** [app.html302-341](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L302-L341)

### Queue Controls

The queue head provides multiple controls:

| Control ID | Function |
| --- | --- |
| `#heroQueueArrowKeys` | Checkbox to enable keyboard arrow key navigation |
| `#heroQueueConsume` | Checkbox to enable consume mode |
| `#heroQueueMinRating` | Filter queue by minimum rating |
| `#heroQueueApplyFilter` | Apply rating filter to queue |
| `#heroQueueClear` | Clear entire queue |
| `#heroQueueCrop` | Remove played tracks from queue |
| `#heroQueueSavePlaylist` | Save current queue as playlist |
| `#heroQueueToggle` | Collapse/expand queue card |

**Sources:** [app.html303-334](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L303-L334)

### Queue Track Rendering

Each queue track is rendered with metadata and controls:

**Sources:** [app.html99-124](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L99-L124) [scripts/hero-transport.js550-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L550-L900)

### Album Modal Integration

Clicking an album name in the queue opens a modal with track listing:

**Sources:** [app.html386-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L386-L394) [scripts/hero-transport.js900-1200](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L900-L1200)

---

## Iframe Communication

### PostMessage Bridge

The shell communicates with embedded pages using `window.postMessage`:

This enables:

* **Theme synchronization**: Shell pushes theme changes to iframe
* **Height adjustment**: Embedded pages can request shell resize
* **Action delegation**: Pages can trigger shell-level actions (e.g., "push to moOde")

**Sources:** [app.html550-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L550-L900)

### Theme Bridge Implementation

The shell listens for theme requests and broadcasts updates:

**Sources:** [app.html550-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L550-L900)

### Peppy Action Delegation

When the Peppy page is loaded in the iframe, it sends display control actions to the shell:

**Sources:** [app.html359-365](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L359-L365) [peppy.html258-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L258-L278)

---

## Theme Integration

### CSS Variable System

The shell defines a complete set of theme tokens as CSS custom properties:

| Token | Default | Purpose |
| --- | --- | --- |
| `--theme-bg` | `#0c1526` | App background |
| `--theme-text` | `#e7eefc` | Primary text |
| `--theme-text-secondary` | `#9fb1d9` | Secondary text |
| `--theme-rail-bg` | `#0b1426` | Surface tint |
| `--theme-tab-bg` | `#0f1a31` | Inactive tab background |
| `--theme-tab-active-bg` | `#3357d6` | Active tab background |
| `--theme-hero-card-bg` | `#0a122273` | Card background |
| `--theme-pill-border` | `#94a3b873` | Star rating color |

**Sources:** [app.html24-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L24-L49)

### Live Theme Updates

Theme changes from `theme.html` propagate immediately:

The shell applies theme tokens to the document root:

**Sources:** [app.html214-280](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L214-L280) [theme.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L500)

### Theme Storage

Theme preferences persist to `localStorage` under the key `nowplaying.themeTokens.v1`:

**Sources:** [theme.html126-130](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L126-L130)

The shell reads this on load to restore the user's theme:

**Sources:** [app.html550-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L550-L900)

---

## Responsive Behavior

### Desktop Layout

At full width (`min-width: 1201px`), the hero transport uses a horizontal layout with album art on the left and controls on the right:

**Sources:** [styles/hero.css7-14](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L7-L14)

### Tablet Layout

At medium widths (`max-width: 980px`), the hero switches to a grid layout with art and controls stacked:

**Sources:** [styles/hero.css17-39](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L17-L39)

### Mobile Layout

At narrow widths (`max-width: 700px`), controls are further compacted:

**Sources:** [styles/hero.css42-62](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L42-L62)

### Shell Responsiveness

The shell's `.viewWrap` container uses a max-width constraint:

**Sources:** [app.html52-53](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L52-L53)

---

## Key Code Entities

### HTML Elements

| Element ID | Purpose |
| --- | --- |
| `#heroTransport` | Now-playing display container |
| `#heroQueueCard` | Queue management card |
| `#appFrame` | Iframe for embedded pages |
| `#appTabs` | Tab navigation container |
| `#apiPill`, `#webPill`, etc. | Status indicator pills |
| `#heroQueueToggle` | Queue expand/collapse button |
| `#quickThemeSelect` | Quick theme preset dropdown |

**Sources:** [app.html283-384](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L283-L384)

### JavaScript Functions

| Function | File | Purpose |
| --- | --- | --- |
| `playback(action, key, payload)` | scripts/hero-transport.js | Send playback commands |
| `loadNowPlaying(key)` | scripts/hero-transport.js | Fetch current track data |
| `loadQueueState(key)` | scripts/hero-transport.js | Fetch queue snapshot |
| `render(el, q, np)` | scripts/hero-transport.js | Render hero transport HTML |
| `updateHeroDynamic(el, q, np)` | scripts/hero-transport.js | Update dynamic state only |
| `syncActiveTab()` | app.html | Highlight active tab |
| `applyThemeToShell(tokens)` | app.html | Apply CSS variables |

**Sources:** [scripts/hero-transport.js105-456](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L105-L456) [app.html410-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L410-L900)

### API Endpoints

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/now-playing` | GET | Current track metadata |
| `/config/diagnostics/playback` | POST | Transport control actions |
| `/config/diagnostics/queue` | GET | Queue snapshot |
| `/config/runtime` | GET | Runtime configuration |
| `/config/services/mpdscribble/status` | GET | Scrobble service health |
| `/config/alexa/check-domain` | POST | Alexa domain reachability |
| `/peppy/last-profile` | GET/POST | Peppy display profile |

**Sources:** [scripts/hero-transport.js98-127](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L98-L127) [src/routes/config.runtime-admin.routes.mjs199-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L199-L278)

---

**Sources:** [app.html1-900](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L900) [scripts/hero-transport.js1-1500](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/hero-transport.js#L1-L1500) [styles/hero.css1-62](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L1-L62) [src/routes/config.runtime-admin.routes.mjs1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L1-L500) [peppy.html1-400](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L400) [radio.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/radio.html#L1-L100) [alexa.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/alexa.html#L1-L100) [theme.html1-200](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L200) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2.1-main-dashboard-(app.html)
