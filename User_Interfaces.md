# User Interfaces

# User Interfaces

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [controller-now-playing.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html)
* [controller.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [index.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [scripts/index-ui.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [styles/index1080.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

This page provides an overview of the different user interface entry points in the now-playing system, their purposes, and when to use each one. The system offers multiple specialized UIs optimized for different devices, screen sizes, and use cases—all communicating with the same backend API on port 3101.

For detailed information about specific interfaces, see:

* Main Dashboard → [2.1](/teacherguy2020/now-playing/2.1-main-dashboard-(app.html))
* Display Pages → [2.2](/teacherguy2020/now-playing/2.2-display-pages)
* Peppy Bridge Display → [2.3](/teacherguy2020/now-playing/2.3-peppy-bridge-display)
* Mobile Controller → [2.4](/teacherguy2020/now-playing/2.4-mobile-controller)
* Kiosk Mode → [2.5](/teacherguy2020/now-playing/2.5-kiosk-mode)

For theme customization, see [Theme System](/teacherguy2020/now-playing/7.1-theme-system). For backend integration details, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference).

## Architecture Overview

The now-playing system implements a dual-port architecture with separation of concerns:

* **UI Server (port 8101):** Serves static HTML, CSS, JavaScript, and assets
* **API Server (port 3101):** Provides RESTful endpoints for all business logic
* **Unified Backend:** All UI variants communicate with the same API, ensuring consistent data and behavior

This separation allows the UI layer to scale independently and enables multiple interface paradigms (desktop, mobile, kiosk) to coexist without backend changes.

### Diagram: UI Architecture and Entry Points

**Sources:** [app.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L100) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [peppy.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L50) [controller.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L50) [index.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L1-L50)

## UI Entry Points Reference

### Desktop Dashboard (app.html)

The primary desktop interface featuring a tabbed navigation system with hero transport section and iframe-based content embedding.

**Key Components:**

* **Hero Transport Section:** Now-playing display with playback controls and queue management [app.html283-341](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L283-L341)
* **Tab Navigation:** Switches between administrative interfaces [app.html347-358](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L347-L358)
* **Status Pills:** API health, Alexa connectivity, moOde status, Peppy mode [app.html366-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L366-L374)
* **Quick Search:** Global search across queue wizard [app.html289-293](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L289-L293)
* **Theme Selector:** Live theme switching [app.html294-296](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L294-L296)

**Embedded Child Pages (via iframe):**

* `config.html` - System configuration
* `diagnostics.html` - API testing and playback control
* `queue-wizard.html` - Queue building and vibe generation
* `library-health.html` - Library scanning and art management
* `radio.html` - Radio station browser
* `podcasts.html` - Podcast subscriptions
* `alexa.html` - Voice control configuration
* `theme.html` - Color scheme editor

**Entry Point:** `http://<host>:8101/app.html`

**When to Use:**

* Primary interface for desktop/laptop users
* Administrative tasks and system configuration
* Multi-tab workflow for complex operations
* Queue management and playlist creation

**Sources:** [app.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L500) [app.html344-383](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L344-L383)

### Display Pages (index.html, player-render.html)

Full-featured now-playing displays optimized for dedicated screens and kiosk environments.

#### index.html - Canonical Display

Full-screen now-playing visualization with rich metadata display and background art effects.

**Key Features:**

* Album art with background blur and crossfade [index.html60-102](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L60-L102)
* Double-buffer background system for smooth transitions [scripts/index-ui.js458-478](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L458-L478)
* Next-up preview with 75x75 thumbnail [index.html127-134](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L127-L134)
* Rating stars with click-to-rate [index.html110](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L110-L110)
* Favorite heart toggle [index.html85-101](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L85-L101)
* Personnel information hotspot [index.html73-83](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L73-L83)
* Progress bar with smooth animation [index.html136-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L136-L138)
* Phone controls overlay for touch [index.html149-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L149-L179)

**Responsive Modes:**

* Desktop: Side-by-side layout (art + text column) [styles/index1080.css93-104](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L93-L104)
* Phone: Vertical grid layout [controller-now-playing.html77-111](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L77-L111)
* Landscape: Two-column grid [controller-now-playing.html309-333](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L309-L333)

**Entry Point:** `http://<host>:8101/index.html?kiosk=1`

#### player-render.html - Compact Player

Size-adaptive compact player for dedicated displays with minimal chrome.

**Screen Profiles:**

* 1280×400 (default)
* 1024×320
* 800×480
* 480×320

**Entry Point:** `http://<host>:8101/player-render.html?kiosk=1&size=1280x400`

**Sources:** [index.html1-212](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L1-L212) [scripts/index-ui.js1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1-L700) [styles/index1080.css1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L1-L100)

### Peppy Bridge Display (peppy.html)

Highly customizable VU meter display with real-time audio visualization, integrating with PeppyMeter running on the moOde host.

**Key Features:**

* **Meter Types:** Circular and linear [peppy.html267-270](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L267-L270)
* **Skins:** Pre-configured visual styles (blue-1280, matrix-green, red-neon, etc.) [peppy.html490-508](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L490-L508)
* **Themes:** Color scheme presets [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489)
* **Screen Profiles:** 1280×400, 1024×320, 800×480, 480×320 [peppy.html413-418](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L418)
* **Font Modes:** UI Sans, Inter Tight, Montserrat, Dot Matrix [peppy.html273-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L273-L279)
* **Canvas Rendering:** Custom text drawing for vintage aesthetics [peppy.html228-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L228-L230)
* **VU Meter Integration:** Real-time data from PeppyMeter via `/peppy/vumeter` endpoint
* **Needle Controls:** Sensitivity (low/medium/high) and smoothing [peppy.html296-306](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L296-L306)

**Configuration Persistence:**

* LocalStorage: `peppy.presets.v1`, `peppy.screenProfile` [peppy.html458-460](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L458-L460)
* Backend: `/peppy/last-profile` for moOde display integration [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

**Entry Point:** `http://<host>:8101/peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue`

**When to Use:**

* Dedicated audio visualization display
* Retro/vintage meter aesthetics
* PeppyMeter integration for real-time VU data
* Highly customized visual presentation

**Sources:** [peppy.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L500) [peppy.html232-320](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L232-L320) [src/routes/config.runtime-admin.routes.mjs209-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L278)

### Mobile Controller (controller.html, controller-now-playing.html)

Touch-optimized mobile interfaces with gesture support and swipe navigation.

#### controller.html - Navigation Hub

Mobile home screen with now-playing card, quick search, and library browsing rails.

**Key Features:**

* **Now-Playing Card:** Tap to expand to full-screen player [controller.html24-46](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L24-L46)
* **Quick Search:** Autocomplete across library with action buttons [controller.html48-68](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L48-L68)
* **Recent Rails:** Horizontal scrolling for albums, artists, genres [controller.html81-102](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L81-L102)
* **Library Navigation:** Artists, Albums, Genres, Podcasts, Radio [controller.html70-79](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L70-L79)
* **Album Modal:** Track list with play/append/insert actions [controller.html108-124](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L108-L124)
* **Kiosk Mode (1280×400):** Grid-based layout for landscape displays [controller.html133-165](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L133-L165)

**Entry Point:** `http://<host>:8101/controller.html`

#### controller-now-playing.html - Full-Screen Player

Immersive full-screen player with brass-ring controls and swipe navigation.

**Key Features:**

* **Brass-Ring Controls:** Metallic button treatment with gradient borders [controller-now-playing.html138-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L138-L158)
* **Active Ring Animation:** Golden spinning ring around play/pause button [controller-now-playing.html256-286](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L256-L286)
* **Background Art:** Fixed background with blur and blend mode [controller-now-playing.html19](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L19-L19)
* **Podcast Seek:** Inline skip-back/skip-forward buttons [controller-now-playing.html133-136](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L133-L136)
* **Exit Animation:** Slide-out transition to reveal home card [controller-now-playing.html409-418](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L409-L418)
* **Personnel Modal:** Overlay for album personnel info [controller-now-playing.html344-351](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L344-L351)

**Grid Layout (Phone Portrait):**

```
[back]
[art]
[progress]
[artist]
[title]
[stars]
[album]
[file]
[controls]
[nextup]
```

[controller-now-playing.html97-107](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L97-L107)

**Entry Point:** `http://<host>:8101/controller-now-playing.html`

**Sources:** [controller.html1-200](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L200) [controller-now-playing.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L500) [controller-now-playing.html70-140](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L70-L140)

### Display Router (display.html)

Smart routing system that automatically loads the appropriate display mode based on backend configuration.

**Routing Logic:**

**Implementation:** [display.html23-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L23-L56)

**Profile Structure (from `/peppy/last-profile`):**

**Entry Point:** `http://<host>:8101/display.html`

**When to Use:**

* moOde display integration via browser URL control
* Automatic mode switching based on configuration
* Single URL that adapts to user preferences

**Sources:** [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56) [src/routes/config.runtime-admin.routes.mjs209-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L231)

## UI Comparison Matrix

| Interface | Primary Device | Screen Size | Primary Use Case | Navigation Model | Key File(s) |
| --- | --- | --- | --- | --- | --- |
| **app.html** | Desktop/Laptop | >1200px | Administration, queue management | Tab navigation + iframes | [app.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L500) |
| **index.html** | Dedicated Display | 1080p+ | Always-on visualization | Auto-refresh, touch optional | [index.html1-212](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L1-L212) [scripts/index-ui.js1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L1-L700) |
| **peppy.html** | Dedicated Display | 480×320–1280×400 | VU meter display | Preset-driven config | [peppy.html1-3000](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L3000) |
| **controller.html** | Mobile Phone | <520px | Navigation hub | Touch, modals, rails | [controller.html1-400](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L400) |
| **controller-now-playing.html** | Mobile Phone | <520px | Full-screen playback | Swipe gestures, tap | [controller-now-playing.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L500) |
| **display.html** | moOde Display | Any | Smart routing | Auto-redirect | [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) |
| **theme.html** | Desktop | >800px | Theme editing | Color pickers, presets | [theme.html1-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L300) |

**Sources:** [app.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L100) [index.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/index.html#L1-L50) [peppy.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L50) [controller.html1-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L1-L50) [controller-now-playing.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L100) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [theme.html1-100](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L100)

## Common UI Patterns

### API Authentication

All UIs use the `x-track-key` header for API requests. The track key is fetched once from `/config/runtime` and cached in memory.

**Implementation:**

[scripts/index-ui.js269-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L269-L279)

**Sources:** [scripts/index-ui.js269-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L269-L279)

### Polling Architecture

Display UIs use staggered polling intervals to balance freshness and performance:

| Endpoint | Interval | Purpose |
| --- | --- | --- |
| `/now-playing` | 2000ms | Current track state |
| `/next-up` | 8000ms | Next track preview |
| `/rating/current` | 2000ms | Track rating (when enabled) |
| `/peppy/vumeter` | ~100ms | VU meter data (Peppy only) |

**Implementation:** [scripts/index-ui.js451-453](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L451-L453)

**Sources:** [scripts/index-ui.js451-453](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L451-L453)

### Background Art System (index.html, controller-now-playing.html)

Double-buffer crossfade system for smooth background transitions without flashing.

**Components:**

* `#background-a` - Front buffer (visible)
* `#background-b` - Back buffer (preloading)

**Algorithm:**

1. Track change detected via `trackKey` comparison
2. Load new art into back buffer (currently invisible)
3. Wait for load event
4. Crossfade: fade out front, fade in back (800ms opacity transition)
5. Swap buffer roles for next update

**CSS:** [styles/index1080.css75-88](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L75-L88)

**JavaScript State:** [scripts/index-ui.js474-478](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L474-L478)

**Sources:** [styles/index1080.css75-88](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L75-L88) [scripts/index-ui.js458-478](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L458-L478)

### Theme System Integration

All UIs read theme tokens from CSS variables prefixed with `--theme-`. The theme editor (theme.html) updates these variables and broadcasts changes to parent/child windows via `postMessage`.

**Core Tokens:**

* `--theme-bg` - App background
* `--theme-text` - Primary text
* `--theme-tab-bg` - Inactive tabs
* `--theme-tab-active-bg` - Active tabs
* `--theme-hero-card-bg` - Card backgrounds
* `--theme-pill-border` - Stars and borders

**Storage Key:** `nowplaying.themeTokens.v1`

**Implementation:** [theme.html130-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L130-L154)

**Sources:** [theme.html130-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L130-L154) [app.html24-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L24-L49)

### Responsive Design Breakpoints

| Breakpoint | Width/Height | Layout Strategy |
| --- | --- | --- |
| Desktop | >1200px | Side-by-side (art + text column) |
| Tablet | 980px–1200px | Stacked with adaptive sizing |
| Mobile Portrait | <520px | Vertical grid (`phone-ui` class) |
| Mobile Landscape | <520px height | Two-column grid |

**Phone UI Detection:**

[scripts/index-ui.js525-530](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L530)

**CSS Implementation:** [controller-now-playing.html76-140](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L76-L140) [styles/index1080.css42-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L42-L50)

**Sources:** [scripts/index-ui.js525-530](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L525-L530) [controller-now-playing.html76-140](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L76-L140) [styles/index1080.css42-50](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/index1080.css#L42-L50)

## Navigation Flows

### Diagram: User Navigation Patterns

**Sources:** [app.html344-383](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L344-L383) [controller.html20-30](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L20-L30) [display.html20-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L20-L56)

## URL Parameters Reference

### Common Parameters (All UIs)

| Parameter | Values | Purpose | Example |
| --- | --- | --- | --- |
| `kiosk` | `1` | Hide chrome, enable auto-refresh | `?kiosk=1` |
| `display` | `1` | Alias for `kiosk=1` | `?display=1` |
| `ts` | `<timestamp>` | Cache-busting | `?ts=1234567890` |

### Peppy-Specific Parameters

| Parameter | Values | Purpose |
| --- | --- | --- |
| `skin` | `blue-1280`, `matrix-green`, etc. | VU meter skin |
| `theme` | `midnight-blue`, `red-neon`, etc. | Color theme |
| `admin` | `1` | Show configuration controls |

**Example:** `peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue`

### Player-Specific Parameters

| Parameter | Values | Purpose |
| --- | --- | --- |
| `size` | `1280x400`, `1024x320`, etc. | Screen profile |

**Example:** `player-render.html?kiosk=1&size=1280x400`

**Sources:** [peppy.html409-473](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L409-L473) [display.html38-55](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L38-L55)

## State Management

### LocalStorage Keys

| Key | Purpose | Format | Used By |
| --- | --- | --- | --- |
| `nowplaying.themeTokens.v1` | Theme tokens | JSON object | All UIs |
| `nowplaying.themePresets.v1` | Saved presets | JSON array | [theme.html1-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L300) |
| `nowplaying.ui.motionArtEnabled` | Motion art toggle | String ('0'/'1') | [scripts/index-ui.js262-263](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L262-L263) |
| `peppy.presets.v1` | Peppy presets | JSON array | [peppy.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L500) |
| `peppy.screenProfile` | Active profile | String | [peppy.html458-460](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L458-L460) |
| `player.profile.size` | Player size | String | player-render.html |

**Sources:** [scripts/index-ui.js262-263](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L262-L263) [theme.html126-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L126-L128) [peppy.html458-460](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L458-L460)

### Session State (In-Memory)

Runtime state not persisted across page reloads:

* `runtimeTrackKeyAuth` - Cached API authentication key [scripts/index-ui.js265](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L265-L265)
* `motionArtCache` - Resolved motion art URLs (Map) [scripts/index-ui.js263](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L263-L263)
* `lastAlbumArtKey` - Deduplication for album art fetches [scripts/index-ui.js462](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L462-L462)
* `bgFront` - Active background buffer ('a' or 'b') [scripts/index-ui.js475](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L475-L475)
* `currentTrackKey` - Current track identifier [scripts/index-ui.js483](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L483-L483)

**Sources:** [scripts/index-ui.js265-485](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L265-L485)

## Best Practices

### Choosing the Right UI

**For End Users (Playback Control):**

* Desktop → Use `app.html` hero section or open `index.html` in separate window
* Mobile → Use `controller.html` with tap-to-expand now-playing
* Dedicated Display → Use `display.html` (auto-routes to configured mode)

**For Administrators (System Configuration):**

* Desktop → Use `app.html` with tab navigation
* Mobile → Use `app.html` on tablet (functional but not optimized)

**For Audio Visualization:**

* Use `peppy.html` with appropriate skin and theme
* Configure via app.html → Displays tab → Push to moOde

**For Library Browsing:**

* Desktop → Use `queue-wizard.html` (via app.html tab)
* Mobile → Use `controller.html` Recent rails and search
* Kiosk → Use `kiosk.html` for grid-based browsing

### Performance Considerations

* **Polling Intervals:** Default 2s for `/now-playing` is optimal for Pi 3B+/4; increase for slower hardware
* **Motion Art:** Disable via `localStorage.setItem('nowplaying.ui.motionArtEnabled', '0')` if experiencing lag
* **Background Art:** Double-buffer system uses ~2× memory but prevents flashing
* **VU Meter:** PeppyMeter integration adds ~100ms latency; use lower sensitivity on slow networks

**Sources:** [scripts/index-ui.js451-453](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L451-L453) [scripts/index-ui.js262-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/index-ui.js#L262-L289)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2-user-interfaces
