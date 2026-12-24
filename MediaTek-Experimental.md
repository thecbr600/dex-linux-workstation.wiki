# Hardware-Accelerated Debian 13 (Trixie) Desktop in Termux PRoot on MediaTek Immortalis (Non-Root)

## Why This Project Exists

Forgive the length of this write-up—my goal is to keep everything reproducible, transparent, and backed by actual measurements rather than vague impressions.

You might wonder why anyone would go to these lengths to run a full, rock-solid Linux desktop on a phone or tablet. My philosophy is simple: today's flagship smartphones are capable of far more than social media, calls, and taking photos. This project—and the stack documented here—is my way of proving what is actually possible on unrooted hardware.

Reaching this final MediaTek state took a solid **2 days** of dedicated debugging, testing, and benchmarking to isolate every regression and keep the setup cleanly reproducible. Across the entire stack (Debian 13 with GPU acceleration on both Adreno and MediaTek, plus repository structure and maintenance), **50+ hours** have gone into this project from the first idea to where it stands today.

Special attention goes to the **Credits & Scope** section at the bottom—none of this would exist without the foundational work of the upstream projects and community maintainers. A sincere thank you to everyone behind those tools.

---

## Overview & Final Architecture

This setup delivers a daily-driver **Debian 13 (Trixie) XFCE4** desktop inside **Termux + Termux-X11 + `proot-distro`** on an unrooted Android device with a **MediaTek Immortalis MC12 (Mali-G720 CSF)** GPU.

Instead of relying on socket-based remoting layers (VirGL / Venus), Debian directly accesses `/dev/mali0` via Mesa's open-source **PanVK** (Vulkan 1.4) and **Zink** (OpenGL 4.6 over Vulkan). To eliminate PRoot's `ptrace` bottleneck on the GPU hotpath without breaking Debian package management or filesystem semantics, we built a minimally patched **`proot-fast`** based on upstream **`termux/proot v5.1.107.105`**.

* **Hardware:** MediaTek Immortalis MC12 (Mali-G720 CSF), unrooted Android
* **Host Layer:** Termux + Termux-X11 + `proot-distro`
* **Guest OS:** Debian 13 (`trixie`, `arm64`), XFCE4
* **Graphics Stack:** Mesa `25.0.7-2+deb13u1` (`PanVK` Vulkan 1.4 + `Zink` OpenGL 4.6) directly targeting `/dev/mali0`
* **Custom PRoot (`proot-fast`):**
  * Upstream base: **`termux/proot v5.1.107.105`** (matching stock Termux PRoot)
  * Active modification: Seccomp-BPF argument filtering in `src/syscall/seccomp.c` (BPF infrastructure from DroidDeck `0004` + `ioctl` request filter from `0013`), **strictly scoped to `PR_ioctl` only** (`switch (sysnum == PR_ioctl ? PR_ioctl : PR_void)`)
  * Installation: Isolated under `~/.local/proot-fast/` (binary + matching unbundled `loader` / `loader-m32`), leaving system `proot` untouched and allowing instant fallback via `PROOT_FAST=0 ~/desktop`
* **WSI / X11 Environment:** `MESA_VK_WSI_DEBUG=sw` exported directly inside `~/desktop`'s `bash -c` launch block (so GUI apps launched from XFCE4 inherit it), plus `/etc/profile.d/mesa-panvk.sh` and `~/.bashrc`

### How the GPU Speedup Works

PanVK submits GPU commands, memory allocations, and sync operations to `/dev/mali0` using hundreds to thousands of `ioctl()` syscalls per second. Stock `proot` intercepts **every** `ioctl()` via `SECCOMP_RET_TRACE`, causing constant `ptrace` stops and context switches. With our Seccomp-BPF `PR_ioctl` filter, Mali GPU `ioctl` requests receive `SECCOMP_RET_ALLOW` directly inside the kernel (**0 `ptrace` stops**), while PRoot-relevant `ioctl`s (e.g., `FICLONE`) and all path/identity syscalls remain fully intercepted.

---

## Obstacles Encountered & How We Solved Them

Achieving both **zero-overhead GPU submission** and **100% Debian compatibility** required resolving four distinct regressions that surfaced during testing:

### 1. `setpriv` / `man-db` Failures on Older PRoot Base (`EPERM`)
* **Symptom:** Running `apt` installs/upgrades failed during `Processing triggers for man-db` with:
  ```text
  setpriv: setresgid failed: Operation not permitted
  ```
* **Root Cause:** Our initial patched PRoot was based on an older commit (`4dba3af`), missing almost a year of upstream Termux fixes in `extension/fake_id0/fake_id0.c`. Manually backporting `PR_capset` capability tracking into the older codebase proved brittle.
* **Fix:** Rebased cleanly onto current upstream **`termux/proot v5.1.107.105`**, where `fake_id0` handles `setpriv` and `dpkg` triggers out of the box.

### 2. Broken File Ownership & Hardlink Counts (`PR_statx` Regression)
* **Symptom:** Inside Debian 13, `stat` and `ls -n` reported the raw Android host UID/GID (e.g., `10279`) and link count `1` instead of emulated `root:root` (`0:0`) and hardlink count `2`.
* **Root Cause:** The original `0013` patch included `drop_unneeded_exit_stops()`, which stripped `FILTER_SYSEXIT` from `PR_statx` on kernels >= 4.11. Because Debian 13 coreutils rely on `statx`, skipping syscall-exit handling bypassed both `fake_id0` and `link2symlink`.
* **Fix:** Dropped patch `0005` (which also caused heavy patch conflicts on `v5.1.107.105`) and removed the `drop_unneeded_exit_stops()` hunk from `0013`, preserving `FILTER_SYSEXIT` for `PR_statx`.

### 3. Non-`ioctl` Seccomp Filters Breaking `setpriv` & Patch Rejects on `v5.1.107.105`
* **Symptom:** Even after rebasing to `v5.1.107.105`, applying all Seccomp argument filters from `0004` caused `setpriv` to fail with `setresgid: Operation not permitted` again, while `0011-kompat-utsname-only.patch` failed to apply cleanly to `kompat.c`.
* **Root Cause:** Unmodified `v5.1.107.105` passed `setpriv` cleanly (`RC=0`), isolating the regression to the non-`ioctl` argument filters introduced by `0004`.
* **Fix:** Dropped `0011` and restricted `trace_length()` and `add_trace()` in `src/syscall/seccomp.c` strictly to `PR_ioctl`. This preserved the full GPU speedup with zero side effects.

### 4. Zink/PanVK X11 Sync File Errors (`failed to import sync file`) & Silent CPU Fallback
* **Symptom:** Launching `glmark2` under XFCE4/Termux-X11 spammed:
  ```text
  MESA: error: MESA: failed to import sync file 'Invalid argument'
  ```
* **Pitfall:** Testing `LIBGL_DRI3_DISABLE=1` silenced the error, **but silently broke Zink's DRI3/Kopper path**, falling back to CPU rendering (`llvmpipe`, dropping `terrain` to 1 FPS).
* **Fix:** Exported **`MESA_VK_WSI_DEBUG=sw`** *without* disabling DRI3. This switches only Vulkan's WSI presentation path to software present for Termux-X11 while keeping 100% of 3D rendering on the Mali GPU. Because `~/desktop` launches Debian via `bash -c` (non-login shell, skipping `/etc/profile.d/`), `export MESA_VK_WSI_DEBUG=sw` was placed directly inside `~/desktop`.

---

## Verification & Benchmarks

### 1. System Integrity & Package Management (under `proot-fast`)
* **Filesystem / `fake_id0` / `link2symlink`:** `stat -c "stat:%u:%g:%h"` on a hardlinked file returns **`stat:0:0:2`**
* **Privilege Dropping (`setpriv`):** `setpriv --reuid=65534 --regid=65534 --clear-groups id` exits **`0`**
* **`dpkg` / `man-db` Trigger:** `apt-get install --reinstall -y hostname` completes cleanly with zero `EPERM` errors

### 2. Smoking-Gun Proof: Intercepted `ioctl()` Syscalls (`PROOT_VERBOSE=4`)
Measured during 1 second of `glmark2 --off-screen -b build:duration=1` (counting `sysenter start: ioctl(`):

| PRoot Build | Intercepted `ioctl()` Syscalls (1 s) | Delta |
| :--- | :---: | :---: |
| Stock Termux `proot` | **755** | Baseline |
| **`proot-fast` (`v5.1.107.105`, `PR_ioctl`-only)** | **0** | **−100% `ptrace` stops** |

