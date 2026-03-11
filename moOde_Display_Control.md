# moOde Display Control

# moOde Display Control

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

This page documents the system for remotely controlling what moOde's local display shows. It covers display mode switching, SSH-based `.xinitrc` modification, the display router architecture, and the profile persistence mechanism. For customizing the Peppy VU meter display itself, see [Peppy Bridge Display](/teacherguy2020/now-playing/2.3-peppy-bridge-display). For kiosk layout design, see [Kiosk Mode](/teacherguy2020/now-playing/2.5-kiosk-mode).

---

## Overview

The now-playing system can take control of moOde's local Chromium browser to display different interfaces. Instead of showing moOde's native web UI, the moOde box can show:

* **Peppy Bridge** - VU meter display with now-playing metadata
* **Player** - Now-playing display with transport controls
* **Index** - Full now-playing web UI
* **Kiosk** - Library browser (configured separately)
* **moOde** - Native moOde web UI (fallback)

The system uses a router page (`display.html`) that moOde's Chromium loads, which then reads a stored profile to determine which interface to render.

**Sources:** [README.md32-54](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L54)

---

## System Architecture

**Sources:** [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60) [src/routes/config.runtime-admin.routes.mjs209-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L278) [README.md32-67](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L67)

---

## Display Modes

| Mode | Page Loaded | URL Pattern | Use Case |
| --- | --- | --- | --- |
| **peppy** | `peppy.html?kiosk=1&skin=...&theme=...` | With skin/theme params | VU meter + now-playing display |
| **player** | `player-render.html?kiosk=1&size=...` | With size param | Simplified now-playing display |
| **index** | `index.html?kiosk=1` | Minimal params | Full web UI on local display |
| **moode** | `http://moode.local/index.php` | External redirect | Native moOde interface |

The mode is determined by the `displayMode` field in the stored profile.

**Sources:** [display.html20-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L20-L56) [src/routes/config.runtime-admin.routes.mjs248](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L248-L248)

---

## Initial Setup

### Configure moOde Local Display URL

In moOde's web interface:

1. Navigate to **Configure → Peripherals → Local display**
2. Set **Web UI target URL** to: `http://<NOW_PLAYING_HOST>:8101/display.html?kiosk=1`
3. Click **Update peripherals**

This configures moOde's Chromium to load the display router on startup.

**Verification commands** (run on moOde host):

**Sources:** [README.md32-54](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L54)

---

## Display Control UI Locations

### App Shell (app.html)

The main dashboard provides display control buttons in the top navigation bar:

* **Push skin to moOde** - Visible when on Displays tab, pushes current Peppy configuration
* **Show moOde UI** - Switches display to native moOde interface
* **Show Player on moOde** - Switches display to player mode
* **Refresh moOde Display** - Forces Chromium reload

These buttons appear conditionally based on the active tab and runtime configuration.

