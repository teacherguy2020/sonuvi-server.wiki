## Purpose and Scope

This page documents the system for remotely controlling what moOde's local display shows. It covers display mode switching, SSH-based `.xinitrc` modification, the display router architecture, and the profile persistence mechanism. For customizing the Peppy VU meter display itself, see [Peppy Bridge Display](#2.3). For kiosk layout design, see [Kiosk Mode](#2.5).

---

## Overview

The now-playing system can take control of moOde's local Chromium browser to display different interfaces. Instead of showing moOde's native web UI, the moOde box can show:

- **Peppy Bridge** - VU meter display with now-playing metadata
- **Player** - Now-playing display with transport controls
- **Index** - Full now-playing web UI
- **Kiosk** - Library browser (configured separately)
- **moOde** - Native moOde web UI (fallback)

The system uses a router page (`display.html`) that moOde's Chromium loads, which then reads a stored profile to determine which interface to render.

**Sources:** [README.md:32-54]()

---

## System Architecture

```mermaid
graph TB
    subgraph "Now-Playing Host :8101 / :3101"
        AppUI["app.html<br/>Display control buttons"]
        PeppyUI["peppy.html<br/>Push skin to moOde button"]
        DisplayRouter["display.html<br/>Smart router page"]
        ProfileAPI["/peppy/last-profile<br/>GET + POST"]
        ProfileStore[("data/peppy-last-push.json<br/>Profile storage")]
        SSHRoutes["/config/runtime/*<br/>SSH command execution"]
    end
    
    subgraph "moOde Host"
        Chromium["Chromium kiosk browser"]
        Xinitrc["/home/moode/.xinitrc<br/>Chromium startup config"]
        MoodeDB["moOde SQLite<br/>cfg_system table"]
    end
    
    subgraph "Rendered Pages"
        PeppyPage["peppy.html?kiosk=1"]
        PlayerPage["player-render.html?kiosk=1"]
        IndexPage["index.html?kiosk=1"]
        MoodePage["http://moode.local/index.php"]
    end
    
    AppUI -->|"1. Click Show Player"| ProfileAPI
    PeppyUI -->|"1. Click Push skin"| ProfileAPI
    ProfileAPI -->|"2. Save profile"| ProfileStore
    ProfileAPI -->|"3. SSH modify"| SSHRoutes
    SSHRoutes -->|"4. Update --app URL"| Xinitrc
    SSHRoutes -->|"5. Update moodeutl"| MoodeDB
    Xinitrc -->|"6. Restart/reload"| Chromium
    Chromium -->|"7. Load"| DisplayRouter
    DisplayRouter -->|"8. Fetch profile"| ProfileAPI
    ProfileAPI -->|"9. Read"| ProfileStore
    DisplayRouter -->|"10. Route to mode"| PeppyPage
    DisplayRouter -->|"10. Route to mode"| PlayerPage
    DisplayRouter -->|"10. Route to mode"| IndexPage
    DisplayRouter -->|"10. Route to mode"| MoodePage
```

**Sources:** [display.html:1-60](), [src/routes/config.runtime-admin.routes.mjs:209-278](), [README.md:32-67]()

---

## Display Modes

| Mode | Page Loaded | URL Pattern | Use Case |
|------|-------------|-------------|----------|
| **peppy** | `peppy.html?kiosk=1&skin=...&theme=...` | With skin/theme params | VU meter + now-playing display |
| **player** | `player-render.html?kiosk=1&size=...` | With size param | Simplified now-playing display |
| **index** | `index.html?kiosk=1` | Minimal params | Full web UI on local display |
| **moode** | `http://moode.local/index.php` | External redirect | Native moOde interface |

The mode is determined by the `displayMode` field in the stored profile.

**Sources:** [display.html:20-56](), [src/routes/config.runtime-admin.routes.mjs:248]()

---

## Initial Setup

### Configure moOde Local Display URL

In moOde's web interface:

1. Navigate to **Configure → Peripherals → Local display**
2. Set **Web UI target URL** to: `http://<NOW_PLAYING_HOST>:8101/display.html?kiosk=1`
3. Click **Update peripherals**

This configures moOde's Chromium to load the display router on startup.

**Verification commands** (run on moOde host):

```bash
# Check xinitrc for the URL
grep -E -- '--app=' /home/moode/.xinitrc

# Check running Chromium process
pgrep -af "chromium-browser.*--app="
```

**Sources:** [README.md:32-54]()

---

## Display Control UI Locations

### App Shell (app.html)

The main dashboard provides display control buttons in the top navigation bar:

- **Push skin to moOde** - Visible when on Displays tab, pushes current Peppy configuration
- **Show moOde UI** - Switches display to native moOde interface
- **Show Player on moOde** - Switches display to player mode
- **Refresh moOde Display** - Forces Chromium reload

These buttons appear conditionally based on the active tab and runtime configuration.

**Sources:** [app.html:359-365]()

### Peppy Page (peppy.html)

The Peppy customization interface includes:

- **Push skin to moOde** - Saves current skin/theme and triggers display switch

Located in the skin operations toolbar.

**Sources:** [peppy.html:258]()

---

## Push Operation Flow

