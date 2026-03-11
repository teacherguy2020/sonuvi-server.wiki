# Peppy Customization

# Peppy Customization

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

The Peppy Bridge display system provides extensive visual customization through a layered configuration architecture. This page documents the customization mechanisms including skins, themes, screen profiles, font modes, and VU meter behavior controls.

For the underlying theme token system shared across all UIs, see [Theme System](/teacherguy2020/now-playing/7.1-theme-system). For information about pushing Peppy configurations to moOde's physical display, see [moOde Display Control](/teacherguy2020/now-playing/6.3-moode-display-control).

---

## Overview

The Peppy customization system operates through five independent customization layers that combine to produce the final visual appearance:

| Layer | Purpose | Storage Location | Example Values |
| --- | --- | --- | --- |
| **Preset** | Named configuration bundles | `localStorage['peppy.presets.v1']` | "Modern Blue Circular", "Matrix Classic Needle" |
| **Skin** | Layout and meter structure | JavaScript `CIRCULAR_SKINS`, `LINEAR_SKINS` objects | `blue-1280`, `cassette-linear` |
| **Theme** | Color scheme tokens | `THEMES` object | `midnight-blue`, `warm-parchment` |
| **Screen Profile** | Canvas dimensions and layout | `SCREEN_PROFILES` object | `1280x400`, `1024x320` |
| **Font Mode** | Text rendering technique | JavaScript state | `ui-sans`, `dot-matrix` |

**Sources:** [peppy.html413-426](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L426) [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489) [peppy.html1014-1031](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1014-L1031)

---

## Customization Architecture

**Sources:** [peppy.html392-469](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L392-L469) [peppy.html1014-1088](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1014-L1088)

---

## Skin System

Skins define the VU meter layout structure and are divided into two meter types: **circular** (polar coordinate needle) and **linear** (horizontal bar graph).

### Circular Skins

Circular skins render VU meters using polar coordinate transformations with a rotating needle visualization.

**Implementation:** The function `applyCircularSkin(skinName)` at [peppy.html1014-1056](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1014-L1056) loads skin definitions from the `CIRCULAR_SKINS` object at [peppy.html526-585](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L526-L585) and applies them to the runtime profile.

**Normalization Parameter:** Each skin includes a `normalization` value (typically 100-400) that scales the VU input to prevent over-deflection. Higher values reduce needle sensitivity. See [peppy.html536-538](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L536-L538) for examples.

**Sources:** [peppy.html526-585](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L526-L585) [peppy.html1014-1056](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1014-L1056)

### Linear Skins

Linear skins render horizontal bar graph meters with optional segmentation.

**Style Options:**

* `cassette`: Segmented LED bars with gaps (classic cassette deck aesthetic)
* `continuous`: Smooth gradient from green → yellow → red
* `continuous-theme`: Smooth gradient using theme accent colors

**Implementation:** The function `applyLinearSkin(skinName)` at [peppy.html1058-1088](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1058-L1088) handles linear skin application. Linear skins toggle `body.linear-meter` class which adjusts CSS layout at [peppy.html36-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L36-L38) [peppy.html98](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L98-L98)

**Sources:** [peppy.html587-627](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L587-L627) [peppy.html1058-1088](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1058-L1088) [peppy.html36-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L36-L38)

---

## Theme System

Themes define color palettes applied via CSS variables. The Peppy theme system is distinct from the app shell theme system (see [Theme System](/teacherguy2020/now-playing/7.1-theme-system)).

### Theme Color Tokens

Each theme defines nine CSS variables:

| Variable | Purpose |
| --- | --- |
| `--bg` | Main background |
| `--fg` | Primary text/foreground |
| `--muted` | Secondary text |
| `--card`, `--card2` | Card backgrounds (gradient endpoints) |
| `--line` | Border color |
| `--accent`, `--accent2` | Highlight colors |
| `--dot-bg`, `--dot-dim` | Dot-matrix LED colors |

**Theme Application:** The function `applyTheme(themeName)` at [peppy.html1090-1111](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1090-L1111) reads from the `THEMES` object at [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489) and applies values to `:root` CSS variables.

**Example Theme Definition:**

**Sources:** [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489) [peppy.html1090-1111](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1090-L1111)

---

## Screen Profiles

Screen profiles define canvas dimensions and layout configurations for different display resolutions.

### Profile Definitions

**Implementation:** The function `applyScreenProfile(profileKey)` at [peppy.html427-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L427-L461) applies screen dimensions by:

