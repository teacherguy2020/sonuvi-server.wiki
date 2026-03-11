This page guides you through installing the now-playing system, configuring SSH connectivity between the API host and moOde player, and verifying the initial setup. For details about the overall system architecture and component relationships, see [System Architecture](#1.1). For configuring features and advanced settings after installation, see [Configuration Basics](#1.3).

---

## Prerequisites

The now-playing system requires specific software dependencies on the **API/UI host** (the machine that will run the backend API server and serve web UI pages).

### Required Software

| Dependency | Purpose | Verification Command |
|------------|---------|---------------------|
| **Node.js** | JavaScript runtime for API server | `node -v` |
| **npm** | Package manager | `npm -v` |
| **mpc** | MPD client for moOde control | `mpc --version` |
| **PM2** | Process manager for service persistence | `pm2 -v` |

### Installation Commands (Debian/Raspberry Pi OS)

```bash