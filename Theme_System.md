# Theme System

# Theme System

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

## Purpose and Scope

The Theme System provides a token-based architecture for customizing the visual appearance of the now-playing application. It manages CSS custom properties (variables) that control colors, borders, backgrounds, and other visual tokens across all UI surfaces including the app shell, embedded iframes, and display pages.

This document covers theme token definitions, preset management, the theme bridge communication pattern, and import/export workflows. For information about Peppy-specific visual customization (skins, fonts, VU meter styles), see [Peppy Customization](/teacherguy2020/now-playing/7.2-peppy-customization).

---

## Architecture Overview

The theme system operates as a centralized state management layer that synchronizes CSS custom properties across multiple UI contexts.

**Sources:** [theme.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L600) [app.html24-280](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L24-L280)

---

## Token System

Themes are defined as sets of CSS custom property tokens. Each token controls a specific visual aspect of the UI.

### Core Token Categories

| Category | Tokens | Purpose |
| --- | --- | --- |
| **Shell** | `--theme-bg`, `--theme-text`, `--theme-text-secondary`, `--theme-rail-bg`, `--theme-frame-fill`, `--theme-rail-border` | Base app background, text colors, surface tints |
| **Tabs** | `--theme-tab-bg`, `--theme-tab-text`, `--theme-tab-border`, `--theme-tab-hover-bg`, `--theme-tab-active-bg`, `--theme-tab-active-text` | Navigation tab appearance and states |
| **Cards** | `--theme-hero-card-bg`, `--theme-hero-card-border`, `--theme-picker-card-bg`, `--theme-card-secondary-fill` | Card backgrounds and borders |
| **Controls** | `--theme-pill-border`, `--theme-pill-glow`, `--theme-progress-fill` | Button borders, hover effects, progress bars |
| **Transport** | `--theme-transport-active`, `--theme-transport-ring` | Play/pause button active states |

### Default Token Values

Default values are defined in [theme.html130-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L130-L154):

### Token Application

Tokens are applied via `document.documentElement.style.setProperty()` in [theme.html287-316](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L287-L316) The app shell inherits these variables and propagates them to embedded iframes via the theme bridge.

**Special Token Mappings:**

* `--theme-pill-border` controls rating star color
* `--theme-transport-active` controls active playback button glow
* `--theme-hero-card-bg` supports rgba values with transparency for glass morphism effects

**Sources:** [theme.html130-178](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L130-L178) [app.html24-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L24-L49)

---

## Storage Architecture

### Storage Keys

| Key | Content | Format |
| --- | --- | --- |
| `nowplaying.themeTokens.v1` | Currently active theme tokens | `{ "--theme-bg": "#...", ... }` |
| `nowplaying.themePresets.v1` | Named preset library | `{ "Preset Name": { tokens: {...} }, ... }` |
| `nowplaying.themeActivePreset.v1` | Last selected preset name | `"Preset Name"` string |

### Data Structures

**Theme Payload Format (v2):**

The `normalizeThemePayload()` function at [theme.html180-193](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L193) handles backward compatibility with v1 payloads and raw token objects.

**Sources:** [theme.html126-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L126-L128) [theme.html180-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L203) [theme.html205-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L205-L243)

---

## Preset Management

### Built-in Presets

Nine starter presets are seeded on initialization via `STARTER_PRESETS` at [theme.html214-224](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L214-L224):

| Preset Name | Characteristics |
| --- | --- |
| **Slate Medium** | Default blue-gray scheme (reset target) |
| **Chill Blue** | Softer blue tones |
| **Monotone Gray** | Grayscale theme |
| **Warm Parchment** | Light mode with beige/gold tones |
| **Muted Merlot** | Deep wine/burgundy palette |
| **Abyss Graphite** | Very dark blue-black |
| **Matrix** | Green-on-black terminal aesthetic |
| **Blue Neon** | High-contrast cyan neon |
| **Red Neon** | High-contrast red neon |

Built-in presets are merged into localStorage on first load without overwriting user presets. See [theme.html226-242](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L226-L242)

### Custom Preset Operations

**Save Preset Flow:**

1. User clicks "Save as preset" button (event handler at [theme.html360-380](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L360-L380))
2. `prompt()` dialog requests preset name
3. Current `state` tokens are stored under preset name
4. `savePresets()` writes to `nowplaying.themePresets.v1`
5. Dropdown rebuilt via `rebuildPresetSelect()`