1. Setting CSS variables `--stage-w`, `--stage-h`, `--stage-left-col` at [peppy.html431-436](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L431-L436)
2. Adding body class `screen-{profileKey}` at [peppy.html440](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L440-L440)
3. Repositioning format strip and metadata canvases at [peppy.html443-457](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L443-L457)

### Layout Adjustments by Profile

| Profile | Layout Mode | Controls | Format Strip Position |
| --- | --- | --- | --- |
| `1280x400` | Compact | 1×6 horizontal row | Left card, bottom |
| `1024x320` | Compact | 1×6 horizontal row | Left card, bottom |
| `800x480` | Standard | 2×3 grid | Right card |
| `480x320` | Standard | 2×3 grid | Right card |

**CSS Overrides:** Each profile has dedicated CSS rules. For example, `1280x400` overrides at [peppy.html79-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L103) reposition art to top-left, show format strip at bottom, and condense controls to single row.

**Sources:** [peppy.html413-426](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L426) [peppy.html427-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L427-L461) [peppy.html79-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L103)

---

## Font Modes

Font modes control text rendering technique on metadata canvases.

### Available Modes

| Mode | Rendering | Family | Use Case |
| --- | --- | --- | --- |
| `ui-sans` | Native CSS | Inter | Clean modern look |
| `ui-sans-condensed` | Native CSS | Inter (condensed) | Space-efficient |
| `inter-tight` | Native CSS | Inter Tight | Compact headings |
| `montserrat` | Native CSS | Montserrat | Alternative aesthetic |
| `dot-matrix` | Canvas pixel rendering | DotGothic16Local | Vintage LED display |

### Dot-Matrix Rendering

The `dot-matrix` mode uses custom canvas-based text rendering to simulate LED dot displays.

**Implementation:** The `renderDotMatrixText()` function at [peppy.html1414-1589](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1414-L1589) renders text character-by-character using a 5×7 glyph matrix. Each character is drawn as a grid of rectangles representing LED "dots".

**Character Matrix:** The `CHAR_MAP_5x7` object at [peppy.html1309-1412](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1309-L1412) defines bitmap patterns for each printable ASCII character. For example, 'A' is encoded as:

**Pitch Control:** The `pitch` parameter (default 2) controls dot spacing. Higher values create more visible gaps between dots, enhancing the LED aesthetic at [peppy.html1435-1437](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1435-L1437)

**Color Modes:** Dot-matrix supports two color modes:

* Classic: Foreground on dark background
* Inverted: Dark foreground on bright background (for light themes)

The mode is detected automatically based on theme brightness at [peppy.html1455-1460](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1455-L1460)

**Sources:** [peppy.html1309-1412](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1309-L1412) [peppy.html1414-1589](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1414-L1589)

---

## VU Meter Customization

### Needle Sensitivity

The `needleSensitivity` control adjusts VU input scaling:

| Setting | Multiplier | Behavior |
| --- | --- | --- |
| `low` | 0.6 | Reduced deflection, gentle motion |
| `medium` | 1.0 | Balanced (default) |
| `high` | 1.5 | Exaggerated deflection, aggressive motion |

**Implementation:** Applied during VU data processing at needle rendering time. The multiplier scales the incoming VU level before polar coordinate transformation.

**Sources:** [peppy.html296-300](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L296-L300)

### Needle Smoothing

The `needleSmoothing` control applies exponential smoothing to reduce jitter:

| Setting | Algorithm | Effect |
| --- | --- | --- |
| `off` | No smoothing | Raw VU data (jittery) |
| `low` | Light EMA filter | Slight smoothing |
| `medium` | Moderate EMA filter | Balanced (default) |
| `high` | Heavy EMA filter | Very smooth (slow response) |

**Implementation:** Exponential moving average (EMA) is applied to VU values before rendering. Higher smoothing levels use lower alpha values in the EMA calculation, increasing lag but reducing noise.

**Sources:** [peppy.html301-306](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L301-L306)

### Linear Meter Configuration

Linear meters have additional size and style controls:

**Linear Size:**

* `s`: Small height (~16px bar)
* `m`: Medium height (~24px bar, default)
* `l`: Large height (~32px bar)

**Linear Style:**

* `cassette`: Segmented LED bars with visible gaps
* `continuous`: Smooth gradient (green → yellow → red)
* `continuous-theme`: Smooth gradient using theme accent colors

**Sources:** [peppy.html286-295](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L286-L295)

---

## State Management

### Storage Architecture

