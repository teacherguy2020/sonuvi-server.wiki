sudo npm install -g pm2
```

If Node.js is not installed, consult the official Node.js documentation for your platform before proceeding.

**Sources:** [README.md:103-127]()

---

## Installation Topology

The system supports two deployment modes. The **split-box** topology is strongly recommended for optimal performance and separation of concerns.

```mermaid
graph TB
    subgraph "Split-Box Topology (Recommended)"
        APIHost["API/UI Host<br/>(Raspberry Pi / Server)<br/>Ports: 8101, 3101"]
        MoodeHost["moOde Host<br/>(Raspberry Pi)<br/>MPD Port: 6600"]
        
        APIHost -->|"SSH commands<br/>MPD queries"| MoodeHost
        MoodeHost -->|"PeppyMeter VU data<br/>POST to :3101/peppy/vumeter"| APIHost
    end
    
    subgraph "Single-Box Topology (Alternative)"
        SingleBox["Combined Host<br/>moOde + now-playing<br/>Ports: 6600, 8101, 3101"]
    end
    
    Browser["Web Browser"] --> APIHost
    Browser2["Web Browser"] --> SingleBox
```

**Key Differences:**

- **Split-box**: now-playing system runs on a separate host from moOde. API host connects to moOde via network (SSH and MPD). This is the recommended production topology.
- **Single-box**: Both moOde and now-playing run on the same Raspberry Pi. Simplifies deployment but may impact audio performance under heavy UI load.

**Sources:** [README.md:23](), [config.html:169-251]()

---

## Quick Install

### Install Command

Run this command on the **API/UI host** (not on the moOde host):

```bash
curl -fsSL https://raw.githubusercontent.com/teacherguy2020/now-playing/main/scripts/install.sh | bash -s -- --ref main
```

### Installation Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `--ref <branch\|tag\|sha>` | Specify git reference to install | `--ref main` or `--ref v1.2.3` |
| `--repo <url>` | Use alternative repository URL | `--repo https://github.com/user/fork` |
| `--install-dir <path>` | Set custom installation directory | `--install-dir /opt/now-playing` |
| `--port <number>` | Set custom API port (default: 3101) | `--port 4000` |
| `--mode <split\|single-box>` | Deployment mode | `--mode split` |

### What the Installer Does

The `install.sh` script performs these operations:

1. Clones repository to installation directory (default: `~/now-playing`)
2. Runs `npm install` to install Node.js dependencies
3. Creates `now-playing.config.json` if it doesn't exist
4. Registers services with PM2 process manager
5. Starts the UI server (port 8101) and API server (port 3101)
6. Saves PM2 process list for auto-restart on reboot

**Sources:** [README.md:101-142]()

---

## SSH Configuration

The API host requires **passwordless SSH access** to the moOde host for runtime commands (service control, library updates, path verification).

```mermaid
sequenceDiagram
    participant User as "User (on API host)"
    participant APIHost as "API Host Shell"
    participant MoodeHost as "moOde Host<br/>(SSH server)"
    
    User->>APIHost: ssh-keygen -t ed25519
    APIHost-->>User: Key pair created<br/>~/.ssh/id_ed25519
    
    User->>APIHost: ssh-copy-id moode@<moode-ip>
    APIHost->>MoodeHost: Copy public key
    MoodeHost-->>APIHost: Key added to authorized_keys
    
    User->>APIHost: ssh moode@<moode-ip> sudo -n true
    APIHost->>MoodeHost: Test passwordless sudo
    MoodeHost-->>APIHost: Success (if sudoers configured)
    
    Note over APIHost,MoodeHost: API can now execute<br/>systemctl, moodeutl commands
```

### SSH Key Generation

On the **API host**, run:

```bash
ssh-keygen -t ed25519
```

When prompted for key file location, press **Enter** to accept the default (`~/.ssh/id_ed25519`). For headless/unattended operation, leave the passphrase empty (press Enter twice).

### Copy Public Key to moOde

```bash
ssh-copy-id moode@<moode-ip-address>
```

Replace `<moode-ip-address>` with your moOde host's IP address (e.g., `10.0.0.254`).

### Configure Sudoers on moOde

The API host needs to run specific `sudo` commands without a password prompt. On the **moOde host**, edit the sudoers file:

```bash
sudo visudo
```

Add this line at the end (replace `moode` with your SSH username if different):

```
moode ALL=(ALL) NOPASSWD: /usr/bin/systemctl, /var/www/util/moodeutl, /usr/bin/tee
```

This grants passwordless sudo for:
- `systemctl` (service control)
- `moodeutl` (moOde utility for database updates)
- `tee` (file writing for `.xinitrc` modifications)

