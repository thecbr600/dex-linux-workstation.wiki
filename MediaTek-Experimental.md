# MediaTek / PanVK (Experimental)

> **Experimental & Unsupported:** Hardware-accelerated Linux-on-Android (unrooted PRoot) on MediaTek Dimensity / Mali-Immortalis GPUs is uncharted territory. There is currently **no official support** for MediaTek devices, and performance/stability is nowhere near the Snapdragon / Adreno (Turnip) baseline (e.g., Galaxy S26 Ultra). We are actively experimenting with this stack and will post updates here from time to time as drivers and workarounds evolve. Please do not open support issues expecting parity with Snapdragon.

## Reference Hardware & Baseline
- **Device:** Samsung Galaxy Tab S10 Ultra (Dimensity 9300+ / Immortalis-G720 MC12)
- **Environment:** Debian 13 (Trixie) PRoot, XFCE4, Termux:X11, PulseAudio TCP
- **Last Updated:** 2026-12-21

## What Works
- **Desktop & Audio:** `./desktop` (XFCE / Termux:X11) and PulseAudio (`127.0.0.1:4713`) run reliably.
- **Driver Detection:** `mali-panvk` + Mesa/Zink reports `OpenGL 4.6 (Compatibility Profile)` (`Mesa 25.0.7-2+deb13u1`), and Dawn/WebGPU detects `PanVK-G720-Immortalis MC12`.

## Measured Limits
- `glmark2` (windowed, VSync off): ~96–102 FPS in early scenes.
- `glmark2 --off-screen`: `211` (Run 1, `terrain` 47 FPS) / `207` (Run 2, `terrain` 53 FPS).
- `vkmark` (`xcb`, `MESA_VK_WSI_DEBUG=sw`): `136`.
- **Main Bottlenecks:** `MESA_VK_WSI_DEBUG=sw` (no zero-copy DMA-BUF in unrooted PRoot), Zink translation overhead, early PanVK maturity on Immortalis-G720, PRoot syscall/I/O latency, and high native X11 resolution (`2960x1848`).

## Known Blockers
- **Chromium 156 / YouTube:** The default `/usr/local/bin/chromium` wrapper (backup: `/usr/local/bin/chromium.bak`) enforced `--disable-gpu`, `--disable-software-rasterizer`, and 1 MB caches. After removing those restrictions, the GPU process on `chrome://gpu` still crashes three times with `exit 256` and falls back to software rendering.

## Current Research / Next Steps
1. Clean up `/usr/local/bin/chromium` flags for isolated testing.
2. Isolate the `exit 256` GPU crash (`--use-angle=vulkan` vs. SwiftShader / software GL).
3. Re-verify desktop and browser responsiveness with reduced Termux:X11 resolution and scaling.
