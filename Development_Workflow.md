# Development Workflow

# Development Workflow

Relevant source files

* [diagnostics.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html)
* [scripts/diagnostics.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/diagnostics.js)

This page covers the local development workflow for the now-playing system, including setup, debugging tools, and testing patterns. The primary development tool is the diagnostics interface (`diagnostics.html`), which provides endpoint testing, live UI previews, and queue inspection capabilities.

For information about adding new API endpoints, see [Adding Custom Endpoints](/teacherguy2020/now-playing/10.2-adding-custom-endpoints). For UI extension patterns including modals and iframe communication, see [UI Extension Patterns](/teacherguy2020/now-playing/10.3-ui-extension-patterns).

---

## Development Environment Setup

The now-playing system runs as two separate servers that must both be active during development:

| Server | Port | Purpose | Start Command |
| --- | --- | --- | --- |
| API Server | 3101 | Backend Express.js application | `npm run api` |
| UI Server | 8101 | Static file server for HTML/CSS/JS | `npm run ui` |

The development workflow assumes both servers are running on `localhost`. The diagnostics interface automatically detects the correct ports by querying `/config/runtime` on startup.

**Sources:** [diagnostics.js196-199](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L196-L199) [diagnostics.js301-344](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L301-L344)

---

## The Diagnostics Interface

The diagnostics interface (`diagnostics.html`) is the primary development tool. It can be accessed standalone at `http://localhost:8101/diagnostics.html?standalone=1` or embedded in `app.html` as a tab.

### Architecture Overview

**Sources:** [diagnostics.html136-298](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L136-L298) [diagnostics.js1-99](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L1-L99) [diagnostics.js839-861](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L839-L861)

---

## Endpoint Testing

The endpoint tester card provides a searchable catalog of all API endpoints with automatic body generation for POST requests.

### Endpoint Catalog Structure

The endpoint catalog is dynamically loaded from `/config/diagnostics/endpoints` at startup. If the API is unavailable, a fallback catalog (`ENDPOINTS_FALLBACK`) is used.

Each endpoint entry contains:

| Property | Description | Example |
| --- | --- | --- |
| `name` | Display name | `/now-playing` |
| `method` | HTTP method | `GET` or `POST` |
| `path` | API path | `/now-playing` |
| `body` | Default POST body | `{ rating: 3 }` |
| `group` | Category | `Playback`, `Config`, `Queue Wizard` |

**Sources:** [diagnostics.js8-96](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L8-L96) [diagnostics.js156-185](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L156-L185) [diagnostics.js479-547](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L479-L547)

### Endpoint Favorites

Endpoints can be marked as favorites by clicking the "⭐ Favorite" button. Favorites appear in a separate `<optgroup>` at the top of the dropdown and persist across sessions in `localStorage` under the key `diagnostics:favorites:v1`.

**Sources:** [diagnostics.js100-132](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L100-L132) [diagnostics.js799-807](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L799-L807)

### Request Execution

When the "Run request" button is clicked, the `run()` function executes the request and displays the response:

**Sources:** [diagnostics.js549-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L549-L609)

### Copy as curl

The "🧪 Copy as curl" button generates a command-line curl command that replicates the current request configuration. This is useful for sharing API examples or running requests outside the browser.

**Sources:** [diagnostics.js775-797](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L775-L797)

---

## Live UI Previews

The diagnostics interface embeds five different UI views in collapsible iframe cards. Each preview has independent zoom controls and collapse state persistence.

### Preview Frame Architecture

**Sources:** [diagnostics.html179-287](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L179-L287) [diagnostics.js225-299](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L225-L299)

### Zoom Control Implementation

Each preview card has a zoom slider that scales the iframe using CSS transforms while maintaining the base viewport dimensions:

| Preview | Base Dimensions | Default Zoom | Element IDs |
| --- | --- | --- | --- |
| Live (index.html) | 1920×1080 | 55% | `#liveFrame`, `#liveZoom`, `#liveFrameScaleWrap` |
| Player (player.html) | 1280×400 | 45% | `#playerFrame`, `#playerZoom`, `#playerFrameScaleWrap` |
| Peppy (peppy.html) | 1280×400 | 60% | `#peppyFrame`, `#peppyZoom`, `#peppyFrameScaleWrap` |
| Mobile (controller.html) | 430×932 | 65% | `#mobileFrame`, `#mobileZoom`, `#mobileFrameScaleWrap` |
| Kiosk (kiosk.html) | 1280×400 | 55% | `#kioskFrame`, `#kioskZoom`, `#kioskFrameScaleWrap` |