### Verification

Test SSH connectivity and sudo access from the **API host**:

```bash
# Test SSH connection
ssh moode@<moode-ip> echo "SSH OK"

# Test sudo access
ssh moode@<moode-ip> sudo -n systemctl status mpd
```

Both commands should complete without password prompts.

**Sources:** [config.html:208-213](), [Diagram 7]()

---

## Initial Configuration

After installation completes, you must configure network settings and verify connectivity before using the system.

### Access config.html

Open a browser and navigate to:

```
http://<api-host-ip>:8101/config.html
```

Or use the main dashboard:

```
http://<api-host-ip>:8101/app.html
```

Then click the **Config** tab.

### Network & Runtime Card

The **Network & Runtime** card is the first configuration step. All other configuration sections remain locked (grayed out with `.blocked` CSS class) until runtime verification succeeds.

```mermaid
graph TB
    Start["Open config.html"]
    
    Start --> FillCard["Fill Network & Runtime card"]
    
    FillCard --> Fields["Set fields:<br/>• apiNodeIp<br/>• apiPort (3101)<br/>• uiPort (8101)<br/>• mpdHost<br/>• mpdPort (6600)<br/>• moodeSshHost (optional)<br/>• moodeSshUser (moode)<br/>• configTrackKey"]
    
    Fields --> Paths["Configure paths:<br/>• pathMusicLibraryRoot<br/>• pathMoodeUsbMount<br/>• pathPiMountBase<br/>• pathPodcastRoot (if podcasts enabled)"]
    
    Paths --> CheckBtn["Click 'Check SSH + Paths'"]
    
    CheckBtn --> RuntimeAPI["/config/runtime/check<br/>(SSH verification)"]
    
    RuntimeAPI --> Success{"All checks pass?"}
    
    Success -->|Yes| Unlock["Unlock other config cards<br/>Update pill status<br/>(green: ok)"]
    Success -->|No| ShowErrors["Display error details<br/>in runtimeCheckDetails<br/>(red: error)"]
    
    ShowErrors --> FixIssues["Fix SSH/path issues"]
    FixIssues --> CheckBtn
    
    Unlock --> Save["Click 'Save Configuration'"]
    Save --> Complete["Configuration complete<br/>Ready to use system"]
```

#### Required Fields

| Field ID | Purpose | Example Value | Auto-filled? |
|----------|---------|---------------|--------------|
| `apiNodeIp` | IP of API/UI host | `10.0.0.233` | Yes (from `location.hostname`) |
| `apiPort` | API server port | `3101` | Yes (default) |
| `uiPort` | UI server port | `8101` | Yes (default) |
| `mpdHost` | moOde MPD host IP | `10.0.0.254` | No (user must set) |
| `mpdPort` | MPD port | `6600` | Yes (default) |
| `moodeSshHost` | Optional SSH host override | (blank, defaults to mpdHost) | No |
| `moodeSshUser` | SSH username | `moode` | No |
| `configTrackKey` | API authentication key | `your-secret-key-here` | No |

#### Path Configuration

Path mapping is critical for podcast downloads and library operations:

| Field ID | Purpose | Example |
|----------|---------|---------|
| `pathMusicLibraryRoot` | MPD music root on moOde | `/var/lib/mpd/music` |
| `pathMoodeUsbMount` | Media mount point on moOde | `/media/SamsungMoode` |
| `pathPiMountBase` | Corresponding mount on API host | `/mnt/SamsungMoode` |
| `pathPodcastRoot` | Podcast directory on API host | `/var/lib/mpd/music/Podcasts` |

**Path Auto-fill Behavior:** Typing in `pathMoodeUsbMount` automatically suggests a value for `pathPiMountBase` by replacing `/media/` with `/mnt/`.

### Runtime Verification

Click **Check SSH + Paths** to execute runtime verification:

1. Backend calls `POST /config/runtime/check` with SSH host/user from form
2. Backend executes SSH commands to verify:
   - SSH connectivity (`ssh <host> echo test`)
   - Sudo access (`ssh <host> sudo -n true`)
   - Path existence (`ssh <host> test -d <path>`)
   - MPD connectivity (TCP socket test to `mpdHost:mpdPort`)
3. Results displayed in `#runtimeCheckDetails` div
4. Pill indicators update:
   - **Green dot**: All checks passed
   - **Red dot**: One or more checks failed

If checks fail, error messages appear in the **Network & Runtime** card. Common failures:

- **SSH connection refused**: Check firewall rules, verify SSH server running on moOde
- **Sudo requires password**: Configure sudoers (see SSH Configuration section)
- **Path not found**: Verify mount points exist on both hosts
- **MPD unreachable**: Check `mpdHost` IP, verify MPD running on moOde

