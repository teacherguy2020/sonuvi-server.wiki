# Peppy Bridge Display

# Peppy Bridge Display

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

The Peppy Bridge Display is a VU meter visualization system that integrates PeppyMeter audio level data from moOde with a highly customizable now-playing display. It provides real-time needle-based or linear audio visualization combined with track metadata, album art, and transport controls. This page documents the Peppy display architecture, configuration system, rendering pipeline, and integration with moOde.

For general display configuration and push-to-moOde workflows, see [moOde Display Control](/teacherguy2020/now-playing/6.3-moode-display-control). For theme customization across all interfaces, see [Theme System](/teacherguy2020/now-playing/7.1-theme-system).

---

## System Architecture

The Peppy Bridge consists of three major components: the frontend UI (`peppy.html`), the backend API routes (`/peppy/*`), and the display router (`display.html`) that initializes the correct mode based on stored profile.

### Component Topology

**Sources**: [peppy.html1-10000](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L10000) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [config.runtime-admin.routes.mjs209-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L209-L278)

---

## Configuration Hierarchy

The Peppy system uses a multi-layered configuration model where URL parameters, localStorage presets, and backend-persisted profiles interact to determine the final rendered state.

### Configuration Precedence

**Sources**: [peppy.html409-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L409-L461) [peppy.html500-589](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L500-L589) [config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L233-L278)

### Preset System

Presets are named skin/theme/layout combinations stored in `localStorage` under key `peppy.presets.v1`. Each preset contains a complete profile snapshot.

**Built-in Presets** (seeded on first load):

* `builtin:0` - Modern Blue Circular
* `builtin:1` - Matrix Classic Needle
* `builtin:2` - Red Neon Studio
* `builtin:3` - Cassette Linear Classic
* `builtin:4` - Obsidian Ember Matrix
* `builtin:5` - Gray Ghost
* `builtin:6` - Modern Condensed Linear Theme (S)
* `builtin:7` - Inter Tight Studio Linear (L)
* `builtin:8` - Montserrat Circular Clean
* `builtin:9` - Warm Parchment Gold Circular

**Sources**: [peppy.html245-257](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L245-L257) [peppy.html590-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L590-L700)

---

## Screen Profiles

Screen profiles define stage dimensions, layout mode, and control positioning for different display resolutions.

### Supported Profiles

| Profile Key | Dimensions | Left Column Width | Layout Mode |
| --- | --- | --- | --- |
| `1280x400` | 1280×400 | 320px | Compact (art top-left, LED strip, single-row controls) |
| `1024x320` | 1024×320 | 256px | Compact |
| `800x480` | 800×480 | 200px | Standard 2×3 controls |
| `480x320` | 480×320 | 160px | Standard 2×3 controls |

**Profile Application**: The `applyScreenProfile()` function updates CSS custom properties (`--stage-w`, `--stage-h`, `--stage-left-col`) and toggles body class names (`screen-1280x400`, `screen-compact`, etc.).

**Sources**: [peppy.html413-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L461) [peppy.html79-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L138)

### Screen Profile CSS Rules

Compact profiles (1280×400, 1024×320) apply special layout overrides:

* Art frame pinned to top-left with `aspect-ratio: 1 / 1`
* Metadata canvases moved to right column
* Format LED strip repositioned
* Controls condensed to single horizontal row

**CSS Selectors**:

* `body.screen-1280x400` - [peppy.html79-103](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L103)
* `body.screen-1024x320` - [peppy.html120-135](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L120-L135)
* `body.screen-compact` - [peppy.html57-58](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L57-L58)

**Sources**: [peppy.html79-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L138)

---

## Meter Types and Skins

The Peppy system supports two fundamental meter types: **circular** (polar coordinate needle) and **linear** (horizontal bar graph).

### Meter Type Architecture

**Sources**: [peppy.html266-271](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L266-L271) [peppy.html1050-1350](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1050-L1350)

### Circular Skins

Circular skins define needle geometry, scale markings, and visual style. Key properties:

* `needleLength` - radius from center to tip
* `needleBaseWidth` - width at pivot point
* `needleColor` - fill color
* `scaleStart`, `scaleEnd` - angular range (radians)
* `tickMarks` - array of scale divisions
* `centerX`, `centerY` - pivot coordinates

**Rendering Pipeline**:

1. Clear canvas
2. Draw background gradient or solid fill
3. Draw scale arc/circle
4. Draw tick marks
5. Compute needle angle from VU value
6. Apply polar transform: `x = centerX + cos(angle) * needleLength`
7. Draw needle path

