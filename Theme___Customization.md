# Theme & Customization

# Theme & Customization

Relevant source files

* [app.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html)
* [display.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html)
* [peppy.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html)
* [src/routes/config.runtime-admin.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs)
* [styles/hero.css](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css)
* [theme.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html)

## Purpose and Scope

This page provides an overview of the theming and visual customization systems in the now-playing application. The system supports two distinct customization domains: the **app shell theme** (controlled via `theme.html`) and the **Peppy display theme** (controlled via `peppy.html`). Both use token-based architectures with live preview capabilities.

For detailed information on specific subsystems:

* **Shell token editor and CSS variable system**: See [Theme System](/teacherguy2020/now-playing/7.1-theme-system)
* **Peppy skins, VU meters, and display profiles**: See [Peppy Customization](/teacherguy2020/now-playing/7.2-peppy-customization)
* **Responsive layouts and viewport adaptation**: See [Responsive Design](/teacherguy2020/now-playing/7.3-responsive-design)

---

## Architecture Overview

The now-playing system implements a dual-theming architecture where the app shell and Peppy display have independent but coordinated customization systems.

### System Architecture Diagram

**Sources:** [theme.html1-617](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L617) [peppy.html1-4651](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L4651) [app.html1-410](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L410) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)

---

## Token-Based Theme System

The app shell uses a CSS variable token system where each visual element is controlled by a named token. This allows hot-swapping of entire color schemes without reloading the page.

### Core Theme Tokens

| Token | Purpose | Default |
| --- | --- | --- |
| `--theme-bg` | App background | `#0c1526` |
| `--theme-text` | Primary text | `#e7eefc` |
| `--theme-text-secondary` | Muted text | `#9fb1d9` |
| `--theme-rail-bg` | Surface tint | `#0b1426` |
| `--theme-rail-border` | Shell border | `#2a3a58` |
| `--theme-tab-bg` | Inactive tabs | `#0f1a31` |
| `--theme-tab-active-bg` | Active tab background | `#3357d6` |
| `--theme-hero-card-bg` | Card background | `#0a122273` |
| `--theme-pill-border` | Star ratings | `#94a3b873` |

**Sources:** [theme.html130-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L130-L154) [app.html24-49](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L24-L49)

### Theme Data Flow

**Sources:** [theme.html369-376](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L369-L376) [theme.html447-452](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L447-L452) [app.html398-1050](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L398-L1050)

---

## Peppy Visual Customization System

The Peppy display implements a multi-dimensional customization system with independent controls for skins, themes, screen profiles, and font rendering.

### Customization Dimensions

**Sources:** [peppy.html413-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L461) [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

### Peppy Themes

The Peppy system defines 12 built-in color themes that control the VU meter display palette:

**Sources:** [peppy.html474-489](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L474-L489) [peppy.html1890-1928](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1890-L1928)

### Screen Profiles

Screen profiles adapt the Peppy layout to different display resolutions:

| Profile | Dimensions | Left Column | Use Case |
| --- | --- | --- | --- |
| `1280x400` | 1280×400px | 320px | Waveshare 10.1" strip |
| `1024x320` | 1024×320px | 256px | Compact strip |
| `800x480` | 800×480px | 200px | Raspberry Pi touchscreen |
| `480x320` | 480×320px | 160px | Small display |

**Implementation:** The `applyScreenProfile()` function dynamically sets CSS variables and body classes:

**Sources:** [peppy.html413-461](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L413-L461) [peppy.html79-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L79-L138)

---

## Theme Bridge Communication

The app shell and theme editor communicate via `postMessage` to enable live preview without page reloads.

### Message Protocol

**Sources:** [theme.html564-597](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L564-L597) [app.html1051-1150](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1051-L1150)

---

## Configuration Storage

The system uses a hybrid storage approach: client-side `localStorage` for instant access and backend JSON files for persistence across displays.

### Storage Architecture

**Sources:** [theme.html125-129](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L125-L129) [peppy.html513-570](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L513-L570) [src/routes/config.runtime-admin.routes.mjs209-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L231)

### Preset Data Structure

Theme presets use a versioned JSON format:

Peppy presets store complete skin configurations:

**Sources:** [theme.html180-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L203) [peppy.html1354-1449](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1354-L1449)

---

## Linked Token System

Certain tokens are automatically synchronized to maintain visual consistency. The shell border token drives multiple dependent values:

The linking happens in the `withLinkedTokens()` function:

**Sources:** [theme.html362-367](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L362-L367) [theme.html269-291](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L269-L291)

---

## Import/Export System

Both theming systems support JSON-based import/export for sharing configurations.

### Export Modal Workflow

**Sources:** [theme.html454-516](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L454-L516) [theme.html478-505](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L478-L505)

### Import Workflow

The import function normalizes legacy formats and applies the new theme atomically:

**Sources:** [theme.html518-551](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L518-L551) [theme.html180-193](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L180-L193)

---

## Live Preview Mechanism

Theme changes apply instantly via direct CSS variable manipulation without requiring page reloads:

**Sources:** [theme.html324-343](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L324-L343) [theme.html369-376](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L369-L376)

---

This overview covers the dual-theming architecture and core concepts. For implementation details, see the subsection pages on Theme System, Peppy Customization, and Responsive Design.

---

Source: https://deepwiki.com/teacherguy2020/now-playing/7-theme-and-customization