```mermaid
sequenceDiagram
    participant UI as "User clicks Push button"
    participant JS as "Frontend JavaScript"
    participant ProfileAPI as "/peppy/last-profile"
    participant Store as "peppy-last-push.json"
    participant SSH as "SSH Routes"
    participant Moode as "moOde .xinitrc"
    participant Chrome as "Chromium Browser"
    participant Router as "display.html"
    
    UI->>JS: Click "Show Player"
    JS->>ProfileAPI: POST {displayMode: "player", playerSize: "1280x400"}
    ProfileAPI->>Store: Write merged profile + timestamp
    ProfileAPI-->>JS: {ok: true, profile: {...}}
    JS->>SSH: POST /config/moode/update-display
    SSH->>Moode: ssh moode@host 'modify .xinitrc --app=...'
    SSH->>Moode: moodeutl -u local_display_url=...
    SSH->>Chrome: SIGHUP or xdotool reload
    Chrome->>Router: Load display.html?kiosk=1
    Router->>ProfileAPI: GET /peppy/last-profile
    ProfileAPI->>Store: Read profile
    ProfileAPI-->>Router: {ok: true, profile: {displayMode: "player"}}
    Router->>Router: Route to player-render.html
```

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278](), [display.html:15-56]()

---

## Display Router Implementation

The router page `display.html` is a minimal HTML file that:

1. Fetches the last display profile from `/peppy/last-profile`
2. Extracts the `displayMode` field
3. Constructs the appropriate iframe `src` URL
4. Loads the target page in a fullscreen iframe

**Router logic:**

```javascript
// Simplified from display.html:15-56
const api = `${location.protocol}//${host}:3101`;
const r = await fetch(`${api}/peppy/last-profile`, { cache: 'no-store' });
const profile = (await r.json())?.profile || {};
const mode = profile?.displayMode || 'peppy';

if (mode === 'moode') {
  iframe.src = 'http://moode.local/index.php';
} else if (mode === 'player') {
  iframe.src = `player-render.html?kiosk=1&size=${profile.playerSize}&ts=${Date.now()}`;
} else if (mode === 'index') {
  iframe.src = `index.html?kiosk=1&ts=${Date.now()}`;
} else {
  // Default to peppy
  iframe.src = `peppy.html?kiosk=1&skin=${profile.skin}&theme=${profile.theme}&ts=${Date.now()}`;
}
```

The `?ts=` parameter prevents browser caching.

**Sources:** [display.html:1-60]()

---

## Profile Storage Structure

Profiles are persisted in `data/peppy-last-push.json` as JSON objects.

**Profile schema:**

| Field | Type | Description |
|-------|------|-------------|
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

```javascript
{
  url: 'http://10.0.0.233:8101/display.html?kiosk=1',
  skin: 'blue-1280',
  theme: 'midnight-blue',
  meterType: 'circular',
  fontMode: 'ui-sans',
  fontSize: 'm',
  displayMode: 'peppy',
  playerSize: '1280x400',
  normalization: 100
}
```

**Sources:** [src/routes/config.runtime-admin.routes.mjs:236-271]()

---

## API Endpoints

### GET /peppy/last-profile

Retrieves the current display profile.

**Response:**

```json
{
  "ok": true,
  "profile": {
    "url": "http://10.0.0.233:8101/display.html?kiosk=1",
    "displayMode": "peppy",
    "skin": "blue-1280",
    "theme": "midnight-blue",
    "playerSize": "1280x400",
    "ts": 1709395200000
  }
}
```

Returns `{ ok: true, profile: null }` if no profile has been saved.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:209-217]()

---

### GET /peppy/live

Redirects to the current display URL stored in the profile. Falls back to `http://<host>:8101/display.html?kiosk=1` if no profile exists.

**Use case:** Provides a stable URL for moOde's local display configuration that always resolves to the correct display regardless of mode changes.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:219-231]()

---

### POST /peppy/last-profile

Saves a new display profile. Requires `trackKey` authentication.

**Request body:**

```json
{
  "url": "http://10.0.0.233:8101/display.html?kiosk=1",
  "displayMode": "player",
  "playerSize": "1280x400",
  "skin": "blue-1280",
  "theme": "midnight-blue"
}
```

All fields are optional. The endpoint merges incoming fields with the existing profile.

**Response:**

```json
{
  "ok": true,
  "profile": {
    "url": "http://10.0.0.233:8101/display.html?kiosk=1",
    "displayMode": "player",
    "playerSize": "1280x400",
    "skin": "blue-1280",
    "theme": "midnight-blue",
    "ts": 1709395200000
  }
}
```

**Sources:** [src/routes/config.runtime-admin.routes.mjs:233-278]()

---

## SSH-Based Display Updates

The system uses SSH commands to modify moOde's configuration:

1. **Update `.xinitrc`** - Modifies the Chromium `--app=` URL
2. **Update SQLite config** - Uses `moodeutl` to update `cfg_system.local_display_url`
3. **Reload browser** - Sends signals to Chromium or uses `xdotool` to trigger reload

These operations require SSH access configured in `now-playing.config.json`:

```json
{
  "moode": {
    "sshHost": "10.0.0.254",
    "sshUser": "moode"
  }
}
```

**SSH connectivity verification:**

The system provides a runtime check endpoint to verify SSH access and path existence before attempting display operations.

**Sources:** [src/routes/config.runtime-admin.routes.mjs:130-148](), [README.md:32-67]()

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