### 3. Direct A/B Performance: Stock `proot` vs. `proot-fast` (`PanVK-G720-Immortalis MC12`, Mesa 25.0.7)

#### Vulkan (`vkmark --winsys headless -b clear`)
| Configuration | Score / FPS | Frame Time | Gain |
| :--- | :---: | :---: | :---: |
| Stock Termux `proot` | ~307 FPS | ~3.26 ms | Baseline |
| **`proot-fast` (`v5.1.107.105`, `PR_ioctl`-only)** | **918 FPS** | **1.089 ms** | **~3.0×** |

#### OpenGL 4.6 via Zink (`glmark2 --off-screen`, 800×600, 3 s per scene)
| Scene | Stock Termux `proot` | **`proot-fast`** (`PR_ioctl`-only) | Gain |
| :--- | :---: | :---: | :---: |
| `build` | 261 FPS (`3.839 ms`) | **335 FPS** (`2.991 ms`) | **+28.4%** |
| `jellyfish` | 217 FPS (`4.618 ms`) | **273 FPS** (`3.668 ms`) | **+25.8%** |
| `refract` | 139 FPS (`7.239 ms`) | **149 FPS** (`6.721 ms`) | **+7.2%** |
| **3-Scene Score** | **204** | **251** | **+23.0%** |

#### Hardware GPU vs. CPU Fallback (`glmark2`, 800×600 Windowed)
| Scene | CPU Fallback (`llvmpipe`) | Zink/PanVK Windowed (`MESA_VK_WSI_DEBUG=sw`) | Speedup |
| :--- | :---: | :---: | :---: |
| `jellyfish` | 58 FPS (`17.530 ms`) | **106–107 FPS** (`9.500 ms`) | ~1.8× |
| `refract` | 10 FPS (`107.382 ms`) | **89–93 FPS** (`11.343 ms`) | ~8.9× |
| `terrain` | 1 FPS (`2333.128 ms`) | **67–77 FPS** (`13.066 ms`) | **~77× FPS (~178× lower frame time)** |
| **Score** | **22** *(3-scene)* | **89** *(3-scene)* / **101** *(full suite)* | **~4.0×** |

> **Why windowed scenes cap near ~105–110 FPS:** `MESA_VK_WSI_DEBUG=sw` adds a flat ~8–9 ms readback/present overhead per frame to Termux-X11. That masks `proot-fast`'s ~0.5–1.0 ms/frame `ptrace` savings on lightweight windowed scenes—while off-screen benchmarks (**+23–28%**) and the `ioctl` trace (**755 → 0 stops/sec**) confirm that PRoot is completely out of the graphics hotpath, reducing CPU overhead, heat/throttling, and frame-pacing jitter in real desktop use.

---

## Credits & Scope

This work builds directly on existing open-source projects and does not claim to invent Seccomp-based GPU filtering or Mali Vulkan support in Termux:

* **[DroidDeck](https://github.com/Droid-Deck/DroidDeck)** ([`proot-performance.md`](https://github.com/Droid-Deck/DroidDeck/blob/main/docs/development/proot-performance.md)): Origin of the Seccomp-BPF argument-filtering infrastructure (`0004`) and `PR_ioctl` request-filter logic (`0013`).
* **[Termux PRoot (`v5.1.107.105`)](https://github.com/termux/proot), [`proot-distro`](https://github.com/termux/proot-distro), and [Termux-X11](https://github.com/termux/termux-x11):** Upstream PRoot base, Debian container management, and X11 server.
* **[Mesa / Collabora (PanVK & Zink)](https://gitlab.freedesktop.org/mesa/mesa):** Open-source Vulkan driver for Mali-G720 CSF and OpenGL-over-Vulkan translation layer.

**What this repository contributes:** A clean, minimal-invasive port of *only* the `PR_ioctl` filter onto modern `termux/proot v5.1.107.105` (eliminating the `PR_statx`, `setpriv`, and `man-db` regressions seen with the full legacy patchset on Debian 13), combined with reproducible A/B benchmarks, syscall verification (`755 → 0` intercepted `ioctl`s/sec), and X11/WSI troubleshooting specifically documented for unrooted MediaTek Immortalis devices.