### Save Configuration

After runtime verification succeeds, click **Save Configuration** (top or bottom of page). This writes all form values to `now-playing.config.json` via `POST /config/runtime`.

A modal dialog appears asking if you want to restart services. Click **Restart services now** to apply changes immediately.

**Sources:** [config.html:169-251](), [config.html:446-492]()

---

## Post-Install Verification

### Service Status

Check that PM2 services are running:

```bash
pm2 list
```

Expected output:

```
┌─────┬────────────────────┬─────────┬─────────┬──────────┐
│ id  │ name               │ status  │ restart │ uptime   │
├─────┼────────────────────┼─────────┼─────────┼──────────┤
│ 0   │ now-playing-ui     │ online  │ 0       │ 5m       │
│ 1   │ now-playing-api    │ online  │ 0       │ 5m       │
└─────┴────────────────────┴─────────┴─────────┴──────────┘
```

### API Health Check

Verify API server responds:

```bash
curl http://127.0.0.1:3101/now-playing
```

Expected response: JSON object with `state`, `file`, `artist`, etc. (may show empty fields if nothing is playing).

### UI Access

Open browser to:

```
http://<api-host-ip>:8101/app.html
```

You should see the main dashboard with hero transport controls and tabs.

### moOde Connectivity

In the browser, navigate to **Config** tab and check pill status at top:

- **API pill**: Should show green dot and `<ip>:3101`
- **Web pill**: Should show green dot and `<ip>:8101`
- **moOde pill**: Should show green dot after successful runtime verification

If moOde pill is red, revisit the SSH Configuration and Runtime Verification steps.

**Sources:** [README.md:101-142](), [config.html:132-138]()

---

## Directory Structure

After installation, the now-playing directory contains:

```
now-playing/
├── data/                         # Runtime data (created on first run)
│   ├── art-cache/               # Album art cache (SHA-1 keyed)
│   ├── animated-art-cache.json  # Motion art metadata cache
│   ├── animated-art-h264/       # Transcoded H264 videos
│   ├── podcast-maps/            # Podcast RSS metadata
│   ├── peppy-last-push.json     # Peppy profile persistence
│   └── youtube-resolve-cache.json
├── integrations/                # External system integrations
│   ├── alexa/                   # Alexa skill code
│   ├── moode/                   # moOde-specific utilities
│   └── vibe/                    # Last.fm vibe generator
├── scripts/                     # Installation/utility scripts
│   ├── install.sh
│   └── uninstall.sh
├── styles/                      # CSS files for UI pages
├── *.html                       # UI entry points
├── moode-nowplaying-api.mjs     # Main API server
├── now-playing.config.json      # Configuration file (created on first run)
├── package.json
└── README.md
```

**Sources:** [README.md:1-153]()

---

## Uninstallation

### Standard Uninstall

Stops services and removes PM2 process entries, but preserves installation directory and configuration:

```bash
curl -fsSL https://raw.githubusercontent.com/teacherguy2020/now-playing/main/scripts/uninstall.sh | bash
```

### Complete Purge

Removes installation directory, configuration file, and all cached data:

```bash
curl -fsSL https://raw.githubusercontent.com/teacherguy2020/now-playing/main/scripts/uninstall.sh | bash -s -- --purge -y
```

The `-y` flag skips confirmation prompts.

**Sources:** [README.md:143-152]()

---

## Troubleshooting Common Issues

### Port Already in Use

**Symptom:** API or UI server fails to start, PM2 shows `errored` status.

**Solution:** Change ports during installation:

```bash
curl -fsSL https://raw.githubusercontent.com/teacherguy2020/now-playing/main/scripts/install.sh | bash -s -- --port 4000
```

Or manually edit `now-playing.config.json` and restart services:

```bash
pm2 restart all
```

### SSH Permission Denied

**Symptom:** Runtime verification fails with "Permission denied (publickey)".

**Solution:**
1. Verify public key copied: `ssh moode@<moode-ip> cat ~/.ssh/authorized_keys`
2. Check SSH key permissions: `chmod 600 ~/.ssh/id_ed25519`
3. Re-run `ssh-copy-id moode@<moode-ip>`

### MPD Connection Refused

**Symptom:** moOde pill shows red, runtime check reports MPD unreachable.

**Solution:**
1. Verify MPD running on moOde: `ssh moode@<moode-ip> systemctl status mpd`
2. Check firewall rules on moOde allow port 6600 from API host
3. Test direct connection: `telnet <moode-ip> 6600`

### Configuration Not Persisting

**Symptom:** Settings revert after page reload or service restart.

