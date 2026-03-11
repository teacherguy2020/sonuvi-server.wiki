## Purpose and Scope

This page documents the architectural patterns for extending the UI, including modal systems, iframe communication, theme synchronization, and state management. These patterns enable the now-playing system to maintain a consistent user experience across multiple UI surfaces while allowing independent development of each interface.

For information about creating new API endpoints, see [Adding Custom Endpoints](#10.2). For development workflow and debugging, see [Development Workflow](#10.1).

---

## Modal System Architecture

The now-playing system implements a consistent modal pattern across all interfaces (app shell, controller, displays) using a fixed-position overlay approach with aria attributes for accessibility.

### Standard Modal Structure

All modals follow a common HTML structure pattern:

```html
<div class="modal" aria-hidden="true">
  <div class="modalCard" role="dialog" aria-modal="true">
    <div class="modalHead">
      <div class="modalTitle">...</div>
      <button class="modalClose">Close</button>
    </div>
    <div class="modalBody">...</div>
  </div>
</div>
```

The modal visibility is controlled by adding/removing an `open` class, which triggers CSS display changes. This pattern appears in:

- Queue album modal: [app.html:386-394]()
- Album detail modal: [controller.html:108-110]()
- Queue inspect modal: [controller-now-playing.html:379-382]()
- Export modal: [peppy.html:184-195]()

**Sources:** [app.html:386-394](), [controller.html:108-124](), [controller-now-playing.html:376-395](), [peppy.html:184-203]()

### Modal Lifecycle Diagram

```mermaid
sequenceDiagram
    participant User
    participant Trigger as "Trigger Element"
    participant Modal as "Modal Container"
    participant Body as "document.body"
    participant API as "Backend API"

    User->>Trigger: Click/Tap
    Trigger->>API: Fetch data (if needed)
    API-->>Trigger: Response
    Trigger->>Modal: Populate content
    Trigger->>Modal: classList.add("open")
    Trigger->>Modal: setAttribute("aria-hidden", "false")
    Trigger->>Body: classList.add("modal-open")
    
    User->>Modal: Interact with content
    
    User->>Modal: Click close / Escape key
    Modal->>Modal: classList.remove("open")
    Modal->>Modal: setAttribute("aria-hidden", "true")
    Modal->>Body: classList.remove("modal-open")
```

**Sources:** [controller-now-playing.html:376-439](), [peppy.html:196-203]()

### Modal State Management Pattern

The system uses a common pattern for managing modal state:

| State Property | Purpose | Implementation |
|---------------|---------|----------------|
| `aria-hidden` | Screen reader visibility | Toggled to `"true"`/`"false"` |
| `.open` class | Visual display | Added to container for `display: flex` |
| `body.modal-open` | Background scroll lock | Prevents scrolling behind modal |
| Focus trap | Keyboard accessibility | Tab key contained within modal |

The typical JavaScript pattern for modal control:

```javascript
function openModal(modalId) {
  const modal = document.getElementById(modalId);
  modal.classList.add('open');
  modal.setAttribute('aria-hidden', 'false');
  document.body.classList.add('modal-open');
  // Focus first interactive element
  const firstInput = modal.querySelector('input, button, select, textarea');
  if (firstInput) firstInput.focus();
}

function closeModal(modalId) {
  const modal = document.getElementById(modalId);
  modal.classList.remove('open');
  modal.setAttribute('aria-hidden', 'true');
  document.body.classList.remove('modal-open');
}
```

**Sources:** [controller-now-playing.html:370-371](), [app.html:386-394]()

### Modal Backdrop and Z-Index Strategy

Modals use fixed positioning with high z-index values to ensure proper layering:

| Layer | Z-Index | Elements |
|-------|---------|----------|
| Base content | 1-10 | Normal page content |
| Playback controls | 5590-5600 | Transport buttons in controller-now-playing |
| Personnel panel | 7000 | Artist details overlay |
| Album modal | 9000 | Album track listings |
| Queue modal | 9100 | Queue inspector |
| Export modal | 9999 | JSON export dialogs |

This hierarchy is defined in [controller-now-playing.html:350](), [controller-now-playing.html:376](), [controller-now-playing.html:379](), and [peppy.html:147]().

**Sources:** [controller-now-playing.html:344-382](), [peppy.html:147]()

---

## iframe Communication Patterns

The app shell architecture uses iframes to embed different UI pages while maintaining centralized control over theme and state. Two primary communication patterns are used: theme bridge and display routing.

### Theme Bridge Pattern

The theme bridge enables live theme updates from `theme.html` to propagate to the app shell and all embedded pages without page reload.

```mermaid
graph TB
    subgraph "app.html Shell"
        AppRoot["app.html<br/>Parent Window"]
        AppFrame["iframe#appFrame<br/>Embedded Page"]
        ThemeBridge["Theme Bridge Listener<br/>window.addEventListener('message')"]
    end
    
    subgraph "theme.html Editor"
        ThemeEditor["Theme Token Editor"]
        ThemeSave["Save Button"]
        PostMsg["postMessage()<br/>to window.parent"]
    end
    
    subgraph "Shared Storage"
        LocalStorage["localStorage<br/>nowplaying.themeTokens.v1"]
    end
    
    ThemeEditor -->|User edits| ThemeSave
    ThemeSave -->|Write| LocalStorage
    ThemeSave -->|Post event| PostMsg
    PostMsg -.->|"{ type: 'theme-updated', tokens: {...} }"| ThemeBridge
    ThemeBridge -->|Apply CSS vars| AppRoot
    ThemeBridge -->|Forward to iframe| AppFrame
    
    AppFrame -.->|Also reads on load| LocalStorage
```

**Sources:** [app.html:1-600](), [theme.html:1-500]()

### Theme Bridge Implementation

The parent window (app.html) listens for theme update messages:

```javascript
window.addEventListener('message', (event) => {
  if (event.data?.type === 'theme-updated') {
    const tokens = event.data.tokens || {};
    // Apply tokens to shell
    Object.entries(tokens).forEach(([key, val]) => {
      document.documentElement.style.setProperty(key, val);
    });
    // Forward to iframe
    const frame = document.getElementById('appFrame');
    if (frame?.contentWindow) {
      frame.contentWindow.postMessage(event.data, '*');
    }
  }
});
```

The embedded page (theme.html) posts updates:

```javascript
function broadcastThemeUpdate(tokens) {
  if (window.parent !== window) {
    window.parent.postMessage({
      type: 'theme-updated',
      tokens: tokens,
      timestamp: Date.now()
    }, '*');
  }
}
```

This pattern is implemented in [theme.html:334-386]() and consumed in the app shell.

**Sources:** [theme.html:334-386](), [app.html:1-600]()

### Display Router Pattern

The `display.html` page acts as a smart router that loads different UI pages based on server-side configuration, enabling moOde display mode switching without modifying `.xinitrc` files.

```mermaid
graph LR
    subgraph "display.html Router"
        Router["Router Logic"]
        FetchProfile["/peppy/last-profile<br/>GET"]
        DecideMode["Mode Decision"]
    end
    
    subgraph "Possible Targets"
        Peppy["peppy.html?kiosk=1"]
        Player["player-render.html?kiosk=1"]
        Index["index.html?kiosk=1"]
        MoodeUI["http://moode.local/index.php"]
    end
    
    subgraph "Server State"
        LastProfile["data/peppy-last-push.json<br/>{ displayMode, skin, theme }"]
    end
    
    Router -->|Fetch| FetchProfile
    FetchProfile -->|Read| LastProfile
    LastProfile -->|Return profile| DecideMode
    
    DecideMode -->|mode='peppy'| Peppy
    DecideMode -->|mode='player'| Player
    DecideMode -->|mode='index'| Index
    DecideMode -->|mode='moode'| MoodeUI
```

**Sources:** [display.html:1-60](), [src/routes/config.runtime-admin.routes.mjs:209-231]()

### Display Router Implementation

The router fetches the last-pushed profile and constructs the appropriate iframe URL:

From [display.html:14-56]():

```javascript
const api = `${location.protocol}//${host}:3101`;
const r = await fetch(`${api}/peppy/last-profile`);
const profile = (await r.json())?.profile || {};
const mode = String(profile?.displayMode || 'peppy').trim();

if (mode === 'moode') {
  iframe.src = 'http://moode.local/index.php';
} else if (mode === 'player') {
  const q = new URLSearchParams();
  q.set('kiosk', '1');
  q.set('size', profile?.playerSize || '1280x400');
  iframe.src = `player-render.html?${q}`;
} else if (mode === 'index') {
  iframe.src = `index.html?kiosk=1`;
} else {
  // Default to peppy
  const q = new URLSearchParams();
  q.set('kiosk', '1');
  if (profile.skin) q.set('skin', profile.skin);
  if (profile.theme) q.set('theme', profile.theme);
  iframe.src = `peppy.html?${q}`;
}
```

**Sources:** [display.html:14-56]()

### iframe Resize Pattern

The app shell dynamically resizes iframes to match their content height, eliminating scrollbars for embedded pages:

```mermaid
sequenceDiagram
    participant Frame as "iframe#appFrame"
    participant Content as "Embedded Page Content"
    participant Shell as "App Shell"
    participant Observer as "MutationObserver"

    Content->>Content: Content changes
    Observer->>Observer: Detect DOM mutation
    Observer->>Content: Measure scrollHeight
    Content-->>Observer: Height value
    Observer->>Frame: Set height style
    Frame->>Shell: Update layout
```

The implementation uses `MutationObserver` and `ResizeObserver` to track content changes:

```javascript
const frame = document.getElementById('appFrame');
const resizeFrame = () => {
  try {
    const doc = frame.contentDocument || frame.contentWindow?.document;
    if (!doc) return;
    const h = Math.max(
      doc.documentElement?.scrollHeight || 0,
      doc.body?.scrollHeight || 0,
      1200
    );
    frame.style.height = `${h}px`;
  } catch (e) {
    // Cross-origin restrictions
    frame.style.height = '1400px';
  }
};

// Observe iframe content mutations
const observer = new MutationObserver(resizeFrame);
frame.addEventListener('load', () => {
  const doc = frame.contentDocument;
  if (doc) {
    observer.observe(doc.body, {
      childList: true,
      subtree: true,
      attributes: true
    });
  }
  resizeFrame();
});
```

**Sources:** [app.html:409-470]()

---

## State Management Patterns

The UI uses multiple state management strategies depending on the scope and persistence requirements.

### localStorage Persistence Pattern

Configuration and preferences use localStorage with versioned keys to enable schema evolution:

| Storage Key | Purpose | Scope |
|-------------|---------|-------|
| `peppy.presets.v1` | Peppy skin presets | User-created profiles |
| `peppy.screenProfile` | Screen dimension selection | Display size |
| `player.profile.size` | Player render size | Alternative key |
| `nowplaying.themeTokens.v1` | Theme color tokens | Global theme |
| `nowplaying.themePresets.v1` | Saved themes | User theme library |
| `nowplaying.themeActivePreset.v1` | Current theme name | Active selection |

The versioned key pattern allows schema changes:

```javascript
const KEY = 'peppy.presets.v1';

function load() {
  try {
    const raw = localStorage.getItem(KEY);
    return JSON.parse(raw || '{}') || {};
  } catch {
    return {};
  }
}

function save(data) {
  try {
    localStorage.setItem(KEY, JSON.stringify(data));
  } catch (e) {
    console.error('localStorage save failed:', e);
  }
}
```

When introducing breaking changes, increment the version: `peppy.presets.v2`. The old data remains accessible for migration.

**Sources:** [peppy.html:567-575](), [theme.html:126-128]()

### Preset System Architecture

Both `peppy.html` and `theme.html` implement a preset system for saving/loading user configurations:

```mermaid
graph TB
    subgraph "Preset System Components"
        Editor["UI Editor<br/>(token inputs)"]
        Runtime["Runtime State<br/>(JavaScript object)"]
        PresetSelect["Preset Dropdown"]
        SaveBtn["Save Preset Button"]
        DeleteBtn["Delete Preset Button"]
        ExportBtn["Export JSON Button"]
    end
    
    subgraph "Storage Layer"
        LocalStorage["localStorage<br/>*.presets.v1"]
        Builtin["Built-in Presets<br/>(hardcoded)"]
    end
    
    subgraph "I/O Operations"
        Import["Import Dialog"]
        Export["Export Modal"]
        Clipboard["Clipboard API"]
    end
    
    Editor -->|Edit| Runtime
    Runtime -->|Apply| Editor
    
    PresetSelect -->|Load| LocalStorage
    PresetSelect -->|Fallback| Builtin
    LocalStorage -->|Populate| PresetSelect
    
    SaveBtn -->|Write| LocalStorage
    DeleteBtn -->|Remove from| LocalStorage
    
    ExportBtn -->|Serialize| Export
    Export -->|Copy| Clipboard
    Import -->|Parse JSON| Runtime
    Runtime -->|Write| LocalStorage
```

**Sources:** [peppy.html:567-635](), [theme.html:214-250]()

### Preset Lifecycle Example

From [theme.html:194-243]():

```javascript
const PRESETS_KEY = 'nowplaying.themePresets.v1';

function loadPresets() {
  const raw = JSON.parse(localStorage.getItem(PRESETS_KEY) || '{}');
  return { ...STARTER_PRESETS, ...raw };
}

function savePreset(name, tokens) {
  const presets = loadPresets();
  presets[name] = { tokens };
  localStorage.setItem(PRESETS_KEY, JSON.stringify(presets));
  rebuildPresetDropdown();
}

function deletePreset(name) {
  const presets = loadPresets();
  delete presets[name];
  localStorage.setItem(PRESETS_KEY, JSON.stringify(presets));
  rebuildPresetDropdown();
}

function exportPreset(name, tokens) {
  return {
    version: 2,
    name,
    exportedAt: new Date().toISOString(),
    tokens
  };
}
```

**Sources:** [theme.html:214-250](), [peppy.html:567-635]()

### Polling and Optimistic Updates

The controller and now-playing interfaces use optimistic UI updates for ratings and favorites to provide immediate feedback while API requests complete.

```mermaid
sequenceDiagram
    participant User
    participant UI as "UI Element<br/>(Star/Heart)"
    participant Cache as "Local State"
    participant API as "Backend API"
    participant MPD as "MPD Sticker DB"

    User->>UI: Click star
    UI->>Cache: Update local state
    UI->>UI: Render new state<br/>(optimistic)
    
    par API Request
        UI->>API: POST /rating/set
        API->>MPD: Update sticker
        MPD-->>API: Confirm
        API-->>UI: {ok: true}
    and Polling
        Note over Cache,API: Poll continues every 2s
        Cache->>API: GET /now-playing
        API->>MPD: Fetch stickers
        MPD-->>API: Current state
        API-->>Cache: Confirmed state
    end
    
    Cache->>UI: Reconcile state<br/>(if different)
```

**Sources:** [controller-now-playing.html:1-500](), [app.html:1-600]()

### Optimistic Update Implementation

The pattern stores pending changes and reconciles them on the next poll:

```javascript
let pendingRating = null;

async function setRating(value) {
  pendingRating = value;
  updateStarsUI(value); // Immediate visual feedback
  
  try {
    await fetch(`${api}/rating/set`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ rating: value })
    });
  } catch (e) {
    console.error('Rating update failed:', e);
    // Revert on error
    pendingRating = null;
    updateStarsUI(currentTrack.rating);
  }
}

