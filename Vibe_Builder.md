# Vibe Builder

# Vibe Builder

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [queue-wizard.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html)
* [scripts/queue-wizard.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js)

The Vibe Builder is an AI-powered queue generation feature within the Queue Wizard that uses Last.fm's music recommendation API to discover tracks similar to a seed song. It implements an asynchronous job system with real-time progress tracking, allowing users to build personalized playlists based on musical similarity rather than manual genre/artist filtering.

**Scope**: This document covers the Vibe Builder UI, async job polling system, Last.fm integration, and discovery methods. For general Queue Wizard operations and playlist management, see [Queue Wizard Interface](/teacherguy2020/now-playing/3.1-queue-wizard-interface). For static filter-based queue building, see [Filter Builder](/teacherguy2020/now-playing/3.2-filter-builder). For playlist save operations, see [Playlist Management](/teacherguy2020/now-playing/3.4-playlist-management).

---

## Purpose and Capabilities

The Vibe Builder generates queue recommendations by:

* Using the **currently playing track** as a seed for similarity search
* Querying Last.fm API for similar artists and tracks
* Running discovery as a **background job** with real-time progress updates
* Applying rating filters and track limits
* Providing per-track **provenance** (method used to discover each track)

Unlike the Filter Builder which uses static metadata criteria, the Vibe Builder uses algorithmic similarity to create cohesive listening experiences.

**Sources**: [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416) [scripts/queue-wizard.js112-266](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L266) [README.md85](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L85-L85)

---

## Configuration Requirements

### Last.fm API Key

The Vibe Builder requires a configured Last.fm API key. The feature is **automatically disabled** if the API key is missing.

| Configuration Field | Location | Purpose |
| --- | --- | --- |
| `lastfm.configured` | `now-playing.config.json` | Boolean flag indicating Last.fm setup |
| `lastfm.apiKey` | `now-playing.config.json` | Last.fm API authentication token |

The UI checks availability via `GET /config/runtime`:

When disabled, the UI displays a warning message and hides the builder card.

**Sources**: [queue-wizard.html416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L416-L416) [scripts/queue-wizard.js247-266](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L247-L266)

---

## User Interface Components

### Builder Card Layout

**Sources**: [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416) [scripts/queue-wizard.js112-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L175)

### Control Elements

| Element ID | Type | Purpose | Default |
| --- | --- | --- | --- |
| `#vibeBuild` | button | Initiates vibe discovery job | enabled |
| `#sendVibeToMoode` | button | Sends completed vibe list to queue | disabled until complete |
| `#cropVibe` | checkbox | Keep current track when replacing queue | checked |
| `#minRatingVibe` | select | Minimum star rating filter (0-5) | 0 (Any) |
| `#vibeMaxTracks` | number input | Maximum tracks to discover | 25 |
| `input[name="modeVibe"]` | radio group | Replace or Append queue mode | replace |

**Sources**: [queue-wizard.html383-406](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L383-L406) [scripts/queue-wizard.js479-527](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L479-L527)

---

## Vibe Job Lifecycle

### State Machine

**Sources**: [scripts/queue-wizard.js112-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L217)

### Job Start Sequence

**Sources**: [scripts/queue-wizard.js112-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L217)

### Progress Display States

The progress system uses a tri-layered state model:

| State Variable | Values | Purpose |
| --- | --- | --- |
| `vibeProgressWrap.hidden` | true/false | Show/hide entire progress area |
| `cancelMode` | 'none', 'cancel', 'send' | Cancel button behavior |
| `vibeJobId` | empty or UUID | Active job identifier |

**Cancel Button Modes**:

**Sources**: [scripts/queue-wizard.js112-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L175)

---

## Discovery Methods and Provenance

The backend employs multiple discovery strategies and tags each track with its discovery `method`. This provides transparency about recommendation logic.

### Discovery Method Hierarchy

### Method Display

Each discovered track includes a `method` field that is displayed in the UI:

Example methods returned by backend:

* `similar-artist-top` - Top track from a similar artist
* `artist-top` - Top track from the seed artist
* `similar-direct` - Direct similar track recommendation
* `related-album` - Track from a related album

**Sources**: [scripts/queue-wizard.js205-211](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L205-L211)

---

## Polling and Progress Updates

### Polling Parameters

| Parameter | Value | Purpose |
| --- | --- | --- |
| Interval | 600ms | Balance between responsiveness and server load |
| Endpoint | `GET /vibe-status/:jobId` | Job status check |
| Timeout | None (polls until complete/failed) | Handles long-running jobs |

### Progress Bar Updates

The progress bar receives:

* `current`: Number of tracks discovered so far
* `total`: Target track count (from `vibeMaxTracks`)
* `label`: High-level status message (e.g., "Building vibe list…")
* `detail`: Per-phase detail (e.g., "Checking similar artists…")

**Sources**: [scripts/queue-wizard.js140-150](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L140-L150)

### Fake Progress Smoothing

To improve perceived performance during network latency, a fake progress animation runs:

This "fake" progress:

* Advances 1 tick per second
* Holds at 90% if job hasn't completed
* Stops when real progress data arrives
* Provides visual feedback during initial API latency

**Sources**: [scripts/queue-wizard.js181-203](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L181-L203)

---

## Integration with Queue Preview

### Track List Loading