**Sources:** [app.html359-365](https://github.com/teacherguy2020/now-playing/blob/8de63591/app.html#L359-L365)

### Peppy Page (peppy.html)

The Peppy customization interface includes:

* **Push skin to moOde** - Saves current skin/theme and triggers display switch

Located in the skin operations toolbar.

**Sources:** [peppy.html258](https://github.com/teacherguy2020/now-playing/blob/8de63591/peppy.html#L258-L258)

---

## Push Operation Flow

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278) [display.html15-56](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L15-L56)

---

## Display Router Implementation

The router page `display.html` is a minimal HTML file that:

1. Fetches the last display profile from `/peppy/last-profile`
2. Extracts the `displayMode` field
3. Constructs the appropriate iframe `src` URL
4. Loads the target page in a fullscreen iframe

**Router logic:**

The `?ts=` parameter prevents browser caching.

**Sources:** [display.html1-60](https://github.com/teacherguy2020/now-playing/blob/8de63591/display.html#L1-L60)

---

## Profile Storage Structure

Profiles are persisted in `data/peppy-last-push.json` as JSON objects.

**Profile schema:**

| Field | Type | Description |
| --- | --- | --- |
| `url` | String | Full display URL (for fallback redirects) |
| `displayMode` | String | Mode identifier: `peppy`, `player`, `index`, `moode` |
| `skin` | String | Peppy skin name (used if displayMode=peppy) |
| `theme` | String | Peppy theme name |
| `meterType` | String | `circular` or `linear` |
| `fontMode` | String | Font rendering mode |
| `fontSize` | String | Font size preset: `s`, `m`, `l`, `xl` |
| `linearStyle` | String | Linear meter style variant |
| `linearSize` | String | Linear meter size |
| `playerSize` | String | Player dimensions (e.g., `1280x400`) |
| `normalization` | Number | VU meter sensitivity normalization |
| `ts` | Number | Unix timestamp of last update |

**Default values** (merged if fields missing):

**Sources:** [src/routes/config.runtime-admin.routes.mjs236-271](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L236-L271)

---

## API Endpoints

### GET /peppy/last-profile

Retrieves the current display profile.

**Response:**

Returns `{ ok: true, profile: null }` if no profile has been saved.

**Sources:** [src/routes/config.runtime-admin.routes.mjs209-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L209-L217)

---

### GET /peppy/live

Redirects to the current display URL stored in the profile. Falls back to `http://<host>:8101/display.html?kiosk=1` if no profile exists.

**Use case:** Provides a stable URL for moOde's local display configuration that always resolves to the correct display regardless of mode changes.

**Sources:** [src/routes/config.runtime-admin.routes.mjs219-231](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L219-L231)

---

### POST /peppy/last-profile

Saves a new display profile. Requires `trackKey` authentication.

**Request body:**

All fields are optional. The endpoint merges incoming fields with the existing profile.

**Response:**

**Sources:** [src/routes/config.runtime-admin.routes.mjs233-278](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L233-L278)

---

## SSH-Based Display Updates

The system uses SSH commands to modify moOde's configuration:

1. **Update `.xinitrc`** - Modifies the Chromium `--app=` URL
2. **Update SQLite config** - Uses `moodeutl` to update `cfg_system.local_display_url`
3. **Reload browser** - Sends signals to Chromium or uses `xdotool` to trigger reload

These operations require SSH access configured in `now-playing.config.json`:

**SSH connectivity verification:**

The system provides a runtime check endpoint to verify SSH access and path existence before attempting display operations.

**Sources:** [src/routes/config.runtime-admin.routes.mjs130-148](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.runtime-admin.routes.mjs#L130-L148) [README.md32-67](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L32-L67)

---

## Troubleshooting

### Display not updating after push

1. Verify SSH connectivity: Check runtime verification in Config tab
2. Check profile was saved: `curl http://localhost:3101/peppy/last-profile`
3. Verify moOde's local display URL: `sqlite3 /var/local/www/db/moode-sqlite3.db "SELECT value FROM cfg_system WHERE param='local_display_url';"`
4. Check Chromium is running with correct URL: `pgrep -af chromium-browser`

### Display shows wrong mode

1. Clear browser cache on moOde: `rm -rf /home/moode/.cache/chromium/`
2. Force profile resave from UI
3. Check `data/peppy-last-push.json` on API host for correct `displayMode`

### VU meters not moving in Peppy mode

This is a PeppyMeter configuration issue, not a display control issue. See [Peppy Bridge Display](/teacherguy2020/now-playing/2.3-peppy-bridge-display) for VU meter troubleshooting.

**Sources:** [README.md49-76](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L49-L76) [docs/15-moode-remote-display-blanking-fix.md1-47](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md#L1-L47)

---

## Integration with Wake-on-Play

moOde's watchdog can wake the display when playback starts. The system has been patched to query `/now-playing` instead of moOde's native command API to prevent false-positive wakes when using external display URLs.

See [moOde Remote Display Blanking Fix](/teacherguy2020/now-playing/6.3-moode-display-control) for details on the watchdog patch.

**Sources:** [docs/15-moode-remote-display-blanking-fix.md1-47](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md#L1-L47)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/6.3-moode-display-control