function reconcileRating(serverRating) {
  if (pendingRating !== null) {
    // Keep optimistic value until confirmed
    return pendingRating;
  }
  return serverRating;
}
```

**Sources:** [controller-now-playing.html:1-700]()

---

## Page Registration and Routing

The app shell validates embedded pages and manages tab navigation using a whitelist pattern.

### Valid Page Whitelist

From [app.html:399]():

```javascript
const VALID = new Set([
  'config.html',
  'diagnostics.html',
  'alexa.html',
  'library-health.html',
  'queue-wizard.html',
  'radio.html',
  'podcasts.html',
  'youtube.html',
  'peppy.html',
  'player.html',
  'mobile.html',
  'displays.html',
  'controller-kiosk.html',
  'kiosk.html',
  'kiosk-designer.html',
  'theme.html'
]);
```

This prevents loading arbitrary pages into the iframe. The shell validates URLs before loading:

```javascript
function loadPage(page) {
  if (!VALID.has(page)) {
    console.error('Invalid page:', page);
    return;
  }
  const frame = document.getElementById('appFrame');
  frame.src = page;
  updateActiveTab(page);
}
```

**Sources:** [app.html:399]()

### Tab Navigation Pattern

The shell uses URL query parameters to control which page loads in the iframe:

```javascript
const params = new URLSearchParams(location.search);
const page = params.get('page') || 'config.html';

