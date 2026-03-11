## Purpose and Scope

This page documents the transport control systems that allow users to control music playback across different interfaces. Transport controls include standard playback buttons (play/pause, next, previous, shuffle, repeat) as well as specialized controls for podcasts and radio stations. These controls appear in multiple UI contexts: the hero transport section in `app.html`, phone controls in `index.html`, and compact controls on landscape strip displays.

For information about the now-playing data that drives these controls, see [Now Playing Display](#5.1). For rating and favorite interactions, see [Ratings & Favorites](#5.3).

---

## System Architecture

```mermaid
graph TB
    subgraph "UI Layers"
        HeroTransport["Hero Transport Section<br/>(app.html + hero-transport.js)"]
        PhoneControls["Phone Controls<br/>(index.html #phone-controls)"]
        WaveshareControls["Waveshare Strip Controls<br/>(landscape kiosk mode)"]
    end
    
    subgraph "State Management"
        QueueState["Queue State<br/>{playbackState, randomOn, repeatOn}"]
        NowPlaying["Now-Playing Data<br/>{elapsed, duration, state}"]
        ModeDetection["Mode Detection<br/>{alexaMode, isRadio, isPodcast}"]
    end
    
    subgraph "Backend API"
        PlaybackEndpoint["/config/diagnostics/playback<br/>POST actions"]
        QueueEndpoint["/config/diagnostics/queue<br/>GET state"]
    end
    
    subgraph "MPD Integration"
        MPDCommands["mpc commands<br/>(play, pause, next, prev, random, repeat)"]
    end
    
    HeroTransport --> QueueState
    PhoneControls --> QueueState
    WaveshareControls --> QueueState
    
    QueueState --> PlaybackEndpoint
    NowPlaying --> QueueState
    ModeDetection --> QueueState
    
    PlaybackEndpoint --> MPDCommands
    QueueEndpoint --> MPDCommands
```

**Sources:** [scripts/hero-transport.js:1-296](), [scripts/index-ui.js:525-558](), [index.html:149-179]()

---

## Control Button Types

### Standard Playback Controls

| Button | Icon | Actions | State Tracking |
|--------|------|---------|----------------|
| **Play/Pause** | ▶ / ⏸ | `play`, `pause` | Toggle based on `playbackState` |
| **Previous** | ⏮ | `previous` | No state |
| **Next** | ⏭ | `next` | No state |
| **Shuffle** | 🔀 | `shuffle` | Toggle `.on` class when `randomOn === true` |
| **Repeat** | 🔁 | `repeat` | Toggle `.on` class when `repeatOn === true` |

**Icon Rendering:**

The `icon(name)` function in `hero-transport.js` returns inline SVG path data for each control type. Icons use a `24x24` viewBox for consistent sizing across contexts.

**Sources:** [scripts/hero-transport.js:33-41](), [scripts/hero-transport.js:260-279]()

---

### Podcast-Specific Controls

Podcast episodes include additional seek controls that appear only when `isPodcast === true`:

| Button | Action | Behavior |
|--------|--------|----------|
| **↺15** | `seekback15` | Seek backward 15 seconds |
| **30↻** | `seekfwd30` | Seek forward 30 seconds |

These controls are positioned on the left and right sides of the transport row, replacing shuffle/repeat in podcast mode.

**Sources:** [scripts/hero-transport.js:444-450]()

---

### Radio Favorites Drawer

The hero transport section includes a slide-out drawer for radio station favorites. This drawer:

- Displays up to 9 favorite stations in a 3x3 grid
- Shows station logos with "live" indicators for the currently playing station
- Allows one-tap switching between favorite stations
- Persists open/closed state to `localStorage` under key `nowplaying.heroFavDrawerOpen.v1`

```mermaid
graph LR
    FavTab["♥ Favorites Tab<br/>(always visible)"]
    Drawer["Favorites Drawer<br/>(slides in from right)"]
    Grid["3x3 Station Grid<br/>(.tile elements)"]
    
    FavTab -->|click toggle| Drawer
    Drawer --> Grid
    Grid -->|click station| LoadStation["sendStationToQueue(file, mode)"]
```

**Dynamic Sizing:**

The drawer width is dynamically calculated based on the hero art size and stored in `--drawer-w` CSS variable. The favorite tab uses responsive font sizing via `applyFavTabSize()` to maintain readability.

**Sources:** [scripts/hero-transport.js:542-685](), [scripts/hero-transport.js:619-685](), [scripts/hero-transport.js:712-760]()

---

## UI Implementations

### Hero Transport Section (app.html)

The hero transport is rendered server-side and enhanced by `hero-transport.js`. It appears as a persistent section above the main content tabs in `app.html`.

**Rendering Pipeline:**

```mermaid
sequenceDiagram
    participant Poll as "2-second Poll Timer"
    participant API as "Backend API"
    participant Render as "render(el, q, np)"
    participant DOM as "Hero Transport DOM"
    
    Poll->>API: GET /config/diagnostics/queue
    Poll->>API: GET /now-playing
    API-->>Render: {queue, nowPlaying}
    
    Render->>Render: Detect mode (alexaMode, isRadio, isPodcast)
    Render->>Render: Build control HTML string
    Render->>DOM: Set innerHTML
    Render->>Render: Apply button states (on/off)
    Render->>Render: Update progress bar
```

**Key Functions:**

- `render(el, q, np)` - Full re-render of hero transport HTML ([lines 298-502]())
- `updateHeroDynamic(el, q, np)` - Lightweight state updates without re-render ([lines 260-296]())
- `playback(action, key, payload)` - POST to `/config/diagnostics/playback` ([lines 105-114]())

**State-Dependent Rendering:**

```javascript
// Alexa mode: only shuffle control, no prev/next/repeat
if (isAlexaMode) {
  // Minimal controls
} else if (isPodcast) {
  // Seek controls + play/pause/next/prev
} else if (isRadioOrStream) {
  // No shuffle/repeat for radio streams
}
```

**Sources:** [scripts/hero-transport.js:260-502](), [scripts/hero-transport.js:105-114]()

---

### Phone Controls (Portrait / Mobile Mode)

Phone controls are hidden by default and shown when `body.phone-ui` class is applied. This class is managed by `computePhoneUI()` in `index-ui.js` based on viewport dimensions, orientation, and device capabilities.

**HTML Structure:**

```html
<div id="phone-controls" aria-label="Playback controls">
  <button class="ctl" id="btn-repeat">...</button>
  <button class="ctl" id="btn-prev">...</button>
  <button class="ctl big" id="btn-play">...</button>
  <button class="ctl" id="btn-next">...</button>
  <button class="ctl" id="btn-shuffle">...</button>
</div>
```

**CSS Sizing Strategy:**

Phone controls use a responsive sizing system based on viewport width:

```css
body.phone-ui {
  --controlsRowW: calc(100vw - (var(--padSide) * 2));
  --ctlScaleW: clamp(1, calc(var(--controlsRowW) / 390px), 1.25);
  --ctl: calc(52px * var(--ctlScaleW));
  --ctlBig: calc(64px * var(--ctlScaleW));
}
```

**State Management:**

- `setPlayIcon(isPlaying)` - Toggles play/pause SVG path ([lines 535-541]())
- `setTransportToggleState(data)` - Updates shuffle/repeat `.on` class ([lines 548-553]())

**Sources:** [index.html:149-179](), [styles/index1080.css:751-863](), [scripts/index-ui.js:525-558]()

---

### Waveshare Strip Controls (Landscape Kiosk)

On landscape strip displays (1280x400 and similar), phone controls are shown in desktop mode with compact sizing and reduced opacity. These controls appear in the top-right corner and fade in on hover.

**Detection Query:**

```css
@media (orientation: landscape) and 
       (min-width: 1180px) and 
       (max-width: 1400px) and 
       (max-height: 430px)
```

**Visual Treatment:**

- Default opacity: `0.22` (unobtrusive)
- Hover opacity: `1.0` (via `.controls-awake` class)
- Pill-shaped background with `backdrop-filter: blur(6px)`
- Fixed positioning at `right: 18px; top: 14px`

**Sources:** [styles/index1080.css:868-1046]()

---

## Button State Management

### State Update Flow

```mermaid
graph TB
    PollTimer["Poll Timer<br/>(2-second interval)"]
    FetchQueue["loadQueueState(key)"]
    FetchNP["loadNowPlaying(key)"]
    
    StateObj["State Object<br/>{playbackState, randomOn, repeatOn, elapsed, duration}"]
    
    UpdateDynamic["updateHeroDynamic(el, q, np)<br/>or<br/>setTransportToggleState(data)"]
    
    DOM["DOM Updates<br/>- .on class toggles<br/>- Icon path swaps<br/>- Progress bar transform"]
    
    PollTimer --> FetchQueue
    PollTimer --> FetchNP
    FetchQueue --> StateObj
    FetchNP --> StateObj
    StateObj --> UpdateDynamic
    UpdateDynamic --> DOM
```

### Playback State Mapping

| `playbackState` | Play/Pause Button | Icon | Behavior |
|-----------------|-------------------|------|----------|
| `"playing"` | Shows pause icon | `M6 5h4v14H6zM14 5h4v14h-4z` | Button has `.on` class, spin animation active |
| `"pause"` | Shows play icon | `M8 5v14l11-7z` | Button removes `.on` class, no animation |
| `"stop"` | Shows play icon | `M8 5v14l11-7z` | Same as pause |

**Sources:** [scripts/hero-transport.js:260-279](), [scripts/index-ui.js:532-558]()

---

### Toggle State Classes

Shuffle and repeat buttons use a persistent `.on` class to indicate enabled state:

```javascript
// Hero transport dynamic updates
const shuf = el.querySelector('.heroTransportControls .tbtnFar[data-a="shuffle"]');
if (shuf) shuf.classList.toggle('on', randomOn);

const rep = el.querySelector('.heroTransportControls .tbtnFar[data-a="repeat"]');
if (rep) rep.classList.toggle('on', repeatOn);
```

**CSS Visual Treatment:**

```css
.tbtnFar.on {
  border-color: #22c55e;
  color: #22c55e;
  background: rgba(34, 197, 94, 0.20);
  box-shadow: 0 0 0 1px rgba(34, 197, 94, 0.45) inset;
}
```

**Sources:** [scripts/hero-transport.js:275-278](), [styles/index1080.css:854-858]()

---

## API Integration

### Playback Endpoint

All transport control actions are sent to `/config/diagnostics/playback` via POST:

```mermaid
graph LR
    Button["Button Click<br/>(e.g., next)"]
    Handler["Event Handler<br/>data-a attribute"]
    API["playback(action, key, payload)"]
    Endpoint["/config/diagnostics/playback<br/>POST"]
    MPD["MPD Commands<br/>(mpc)"]
    
    Button --> Handler
    Handler --> API
    API --> Endpoint
    Endpoint --> MPD
```

**Function Signature:**

```javascript
async function playback(action, key, payload = {}) {
  const r = await fetch(`${apiBase}/config/diagnostics/playback`, {
    method: 'POST',
    headers: { 
      'Content-Type': 'application/json',
      ...(key ? { 'x-track-key': key } : {})
    },
    body: JSON.stringify({ action, ...(payload || {}) })
  });
  const j = await r.json().catch(() => ({}));
  if (!r.ok || !j?.ok) throw new Error(j?.error || `HTTP ${r.status}`);
  return j;
}
```

**Supported Actions:**

| Action | Description | Payload |
|--------|-------------|---------|
| `play` | Resume playback | None |
| `pause` | Pause playback | None |
| `next` | Skip to next track | None |
| `previous` | Skip to previous track | None |
| `shuffle` | Toggle shuffle mode | None |
| `repeat` | Toggle repeat mode | None |
| `seekback15` | Seek backward 15 seconds | None |
| `seekfwd30` | Seek forward 30 seconds | None |

**Authentication:**

The `x-track-key` header provides authentication. If missing or invalid, the function attempts to fetch it via `ensureRuntimeKey()` before retrying.

**Sources:** [scripts/hero-transport.js:105-114](), [scripts/hero-transport.js:87-103]()

---

### Queue State Loading

Transport controls rely on periodic queue state polling:

```javascript
async function loadQueueState(key) {
  const r = await fetch(`${apiBase}/config/diagnostics/queue`, {
    headers: key ? { 'x-track-key': key } : {}
  });
  const j = await r.json().catch(() => ({}));
  if (!r.ok || !j?.ok) throw new Error(j?.error || `HTTP ${r.status}`);
  return j;
}
```

**Response Shape:**

```javascript
{
  ok: true,
  playbackState: "playing",  // "playing" | "pause" | "stop"
  randomOn: true,            // shuffle enabled
  repeatOn: false,           // repeat enabled
  elapsed: 42.5,
  duration: 180,
  items: [...]               // queue items with isHead flag
}
```

**Sources:** [scripts/hero-transport.js:116-121]()

---

## Mode-Specific Behavior

### Alexa Mode

When `alexaMode === true`, transport controls are simplified:

- **Show:** Shuffle button only
- **Hide:** Previous, next, repeat buttons
- **Reasoning:** Alexa controls the queue remotely; local controls would create confusion

```javascript
if (isAlexaMode) {
  // Minimal controls
  `<div class="heroTransportControls" style="margin-top:4px;">` +
    `<button class="tbtn tbtnFar ${randomOn ? 'on' : ''}" data-a="shuffle" title="Random">${icon('shuffle')}</button>` +
  `</div>`
}
```

**Sources:** [scripts/hero-transport.js:439-442]()

---

### Radio / Stream Mode

For radio stations and non-YouTube streams:

- **Hide:** Shuffle and repeat buttons (not applicable to live streams)
- **Show:** Standard play/pause, next, previous
- **Progress Bar:** Hidden (radio has no duration)

```javascript
const isRadioOrStream = !!np?.isRadio || (!!np?.isStream && !isYoutube);

// Conditional rendering
(!isRadioOrStream ? `<button class="tbtn tbtnFar ${randomOn ? 'on' : ''}" data-a="shuffle">...</button>` : '')
```

**Sources:** [scripts/hero-transport.js:328-362](), [scripts/hero-transport.js:445-449]()

---

### Podcast Mode

Podcasts receive specialized seek controls:

```html
<button class="tbtn tbtnSeek" data-a="seekback15" title="Back 15 seconds">
  <span style="font-size:13px;font-weight:700;">↺15</span>
</button>
<!-- ... play/pause/prev/next ... -->
<button class="tbtn tbtnSeek" data-a="seekfwd30" title="Forward 30 seconds">
  <span style="font-size:13px;font-weight:700;">30↻</span>
</button>
```

**Detection:**

```javascript
const isPodcast = !!np?.isPodcast;
```

Podcast episodes also retain full progress bar functionality (unlike radio streams).

**Sources:** [scripts/hero-transport.js:368-369](), [scripts/hero-transport.js:444-450]()

---

## Progress Bar Integration

Transport controls are tightly coupled with the progress bar display. The progress bar:

- Shows elapsed time as a percentage: `(elapsed / duration) * 100`
- Hides automatically for radio/stream/Alexa modes
- Updates continuously via `progressAnim` animation loop in `index-ui.js`

**Hero Transport Progress Bar:**

```javascript
const showProgress = !isAlexaMode && !isRadioOrStream && Number.isFinite(duration) && duration > 0;
const progressPct = showProgress ? Math.max(0, Math.min(100, (elapsed / duration) * 100)) : 0;

// Render
`<div class="progress-bar-wrapper${showProgress ? '' : ' is-hidden'}" data-seekable="${showProgress ? '1' : '0'}">
  <div class="progress-fill" style="transform:scaleX(${progressPct / 100})"></div>
  <div class="progress-handle" style="left:${progressPct}%;"></div>
  <div class="progress-tip" style="left:${progressPct}%">Drag to seek</div>
</div>`
```

**Phone UI Progress Bar:**

Positioned below the album art with fixed positioning and calculated top offset based on `--artBottom` CSS variable.

**Sources:** [scripts/hero-transport.js:280-295](), [scripts/hero-transport.js:417-420](), [styles/index1080.css:687-709]()

---

## Event Handling

### Hero Transport Click Delegation

The hero transport uses event delegation on the `heroTransport` container:

```javascript
document.addEventListener('click', async (ev) => {
  const btn = ev.target?.closest?.('[data-a]');
  if (!btn) return;
  
  const action = String(btn.getAttribute('data-a') || '').trim();
  if (!action) return;
  
  ev.preventDefault();
  ev.stopPropagation();
  
  await ensureRuntimeKey();
  const key = currentKey();
  
  try {
    await playback(action, key);
  } catch (e) {
    console.warn(`[Transport] ${action} failed:`, e);
  }
}, { capture: true });
```

**Data Attribute Pattern:**

All control buttons use `data-a="action"` to specify their action:
- `data-a="play"` or `data-a="pause"`
- `data-a="next"`
- `data-a="previous"`
- `data-a="shuffle"`
- `data-a="repeat"`
- `data-a="seekback15"`
- `data-a="seekfwd30"`

**Sources:** [scripts/hero-transport.js:105-114]()

---

### Phone Controls Event Handlers

Phone controls use direct button ID selectors in `index-ui.js`:

```javascript
const playBtn = document.getElementById('btn-play');
if (playBtn) {
  playBtn.addEventListener('click', async () => {
    const state = isPlayingState(lastNowPlayingData) ? 'pause' : 'play';
    await sendPlaybackCommand(state);
  });
}

const nextBtn = document.getElementById('btn-next');
if (nextBtn) {
  nextBtn.addEventListener('click', () => sendPlaybackCommand('next'));
}
```

**Sources:** [scripts/index-ui.js:525-558]()

---

## Hero Transport Art Background

The hero transport supports an optional blurred album art background:

**Enable/Disable:**

Controlled by `localStorage` key `nowplaying.hero.artbg.v1`:
- `"1"` = enabled (show blurred art background)
- `"0"` = disabled (transparent background)

**Implementation:**

```javascript
function applyHeroArtBackground(trackKey = '', artSource = '') {
  const hostEl = document.getElementById('heroTransport');
  if (!heroArtBgEnabled) {
    hostEl.style.removeProperty('background-image');
    return;
  }
  
  const artUrl = `${apiBase}/art/current_bg_640_blur.jpg?v=${encodeURIComponent(trackKey)}`;
  hostEl.style.setProperty('background-image', 
    `linear-gradient(rgba(5,10,18,0.28), rgba(5,10,18,0.28)), url("${artUrl}")`, 
    'important'
  );
  hostEl.style.setProperty('background-size', 'cover', 'important');
}
```

The backend serves a pre-blurred 640px version of the current album art via `/art/current_bg_640_blur.jpg`.

**Sources:** [scripts/hero-transport.js:61-85]()

---

## Summary Table

| UI Context | Visibility | Button Set | Special Features |
|------------|-----------|------------|------------------|
| **Hero Transport (app.html)** | Always visible on dashboard | Full set (mode-dependent) | Radio favorites drawer, art background |
| **Phone Controls (portrait)** | Only when `body.phone-ui` | Standard 5-button layout | Fixed bottom positioning, touch-optimized |
| **Waveshare Strip (landscape)** | Kiosk displays 1280x400 | Compact 5-button pill | Top-right fade-in, reduced opacity |
| **Alexa Mode** | All contexts | Shuffle only | Minimal controls for remote queue |
| **Podcast Mode** | All contexts | Standard + seek buttons | ↺15 and 30↻ replace shuffle/repeat |
| **Radio Mode** | All contexts | Play/pause/prev/next only | No shuffle/repeat, favorites drawer |

**Sources:** [scripts/hero-transport.js:1-900](), [scripts/index-ui.js:525-863](), [styles/index1080.css:751-1046]()