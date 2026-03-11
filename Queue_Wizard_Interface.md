## Purpose and Scope

The Queue Wizard Interface (`queue-wizard.html`) is the primary queue construction tool in the now-playing system. It provides five distinct builder modes for creating track lists, a preview editor for refining selections, and operations for sending queues to moOde or saving them as playlists with generated cover art.

This document covers the UI structure, client-side state management, and user interactions. For backend queue processing logic, see [Filter Builder](#3.2), [Vibe Builder](#3.3), and [Playlist Management](#3.4). For diagnostic queue inspection, see [Diagnostics Interface](#9.3).

**Sources:** [queue-wizard.html:1-764](), [scripts/queue-wizard.js:1-100]()

---

## Page Architecture

The Queue Wizard implements a tabbed builder interface with a shared preview/editing area. Each builder section remains mounted in the DOM to avoid layout reflows that cause scroll position jumps.

```mermaid
graph TB
    subgraph "queue-wizard.html Structure"
        HeroRail["Hero Rail<br/>.heroRail"]
        StatusPills["Status Pills<br/>#apiPill, #moodePill"]
        TopTabs["Navigation Tabs<br/>.topTabs"]
        ThemeToggle["Theme Toggle<br/>#themeToggle"]
        
        Wrap[".wrap Container"]
        
        ExistingCard["Existing Playlists Card<br/>#existingSection"]
        FilterCard["Filter Builder Card<br/>#filterSection"]
        VibeCard["Vibe Builder Card<br/>#vibeSection"]
        PodcastCard["Podcast Builder Card<br/>#podcastSection"]
        
        PreviewCard["Preview & Results Card<br/>#results"]
        CoverCard["Cover Preview Card<br/>#coverCard"]
        
        HeroRail --> StatusPills
        HeroRail --> TopTabs
        HeroRail --> ThemeToggle
        
        Wrap --> ExistingCard
        Wrap --> FilterCard
        Wrap --> VibeCard
        Wrap --> PodcastCard
        Wrap --> PreviewCard
        Wrap --> CoverCard
    end
    
    subgraph "State Management (queue-wizard.js)"
        activeBuilder["activeBuilder<br/>(filters|vibe|existing|podcast|radio)"]
        currentListSource["currentListSource<br/>(none|filters|vibe|existing|podcast|radio|queue)"]
        currentTracks["currentTracks[]<br/>Array of track objects"]
        currentFiles["currentFiles[]<br/>Array of file paths"]
    end
    
    ExistingCard -.->|activates| activeBuilder
    FilterCard -.->|activates| activeBuilder
    VibeCard -.->|activates| activeBuilder
    
    activeBuilder --> currentListSource
    currentListSource --> currentTracks
    currentTracks --> currentFiles
```

**Sources:** [queue-wizard.html:263-453](), [scripts/queue-wizard.js:86-92]()

---

## Builder Modes

### Filter Builder

The Filter Builder uses metadata-based filters (genres, artists, albums) with exclusions and rating thresholds to construct queues.

```mermaid
graph LR
    subgraph "Filter Builder UI (#filterSection)"
        QuickSearch["Quick Search Input<br/>#filterQuickSearch"]
        MaxTracks["Max Tracks Input<br/>#maxTracks"]
        MinRating["Min Rating Select<br/>#minRating"]
        
        GenreSelect["Genres Multi-Select<br/>#genres"]
        ArtistSelect["Artists Multi-Select<br/>#artists"]
        AlbumSelect["Albums Multi-Select<br/>#albums"]
        ExcludeSelect["Exclude Genres<br/>#excludeGenres"]
        
        ActionBar["Action Bar<br/>mode, crop, shuffle"]
        SendBtn["Send Button<br/>#sendFilteredToMoode"]
    end
    
    subgraph "Quick Search Flow"
        filterQuickIndex["filterQuickIndex[]<br/>Genre/Artist/Album lookup"]
        ResultsPopover["#filterQuickSearchResults<br/>Popover menu"]
        
        QuickSearch --> filterQuickIndex
        filterQuickIndex --> ResultsPopover
        ResultsPopover -->|"Quick Play"| API_Apply
        ResultsPopover -->|"Quick Add"| GenreSelect
    end
    
    subgraph "Preview Generation"
        doPreview["doPreview()<br/>Fetch /queue-wizard/preview"]
        setCurrentList["setCurrentList('filters', tracks)"]
        renderTracksToTable["renderTracksToTable()"]
        
        GenreSelect --> doPreview
        ArtistSelect --> doPreview
        AlbumSelect --> doPreview
        MinRating --> doPreview
        
        doPreview --> setCurrentList
        setCurrentList --> renderTracksToTable
    end
    
    SendBtn --> API_Apply["POST /queue-wizard/apply"]
```

**Key Functions:**
- `doPreview()` [scripts/queue-wizard.js:1938-1982]() — Fetches filtered tracks from backend
- `schedulePreview(delayMs)` [scripts/queue-wizard.js:1933-1936]() — Debounces preview updates
- `renderFilterQuickResults(qRaw)` [scripts/queue-wizard.js:1157-1222]() — Renders quick search popover
- `quickActionSend(type, value, action)` [scripts/queue-wizard.js:1276-1337]() — Executes quick play/add operations

**Sources:** [queue-wizard.html:328-375](), [scripts/queue-wizard.js:1933-1982](), [scripts/queue-wizard.js:1138-1337]()

---

### Vibe Builder

The Vibe Builder queries Last.fm to generate AI-powered track recommendations based on the currently playing track as a seed.

```mermaid
sequenceDiagram
    participant User
    participant UI as "Vibe Builder UI"
    participant doVibeBuild as "doVibeBuild()"
    participant API as "Backend /vibe-start"
    participant Poll as "Polling Loop"
    participant Progress as "Progress UI"
    
    User->>UI: Click "Build vibe queue"
    UI->>doVibeBuild: Start build
    doVibeBuild->>Progress: showVibeProgress()
    doVibeBuild->>Progress: setCancelButtonMode('cancel')
    
    doVibeBuild->>API: POST /vibe-start {targetQueue, minRating}
    API-->>doVibeBuild: {ok, jobId, seedArtist, seedTitle}
    
    doVibeBuild->>Poll: Start poll() loop
    
    loop Every 600ms
        Poll->>API: GET /vibe-status/:jobId?since=N
        API-->>Poll: {ok, builtCount, phase, added[], done}
        Poll->>Progress: setVibeProgress({current, total, label, detail})
        Poll->>Progress: Update latest pick in detail
    end
    
    Poll-->>doVibeBuild: {done: true, tracks[]}
    doVibeBuild->>doVibeBuild: setCurrentList('vibe', tracks)
    doVibeBuild->>Progress: setCancelButtonMode('send')
    doVibeBuild->>doVibeBuild: maybeGenerateCollagePreview()
```

**State Variables:**
- `vibeJobId` [scripts/queue-wizard.js:122]() — Current job identifier
- `vibeSince` [scripts/queue-wizard.js:123]() — Incremental fetch cursor
- `vibePollTimer` [scripts/queue-wizard.js:124]() — Polling interval handle
- `cancelMode` [scripts/queue-wizard.js:125]() — Button mode: 'none' | 'cancel' | 'send'

**Key Functions:**
- `doVibeBuild()` [scripts/queue-wizard.js:1985-2108]() — Initiates vibe job and polls for completion
- `showVibeProgress()` / `hideVibeProgress()` [scripts/queue-wizard.js:127-138]() — Controls progress UI visibility
- `setCancelButtonMode(mode)` [scripts/queue-wizard.js:152-175]() — Morphs cancel button into send button when complete

**Sources:** [queue-wizard.html:377-416](), [scripts/queue-wizard.js:1985-2108](), [scripts/queue-wizard.js:112-217]()

---

### Existing Playlists Builder

The Existing Playlists Builder displays a carousel of saved playlists with cover thumbnails and supports multi-selection, direct loading, editing, and deletion.

```mermaid
graph TB
    subgraph "Existing Playlists UI (#existingSection)"
        LoadingLayer["Loading Overlay<br/>#existingLoadingLayer"]
        Carousel["Playlist Carousel<br/>#existingPlaylistCarousel"]
        ActionBar["Action Bar<br/>mode, crop, shuffle"]
        SendBtn["Send Button<br/>#sendExistingToMoode"]
    end
    
    subgraph "Carousel Items (Dynamic)"
        Cover1["Playlist Cover<br/>[data-existing-carousel]"]
        EditBtn["Edit Button<br/>[data-existing-action=edit]"]
        DeleteBtn["Delete Button<br/>[data-existing-action=delete]"]
        CheckMark["✓ Selected State"]
        
        Cover1 --> EditBtn
        Cover1 --> DeleteBtn
        Cover1 -.->|selected| CheckMark
    end
    
    subgraph "Multi-Selection State"
        selectedExistingPlaylists["selectedExistingPlaylists Set<br/>Active selections"]
        existingEditLockName["existingEditLockName<br/>Lock during edit"]
    end
    
    subgraph "Load Path Decision"
        fetchExistingSelectedTracks["fetchExistingSelectedTracks()<br/>GET /playlist-preview"]
        loadPlaylistToQueueNow["loadPlaylistToQueueNow()<br/>POST /load-playlist"]
        
        Decision{{"Has preview<br/>tracks?"}}
        
        fetchExistingSelectedTracks --> Decision
        Decision -->|Yes| PreviewPath["setCurrentList('existing', tracks)"]
        Decision -->|No<br/>(YouTube manifest)| DirectLoad["Direct load via<br/>/load-playlist"]
    end
    
    Carousel -->|click| selectedExistingPlaylists
    EditBtn --> editExistingPlaylist["editExistingPlaylist(name)"]
    DeleteBtn --> deleteExistingPlaylist["deleteExistingPlaylist(name)"]
    
    SendBtn --> loadPlaylistToQueueNow
    loadPlaylistToQueueNow --> fetchExistingSelectedTracks
```

**Multi-Selection Logic:**

The carousel supports selecting multiple playlists. Clicking a cover toggles its selection state [scripts/queue-wizard.js:3103-3140](). The send operation loads each playlist sequentially in append mode [scripts/queue-wizard.js:1540-1552]().

**Edit Workflow:**

Clicking "Edit" on a playlist [scripts/queue-wizard.js:1598-1623]():
1. Loads playlist into `currentTracks`
2. Sets `existingEditLockName` to lock carousel to that playlist
3. Switches to Filter Builder for adding/removing tracks
4. Pre-fills `playlistName` for overwrite on save

**Direct Load for YouTube Manifests:**

Playlists backed by YouTube manifest files (which contain dynamic stream URLs that expire) bypass the preview path and use the `/load-playlist` endpoint directly [scripts/queue-wizard.js:2705-2735](). This endpoint rebuilds YouTube stream URLs on-the-fly.

**Sources:** [queue-wizard.html:302-326](), [scripts/queue-wizard.js:1382-1623](), [scripts/queue-wizard.js:1510-1571](), [scripts/queue-wizard.js:2600-2735]()

---

## Preview & Editing

### Track Table Rendering

The preview table displays built queues with inline controls for removal, rating, and favoriting (for radio streams).

```mermaid
graph LR
    subgraph "Track Table (#results)"
        renderTracksToTable["renderTracksToTable(tracks)"]
        
        RowStructure["Row Structure<br/>[data-track-idx]"]
        ThumbCol["Album Art Thumbnail<br/>36x36px"]
        MetaCol["Metadata<br/>Artist • Title • Album"]
        StarsCol["Star Rating Buttons<br/>[data-queue-rate-*]"]
        FavBtn["Favorite Button<br/>[data-queue-fav-*]"]
        RemoveBtn["Remove Button<br/>[data-remove-track]"]
        
        renderTracksToTable --> RowStructure
        RowStructure --> ThumbCol
        RowStructure --> MetaCol
        RowStructure --> StarsCol
        RowStructure --> FavBtn
        RowStructure --> RemoveBtn
    end
    
    subgraph "Inline Actions"
        RemoveBtn --> removeTrackAt["removeTrackAt(idx)<br/>Splice from currentTracks"]
        StarsCol --> sendDiagnosticsAction["sendDiagnosticsAction('rate')<br/>POST /diagnostics/playback"]
        FavBtn --> RadioFavoriteAPI["POST /radio-favorite<br/>{station, favorite}"]
    end
    
    subgraph "Drag & Drop Reorder"
        DragStart["dragstart event<br/>Set dragTrackIdx"]
        DragOver["dragover event<br/>Show drop indicator"]
        Drop["drop event<br/>moveTrack(from, to)"]
        
        DragStart --> DragOver
        DragOver --> Drop
        Drop --> renderTracksToTable
    end
```

**Rendering Logic:**

`renderTracksToTable(tracks)` [scripts/queue-wizard.js:786-819]() builds HTML rows for each track. For podcasts, it detects the genre/album/file path containing "podcast" and formats the date column [scripts/queue-wizard.js:821-836](). For radio streams (file contains `://`), it displays a favorite heart button [scripts/queue-wizard.js:810]().

**Star Rating UI:**

Rating buttons are rendered only when `ratingsEnabled` is true [scripts/queue-wizard.js:838-851](). Clicking a star sends an immediate rating update to `/diagnostics/playback` with action `'rate'` [scripts/queue-wizard.js:3252-3270]().

**Drag-and-Drop Implementation:**

Row reordering uses native HTML5 drag-and-drop [scripts/queue-wizard.js:3309-3378]():
1. `dragstart`: Sets `dragTrackIdx` and creates a custom drag ghost
2. `dragover`: Calculates drop position (before/after based on mouse Y) and shows visual indicator
3. `drop`: Calls `moveTrack(fromIdx, toIdx)` which splices the array and re-renders

**Sources:** [scripts/queue-wizard.js:786-904](), [scripts/queue-wizard.js:955-973](), [scripts/queue-wizard.js:3309-3378]()

---

### Shuffle Operation

The shuffle control applies Fisher-Yates in-place shuffle to `currentTracks` and sets the `listOrderShuffled` flag.

```mermaid
graph LR
    ShuffleCheckbox["Shuffle Checkbox<br/>#shuffle"]
    
    ShuffleCheckbox -->|change event| CheckCurrent{{"currentListSource<br/>in allowed set?"}}
    
    CheckCurrent -->|Yes| shuffleCurrentTracksInPlace["shuffleCurrentTracksInPlace()"]
    CheckCurrent -->|No| Ignore["Ignore"]
    
    shuffleCurrentTracksInPlace --> FisherYates["Fisher-Yates Algorithm<br/>for i in length-1..1<br/>swap with random j"]
    FisherYates --> SetFlag["listOrderShuffled = true"]
    SetFlag --> renderTracksToTable["renderTracksToTable(currentTracks)"]
    renderTracksToTable --> refreshCurrentListMetaAndUi["refreshCurrentListMetaAndUi()"]
```

**Important:** The shuffle operation reorders the client-side preview list but does **not** enable MPD's random mode. When sending to moOde, `doSendToMoode()` sets `shuffle: false` and `forceRandomOff` based on `listOrderShuffled` [scripts/queue-wizard.js:2652-2653]().

**Sources:** [scripts/queue-wizard.js:975-985](), [scripts/queue-wizard.js:3010-3017]()

---

## Collage Generation

The Queue Wizard generates 4-up grid collages for playlist covers by selecting diverse album art from the track list.

```mermaid
sequenceDiagram
    participant User
    participant UI as "Cover Preview Card"
    participant Logic as "maybeGenerateCollagePreview()"
    participant Sig as "Signature Check"
    participant API as "POST /collage-preview"
    participant Cache as "lastPreviewDataBase64"
    
    User->>UI: Build list or name playlist
    UI->>Logic: maybeGenerateCollagePreview(reason)
    
    Logic->>Sig: computeCollageSig(name, files)
    Sig-->>Logic: signature string
    
    alt Signature matches cache
        Logic->>Cache: Return cached preview
        Cache-->>UI: Display cached image
    else New signature
        Logic->>API: POST {tracks, forceSingle, playlistName?}
        API-->>Logic: {ok, dataBase64, mimeType}
        Logic->>Cache: Store dataBase64 + signature
        Logic->>UI: showInlineCoverPreview({dataBase64})
        UI->>UI: Set img.src to data URI
    end
    
    Note over Logic,API: Vibe previews omit playlistName<br/>to avoid side effects
```

**Signature-Based Caching:**

`computeCollageSig(name, files)` [scripts/queue-wizard.js:2137-2140]() creates a cache key from the playlist name, track count, and first 50 file paths. This prevents redundant collage generation for identical lists.

**Single vs. Grid Mode:**

`shouldForceSingleCover(tracks)` [scripts/queue-wizard.js:2142-2153]() returns true if all tracks share the same album+artist. In single mode, the backend uses the first track's album art instead of generating a grid.

**Vibe Preview Special Case:**

Vibe builds always generate collage previews [scripts/queue-wizard.js:2168-2223](), even when "Save Playlist" is disabled. This preview-only path omits `playlistName` from the API request to prevent accidental playlist creation.

**Sources:** [scripts/queue-wizard.js:2109-2295](), [scripts/queue-wizard.js:2137-2153]()

---

## Send & Save Operations

### Send to moOde Flow

```mermaid
graph TB
    Start["User clicks Send button"]
    
    Start --> PrepPhase["Preparation Phase"]
    
    subgraph PrepPhase["Preparation Phase"]
        SetBusy["sendBusy = true<br/>disableUI(true)"]
        CheckSource{{"currentListSource<br/>matches intent?"}}
        
        SetBusy --> CheckSource
        CheckSource -->|No, needs build| BuildList["doPreview() / doPodcastBuild()<br/>/ buildRadioList()"]
        CheckSource -->|Yes| ValidateTracks
        BuildList --> ValidateTracks{{"currentFiles.length > 0?"}}
    end
    
    ValidateTracks -->|No| CheckManifest{{"isExisting && needs<br/>direct load?"}}
    ValidateTracks -->|Yes| GatherParams["Gather Parameters"]
    
    CheckManifest -->|Yes| DirectLoadPath["POST /load-playlist<br/>for each name"]
    CheckManifest -->|No| ErrorExit["Error: No tracks"]
    
    subgraph GatherParams["Gather Parameters"]
        GetMode["mode = getMode() / getModeVibe()"]
        GetKeep["keepNowPlaying = crop flag"]
        GetShuffle["shuffle = false"]
        GetForceRandom["forceRandomOff = listOrderShuffled"]
        GetFastStart["fastStart = getFastStartQueue()"]
        
        GetMode --> GetKeep
        GetKeep --> GetShuffle
        GetShuffle --> GetForceRandom
        GetForceRandom --> GetFastStart
    end
    
    GatherParams --> ConfirmClear{{"mode == replace &&<br/>!keepNowPlaying?"}}
    ConfirmClear -->|Yes| ConfirmDialog["confirm() dialog"]
    ConfirmDialog -->|Cancelled| Exit["Cleanup & exit"]
    ConfirmDialog -->|OK| SendAPI
    ConfirmClear -->|No| SendAPI
    
    SendAPI["POST /queue-wizard/apply<br/>{mode, keepNowPlaying, tracks,<br/>shuffle, forceRandomOff, fastStart}"]
    
    SendAPI --> Response{{"response.ok?"}}
    Response -->|Yes| ShowSuccess["setStatus() success message<br/>showSendConfirmation()"]
    Response -->|No| ShowError["setStatus() error message"]
    
    ShowSuccess --> Cleanup
    ShowError --> Cleanup
    
    Cleanup["sendBusy = false<br/>disableUI(false)<br/>notifyParentQueueBusy(false)"]
```

**Mode Parameter:**
- `replace`: Deletes queue content before adding tracks
- `append`: Adds tracks to end of queue

**keepNowPlaying (Crop):**

When `mode === 'replace'` and `keepNowPlaying === true`, the backend performs a "crop" operation: keeps the currently playing track at position 0 and deletes everything else before appending the new list [scripts/queue-wizard.js:2780-2782]().

**forceRandomOff:**

If the user shuffled the preview list (setting `listOrderShuffled = true`), the send operation instructs MPD to disable random mode [scripts/queue-wizard.js:2653](). This ensures the custom shuffle order is respected.

**Fast Start:**

When `fastStart === true`, the backend starts playback as soon as the first track is added, then continues loading the rest of the queue in the background. This provides instant feedback for large playlists.

**Sources:** [scripts/queue-wizard.js:2530-2833](), [scripts/queue-wizard.js:2640-2775]()

---

### Save Playlist Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as "Playlist Name Input"
    participant Logic as "doSavePlaylistOnly()"
    participant Valid as "Validation"
    participant Cover as "Cover Preparation"
    participant API as "POST /queue-wizard/apply"
    
    User->>UI: Enter playlist name
    UI->>Logic: Click "Save Playlist + Cover"
    
    Logic->>Valid: playlistNameProblems(name)
    
    alt Invalid name
        Valid-->>Logic: {ok: false, msg}
        Logic->>UI: Display error
    else Valid name
        Valid-->>Logic: {ok: true}
        
        Logic->>Logic: Check if overwriting existing
        
        alt Playlist exists
            Logic->>User: confirm("Overwrite?")
            User-->>Logic: Cancelled
            Logic->>UI: Exit
        end
        
        Logic->>Cover: Prepare cover data
        
        alt Preview cache valid
            Cover->>Cover: Use lastPreviewDataBase64
        else Visible data URI
            Cover->>Cover: Extract from img.src
        else Existing cover present
            Cover->>Cover: preserveExistingCover = true
        else No cover available
            Cover->>Cover: maybeGenerateCollagePreview(force:true)
        end
        
        Logic->>API: POST /apply {mode:'append',<br/>keepNowPlaying:true, saveOnly:true,<br/>playlistName, previewCoverBase64}
        
        API-->>Logic: {ok, collageGenerated, collageError}
        
        Logic->>Logic: Clear preview: setCurrentList('none', [])
        Logic->>Logic: Deselect in carousel
        Logic->>UI: showSendConfirmation("✅ Saved")
    end
```

**Playlist Name Validation:**

`playlistNameProblems(nameRaw)` [scripts/queue-wizard.js:639-652]() checks for:
- Empty name
- Slash characters (`/` or `\`) which break filesystem paths
- Invalid characters: `<>:"|?*`
- Length > 80 characters

**Cover Preparation Fallbacks:**

The save operation attempts multiple strategies [scripts/queue-wizard.js:2413-2456]():
1. Use cached `lastPreviewDataBase64` if signature matches
2. Extract from visible `img.src` data URI
3. If overwriting and no preview, check `hasMoodePlaylistCover(name)` and preserve existing
4. Force-generate new preview via `maybeGenerateCollagePreview(force: true)`

**saveOnly Flag:**

Setting `saveOnly: true` in the API request [scripts/queue-wizard.js:2489]() instructs the backend to save the playlist file and cover without modifying the MPD queue. This allows building and saving playlists for later use.

**Sources:** [scripts/queue-wizard.js:2380-2528](), [scripts/queue-wizard.js:634-660](), [scripts/queue-wizard.js:2413-2456]()

---

## State Management

### List Source Tracking

The `currentListSource` variable determines which builder created the current preview and controls button availability.

```mermaid
stateDiagram-v2
    [*] --> none: Page load
    
    none --> filters: doPreview()
    none --> vibe: doVibeBuild() complete
    none --> existing: previewExistingPlaylistSelection()
    none --> podcast: doPodcastBuild()
    none --> radio: buildRadioList()
    
    filters --> filters: Filter change → doPreview()
    filters --> vibe: doVibeBuild()
    filters --> existing: Select playlist
    
    vibe --> vibe: doVibeBuild() again
    vibe --> filters: Filter change
    
    existing --> filters: Edit playlist
    existing --> existing: Select different playlist
    
    podcast --> podcast: Date/show change
    radio --> radio: Genre change
    
    filters --> none: Save playlist (clear preview)
    vibe --> none: Save playlist (clear preview)
    existing --> none: Save playlist (clear preview)
```

**Button Visibility Rules:**

Send button availability [scripts/queue-wizard.js:600-607]():
- `#sendVibeToMoode`: Enabled only when `currentListSource === 'vibe'`
- `#sendRadioToMoode`: Enabled only when `currentListSource === 'radio'`
- `#sendPodcastToMoode`: Enabled only when `currentListSource === 'podcast'`
- `#sendExistingToMoode`: Enabled only when `currentListSource === 'existing'`

**Sources:** [scripts/queue-wizard.js:86-92](), [scripts/queue-wizard.js:987-1002](), [scripts/queue-wizard.js:600-607]()

---

### Builder Activation

The `activeBuilder` variable controls UI visibility and prevents layout thrashing from mounting/unmounting cards.

```mermaid
graph LR
    subgraph "activateBuilder(name)"
        CheckDiff{{"activeBuilder<br/>!= name?"}}
        SetActive["activeBuilder = name"]
        ApplyVis["applyBuilderVisibility()"]
    end
    
    CheckDiff -->|Yes| SetActive
    CheckDiff -->|No| Return["Return early"]
    SetActive --> ApplyVis
    
    subgraph "applyBuilderVisibility()"
        ShowFilter["filterSection: always visible"]
        ShowVibe["vibeSection: visible if vibeEnabled"]
        ShowPodcast["podcastSection: visible if podcastsEnabled"]
        ShowRadio["radioSection: always visible"]
        
        Note["Cards remain in DOM<br/>to avoid scroll jumps"]
    end
    
    ApplyVis --> ShowFilter
    ApplyVis --> ShowVibe
    ApplyVis --> ShowPodcast
    ApplyVis --> ShowRadio
```

**Anti-Pattern Prevention:**

Early versions toggled `display: none` on inactive builders, causing the page height to change dramatically and resetting scroll position. The current implementation keeps all cards mounted and uses `classList.toggle('hidden', ...)` sparingly [scripts/queue-wizard.js:218-230](). The comment explicitly notes: "Keep cards mounted/visible to avoid large layout reflows causing scroll jumps."

**Sources:** [scripts/queue-wizard.js:232-237](), [scripts/queue-wizard.js:218-230]()

---

## API Communication

### Primary Endpoints

| Endpoint | Method | Purpose | Key Parameters |
|----------|--------|---------|----------------|
| `/config/queue-wizard/options` | GET | Fetch genres/artists/albums for filters | — |
| `/config/queue-wizard/preview` | POST | Generate filtered track list | `{genres[], artists[], albums[], excludeGenres[], minRating, maxTracks}` |
| `/config/queue-wizard/vibe-start` | POST | Initiate vibe job | `{targetQueue, minRating}` |
| `/config/queue-wizard/vibe-status/:jobId` | GET | Poll vibe progress | `?since=N` (incremental) |
| `/config/queue-wizard/vibe-cancel/:jobId` | POST | Cancel running vibe job | — |
| `/config/queue-wizard/playlists` | GET | List saved playlists | — |
| `/config/queue-wizard/playlist-preview` | GET | Preview playlist tracks | `?playlist=name` |
| `/config/queue-wizard/load-playlist` | POST | Load playlist directly to queue | `{playlist, mode, play}` |
| `/config/queue-wizard/delete-playlist` | POST | Delete saved playlist | `{playlist}` |
| `/config/queue-wizard/apply` | POST | Send queue or save playlist | `{mode, keepNowPlaying, tracks[], shuffle, forceRandomOff, fastStart, playlistName?, generateCollage?, previewCoverBase64?, saveOnly?}` |
| `/config/queue-wizard/collage-preview` | POST | Generate playlist cover | `{tracks[], playlistName?, forceSingle?, randomize?}` |
| `/config/queue-wizard/radio-favorite` | POST | Toggle radio station favorite | `{station, favorite}` |

**Authentication:**

All requests include the `x-track-key` header [scripts/queue-wizard.js:389-391]():
```javascript
headers: { 'x-track-key': key }
```

**Sources:** [scripts/queue-wizard.js:1657-1695](), [scripts/queue-wizard.js:1985-2108](), [scripts/queue-wizard.js:2530-2833]()

---

## Theme System Integration

The Queue Wizard implements a light/dark theme toggle with localStorage persistence.

```mermaid
graph LR
    subgraph "Theme Toggle (#themeToggle)"
        ToggleBtn["Toggle Button<br/>🌙 / ☀️"]
        Click["click event"]
    end
    
    Click --> GetCurrent{{"body.classList.contains<br/>('theme-light')?"}}
    
    GetCurrent -->|Yes| ApplyDark["applyTheme('dark')"]
    GetCurrent -->|No| ApplyLight["applyTheme('light')"]
    
    ApplyDark --> UpdateClasses["body/html classList<br/>document.documentElement.style.background"]
    ApplyLight --> UpdateClasses
    
    UpdateClasses --> PersistLS["localStorage.setItem<br/>('np-theme', theme)"]
    
    subgraph "Theme Tokens (CSS)"
        CSSVars["--np-bg, --np-rail-bg,<br/>--np-text, --np-card-bg,<br/>--np-tab-bg, --np-tab-active-bg"]
        LightOverrides["body.theme-light overrides<br/>(lines 32-76)"]
    end
    
    UpdateClasses -.-> CSSVars
    ApplyLight -.-> LightOverrides
```

**Initialization:**

On page load, `initTheme()` [scripts/queue-wizard.js:317-321]() reads `localStorage.getItem('np-theme')` and applies the saved theme.

**Light Theme Overrides:**

The light theme uses a purple gradient background (`#8e79b6`) with semi-transparent cards and adjusted border colors [queue-wizard.html:32-76](). Buttons use a blue gradient (`linear-gradient(180deg, #7c6cff, #6b5be8)`) [queue-wizard.html:65]().

**Sources:** [queue-wizard.html:237-260](), [queue-wizard.html:32-76](), [scripts/queue-wizard.js:304-321](), [scripts/queue-wizard.js:2838-2842]()

---

## Embedded Mode Stripping

When loaded in an iframe (e.g., from `app.html`), the Queue Wizard strips shell chrome elements to avoid duplication.

```mermaid
graph TB
    Load["Page Load"]
    
    Load --> CheckIframe{{"window.top<br/>!== window.self?"}}
    
    CheckIframe -->|No<br/>(Standalone)| KeepShell["Keep .preHeroStatusWrap<br/>Keep .heroRail navigation"]
    CheckIframe -->|Yes<br/>(Embedded)| StripShell["Strip Shell Chrome"]
    
    subgraph StripShell["embedded-shell-strip Script"]
        RemoveStatus["Remove .preHeroStatusWrap"]
        RemoveNav["Remove .heroRail .topTabs"]
        RemoveHeader["Remove .heroRail header"]
        RemoveTransport["Remove .heroRail .heroTransportRow"]
        RemoveToggle["Remove .heroRail #themeToggle"]
        InjectCSS["Inject embeddedShellStyle<br/>(transparent rail, full-width wrap)"]
    end
    
    StripShell --> RemoveStatus
    RemoveStatus --> RemoveNav
    RemoveNav --> RemoveHeader
    RemoveHeader --> RemoveTransport
    RemoveTransport --> RemoveToggle
    RemoveToggle --> InjectCSS
```

**iframe Height Synchronization:**

The Queue Wizard posts its computed height to the parent via `postMessage()` [queue-wizard.html:588-622](). A MutationObserver watches for DOM changes and triggers height recalculation [queue-wizard.html:615-616]().

**Sources:** [queue-wizard.html:734-762](), [queue-wizard.html:588-622]()