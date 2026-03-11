# UI Extension Patterns

# UI Extension Patterns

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

This page documents the architectural patterns for extending the UI, including modal systems, iframe communication, theme synchronization, and state management. These patterns enable the now-playing system to maintain a consistent user experience across multiple UI surfaces while allowing independent development of each interface.

For information about creating new API endpoints, see [Adding Custom Endpoints](/teacherguy2020/now-playing/10.2-adding-custom-endpoints). For development workflow and debugging, see [Development Workflow](/teacherguy2020/now-playing/10.1-development-workflow).

---

## Modal System Architecture

The now-playing system implements a consistent modal pattern across all interfaces (app shell, controller, displays) using a fixed-position overlay approach with aria attributes for accessibility.

### Standard Modal Structure

All modals follow a common HTML structure pattern:

The modal visibility is controlled by adding/removing an `open` class, which triggers CSS display changes. This pattern appears in:

* Queue album modal: [app.html386-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L386-L394)
* Album detail modal: [controller.html108-110](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L108-L110)
* Queue inspect modal: [controller-now-playing.html379-382](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L379-L382)
* Export modal: [peppy.html184-195](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L184-L195)

**Sources:** [app.html386-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L386-L394) [controller.html108-124](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L108-L124) [controller-now-playing.html376-395](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L376-L395) [peppy.html184-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L184-L203)

### Modal Lifecycle Diagram

**Sources:** [controller-now-playing.html376-439](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L376-L439) [peppy.html196-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L196-L203)

### Modal State Management Pattern

The system uses a common pattern for managing modal state:

| State Property | Purpose | Implementation |
| --- | --- | --- |
| `aria-hidden` | Screen reader visibility | Toggled to `"true"`/`"false"` |
| `.open` class | Visual display | Added to container for `display: flex` |
| `body.modal-open` | Background scroll lock | Prevents scrolling behind modal |
| Focus trap | Keyboard accessibility | Tab key contained within modal |

The typical JavaScript pattern for modal control:

**Sources:** [controller-now-playing.html370-371](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L370-L371) [app.html386-394](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L386-L394)

### Modal Backdrop and Z-Index Strategy

Modals use fixed positioning with high z-index values to ensure proper layering:

| Layer | Z-Index | Elements |
| --- | --- | --- |
| Base content | 1-10 | Normal page content |
| Playback controls | 5590-5600 | Transport buttons in controller-now-playing |
| Personnel panel | 7000 | Artist details overlay |
| Album modal | 9000 | Album track listings |
| Queue modal | 9100 | Queue inspector |
| Export modal | 9999 | JSON export dialogs |

This hierarchy is defined in [controller-now-playing.html350](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L350-L350) [controller-now-playing.html376](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L376-L376) [controller-now-playing.html379](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L379-L379) and [peppy.html147](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L147-L147)

**Sources:** [controller-now-playing.html344-382](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L344-L382) [peppy.html147](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L147-L147)

---

## iframe Communication Patterns

The app shell architecture uses iframes to embed different UI pages while maintaining centralized control over theme and state. Two primary communication patterns are used: theme bridge and display routing.

### Theme Bridge Pattern

The theme bridge enables live theme updates from `theme.html` to propagate to the app shell and all embedded pages without page reload.

**Sources:** [app.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L600) [theme.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L500)

### Theme Bridge Implementation

The parent window (app.html) listens for theme update messages:

The embedded page (theme.html) posts updates:

This pattern is implemented in [theme.html334-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L334-L386) and consumed in the app shell.

**Sources:** [theme.html334-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L334-L386) [app.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L600)

### Display Router Pattern

The `display.html` page acts as a smart router that loads different UI pages based on server-side configuration, enabling moOde display mode switching without modifying `.xinitrc` files.