**Solution:**
1. Ensure you clicked **Save Configuration** (not just form submit)
2. Check file permissions: `ls -la ~/now-playing/now-playing.config.json`
3. Verify no syntax errors in config JSON (use **Format JSON** button in Advanced section)

**Sources:** [config.html:405-428]()

---

## Next Steps

With installation and initial configuration complete:

1. **Explore the main dashboard**: Open [Main Dashboard (app.html)](#2.1) to access all features
2. **Configure features**: Enable podcasts, radio, Alexa, ratings in [Configuration Basics](#1.3)
3. **Set up display pages**: Push Peppy or Player views to moOde screen (see [Display Pages](#2.2))
4. **Test playback control**: Use [Transport Controls](#5.2) to verify MPD integration

**Sources:** [README.md:78-94]()

# Configuration Basics




## Purpose and Scope

This page documents the `config.html` interface and the system's configuration workflow. It covers network settings, runtime verification, the track key authentication system, feature toggles, and configuration persistence. For detailed information about specific features enabled by these toggles, see their dedicated pages: Alexa ([6.1](#6.1)), Podcasts ([4.4](#4.4)), Queue Wizard ([3](#3)), and Library Health ([4.1](#4.1)).

---

## Configuration Interface Overview

The configuration system is accessed via `config.html`, which provides a guided setup workflow with a **runtime gate pattern**. The interface is organized as a series of cards, where the Network & Runtime card must be completed first before other configuration options become available.

```mermaid
graph TB
    Browser["User Browser<br/>(config.html)"]
    
    subgraph "Configuration UI Cards"
        NetworkCard["Network & Runtime Card<br/>(unlocked by default)"]
        GateCards["Feature Cards<br/>(podcasts, radio, ratings, etc.)<br/>class: .gateCard"]
    end
    
    subgraph "Backend API"
        RuntimeAPI["/config/runtime<br/>GET: load config<br/>POST: save config"]
        SSHExec["SSH Command Execution<br/>systemctl, moodeutl"]
    end
    
    subgraph "Storage"
        LocalStorage["localStorage<br/>secrets cache"]
        ConfigJSON["now-playing.config.json<br/>server-side config"]
    end
    
    Browser --> NetworkCard
    NetworkCard -->|"Check SSH + Paths"| RuntimeAPI
    RuntimeAPI --> SSHExec
    
    RuntimeAPI -->|"runtimeReady = true"| GateCards
    GateCards -.->|blocked until ready| NetworkCard
    
    Browser -->|Save| RuntimeAPI
    RuntimeAPI --> ConfigJSON
    Browser --> LocalStorage
    
    LocalStorage -.->|"secrets:<br/>trackKey,<br/>lastfmApiKey,<br/>pushoverToken"| Browser
```

**Sources:** [config.html:169-252](), [config.html:885-890](), [config.html:958-1102]()

The interface features status pills at the top showing API, Web, Alexa, and moOde host connectivity. These pills change color based on verification status (neutral/good/warn/bad).

---

## Network & Runtime Setup

The Network & Runtime card ([config.html:169-252]()) is the mandatory first step. It configures the core connectivity parameters between the now-playing system and moOde host.

### Network Configuration Fields

| Field | Purpose | Default | Notes |
|-------|---------|---------|-------|
| **API Node IP** | IP of webserver/API host | Auto-detected from page host | Where this system runs |
| **API Port** | Backend API port | `3101` | Express server port |
| **UI Port** | Frontend web port | `8101` | Static file server port |
| **MPD Host** | moOde player IP/hostname | (user-supplied) | Required, no default |
| **MPD Port** | MPD daemon port | `6600` | Standard MPD port |
| **moOde SSH Host** | SSH target (optional override) | Defaults to MPD host | For remote commands |
| **moOde SSH User** | SSH username | `moode` | Must have sudo access |

**Sources:** [config.html:172-207](), [config.html:468-492]()

### Path Configuration

Three path fields define filesystem locations:

1. **Music Library Root** (`pathMusicLibraryRoot`) - Where MPD reads music files (default: `/var/lib/mpd/music`)
2. **moOde USB Mount** (`pathMoodeUsbMount`) - Mount point on moOde host (e.g., `/media/SamsungMoode`)
3. **API Host Mount Base** (`pathPiMountBase`) - Corresponding mount on the API host (e.g., `/mnt/SamsungMoode`)

The UI auto-fills field (2) when typing in field (1) to maintain path correspondence.

**Sources:** [config.html:229-243](), [config.html:1064-1067]()

### SSH Key Setup

The system requires passwordless SSH from the API host to moOde. A collapsible help section ([config.html:208-214]()) provides the commands:

```bash