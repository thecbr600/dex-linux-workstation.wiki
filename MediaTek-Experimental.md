## MediaTek / PanVK (Experimental)

**Experimental & Unsupported:** Hardware-accelerated Linux-on-Android (unrooted PRoot) on MediaTek Dimensity / Mali-Immortalis GPUs is uncharted territory. There is currently no official support for MediaTek devices, and synthetic 3D performance/stability does not yet match the Snapdragon / Adreno (Turnip) baseline (e.g., Galaxy S26 Ultra). We are actively experimenting with this stack and updating findings here as drivers and workarounds evolve. Please do not open support issues expecting parity with Snapdragon.

![PanVK Benchmark: Native Termux vs. Debian PRoot](https://raw.githubusercontent.com/thecbr600/dex-linux-workstation/main/docs/assets/Benchmark%20Mediatek.jpeg)

### Reference Hardware & Baseline
- **Device:** Samsung Galaxy Tab S10 Ultra (Dimensity 9300+: `cpu0–3` max 2.0 GHz, `cpu4–6` max 2.85 GHz, `cpu7` max 3.4 GHz / Immortalis-G720 MC12)
- **Environment:** Debian 13 (Trixie) PRoot (`Seccomp: 2`), XFCE4, Termux:X11 (native `2960x1848`), PulseAudio TCP
- **Graphics Stack (mixed):** OpenGL 4.6 (Compatibility Profile) via Debian stock Zink (`Mesa 25.0.7-2+deb13u1`); Vulkan 1.4.370 via custom PanVK (`Mesa 27.0.0-devel`, `git-f43437501d`, `/usr/local/lib/aarch64-linux-gnu/libvulkan_panfrost.so`, `mali_kbase` CSF backend, 191 device extensions)
- **Last Updated:** 2026-12-23

### What Works
- **Desktop & Audio:** `./desktop` (XFCE / Termux:X11) and PulseAudio (`127.0.0.1:4713`) run reliably at full native resolution.
- **Driver Detection & Queues:** Zink + PanVK expose OpenGL 4.6 and Vulkan 1.4.370 with 191 device extensions (including `VK_EXT_extended_dynamic_state` 1–3, `VK_EXT_graphics_pipeline_library`, `VK_EXT_robustness2`, `VK_KHR_push_descriptor`, `VK_EXT_vertex_input_dynamic_state`, and `VK_EXT_color_write_enable`). Dawn/WebGPU detects `PanVK-G720-Immortalis MC12`. `KBASE_CSF_DEBUG=1` confirms 3 CSF queues (`group 0`, `queue 0–2`) completing with `error 0x0`.
- **Real-World Browsing (with `/top-app` workaround):** Chromium starts noticeably faster and renders heavy sites smoothly after escaping One UI's `/background` cgroups.

### Measured Limits
- **Previous Baselines (2026-12-21):** `glmark2` windowed (VSync off) `~96–102 FPS` in early scenes; `glmark2 --off-screen` score `211` (`terrain 47 FPS`) / `207` (`terrain 53 FPS`); full `vkmark` (`xcb`, `MESA_VK_WSI_DEBUG=sw`) score `136`.
- **`glmark2 --off-screen` (2026-12-23, single ICD):**
  - `build:use-vbo=true`: `212 FPS` (`4.732 ms`) / `build:use-vbo=false`: `229 FPS` (`4.385 ms`)
  - `texture` (`800x600`): `243 FPS` (`4.117 ms`, multi-scene) · `259–266 FPS` (`duration=6`, `/background`) · `270 FPS` (`3.709 ms`, `/top-app`)
  - `texture` (`1920x1080`): `235 FPS` (`4.259 ms`) — **4.32× more pixels added only `+0.142 ms` (~3%)**
  - `terrain` (`800x600`): `73–84 FPS` (`13.802 ms` in the 73 FPS run) vs. **`llvmpipe` at `1 FPS` (`3052.646 ms`)**
- **`llvmpipe` Comparison (`texture`):** `505 FPS` (`800x600`, `user 7.690s`, `sys 1.049s`) / `202 FPS` (`1920x1080`, `user 9.886s`, `sys 0.594s`). Software rendering beats PanVK on light `800x600` scenes only because it stays in RAM and skips per-frame kernel/PRoot roundtrips.
- **`vkmark -b clear` (no Zink, `MESA_VK_WSI_DEBUG=sw`):** `171 FPS` (`5.848 ms`) — `user 0.123s` (3.6%), **`sys 2.423s` (70.5%)**.
- **Steady-State Frame Breakdown (`texture` `duration=6` minus `duration=1` = `5.030s`, ~265 FPS / ~3.77 ms/frame):** `user ~0.45 ms` (11.8%), `sys ~1.59 ms` (42.2%), wait/sleep/trace stalls `~1.74 ms` (46.0%).

### Root Causes & Ruled-Out Hypotheses
- **Cause 1 — Desktop Sluggishness (Solved without Root):** When Termux:X11 runs fullscreen under a separate Android UID (e.g., F-Droid Termux), Samsung One UI forces `com.termux` and Debian into `cpuset:/background`, `cpu:/background`, and `blkio:/background` (`Cpus_allowed_list: 0-3`, max `2.0 GHz`, locking out `cpu4–7` at `2.85–3.4 GHz`) — even with Battery set to Unrestricted and `termux-wake-lock`.
- **Cause 2 — 3D Benchmark FPS Cap (~240–270 FPS):** Per-frame `sys` + wait latency (`~3.3 ms`) between `PanVK`/`mali_kbase` (`/dev/mali0` `ioctl`, sync FDs, `futex`) and `PRoot` (`ptrace`). Only 4 of 14 threads are active (`44.4%` combined of one core; unnamed `kbase` thread shows `7×` more `stime` than `utime`), generating `~17–20` context switches/frame. Because each thread sleeps below `20%` load, Android's DVFS governor also kept `cpu5` down at `700 MHz` even inside `/top-app` (`270 FPS` vs. `266 FPS`).
- **Ruled Out as Primary Bottlenecks:**
  - *GPU raw power* (4.32× pixel increase costs only `~0.142 ms`; `terrain` is >200× faster than `llvmpipe`).
  - *Native X11 resolution (`2960x1848`)* — lowering desktop resolution is not necessary for the main bottleneck; keep native resolution with appropriate XFCE DPI scaling.
  - *Zink translation / missing Vulkan extensions* (191 extensions present; pure Vulkan `vkmark -b clear` hits the same `70.5% sys` wall).
  - *`mesa_glthread`* (`mesa_glthread=false`: `252` vs. `259 FPS`, `sys 2.825s` vs. `2.883s`).
  - *Debug build / missing Seccomp / saturated `proot`* (`.symtab` present, no `.debug` sections; `Seccomp: 2` active; `proot` itself uses `~20–26%` of one core in Termux `top`).
  - *WSI overhead during `--off-screen`* (`WSI swapchain` threads stay at `0.0%` CPU; note `MESA_VK_WSI_DEBUG=sw` still applies to windowed/XCB presentation).

### Workarounds
- **Escape One UI `/background` Throttling (Verified):** Open Termux:X11 (~85–90%) and Termux (narrow strip) in Split-Screen and save as a One UI **App-Pair** (optional: Good Lock → MultiStar to hide status/nav bars). Verify in Debian while Termux:X11 has focus via `grep '^Cpus_allowed_list:' /proc/self/status && cat /proc/self/cgroup` → expects `Cpus_allowed_list: 0-7`, `cpuset:/top-app`, `cpu:/top-app`, and `blkio:/`.
- **Planned True 100% Fullscreen Fix (Unverified — Migration Pending):** Replace F-Droid Termux + default Termux:X11 with GitHub Termux + `termux-x11-sharedUid-release.apk` (requires matching signing keys; F-Droid → GitHub requires clean reinstall/backup). Both apps then share one Android UID so fullscreen Termux:X11 should keep Debian in `/top-app` (`0-7`) without Split-Screen.
- **Fix Duplicate Vulkan GPU Enumeration (`GPU0` / `GPU1`):** Both `/usr/local/share/vulkan/icd.d/panfrost_icd.aarch64.json` and `/usr/share/vulkan/icd.d/panfrost_icd.json` resolve to `/usr/local/lib/aarch64-linux-gnu/libvulkan_panfrost.so` via `ldconfig`. Pin the manifest system-wide (survives `apt upgrade`):
  ```bash
  echo 'export VK_ICD_FILENAMES=/usr/local/share/vulkan/icd.d/panfrost_icd.aarch64.json' > /etc/profile.d/panvk-icd.sh
  chmod 644 /etc/profile.d/panvk-icd.sh
  ```

### Known Blockers
- **Chromium 156 / `chrome://gpu` (`exit 256`):** Previously, `/usr/local/bin/chromium` (backup: `/usr/local/bin/chromium.bak`) enforced `--disable-gpu`, `--disable-software-rasterizer`, and 1 MB caches; after removing them, the GPU process crashed 3× with `exit 256` and fell back to software rendering. Regular web browsing is now smooth under `0-7` / `/top-app`, but hardware-accelerated GPU process stability (`chrome://gpu`) has not yet been re-verified after the single-ICD and `/top-app` changes.
- **No Root-Free Way to Remove `~3.3 ms` Per-Frame Overhead in PRoot:** Requires running 3D workloads outside `PRoot` (`ptrace`), upstream/fork `PanVK` (`mali_kbase` CSF) syscall reductions, or root-only paths (`chroot`, DVFS control, mainline `panthor`).

### Native Termux vs. Debian PRoot A/B Test (PRoot Overhead Isolated)

To separate `PanVK` / `mali_kbase` kernel overhead from `PRoot` (`ptrace`) syscall interception, the exact same `libvulkan_panfrost.so` and `vkmark 2025.01` binary were benchmarked natively in Termux (no `PRoot`) vs. inside Debian 13 (`PRoot`) under identical conditions (`/top-app`, `Cpus_allowed_list: 0-7`, `MESA_VK_WSI_DEBUG=sw`, `vkmark --winsys headless -b clear`).

- **Seccomp note:** Running Debian's stock `glibc` directly under Android/Termux fails immediately with `SIGSYS` (`SYS_SECCOMP`) on `__NR_set_robust_list`. Launching Debian's `vkmark` and `libvulkan_panfrost.so` via Termux's Android-patched `glibc` loader (`glibc-repo`, `glibc 2.44`) bypasses this cleanly without `PRoot`.

| Metric (`vkmark --winsys headless -b clear`) | Native Termux (`glibc`, no PRoot) | Debian 13 (`PRoot`) | Delta / Factor |
| :--- | :---: | :---: | :---: |
| **Throughput (FPS / Score)** | **803 FPS** | **307 FPS** | **2.62× faster native** (`-61.8%` in PRoot) |
| **Frame Time** | **1.245 ms** | **3.257 ms** | **`+2.012 ms`/frame PRoot overhead** |
| **`time` (`real` / `user` / `sys`, 10 s run)** | `10.096s` / `1.476s` / `3.648s` | `10.130s` / `0.847s` / `3.869s` | Similar `sys` at `2.6×` fewer frames |
| **Est. `sys` time / frame** | **~0.45 ms** | **~1.26 ms** | **2.8× higher kernel time / frame** |
| **Est. `user` time / frame** | **~0.18 ms** | **~0.28 ms** | **1.5× higher** |

**Key takeaway:** Neither the Mali-G720 nor `PanVK` itself is capped at ~200–300 FPS. Out of `3.257 ms/frame` in Debian PRoot, only **`1.245 ms` (38.2%)** comes from `PanVK` + `mali_kbase` + `vkmark`, while **`+2.012 ms` (61.8%)** is pure `PRoot` (`ptrace`) interception overhead caused by frequent `/dev/mali0` `ioctl`, sync FD, and `futex` syscalls.

### Current Research / Next Steps
1. Complete the S10 Ultra switch to GitHub Termux + `termux-x11-sharedUid-release.apk` and verify `Cpus_allowed_list: 0-7` + `/top-app` in true 100% fullscreen (updating the Workarounds section once confirmed).
2. Benchmark PanVK natively in Termux (without PRoot) against Debian PRoot to quantify how much of the `~1.59 ms sys`/frame comes from `ptrace` vs. `mali_kbase`.
3. Re-check Chromium 156 `exit 256` GPU crash (`--use-angle=vulkan` vs. software fallback) under the `0-7` / single-ICD baseline.
4. Track newer `mali-panvk` builds for reduced `kbase` CSF submission/sync overhead.