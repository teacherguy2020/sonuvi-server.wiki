# Runtime Verification

# Runtime Verification

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)

## Purpose and Scope

Runtime verification is the automated system that validates the now-playing server's connectivity to the moOde audio player and verifies critical filesystem paths before enabling advanced administrative features. This verification acts as a prerequisite gate—users must successfully verify SSH connectivity, path accessibility, and network endpoints before feature-specific cards (Podcasts, Ratings, Alexa, etc.) become operational.

This page documents the verification workflow, status pill indicators, feature gate mechanism, and the underlying checks performed against the moOde host. For information about the configuration values being verified, see [Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management). For SSH-based operations that depend on successful verification, see [Service Control](/teacherguy2020/now-playing/9.2-service-control).

---

## Verification Workflow

The runtime verification process follows a two-phase pattern: initial configuration and on-demand verification.

### Verification Flow

**Sources:** [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522) [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html769-782](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L769-L782)

---

## Status Pill System

The status pill bar displays four real-time indicators at the top of configuration pages, providing immediate visual feedback about system health.

### Pill Indicator Architecture

### Pill State Definitions

| Pill ID | Purpose | States |
| --- | --- | --- |
| `apiPill` | Shows API server reachability | `neutral` (loading), `good` (reachable) |
| `webPill` | Shows UI server reachability | `neutral` (loading), `good` (reachable) |
| `alexaPill` | Shows Alexa public domain health | `off` (disabled), `warn` (missing domain), `good` (verified), `neutral` (unknown) |
| `moodePill` | Shows moOde host verification | `neutral` (not verified), `good` (verified), `bad` (failed) |

The `setPillState()` function updates both the dot color and border color of each pill element, using CSS box-shadow for the glow effect.

**Sources:** [config.html765-782](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L765-L782) [config.html132-139](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L132-L139) [config.html452-464](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L452-L464)

---

## Feature Gate Mechanism

The feature gate system prevents user interaction with advanced features until runtime verification succeeds. Cards marked with the `gateCard` class are visually blocked and functionally disabled when `runtimeReady` is false.

### Gate Control Flow

### Blocked Card Styling

When `runtimeReady` is `false`, `applyRuntimeGate()` applies the `blocked` class to all elements with class `gateCard`:

```
.cfgCard.blocked {
  opacity: .45;
  filter: grayscale(.35);
}

.cfgCard.blocked * {
  pointer-events: none !important;
}
```

This creates a visually dimmed, non-interactive state. Once verification succeeds, the class is removed and cards become fully functional.

**Sources:** [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html36-37](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L36-L37) [config.html254-402](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L254-L402)

---

## SSH Connectivity Verification

SSH connectivity is the most critical verification check, as most administrative operations require SSH access to the moOde host.

### SSH Verification Components

### SSH Host Resolution

If `moodeSshHost` is left blank, the system defaults to using `mpdHost` as the SSH target. This simplifies configuration when the MPD server and SSH server are the same machine (typical moOde setup).

### Sudo Access Requirement

The verification checks not only SSH connectivity but also **passwordless sudo access**. The backend runs `sudo -n true` (non-interactive mode) to verify the SSH user can execute privileged commands without password prompts. This is required for operations like:

* Starting/stopping services (`systemctl`)
* Modifying moOde configuration (`moodeutl`)
* Writing to system directories

### SSH Key Setup Help

The UI provides expandable SSH setup instructions at [config.html208-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L214):

1. Generate key: `ssh-keygen -t ed25519`
2. Copy to moOde: `ssh-copy-id moode@<mpdHost>`
3. Test connection: `ssh moode@<mpdHost> 'echo ok'`

The help text dynamically populates the commands with the current `mpdHost` value.

**Sources:** [config.html188-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L188-L214) [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522) [config.html1062-1069](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1062-L1069)

---

## Path Validation

Path validation ensures that critical filesystem directories exist and are accessible from both the moOde host (via SSH) and the API host (via mounted filesystems).

### Path Verification Matrix

### Auto-Fill Behavior

When the user types into `pathMoodeUsbMount` (moOde USB mount path), the system auto-fills `pathPiMountBase` with a corresponding path for the API host. This assumes a naming convention where the mount base uses the same drive name:

* User types: `/media/SamsungMoode`
* System fills: `/mnt/SamsungMoode`

This is a convenience feature documented at [config.html243](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L243-L243): "Typing in (1) auto-fills path (2)."

### Path Verification Results

Each path gets a status light that displays:

* **Green** (`good`): Path exists and is accessible
* **Red** (`bad`): Path does not exist or is not accessible
* **Cyan** (`neutral`): Not yet verified

The detailed results appear in `runtimeCheckDetails`, listing each path with a ✓ or ✗ indicator.

**Sources:** [config.html229-243](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L229-L243) [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522)

---

## Network Endpoint Checks

Beyond SSH and paths, runtime verification tests network connectivity to key endpoints.

### Endpoint Verification Table

| Endpoint | Input Field | Verification Method | Pill Updated |
| --- | --- | --- | --- |
| API Server | `apiNodeIp:apiPort` | Config load success | `apiPill` |
| Web UI | `(current host):uiPort` | Page load success | `webPill` |
| Alexa Domain | `alexaDomain` | HTTPS GET `/alexa/health` | `alexaPill` |
| MPD Server | `mpdHost:mpdPort` | TCP socket connect | `moodePill` (partial) |
| moOde Base URL | `moodeBaseUrl` or derived | HTTP GET `/command/?cmd=status` | `moodePill` (partial) |

### Alexa Domain Verification

The Alexa domain check is a separate operation triggered by the "Check domain" button at [config.html313](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L313-L313) It performs an HTTPS request to `https://<alexaDomain>/alexa/health` with the track key header and expects a JSON response with `{ok: true}`.

The `checkAlexaDomain()` function at [config.html1524-1567](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1524-L1567) handles this check and updates:

* `alexaDomainLight` indicator
* `alexaDomainCheckStatus` text
* `alexaPill` state

### Auto-Verification Triggers

The system automatically triggers Alexa domain verification when:

1. Config loads with Alexa enabled
2. A non-empty `alexaDomain` value exists
3. A track key is available

This happens in the background at [config.html1007-1009](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1007-L1009) using `setTimeout()` to avoid blocking the UI.

**Sources:** [config.html1524-1567](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1524-L1567) [config.html304-315](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L304-L315) [config.html1007-1009](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1007-L1009)

---

## Lights System

The "lights" system provides inline visual feedback next to input fields, using colored dots that match the pill color scheme.

### Light Implementation

### Light Styling

Each light is an inline `<span>` with dynamic styles:

The `setLight()` function updates the background color and box-shadow based on state.

### MPD Host Special Case

The MPD host input has a composite indicator combining a light dot and verification text. The `setMpdHostLight()` function at [config.html1583-1595](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1583-L1595) updates both:

* Light color
* Text content in `mpdHostVerifyText` (e.g., "verified", "not verified", "failed")

**Sources:** [config.html1570-1595](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1570-L1595) [config.html174-310](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L174-L310)

---

## Manual Verification Trigger

Users can manually trigger runtime verification at any time by clicking the "Check SSH + Paths" button.

### Verification Button Flow

### Silent Mode

The `checkRuntimeEnv()` function accepts a `silent` parameter. When `true`, verification runs without displaying error alerts to the user. This is used during:

1. Initial page load (auto-verification)
2. Config reload operations

When `false` (manual button click), errors display as browser alerts.

### Payload Collection

The `collectRuntimePayload()` function at [config.html1358-1424](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1358-L1424) gathers all form values into a structured payload:

This payload is sent to the backend for verification.

**Sources:** [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522) [config.html1358-1424](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1358-L1424) [config.html245-251](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L245-L251)

---

## Status Display Components

Verification results are communicated through multiple UI elements that provide both summary and detailed information.

### Status Element Architecture

| Element ID | Location | Purpose | Content Type |
| --- | --- | --- | --- |
| `runtimeCheckStatus` | Below "Check" button | Summary status message | Text |
| `runtimeCheckDetails` | Below status | Detailed check results | HTML list |
| `mpdHostVerifyText` | MPD host label | MPD-specific status | Text |
| Pill indicators | Top bar | System-wide health | Visual dots |
| Light indicators | Field labels | Per-field validation | Colored dots |