**Sources:** [peppy.html1741-1824](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1741-L1824) [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

### Preset System

Presets bundle all customization settings into named configurations stored in `localStorage['peppy.presets.v1']`.

**Preset Structure:**

**Built-in Presets:** The system includes 10 built-in presets defined at [peppy.html1826-1932](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1826-L1932) These cover common combinations:

* "Modern Blue Circular": Clean UI-sans with circular meter
* "Matrix Classic Needle": Dot-matrix font with green theme
* "Cassette Linear Classic": Linear cassette meter with vintage look
* "Warm Parchment Gold Circular": Light theme for bright rooms

**Preset Operations:**

* **Save:** `saveCurrentAsPreset()` at [peppy.html1945-1973](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1945-L1973) bundles current state
* **Load:** `loadPreset(name)` at [peppy.html1975-2007](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1975-L2007) applies all preset settings
* **Delete:** Removes from localStorage and rebuilds dropdown

**Sources:** [peppy.html1741-1824](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1741-L1824) [peppy.html1826-1932](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1826-L1932) [peppy.html1945-2007](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1945-L2007)

### Backend Persistence

The `/peppy/last-profile` API endpoint stores the most recent Peppy configuration for display.html to consume.

**POST /peppy/last-profile:**

**Response Storage:** Written to `data/peppy-last-push.json` at [src/routes/config.runtime-admin.routes.mjs273](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L273-L273)

**Display Router Integration:** The `display.html` router reads this file at [display.html25-31](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L25-L31) to initialize the correct Peppy profile on page load.

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278) [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56)

---

## Canvas Rendering Pipeline

### Text Canvas System

Peppy renders artist, title, and album metadata on three separate canvas elements:

| Canvas | Size | Purpose |
| --- | --- | --- |
| `artistCanvas` | 1200×88 | Artist name |
| `titleCanvas` | 1200×88 | Track title |
| `albumYearCanvas` | 1200×88 | Album + year |

**Rendering Dispatch:** The function `updatePeppyMetadata()` at [peppy.html2545-2688](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2545-L2688) orchestrates text rendering based on font mode:

* For `dot-matrix`: Calls `renderDotMatrixText()` for each canvas
* For all others: Calls `renderNativeFontText()` for CSS-based rendering

**Native Font Rendering:** The function `renderNativeFontText()` at [peppy.html1591-1674](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1591-L1674) uses canvas `fillText()` with configured font family and size. It includes automatic truncation when text exceeds canvas width at [peppy.html1660-1663](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1660-L1663)

**Sources:** [peppy.html2545-2688](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2545-L2688) [peppy.html1591-1674](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1591-L1674)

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

**Update Frequency:** VU canvas updates occur on every `/peppy/vumeter` poll response (~100ms intervals). See integration with PeppyMeter data at [peppy.html2713-2797](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2713-L2797)

**Sources:** [peppy.html2713-2797](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2713-L2797)

---

## Integration with moOde Display

### Push Workflow

**Push Button Handler:** At [peppy.html2094-2154](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2094-L2154) the push button:

1. Builds full URL with query params for skin, theme, size
2. Posts to `/peppy/last-profile` to persist profile
3. Calls `/config/moode/display/push` to update moOde's `.xinitrc`
4. Triggers browser reload on moOde's display

**Display Router Logic:** The `display.html` router at [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56) fetches the last profile and routes to the appropriate display mode:

* `mode: 'peppy'` → `peppy.html?kiosk=1&skin=...&theme=...`
* `mode: 'player'` → `player-render.html?kiosk=1&size=...`
* `mode: 'moode'` → `http://moode.local/index.php`
* `mode: 'index'` → `index.html?kiosk=1`

**Sources:** [peppy.html2094-2154](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2094-L2154) [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56) [src/routes/config.runtime-admin.routes.mjs209-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L231)

---

## Query Parameter Loading

Peppy supports loading configurations via URL query parameters for direct initialization without relying on localStorage.

### Supported Parameters

| Parameter | Type | Example | Effect |
| --- | --- | --- | --- |
| `skin` | string | `?skin=blue-1280` | Load specific skin |
| `theme` | string | `?theme=warm-parchment` | Load specific theme |
| `size` | string | `?size=1024x320` | Set screen profile |
| `kiosk` | boolean | `?kiosk=1` | Hide configuration UI |
| `display` | boolean | `?display=1` | Alias for kiosk mode |

**Query Parameter Processing:** At [peppy.html409-472](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L409-L472) the script parses query params and overrides localStorage defaults:

**Kiosk Mode:** When `?kiosk=1` or `?display=1` is present:

* Configuration UI is hidden (setup card, skin operations)
* Display enters full-screen presentation mode
* Only playback state is shown

This is the mode used when Peppy is pushed to moOde's physical display.

**Sources:** [peppy.html409-472](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L409-L472) [peppy.html463-469](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L463-L469)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/7.2-peppy-customization
