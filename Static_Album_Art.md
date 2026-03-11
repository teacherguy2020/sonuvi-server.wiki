# Static Album Art

# Static Album Art

Relevant source files

* [scripts/library-health.js](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js)
* [src/routes/config.library-health-animated-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-animated-art.routes.mjs)
* [src/routes/config.library-health-art.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs)
* [src/routes/config.routes.mjs](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.routes.mjs)

## Purpose and Scope

This page documents the static album artwork management system, which handles searching, retrieving, and applying traditional album cover images. Static art is stored either as standalone `cover.jpg` files in album folders or embedded directly into audio file metadata. For animated/motion album art, see [Animated Art System](/teacherguy2020/now-playing/4.3-animated-art-system).

**Sources:** [src/routes/config.library-health-art.routes.mjs1-320](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L1-L320) [scripts/library-health.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L686-L712)

---

## System Overview

The static album art system provides two storage mechanisms for album artwork, each serving different use cases in the MPD/moOde ecosystem:

| Storage Mode | Location | Format | Use Case |
| --- | --- | --- | --- |
| **Standalone File** | `cover.jpg` in album folder | JPEG/PNG | Displayed by moOde UI, cached by MPD |
| **Embedded Metadata** | PICTURE block in FLAC files | JPEG | Portable with audio files, survives folder moves |

The system can operate in three modes when applying artwork:

* **cover** - Write `cover.jpg` only
* **embed** - Embed into FLAC tracks only
* **both** - Write `cover.jpg` and embed (default)

**Sources:** [src/routes/config.library-health-art.routes.mjs173-186](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L173-L186) [scripts/library-health.js700-704](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L700-L704)

---

## Architecture: API Routes and Data Flow

**Sources:** [src/routes/config.library-health-art.routes.mjs9-319](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L9-L319) [scripts/library-health.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L686-L712) [scripts/library-health.js953-990](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L953-L990)

---

## Album Art Search via iTunes API

The `album-art-search` endpoint queries the iTunes Search API to find high-quality album artwork candidates. It uses artist and album metadata extracted from the first track in the target folder.

### Candidate Discovery Process

**Key Implementation Details:**

1. **Metadata Extraction**: Uses `mpc find base <folder>` with format string `%artist%\t%albumartist%\t%album%` to get album identity from the first track [src/routes/config.library-health-art.routes.mjs12-25](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L12-L25)
2. **URL Transformation**: iTunes returns thumbnails like `https://.../100x100bb.jpg`. The system transforms these to high-resolution URLs by replacing the dimensions: `100x100bb` → `3000x3000bb` [src/routes/config.library-health-art.routes.mjs51-54](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L51-L54)
3. **Candidate Filtering**: Results are filtered to ensure artist name contains the first word of the query artist and album name contains the first word of the query album (case-insensitive) [src/routes/config.library-health-art.routes.mjs58-62](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L58-L62)
4. **Rate Limiting**: Respects iTunes API guidelines by including a user-agent header [src/routes/config.library-health-art.routes.mjs41](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L41-L41)

**Sources:** [src/routes/config.library-health-art.routes.mjs28-68](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L28-L68)

---

## Art Retrieval: Loading Existing Artwork

The `GET /album-art` endpoint retrieves existing artwork from an album folder, supporting both standalone cover files and embedded artwork extraction.

### File Search Strategy

The system searches for cover files in the following priority order:

| Priority | Filename | Format |
| --- | --- | --- |
| 1 | `cover.jpg` | JPEG |
| 2 | `folder.jpg` | JPEG |
| 3 | `front.jpg` | JPEG |
| 4 | `cover.jpeg` | JPEG |
| 5 | `folder.jpeg` | JPEG |
| 6 | `front.jpeg` | JPEG |
| 7 | `cover.png` | PNG |
| 8 | `folder.png` | PNG |
| 9 | `front.png` | PNG |

**Path Resolution Strategy:**