**Sources**: [peppy.html1050-1250](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1050-L1250)

### Linear Skins

Linear skins define horizontal bar appearance and gradient/segmentation behavior.

**Linear Styles** (selected via `#linearStyle` dropdown):

* `cassette` - Segmented bars with gap spacing
* `continuous` - Smooth gradient (green→yellow→red)
* `continuous-theme` - Smooth gradient using theme accent colors

**Rendering Pipeline**:

1. Clear canvas
2. Draw background
3. Compute bar width from VU value
4. If cassette: draw individual segments
5. If continuous: draw gradient-filled rect

**Sources**: [peppy.html1250-1350](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1250-L1350) [peppy.html286-295](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L286-L295)

---

## VU Meter Integration

The VU meter visualization depends on PeppyMeter running on moOde posting audio level data to the now-playing API.

### VU Data Flow

**Sources**: [peppy.html1600-1750](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1600-L1750) [README.md56-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L56-L76)

### VU Endpoint Configuration

PeppyMeter must be configured on moOde to POST to the correct endpoint:

**File**: `/etc/peppymeter/config.txt` (on moOde host)

**Required Setting**:

```
data.source = http
http.target = http://<now-playing-host>:3101/peppy/vumeter
```

**Verification**:

Expected response when music is playing:

**Sources**: [README.md56-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L56-L76) [peppy.html371-390](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L371-L390)

### Sensitivity Profiles

Sensitivity profiles scale the VU input values to produce appropriate needle deflection for different audio sources.

| Profile | Multiplier | Use Case |
| --- | --- | --- |
| `low` | 0.6× | High-output devices, loud masters |
| `medium` | 1.0× | Standard (default) |
| `high` | 1.5× | Quiet sources, classical music |

**Implementation**: `applyNeedleSensitivity()` multiplies raw VU values by the selected multiplier before rendering.

**Sources**: [peppy.html296-306](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L296-L306)

### Smoothing Filters

Smoothing reduces needle jitter by averaging recent VU samples.

| Mode | Window Size | Behavior |
| --- | --- | --- |
| `off` | N/A | Direct passthrough |
| `low` | 3 samples | Slight smoothing |
| `medium` | 5 samples | Standard (default) |
| `high` | 8 samples | Heavy smoothing, slower response |

**Implementation**: `averageVuHistory()` maintains a circular buffer and computes rolling average.

**Sources**: [peppy.html301-306](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L301-L306)

---

## Font Modes and Text Rendering

Peppy supports two rendering pipelines: standard HTML text and canvas-based dot-matrix fonts.

### Font Mode Pipeline

**Sources**: [peppy.html273-279](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L273-L279) [peppy.html1400-1600](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1400-L1600)

### Dot Matrix Rendering

Dot-matrix mode uses `DotGothic16Local` web font and custom canvas drawing to simulate LED/LCD pixel aesthetics.

**Canvas Setup**:

* Canvas elements: `#artistCanvas`, `#titleCanvas`, `#albumYearCanvas`, `#fileMetaCanvas`, `#fileMetaCanvas2`
* Background: `--dot-bg` CSS variable
* Dot color: `--dot-dim` (inactive), `--fg` (active)
* Glyph pitch: 2px spacing between characters

**Rendering Steps**:

1. Clear canvas with `--dot-bg`
2. Measure text with `measureText()`
3. Center horizontally
4. Draw each character using loaded font
5. Apply outline effect if `body.font-dot.warm-parchment`

**Sources**: [peppy.html8-12](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L8-L12) [peppy.html56-64](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L56-L64) [peppy.html1400-1600](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1400-L1600)

### Font Size Scaling

Font size is controlled by `#fontSize` selector with values `s`, `m`, `l`, `xl`.

| Size | Title Font | Metadata Font |
| --- | --- | --- |
| `s` | 24px | 14px |
| `m` | 28px | 17px |
| `l` | 32px | 19px |
| `xl` | 36px | 21px |

**Implementation**: `applyFontSize()` updates `.title` and `.sub` CSS rules.

**Sources**: [peppy.html280-285](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L280-L285)

---

## Theme System

Themes define the complete color palette for the Peppy display, including background, foreground, card fills, and accent colors.

### Theme Token Structure

**Built-in Themes**:

* `midnight-blue` (default)
* `blue-neon`, `chill-blue`
* `matrix-green`, `green-neon`
* `red-neon`, `muted-merlot`
* `warm-parchment`, `morning-paper`
* `silver-black`, `obsidian-black`

**Sources**: [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489)

### Theme Application

The `applyTheme()` function updates CSS custom properties on `:root`:

Theme changes propagate immediately to all styled elements using `var(--bg)`, `var(--fg)`, etc.

**Sources**: [peppy.html700-750](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L700-L750)

---

## State Persistence

Peppy profile state is persisted in three locations for different use cases:

### Persistence Architecture

**Sources**: [peppy.html458-460](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L458-L460) [config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L233-L278)

### localStorage Schema

**Key**: `peppy.presets.v1`

**Value**: Object mapping preset names to profile objects

**Sources**: [peppy.html500-550](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L500-L550)

### Backend Profile Schema

**Endpoint**: `POST /peppy/last-profile`

**Payload**:

**File Path**: `data/peppy-last-push.json`

**Sources**: [config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L233-L278)

---

## Push-to-moOde Workflow

The "Push skin to moOde" action updates moOde's display URL and persists the current Peppy profile so `display.html` initializes correctly.

### Push Workflow Sequence

**Sources**: [config.runtime-admin.routes.mjs550-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L550-L700) [peppy.html2000-2100](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2000-L2100)

### SSH Command Details

The push workflow executes these commands via SSH:

1. **Update moOde database**:
2. **Update .xinitrc**:
3. **Restart Chromium**:

**Sources**: [config.runtime-admin.routes.mjs550-650](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L550-L650)

---

## Display Router Logic

The `display.html` router determines which UI to load based on the `displayMode` field in `peppy-last-push.json`.

### Router Decision Tree

**Sources**: [display.html15-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L15-L56)

### Fallback Behavior

If `/peppy/last-profile` fetch fails or returns no profile, the router defaults to:

* `displayMode = 'peppy'`
* No skin/theme URL params (peppy.html uses its own defaults)

**Sources**: [display.html24-31](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L24-L31)

---

## API Endpoints

### GET /peppy/last-profile

**Purpose**: Retrieve the most recently pushed Peppy profile.

**Response**:

**Sources**: [config.runtime-admin.routes.mjs209-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L209-L217)

### POST /peppy/last-profile

**Purpose**: Save a new Peppy profile to backend storage.

**Request Body**:

**Response**:

**Sources**: [config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L233-L278)

### GET /peppy/live

**Purpose**: Redirect to the current display URL (for QR code/shortcut purposes).

**Response**: `302 Found` redirect to the URL stored in `peppy-last-push.json`.

**Fallback**: If no profile exists, redirects to `http://<host>:8101/display.html?kiosk=1`.

**Sources**: [config.runtime-admin.routes.mjs219-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L219-L231)

### GET /peppy/vumeter

**Purpose**: Poll VU meter data posted by PeppyMeter.

**Response**:

**Fields**:

* `left`, `right`: VU levels (0-100)
* `fresh`: `true` if data is < 500ms old
* `age`: milliseconds since last update

**Sources**: [peppy.html371-390](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L371-L390) VU endpoint implementation in main API file

---

## Canvas Rendering Pipeline

All visual elements in Peppy (except HTML text mode) are rendered to canvas elements for pixel-perfect control.

### Canvas Elements

| Canvas ID | Purpose | Default Size |
| --- | --- | --- |
| `needleCanvas` | VU meter visualization | 900×208 |
| `artistCanvas` | Artist name | 1200×88 |
| `titleCanvas` | Track title | 1200×88 |
| `albumYearCanvas` | Album + year | 1200×88 |
| `fileMetaCanvas` | File format 1 | 640×24 |
| `fileMetaCanvas2` | File format 2 | 640×24 |

**Sources**: [peppy.html210-230](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L210-L230) [peppy.html353-355](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L353-L355)

### Rendering Loop

**Sources**: [peppy.html1600-1800](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1600-L1800)

---

## Kiosk Mode

When loaded with `?kiosk=1` query parameter, Peppy hides configuration UI elements and displays only the VU meter, album art, metadata, and transport controls.

**Hidden Elements**:

* `#peppySetupCard`
* `#skinOps`
* `#iframeScale`

**CSS Rule**: [peppy.html65](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L65-L65) - `.heroWrap.kiosk .skinOps { display: none; }`

**Sources**: [peppy.html411-412](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L411-L412) [peppy.html234-321](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L234-L321)

---

