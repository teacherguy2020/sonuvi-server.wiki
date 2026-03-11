# Service Control

# Service Control

Relevant source files

* [config.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html)
* [library-health.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/library-health.html)
* [podcasts.html](https://github.com/teacherguy2020/now-playing/blob/8de63591/podcasts.html)

**Purpose**: This page documents the SSH-based service management system that allows the now-playing system to remotely control services running on the moOde audio player host. This includes starting/stopping scrobbling services (`mpdscribble`), VU meter display services (`peppymeter`), and other moOde system services via `systemctl` commands.

For information about moOde display URL control and `.xinitrc` modification, see [moOde Display Control](/teacherguy2020/now-playing/6.3-moode-display-control). For runtime configuration and feature flags, see [Configuration Management](/teacherguy2020/now-playing/9.1-configuration-management). For SSH connectivity verification, see [Runtime Verification](/teacherguy2020/now-playing/9.4-runtime-verification).

---

## Overview

The Service Control subsystem enables administrative operations on moOde services without requiring direct access to the moOde host. All service control actions are:

1. **SSH-based**: Commands execute via SSH from the API host to the moOde host
2. **Feature-gated**: Requires runtime verification and explicit feature enablement
3. **Authenticated**: Requires the `x-track-key` header for all control actions
4. **Asynchronous**: Status polling patterns prevent UI blocking during slow SSH operations

The primary use case is controlling `mpdscribble` (Last.fm scrobbling service) directly from the configuration interface, with architecture designed to support additional services like `peppymeter`.

**Sources**: [config.html158](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L158-L158) [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) Diagram 7 (Architecture overview)

---

## Architecture

### SSH Command Flow

**Sources**: [config.html849-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L849-L883) Diagram 1 (System Topology), Diagram 7 (Configuration & Library Management)

---

### Runtime Gate Pattern

Service controls are blocked until runtime verification succeeds. The `applyRuntimeGate()` function disables all service cards when `runtimeReady` is false.

The gate mechanism prevents users from attempting service control operations before SSH credentials are verified. All cards with class `.gateCard` receive CSS class `.blocked` which applies `opacity: 0.45`, `filter: grayscale(0.35)`, and `pointer-events: none` to all descendant elements.

**Sources**: [config.html36-37](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L36-L37) [config.html885-890](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L885-L890) [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289)

---

## mpdscribble Control

`mpdscribble` is a Last.fm/Libre.fm scrobbling daemon that submits track play events from MPD. The now-playing system provides UI controls to manage this service remotely.

### UI Components

The mpdscribble card in `config.html` provides:

| Element | ID | Purpose |
| --- | --- | --- |
| Feature checkbox | `featureMpdscribbleControl` | Enables/disables all service controls |
| Status text | `mpdscribbleStatus` | Displays current service state |
| Refresh button | `mpdscribbleRefreshBtn` | Queries current status |
| Start button | `mpdscribbleStartBtn` | Starts the service |
| Stop button | `mpdscribbleStopBtn` | Stops the service |

The status text format is: `"Status: {marker} ({host})"` where marker is `"running"`, `"stopped"`, or `"not installed"`.

**Sources**: [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289)

---

### Status Refresh Flow

The status endpoint returns:

**Sources**: [config.html849-864](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L849-L864)

---

### Action Execution Flow

Valid actions are: `"start"`, `"stop"`. The `"refresh"` button directly calls `refreshMpdscribbleStatus()` without an action POST.

**Sources**: [config.html866-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L866-L883)

---

### Feature Synchronization

The `syncMpdscribbleUi()` function enforces feature flag state:

This function is called:

* On page load after configuration is loaded ([config.html1028](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1028-L1028))
* When the feature checkbox changes state
* After saving configuration

**Sources**: [config.html838-847](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L847)

---

## Backend API

### Service Status Endpoint

**Route**: `GET /config/services/mpdscribble/status`

This endpoint is likely implemented in `runtime-admin.routes.mjs` (the backend route file for service control operations, importance score 554.18 based on the architecture diagrams).

Expected response format:

The backend executes:

Then parses the output to determine:

* **installed**: Command exit code is not 4 (service not found)
* **running**: Output contains "Active: active (running)"
* **host**: From configuration (`moode.sshHost` or derived from `mpd.host`)

**Sources**: [config.html853](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L853-L853) Diagram 7 (Service Control Architecture)

---

### Service Action Endpoint

**Route**: `POST /config/services/mpdscribble/action`

**Headers**: `x-track-key` (required for authentication)

**Request body**:

**Response**:

The backend executes:

Where `<action>` is `start` or `stop`. The operation is synchronous—the API waits for the SSH command to complete before responding. After receiving the response, the UI automatically calls the status endpoint to verify the new state.

**Sources**: [config.html872-878](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L872-L878)

---

## peppymeter Control

While `peppymeter` service control follows the same architecture as `mpdscribble`, the UI implementation is less prominent in the provided code. The service control would follow identical patterns:

* Feature flag: `featurePeppymeterControl` (hypothetical, following naming convention)
* Status endpoint: `/config/services/peppymeter/status`
* Action endpoint: `/config/services/peppymeter/action`
* Actions: `start`, `stop`, `restart`

The `peppymeter` service provides VU meter data that is POSTed to the now-playing API at `/peppy/vumeter` approximately 10 times per second. Controlling this service allows administrators to:

1. Stop VU meter data transmission when not using Peppy displays
2. Restart the service if data stops flowing
3. Verify the service is running when Peppy displays show no needle movement

**Sources**: Diagram 1 (System Topology - PeppyMeter data flow), Diagram 7 (Service Control mention)

---

## Configuration Integration

### Feature Flags

Service control features are controlled by configuration flags in `now-playing.config.json`:

These flags are loaded via `GET /config/runtime` and synchronized to UI checkboxes. When a flag is disabled:

* The service card becomes grayed out and non-interactive
* Status text shows "controls disabled"
* Action buttons are set to `disabled` state

**Sources**: [config.html1025-1026](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1025-L1026) [config.html838-847](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L847)

---

### Configuration Save Flow

When configuration is saved (via `saveCfg()`), the service control feature flag is included in the POST payload:

After a successful save, the system prompts for a service restart via the restart modal. This modal offers:

* **Later**: Dismiss the modal, changes take effect next time services restart
* **Restart services now**: Execute immediate restart (implementation details in backend)

**Sources**: [config.html1143-1155](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1143-L1155) [config.html435-444](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L435-L444)

---

## SSH Configuration Requirements

Service control operations require properly configured SSH access from the API host to the moOde host. The configuration must specify:

| Config Path | Purpose | Example |
| --- | --- | --- |
| `moode.sshHost` | Target host for SSH commands | `"10.0.0.254"` or `"moode.local"` |
| `moode.sshUser` | SSH username | `"moode"` (default) |
| SSH key authentication | Passwordless sudo access | `~/.ssh/id_ed25519` |

The setup process is documented in [config.html208-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L214) with commands:

The SSH user must have passwordless sudo access for `systemctl` commands. If sudo prompts for a password, service control operations will fail with timeout errors.

**Sources**: [config.html208-214](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L208-L214) [config.html1046-1059](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1046-L1059)

---

## Error Handling

### Common Failure Modes

1. **SSH connection failure**

   * Status shows: "Status: SSH connection failed"
   * Cause: Network unreachable, SSH daemon not running, firewall blocking port 22
   * Resolution: Verify network connectivity, check SSH service on moOde host
2. **Authentication failure**

   * Status shows: "Status: Permission denied (publickey)"
   * Cause: SSH key not copied to moOde host, wrong username
   * Resolution: Re-run `ssh-copy-id`, verify `sshUser` configuration
3. **Sudo permission denied**

   * Status shows: "Status: action failed (sudo: no tty present)"
   * Cause: SSH user lacks passwordless sudo for systemctl
   * Resolution: Add sudoers rule on moOde host
4. **Service not installed**

   * Status shows: "Status: not installed"
   * Cause: Service package not present on moOde host
   * Resolution: Install service (e.g., `sudo apt install mpdscribble`)
5. **Track key missing**

   * Log shows: "Track key is required for mpdscribble actions."
   * Cause: No track key configured in Network & Runtime card
   * Resolution: Set track key in configuration

**Sources**: [config.html862-863](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L862-L863) [config.html881-882](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L881-L882) [config.html868](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L868-L868)

---

## State Management

### Client State Variables

The `mpdscribbleLastStatus` global variable caches the most recent status response. This allows:

* Status display without re-querying the API
* Comparison of states before/after actions
* Offline display of last known state

The variable is updated by `refreshMpdscribbleStatus()` after every successful status fetch.

**Sources**: [config.html838](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L838) [config.html856](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L856-L856)

---

### UI State Synchronization

The mpdscribble UI state is synchronized at multiple points:

1. **Initial page load**: [config.html1098-1100](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1098-L1100)

   * Load configuration
   * Apply feature flag to checkbox
   * Call `syncMpdscribbleUi()`
   * If feature enabled, call `refreshMpdscribbleStatus()`
2. **Feature checkbox change**:

   * User toggles checkbox
   * Call `syncMpdscribbleUi()` to enable/disable buttons
3. **Configuration save**:

   * User clicks "Save Configuration"
   * Feature flag written to config file
   * Call `syncMpdscribbleUi()` to reflect saved state
4. **Action completion**:

   * User clicks Start/Stop
   * Action POST completes
   * Call `refreshMpdscribbleStatus()` to update display

This ensures the UI always reflects both the configuration state (feature enabled/disabled) and the runtime state (service running/stopped).

**Sources**: [config.html1098-1100](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L1098-L1100) [config.html838-847](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L847)

---

## Extension Pattern

The service control architecture is designed to support additional services beyond `mpdscribble`. To add a new service:

1. **Add feature flag**: `features.{serviceName}Control` in configuration
2. **Create UI card**: Copy pattern from mpdscribble card with unique IDs
3. **Add backend routes**:
   * `GET /config/services/{serviceName}/status`
   * `POST /config/services/{serviceName}/action`
4. **Implement SSH commands**: Execute appropriate `systemctl` commands
5. **Add sync function**: `sync{ServiceName}Ui()` following the pattern in [config.html838-847](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L847)
6. **Call on load**: Add feature flag check and status refresh in `loadCfg()`

The pattern is fully generic and can support any systemd service that requires remote control from the now-playing interface.

**Sources**: [config.html279-289](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L279-L289) [config.html838-883](https://github.com/teacherguy2020/now-playing/blob/8de63591/config.html#L838-L883)

---

Source: https://deepwiki.com/teacherguy2020/now-playing/9.2-service-control