### Status Message Examples

**Success (all checks pass):**

```
✓ Runtime environment verified
```

**Partial failure:**

```
⚠ Runtime checks completed with warnings (see details below)
```

**Complete failure:**

```
✗ Runtime verification failed
```

### Details Display Format

The `runtimeCheckDetails` element displays a bulleted list of check results:

The backend may auto-create missing directories for certain paths (like podcast root) and report them as warnings rather than errors.

**Sources:** [config.html250-251](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L250-L251) [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522)

---

## Integration with Configuration Workflow

Runtime verification is integrated into the broader configuration workflow as a mandatory prerequisite step.

### Configuration Sequence

### UI Hint Guidance

The Network & Runtime card displays a prominent hint at [config.html171](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L171-L171):

> **Step 1:** Fill this card, then click **Check SSH + Paths** to unlock the other modules.

This guides users through the required sequence and makes it clear that feature configuration cannot proceed without successful verification.

### Auto-Verification on Load

When the page loads via `loadCfg()` at [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102) the system automatically attempts verification:

This silent verification (no error alerts) updates the pill states and feature gates based on the saved configuration values, providing immediate feedback about system health.

**Sources:** [config.html958-1102](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L958-L1102) [config.html1097](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1097-L1097) [config.html169-252](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L169-L252)

---

## Error Handling and Recovery

The verification system implements multiple layers of error handling to guide users toward successful configuration.

### Error Scenarios and Recovery

| Error Type | Symptom | Recovery Action |
| --- | --- | --- |
| SSH connection refused | `moodePill` red, "SSH connection failed" | Verify moOde is reachable; check firewall; ensure SSH is enabled on moOde |
| SSH timeout | `moodePill` red, "SSH timeout" | Check network connectivity; verify IP address is correct |
| Sudo access denied | Warning in details, "Sudo check failed" | Configure passwordless sudo on moOde for the SSH user |
| Path not found | Red light, "path does not exist" | Create directory on moOde or correct path in config |
| MPD unreachable | `moodePill` yellow, "MPD not reachable" | Verify MPD port (default 6600); ensure MPD is running |
| Track key missing | Alert on verify attempt | Enter track key in config (required for verification) |

### Graceful Degradation

If verification partially succeeds (e.g., SSH works but some paths are missing), the system:

1. Sets `moodePill` to `warn` (yellow) instead of `bad` (red)
2. Shows warnings (⚠) in the details list
3. May still set `runtimeReady = true` if core requirements pass
4. Allows proceeding with caution

This prevents blocking users entirely when only non-critical paths are misconfigured.

### Re-Verification

Users can click "Check SSH + Paths" repeatedly to re-test after making configuration changes. Each click:

1. Clears previous status messages
2. Re-collects form values
3. Sends a fresh verification request
4. Updates all indicators with new results

There is no throttling or cooldown on verification attempts.

**Sources:** [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522) [config.html1497-1520](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1497-L1520)

---

## Backend Verification Endpoint

The verification logic executes in the backend via the `/config/runtime/check` endpoint (referenced but not shown in the provided files).

### Expected Request Format

### Expected Response Format

The frontend parses this response and updates UI elements accordingly. The `ok` field at the top level indicates overall success, while individual sections have their own `ok` fields for granular status reporting.

**Sources:** [config.html1426-1522](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1426-L1522) [config.html1497-1520](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1497-L1520)

---

## Related Pages

* **[Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management)**: Structure of `now-playing.config.json` and configuration values
* **[Service Control](/teacherguy2020/now-playing/9.2-service-control)**: SSH-based operations that require verified connectivity (mpdscribble, peppymeter control)
* **[Diagnostics Interface](/teacherguy2020/now-playing/9.3-diagnostics-interface)**: Testing tools and endpoint validation
* **[Installation & Setup](/teacherguy2020/now-playing/1.2-installation-and-setup)**: Initial SSH key configuration and prerequisites

---

Source: https://deepwiki.com/teacherguy2020/now-playing/9.4-runtime-verification