The system attempts multiple mount point prefixes to resolve MPD paths to filesystem paths:

**Sources:** [src/routes/config.library-health-art.routes.mjs98-122](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L98-L122)

### Fallback: Embedded Art Extraction

If no standalone cover file exists, the system attempts to extract embedded artwork from the first audio track in the folder using FFmpeg:

**FFmpeg Command:**

* `-y` - Overwrite output file
* `-i <track>` - Input audio file
* `-an` - Disable audio stream
* `-vframes 1` - Extract only the first video frame (album art)

**Sources:** [src/routes/config.library-health-art.routes.mjs124-156](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L124-L156)

---

## Art Application: Writing Artwork to Files

The `POST /album-art` endpoint applies artwork to an album folder in one of three modes. The process involves image preprocessing, path resolution, and selective application based on file type.

### Image Preprocessing Pipeline

Before applying artwork, the system performs square cropping to ensure consistent aspect ratios:

**FFmpeg Crop Filter:**

The crop filter uses `min(iw,ih)` for both width and height, centering the crop automatically. The `-q:v 2` flag sets JPEG quality level (2 = high quality).

**Sources:** [src/routes/config.library-health-art.routes.mjs192-208](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L192-L208)

### Mode: Cover File Only

When `mode=cover`, the system writes `cover.jpg` to the album folder:

1. **Path Resolution**: Attempts multiple mount point prefixes (same strategy as retrieval) [src/routes/config.library-health-art.routes.mjs275-280](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L275-L280)
2. **Update or Create**: Checks if `cover.jpg` exists and overwrites, or creates new [src/routes/config.library-health-art.routes.mjs283-297](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L283-L297)
3. **MPD Update**: Triggers `mpc -w update` to refresh the MPD database [src/routes/config.library-health-art.routes.mjs302](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L302-L302)

**Sources:** [src/routes/config.library-health-art.routes.mjs274-298](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L274-L298)

### Mode: Embed Only

When `mode=embed`, the system embeds artwork into FLAC files using `metaflac`:

**Metaflac Commands:**

**Limitations:**

* Only FLAC files are supported for embedding
* MP3, M4A, and other formats are skipped [src/routes/config.library-health-art.routes.mjs246-268](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L246-L268)

**Sources:** [src/routes/config.library-health-art.routes.mjs252-268](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L252-L268)

### Mode: Both (Default)

When `mode=both`, the system performs both cover file writing and FLAC embedding sequentially. This is the recommended mode as it provides maximum compatibility.

**Response Format:**

**Sources:** [src/routes/config.library-health-art.routes.mjs304-314](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L304-L314)

---

## Path Resolution Logic

The system handles multiple mount point scenarios because MPD paths differ from filesystem paths. The `resolveLocalPath` helper function attempts path candidates in priority order:

### Resolution Algorithm

**Implementation:**

For each candidate path, the system uses `fs.access()` to test existence before returning the path. This handles various MPD configuration scenarios where the music library may be mounted at different locations.

**Sources:** [src/routes/config.library-health-art.routes.mjs225-242](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L225-L242)

---

## UI Workflow in Library Health Interface

The album art management UI is part of the library health module and provides a multi-step workflow for applying artwork.

### Module Structure

**Sources:** [scripts/library-health.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L686-L712)

### Step-by-Step User Flow

1. **Album Selection**: User picks an album from the dropdown, which is populated from the full library scan [scripts/library-health.js692](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L692-L692)
2. **Load Existing Art**: Click "Load art" to fetch current artwork (if any) via `GET /album-art` [scripts/library-health.js696](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L696-L696)
3. **Find High-Quality Art**: Click "Find HQ art" to search iTunes API for better quality candidates [scripts/library-health.js697](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L697-L697)
4. **Use Suggested Art**: If iTunes returns candidates, click "Use suggested art" to download the selected candidate via `GET /album-art-fetch` [scripts/library-health.js698](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L698-L698)
5. **Alternative: Upload Custom Art**: Use the file input to upload a custom image [scripts/library-health.js699-701](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L699-L701)
6. **Select Mode**: Choose whether to create `cover.jpg`, embed into FLACs, or both [scripts/library-health.js702-704](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L702-L704)
7. **Apply**: Click "Apply art" to execute the operation via `POST /album-art` [scripts/library-health.js705](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L705-L705)
8. **MPD Refresh**: The backend automatically triggers `mpc update` after successful application [src/routes/config.library-health-art.routes.mjs302](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L302-L302)