When the job completes, discovered tracks populate the shared preview table:

The completion handler:

1. Sets `currentListSource = 'vibe'`
2. Populates `currentTracks` with discovered tracks (including `method` field)
3. Extracts file paths to `currentFiles`
4. Calls `renderTracksToTable(currentTracks)` to display results
5. Updates `#sendVibeToMoode` button to enabled state
6. Changes cancel button mode to `'send'`

**Sources**: [scripts/queue-wizard.js89-92](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L89-L92) [scripts/queue-wizard.js152-175](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L152-L175)

### Send to moOde

The "Send vibe queue to moOde" button uses the same queue application logic as other builders:

**Sources**: [scripts/queue-wizard.js509-551](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L509-L551)

---

## Error Handling and Cancellation

### Job Cancellation

The cancel button (in `'cancel'` mode) aborts the polling loop:

Cancellation:

* Stops polling timer via `stopVibePolling()`
* Sets `vibeCancelled = true` flag
* Hides progress UI
* **Preserves** any tracks discovered before cancellation (partial results)
* Does not send abort signal to backend (job continues in background)

**Sources**: [scripts/queue-wizard.js112-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L138)

### Failure States

If the backend returns `status: 'failed'`:

1. Polling stops
2. Error message displays in `#vibeProgressDetail`
3. Progress area remains visible with error styling
4. User must manually dismiss or retry

Network errors during polling trigger exponential backoff (implementation in job polling loop).

**Sources**: [scripts/queue-wizard.js205-217](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L205-L217)

---

## Rating and Track Limit Filters

### Rating Filter

The `#minRatingVibe` dropdown (0-5 stars) is passed to the backend job:

| Value | Display | Behavior |
| --- | --- | --- |
| 0 | Any | No rating filter applied |
| 1 | ★☆☆☆☆ | Exclude unrated and 0-star tracks |
| 2 | ★★☆☆☆ | Require at least 2 stars |
| 3 | ★★★☆☆ | Require at least 3 stars |
| 4 | ★★★★☆ | Require at least 4 stars |
| 5 | ★★★★★ | Require exactly 5 stars |

Rating visibility is controlled by the `ratingsEnabled` runtime flag:

**Sources**: [queue-wizard.html388-396](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L388-L396) [scripts/queue-wizard.js492-507](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L492-L507)

### Max Tracks Limit

The `#vibeMaxTracks` input (default: 25) controls discovery scope:

* Backend uses this as a **target** track count
* Actual results may be fewer if library is small or filters are strict
* Value persists to localStorage: `nowplaying.queuewizard.vibeMaxTracks`

**Sources**: [queue-wizard.html398-401](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L398-L401) [scripts/queue-wizard.js477-486](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L477-L486)

---

## Comparison: Vibe vs. Filter Builder

| Aspect | Vibe Builder | Filter Builder |
| --- | --- | --- |
| **Selection Method** | Algorithmic similarity via Last.fm | Manual genre/artist/album selection |
| **Execution** | Async background job with polling | Synchronous preview API call |
| **Seed** | Currently playing track | User-selected metadata filters |
| **Progress UI** | Real-time progress bar with per-phase detail | Instant preview (< 1s) |
| **Provenance** | Each track tagged with discovery method | No per-track provenance |
| **Dependencies** | Requires Last.fm API key | No external dependencies |
| **Use Case** | Discovery of new/similar tracks | Curated selection from known metadata |

**Sources**: [queue-wizard.html328-375](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L328-L375) [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416)

---

## Summary Table: Key Elements

| Element | Type | File Location | Purpose |
| --- | --- | --- | --- |
| `#vibeSection` | card | [queue-wizard.html377](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L377) | Container for vibe builder UI |
| `#vibeBuild` | button | [queue-wizard.html404](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L404-L404) | Initiates vibe discovery job |
| `#sendVibeToMoode` | button | [queue-wizard.html405](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L405-L405) | Sends completed vibe list to queue |
| `#vibeProgressWrap` | div | [queue-wizard.html409](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L409-L409) | Progress bar container (toggleable) |
| `#vibeProgressBar` | progress | [queue-wizard.html411](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L411-L411) | Visual progress indicator |
| `#vibeCancelBtn` | button | [queue-wizard.html413](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L413-L413) | Cancel job or send (dual mode) |
| `showVibeProgress()` | function | [scripts/queue-wizard.js127](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L127-L127) | Displays progress UI |
| `setVibeProgress()` | function | [scripts/queue-wizard.js140](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L140-L140) | Updates progress values |
| `setCancelButtonMode()` | function | [scripts/queue-wizard.js152](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L152-L152) | Switches cancel button behavior |
| `startFakeVibeProgress()` | function | [scripts/queue-wizard.js181](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L181-L181) | Fake progress during network wait |
| `describeVibePick()` | function | [scripts/queue-wizard.js205](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L205-L205) | Formats track with discovery method |
| `syncVibeAvailability()` | function | [scripts/queue-wizard.js247](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L247-L247) | Checks Last.fm config, hides if disabled |

**Sources**: [queue-wizard.html377-416](https://github.com/teacherguy2020/now-playing/blob/8de63591/queue-wizard.html#L377-L416) [scripts/queue-wizard.js112-266](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/queue-wizard.js#L112-L266)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/3.3-vibe-builder
