The Peppy Bridge display system provides extensive visual customization through a layered configuration architecture. This page documents the customization mechanisms including skins, themes, screen profiles, font modes, and VU meter behavior controls.

For the underlying theme token system shared across all UIs, see [Theme System](#7.1). For information about pushing Peppy configurations to moOde's physical display, see [moOde Display Control](#6.3).

---

## Overview

The Peppy customization system operates through five independent customization layers that combine to produce the final visual appearance:

| Layer | Purpose | Storage Location | Example Values |
|-------|---------|------------------|----------------|
| **Preset** | Named configuration bundles | `localStorage['peppy.presets.v1']` | "Modern Blue Circular", "Matrix Classic Needle" |
| **Skin** | Layout and meter structure | JavaScript `CIRCULAR_SKINS`, `LINEAR_SKINS` objects | `blue-1280`, `cassette-linear` |
| **Theme** | Color scheme tokens | `THEMES` object | `midnight-blue`, `warm-parchment` |
| **Screen Profile** | Canvas dimensions and layout | `SCREEN_PROFILES` object | `1280x400`, `1024x320` |
| **Font Mode** | Text rendering technique | JavaScript state | `ui-sans`, `dot-matrix` |

**Sources:** [peppy.html:413-426](), [peppy.html:474-489](), [peppy.html:1014-1031]()

---

## Customization Architecture

```mermaid
graph TB
    subgraph "User Controls"
        PresetDD["Preset Dropdown<br/>(peppyPreset)"]
        SkinDD["Skin Selector<br/>(skinName)"]
        ThemeDD["Theme Selector<br/>(themeName)"]
        ScreenDD["Screen Profile<br/>(screenProfile)"]
        FontDD["Font Mode<br/>(fontMode)"]
        MeterDD["Meter Type<br/>(meterTypeCircular/Linear)"]
    end
    
    subgraph "JavaScript State"
        RuntimeState["currentProfile object<br/>{skin, theme, screen, font, ...}"]
        LocalStore["localStorage<br/>peppy.presets.v1"]
    end
    
    subgraph "Rendering Pipeline"
        ApplySkin["applyCircularSkin()<br/>or applyLinearSkin()"]
        ApplyTheme["applyTheme()"]
        ApplyScreen["applyScreenProfile()"]
        ApplyFont["applyFontMode()"]
    end
    
    subgraph "Visual Output"
        CSSVars["CSS Variables<br/>--stage-w, --stage-h, etc"]
        BodyClasses["body.linear-meter<br/>body.font-dot<br/>body.screen-1280x400"]
        CanvasRender["Canvas Drawing<br/>titleCanvas, artistCanvas"]
    end
    
    PresetDD --> RuntimeState
    SkinDD --> RuntimeState
    ThemeDD --> RuntimeState
    ScreenDD --> RuntimeState
    FontDD --> RuntimeState
    MeterDD --> RuntimeState
    
    RuntimeState --> LocalStore
    RuntimeState --> ApplySkin
    RuntimeState --> ApplyTheme
    RuntimeState --> ApplyScreen
    RuntimeState --> ApplyFont
    
    ApplySkin --> BodyClasses
    ApplyTheme --> CSSVars
    ApplyScreen --> CSSVars
    ApplyFont --> BodyClasses
    
    CSSVars --> CanvasRender
    BodyClasses --> CanvasRender
```

**Sources:** [peppy.html:392-469](), [peppy.html:1014-1088]()

---

## Skin System

Skins define the VU meter layout structure and are divided into two meter types: **circular** (polar coordinate needle) and **linear** (horizontal bar graph).

### Circular Skins

Circular skins render VU meters using polar coordinate transformations with a rotating needle visualization.

```mermaid
graph LR
    CIRCULAR_SKINS["CIRCULAR_SKINS<br/>{blue-1280, emerald, tube-1280, ...}"]
    SkinDef["Skin Definition<br/>{mode, meterMode, colorMode, normalization}"]
    NeedleCanvas["needleCanvas<br/>Polar transform rendering"]
    
    CIRCULAR_SKINS --> SkinDef
    SkinDef -->|"mode='circular'"| NeedleCanvas
    SkinDef -->|"meterMode='segmented'"| SegmentLogic["Segmented arc bands"]
    SkinDef -->|"colorMode='classic'"| ColorScheme["Classic green→yellow→red"]
    SkinDef -->|"normalization=100"| VUScaling["Volume scaling factor"]
```

**Implementation:** The function `applyCircularSkin(skinName)` at [peppy.html:1014-1056]() loads skin definitions from the `CIRCULAR_SKINS` object at [peppy.html:526-585]() and applies them to the runtime profile.

**Normalization Parameter:** Each skin includes a `normalization` value (typically 100-400) that scales the VU input to prevent over-deflection. Higher values reduce needle sensitivity. See [peppy.html:536-538]() for examples.

**Sources:** [peppy.html:526-585](), [peppy.html:1014-1056]()

### Linear Skins

Linear skins render horizontal bar graph meters with optional segmentation.

```mermaid
graph LR
    LINEAR_SKINS["LINEAR_SKINS<br/>{cassette-linear, continuous-linear, ...}"]
    LinearDef["Linear Definition<br/>{linearStyle, linearSize}"]
    LinearCanvas["Linear meter rendering"]
    
    LINEAR_SKINS --> LinearDef
    LinearDef -->|"linearStyle='cassette'"| CassetteMode["Segmented LED bars"]
    LinearDef -->|"linearStyle='continuous'"| ContinuousMode["Gradient fill bar"]
    LinearDef -->|"linearStyle='continuous-theme'"| ThemeMode["Theme-colored gradient"]
    LinearDef -->|"linearSize='m'"| SizeClass["Medium height"]
```

**Style Options:**
- `cassette`: Segmented LED bars with gaps (classic cassette deck aesthetic)
- `continuous`: Smooth gradient from green → yellow → red
- `continuous-theme`: Smooth gradient using theme accent colors

**Implementation:** The function `applyLinearSkin(skinName)` at [peppy.html:1058-1088]() handles linear skin application. Linear skins toggle `body.linear-meter` class which adjusts CSS layout at [peppy.html:36-38](), [peppy.html:98]().

**Sources:** [peppy.html:587-627](), [peppy.html:1058-1088](), [peppy.html:36-38]()

---

## Theme System

Themes define color palettes applied via CSS variables. The Peppy theme system is distinct from the app shell theme system (see [Theme System](#7.1)).

### Theme Color Tokens

Each theme defines nine CSS variables:

| Variable | Purpose |
|----------|---------|
| `--bg` | Main background |
| `--fg` | Primary text/foreground |
| `--muted` | Secondary text |
| `--card`, `--card2` | Card backgrounds (gradient endpoints) |
| `--line` | Border color |
| `--accent`, `--accent2` | Highlight colors |
| `--dot-bg`, `--dot-dim` | Dot-matrix LED colors |

**Theme Application:** The function `applyTheme(themeName)` at [peppy.html:1090-1111]() reads from the `THEMES` object at [peppy.html:474-489]() and applies values to `:root` CSS variables.

**Example Theme Definition:**
```javascript
'midnight-blue': { 
  bg:'#05070d', 
  fg:'#e6efff', 
  muted:'#9bb0d3', 
  card:'#0d1422', 
  card2:'#08101a', 
  line:'#22324a', 
  accent:'#7dd3fc', 
  accent2:'#22c55e', 
  dotBg:'#06101a', 
  dotDim:'#3a516f' 
}
```

**Sources:** [peppy.html:474-489](), [peppy.html:1090-1111]()

---

## Screen Profiles

Screen profiles define canvas dimensions and layout configurations for different display resolutions.

### Profile Definitions

```mermaid
graph TB
    SCREEN_PROFILES["SCREEN_PROFILES"]
    
    SCREEN_PROFILES --> P1280["1280x400<br/>{w:1280, h:400, leftCol:320}"]
    SCREEN_PROFILES --> P1024["1024x320<br/>{w:1024, h:320, leftCol:256}"]
    SCREEN_PROFILES --> P800["800x480<br/>{w:800, h:480, leftCol:200}"]
    SCREEN_PROFILES --> P480["480x320<br/>{w:480, h:320, leftCol:160}"]
    
    P1280 --> Layout1["Standard layout<br/>LED strip + controls"]
    P1024 --> Layout2["Compact layout<br/>Bottom controls"]
    P800 --> Layout3["Standard with scaling"]
    P480 --> Layout4["Compact 2x3 controls"]
```

**Implementation:** The function `applyScreenProfile(profileKey)` at [peppy.html:427-461]() applies screen dimensions by:
1. Setting CSS variables `--stage-w`, `--stage-h`, `--stage-left-col` at [peppy.html:431-436]()
2. Adding body class `screen-{profileKey}` at [peppy.html:440]()
3. Repositioning format strip and metadata canvases at [peppy.html:443-457]()

### Layout Adjustments by Profile

| Profile | Layout Mode | Controls | Format Strip Position |
|---------|-------------|----------|----------------------|
| `1280x400` | Compact | 1×6 horizontal row | Left card, bottom |
| `1024x320` | Compact | 1×6 horizontal row | Left card, bottom |
| `800x480` | Standard | 2×3 grid | Right card |
| `480x320` | Standard | 2×3 grid | Right card |

**CSS Overrides:** Each profile has dedicated CSS rules. For example, `1280x400` overrides at [peppy.html:79-103]() reposition art to top-left, show format strip at bottom, and condense controls to single row.

**Sources:** [peppy.html:413-426](), [peppy.html:427-461](), [peppy.html:79-103]()

---

## Font Modes

Font modes control text rendering technique on metadata canvases.

### Available Modes

| Mode | Rendering | Family | Use Case |
|------|-----------|--------|----------|
| `ui-sans` | Native CSS | Inter | Clean modern look |
| `ui-sans-condensed` | Native CSS | Inter (condensed) | Space-efficient |
| `inter-tight` | Native CSS | Inter Tight | Compact headings |
| `montserrat` | Native CSS | Montserrat | Alternative aesthetic |
| `dot-matrix` | Canvas pixel rendering | DotGothic16Local | Vintage LED display |

### Dot-Matrix Rendering

The `dot-matrix` mode uses custom canvas-based text rendering to simulate LED dot displays.

**Implementation:** The `renderDotMatrixText()` function at [peppy.html:1414-1589]() renders text character-by-character using a 5×7 glyph matrix. Each character is drawn as a grid of rectangles representing LED "dots".

**Character Matrix:** The `CHAR_MAP_5x7` object at [peppy.html:1309-1412]() defines bitmap patterns for each printable ASCII character. For example, 'A' is encoded as:
```javascript
'A': [
  '01110', '10001', '10001', '11111', '10001', '10001', '10001'
]
```

**Pitch Control:** The `pitch` parameter (default 2) controls dot spacing. Higher values create more visible gaps between dots, enhancing the LED aesthetic at [peppy.html:1435-1437]().

**Color Modes:** Dot-matrix supports two color modes:
- Classic: Foreground on dark background
- Inverted: Dark foreground on bright background (for light themes)

The mode is detected automatically based on theme brightness at [peppy.html:1455-1460]().

**Sources:** [peppy.html:1309-1412](), [peppy.html:1414-1589]()

---

## VU Meter Customization

### Needle Sensitivity

The `needleSensitivity` control adjusts VU input scaling:

| Setting | Multiplier | Behavior |
|---------|------------|----------|
| `low` | 0.6 | Reduced deflection, gentle motion |
| `medium` | 1.0 | Balanced (default) |
| `high` | 1.5 | Exaggerated deflection, aggressive motion |

**Implementation:** Applied during VU data processing at needle rendering time. The multiplier scales the incoming VU level before polar coordinate transformation.

**Sources:** [peppy.html:296-300]()

### Needle Smoothing

The `needleSmoothing` control applies exponential smoothing to reduce jitter:

| Setting | Algorithm | Effect |
|---------|-----------|--------|
| `off` | No smoothing | Raw VU data (jittery) |
| `low` | Light EMA filter | Slight smoothing |
| `medium` | Moderate EMA filter | Balanced (default) |
| `high` | Heavy EMA filter | Very smooth (slow response) |

**Implementation:** Exponential moving average (EMA) is applied to VU values before rendering. Higher smoothing levels use lower alpha values in the EMA calculation, increasing lag but reducing noise.

**Sources:** [peppy.html:301-306]()

### Linear Meter Configuration

Linear meters have additional size and style controls:

**Linear Size:**
- `s`: Small height (~16px bar)
- `m`: Medium height (~24px bar, default)
- `l`: Large height (~32px bar)

**Linear Style:**
- `cassette`: Segmented LED bars with visible gaps
- `continuous`: Smooth gradient (green → yellow → red)
- `continuous-theme`: Smooth gradient using theme accent colors

**Sources:** [peppy.html:286-295]()

---

## State Management

### Storage Architecture

```mermaid
graph TB
    subgraph "Browser Storage"
        LS1["localStorage<br/>peppy.presets.v1"]
        LS2["localStorage<br/>peppy.screenProfile"]
        LS3["localStorage<br/>player.profile.size"]
    end
    
    subgraph "Backend Storage"
        BackendFile["data/peppy-last-push.json"]
    end
    
    subgraph "Runtime State"
        CurrentProfile["currentProfile<br/>{skin, theme, screen, ...}"]
    end
    
    CurrentProfile -->|"Save preset"| LS1
    CurrentProfile -->|"Screen change"| LS2
    CurrentProfile -->|"Size sync"| LS3
    CurrentProfile -->|"Push to moOde"| BackendFile
    
    BackendFile -->|"display.html reads"| DisplayRouter["display.html router"]
```

**Sources:** [peppy.html:1741-1824](), [src/routes/config.runtime-admin.routes.mjs:233-278]()

### Preset System

Presets bundle all customization settings into named configurations stored in `localStorage['peppy.presets.v1']`.

**Preset Structure:**
```javascript
{
  "Modern Blue Circular": {
    skin: "blue-1280",
    theme: "midnight-blue",
    meterType: "circular",
    fontMode: "ui-sans",
    fontSize: "m",
    screenProfile: "1280x400",
    linearStyle: "continuous",
    linearSize: "m",
    needleSensitivity: "medium",
    needleSmoothing: "medium"
  }
}
```

**Built-in Presets:** The system includes 10 built-in presets defined at [peppy.html:1826-1932](). These cover common combinations:
- "Modern Blue Circular": Clean UI-sans with circular meter
- "Matrix Classic Needle": Dot-matrix font with green theme
- "Cassette Linear Classic": Linear cassette meter with vintage look
- "Warm Parchment Gold Circular": Light theme for bright rooms

**Preset Operations:**
- **Save:** `saveCurrentAsPreset()` at [peppy.html:1945-1973]() bundles current state
- **Load:** `loadPreset(name)` at [peppy.html:1975-2007]() applies all preset settings
- **Delete:** Removes from localStorage and rebuilds dropdown

**Sources:** [peppy.html:1741-1824](), [peppy.html:1826-1932](), [peppy.html:1945-2007]()

### Backend Persistence

The `/peppy/last-profile` API endpoint stores the most recent Peppy configuration for display.html to consume.

**POST /peppy/last-profile:**
```javascript
POST /peppy/last-profile
{
  url: "http://10.0.0.233:8101/peppy.html?kiosk=1&skin=blue-1280&theme=midnight-blue",
  skin: "blue-1280",
  theme: "midnight-blue",
  meterType: "circular",
  fontMode: "ui-sans",
  fontSize: "m",
  displayMode: "peppy",
  playerSize: "1280x400"
}
```

**Response Storage:** Written to `data/peppy-last-push.json` at [src/routes/config.runtime-admin.routes.mjs:273]().

**Display Router Integration:** The `display.html` router reads this file at [display.html:25-31]() to initialize the correct Peppy profile on page load.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278](), [display.html:14-56]()

---

## Canvas Rendering Pipeline

### Text Canvas System

Peppy renders artist, title, and album metadata on three separate canvas elements:

| Canvas | Size | Purpose |
|--------|------|---------|
| `artistCanvas` | 1200×88 | Artist name |
| `titleCanvas` | 1200×88 | Track title |
| `albumYearCanvas` | 1200×88 | Album + year |

**Rendering Dispatch:** The function `updatePeppyMetadata()` at [peppy.html:2545-2688]() orchestrates text rendering based on font mode:
- For `dot-matrix`: Calls `renderDotMatrixText()` for each canvas
- For all others: Calls `renderNativeFontText()` for CSS-based rendering

**Native Font Rendering:** The function `renderNativeFontText()` at [peppy.html:1591-1674]() uses canvas `fillText()` with configured font family and size. It includes automatic truncation when text exceeds canvas width at [peppy.html:1660-1663]().

**Sources:** [peppy.html:2545-2688](), [peppy.html:1591-1674]()

### VU Meter Canvas

The `needleCanvas` element renders real-time VU meters.

**Circular Mode:** Uses polar coordinate transformation to draw needle at angle corresponding to VU level. The implementation performs:
1. Clear canvas
2. Draw arc background
3. Draw segmented scale marks
4. Transform to polar coordinates
5. Draw needle at calculated angle
6. Apply glow effects

**Linear Mode:** Draws horizontal bar graphs with optional segmentation:
1. Clear canvas
2. Draw background rail
3. Calculate fill width based on VU level
4. Draw gradient or solid fill
5. For cassette style: Draw individual LED segments

**Update Frequency:** VU canvas updates occur on every `/peppy/vumeter` poll response (~100ms intervals). See integration with PeppyMeter data at [peppy.html:2713-2797]().

**Sources:** [peppy.html:2713-2797]()

---

## Integration with moOde Display

### Push Workflow

```mermaid
sequenceDiagram
    participant User
    participant PeppyUI as "peppy.html UI"
    participant API as "Runtime Admin API"
    participant Storage as "peppy-last-push.json"
    participant DisplayHTML as "display.html"
    participant Chromium as "moOde Chromium Kiosk"
    
    User->>PeppyUI: Click "Push to moOde"
    PeppyUI->>PeppyUI: Build profile URL
    PeppyUI->>API: POST /peppy/last-profile {url, skin, theme, ...}
    API->>Storage: Write JSON
    API-->>PeppyUI: {ok: true, profile: {...}}
    PeppyUI->>API: POST /config/moode/display/push {url}
    API->>Chromium: SSH: update .xinitrc
    API->>Chromium: Reload browser
    Chromium->>DisplayHTML: Load display.html
    DisplayHTML->>API: GET /peppy/last-profile
    API-->>DisplayHTML: Read from peppy-last-push.json
    DisplayHTML->>DisplayHTML: Parse displayMode, skin, theme
    DisplayHTML->>PeppyUI: Redirect to peppy.html with params
```

**Push Button Handler:** At [peppy.html:2094-2154](), the push button:
1. Builds full URL with query params for skin, theme, size
2. Posts to `/peppy/last-profile` to persist profile
3. Calls `/config/moode/display/push` to update moOde's `.xinitrc`
4. Triggers browser reload on moOde's display

**Display Router Logic:** The `display.html` router at [display.html:14-56]() fetches the last profile and routes to the appropriate display mode:
- `mode: 'peppy'` → `peppy.html?kiosk=1&skin=...&theme=...`
- `mode: 'player'` → `player-render.html?kiosk=1&size=...`
- `mode: 'moode'` → `http://moode.local/index.php`
- `mode: 'index'` → `index.html?kiosk=1`

**Sources:** [peppy.html:2094-2154](), [display.html:14-56](), [src/routes/config.runtime-admin.routes.mjs:209-231]()

---

## Query Parameter Loading

Peppy supports loading configurations via URL query parameters for direct initialization without relying on localStorage.

### Supported Parameters

| Parameter | Type | Example | Effect |
|-----------|------|---------|--------|
| `skin` | string | `?skin=blue-1280` | Load specific skin |
| `theme` | string | `?theme=warm-parchment` | Load specific theme |
| `size` | string | `?size=1024x320` | Set screen profile |
| `kiosk` | boolean | `?kiosk=1` | Hide configuration UI |
| `display` | boolean | `?display=1` | Alias for kiosk mode |

**Query Parameter Processing:** At [peppy.html:409-472](), the script parses query params and overrides localStorage defaults:

```javascript
const qp = new URLSearchParams(location.search);
const kioskMode = (qp.get('kiosk') === '1' || qp.get('display') === '1');
const hasSkinParam = qp.has('skin');
const hasThemeParam = qp.has('theme');
const hasSizeParam = qp.has('size');
```

**Kiosk Mode:** When `?kiosk=1` or `?display=1` is present:
- Configuration UI is hidden (setup card, skin operations)
- Display enters full-screen presentation mode
- Only playback state is shown

This is the mode used when Peppy is pushed to moOde's physical display.

**Sources:** [peppy.html:409-472](), [peppy.html:463-469]()

# Responsive Design




## Purpose and Scope

This page documents the responsive design system used across now-playing UIs to adapt to different screen sizes, orientations, and device types. The system employs multiple strategies: JavaScript-based phone-ui mode detection, CSS size profiles for embedded displays, Waveshare landscape strip optimizations, and grid-based mobile layouts.

For theme customization and visual styling, see [Theme System](#7.1). For Peppy-specific responsive features, see [Peppy Customization](#7.2).

---

## Phone-UI Mode Detection

The system uses JavaScript to dynamically detect when a mobile/portrait layout is appropriate, applying a `phone-ui` class to `<body>` that triggers responsive CSS rules.

### Detection Algorithm

```mermaid
flowchart TD
    Start["computePhoneUI()"]
    Start --> LockCheck{"window.__PLAYER_RENDER_LOCK_DESKTOP__"}
    LockCheck -->|true| ReturnFalse["return false"]
    LockCheck -->|false| GetViewport["Get viewport dimensions<br/>w, h, aspect"]
    GetViewport --> MobileEnv{"isMobileEnv()"}
    
    MobileEnv -->|true| MobileGeometry["Check geometry:<br/>portrait, narrow, short"]
    MobileGeometry --> MobileDecision{"portrait || narrow ||<br/>short || touchish"}
    MobileDecision -->|true| ReturnTrue["return true<br/>(enable phone-ui)"]
    MobileDecision -->|false| ReturnFalse
    
    MobileEnv -->|false| DesktopCheck["Desktop/laptop path"]
    DesktopCheck --> LandscapeStrip{"Landscape strip?<br/>(1100+ x <=430, aspect>=2.4)"}
    LandscapeStrip -->|true| ReturnFalse
    LandscapeStrip -->|false| UltraWide{"ultraWideKiosk ||<br/>h <= 420"}
    UltraWide -->|true| ReturnTrue
    UltraWide -->|false| ReturnFalse
```

**Sources:** [scripts/index-ui.js:686-738]()

### Mobile Environment Detection

The `isMobileEnv()` function checks for mobile devices using modern browser APIs:

| Detection Method | Priority | API |
|-----------------|----------|-----|
| User Agent Data | High | `navigator.userAgentData?.mobile` |
| UA String Sniff | Fallback | `/Android\|iPhone\|iPad\|iPod\|Mobile/i.test(ua)` |

**Sources:** [scripts/index-ui.js:687-695]()

### Geometry Buckets

The detection logic categorizes viewports into geometry buckets:

| Bucket | Condition | Purpose |
|--------|-----------|---------|
| `short` | `h <= 560` | Phones, small tablets, short viewports |
| `portrait` | `aspect <= 0.85` | Portrait orientation |
| `narrow` | `w <= 900` | Narrow screens |
| `landscapeStrip` | `w >= 1100 && h <= 430 && aspect >= 2.4` | Waveshare 1280x400 displays |
| `ultraWideKiosk` | `aspect >= 3.0 && h <= 650` | Legacy kiosk displays |

**Sources:** [scripts/index-ui.js:712-720]()

### Scheduling and Application

Detection runs on viewport changes and is coalesced via `requestAnimationFrame`:

```mermaid
sequenceDiagram
    participant Event as "resize/orientationchange/visualViewport"
    participant Schedule as "schedulePhoneUIUpdate()"
    participant RAF as "requestAnimationFrame"
    participant Apply as "applyPhoneUIClass()"
    participant Body as "document.body"
    
    Event->>Schedule: viewport change
    Schedule->>RAF: queue update
    Note over Schedule,RAF: Coalesced if already queued
    RAF->>Apply: computePhoneUI()
    Apply->>Body: classList.toggle('phone-ui', ...)
    Apply->>Apply: updatePhoneArtBottomVar()
    Apply->>Apply: fitPersonnelForWaveshare()
```

**Sources:** [scripts/index-ui.js:753-762](), [scripts/index-ui.js:740-749]()

### Key Detection Functions

| Function | Purpose | Location |
|----------|---------|----------|
| `isMobileEnv()` | Detect mobile browsers via UA/UAData | [scripts/index-ui.js:687-695]() |
| `computePhoneUI()` | Main detection algorithm | [scripts/index-ui.js:697-738]() |
| `applyPhoneUIClass()` | Apply class to body | [scripts/index-ui.js:740-749]() |
| `schedulePhoneUIUpdate()` | Coalesce updates via RAF | [scripts/index-ui.js:753-762]() |

---

## Size Profiles (player-render)

For embedded preview contexts (e.g., in app.html iframes), the system supports fixed-size profiles via query parameter `?size=WxH`. This enables deterministic layouts for specific display resolutions.

### Supported Profiles

| Profile | Query String | Use Case | Grid Layout |
|---------|--------------|----------|-------------|
| 800x480 | `?size=800x480` | Small kiosk displays | 360px art + 1fr text |
| 1024x600 | `?size=1024x600` | Medium kiosk displays | 470px art + 1fr text |
| 480x320 | `?size=480x320` | Tiny embedded previews | 220px art + 1fr text |
| 320x240 | `?size=320x240` | Minimal embedded previews | 146px art + 1fr text |

**Sources:** [player-render.html:53-100](), [player-render.html:556-561]()

### Layout Strategy

Size profiles use CSS Grid with two columns (fixed art + flexible text):

```mermaid
graph LR
    Content["#content<br/>(grid container)"]
    Art["Album Art<br/>(fixed width)"]
    Text["Text Column<br/>(1fr flexible)"]
    
    Content --> Art
    Content --> Text
    
    style Content fill:#1a1a2e
    style Art fill:#16213e
    style Text fill:#0f3460
```

Example for 800x480 profile:
- Grid: `grid-template-columns: 360px 1fr`
- Album art: `344px × 344px` (with padding)
- Gap: `14px`
- Padding: `8px`

**Sources:** [player-render.html:53-64]()

### Size-Specific Overrides

Each profile overrides typography, spacing, and positioning:

```css
/* 800x480 example */
body.player-size-800x480 #artist-name { font-size: 40px; line-height: 1.04; }
body.player-size-800x480 #track-title { font-size: 34px; line-height: 1.06; }
body.player-size-800x480 #album-text { font-size: 24px; }
body.player-size-800x480 #personnel-info { font-size: 14px; line-height: 1.2; }
```

**Sources:** [player-render.html:124-128]()

### Transport Controls Positioning

Phone controls are positioned over the album art in size profiles:

| Profile | Controls Position | Button Size |
|---------|------------------|-------------|
| 800x480 | `left: 180px; top: 376px` | 42px (50px big) |
| 1024x600 | `left: 236px; top: 489px` | 42px (50px big) |
| 480x320 | `left: 110px; top: 236px` | 28px (34px big) |
| 320x240 | Spread across width | 30px (36px big) |

**Sources:** [player-render.html:258-345]()

### Progress Bar Placement

Progress bars are fixed to the bottom-left, overlaying the album art:

```css
body.player-size-800x480 #progress-bar-wrapper {
  position: fixed !important;
  left: 8px !important;
  width: 344px !important;
  bottom: 8px !important;
  height: 9px;
  z-index: 9998 !important;
}
```

**Sources:** [player-render.html:203-212]()

---

## Viewport Centering and CSS Variables

The phone-ui mode uses CSS custom properties to maintain responsive positioning as viewport dimensions change.

### Critical Variables

```mermaid
graph TD
    Root[":root CSS Variables"]
    
    Root --> ArtSize["--artSize<br/>min(92vw, 44vh)"]
    Root --> ArtBottom["--artBottom<br/>Dynamic (JS)"]
    Root --> ControlsH["--controlsH: 88px"]
    Root --> NextUpH["--nextUpH: 34px"]
    Root --> BottomGap["--bottomGap: 45px"]
    
    ArtSize --> Progress["Progress bar width"]
    ArtBottom --> ProgressTop["Progress bar top position"]
    ControlsH --> ContentPadding["Content padding-bottom"]
    NextUpH --> ContentPadding
    BottomGap --> ContentPadding
```

**Sources:** [styles/index1080.css:545-565]()

### Dynamic --artBottom Calculation

JavaScript computes the album art wrapper's bottom edge in viewport coordinates and stores it in a CSS variable:

```javascript
function updatePhoneArtBottomVar() {
  const art = document.getElementById('album-art-wrapper');
  if (!art) return;
  const rect = art.getBoundingClientRect();
  document.documentElement.style.setProperty('--artBottom', `${Math.round(rect.bottom)}px`);
}
```

This enables the progress bar to position itself relative to the art:

```css
body.phone-ui #progress-bar-wrapper {
  top: calc(var(--artBottom, 0px) + var(--gapUnderArt)) !important;
}
```

**Sources:** [scripts/index-ui.js:154-161](), [styles/index1080.css:696]()

### Content Padding Calculation

Phone-ui mode calculates bottom padding to ensure content doesn't sit under controls:

```css
body.phone-ui #content {
  padding-bottom: calc(
    env(safe-area-inset-bottom, 0px) +
    var(--controlsH) +
    var(--bottomGap) +
    var(--nextUpH) +
    12px
  ) !important;
}
```

This creates a safe zone for:
1. System safe area insets (iOS notch)
2. Transport controls (88px)
3. Gap spacing (45px)
4. Next-up footer (34px)
5. Additional buffer (12px)

**Sources:** [styles/index1080.css:630-637]()

---

## Waveshare Landscape Strip Layout

For Waveshare 1280x400 displays (and similar ultrawide kiosks), the system applies a specialized horizontal layout via media query.

### Detection Query

```css
@media (orientation: landscape) 
   and (min-width: 1180px) 
   and (max-width: 1400px) 
   and (max-height: 430px) {
  /* Waveshare-specific rules */
}
```

**Sources:** [styles/index1080.css:868]()

### Layout Adjustments

```mermaid
graph TB
    Strip["Waveshare 1280x400 Layout"]
    
    Strip --> Art["Album Art<br/>Centered vertically<br/>margin-bottom: 0"]
    Strip --> Text["Text Column<br/>margin-top: 50px<br/>padding-right: 300px"]
    Strip --> Controls["#phone-controls<br/>Top-right corner<br/>(opacity .22, awake: 1)"]
    Strip --> Progress["Progress Bar<br/>Bottom lane<br/>(left: art + gap, right: 410px)"]
    Strip --> NextUp["Next Up<br/>Bottom-right<br/>(max-width: 320px)"]
    
    style Strip fill:#1a1a2e
    style Art fill:#16213e
    style Text fill:#0f3460
    style Controls fill:#533483
    style Progress fill:#0e4c92
    style NextUp fill:#2d4a3e
```

**Sources:** [styles/index1080.css:868-1046]()

### Typography Scaling

Waveshare layout uses larger font sizes optimized for viewing distance:

| Element | Font Size Formula | Example (700px art) |
|---------|-------------------|---------------------|
| Artist | `clamp(37px, --artSize * 0.107, 78px)` | ~75px |
| Title | `clamp(32px, --artSize * 0.090, 67px)` | ~63px |
| Stars | `clamp(29px, --artSize * 0.084, 59px)` | ~59px |
| Album | `clamp(25px, --artSize * 0.076, 55px)` | ~53px |
| File Info | `clamp(20px, --artSize * 0.056, 40px)` | ~39px |

**Sources:** [styles/index1080.css:893-922]()

### Transport Controls Visibility

Controls start with low opacity and become fully visible on interaction:

```css
body:not(.phone-ui) #phone-controls {
  opacity: .22;
  transition: opacity .22s ease;
}

body:not(.phone-ui) #phone-controls.controls-awake {
  opacity: 1;
  background: rgba(8, 12, 20, 0.45) !important;
  border-color: rgba(255,255,255,0.16);
}
```

The `controls-awake` class is added by JavaScript on user interaction (mouse movement, playback changes).

**Sources:** [styles/index1080.css:961-969]()

### Personnel Hotspot

The personnel info button is shown in Waveshare layout (same as phone-ui):

```css
body:not(.phone-ui) #art-info-hotspot {
  display: flex;
}
```

This enables access to detailed metadata on space-constrained displays.

**Sources:** [styles/index1080.css:929-931]()

### Personnel Sizing Adaptation

For Waveshare displays, personnel text is dynamically shrunk to fit:

```javascript
function fitPersonnelForWaveshare() {
  const el = document.getElementById('personnel-info');
  if (!el) return;
  if (!isWaveshareStripLayout()) {
    el.style.removeProperty('font-size');
    return;
  }
  
  const maxPx = 22;
  const minPx = 12;
  let size = maxPx;
  el.style.fontSize = `${size}px`;
  
  // Shrink until content fits
  while (size > minPx && el.scrollHeight > el.clientHeight + 1) {
    size -= 1;
    el.style.fontSize = `${size}px`;
  }
}
```

**Sources:** [scripts/index-ui.js:772-790]()

---

## Controller Grid Layout

The mobile controller (controller-now-playing-grid.html) uses CSS Grid with named areas to create an in-flow, scrollable layout that avoids fixed positioning issues with mobile browser chrome.

### Grid Template

```mermaid
graph TB
    Content["#content (Grid Container)"]
    
    Content --> Back["back<br/>(back button)"]
    Content --> Art["art<br/>(album-art-wrapper)"]
    Content --> Progress["progress<br/>(progress-bar-wrapper)"]
    Content --> Artist["artist<br/>(artist-name)"]
    Content --> Title["title<br/>(titleLine)"]
    Content --> Stars["stars<br/>(ratingRow)"]
    Content --> Album["album<br/>(album-link)"]
    Content --> File["file<br/>(file-info)"]
    Content --> Controls["controls<br/>(phone-controls)"]
    Content --> NextUp["nextup<br/>(next-up)"]
    
    style Content fill:#1a1a2e
```

Grid definition:

```css
body.phone-ui #content {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  grid-template-areas:
    "back"
    "art"
    "progress"
    "artist"
    "title"
    "stars"
    "album"
    "file"
    "controls"
    "nextup";
  grid-auto-rows: auto;
  row-gap: 10px;
  align-content: start;
}
```

**Sources:** [controller-now-playing-grid.html:75-97]()

### Advantages of Grid Layout

| Aspect | Fixed Positioning | Grid Layout (controller) |
|--------|------------------|--------------------------|
| Safari Chrome | Requires `--artBottom` workarounds | Naturally flows below toolbar |
| Scrolling | Can clip content | Scrolls entire layout |
| Safe Areas | Manual calculation needed | `env(safe-area-inset-*)` just works |
| Viewport Resize | Requires JS recalculation | CSS Grid reflows automatically |

**Sources:** [controller-now-playing-grid.html:74-112]()

### Text Column Contents Decomposition

The `.text-column` div uses `display: contents` to hoist its children into the grid:

```css
body.phone-ui .text-column {
  display: contents;
}
```

This allows individual text elements to occupy their own grid cells while maintaining semantic HTML structure.

**Sources:** [controller-now-playing-grid.html:104]()

### Album Link Tap Handling

The controller distinguishes between local album modal and external Apple Music links:

```mermaid
stateDiagram-v2
    [*] --> SyncState: updateUI()
    SyncState --> RadioCheck: Check isRadio/isStream
    RadioCheck --> External: Radio/Stream
    RadioCheck --> LocalCheck: Local track
    LocalCheck --> External: Has Apple Music URL
    LocalCheck --> Local: No external URL
    
    External --> ExternalClick: albumLink.dataset.npTapMode = 'external'
    Local --> LocalClick: albumLink.dataset.npTapMode = 'local'
    
    ExternalClick --> AppleMusic: location.href = URL
    LocalClick --> ModalOpen: Open album modal
```

**Sources:** [controller-now-playing-grid.html:688-714]()

### Safe Area Handling

Grid layout integrates system safe areas:

```css
@media (display-mode: standalone) {
  body.phone-ui #album-art-wrapper {
    margin-top: calc(env(safe-area-inset-top, 0px) + 22px) !important;
  }
}
```

This ensures content doesn't sit under the iOS notch or other system UI when running as a web app.

**Sources:** [controller-now-playing-grid.html:100-102]()

---

## Responsive Component Patterns

### Next-Up Marquee

On phone-ui, the next-up text uses infinite marquee scrolling for long track names:

```css
body.phone-ui #next-up-text.marquee .marquee-track {
  animation: nextup-marquee var(--marqueeDur) linear infinite;
}

@keyframes nextup-marquee {
  0%   { transform: translate3d(0,0,0); }
  100% { transform: translate3d(-50%,0,0); }
}
```

The marquee duplicates content in two `.marquee-copy` spans, translating by -50% to create a seamless loop.

**Sources:** [styles/index1080.css:606-613]()

### Transport Control Sizing

Phone controls use viewport-relative sizing with safety clamps:

```css
body.phone-ui {
  --controlsRowW: calc(100vw - (var(--padSide) * 2));
  --ctlScaleW: clamp(1, calc(var(--controlsRowW) / 390px), 1.25);
  
  --ctl: calc(52px * var(--ctlScaleW));
  --ctlBig: calc(64px * var(--ctlScaleW));
  
  --ctlMax: calc(var(--controlsH) - 12px);
  --ctlBigMax: calc(var(--controlsH) - 4px);
  
  --ctlFinal: min(var(--ctl), var(--ctlMax));
  --ctlBigFinal: min(var(--ctlBig), var(--ctlBigMax));
}
```

This creates buttons that scale with viewport width (based on 390px reference) but never exceed row height.

**Sources:** [styles/index1080.css:755-772]()

### Progress Bar Width

Phone-ui progress bar width is calculated to match album art minus border radius:

```css
body.phone-ui #progress-bar-wrapper {
  width: calc(var(--artSize) - (var(--artRadius) * 2)) !important;
}
```

This creates a visual alignment where the bar sits snugly below the art corners.

**Sources:** [styles/index1080.css:690]()

---

## Key Files and Entities

| File | Primary Responsibility |
|------|------------------------|
| [scripts/index-ui.js:686-790]() | Phone-UI detection and scheduling |
| [styles/index1080.css:545-863]() | Phone-UI CSS rules and variables |
| [styles/index1080.css:868-1046]() | Waveshare landscape strip layout |
| [player-render.html:53-389]() | Size profile overrides (800x480, 1024x600, etc.) |
| [controller-now-playing-grid.html:75-112]() | Grid-based controller layout |

### Detection Functions

| Function | File | Lines | Purpose |
|----------|------|-------|---------|
| `isMobileEnv()` | scripts/index-ui.js | 687-695 | Detect mobile browsers |
| `computePhoneUI()` | scripts/index-ui.js | 697-738 | Main detection algorithm |
| `applyPhoneUIClass()` | scripts/index-ui.js | 740-749 | Toggle phone-ui class |
| `schedulePhoneUIUpdate()` | scripts/index-ui.js | 753-762 | Coalesce viewport updates |
| `updatePhoneArtBottomVar()` | scripts/index-ui.js | 154-161 | Calculate --artBottom |
| `fitPersonnelForWaveshare()` | scripts/index-ui.js | 772-790 | Shrink personnel text to fit |
| `isWaveshareStripLayout()` | scripts/index-ui.js | 764-770 | Detect Waveshare displays |

### CSS Variables

| Variable | Scope | Purpose |
|----------|-------|---------|
| `--artSize` | phone-ui | Album art dimensions (responsive) |
| `--artBottom` | phone-ui | Album art bottom edge (dynamic JS) |
| `--controlsH` | phone-ui | Transport controls height |
| `--nextUpH` | phone-ui | Next-up footer height |
| `--bottomGap` | phone-ui | Spacing between controls and next-up |
| `--ctl` / `--ctlBig` | phone-ui | Button sizes (viewport-scaled) |
| `--ctlIcon` / `--ctlIconBig` | phone-ui | Icon sizes within buttons |

**Sources:** [styles/index1080.css:545-565](), [styles/index1080.css:755-772]()

# Backend API




The backend API is the core server-side component of the now-playing system, providing RESTful endpoints for all UI clients and external integrations. It runs as an Express.js application on port 3101, handling real-time playback state, MPD communication, art processing, podcast management, and YouTube proxying.

**Scope**: This page covers the overall backend architecture, design patterns, and request flow. For detailed documentation on specific subsystems, see:
- API route organization and authentication patterns → [API Architecture](#8.1)
- MPD communication and sticker operations → [MPD Integration](#8.2)  
- Album art caching and image processing → [Art Caching System](#8.3)
- RSS feeds and episode downloads → [Podcast Backend](#8.4)
- Complete endpoint reference → [API Endpoints Reference](#8.5)

---

## Express Server Foundation

The backend initializes as a standard Express.js application with CORS support and JSON body parsing configured for large payloads (50MB limit) to handle playlist operations and base64-encoded data transfers.

**Server Initialization**

```mermaid
graph TB
    Entry["moode-nowplaying-api.mjs<br/>Main Entry Point"]
    ExpressApp["Express Application<br/>Port 3101"]
    Middleware["Middleware Stack"]
    Routes["Route Registration"]
    Listen["Server Listen"]
    
    Entry --> ExpressApp
    ExpressApp --> Middleware
    Middleware --> Routes
    Routes --> Listen
    
    Middleware --> CORS["cors()"]
    Middleware --> JSON["express.json()<br/>limit: 50mb"]
    
    Routes --> CoreRoutes["Core Routes<br/>/now-playing<br/>/next-up<br/>/track"]
    Routes --> RatingRoutes["registerRatingRoutes()"]
    Routes --> QueueRoutes["registerQueueRoutes()"]
    Routes --> ArtRoutes["registerArtRoutes()"]
    Routes --> ConfigRoutes["registerAllConfigRoutes()"]
    Routes --> PodcastRoutes["Podcast Routes<br/>4 registration functions"]
    Routes --> PeppyRoute["PUT /peppy/vumeter<br/>GET /peppy/vumeter"]
    
    style ExpressApp fill:#e74c3c
    style Routes fill:#3498db
```

**Sources**: [moode-nowplaying-api.mjs:417-420]()

The application uses a modular route registration pattern where specialized route handlers are imported from the `src/routes/` directory and registered with dependency injection to share core services like `requireTrackKey`, `getRatingForFile`, and `setRatingForFile`.

**Route Registration Pattern**

```mermaid
graph LR
    Main["moode-nowplaying-api.mjs"]
    
    Main --> RegRating["registerRatingRoutes<br/>(app, deps)"]
    Main --> RegQueue["registerQueueRoutes<br/>(app, deps)"]
    Main --> RegArt["registerArtRoutes<br/>(app, deps)"]
    Main --> RegConfig["registerAllConfigRoutes<br/>(app, deps)"]
    Main --> RegPodSub["registerPodcastSubscriptionRoutes<br/>(app, deps)"]
    Main --> RegPodRef["registerPodcastRefreshRoutes<br/>(app, deps)"]
    Main --> RegPodEp["registerPodcastEpisodeRoutes<br/>(app, deps)"]
    Main --> RegPodDl["registerPodcastDownloadRoutes<br/>(app, deps)"]
    
    Deps["deps = {<br/>  requireTrackKey,<br/>  getRatingForFile,<br/>  setRatingForFile,<br/>  ... shared services<br/>}"]
    
    Main --> Deps
    Deps --> RegRating
    Deps --> RegQueue
    Deps --> RegConfig
    
    style Main fill:#e74c3c
    style Deps fill:#f39c12
```

**Sources**: [moode-nowplaying-api.mjs:212-220]()

---

## Authentication & Request Validation

All API endpoints except public art serving routes require authentication via the `TRACK_KEY` mechanism. This key can be provided either as a query parameter `?k=<key>` or as a custom header `X-Track-Key`.

| Authentication Method | Implementation | Usage |
|----------------------|----------------|-------|
| **Query Parameter** | `?k=<TRACK_KEY>` | Browser-based clients, art URLs |
| **Custom Header** | `X-Track-Key: <TRACK_KEY>` | AJAX requests, programmatic access |
| **Validation** | `requireTrackKey(req, res)` | Returns `true` if valid, sends 403 if invalid |

The `requireTrackKey` function provides a consistent authentication check across all protected routes:

**Sources**: [moode-nowplaying-api.mjs:2046-2054]()

When `TRACK_KEY` is not configured (empty or undefined), authentication is bypassed and all endpoints are publicly accessible. This is typical for development environments but should be avoided in production.

---

## Core Service Architecture

The backend orchestrates four primary service modules, each handling a distinct domain of functionality. These services are implemented as collections of functions rather than classes, following a functional programming style.

**Service Module Diagram**

```mermaid
graph TB
    subgraph "MPD Service"
        MPDFuncs["mpdQueryRaw()<br/>mpdEscapeValue()<br/>parseMpdKeyVals()<br/>mpdGetStatus()"]
        MPDStickers["Sticker Operations<br/>mpdStickerGetSong()<br/>mpdStickerSetSong()<br/>mpdStickerDeleteSong()"]
        MPDCmd["Command Wrappers<br/>mpdPlay()<br/>mpdPause()<br/>mpdStop()"]
    end
    
    subgraph "Podcast Service"
        PodRSS["fetchPodcastRSS()<br/>RSS parsing via XMLParser"]
        PodDL["downloadLatestForRss()<br/>downloadWithFetch()"]
        PodIndex["rebuildPodcastLocalIndex()<br/>writePodcastUrlMap()"]
        PodM3U["buildLocalPlaylistForRss()<br/>podcast_playlist.sh"]
    end
    
    subgraph "YouTube Service"
        YTResolve["resolveYouTubeAudio()<br/>yt-dlp integration"]
        YTSearch["searchYouTube()<br/>listYouTubePlaylist()"]
        YTProxy["YouTube Proxy Workers<br/>youtubeProxyWorkers Map"]
        YTHints["YouTube Hints Cache<br/>youtubeQueueHints Map"]
    end
    
    subgraph "Art Service"
        ArtCache["Art Cache Management<br/>artPath640ForKey()<br/>artPathBgForKey()"]
        ArtProc["Image Processing<br/>sharp resize to 640x640<br/>background blur generation"]
        ArtKey["Key Generation<br/>artKeyToSafeId()<br/>SHA-1 hashing"]
    end
    
    API["Express API Endpoints"] --> MPDFuncs
    API --> PodRSS
    API --> YTResolve
    API --> ArtCache
    
    style MPDFuncs fill:#3498db
    style PodRSS fill:#2ecc71
    style YTResolve fill:#e74c3c
    style ArtCache fill:#9b59b6
```

**Sources**: [moode-nowplaying-api.mjs:207-211]() for MPD service imports, [moode-nowplaying-api.mjs:222-326]() for podcast operations, [moode-nowplaying-api.mjs:2068-2203]() for YouTube service, [moode-nowplaying-api.mjs:374-385]() for art service functions

### Service Communication Patterns

Services communicate with external systems using distinct patterns:

| Service | External System | Communication Method | Key Functions |
|---------|----------------|---------------------|---------------|
| **MPD** | Music Player Daemon | Raw TCP socket (`mpdQueryRaw`) | Port 6600, text protocol |
| **Podcast** | RSS feeds | HTTP fetch + XML parsing | `XMLParser` from `fast-xml-parser` |
| **YouTube** | yt-dlp CLI | Child process spawn | `execFileP('yt-dlp', ...)` |
| **Art** | Various (iTunes, moOde) | HTTP agents with LAN routing | `agentForUrl()` for LAN vs WAN |

**Sources**: [moode-nowplaying-api.mjs:495-512]() for agent routing, [moode-nowplaying-api.mjs:1312-1371]() for podcast RSS parsing

---

## Multi-Tier Caching Strategy

The backend employs a sophisticated multi-tier caching architecture to minimize expensive operations like MPD sticker queries, external API calls, and image processing. Each cache has different characteristics optimized for its use case.

**Caching Layers Diagram**

```mermaid
graph TB
    subgraph "In-Memory Caches (Volatile)"
        RatingCache["ratingCache<br/>Map<string, RatingCacheEntry><br/>TTL: 2500ms"]
        YTResolveCache["ytResolveCache<br/>Map<string, YTResolveEntry><br/>TTL: 45 minutes"]
        YTQueueHints["youtubeQueueHints<br/>Map<string, YTHintEntry><br/>Max 300 entries"]
        YTProxyHints["youtubeProxyHints<br/>Map<string, ProxyHintEntry>"]
        PodcastCache["_podcastCache<br/>{loadedAt, maps}<br/>TTL: 60 seconds"]
        RadioMeta["radioMetaByStation<br/>Map<string, StationMeta><br/>TTL: 5 minutes"]
    end
    
    subgraph "Disk Caches (Persistent)"
        ArtCacheDir["ART_CACHE_DIR/<br/>SHA-1 keyed JPEGs<br/>_640.jpg, _bg_640_blur.jpg"]
        PodcastMapDir["PODCAST_MAP_DIR/<br/>pod-*.json<br/>itemsByUrl lookup tables"]
        YTHintsFile["youtube-hints.json<br/>Persisted queue hints<br/>Top 500 entries"]
        AnimArtCache["animated-art-cache.json<br/>H264 video metadata"]
        H264Store["animated-art-h264/<br/>Transcoded video files"]
    end
    
    API["API Endpoints"] --> RatingCache
    API --> YTResolveCache
    API --> ArtCacheDir
    API --> PodcastMapDir
    
    RatingCache --> MPDStickers["MPD Sticker DB<br/>(when cache miss)"]
    YTResolveCache --> YTdlp["yt-dlp process<br/>(when cache miss)"]
    ArtCacheDir --> SharpProc["sharp image processing<br/>(when cache miss)"]
    
    YTQueueHints -.->|"Periodic save (250ms debounce)"| YTHintsFile
    
    style RatingCache fill:#f39c12
    style ArtCacheDir fill:#9b59b6
    style YTResolveCache fill:#e74c3c
    style PodcastMapDir fill:#2ecc71
```

**Sources**: [moode-nowplaying-api.mjs:2068-2069]() for ytResolveCache, [moode-nowplaying-api.mjs:522-523]() for _podcastCache, [moode-nowplaying-api.mjs:526-552]() for YouTube hints system, [moode-nowplaying-api.mjs:379-385]() for art cache paths

### Cache Invalidation & Lifecycle

Different caches use different invalidation strategies based on their data volatility:

- **Rating Cache**: 2.5-second TTL ensures recent changes are visible while reducing MPD sticker query load
- **YouTube Resolve Cache**: 45-minute TTL accommodates YouTube's stream URL expiration policies
- **Podcast Maps**: 60-second TTL balances freshness with filesystem read overhead
- **Art Cache**: No TTL (persists indefinitely); uses SHA-1 content addressing for immutability
- **YouTube Hints**: Persists to disk with 250ms debounce to survive server restarts

**Sources**: Cache TTL constants defined throughout [moode-nowplaying-api.mjs:41-49]() for radio metadata, [moode-nowplaying-api.mjs:522-523]() for podcast cache, [moode-nowplaying-api.mjs:2068-2069]() for YouTube resolve cache

---

## Request/Response Flow

A typical API request flows through authentication, caching layers, service invocation, and response formatting. The following sequence illustrates a `/now-playing` request, which is the most frequently polled endpoint (every 2 seconds from all connected clients).

**Now-Playing Request Sequence**

```mermaid
sequenceDiagram
    participant Client as "UI Client<br/>(2s poll)"
    participant Auth as "requireTrackKey()"
    participant Cache as "ratingCache<br/>Map"
    participant MPD as "MPD Service<br/>mpdQueryRaw()"
    participant Podcast as "enrichPodcastNowPlaying()"
    participant Radio as "applyRadioMetadataHoldback()"
    
    Client->>Auth: GET /now-playing?k=<trackKey>
    Auth->>Auth: Validate TRACK_KEY
    alt Invalid key
        Auth-->>Client: 403 Forbidden
    end
    
    Auth->>MPD: fetchJson('/command/?cmd=status')
    MPD-->>Auth: {state, elapsed, duration, ...}
    
    Auth->>MPD: fetchJson('/command/?cmd=currentsong')
    MPD-->>Auth: {file, artist, title, album, ...}
    
    Auth->>Cache: Check rating for file
    alt Cache hit (< 2.5s old)
        Cache-->>Auth: Cached rating value
    else Cache miss
        Cache->>MPD: mpdQueryRaw('sticker get song ...')
        MPD-->>Cache: Rating sticker value
        Cache-->>Auth: Fresh rating (stored in cache)
    end
    
    alt File is podcast
        Auth->>Podcast: enrichPodcastNowPlaying(payload)
        Podcast->>Podcast: Load podcast maps
        Podcast->>Podcast: Match by URL canonicalization
        Podcast-->>Auth: Enhanced metadata
    end
    
    alt File is radio stream
        Auth->>Radio: applyRadioMetadataHoldback()
        Radio->>Radio: Check holdback state
        alt Metadata stable for 1.5-6s
            Radio-->>Auth: Promoted metadata
        else Still pending
            Radio-->>Auth: Previously stable metadata
        end
    end
    
    Auth-->>Client: JSON {file, artist, title, rating, ...}
```

**Sources**: [moode-nowplaying-api.mjs:71-158]() for radio metadata holdback, [moode-nowplaying-api.mjs:654-739]() for podcast enrichment

### Error Handling Patterns

The API uses consistent error handling across all routes:

1. **Try-catch wrappers**: All route handlers wrap logic in try-catch blocks
2. **JSON error responses**: Errors return `{ok: false, error: "message"}` structure
3. **HTTP status codes**: 400 for validation errors, 403 for auth failures, 500 for server errors
4. **Partial failure tolerance**: Services continue with degraded functionality when optional features fail

**Sources**: Error handling pattern visible in [src/routes/config.diagnostics.routes.mjs:242-249]() (representative example showing standard try-catch-json pattern used throughout)

---

## Storage & Persistence

The backend maintains several persistent data stores on the filesystem, organized by function and access pattern.

**Storage Layout**

| Path | Type | Purpose | Update Frequency |
|------|------|---------|------------------|
| `ART_CACHE_DIR/` | Binary (JPEG) | Processed album art (640x640, blurred backgrounds) | On demand, persists indefinitely |
| `PODCAST_MAP_DIR/` | JSON | Episode metadata lookup tables (`pod-*.json`) | Per RSS refresh (manual/scheduled) |
| `data/youtube-hints.json` | JSON | YouTube stream metadata for queue reconstruction | Every 250ms (debounced writes) |
| `data/animated-art-cache.json` | JSON | Motion art discovery results | On successful API query |
| `data/animated-art-h264/` | Binary (MP4) | Transcoded motion videos | On successful download + transcode |
| `config/now-playing.config.json` | JSON | Runtime configuration | Admin UI writes |
| `data/radio-queue-map.json` | JSON | Recent radio station metadata | Queue updates |

**Sources**: [moode-nowplaying-api.mjs:197-205]() for path constants, [moode-nowplaying-api.mjs:520]() for podcast map directory, [moode-nowplaying-api.mjs:529]() for YouTube hints path

### File I/O Patterns

The backend uses atomic write patterns for critical files to prevent corruption during concurrent access or server crashes:

**Atomic Write Implementation**

```mermaid
graph LR
    Data["Data to write<br/>(JSON/Binary)"]
    Tmp["Temporary file<br/>.tmpfile.pid.timestamp.hex.tmp"]
    Dest["Destination path<br/>final.json"]
    
    Data --> Write["fs.writeFile(tmp, data)"]
    Write --> Sync["fh.sync()<br/>(fsync file)"]
    Sync --> DirSync["fh.sync(dir)<br/>(fsync directory)"]
    DirSync --> Rename["fs.rename(tmp, dest)<br/>(atomic replace)"]
    
    Rename --> Dest
    
    style Write fill:#3498db
    style Rename fill:#2ecc71
```

**Sources**: [moode-nowplaying-api.mjs:1596-1629]() for `writeFileAtomic()` implementation

---

## Configuration & Environment

The backend loads configuration from multiple sources with a defined precedence order:

1. **Environment variables** (highest priority)
2. **now-playing.config.json** (runtime configuration)
3. **Hard-coded defaults** (fallback values)

**Key Environment Variables**

| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | `3101` | API server listen port |
| `MPD_HOST` | `10.0.0.254` | MPD server address |
| `MPD_PORT` | `6600` | MPD server port |
| `MOODE_SSH_HOST` | (from MPD_HOST) | SSH target for moOde commands |
| `MOODE_SSH_USER` | `moode` | SSH username |
| `TRACK_KEY` | (empty) | API authentication key |
| `ENABLE_ALEXA` | `1` | Enable Alexa integration |
| `TRANSCODE_TRACKS` | `0` | Enable audio transcoding |

**Sources**: Configuration loading from [src/config.mjs]() (imported in [moode-nowplaying-api.mjs:196-205]()), environment variable checks throughout main API file

---

## Performance Characteristics

The backend is optimized for low-latency responses to support 2-second polling from multiple concurrent clients:

- **Rating queries**: < 5ms (cache hit), < 50ms (cache miss with MPD sticker query)
- **Now-playing**: < 100ms typical (includes MPD status + currentsong + rating lookup)
- **Art serving**: < 10ms (cache hit), < 500ms (cache miss with sharp processing)
- **YouTube resolve**: < 2s (yt-dlp execution), 45-minute cache prevents frequent delays
- **Podcast RSS fetch**: < 3s typically, 60-second cache minimizes load

These targets are achieved through the multi-tier caching strategy, connection pooling (keepAlive HTTP agents), and local filesystem caching of processed assets.

**Sources**: Performance-critical caching TTLs defined in [moode-nowplaying-api.mjs:2068-2069]() for YouTube, [moode-nowplaying-api.mjs:522-523]() for podcasts, rating cache TTL logic in sticker handling functions

# API Architecture




This page documents the backend API server architecture, including the Express application structure, route organization, authentication mechanisms, and caching strategies. For information about specific API endpoints and their parameters, see [API Endpoints Reference](#8.5). For MPD integration details, see [MPD Integration](#8.2).

---

## Express Application Structure

The API server runs on port **3101** as a standalone Express application. The main entry point initializes the app with CORS support and JSON body parsing up to 50MB.

**Sources:** [moode-nowplaying-api.mjs:417-419]()

```mermaid
graph TB
    subgraph "Express App Initialization"
        Entry["moode-nowplaying-api.mjs"]
        ExpressInit["express()"]
        CORSMiddleware["cors()"]
        JSONMiddleware["express.json({ limit: '50mb' })"]
    end
    
    subgraph "Middleware Stack"
        Auth["trackKey authentication<br/>(optional, per-route)"]
        ErrorHandler["Error handlers<br/>(per-route try/catch)"]
    end
    
    subgraph "Core Services"
        MPDService["MPD Integration<br/>mpc + mpdQueryRaw"]
        ArtService["Art Processing<br/>sharp + ffmpeg"]
        PodcastService["Podcast Management<br/>RSS + Downloads"]
        YouTubeService["YouTube Proxy<br/>yt-dlp workers"]
    end
    
    Entry --> ExpressInit
    ExpressInit --> CORSMiddleware
    CORSMiddleware --> JSONMiddleware
    JSONMiddleware --> Auth
    Auth --> ErrorHandler
    ErrorHandler --> MPDService
    ErrorHandler --> ArtService
    ErrorHandler --> PodcastService
    ErrorHandler --> YouTubeService
```

**Sources:** [moode-nowplaying-api.mjs:417-419]()

### Port and Environment Configuration

The API server listens on port 3101 (configurable via `PORT` environment variable). This separation from the UI server (port 8101) allows independent scaling and restart without affecting static file serving.

| Configuration | Source | Default |
|--------------|--------|---------|
| `PORT` | Environment variable | 3101 |
| `LOCAL_ADDRESS` | Environment variable | LAN-bound interface |
| `TRACK_KEY` | Environment variable | Optional auth token |
| `HTTPS_PROXY` / `HTTP_PROXY` | Environment variable | Optional proxy URL |

**Sources:** [moode-nowplaying-api.mjs:197-205]()

---

## Route Organization

Routes are organized into modular registration functions, each handling a distinct feature domain. The main API file imports and registers these route modules.

```mermaid
graph LR
    subgraph "Main API File"
        MainApp["moode-nowplaying-api.mjs<br/>Express app"]
    end
    
    subgraph "Core Route Modules"
        RatingRoutes["registerRatingRoutes<br/>rating.routes.mjs"]
        QueueRoutes["registerQueueRoutes<br/>queue.routes.mjs"]
        TrackRoutes["registerTrackRoutes<br/>track.routes.mjs"]
        ArtRoutes["registerArtRoutes<br/>art.routes.mjs"]
    end
    
    subgraph "Config Route Modules"
        ConfigIndex["registerAllConfigRoutes<br/>config.routes.index.mjs"]
        Diagnostics["config.diagnostics.routes.mjs"]
        LibHealth["library-health-*.routes.mjs"]
        Runtime["runtime-admin.routes.mjs"]
    end
    
    subgraph "Podcast Route Modules"
        PodSubs["registerPodcastSubscriptionRoutes"]
        PodRefresh["registerPodcastRefreshRoutes"]
        PodEpisodes["registerPodcastEpisodeRoutes"]
        PodDownload["registerPodcastDownloadRoutes"]
    end
    
    MainApp --> RatingRoutes
    MainApp --> QueueRoutes
    MainApp --> TrackRoutes
    MainApp --> ArtRoutes
    MainApp --> ConfigIndex
    
    ConfigIndex --> Diagnostics
    ConfigIndex --> LibHealth
    ConfigIndex --> Runtime
    
    MainApp --> PodSubs
    MainApp --> PodRefresh
    MainApp --> PodEpisodes
    MainApp --> PodDownload
```

**Sources:** [moode-nowplaying-api.mjs:212-220]()

### Route Registration Pattern

Each route module exports a `register*Routes(app, deps)` function that receives the Express app instance and a dependency injection object. This pattern allows routes to access shared services without circular dependencies.

**Example registration in main API file:**
```javascript
registerRatingRoutes(app, { requireTrackKey, mpdStickerGetSong, mpdStickerSetSong });
```

**Sources:** [moode-nowplaying-api.mjs:212-220]()

### Route Naming Conventions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `/now-playing` | Real-time playback state | `GET /now-playing` |
| `/rating/*` | MPD sticker-based ratings | `GET /rating`, `POST /rating` |
| `/queue/*` | Queue operations | `POST /queue/add`, `POST /queue/clear` |
| `/art/*` | Album art serving | `GET /art/current.jpg` |
| `/peppy/*` | VU meter data | `GET /peppy/vumeter`, `PUT /peppy/vumeter` |
| `/alexa/*` | Voice control state | `GET /alexa/was-playing` |
| `/config/*` | Admin and diagnostics | `GET /config/runtime` |
| `/config/diagnostics/*` | Queue inspection | `GET /config/diagnostics/queue` |
| `/config/library-health/*` | Library management | `GET /config/library-health` |
| `/config/queue-wizard/*` | Queue builder | `POST /config/queue-wizard/preview` |

**Sources:** [moode-nowplaying-api.mjs:5-15](), [config.diagnostics.routes.mjs:199-240]()

---

## Authentication and Security

### trackKey Mechanism

The API uses an optional shared secret token (`TRACK_KEY`) for authentication. When enabled, protected endpoints require the key to be passed either as a query parameter `k` or as a custom header `x-track-key`.

**Implementation:**

```javascript
function requireTrackKey(req, res) {
  if (!TRACK_KEY) return true;
  const k = String(req.query.k || '') || String(req.headers['x-track-key'] || '');
  if (k !== TRACK_KEY) {
    res.status(403).send('Forbidden');
    return false;
  }
  return true;
}
```

**Sources:** [moode-nowplaying-api.mjs:2046-2054]()

### Protected vs Public Endpoints

| Endpoint Pattern | Authentication Required | Purpose |
|-----------------|------------------------|---------|
| `GET /now-playing` | No | Public read access |
| `GET /art/*` | No | Public art serving |
| `POST /rating` | Yes | Write operations |
| `POST /queue/*` | Yes | Queue modifications |
| `GET /config/*` | Yes | Admin interfaces |
| `POST /mpd/*` | Yes | Direct MPD control |

**Sources:** [moode-nowplaying-api.mjs:2046-2054](), [config.diagnostics.routes.mjs:244-248]()

---

## Caching Strategies

The API implements multiple caching layers to optimize performance and reduce load on MPD, external APIs, and the filesystem.

```mermaid
graph TB
    subgraph "In-Memory Caches (Volatile)"
        RatingCache["ratingCache<br/>Map<file, {rating, ts}><br/>TTL: 2.5s"]
        YTResolveCache["ytResolveCache<br/>Map<url, {streamUrl, meta}><br/>TTL: 45min"]
        PodcastCache["_podcastCache<br/>{loadedAt, maps[]}<br/>TTL: 60s"]
        RadioMetaHoldback["radioMetaHoldbackState<br/>Map<stationKey, state><br/>holdback: 1.5-6s"]
    end
    
    subgraph "Disk Caches (Persistent)"
        ArtCache["ART_CACHE_DIR<br/>{sha1}_640.jpg<br/>{sha1}_bg_640_blur.jpg"]
        AnimArtCache["animated-art-cache.json<br/>+ H264 video files"]
        YouTubeHints["youtube-hints.json<br/>Queue hint metadata"]
        RadioLogoCache["radio-logo-cache/<br/>{stationKey}.jpg"]
    end
    
    subgraph "MPD Sticker Database"
        StickerDB["MPD stickers<br/>(rating values)<br/>Cached via ratingCache"]
    end
    
    RatingCache -->|"Read-through"| StickerDB
    ArtCache -->|"SHA-1 key generation"| ArtCache
    YTResolveCache -->|"yt-dlp resolve"| YTResolveCache
```

**Sources:** [moode-nowplaying-api.mjs:369-385](), [moode-nowplaying-api.mjs:2068-2112](), [moode-nowplaying-api.mjs:520-646]()

### Rating Cache (2.5s TTL)

The rating cache prevents excessive MPD sticker database queries. Each file's rating is cached in memory for 2.5 seconds.

**Implementation details:**
- Cache key: file path (string)
- Cache value: `{ rating: number, ts: number }`
- Eviction: Time-based (2.5s) + LRU fallback
- Cache miss: Falls back to `mpdStickerGetSong(file, 'rating')`

**Sources:** [moode-nowplaying-api.mjs:2464-2473]()

### Art Cache (Persistent Disk)

Album art images are cached on disk using SHA-1 hashes of the art source URL as keys. Two sizes are maintained:
- `{sha1}_640.jpg` - 640x640 resized image via `sharp`
- `{sha1}_bg_640_blur.jpg` - Background blur variant

**Key generation function:**

```javascript
function artKeyToSafeId(key) {
  return crypto.createHash('sha1').update(String(key || ''), 'utf8').digest('hex').slice(0, 20);
}

function artPath640ForKey(key) {
  return path.join(ART_CACHE_DIR, `${artKeyToSafeId(key)}_640.jpg`);
}
```

**Sources:** [moode-nowplaying-api.mjs:374-385](), [moode-nowplaying-api.mjs:1631-1658]()

### YouTube Resolve Cache (45min TTL)

YouTube stream URL resolution via `yt-dlp` is expensive (~3-5s per call). The API caches resolved stream URLs and metadata for 45 minutes.

**Cache structure:**
```javascript
ytResolveCache.set(inputUrl, {
  ts: Date.now(),
  value: {
    title, channel, thumbnail, duration, webpageUrl, streamUrl
  }
});
```

**Sources:** [moode-nowplaying-api.mjs:2068-2112]()

### Podcast Map Cache (60s TTL)

Podcast episode metadata maps are loaded from disk and cached in memory for 60 seconds to avoid repeated filesystem reads during now-playing enrichment.

**Sources:** [moode-nowplaying-api.mjs:616-646]()

### Radio Metadata Holdback

Radio stream metadata changes frequently (sometimes multiple times per second). The holdback system stabilizes metadata by requiring it to remain unchanged for 1.5-6 seconds (longer for classical stations) before promoting to "stable" state.

**Holdback policy:**
- Normal stations: 1.5s holdback
- Classical stations (WFMT, KDFC, BBC Radio 3): 6s holdback
- Reset trigger: `elapsed` counter jumps backward >3s (stream change)

**Sources:** [moode-nowplaying-api.mjs:41-158]()

---

## Network Configuration

### Agent Selection (LAN vs External)

The API uses different HTTP agents for LAN-bound requests (to moOde) versus external API calls. This ensures traffic to moOde uses a specific local network interface while external traffic uses the default route.

```mermaid
graph LR
    subgraph "Request Router"
        AgentSelector["agentForUrl(url)"]
    end
    
    subgraph "LAN Agents"
        LanHTTP["lanHttpAgent<br/>localAddress: LOCAL_ADDRESS"]
        LanHTTPS["lanHttpsAgent<br/>localAddress: LOCAL_ADDRESS"]
    end
    
    subgraph "Default Agents"
        DefHTTP["defaultHttpAgent<br/>default route"]
        DefHTTPS["defaultHttpsAgent<br/>default route"]
    end
    
    subgraph "Target Detection"
        IsMoode["url.startsWith(MOODE_BASE_URL)"]
        IsPrivate["url.startsWith('http://10.')<br/>http://192.168.*<br/>http://172.16.*"]
    end
    
    AgentSelector --> IsMoode
    AgentSelector --> IsPrivate
    
    IsMoode -->|true| LanHTTP
    IsMoode -->|true| LanHTTPS
    IsPrivate -->|true| LanHTTP
    IsPrivate -->|true| LanHTTPS
    
    IsMoode -->|false| DefHTTP
    IsMoode -->|false| DefHTTPS
```

**Sources:** [moode-nowplaying-api.mjs:495-512]()

**Implementation:**
```javascript
function agentForUrl(url) {
  const s = String(url || '');
  const isLan =
    s.startsWith(MOODE_BASE_URL) ||
    s.startsWith('http://10.') ||
    s.startsWith('http://192.168.') ||
    s.startsWith('http://172.16.');

  const isHttps = s.startsWith('https:');
  if (isLan) return isHttps ? lanHttpsAgent : lanHttpAgent;
  return isHttps ? defaultHttpsAgent : defaultHttpAgent;
}
```

**Sources:** [moode-nowplaying-api.mjs:501-512]()

### Proxy Support

The API supports HTTP/HTTPS proxies via `undici` for external requests. Proxy configuration is read from environment variables and applied globally.

```javascript
const proxyUrl = process.env.HTTPS_PROXY || process.env.HTTP_PROXY;
if (proxyUrl) {
  setGlobalDispatcher(new ProxyAgent(proxyUrl));
}
```

**Sources:** [moode-nowplaying-api.mjs:369-372]()

---

## Specialized Endpoints

### PeppyMeter Bridge

The API acts as a bridge between PeppyMeter (running on moOde) and the UI. PeppyMeter POSTs VU meter data ~10 times per second to `/peppy/vumeter`, which the API stores in memory. UI clients poll `GET /peppy/vumeter` to retrieve the latest data.

**Data structure:**
```javascript
peppyMeterLast = {
  left: 0-100,
  right: 0-100,
  mono: 0-100,
  spectrum: [0-100], // up to 128 frequency bins
  ts: Date.now(),
  source: req.ip
}
```

**PUT endpoint** (accepts data from PeppyMeter):
- Validates and clamps numeric values to 0-100 range
- Supports multiple field name variations (`fft`, `bands`, `bins`, `spectrum`)
- Handles per-channel spectrum arrays
- Updates timestamp for freshness detection

**GET endpoint** (serves data to UI):
- Returns latest VU data + age in milliseconds
- Includes `fresh: boolean` flag (true if age < 4s)

**Sources:** [moode-nowplaying-api.mjs:422-490]()

### YouTube Proxy Workers

The API spawns on-demand `yt-dlp` + `ffmpeg` workers to proxy YouTube streams. This is necessary because YouTube stream URLs expire quickly (typically 6 hours). Workers are limited to a maximum of 2 concurrent instances.

**Worker lifecycle:**
1. Client requests `/youtube/proxy/{id}`
2. API spawns `yt-dlp` to resolve stream URL
3. `yt-dlp` stdout pipes to `ffmpeg` stdin
4. `ffmpeg` transcodes and streams to HTTP response
5. Worker is tracked in `youtubeProxyWorkers` map
6. Dead/excess workers are pruned every 15 seconds

**Pruning logic:**
- Remove workers with `exitCode !== null` or `killed === true`
- If `> YT_PROXY_MAX_WORKERS`, kill oldest worker

**Sources:** [moode-nowplaying-api.mjs:526-574]()

---

## Dependency Injection Pattern

Route modules receive dependencies via a `deps` object rather than importing them directly. This improves testability and avoids circular dependencies.

**Example from diagnostics routes:**

```javascript
export function registerConfigDiagnosticsRoutes(app, deps) {
  const { 
    requireTrackKey, 
    getRatingForFile, 
    setRatingForFile, 
    getAlexaWasPlaying, 
    getYoutubeNowPlayingHint, 
    getYoutubeQueueHint 
  } = deps;
  
  // Routes can now use injected dependencies
  app.get('/config/diagnostics/queue', async (req, res) => {
    if (!requireTrackKey(req, res)) return;
    const rating = await getRatingForFile(file);
    // ...
  });
}
```

**Sources:** [config.diagnostics.routes.mjs:170-172]()

**Common injected dependencies:**

| Dependency | Purpose |
|------------|---------|
| `requireTrackKey` | Authentication check |
| `getRatingForFile` | Read rating from MPD stickers |
| `setRatingForFile` | Write rating to MPD stickers |
| `getAlexaWasPlaying` | Retrieve Alexa state snapshot |
| `getYoutubeNowPlayingHint` | Get current YouTube metadata |
| `getYoutubeQueueHint` | Get queued YouTube metadata |

**Sources:** [config.diagnostics.routes.mjs:170-172]()

---

## Error Handling Strategy

The API uses per-route try/catch blocks with standardized JSON error responses. There is no global error handler; each route is responsible for catching and formatting its own errors.

**Standard error response format:**
```javascript
try {
  // Route logic
  return res.json({ ok: true, ...data });
} catch (e) {
  return res.status(500).json({ ok: false, error: e?.message || String(e) });
}
```

**HTTP status code conventions:**
- `200` - Success
- `400` - Bad request (missing/invalid parameters)
- `403` - Forbidden (trackKey authentication failure)
- `404` - Not found (art/resource missing)
- `500` - Internal server error (unexpected exception)

**Sources:** [config.diagnostics.routes.mjs:242-249](), [config.diagnostics.routes.mjs:486-485]()