**Load Preset Flow:**

1. User selects preset from dropdown (event handler at [theme.html382-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L382-L394))
2. `normalizePreset()` extracts tokens from preset structure
3. Tokens applied to `state` and document root
4. Theme bridge broadcasts to iframes
5. Active preset name saved to `nowplaying.themeActivePreset.v1`

**Delete Preset Flow:**

1. User clicks "Delete preset" button (event handler at [theme.html396-413](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L396-L413))
2. Confirmation dialog
3. Preset removed from presets object
4. `savePresets()` updates localStorage
5. If deleted preset was active, dropdown reset to empty

**Sources:** [theme.html226-250](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L226-L250) [theme.html360-413](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L360-L413)

---

## Theme Bridge Pattern

The theme bridge enables theme synchronization between the app shell (`app.html`) and embedded iframe pages using `postMessage`.

### Communication Flow

### Message Protocol

**Message Structure:**

**Sender Implementation (theme.html):**
See [theme.html322-343](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L322-L343) After applying tokens locally, `theme.html` posts the message:

**Receiver Implementation (app.html):**
The app shell listens for theme messages and applies them to both itself and sibling iframes. See [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#LNaN-LNaN) for message handlers. The shell applies tokens to `:root` and forwards the message to the active iframe (e.g., `config.html`, `diagnostics.html`).

**Receiver Implementation (Other Pages):**
Pages like `config.html`, `diagnostics.html`, etc. include listener code similar to:

**Sources:** [theme.html322-343](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L322-L343) [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#LNaN-LNaN)

---

## Import/Export System

### Export Functionality

**Export Flow:**

1. User clicks "Export theme" button (event handler at [theme.html415-425](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L415-L425))
2. `buildThemePayload()` constructs v2 format payload with current tokens
3. JSON stringified with 2-space indent
4. Modal opened with JSON in terminal-style (black/green) textarea
5. User can copy via "Copy to clipboard" button (event handler at [theme.html427-445](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L427-L445))
6. Status message displayed on success

**Export Modal Styling:**
The export modal uses a distinct terminal aesthetic with black background (`#000`) and green text (`#5dff89`) to differentiate it from theme editor preview. See [theme.html31-38](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L31-L38)

### Import Functionality

**Import Flow:**

1. User clicks "Import theme" button (event handler at [theme.html447-488](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L447-L488))
2. `prompt()` dialog requests JSON input
3. `normalizeThemePayload()` parses and validates JSON
4. Function handles three input formats:
   * **v2 payload**: `{ version: 2, name, tokens, ... }`
   * **v1 payload** or raw token object: `{ "--theme-bg": "#...", ... }`
   * Invalid JSON: Falls back to defaults
5. Tokens applied to state and document
6. Theme bridge broadcasts changes
7. Active preset cleared (imported theme not auto-saved as preset)

**Import Guard:**
The `importBusy` flag prevents concurrent import operations. See [theme.html211](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L211-L211)

**Sources:** [theme.html180-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L203) [theme.html195-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L195-L203) [theme.html415-488](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L415-L488)

---

## Quick Theme Switcher

The app shell includes a subtle quick preset dropdown in the hero header for rapid theme switching without navigating to the Theme tab.

### UI Location

Located in [app.html289-297](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L289-L297):

### Visibility Behavior

The dropdown is styled with low opacity (0.18) and reduced brightness (0.82) at rest, becoming visible (0.96 opacity) on hover/focus. See [app.html89-94](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L89-L94):

### Population and Event Handling

The dropdown is populated from `localStorage` presets by JavaScript in the app shell. When a user selects a preset:

1. Theme tokens are loaded from `nowplaying.themePresets.v1`
2. Tokens applied to shell `:root` via `setProperty()`
3. Tokens saved to `nowplaying.themeTokens.v1` as active theme
4. Theme bridge message posted to active iframe
5. Active preset name saved to `nowplaying.themeActivePreset.v1`

**Sources:** [app.html89-94](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L89-L94) [app.html289-297](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L289-L297)

---

## Token Application Examples

### Shell Border Unification

All major UI boundaries share common border tokens to maintain visual consistency. See [app.html252-268](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L252-L268):

These elements use `--theme-rail-border` or `--theme-hero-card-border` depending on their semantic role.

### Tab State Mapping

Inactive and active tab appearances are controlled by distinct token sets:

| Tab State | Background Token | Text Token | Border Token |
| --- | --- | --- | --- |
| **Inactive** | `--theme-tab-bg` | `--theme-tab-text` | `--theme-tab-border` |
| **Hover** | `--theme-tab-hover-bg` | `--theme-tab-text` | `--theme-tab-border` |
| **Active** | `--theme-tab-active-bg` | `--theme-tab-active-text` | `--theme-tab-border` |

See [app.html77-80](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L77-L80) for implementation.

### Transport Controls

Playback button symbols use primary text color at rest and `--theme-transport-active` when in active state (e.g., repeat on, shuffle on). Active buttons also receive a glow effect using `--theme-transport-ring`. See [app.html268-276](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L268-L276)

**Sources:** [app.html77-80](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L77-L80) [app.html252-276](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L252-L276)

---

## Code Entity Reference

### Key Functions (theme.html)

| Function | Purpose | Location |
| --- | --- | --- |
| `load()` | Load active tokens from localStorage | [theme.html205-208](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L205-L208) |
| `save()` | Write current state to localStorage | [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#LNaN-LNaN) |
| `loadPresets()` | Load preset library with starter backfill | [theme.html226-242](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L226-L242) |
| `savePresets(p)` | Write preset library to localStorage | [theme.html243](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L243-L243) |
| `normalizePreset(v)` | Extract tokens from preset structure | [theme.html244-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L244-L249) |
| `normalizeThemePayload(input)` | Parse v2/v1/raw token input | [theme.html180-193](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L193) |
| `buildThemePayload(tokens, name)` | Construct v2 export payload | [theme.html195-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L195-L203) |
| `updateEditorChrome()` | Apply tokens to theme editor UI itself | [theme.html268-286](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L268-L286) |
| `rebuildPresetSelect()` | Rebuild preset dropdown options | [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#LNaN-LNaN) |

### Event Handlers (theme.html)

| Element ID | Event | Action | Location |
| --- | --- | --- | --- |
| `saveBtn` | click | Save current tokens to localStorage | [theme.html347-358](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L347-L358) |
| `resetBtn` | click | Reset to Slate Medium defaults | [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#LNaN-LNaN) |
| `savePresetBtn` | click | Prompt for name, save as preset | [theme.html360-380](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L360-L380) |
| `deletePresetBtn` | click | Delete current preset from library | [theme.html396-413](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L396-L413) |
| `presetSelect` | change | Load selected preset tokens | [theme.html382-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L382-L394) |
| `importBtn` | click | Prompt for JSON, import theme | [theme.html447-488](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L447-L488) |
| `exportBtn` | click | Open export modal with JSON | [theme.html415-425](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L415-L425) |
| `exportCopyBtn` | click | Copy JSON to clipboard | [theme.html427-445](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L427-L445) |
| `.colorNative` | input | Update token on color picker change | [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#LNaN-LNaN) |

### Storage Constants

| Constant | Value | Purpose |
| --- | --- | --- |
| `KEY` | `nowplaying.themeTokens.v1` | Active theme tokens |
| `PRESETS_KEY` | `nowplaying.themePresets.v1` | Preset library |
| `ACTIVE_KEY` | `nowplaying.themeActivePreset.v1` | Last selected preset name |
| `THEME_FORMAT_VERSION` | `2` | Current export format version |

**Sources:** [theme.html126-129](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L126-L129) [theme.html205-488](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L205-L488)

---

## Integration Points

### Peppy Display Theme Synchronization

Peppy displays (`peppy.html`) integrate with the theme system to inherit color schemes while maintaining meter-specific styling. Peppy themes are separate from shell themes but can be bridged via the same `postMessage` protocol.

For Peppy-specific customization (skins, fonts, VU styles), see [Peppy Customization](/teacherguy2020/now-playing/7.2-peppy-customization).

### Display Router

The display router (`display.html`) applies minimal styling and does not directly consume theme tokens. Display mode selection is orthogonal to theme selection.

For display mode control, see [moOde Display Control](/teacherguy2020/now-playing/6.3-moode-display-control).

**Sources:** [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#LNaN-LNaN) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/7.1-theme-system