**Sources:** [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [src/routes/config.runtime-admin.routes.mjs209-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L231)

### Display Router Implementation

The router fetches the last-pushed profile and constructs the appropriate iframe URL:

From [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56):

**Sources:** [display.html14-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L14-L56)

### iframe Resize Pattern

The app shell dynamically resizes iframes to match their content height, eliminating scrollbars for embedded pages:

The implementation uses `MutationObserver` and `ResizeObserver` to track content changes:

**Sources:** [app.html409-470](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L409-L470)

---

## State Management Patterns

The UI uses multiple state management strategies depending on the scope and persistence requirements.

### localStorage Persistence Pattern

Configuration and preferences use localStorage with versioned keys to enable schema evolution:

| Storage Key | Purpose | Scope |
| --- | --- | --- |
| `peppy.presets.v1` | Peppy skin presets | User-created profiles |
| `peppy.screenProfile` | Screen dimension selection | Display size |
| `player.profile.size` | Player render size | Alternative key |
| `nowplaying.themeTokens.v1` | Theme color tokens | Global theme |
| `nowplaying.themePresets.v1` | Saved themes | User theme library |
| `nowplaying.themeActivePreset.v1` | Current theme name | Active selection |

The versioned key pattern allows schema changes:

When introducing breaking changes, increment the version: `peppy.presets.v2`. The old data remains accessible for migration.

**Sources:** [peppy.html567-575](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L567-L575) [theme.html126-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L126-L128)

### Preset System Architecture

Both `peppy.html` and `theme.html` implement a preset system for saving/loading user configurations:

**Sources:** [peppy.html567-635](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L567-L635) [theme.html214-250](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L214-L250)

### Preset Lifecycle Example

From [theme.html194-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L194-L243):

**Sources:** [theme.html214-250](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L214-L250) [peppy.html567-635](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L567-L635)

### Polling and Optimistic Updates

The controller and now-playing interfaces use optimistic UI updates for ratings and favorites to provide immediate feedback while API requests complete.

**Sources:** [controller-now-playing.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L500) [app.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L600)

### Optimistic Update Implementation

The pattern stores pending changes and reconciles them on the next poll:

**Sources:** [controller-now-playing.html1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L700)

---

## Page Registration and Routing

The app shell validates embedded pages and manages tab navigation using a whitelist pattern.

### Valid Page Whitelist

From [app.html399](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L399):

This prevents loading arbitrary pages into the iframe. The shell validates URLs before loading:

**Sources:** [app.html399](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L399)

### Tab Navigation Pattern

The shell uses URL query parameters to control which page loads in the iframe:

**Sources:** [app.html399-470](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L470)

### Tab Click Handler Pattern

Tab clicks update both the iframe and the URL without page reload:

**Sources:** [app.html399-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L399-L600)

---

## Responsive Design Patterns

The UI implements several responsive patterns to adapt to different screen sizes and form factors.

### Phone UI Mode Detection

Multiple pages detect narrow screens and apply a `phone-ui` class to enable mobile-optimized layouts:

This pattern is used in [controller-now-playing.html77-333](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L77-L333) to switch between desktop and mobile grid layouts.

**Sources:** [controller-now-playing.html77-333](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L77-L333) [styles/hero.css1-62](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L1-L62)

### Grid Layout Transformation

The phone UI mode transforms layouts from horizontal to vertical grids:

**Sources:** [controller-now-playing.html88-128](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L88-L128)

### Kiosk Mode Pattern

The controller implements a landscape kiosk mode for dedicated displays (1280×400 Waveshare screens):

The kiosk layout uses CSS Grid to create a three-column interface optimized for landscape displays:

**Sources:** [controller.html134-184](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller.html#L134-L184)

---

## Component Communication Patterns

### Event Bus Pattern (Implicit)

While the codebase doesn't use a formal event bus library, it implements event-driven communication using native DOM events and `postMessage`:

| Communication Type | Mechanism | Use Case |
| --- | --- | --- |
| Parent → iframe | `iframe.contentWindow.postMessage()` | Theme updates |
| iframe → Parent | `window.parent.postMessage()` | State changes |
| Component → Component | Custom DOM events | UI interactions |
| Component → API | `fetch()` with polling | Data sync |

**Sources:** [theme.html334-386](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L334-L386) [app.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L600)

### Custom Event Pattern

Components fire custom events for loosely-coupled communication:

This pattern is used implicitly throughout the codebase for component coordination.

**Sources:** [controller-now-playing.html1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L700) [peppy.html1-3000](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L3000)

---

## Summary Table

| Pattern | Primary Files | Key Abstractions |
| --- | --- | --- |
| Modal System | app.html, controller.html, controller-now-playing.html | `.open` class, `aria-hidden`, z-index hierarchy |
| Theme Bridge | theme.html, app.html | `postMessage()`, CSS custom properties, localStorage sync |
| Display Router | display.html | Profile-based routing, iframe src switching |
| Preset System | peppy.html, theme.html | Versioned localStorage, JSON import/export |
| Optimistic Updates | controller-now-playing.html | Pending state, reconciliation on poll |
| Responsive Grids | controller-now-playing.html, hero.css | `.phone-ui` class, media queries, CSS Grid areas |
| Page Validation | app.html | VALID whitelist Set, tab routing |

**Sources:** [app.html1-600](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L1-L600) [theme.html1-500](https://github.com/teacherguy2020/now-playing/blob/8de63591/theme.html#L1-L500) [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [peppy.html1-3000](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L1-L3000) [controller-now-playing.html1-700](https://github.com/teacherguy2020/now-playing/blob/8de63591/controller-now-playing.html#L1-L700) [styles/hero.css1-62](https://github.com/teacherguy2020/now-playing/blob/8de63591/styles/hero.css#L1-L62)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/10.3-ui-extension-patterns