## Progress Bar Rendering

The progress bar displays track elapsed time using either segmented LED-style bars or a smooth gradient fill.

### Progress Modes

**Segmented Mode**: 24 individual segments with tail pulse animation

**Gradient Mode** (linear meter): Smooth scaleX transform

**CSS Classes**:

* `.pseg.active` - Lit segment
* `.pseg.tail` - Last active segment with pulse animation
* `.pfill` - Gradient overlay (linear mode)

**Sources**: [peppy.html167-179](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L167-L179) [peppy.html208](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L208-L208)

---

## Integration with App Shell

When embedded in `app.html`, Peppy communicates with the parent shell via `postMessage()` for theme synchronization.

### Theme Bridge

**Message Format**:

**Sources**: [peppy.html2200-2300](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L2200-L2300)

---

## Format Indicators

The format indicator strip displays audio file metadata using LED-style indicators.

### Indicator Types

| Indicator | Activates When | CSS Class |
| --- | --- | --- |
| FLAC | `audio` field contains "flac" | `.fmtItem[data-fmt="flac"]` |
| MP3 | `audio` field contains "mp3" | `.fmtItem[data-fmt="mp3"]` |
| DSD | `audio` field contains "dsd" | `.fmtItem[data-fmt="dsd"]` |
| AAC | `audio` field contains "aac" | `.fmtItem[data-fmt="aac"]` |
| HQ | Sample rate ≥ 96kHz | `.fmtItem[data-fmt="hq"]` |
| Lossless | FLAC/DSD/ALAC detected | `.fmtItem[data-fmt="lossless"]` |
| 44.1 | Sample rate = 44.1kHz | `.fmtItem[data-fmt="sr44"]` |
| 48 | Sample rate = 48kHz | `.fmtItem[data-fmt="sr48"]` |
| 96+ | Sample rate ≥ 96kHz | `.fmtItem[data-fmt="sr96"]` |
| 16B | Bit depth = 16 | `.fmtItem[data-fmt="b16"]` |
| 24B+ | Bit depth ≥ 24 | `.fmtItem[data-fmt="b24"]` |
| LIVE | Radio/stream mode | `.fmtItem[data-fmt="live"]` |

**LED States**:

* `.fmtLed` - Inactive (dim)
* `.fmtItem.on .fmtLed` - Active (glowing)

**Sources**: [peppy.html104-114](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L104-L114) [peppy.html328-343](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L328-L343)

---

## Transport Controls

Peppy includes full playback controls when not in pure VU-only mode.

### Control Buttons

| Button ID | Function | Icon |
| --- | --- | --- |
| `ctrlRepeat` | Toggle repeat mode | Repeat arrows |
| `ctrlPrev` | Previous track | Double arrow left |
| `ctrlPlay` | Play | Triangle right |
| `ctrlPause` | Pause | Two bars |
| `ctrlNext` | Next track | Double arrow right |
| `ctrlShuffle` | Toggle shuffle | Shuffle icon |

**State Indicators**:

* `.ctrlBtn.lit` - Active state (shuffle on, repeat on)
* `.ctrlBtn.tap` - Touch feedback animation

**Sources**: [peppy.html344-351](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L344-L351) [peppy.html154-158](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L154-L158)

---

## Troubleshooting

### VU Needles Not Moving

**Symptoms**: Album art loads, metadata updates, but needles stay at zero.

**Diagnosis**:

1. Check `/peppy/vumeter` response:
2. Verify `fresh: true` and non-zero levels during playback
3. Check PeppyMeter config on moOde:

**Fix**: Update `/etc/peppymeter/config.txt` to point to correct API host.

**Sources**: [README.md56-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L56-L76) [peppy.html234-238](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L234-L238)

### Profile Not Persisting After Push

**Symptoms**: Display reverts to old profile after moOde reboot.

**Diagnosis**: Check `data/peppy-last-push.json` exists and is readable by API process.

**Fix**: Ensure data directory has correct permissions:

**Sources**: [config.runtime-admin.routes.mjs197-198](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.runtime-admin.routes.mjs#L197-L198)

### Canvas Text Not Rendering

**Symptoms**: Metadata canvases appear blank.

**Diagnosis**: Check browser console for font loading errors or canvas context errors.

**Fix**: Ensure `assets/fonts/DotGothic16-Regular.ttf` is accessible and CORS headers allow font loading.

**Sources**: [peppy.html8-12](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L8-L12)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/2.3-peppy-bridge-display