// Validate and load
if (VALID.has(page)) {
  document.getElementById('appFrame').src = page;
  
  // Update tab active state
  document.querySelectorAll('#appTabs a').forEach(tab => {
    const tabPage = tab.dataset.page;
    if (tabPage === page) {
      tab.classList.add('active');
      tab.setAttribute('aria-current', 'page');
    } else {
      tab.classList.remove('active');
      tab.removeAttribute('aria-current');
    }
  });
}
```

**Sources:** [app.html:399-470]()

### Tab Click Handler Pattern

Tab clicks update both the iframe and the URL without page reload:

```javascript
document.querySelectorAll('#appTabs a').forEach(tab => {
  tab.addEventListener('click', (e) => {
    e.preventDefault();
    const page = tab.dataset.page;
    if (!VALID.has(page)) return;
    
    // Update URL (for bookmarking)
    const url = new URL(location.href);
    url.searchParams.set('page', page);
    history.pushState({}, '', url);
    
    // Load page
    loadPage(page);
  });
});

// Handle back/forward buttons
window.addEventListener('popstate', () => {
  const params = new URLSearchParams(location.search);
  const page = params.get('page') || 'config.html';
  if (VALID.has(page)) loadPage(page);
});
```

**Sources:** [app.html:399-600]()

---

## Responsive Design Patterns

The UI implements several responsive patterns to adapt to different screen sizes and form factors.

### Phone UI Mode Detection

Multiple pages detect narrow screens and apply a `phone-ui` class to enable mobile-optimized layouts:

```javascript
function applyPhoneUi() {
  const isNarrow = window.innerWidth <= 900;
  document.body.classList.toggle('phone-ui', isNarrow);
}