The `applyZoom()` function applies the scale transform and updates the wrapper dimensions:

**Sources:** [diagnostics.js225-244](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L225-L244)

### Collapse State Persistence

Each preview card's collapse state is stored in `localStorage` with keys like `diagnostics:liveCardCollapsed:v1`. This ensures the UI remembers which previews you've collapsed across page reloads.

**Sources:** [diagnostics.js104-223](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L104-L223)

---

## Queue Inspector

The queue inspector displays the current MPD queue with interactive controls for playback manipulation, track reordering, and rating assignment.

### Queue Data Flow

**Sources:** [diagnostics.js411-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L411-L477) [diagnostics.js627-738](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L627-L738)

### Queue Item Rendering

Each queue item is rendered with:

1. **Thumbnail**: Album art (from `thumbUrl`) or placeholder
2. **Position indicator**: Queue position number + ▶️ for currently playing
3. **Metadata display**: Artist/title for tracks, station name for streams
4. **Favorite button**: ♥ for radio streams (not YouTube)
5. **Star rating**: 5-star UI for non-podcast tracks (when ratings enabled)
6. **Move buttons**: ↑/↓ for reordering
7. **Remove button**: Remove from queue

**Sources:** [diagnostics.js442-471](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L442-L471)

### Transport Controls Integration

The queue inspector integrates with playback controls through the `sendPlayback()` function:

| Action | API Call | Refresh Queue |
| --- | --- | --- |
| `play` | `POST /config/diagnostics/playback {"action":"play"}` | Yes |
| `pause` | `POST /config/diagnostics/playback {"action":"pause"}` | Yes |
| `next` | `POST /config/diagnostics/playback {"action":"next"}` | Yes |
| `prev` | `POST /config/diagnostics/playback {"action":"prev"}` | Yes |
| `playpos` | `POST /config/diagnostics/playback {"action":"playpos","position":N}` | Yes |
| `move` | `POST /config/diagnostics/playback {"action":"move","fromPosition":N,"toPosition":M}` | Yes |
| `remove` | `POST /config/diagnostics/playback {"action":"remove","position":N}` | Yes |
| `rate` | `POST /config/diagnostics/playback {"action":"rate","file":"...","rating":N}` | No |
| `shuffle` | `POST /config/diagnostics/playback {"action":"shuffle"}` | Yes |

**Sources:** [diagnostics.js358-374](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L358-L374) [diagnostics.js627-738](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L627-L738)

---

## Local Development Patterns

### File Structure for Development

When developing, you'll primarily work with these file categories:

| Category | Path Pattern | Hot Reload |
| --- | --- | --- |
| HTML pages | `*.html` | Yes (browser refresh) |
| JavaScript modules | `scripts/*.js` | Yes (browser refresh) |
| Stylesheets | `styles/*.css` | Yes (browser refresh) |
| Backend API | `moode-nowplaying-api.mjs` | No (requires restart) |
| Backend routes | `lib/routes/*.routes.mjs` | No (requires restart) |
| Backend services | `lib/services/*.mjs` | No (requires restart) |

**Note:** The UI server (port 8101) serves static files, so HTML/CSS/JS changes are immediately visible on browser refresh. The API server (port 3101) requires manual restart after code changes.

**Sources:** [diagnostics.html304](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L304-L304) [diagnostics.html306](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L306-L306)

### Development Workflow Loop

**Sources:** [diagnostics.js839-861](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L839-L861)

---

## Debugging Tools

### Browser DevTools Integration

The diagnostics interface works seamlessly with browser DevTools:

1. **Console logging**: Each preview iframe has its own console context
2. **Network panel**: View all API requests from the endpoint tester
3. **Elements panel**: Inspect the scaled iframe DOM structures
4. **Application panel**: View `localStorage` persistence data

### API Response Inspection

The response card (`#outputCard`) provides:

