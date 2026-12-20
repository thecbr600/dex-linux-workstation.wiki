# Gaming: Turnip, Box64 & Wine/DXVK

Hardware-accelerated Linux and Windows gaming on **Android 17** inside **Debian 13 (Trixie) PRoot** targeting the **Adreno 840** GPU.

## Stack Overview

| Component | Purpose | Notes |
| :--- | :--- | :--- |
| **Termux:X11** | Display server | Low-latency UNIX socket rendering |
| **Turnip-KGSL + Zink** | Vulkan & OpenGL-over-Vulkan | Direct Adreno 840 hardware acceleration |
| **`mailbox` present mode** | Flicker fix | `MESA_VK_WSI_PRESENT_MODE=mailbox` eliminates Termux:X11 flickering |
| **Box64 v0.4.5** | x86_64 emulation | Dynarec enabled (`BOX64_DYNAREC=1`) |
| **Wine (WoW64)** | Windows compatibility layer | Installed in `/opt/wine` with wrapper at `/usr/local/bin/wine` |
| **DXVK** | DirectX 9/10/11 to Vulkan | `native,builtin` overrides for `d3d9`, `d3d10core`, `d3d11`, `dxgi` |
| **PulseAudio (`winepulse.drv`)** | Audio | Verified stereo output via `winecfg` |

## Repository Files

- `scripts/turnip-kgsl.sh` — Environment variables for Turnip, Zink, and `mailbox` presentation mode.
- `scripts/wine-wrapper.sh` — Wrapper for `/usr/local/bin/wine` executing Wine through `box64`.
- `desktop-launchers/OpenArena-Turnip.desktop` — Hardware-accelerated launcher for OpenArena.
- `desktop-launchers/0AD-Turnip.desktop` — Hardware-accelerated launcher for 0 A.D.

## Setup & Verification

### 1. Required XKB Registry Library
Removes the non-fatal Box64 `libxkbregistry.so.0` warning on Wine startup:
```bash
apt install -y libxkbregistry0
```

### 2. Install DXVK into Wine Prefix
```bash
DXVK_URL=$(wget -qO- https://api.github.com/repos/doitsujin/dxvk/releases/latest \
  | grep -oE '"browser_download_url": *"[^"]*dxvk-[^"]*\.tar\.gz"' \
  | head -n1 | cut -d'"' -f4)
wget -O /tmp/dxvk.tar.gz "$DXVK_URL"
tar -xf /tmp/dxvk.tar.gz -C /tmp/
DXVK_DIR=$(find /tmp -maxdepth 1 -type d -name "dxvk-*" | head -n1)
cp -f "$DXVK_DIR/x64/"*.dll /root/.wine/drive_c/windows/system32/
cp -f "$DXVK_DIR/x32/"*.dll /root/.wine/drive_c/windows/syswow64/
rm -rf /tmp/dxvk.tar.gz "$DXVK_DIR"
```

### 3. Enable DXVK DLL Overrides
```bash
wine reg add 'HKEY_CURRENT_USER\Software\Wine\DllOverrides' /v d3d9 /d native,builtin /f
wine reg add 'HKEY_CURRENT_USER\Software\Wine\DllOverrides' /v d3d10core /d native,builtin /f
wine reg add 'HKEY_CURRENT_USER\Software\Wine\DllOverrides' /v d3d11 /d native,builtin /f
wine reg add 'HKEY_CURRENT_USER\Software\Wine\DllOverrides' /v dxgi /d native,builtin /f
```

Verify with:
```bash
wine reg query 'HKEY_CURRENT_USER\Software\Wine\DllOverrides'
```

### 4. Audio & Smoke Test
- Run `winecfg` -> **Audio** -> verify `winepulse.drv` and test sound.
- Run `wine winemine` or `wine explorer` to confirm Box64 + Wine GUI execution.

## Running Windows Games & Benchmarks

```bash
DXVK_HUD=fps,devinfo,api wine Game.exe
```

Optional stability & thermal flags:
```bash
DXVK_FRAME_RATE=60 \
DXVK_HUD=fps,devinfo,api \
BOX64_DYNAREC_STRONGMEM=1 \
BOX64_DYNAREC_BIGBLOCK=1 \
wine Game.exe
```

## Verified Off-Screen Benchmark (Samsung Galaxy S26 Ultra, 16 GB)

- **Device:** Samsung Galaxy S26 Ultra (16 GB RAM, Android 17, No Root / Knox 0x0)
- **Environment:** Debian 13 (Trixie, PRoot)
- **GL_RENDERER:** zink Vulkan 1.4 (Turnip Adreno (TM) 840, Mesa 25.0.7)
- **Command:** vblank_mode=0 MESA_VK_WSI_PRESENT_MODE=immediate glmark2 --off-screen
- **glmark2 Score:** **1176**

| Scene | FPS | FrameTime |
| :--- | :---: | :---: |
| **pulsar (Peak)** | **2047** | 0.489 ms |
| **texture (mipmap)** | **1937** | 0.516 ms |
| **desktop (shadow)** | **1683** | 0.594 ms |
| **texture (linear)** | **1538** | 0.651 ms |
| **shading (gouraud)** | **1530** | 0.654 ms |
| **build (use-vbo=true)** | **1257** | 0.796 ms |
| **shading (phong)** | **1246** | 0.803 ms |
| **jellyfish** | **1109** | 0.902 ms |
| **shadow** | **1001** | 1.000 ms |
| **refract** | **561** | 1.783 ms |
| **terrain** | **293** | 3.421 ms |

*Note: Windowed mode caps around ~105 FPS due to X11/PRoot SwapBuffers IPC overhead, while the GPU itself runs unthrottled over Turnip-KGSL.*
