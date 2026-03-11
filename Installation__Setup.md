# Installation & Setup

# Installation & Setup

Relevant source files

* [README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md)
* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [docs/03-alexa.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/03-alexa.md)
* [docs/13-theme.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/13-theme.md)
* [docs/15-moode-remote-display-blanking-fix.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/15-moode-remote-display-blanking-fix.md)
* [docs/17-youtube.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/17-youtube.md)
* [docs/README.md](https://github.com/teacherguy2020/now-playing/blob/8de63591/docs/README.md)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)

This page guides you through installing the now-playing system, configuring SSH connectivity between the API host and moOde player, and verifying the initial setup. For details about the overall system architecture and component relationships, see [System Architecture](/teacherguy2020/now-playing/1.1-system-architecture). For configuring features and advanced settings after installation, see [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics).

---

## Prerequisites

The now-playing system requires specific software dependencies on the **API/UI host** (the machine that will run the backend API server and serve web UI pages).

### Required Software

| Dependency | Purpose | Verification Command |
| --- | --- | --- |
| **Node.js** | JavaScript runtime for API server | `node -v` |
| **npm** | Package manager | `npm -v` |
| **mpc** | MPD client for moOde control | `mpc --version` |
| **PM2** | Process manager for service persistence | `pm2 -v` |

### Installation Commands (Debian/Raspberry Pi OS)

If Node.js is not installed, consult the official Node.js documentation for your platform before proceeding.

**Sources:** [README.md103-127](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L103-L127)

---

## Installation Topology

The system supports two deployment modes. The **split-box** topology is strongly recommended for optimal performance and separation of concerns.

**Key Differences:**

* **Split-box**: now-playing system runs on a separate host from moOde. API host connects to moOde via network (SSH and MPD). This is the recommended production topology.
* **Single-box**: Both moOde and now-playing run on the same Raspberry Pi. Simplifies deployment but may impact audio performance under heavy UI load.

**Sources:** [README.md23](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L23-L23) [config.html169-251](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L251)

---

## Quick Install

### Install Command

Run this command on the **API/UI host** (not on the moOde host):

### Installation Flags

| Flag | Purpose | Example |
| --- | --- | --- |
| `--ref <branch|tag|sha>` | Specify git reference to install | `--ref main` or `--ref v1.2.3` |
| `--repo <url>` | Use alternative repository URL | `--repo https://github.com/user/fork` |
| `--install-dir <path>` | Set custom installation directory | `--install-dir /opt/now-playing` |
| `--port <number>` | Set custom API port (default: 3101) | `--port 4000` |
| `--mode <split|single-box>` | Deployment mode | `--mode split` |

### What the Installer Does

The `install.sh` script performs these operations:

1. Clones repository to installation directory (default: `~/now-playing`)
2. Runs `npm install` to install Node.js dependencies
3. Creates `now-playing.config.json` if it doesn't exist
4. Registers services with PM2 process manager
5. Starts the UI server (port 8101) and API server (port 3101)
6. Saves PM2 process list for auto-restart on reboot

**Sources:** [README.md101-142](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L101-L142)

---

## SSH Configuration

The API host requires **passwordless SSH access** to the moOde host for runtime commands (service control, library updates, path verification).

### SSH Key Generation

On the **API host**, run:

When prompted for key file location, press **Enter** to accept the default (`~/.ssh/id_ed25519`). For headless/unattended operation, leave the passphrase empty (press Enter twice).

### Copy Public Key to moOde

Replace `<moode-ip-address>` with your moOde host's IP address (e.g., `10.0.0.254`).

### Configure Sudoers on moOde

The API host needs to run specific `sudo` commands without a password prompt. On the **moOde host**, edit the sudoers file:

Add this line at the end (replace `moode` with your SSH username if different):

```
moode ALL=(ALL) NOPASSWD: /usr/bin/systemctl, /var/www/util/moodeutl, /usr/bin/tee
```

This grants passwordless sudo for:

* `systemctl` (service control)
* `moodeutl` (moOde utility for database updates)
* `tee` (file writing for `.xinitrc` modifications)

### Verification

Test SSH connectivity and sudo access from the **API host**:

Both commands should complete without password prompts.

**Sources:** [config.html208-213](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L213) [Diagram 7](https://github.com/teacherguy2020/now-playing/blob/8de63591/Diagram 7)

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

#### Required Fields

| Field ID | Purpose | Example Value | Auto-filled? |
| --- | --- | --- | --- |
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
| --- | --- | --- |
| `pathMusicLibraryRoot` | MPD music root on moOde | `/var/lib/mpd/music` |
| `pathMoodeUsbMount` | Media mount point on moOde | `/media/SamsungMoode` |
| `pathPiMountBase` | Corresponding mount on API host | `/mnt/SamsungMoode` |
| `pathPodcastRoot` | Podcast directory on API host | `/var/lib/mpd/music/Podcasts` |

**Path Auto-fill Behavior:** Typing in `pathMoodeUsbMount` automatically suggests a value for `pathPiMountBase` by replacing `/media/` with `/mnt/`.

### Runtime Verification

Click **Check SSH + Paths** to execute runtime verification:

1. Backend calls `POST /config/runtime/check` with SSH host/user from form
2. Backend executes SSH commands to verify:
   * SSH connectivity (`ssh <host> echo test`)
   * Sudo access (`ssh <host> sudo -n true`)
   * Path existence (`ssh <host> test -d <path>`)
   * MPD connectivity (TCP socket test to `mpdHost:mpdPort`)
3. Results displayed in `#runtimeCheckDetails` div
4. Pill indicators update:
   * **Green dot**: All checks passed
   * **Red dot**: One or more checks failed

If checks fail, error messages appear in the **Network & Runtime** card. Common failures:

* **SSH connection refused**: Check firewall rules, verify SSH server running on moOde
* **Sudo requires password**: Configure sudoers (see SSH Configuration section)
* **Path not found**: Verify mount points exist on both hosts
* **MPD unreachable**: Check `mpdHost` IP, verify MPD running on moOde

### Save Configuration

After runtime verification succeeds, click **Save Configuration** (top or bottom of page). This writes all form values to `now-playing.config.json` via `POST /config/runtime`.

A modal dialog appears asking if you want to restart services. Click **Restart services now** to apply changes immediately.

**Sources:** [config.html169-251](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L251) [config.html446-492](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L446-L492)

---

## Post-Install Verification

### Service Status

Check that PM2 services are running:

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

Expected response: JSON object with `state`, `file`, `artist`, etc. (may show empty fields if nothing is playing).

### UI Access

Open browser to:

```
http://<api-host-ip>:8101/app.html
```

You should see the main dashboard with hero transport controls and tabs.

### moOde Connectivity

In the browser, navigate to **Config** tab and check pill status at top:

* **API pill**: Should show green dot and `<ip>:3101`
* **Web pill**: Should show green dot and `<ip>:8101`
* **moOde pill**: Should show green dot after successful runtime verification

If moOde pill is red, revisit the SSH Configuration and Runtime Verification steps.

**Sources:** [README.md101-142](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L101-L142) [config.html132-138](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L132-L138)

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

**Sources:** [README.md1-153](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L1-L153)

---

## Uninstallation

### Standard Uninstall

Stops services and removes PM2 process entries, but preserves installation directory and configuration:

### Complete Purge

Removes installation directory, configuration file, and all cached data:

The `-y` flag skips confirmation prompts.

**Sources:** [README.md143-152](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L143-L152)

---

## Troubleshooting Common Issues

### Port Already in Use

**Symptom:** API or UI server fails to start, PM2 shows `errored` status.

**Solution:** Change ports during installation:

Or manually edit `now-playing.config.json` and restart services:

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

**Sources:** [config.html405-428](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L405-L428)

---

## Next Steps

With installation and initial configuration complete:

1. **Explore the main dashboard**: Open [Main Dashboard (app.html)](/teacherguy2020/now-playing/2.1-main-dashboard-(app.html)) to access all features
2. **Configure features**: Enable podcasts, radio, Alexa, ratings in [Configuration Basics](/teacherguy2020/now-playing/1.3-configuration-basics)
3. **Set up display pages**: Push Peppy or Player views to moOde screen (see [Display Pages](/teacherguy2020/now-playing/2.2-display-pages))
4. **Test playback control**: Use [Transport Controls](/teacherguy2020/now-playing/5.2-transport-controls) to verify MPD integration

**Sources:** [README.md78-94](https://github.com/teacherguy2020/now-playing/blob/8de63591/README.md#L78-L94)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/1.2-installation-and-setup
