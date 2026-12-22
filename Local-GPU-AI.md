# Local GPU AI & Watch Telemetry (`DeX AI`)

Run local LLMs directly on your device's GPU without permanently blocking system RAM. `DeX AI` wraps a native Vulkan-accelerated `llama-server` behind an on-demand proxy, keeping the idle memory footprint at **0 MB** until a request arrives.

## Architecture & Highlights
- **On-Demand Proxy:** Starts `llama-server` automatically when queried and unloads it after idle timeout (`0 MB` idle footprint).
- **Native Vulkan Acceleration:** Targets Adreno/Vulkan (Snapdragon 8 Gen / 8 Elite) for low-latency token generation without root.
- **Default Model:** Preconfigured for `Qwen3-4B Q5_K_M` as a balanced default for 12-16 GB RAM devices.
- **Standalone Launcher:** Integrates directly into the XFCE desktop menu.
- **Wear OS Watchdog:** Optional RAM and thermal monitoring that pushes live alerts to a paired smartwatch via `Termux:API`.

## Quick Installation
Run inside **Termux** after completing the base setup:

```bash
curl -fsSL [https://raw.githubusercontent.com/thecbr600/dex-linux-workstation/main/addon/dex-ai/install.sh](https://raw.githubusercontent.com/thecbr600/dex-linux-workstation/main/addon/dex-ai/install.sh) | bash
```

> **Note:** For Wear OS RAM/thermal alerts, install the GitHub release of **Termux:API** and grant notification/sensor permissions.

## Custom `.gguf` Model Overrides
You can swap the default `Qwen3-4B Q5_K_M` model for any compatible `.gguf` quant (e.g., `Q4_K_M` or `Q5_K_M` depending on available RAM) by pointing the `dex-ai` configuration/environment override to your local `.gguf` path and restarting the proxy.

## Hardware & SoC Notes
- **Snapdragon (Adreno / Vulkan):** Primary supported target.
- **MediaTek (Dimensity / `mali-panvk`):** Experimental — see [S10U PanVK Status](https://github.com/thecbr600/dex-linux-workstation/blob/main/docs/s10u-panvk-status.md).
