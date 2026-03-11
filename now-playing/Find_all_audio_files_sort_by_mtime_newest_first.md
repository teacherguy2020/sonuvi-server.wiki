find "$SHOW_DIR" -type f \( -name '*.mp3' -o -name '*.m4a' \) \
  -printf '%T@ %p\n' | sort -rn | cut -d' ' -f2- \
  > "/var/lib/mpd/playlists/${PLAYLIST_NAME}.m3u"
```

The generated `.m3u` is visible in moOde's playlist browser.

**Sources:**
- [moode-nowplaying-api.mjs:331-359]()

---

## Retention Policies

### Nightly Cleanup Job

Route `POST /podcasts/retention/run` executes cleanup logic:

1. Read `podcast-retention.json`: `{enabled: true, days: 30}`
2. For each subscription:
   - Scan episode files
   - Check `mtime` (modification time)
   - Delete files older than `days`
3. Rebuild index after deletion
4. Regenerate playlists

### Cron Integration

The retention job is typically called via cron:

```cron
0 3 * * * curl -X POST http://localhost:3101/podcasts/retention/run -H 'x-track-key: SECRET'
```

This runs at 3:00 AM daily.

**Sources:**
- Referenced in system design (not in provided file excerpts, but implied by [config.html:225-230]())

---

## Now-Playing Integration

### Enrichment Flow

```mermaid
graph LR
    A["GET /now-playing"] --> B["mpdQueryRaw('currentsong')"]
    B --> C{Artist missing<br/>or 'Unknown'?}
    C -->|No| D["Return raw payload"]
    C -->|Yes| E["enrichPodcastNowPlaying()"]
    E --> F["loadPodcastMaps()"]
    F --> G["Check 60s cache"]
    G -->|Hit| H["Use cached maps"]
    G -->|Miss| I["Scan data/podcast-maps/*.json"]
    I --> H
    H --> J["Build candidate keys"]
    J --> K["Try: full URL"]
    K --> L["Try: canonical URL"]
    L --> M["Try: id:NPR-xxx"]
    M --> N{Match found?}
    N -->|Yes| O["Enrich payload:<br/>artist, title, album, albumArtUrl"]
    N -->|No| P["Return original payload"]
    O --> Q["Return enriched payload"]
    P --> Q
```

**Sources:**
- [moode-nowplaying-api.mjs:654-739]()
- [moode-nowplaying-api.mjs:616-646]()

### Candidate Key Strategy

Function `enrichPodcastNowPlaying()` generates multiple lookup keys:

**For HTTP URLs:**
1. Raw URL: `https://media.example.com/ep1.mp3?utm_source=...`
2. Raw without query: `https://media.example.com/ep1.mp3`
3. Canonical URL: Resolved redirects
4. Canonical without query
5. Megaphone ID: `id:megaphone-abc123` (if extractable)

**For local files:**
1. NPR ID: `id:NPR-123456` (if filename matches pattern)
2. Megaphone ID: `id:megaphone-xyz`

**Sources:**
- [moode-nowplaying-api.mjs:671-687]()

### ID Extraction Patterns

```javascript
function extractNprId(file) {
  // Match: .../NPR-123456.mp3
  const m = file.match(/NPR[_-](\d+)/i);
  return m ? `NPR-${m[1]}` : null;
}

function extractMegaphoneId(url) {
  // Match: traffic.megaphone.fm/NETWORK/abc123.mp3
  const m = url.match(/megaphone\.fm\/[^/]+\/([a-f0-9]+)/i);
  return m ? `megaphone-${m[1]}` : null;
}
```

**Sources:**
- [moode-nowplaying-api.mjs:1192-1207]()

### Podcast Detection

Function `looksUnknownArtist()` triggers enrichment when:

```javascript
artist === "" || 
artist.toLowerCase() === "unknown" || 
artist.toLowerCase() === "unknown artist"
```

This ensures podcast metadata replaces MPD's default "Unknown Artist" tags.

**Sources:**
- [moode-nowplaying-api.mjs:648-652]()

---

## Configuration

### Feature Toggle

Podcasts feature is controlled in `config.html`:

```html
<div class="cfgCard" id="podcastsCard">
  <h3>Podcasts</h3>
  <div class="cfgField">
    <label><input id="featurePodcasts" type="checkbox" /> Enabled</label>
  </div>
  <div class="cfgField">
    <label for="pathPodcastRoot">Podcast root on API host</label>
    <input id="pathPodcastRoot" type="text" 
           placeholder="ex. /var/lib/mpd/music/Podcasts" />
  </div>
</div>
```

**Config path:** `now-playing.config.json`

```json
{
  "features": {
    "podcasts": true
  },
  "paths": {
    "podcastRoot": "/mnt/SamsungMoode/Podcasts"
  }
}
```

**Sources:**
- [config.html:255-263]()

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PODCAST_MAP_DIR` | `data/podcast-maps/` | Directory for `pod-*.json` files |
| `PODCAST_DL_LOG` | `data/podcast-download.log` | Download attempt log (JSONL) |
| `PODCAST_ROOT` | (from config) | Root directory for episode storage |

**Sources:**
- [moode-nowplaying-api.mjs:520]()
- [moode-nowplaying-api.mjs:201-202]()

### Path Mapping

The system maps between three path representations:

1. **Local filesystem (API host):** `/mnt/SamsungMoode/Podcasts/ShowName/ep1.mp3`
2. **MPD path (moOde host):** `USB/SamsungMoode/Podcasts/ShowName/ep1.mp3`
3. **M3U absolute path (moOde):** `/media/SamsungMoode/Podcasts/ShowName/ep1.mp3`

Subscription objects store both `dir` (local) and `mpdPrefix` (MPD) to enable correct resolution.

**Sources:**
- [moode-nowplaying-api.mjs:1143-1177]()

---

## Diagnostics & Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Download failed: 403" | Host blocks user-agent | Use curl fallback (automatic) |
| "RSS parse error" | Malformed XML | Check RSS validator, report to podcast host |
| "Episode not enriching" | No match in `pod-*.json` | Rebuild index: refresh subscription |
| "Playlist empty" | `podcast_playlist.sh` not executable | `chmod +x /usr/local/bin/podcast_playlist.sh` |
| "Wrong metadata shown" | Multiple shows in same directory | Use separate directories per show |

### Manual Index Rebuild

To force a full rebuild:

```bash
# Via API (requires trackKey)
curl -X POST http://localhost:3101/podcasts/subscriptions/refresh \
  -H 'x-track-key: YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"rss": "https://feeds.example.com/show.xml", "forceRebuild": true}'
```

This will re-scan disk, re-fetch RSS, and regenerate both `pod-*.json` and `.m3u`.

**Sources:**
- [moode-nowplaying-api.mjs:217]()

### Download Log Analysis

The system logs all download attempts to `data/podcast-download.log` (JSONL):

```json
{"ts":"2024-03-15T12:00:00.000Z","ok":true,"url":"https://...","outPath":"/mnt/.../ep1.mp3","bytes":12345678,"ms":3456,"attempt":1,"method":"fetch"}
{"ts":"2024-03-15T12:01:00.000Z","ok":false,"url":"https://...","outPath":"/mnt/.../ep2.mp3","err":"HTTP 403","ms":1234,"attempt":1}
```

Use `grep` or `jq` to analyze patterns:

```bash
# Count failures
grep '"ok":false' data/podcast-download.log | wc -l

# Find slow downloads (>30s)
jq 'select(.ms > 30000)' data/podcast-download.log
```

**Sources:**
- [moode-nowplaying-api.mjs:834-860]()