**Sources:** [scripts/library-health.js686-712](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L686-L712) [scripts/library-health.js953-990](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L953-L990)

---

## Integration with Library Health System

The album art module is mounted into the album inspector detail view and accessed through the Library Operations hub's "Artwork" tab.

### Module Mounting

The `mountAlbumFixersIntoInspector` function relocates the album art module (`aaModule`) from its initial position in the sections container into the `albumMetaInspector` detail view:

This allows users to inspect and update album art while viewing detailed metadata for a specific album.

**Sources:** [scripts/library-health.js666-675](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L666-L675) [scripts/library-health.js829](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L829-L829)

### Cross-Module Preloading

The `preloadAlbumAcrossModules` function synchronizes album selection across multiple modules (art, genre, metadata) and can trigger preloading of art, genre data, or track metadata:

This function is called when clicking album inspection buttons in the album inventory list, providing a seamless transition to detailed management.

**Sources:** [scripts/library-health.js972-990](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L972-L990) [scripts/library-health.js1001-1006](https://github.com/teacherguy2020/now-playing/blob/8de63591/scripts/library-health.js#L1001-L1006)

---

## Error Handling and Edge Cases

The static album art system handles several edge cases:

### Missing Album Metadata

If `getAlbumSeedFromFolder` fails to extract artist/album from the first track, the search endpoint returns a 404:

**Sources:** [src/routes/config.library-health-art.routes.mjs36](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L36-L36)

### No Cover File Found

When retrieving art, if no standalone cover file exists and embedded art extraction fails, the endpoint returns:

**Sources:** [src/routes/config.library-health-art.routes.mjs158](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L158-L158)

### Partial Embedding Success

When embedding art into tracks, non-FLAC files are skipped. The response includes detailed skip information:

The `skipped` array is truncated to 200 entries to prevent excessive response sizes.

**Sources:** [src/routes/config.library-health-art.routes.mjs304-314](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L304-L314)

### FFmpeg Failures

If FFmpeg operations fail (e.g., image cropping or embedded art extraction), the system falls back gracefully:

* **Crop failure**: Uses the original uncropped image [src/routes/config.library-health-art.routes.mjs206-208](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L206-L208)
* **Extraction failure**: Returns `hasCover: false` instead of erroring [src/routes/config.library-health-art.routes.mjs152](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L152-L152)

**Sources:** [src/routes/config.library-health-art.routes.mjs196-208](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L196-L208) [src/routes/config.library-health-art.routes.mjs145-156](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L145-L156)

---

## API Reference Summary

| Endpoint | Method | Purpose | Auth Required |
| --- | --- | --- | --- |
| `/config/library-health/album-art-search` | GET | Search iTunes for album art candidates | Yes (trackKey) |
| `/config/library-health/album-art-fetch` | GET | Download remote artwork URL to base64 | Yes (trackKey) |
| `/config/library-health/album-art` | GET | Retrieve existing artwork from folder | Yes (trackKey) |
| `/config/library-health/album-art` | POST | Apply artwork to folder (cover/embed/both) | Yes (trackKey) |

All endpoints require the `x-track-key` header for authentication.

**Sources:** [src/routes/config.library-health-art.routes.mjs9-319](https://github.com/teacherguy2020/now-playing/blob/8de63591/src/routes/config.library-health-art.routes.mjs#L9-L319)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/4.2-static-album-art