applyPhoneUi();
window.addEventListener('resize', applyPhoneUi);
```

This pattern is used in [controller-now-playing.html:77-333]() to switch between desktop and mobile grid layouts.

**Sources:** [controller-now-playing.html:77-333](), [styles/hero.css:1-62]()

### Grid Layout Transformation

The phone UI mode transforms layouts from horizontal to vertical grids:

```css
/* Desktop: side-by-side */
body:not(.phone-ui) #content {
  display: grid;
  grid-template-columns: 640px minmax(0, 1fr);
  grid-template-areas: "art info";
}

/* Mobile: vertical stack */
body.phone-ui #content {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas:
    "back"
    "art"
    "progress"
    "artist"
    "title"
    "controls";
}
```

**Sources:** [controller-now-playing.html:88-128]()

### Kiosk Mode Pattern

The controller implements a landscape kiosk mode for dedicated displays (1280×400 Waveshare screens):

```javascript
const kioskMode = (params.get('kiosk') === '1');
const editMode = (params.get('edit') === '1');

if (kioskMode) {
  document.body.classList.add('kiosk1280');
  if (!editMode) {
    document.body.classList.add('kioskViewer');
  } else {
    document.body.classList.add('kioskEditor');
  }
}
```

The kiosk layout uses CSS Grid to create a three-column interface optimized for landscape displays:

```css
body.kiosk1280 #kioskCanvas {
  display: grid;
  grid-template-columns: 332px 300px minmax(0, 1fr);
  grid-template-rows: auto 1fr;
  grid-template-areas:
    'np search recent'
    'np list recent';
}
```

**Sources:** [controller.html:134-184]()

---

## Component Communication Patterns

### Event Bus Pattern (Implicit)

While the codebase doesn't use a formal event bus library, it implements event-driven communication using native DOM events and `postMessage`:

| Communication Type | Mechanism | Use Case |
|-------------------|-----------|----------|
| Parent → iframe | `iframe.contentWindow.postMessage()` | Theme updates |
| iframe → Parent | `window.parent.postMessage()` | State changes |
| Component → Component | Custom DOM events | UI interactions |
| Component → API | `fetch()` with polling | Data sync |

**Sources:** [theme.html:334-386](), [app.html:1-600]()

### Custom Event Pattern

Components fire custom events for loosely-coupled communication:

```javascript
// Fire custom event
const event = new CustomEvent('track-changed', {
  detail: { file, artist, title },
  bubbles: true
});
document.dispatchEvent(event);

// Listen for custom event
document.addEventListener('track-changed', (e) => {
  console.log('Track changed:', e.detail);
  updateUI(e.detail);
});
```

This pattern is used implicitly throughout the codebase for component coordination.

**Sources:** [controller-now-playing.html:1-700](), [peppy.html:1-3000]()

---

## Summary Table

| Pattern | Primary Files | Key Abstractions |
|---------|--------------|------------------|
| Modal System | app.html, controller.html, controller-now-playing.html | `.open` class, `aria-hidden`, z-index hierarchy |
| Theme Bridge | theme.html, app.html | `postMessage()`, CSS custom properties, localStorage sync |
| Display Router | display.html | Profile-based routing, iframe src switching |
| Preset System | peppy.html, theme.html | Versioned localStorage, JSON import/export |
| Optimistic Updates | controller-now-playing.html | Pending state, reconciliation on poll |
| Responsive Grids | controller-now-playing.html, hero.css | `.phone-ui` class, media queries, CSS Grid areas |
| Page Validation | app.html | VALID whitelist Set, tab routing |

**Sources:** [app.html:1-600](), [theme.html:1-500](), [display.html:1-60](), [peppy.html:1-3000](), [controller-now-playing.html:1-700](), [styles/hero.css:1-62]()