* **Pretty-printed JSON**: Automatic formatting with 2-space indentation
* **Response metadata**: HTTP status, timing, and content type
* **Image preview**: Inline display for image responses
* **Copy to clipboard**: Quick copy for sharing or documentation

**Sources:** [diagnostics.js549-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L549-L609)

### Network Analysis

The diagnostics interface displays request timing in the `#meta` element:

This helps identify slow endpoints during development.

**Sources:** [diagnostics.js583-602](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L583-L602)

---

## Testing Patterns

### Manual Testing Workflow

The diagnostics interface supports comprehensive manual testing:

**Sources:** [diagnostics.js549-609](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L549-L609) [diagnostics.js411-477](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L411-L477)

### Endpoint Validation Pattern

To validate a new or modified endpoint:

1. **Add to catalog**: Ensure it appears in `/config/diagnostics/endpoints` response
2. **Filter search**: Use the filter input to quickly find the endpoint
3. **Configure request**: Set method, path, and body
4. **Execute**: Click "Run request"
5. **Verify response**: Check JSON structure and values
6. **Copy curl**: Export as curl for documentation/examples
7. **Favorite**: Mark as favorite if frequently used

**Sources:** [diagnostics.js479-547](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L479-L547)

### UI Regression Checks

For UI changes, use the live preview cards:

1. **Baseline**: Open all relevant preview cards before making changes
2. **Modify**: Edit HTML/CSS/JS files
3. **Refresh**: Use the "Reload" button for each affected preview
4. **Compare**: Verify visual changes match expectations
5. **Zoom test**: Test at different zoom levels (35%-100%)
6. **Responsive test**: Use the mobile preview for mobile changes

**Sources:** [diagnostics.html179-287](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L179-L287) [diagnostics.js246-299](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L246-L299)

### Rating System Testing

When testing the rating system:

1. Load a queue with non-podcast tracks
2. Click stars to assign ratings (1-5)
3. Verify optimistic UI update (stars fill immediately)
4. Wait for API confirmation (`sendPlayback('rate')`)
5. Reload queue to verify persistence

**Note:** Ratings are disabled for podcast tracks and stream URLs.

**Sources:** [diagnostics.js385-398](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L385-L398) [diagnostics.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L686-L712)

---

## Persistence and State Management

The diagnostics interface persists several types of state across sessions:

| Key | Stored Data | Purpose |
| --- | --- | --- |
| `diagnostics:favorites:v1` | Set of favorite endpoint keys | Quick access to frequently used endpoints |
| `diagnostics:endpointFilter:v1` | Filter input text | Remember search term |
| `diagnostics:lastEndpoint:v1` | Last selected endpoint key | Restore endpoint on reload |
| `diagnostics:requestState:v1` | Request overrides + useTrackKey flag | Remember custom paths/bodies |
| `diagnostics:liveCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:playerCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:peppyCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:mobileCardCollapsed:v1` | Collapse state boolean | UI preference |
| `diagnostics:kioskCardCollapsed:v1` | Collapse state boolean | UI preference |

All persistence uses `localStorage` and gracefully handles errors (e.g., private browsing mode).

**Sources:** [diagnostics.js100-154](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L100-L154) [diagnostics.js200-223](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L200-L223)

---

## Advanced Features

### Endpoint Overrides

The diagnostics interface allows customizing endpoint configurations. When you change the method, path, or body for an endpoint, these overrides are stored in `diagnostics:requestState:v1` under the endpoint key:

This allows testing modified payloads without losing the default configuration.

**Sources:** [diagnostics.js820-838](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.js#L820-L838)

### Theme Integration

The diagnostics interface inherits theme tokens from the parent `app.html` when embedded as a tab. The CSS variables follow the unified token mapping system:

**Sources:** [diagnostics.html109-132](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L109-L132)

### Shell Redirect Logic

When accessed directly (not in an iframe), `diagnostics.html` redirects to `app.html?page=diagnostics.html` unless `?standalone=1` is in the URL. This ensures consistent navigation while allowing standalone development access.

**Sources:** [diagnostics.html6-22](https://github.com/teacherguy2020/now-playing/blob/8de63591/diagnostics.html#L6-L22)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/10.1-development-workflow
