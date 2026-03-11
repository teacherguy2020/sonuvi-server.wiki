# Adding Custom Endpoints

# Adding Custom Endpoints

Relevant source files

* [moode-nowplaying-api.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs)
* [src/routes/config.diagnostics.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs)

This document guides developers through the process of creating new API endpoints in the now-playing backend. It covers the route module architecture, registration patterns, dependency injection, authentication, and best practices for extending the API.

For information about the overall backend architecture and existing endpoints, see [API Architecture](/teacherguy2020/now-playing/8.1-api-architecture). For a complete reference of existing endpoints, see [API Endpoints Reference](/teacherguy2020/now-playing/8.5-api-endpoints-reference).

---

## Route Module Architecture

The now-playing API uses a modular route organization pattern where endpoints are grouped into separate route files that export registration functions. This pattern keeps the main API file lean and organizes endpoints by functional area.

**Diagram: Route Module System**

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) [src/routes/config.diagnostics.routes.mjs170-171](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L171)

---

## File Organization

Route modules follow a consistent file naming and location pattern:

| Route Type | File Pattern | Example |
| --- | --- | --- |
| Top-level features | `src/routes/{feature}.routes.mjs` | `rating.routes.mjs` |
| Config subsections | `src/routes/config.{subsection}.routes.mjs` | `config.diagnostics.routes.mjs` |
| Nested modules | `src/routes/{parent}-{child}.routes.mjs` | `podcasts-episodes.routes.mjs` |
| Aggregator | `src/routes/{parent}.routes.index.mjs` | `config.routes.index.mjs` |

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220)

---

## Route Registration Pattern

All route modules export a single registration function that accepts the Express app instance and a dependencies object.

**Diagram: Route Registration Flow**

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) [src/routes/config.diagnostics.routes.mjs170-171](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L171)

**Basic Route Module Template:**

**Sources:** [src/routes/config.diagnostics.routes.mjs170-198](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L198) [src/routes/config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L249)

---

## Dependency Injection

Dependencies are passed to route modules via the `deps` object in the registration function. This pattern allows route modules to access shared functionality without tight coupling.

**Common Dependencies:**

| Dependency | Type | Purpose | Example Usage |
| --- | --- | --- | --- |
| `requireTrackKey` | Function | Authentication guard | `if (!requireTrackKey(req, res)) return;` |
| `getRatingForFile` | Function | Read MPD sticker rating | `const rating = await getRatingForFile(file);` |
| `setRatingForFile` | Function | Write MPD sticker rating | `await setRatingForFile(file, 4);` |
| `getYoutubeQueueHint` | Function | Get cached YouTube metadata | `const hint = getYoutubeQueueHint(url);` |
| `getAlexaWasPlaying` | Function | Get Alexa state snapshot | `const wp = getAlexaWasPlaying();` |

**Sources:** [src/routes/config.diagnostics.routes.mjs171](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L171-L171) [src/routes/config.diagnostics.routes.mjs854](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L854-L854) [src/routes/config.diagnostics.routes.mjs1034](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L1034-L1034)

**Defining Dependencies in Main API:**

In `moode-nowplaying-api.mjs`, you'll need to add your new dependencies to the deps object passed to route registration functions. Look for the pattern where existing routes are registered:

**Sources:** [src/routes/config.diagnostics.routes.mjs170-171](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L171)

---

## Authentication Pattern

All authenticated endpoints must call `requireTrackKey(req, res)` as the first action in the handler. This function returns `false` and sends a 403 response if authentication fails, allowing early return.

**Authentication Flow:**

**Sources:** [src/routes/config.diagnostics.routes.mjs244](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L244-L244) [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054)

The `requireTrackKey` function checks for the track key in two locations:

* Query parameter: `?k=your-track-key`
* HTTP header: `X-Track-Key: your-track-key`

If `TRACK_KEY` is not configured in the environment, authentication is bypassed (returns `true`).

**Sources:** [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054)

---

## Standard Response Patterns

All endpoints should follow consistent response patterns for success and error cases.

**Success Response:**

**Error Response Patterns:**

| Error Type | Status Code | Pattern |
| --- | --- | --- |
| Validation error | 400 | `{ ok: false, error: 'param is required' }` |
| Authentication failure | 403 | Handled by `requireTrackKey` |
| Feature disabled | 403 | `{ ok: false, error: 'Feature is disabled' }` |
| Not found | 404 | `{ ok: false, error: 'Resource not found' }` |
| Dependency missing | 501 | `{ ok: false, error: 'dependency not wired' }` |
| Unexpected error | 500 | `{ ok: false, error: e?.message || String(e) }` |

**Sources:** [src/routes/config.diagnostics.routes.mjs245-248](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L245-L248) [src/routes/config.diagnostics.routes.mjs252-256](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L252-L256) [src/routes/config.diagnostics.routes.mjs872-873](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L872-L873)

**Error Handling Template:**

