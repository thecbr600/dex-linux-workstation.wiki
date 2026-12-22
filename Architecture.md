# Architecture & Stack

## Core Stack Overview

- **Host OS:** Android (Samsung One UI / Samsung DeX)
- **Container Layer:** PRoot via `proot-distro` (100% user-space, no root, Knox `0x0` preserved)
- **Linux Distribution:** Debian 13 (Trixie) `arm64`
- **Display Server:** Termux:X11 (direct UNIX socket) + XFCE4
- **Audio Bridge:** PulseAudio (`module-native-protocol-tcp`)

### Why This Stack Outperforms Traditional Setups
- **Modern Debian 13 (Trixie):** Ships current compilers, libraries, and security patches instead of legacy Debian 11/12 images.
- **Zero VNC Overhead:** Termux:X11 renders directly to Android's native Surface/EGL layers via UNIX sockets, eliminating network serialization lag and compression artifacts.
- **Hardware-Agnostic GPU Acceleration:** Uses an Android EGL/VirGL (`virpipe`) bridge that works across both Qualcomm Adreno and ARM Mali/Immortalis GPUs.

---

## Implementation Details

### 1. Audio Routing via TCP Loopback
Before starting the Debian PRoot container, Termux spawns a local PulseAudio daemon restricted strictly to localhost:
```bash
pulseaudio --start --load="module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1" --exit-idle-time=-1
```
Inside Debian, `PULSE_SERVER=127.0.0.1` is exported so browsers, media players, and desktop apps output audio seamlessly to Android speakers or Bluetooth devices.

---

### 2. LMK-Safe Chromium Wrapper (`/usr/local/bin/chromium`)
Running unconfigured Chromium inside PRoot causes `/dev/shm` sandbox crashes and aggressive RAM growth that triggers Android's Low Memory Killer (LMK). Our custom wrapper intercepts the XFCE menu launcher and applies strict memory and display flags silently:

```bash
#!/bin/bash
exec /usr/lib/chromium/chromium \
  --no-sandbox \
  --test-type \
  --disable-dev-shm-usage \
  --ozone-platform=x11 \
  --disable-gpu \
  --disable-software-rasterizer \
  --no-default-browser-check \
  --disable-background-networking \
  --disable-component-update \
  --disable-pings \
  --media-router=0 \
  --renderer-process-limit=2 \
  --js-flags="--max-old-space-size=512" \
  --disk-cache-size=1048576 \
  --media-cache-size=1048576 \
  "$@"
```
*Note: `--test-type` suppresses the `--no-sandbox` warning banner while keeping sandboxing disabled for PRoot compatibility.*

---

### 3. On-Demand Local LLM Proxy (`dex-daemon`)
Like PulseAudio, `DeX AI` bridges the Termux host and the Debian PRoot desktop over localhost loopback:
- **Host Proxy:** `~/dex-agent/dex_daemon.py` (`Python 3.14.11`) runs natively on the **Termux host** (not inside PRoot) and listens on `http://127.0.0.1:8080`.
- **Vulkan Backend:** On demand, the proxy spawns `/data/data/com.termux/files/usr/bin/llama-server` (a wrapper around `llama-server-vulkan`) on `http://localhost:8081` with a `30.0 s` startup wait timeout.
- **Lifecycle & Memory Control:** While the `DeX AI` window is open, the model stays warm; after closing the window, `IDLE_TIMEOUT_SEC = 60` unloads `llama-server-vulkan` and frees ~5.1 GB of RAM while leaving only the lightweight proxy running.
- **Container Isolation Constraint:** Because PRoot cannot launch Termux-host background daemons directly after a full RAM/Termux reset, `dex-daemon` must be started on the Termux host (e.g., via `~/bin/dex-ctl start`; automatic `sleeping`-mode launch from the host desktop launcher script is planned).

See [Local GPU AI](Local-GPU-AI) for Adreno 840 Vulkan wrapper flags and verified Galaxy S26 Ultra benchmarks.