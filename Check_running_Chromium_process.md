pgrep -af "chromium-browser.*--app="
```

**Sources:** [README.md:49-54]()

### Mode Persistence

Each push action stores the selected mode in backend state so `display.html` can restore it across reboots.

**Storage locations:**

| Mode | Storage File | Key Field |
|------|------------|-----------|
| Player | `data/player-last-push.json` | `{ mode: "player", timestamp: ... }` |
| Peppy | `data/peppy-last-push.json` | `{ profile: {...}, timestamp: ... }` |
| Kiosk | `data/kiosk-last-push.json` | `{ layout: {...}, timestamp: ... }` |

**Push button actions:**

```mermaid
sequenceDiagram
    participant User as "User (app.html)"
    participant API as "Backend API"
    participant SSH as "SSH to moOde"
    participant moOde as "moOde .xinitrc"
    participant Browser as "Chromium Browser"
    
    User->>API: Click "Push Peppy to moOde"
    API->>API: Store peppy profile to<br/>peppy-last-push.json
    API->>SSH: SSH to moOde host
    SSH->>moOde: Backup .xinitrc
    SSH->>moOde: Modify --app= URL
    moOde-->>SSH: File updated
    SSH->>Browser: pkill chromium-browser
    Browser->>Browser: Auto-restart (moOde watchdog)
    Browser->>API: GET display.html
    API->>API: Read peppy-last-push.json
    API-->>Browser: Redirect to peppy.html<br/>with profile params
```

**Sources:** [README.md:32-48]()

### Wake-on-Play Fix

The moOde watchdog monitors playback state to wake the display when music starts. When using an external now-playing URL, the default watchdog logic breaks because it queries a non-existent endpoint.

**Problem:**
- moOde watchdog script: `/var/www/daemon/watchdog.sh`
- Original query: `http://<local_display_host>/command/?cmd=get_output_format`
- For external host (e.g., `10.0.0.233:8101`), this returns `404`
- False-positive wake triggers or inconsistent blanking

**Fix applied:**
- Patched watchdog to query: `http://<host>:3101/now-playing`
- Wake logic checks: `state == "play"`
- Preserves wake-on-play with external display URL

**Patch location:**
- File: `/var/www/daemon/watchdog.sh` on moOde host
- Backup: `/var/www/daemon/watchdog.sh.bak.<timestamp>`

**Verification:**
```bash