**Sources:** [src/routes/config.diagnostics.routes.mjs487-528](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L487-L528) [src/routes/config.diagnostics.routes.mjs870-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L870-L883)

---

## Complete Example: Adding a Playlist Stats Endpoint

This example demonstrates creating a new endpoint that returns statistics about saved playlists.

**Step 1: Create Route Module File**

Create `src/routes/playlist-stats.routes.mjs`:

**Step 2: Register in Main API File**

In `moode-nowplaying-api.mjs`, add the import at the top with other route imports:

Then register the routes after the app is created (around line 417-420):

**Step 3: Restart API Server**

**Sources:** [moode-nowplaying-api.mjs212-220](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L212-L220) [src/routes/config.diagnostics.routes.mjs170-198](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L170-L198) [moode-nowplaying-api.mjs18](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L18-L18)

---

## Request Parameter Patterns

**Query Parameters (GET requests):**

**Sources:** [src/routes/config.diagnostics.routes.mjs254](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L254-L254) [src/routes/config.diagnostics.routes.mjs827-828](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L827-L828)

**Body Parameters (POST requests):**

**Sources:** [src/routes/config.diagnostics.routes.mjs340](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L340-L340) [src/routes/config.diagnostics.routes.mjs490](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L490-L490)

---

## Working with MPD Commands

The diagnostics routes demonstrate common patterns for executing MPD commands via `mpc`.

**Diagram: MPD Command Execution Pattern**

**Sources:** [src/routes/config.diagnostics.routes.mjs259-268](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L259-L268) [src/routes/config.diagnostics.routes.mjs348-350](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L348-L350)

**Common MPC Command Patterns:**

**Sources:** [src/routes/config.diagnostics.routes.mjs259-268](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L259-L268) [src/routes/config.diagnostics.routes.mjs348-350](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L348-L350) [src/routes/config.diagnostics.routes.mjs491-498](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L491-L498) [src/routes/config.diagnostics.routes.mjs813-814](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L813-L814)

---

## Configuration File Access

Some endpoints may need to read or modify the runtime configuration file.

**Sources:** [src/routes/config.diagnostics.routes.mjs172](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L172-L172) [src/routes/config.diagnostics.routes.mjs189-197](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L189-L197)

---

## SSH Command Execution

For operations that require SSH access to the moOde host (e.g., executing `moodeutl`, controlling systemd services):

**Sources:** [src/routes/config.diagnostics.routes.mjs128-132](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L128-L132) [src/routes/config.diagnostics.routes.mjs390-392](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L390-L392) [src/routes/config.diagnostics.routes.mjs421-426](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L421-L426)

---

## Testing Your Endpoint

**Using the Diagnostics Interface:**

The diagnostics UI ([diagnostics.html](/teacherguy2020/now-playing/9.3-diagnostics-interface)) provides a live API testing tool at `http://your-pi:8101/diagnostics.html`.

**Manual Testing with curl:**

**Checking API Logs:**

**Sources:** [moode-nowplaying-api.mjs18](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L18-L18) [moode-nowplaying-api.mjs2046-2054](https://github.com/teacherguy2020/now-playing/blob/8de63591/moode-nowplaying-api.mjs#L2046-L2054)

---

## Best Practices

**Input Validation:**

* Always validate and sanitize inputs
* Use `String().trim()` for string parameters
* Use `Number.isFinite()` to validate numeric inputs
* Clamp numeric values to reasonable ranges

**Sources:** [src/routes/config.diagnostics.routes.mjs254-256](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L254-L256) [src/routes/config.diagnostics.routes.mjs827-828](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L827-L828)

**Error Messages:**

* Be specific about what's wrong ("album is required" not "bad request")
* Don't expose internal details in production error messages
* Use `e?.message || String(e)` for exception messages

**Sources:** [src/routes/config.diagnostics.routes.mjs256](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L256-L256) [src/routes/config.diagnostics.routes.mjs290](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L290-L290)

**Resource Limits:**

* Set `maxBuffer` on exec operations to prevent memory issues
* Set `timeout` on SSH and long-running commands
* Limit result set sizes (e.g., max 100 playlists)

**Sources:** [src/routes/config.diagnostics.routes.mjs263](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L263-L263) [src/routes/config.diagnostics.routes.mjs131](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L131-L131)

**Async/Await:**

* Always use `async` handlers for routes with I/O
* Use `try/catch` to handle promise rejections
* Early return on validation failures

**Sources:** [src/routes/config.diagnostics.routes.mjs242-249](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L249)

**HTTP Methods:**

* Use GET for read-only operations
* Use POST for operations with side effects
* Use appropriate status codes (400, 403, 404, 500, 501)

**Sources:** [src/routes/config.diagnostics.routes.mjs242](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L242-L242) [src/routes/config.diagnostics.routes.mjs337](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.diagnostics.routes.mjs#L337-L337)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/10.2-adding-custom-endpoints