This is a PeppyMeter configuration issue, not a display control issue. See [Peppy Bridge Display](#2.3) for VU meter troubleshooting.

**Sources:** [README.md:49-76](), [docs/15-moode-remote-display-blanking-fix.md:1-47]()

---

## Integration with Wake-on-Play

moOde's watchdog can wake the display when playback starts. The system has been patched to query `/now-playing` instead of moOde's native command API to prevent false-positive wakes when using external display URLs.

See [moOde Remote Display Blanking Fix](#6.3) for details on the watchdog patch.

**Sources:** [docs/15-moode-remote-display-blanking-fix.md:1-47]()

# Theme & Customization




## Purpose and Scope

This page provides an overview of the theming and visual customization systems in the now-playing application. The system supports two distinct customization domains: the **app shell theme** (controlled via `theme.html`) and the **Peppy display theme** (controlled via `peppy.html`). Both use token-based architectures with live preview capabilities.

For detailed information on specific subsystems:
- **Shell token editor and CSS variable system**: See [Theme System](#7.1)
- **Peppy skins, VU meters, and display profiles**: See [Peppy Customization](#7.2)
- **Responsive layouts and viewport adaptation**: See [Responsive Design](#7.3)

---

## Architecture Overview

The now-playing system implements a dual-theming architecture where the app shell and Peppy display have independent but coordinated customization systems.

### System Architecture Diagram

```mermaid
graph TB
    subgraph "App Shell Domain"
        ThemeHTML["theme.html<br/>Shell Theme Editor"]
        AppHTML["app.html<br/>Main Dashboard"]
        ThemeTokens["localStorage<br/>nowplaying.themeTokens.v1"]
        ThemePresets["localStorage<br/>nowplaying.themePresets.v1"]
    end
    
    subgraph "Peppy Display Domain"
        PeppyHTML["peppy.html<br/>VU Meter Display"]
        PeppyPresets["localStorage<br/>peppy.presets.v1"]
        PeppyLastPush["Backend JSON<br/>data/peppy-last-push.json"]
        DisplayRouter["display.html<br/>Display Router"]
    end
    
    subgraph "Communication Layer"
        PostMessage["postMessage API<br/>np-theme-updated<br/>np-theme-sync<br/>np-theme-load-preset"]
    end
    
    ThemeHTML -->|"Edit tokens"| ThemeTokens
    ThemeHTML -->|"Save presets"| ThemePresets
    ThemeHTML -->|"postMessage"| PostMessage
    PostMessage -->|"Apply theme"| AppHTML
    
    PeppyHTML -->|"Edit skin/theme"| PeppyPresets
    PeppyHTML -->|"POST /peppy/last-profile"| PeppyLastPush
    DisplayRouter -->|"GET /peppy/last-profile"| PeppyLastPush
    DisplayRouter -->|"Route to display"| PeppyHTML
    
    style ThemeHTML fill:#4a90e2
    style PeppyHTML fill:#9b59b6
    style PostMessage fill:#e74c3c
```

**Sources:** [theme.html:1-617](), [peppy.html:1-4651](), [app.html:1-410](), [display.html:1-60]()

---

## Token-Based Theme System

The app shell uses a CSS variable token system where each visual element is controlled by a named token. This allows hot-swapping of entire color schemes without reloading the page.

### Core Theme Tokens

| Token | Purpose | Default |
|-------|---------|---------|
| `--theme-bg` | App background | `#0c1526` |
| `--theme-text` | Primary text | `#e7eefc` |
| `--theme-text-secondary` | Muted text | `#9fb1d9` |
| `--theme-rail-bg` | Surface tint | `#0b1426` |
| `--theme-rail-border` | Shell border | `#2a3a58` |
| `--theme-tab-bg` | Inactive tabs | `#0f1a31` |
| `--theme-tab-active-bg` | Active tab background | `#3357d6` |
| `--theme-hero-card-bg` | Card background | `#0a122273` |
| `--theme-pill-border` | Star ratings | `#94a3b873` |

**Sources:** [theme.html:130-154](), [app.html:24-49]()

### Theme Data Flow

```mermaid
sequenceDiagram
    participant User
    participant ThemeEditor as "theme.html"
    participant LocalStorage as "localStorage"
    participant PostMsg as "postMessage"
    participant AppShell as "app.html"
    participant CSSVars as "CSS Variables"
    
    User->>ThemeEditor: Edit color picker
    ThemeEditor->>ThemeEditor: state[token] = newValue
    ThemeEditor->>ThemeEditor: updateEditorChrome()
    ThemeEditor->>PostMsg: {type: 'np-theme-updated', tokens}
    PostMsg->>AppShell: Receive message
    AppShell->>CSSVars: setProperty(token, value)
    AppShell->>AppShell: Live preview update
    
    User->>ThemeEditor: Click Save
    ThemeEditor->>LocalStorage: setItem(KEY, JSON.stringify(tokens))
    ThemeEditor->>PostMsg: {type: 'np-theme-updated', tokens}
    
    User->>ThemeEditor: Select preset
    ThemeEditor->>LocalStorage: getItem(PRESETS_KEY)
    ThemeEditor->>ThemeEditor: state = preset.tokens
    ThemeEditor->>PostMsg: {type: 'np-theme-updated', tokens}
```

**Sources:** [theme.html:369-376](), [theme.html:447-452](), [app.html:398-1050]()

---

## Peppy Visual Customization System

The Peppy display implements a multi-dimensional customization system with independent controls for skins, themes, screen profiles, and font rendering.

### Customization Dimensions

```mermaid
graph LR
    subgraph "Visual Configuration Space"
        Skin["Skin<br/>circular/linear<br/>Layout + geometry"]
        Theme["Theme<br/>12 color presets<br/>CSS variables"]
        Screen["Screen Profile<br/>1280×400, 1024×320<br/>800×480, 480×320"]
        Font["Font Mode<br/>ui-sans, dot-matrix<br/>montserrat, inter-tight"]
    end
    
    subgraph "Runtime Profile"
        Profile["Current Profile Object<br/>{skin, theme, meterType,<br/>fontMode, fontSize,<br/>screenProfile}"]
    end
    
    Skin --> Profile
    Theme --> Profile
    Screen --> Profile
    Font --> Profile
    
    Profile -->|localStorage| ClientCache["peppy.presets.v1"]
    Profile -->|POST| BackendCache["peppy-last-push.json"]
    
    BackendCache -->|GET| DisplayRouter["display.html"]
    DisplayRouter -->|Route with params| PeppyDisplay["peppy.html?skin=X&theme=Y"]
```

**Sources:** [peppy.html:413-461](), [src/routes/config.runtime-admin.routes.mjs:233-278]()

### Peppy Themes

The Peppy system defines 12 built-in color themes that control the VU meter display palette:

```mermaid
graph TB
    subgraph "Peppy Theme Tokens"
        ThemeObj["THEMES object<br/>Line 474-489"]
        
        Midnight["midnight-blue<br/>bg:#05070d, fg:#e6efff<br/>accent:#7dd3fc"]
        Matrix["matrix-green<br/>bg:#050a07, fg:#d7ffd9<br/>accent:#57ff8f"]
        Warm["warm-parchment<br/>bg:#e6dcc9, fg:#201b16<br/>accent:#cfa24a"]
        RedNeon["red-neon<br/>bg:#120709, fg:#ffe1e6<br/>accent:#ff5a7a"]
    end
    
    ThemeObj --> Midnight
    ThemeObj --> Matrix
    ThemeObj --> Warm
    ThemeObj --> RedNeon
    
    Midnight -->|applyTheme| CSSRoot["document.documentElement.style<br/>--bg, --fg, --accent, etc."]
    
    style ThemeObj fill:#9b59b6
```

**Sources:** [peppy.html:474-489](), [peppy.html:1890-1928]()

### Screen Profiles

Screen profiles adapt the Peppy layout to different display resolutions:

| Profile | Dimensions | Left Column | Use Case |
|---------|-----------|-------------|----------|
| `1280x400` | 1280×400px | 320px | Waveshare 10.1" strip |
| `1024x320` | 1024×320px | 256px | Compact strip |
| `800x480` | 800×480px | 200px | Raspberry Pi touchscreen |
| `480x320` | 480×320px | 160px | Small display |

**Implementation:** The `applyScreenProfile()` function dynamically sets CSS variables and body classes:

```mermaid
graph LR
    ProfileKey["screenProfile<br/>'1280x400'"]
    
    ProfileKey -->|"SCREEN_PROFILES[key]"| Dims["Dimensions<br/>{w:1280, h:400, leftCol:320}"]
    
    Dims -->|"setProperty"| CSSVars["CSS Variables<br/>--stage-w: 1280<br/>--stage-h: 400<br/>--stage-left-col: 320"]
    
    Dims -->|"classList.add"| BodyClass["body.screen-1280x400"]
    
    BodyClass --> LayoutRules["CSS Rules<br/>.screen-1280x400 .artFrame<br/>.screen-1280x400 .controls<br/>.screen-1280x400 .meters"]
```

**Sources:** [peppy.html:413-461](), [peppy.html:79-138]()

---

## Theme Bridge Communication

The app shell and theme editor communicate via `postMessage` to enable live preview without page reloads.

### Message Protocol

```mermaid
sequenceDiagram
    participant ThemeEditor as "theme.html<br/>(iframe)"
    participant AppShell as "app.html<br/>(parent)"
    participant QuickSelect as "Quick Theme Dropdown"
    
    Note over ThemeEditor,AppShell: Live Editing
    ThemeEditor->>AppShell: postMessage({<br/>type: 'np-theme-updated',<br/>tokens: {...}<br/>})
    AppShell->>AppShell: applyThemeTokens(tokens)
    AppShell->>AppShell: Update CSS variables
    
    Note over ThemeEditor,AppShell: Load Preset from Shell
    QuickSelect->>ThemeEditor: postMessage({<br/>type: 'np-theme-load-preset',<br/>name: 'Matrix'<br/>})
    ThemeEditor->>ThemeEditor: loadPresetByName('Matrix')
    ThemeEditor->>ThemeEditor: state = preset.tokens
    ThemeEditor->>AppShell: postMessage({<br/>type: 'np-theme-updated',<br/>tokens: {...}<br/>})
    
    Note over ThemeEditor,AppShell: UI Mode Sync
    AppShell->>ThemeEditor: postMessage({<br/>type: 'np-theme-sync',<br/>theme: 'light'<br/>})
    ThemeEditor->>ThemeEditor: forcedUiMode = 'light'
    ThemeEditor->>ThemeEditor: updateEditorChrome()
```

**Sources:** [theme.html:564-597](), [app.html:1051-1150]()

---

## Configuration Storage

The system uses a hybrid storage approach: client-side `localStorage` for instant access and backend JSON files for persistence across displays.

### Storage Architecture

```mermaid
graph TB
    subgraph "Client Storage (Browser)"
        ShellTokens["localStorage<br/>nowplaying.themeTokens.v1<br/>{--theme-bg: '#0c1526', ...}"]
        ShellPresets["localStorage<br/>nowplaying.themePresets.v1<br/>{'Slate Medium': {tokens}, ...}"]
        ActivePreset["localStorage<br/>nowplaying.themeActivePreset.v1<br/>'Slate Medium'"]
        
        PeppyPresets["localStorage<br/>peppy.presets.v1<br/>Array of skin profiles"]
        ScreenPref["localStorage<br/>peppy.screenProfile<br/>'1280x400'"]
    end
    
    subgraph "Backend Persistence"
        PeppyBackend["data/peppy-last-push.json<br/>{url, skin, theme, meterType,<br/>fontMode, displayMode, ts}"]
        RuntimeAPI["POST /peppy/last-profile<br/>GET /peppy/last-profile"]
    end
    
    ShellTokens -.->|"Reload on navigate"| ShellTokens
    PeppyPresets -.->|"Reload on navigate"| PeppyPresets
    
    PeppyPresets -->|"Push to moOde"| RuntimeAPI
    RuntimeAPI -->|"Write JSON"| PeppyBackend
    PeppyBackend -->|"Display router reads"| DisplayHTML["display.html"]
```

**Sources:** [theme.html:125-129](), [peppy.html:513-570](), [src/routes/config.runtime-admin.routes.mjs:209-231]()

### Preset Data Structure

Theme presets use a versioned JSON format:

```json
{
  "version": 2,
  "name": "Slate Medium",
  "exportedAt": "2025-01-15T12:00:00.000Z",
  "tokens": {
    "--theme-bg": "#121820",
    "--theme-text": "#e8edf4",
    "--theme-tab-active-bg": "#4a6280"
  }
}
```

Peppy presets store complete skin configurations:

```json
{
  "name": "Modern Blue Circular",
  "skin": "blue-1280",
  "theme": "midnight-blue",
  "meterType": "circular",
  "fontMode": "ui-sans",
  "fontSize": "m",
  "screenProfile": "1280x400",
  "needleSensitivity": "medium"
}
```

**Sources:** [theme.html:180-203](), [peppy.html:1354-1449]()

---

## Linked Token System

Certain tokens are automatically synchronized to maintain visual consistency. The shell border token drives multiple dependent values:

```mermaid
graph LR
    Primary["--theme-rail-border<br/>User edits this"]
    
    Primary -->|"Auto-sync"| Frame["--theme-frame-border<br/>Same value"]
    Primary -->|"Auto-sync"| Tab["--theme-tab-border<br/>Same value"]
    
    Primary -.->|"Derived"| EditorBorder["--editor-border<br/>Used in theme.html"]
    Primary -.->|"Derived"| TokenBg["--editor-token-bg<br/>Picker card backgrounds"]
```

The linking happens in the `withLinkedTokens()` function:

**Sources:** [theme.html:362-367](), [theme.html:269-291]()

---

## Import/Export System

Both theming systems support JSON-based import/export for sharing configurations.

### Export Modal Workflow

```mermaid
sequenceDiagram
    participant User
    participant ExportBtn as "Export Button"
    participant BuildPayload as "buildThemePayload()"
    participant Modal as "Export Modal"
    participant Clipboard
    
    User->>ExportBtn: Click Export
    ExportBtn->>BuildPayload: Build JSON payload
    BuildPayload->>BuildPayload: Add version, name, timestamp
    BuildPayload-->>Modal: JSON string
    Modal->>Modal: Show textarea with JSON
    
    User->>Modal: Click Copy
    Modal->>Clipboard: navigator.clipboard.writeText(json)
    alt Clipboard API unavailable
        Modal->>Modal: textarea.select()
        Modal->>Modal: document.execCommand('copy')
    end
    Modal->>Modal: Close modal
    Modal->>User: Show "Theme JSON copied to clipboard"
```

**Sources:** [theme.html:454-516](), [theme.html:478-505]()

### Import Workflow

The import function normalizes legacy formats and applies the new theme atomically:

**Sources:** [theme.html:518-551](), [theme.html:180-193]()

---

## Live Preview Mechanism

Theme changes apply instantly via direct CSS variable manipulation without requiring page reloads:

```mermaid
graph LR
    ColorPicker["Color Picker Input<br/>type='color'"]
    
    ColorPicker -->|"input event"| UpdateState["state[token] = newValue"]
    UpdateState -->|"Immediate"| UpdateChrome["updateEditorChrome()"]
    UpdateChrome -->|"setProperty"| CSSVars["document.documentElement.style"]
    
    UpdateState -->|"Immediate"| Push["push() function"]
    Push -->|"postMessage"| ParentWindow["window.parent"]
    ParentWindow -->|"Apply tokens"| AppShell["app.html CSS variables"]
```

**Sources:** [theme.html:324-343](), [theme.html:369-376]()

---

This overview covers the dual-theming architecture and core concepts. For implementation details, see the subsection pages on Theme System, Peppy Customization, and Responsive Design.

# Theme System




## Purpose and Scope

The Theme System provides a token-based architecture for customizing the visual appearance of the now-playing application. It manages CSS custom properties (variables) that control colors, borders, backgrounds, and other visual tokens across all UI surfaces including the app shell, embedded iframes, and display pages.

This document covers theme token definitions, preset management, the theme bridge communication pattern, and import/export workflows. For information about Peppy-specific visual customization (skins, fonts, VU meter styles), see [Peppy Customization](#7.2).

---

## Architecture Overview

The theme system operates as a centralized state management layer that synchronizes CSS custom properties across multiple UI contexts.

```mermaid
graph TB
    ThemeEditor["theme.html<br/>Token Editor"]
    LocalStorage[("localStorage<br/>nowplaying.themeTokens.v1<br/>nowplaying.themePresets.v1<br/>nowplaying.themeActivePreset.v1")]
    AppShell["app.html<br/>Main Shell"]
    QuickSwitch["Quick Theme Dropdown<br/>app.html header"]
    ThemeBridge["Theme Bridge<br/>postMessage API"]
    IframePages["Embedded Pages<br/>config.html, diagnostics.html, etc."]
    CSSVars[":root CSS Variables<br/>--theme-bg, --theme-text, etc."]
    
    ThemeEditor -->|"save()"| LocalStorage
    LocalStorage -->|"load()"| ThemeEditor
    LocalStorage -->|"load()"| AppShell
    LocalStorage -->|"load()"| QuickSwitch
    QuickSwitch -->|"apply preset"| AppShell
    AppShell -->|"setProperty()"| CSSVars
    AppShell -->|"postMessage('applyTheme')"| ThemeBridge
    ThemeBridge -->|"setProperty()"| IframePages
```

**Sources:** [theme.html:1-600](), [app.html:24-280]()

---

## Token System

Themes are defined as sets of CSS custom property tokens. Each token controls a specific visual aspect of the UI.

### Core Token Categories

| Category | Tokens | Purpose |
|----------|--------|---------|
| **Shell** | `--theme-bg`, `--theme-text`, `--theme-text-secondary`, `--theme-rail-bg`, `--theme-frame-fill`, `--theme-rail-border` | Base app background, text colors, surface tints |
| **Tabs** | `--theme-tab-bg`, `--theme-tab-text`, `--theme-tab-border`, `--theme-tab-hover-bg`, `--theme-tab-active-bg`, `--theme-tab-active-text` | Navigation tab appearance and states |
| **Cards** | `--theme-hero-card-bg`, `--theme-hero-card-border`, `--theme-picker-card-bg`, `--theme-card-secondary-fill` | Card backgrounds and borders |
| **Controls** | `--theme-pill-border`, `--theme-pill-glow`, `--theme-progress-fill` | Button borders, hover effects, progress bars |
| **Transport** | `--theme-transport-active`, `--theme-transport-ring` | Play/pause button active states |

### Default Token Values

Default values are defined in [theme.html:130-154]():

```javascript
const defaults = {
  '--theme-bg': '#0c1526',
  '--theme-text': '#e7eefc',
  '--theme-text-secondary': '#9fb1d9',
  '--theme-rail-bg': '#0b1426',
  '--theme-frame-fill': '#0c1526',
  '--theme-rail-border': '#2a3a58',
  '--theme-tab-bg': '#0f1a31',
  '--theme-tab-text': '#e7eefc',
  // ... (additional tokens)
}
```

### Token Application

Tokens are applied via `document.documentElement.style.setProperty()` in [theme.html:287-316](). The app shell inherits these variables and propagates them to embedded iframes via the theme bridge.

**Special Token Mappings:**
- `--theme-pill-border` controls rating star color
- `--theme-transport-active` controls active playback button glow
- `--theme-hero-card-bg` supports rgba values with transparency for glass morphism effects

**Sources:** [theme.html:130-178](), [app.html:24-49]()

---

## Storage Architecture

```mermaid
graph LR
    CurrentState["In-Memory State<br/>state object"]
    TokensKey["localStorage<br/>nowplaying.themeTokens.v1"]
    PresetsKey["localStorage<br/>nowplaying.themePresets.v1"]
    ActiveKey["localStorage<br/>nowplaying.themeActivePreset.v1"]
    
    CurrentState -->|"save() on edit"| TokensKey
    CurrentState -->|"savePresets()"| PresetsKey
    CurrentState -->|"track selection"| ActiveKey
    TokensKey -->|"load() on init"| CurrentState
    PresetsKey -->|"loadPresets()"| CurrentState
```

### Storage Keys

| Key | Content | Format |
|-----|---------|--------|
| `nowplaying.themeTokens.v1` | Currently active theme tokens | `{ "--theme-bg": "#...", ... }` |
| `nowplaying.themePresets.v1` | Named preset library | `{ "Preset Name": { tokens: {...} }, ... }` |
| `nowplaying.themeActivePreset.v1` | Last selected preset name | `"Preset Name"` string |

### Data Structures

**Theme Payload Format (v2):**
```javascript
{
  version: 2,
  name: "Theme Name",
  exportedAt: "2026-03-10T...",
  tokens: {
    "--theme-bg": "#0c1526",
    "--theme-text": "#e7eefc",
    // ... all token definitions
  }
}
```

The `normalizeThemePayload()` function at [theme.html:180-193]() handles backward compatibility with v1 payloads and raw token objects.

**Sources:** [theme.html:126-128](), [theme.html:180-203](), [theme.html:205-243]()

---

## Preset Management

### Built-in Presets

Nine starter presets are seeded on initialization via `STARTER_PRESETS` at [theme.html:214-224]():

| Preset Name | Characteristics |
|-------------|-----------------|
| **Slate Medium** | Default blue-gray scheme (reset target) |
| **Chill Blue** | Softer blue tones |
| **Monotone Gray** | Grayscale theme |
| **Warm Parchment** | Light mode with beige/gold tones |
| **Muted Merlot** | Deep wine/burgundy palette |
| **Abyss Graphite** | Very dark blue-black |
| **Matrix** | Green-on-black terminal aesthetic |
| **Blue Neon** | High-contrast cyan neon |
| **Red Neon** | High-contrast red neon |

Built-in presets are merged into localStorage on first load without overwriting user presets. See [theme.html:226-242]().

### Custom Preset Operations

```mermaid
graph TB
    EditTokens["Edit Token Values<br/>in Grid UI"]
    SaveBtn["Save as Preset Button<br/>savePresetBtn"]
    PromptName["prompt() for name"]
    UpdatePresets["Update presets object"]
    WriteStorage["localStorage.setItem<br/>PRESETS_KEY"]
    RefreshDropdown["Rebuild preset dropdown"]
    
    EditTokens --> SaveBtn
    SaveBtn --> PromptName
    PromptName --> UpdatePresets
    UpdatePresets --> WriteStorage
    WriteStorage --> RefreshDropdown
```

**Save Preset Flow:**
1. User clicks "Save as preset" button (event handler at [theme.html:360-380]())
2. `prompt()` dialog requests preset name
3. Current `state` tokens are stored under preset name
4. `savePresets()` writes to `nowplaying.themePresets.v1`
5. Dropdown rebuilt via `rebuildPresetSelect()`

**Load Preset Flow:**
1. User selects preset from dropdown (event handler at [theme.html:382-394]())
2. `normalizePreset()` extracts tokens from preset structure
3. Tokens applied to `state` and document root
4. Theme bridge broadcasts to iframes
5. Active preset name saved to `nowplaying.themeActivePreset.v1`

**Delete Preset Flow:**
1. User clicks "Delete preset" button (event handler at [theme.html:396-413]())
2. Confirmation dialog
3. Preset removed from presets object
4. `savePresets()` updates localStorage
5. If deleted preset was active, dropdown reset to empty

**Sources:** [theme.html:226-250](), [theme.html:360-413]()

---

## Theme Bridge Pattern

The theme bridge enables theme synchronization between the app shell (`app.html`) and embedded iframe pages using `postMessage`.

### Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant ThemeEditor as "theme.html<br/>(in iframe)"
    participant AppShell as "app.html<br/>(parent)"
    participant OtherIframe as "config.html, etc.<br/>(siblings)"
    
    User->>ThemeEditor: Edit token or select preset
    ThemeEditor->>ThemeEditor: Update state object
    ThemeEditor->>ThemeEditor: Apply to own document.documentElement
    ThemeEditor->>AppShell: postMessage({ type: 'applyTheme', tokens })
    AppShell->>AppShell: Apply tokens to shell CSS vars
    AppShell->>OtherIframe: postMessage({ type: 'applyTheme', tokens })
    OtherIframe->>OtherIframe: Apply tokens to document.documentElement
```

### Message Protocol

**Message Structure:**
```javascript
{
  type: 'applyTheme',
  tokens: {
    "--theme-bg": "#...",
    "--theme-text": "#...",
    // ... all tokens
  }
}
```

**Sender Implementation (theme.html):**
See [theme.html:322-343](). After applying tokens locally, `theme.html` posts the message:
```javascript
try {
  if (window.parent !== window) {
    window.parent.postMessage({ 
      type: 'applyTheme', 
      tokens: state 
    }, '*');
  }
} catch {}
```

**Receiver Implementation (app.html):**
The app shell listens for theme messages and applies them to both itself and sibling iframes. See [app.html:various-locations]() for message handlers. The shell applies tokens to `:root` and forwards the message to the active iframe (e.g., `config.html`, `diagnostics.html`).

**Receiver Implementation (Other Pages):**
Pages like `config.html`, `diagnostics.html`, etc. include listener code similar to:
```javascript
window.addEventListener('message', (evt) => {
  if (evt.data?.type === 'applyTheme') {
    const tokens = evt.data.tokens || {};
    Object.keys(tokens).forEach(k => {
      document.documentElement.style.setProperty(k, tokens[k]);
    });
  }
});
```

**Sources:** [theme.html:322-343](), [app.html:message-handlers]()

---

## Import/Export System

### Export Functionality

```mermaid
graph LR
    ExportBtn["Export Button<br/>exportBtn"]
    BuildPayload["buildThemePayload()<br/>with THEME_FORMAT_VERSION"]
    OpenModal["Open exportModal"]
    ShowJSON["Populate exportJsonText<br/>textarea"]
    CopyBtn["Copy to Clipboard Button"]
    ClipboardAPI["navigator.clipboard.writeText()"]
    
    ExportBtn --> BuildPayload
    BuildPayload --> OpenModal
    OpenModal --> ShowJSON
    ShowJSON --> CopyBtn
    CopyBtn --> ClipboardAPI
```

**Export Flow:**
1. User clicks "Export theme" button (event handler at [theme.html:415-425]())
2. `buildThemePayload()` constructs v2 format payload with current tokens
3. JSON stringified with 2-space indent
4. Modal opened with JSON in terminal-style (black/green) textarea
5. User can copy via "Copy to clipboard" button (event handler at [theme.html:427-445]())
6. Status message displayed on success

**Export Modal Styling:**
The export modal uses a distinct terminal aesthetic with black background (`#000`) and green text (`#5dff89`) to differentiate it from theme editor preview. See [theme.html:31-38]().

### Import Functionality

**Import Flow:**
1. User clicks "Import theme" button (event handler at [theme.html:447-488]())
2. `prompt()` dialog requests JSON input
3. `normalizeThemePayload()` parses and validates JSON
4. Function handles three input formats:
   - **v2 payload**: `{ version: 2, name, tokens, ... }`
   - **v1 payload** or raw token object: `{ "--theme-bg": "#...", ... }`
   - Invalid JSON: Falls back to defaults
5. Tokens applied to state and document
6. Theme bridge broadcasts changes
7. Active preset cleared (imported theme not auto-saved as preset)

**Import Guard:**
The `importBusy` flag prevents concurrent import operations. See [theme.html:211]().

**Sources:** [theme.html:180-203](), [theme.html:195-203](), [theme.html:415-488]()

---

## Quick Theme Switcher

The app shell includes a subtle quick preset dropdown in the hero header for rapid theme switching without navigating to the Theme tab.

### UI Location

Located in [app.html:289-297]():
```html
<select id="quickThemeSelect" class="quickThemeSelect" 
        aria-label="Quick theme preset">
  <option value="">Theme preset…</option>
</select>
```

### Visibility Behavior

The dropdown is styled with low opacity (0.18) and reduced brightness (0.82) at rest, becoming visible (0.96 opacity) on hover/focus. See [app.html:89-94]():
```css
.quickThemeSelect {
  opacity: .18;
  filter: brightness(.82);
  transition: opacity .14s ease, filter .14s ease;
}
.quickThemeSelect:hover,
.quickThemeSelect:focus {
  opacity: .96;
  filter: brightness(1.05);
}
```

### Population and Event Handling

The dropdown is populated from `localStorage` presets by JavaScript in the app shell. When a user selects a preset:
1. Theme tokens are loaded from `nowplaying.themePresets.v1`
2. Tokens applied to shell `:root` via `setProperty()`
3. Tokens saved to `nowplaying.themeTokens.v1` as active theme
4. Theme bridge message posted to active iframe
5. Active preset name saved to `nowplaying.themeActivePreset.v1`

**Sources:** [app.html:89-94](), [app.html:289-297]()

---

## Token Application Examples

### Shell Border Unification

All major UI boundaries share common border tokens to maintain visual consistency. See [app.html:252-268]():

```css
#appFrame, .viewWrap, .heroRailTop, .heroWrap,
.heroTransport, .heroQueueCard, .heroQueueWrap,
.heroQueueNextUp, .heroTopBar .topTabs a,
.heroTopBar .statusInline .pill,
.heroTopBar .statusInline button.pill {
  border-width: 1px !important;
  border-style: solid !important;
}
```

These elements use `--theme-rail-border` or `--theme-hero-card-border` depending on their semantic role.

### Tab State Mapping

Inactive and active tab appearances are controlled by distinct token sets:

| Tab State | Background Token | Text Token | Border Token |
|-----------|------------------|------------|--------------|
| **Inactive** | `--theme-tab-bg` | `--theme-tab-text` | `--theme-tab-border` |
| **Hover** | `--theme-tab-hover-bg` | `--theme-tab-text` | `--theme-tab-border` |
| **Active** | `--theme-tab-active-bg` | `--theme-tab-active-text` | `--theme-tab-border` |

See [app.html:77-80]() for implementation.

### Transport Controls

Playback button symbols use primary text color at rest and `--theme-transport-active` when in active state (e.g., repeat on, shuffle on). Active buttons also receive a glow effect using `--theme-transport-ring`. See [app.html:268-276]().

**Sources:** [app.html:77-80](), [app.html:252-276]()

---

## Code Entity Reference

### Key Functions (theme.html)

| Function | Purpose | Location |
|----------|---------|----------|
| `load()` | Load active tokens from localStorage | [theme.html:205-208]() |
| `save()` | Write current state to localStorage | [theme.html:various]() |
| `loadPresets()` | Load preset library with starter backfill | [theme.html:226-242]() |
| `savePresets(p)` | Write preset library to localStorage | [theme.html:243]() |
| `normalizePreset(v)` | Extract tokens from preset structure | [theme.html:244-249]() |
| `normalizeThemePayload(input)` | Parse v2/v1/raw token input | [theme.html:180-193]() |
| `buildThemePayload(tokens, name)` | Construct v2 export payload | [theme.html:195-203]() |
| `updateEditorChrome()` | Apply tokens to theme editor UI itself | [theme.html:268-286]() |
| `rebuildPresetSelect()` | Rebuild preset dropdown options | [theme.html:various]() |

### Event Handlers (theme.html)

| Element ID | Event | Action | Location |
|------------|-------|--------|----------|
| `saveBtn` | click | Save current tokens to localStorage | [theme.html:347-358]() |
| `resetBtn` | click | Reset to Slate Medium defaults | [theme.html:various]() |
| `savePresetBtn` | click | Prompt for name, save as preset | [theme.html:360-380]() |
| `deletePresetBtn` | click | Delete current preset from library | [theme.html:396-413]() |
| `presetSelect` | change | Load selected preset tokens | [theme.html:382-394]() |
| `importBtn` | click | Prompt for JSON, import theme | [theme.html:447-488]() |
| `exportBtn` | click | Open export modal with JSON | [theme.html:415-425]() |
| `exportCopyBtn` | click | Copy JSON to clipboard | [theme.html:427-445]() |
| `.colorNative` | input | Update token on color picker change | [theme.html:various]() |

### Storage Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `KEY` | `nowplaying.themeTokens.v1` | Active theme tokens |
| `PRESETS_KEY` | `nowplaying.themePresets.v1` | Preset library |
| `ACTIVE_KEY` | `nowplaying.themeActivePreset.v1` | Last selected preset name |
| `THEME_FORMAT_VERSION` | `2` | Current export format version |

**Sources:** [theme.html:126-129](), [theme.html:205-488]()

---

## Integration Points

### Peppy Display Theme Synchronization

Peppy displays (`peppy.html`) integrate with the theme system to inherit color schemes while maintaining meter-specific styling. Peppy themes are separate from shell themes but can be bridged via the same `postMessage` protocol.

For Peppy-specific customization (skins, fonts, VU styles), see [Peppy Customization](#7.2).

### Display Router

The display router (`display.html`) applies minimal styling and does not directly consume theme tokens. Display mode selection is orthogonal to theme selection.

For display mode control, see [moOde Display Control](#6.3).

**Sources:** [peppy.html:various-theme-code](), [display.html:1-60]()