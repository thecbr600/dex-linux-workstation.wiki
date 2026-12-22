# Local GPU AI & Watch Telemetry (`DeX AI`)

Run local LLMs directly on your device's GPU without permanently blocking system RAM. `DeX AI` wraps a native Vulkan-accelerated `llama-server` behind an on-demand proxy, keeping the **model** memory footprint at **0 MB** while sleeping until a request arrives.

## Architecture & Highlights
- **On-Demand Proxy:** Keeps the lightweight `dex_daemon.py` proxy listening on `127.0.0.1:8080`, starts `llama-server` automatically when queried, and unloads the model after idle timeout (`IDLE_TIMEOUT_SEC = 60` once the UI window is closed).
- **Native Vulkan Acceleration:** Targets Adreno/Vulkan (Snapdragon 8 Gen / 8 Elite) for low-latency token generation without root.
- **Default Model:** Preconfigured for `Qwen3-4B Q5_K_M` (`dex-qwen3-4b-Q5_K_M.gguf`) as a balanced default for 12-16 GB RAM devices.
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

## Adreno 840 Vulkan Workarounds (Galaxy S26 Ultra)
On mobile Adreno Vulkan drivers, running `llama-server-vulkan` without workarounds can trigger shader crashes, garbled output, or repeating `@` loops.

### Critical Detail: Flag Order (`-fa on` overrides `-fa off`)
`dex-daemon` appends its own CLI flags at launch (including `-ngl` and `-fa on`, plus `--chat-template-kwargs`). When a flag is specified multiple times, `llama-server` uses the **last** value. If `-fa off` is placed *before* `"$@"` in the wrapper script, `-fa on` overrides it and brings back the `@` loop bug.

Place all override flags **after** `"$@"` in `/data/data/com.termux/files/usr/bin/llama-server`:

```bash
cat << 'EOF' > /data/data/com.termux/files/usr/bin/llama-server
#!/data/data/com.termux/files/usr/bin/sh
export GGML_VK_DISABLE_COOPMAT=1
export GGML_VK_DISABLE_INTEGER_DOT_PRODUCT=1
export GGML_VK_DISABLE_F16=1
exec /data/data/com.termux/files/usr/bin/llama-server-vulkan "$@" -ngl 99 -fa off -np 1 -ctk f32 -ctv f32
EOF
chmod +x /data/data/com.termux/files/usr/bin/llama-server
```

- `GGML_VK_DISABLE_COOPMAT=1`, `GGML_VK_DISABLE_INTEGER_DOT_PRODUCT=1`, `GGML_VK_DISABLE_F16=1`: Disable problematic Vulkan shader paths on Adreno 840.
- `-fa off`: Disables Flash Attention and eliminates the `@` repetition loops.
- `-np 1`: Forces single-slot mode (`n_slots = 1`, `kv_unified = 'false'`, prompt sharing disabled between slots).
- `-ctk f32 -ctv f32`: Uses FP32 KV cache for stable output (higher RAM usage at `n_ctx_slot = 8192`).

Verify the active argument order at runtime:

```bash
pgrep -af llama-server-vulkan
```

Ensure `-ngl 99 -fa off -np 1 -ctk f32 -ctv f32` appears **after** the flags passed by `dex-daemon`.

## On-Demand Lifecycle & Auto-Sleep Behavior

| Component | Path / Value |
| :--- | :--- |
| **Proxy / Daemon** | `~/dex-agent/dex_daemon.py` (`Python 3.14.11`) on `http://127.0.0.1:8080` |
| **Backend Binary** | `/data/data/com.termux/files/usr/bin/llama-server-vulkan` (`b1-477ff04`) on `http://localhost:8081` |
| **Model Path** | `~/models/dex-qwen3-4b-Q5_K_M.gguf` |
| **Control CLI** | `~/bin/dex-ctl` (`start \| stop \| status \| wake \| sleep` — no `restart`) |
| **Logs & PID** | `~/dex-agent/daemon.log`, `~/dex-agent/llama-server.log`, `~/dex-agent/daemon.pid` |
| **Startup Timeout** | `_wait_healthy(timeout=30.0)` in `dex_daemon.py` (line 239) |
| **Idle Timeout** | `IDLE_TIMEOUT_SEC = 60` in `dex_daemon.py` (line 151, lowered from `180`; update the inline comment `# Auto-Sleep nach 3 Min. Leerlauf` if desired) |

### Window Open vs. Window Closed (Intentional Design)
- **DeX AI UI open:** The model stays loaded and warm so follow-up prompts answer immediately without a ~7–10 s cold start. The open web UI sends periodic background requests (beyond `/health`, `/slots`, and `/props`) that reset `last_activity`.
- **DeX AI UI closed:** Once no active request or polling remains, `dex-daemon` automatically unloads `llama-server-vulkan` after **60 seconds** (`state: "sleeping"`, `pid: null`) and releases ~5.1 GB of RAM.
- **Why not strict `POST`-only idle filtering?** Blocking or spoofing `GET` endpoints like `/v1/models` or `/models` while sleeping risks breaking web UI reloads and initialization. Keeping the model warm while the window is open is the cleaner everyday trade-off.

### Restarting `dex-daemon`

```bash
# dex-ctl does not implement "restart"
"$HOME/bin/dex-ctl" stop
"$HOME/bin/dex-ctl" start
"$HOME/bin/dex-ctl" status
```

## Verified Benchmarks (Galaxy S26 Ultra – Adreno 840 Vulkan)
*Tested on 2026-12-22 with `dex-qwen3-4b-Q5_K_M.gguf`, `n_ctx_slot = 8192`, `n_threads = 6`, `-ngl 99 -fa off -np 1 -ctk f32 -ctv f32`.*

| Metric | Measured Value | Notes |
| :--- | :--- | :--- |
| **GPU Cold Start (ready)** | **6.78 s – 10.51 s** | Observed across 4 starts in `llama-server.log`: `6.78 s`, `7.64 s`, `9.97 s`, `10.51 s` (threadpool init: `3.60–4.04 s`) |
| **Prompt Eval (18 tokens, cold)** | **7.04 tk/s** | `2557.4 ms` total (`142.08 ms/token`, `cache_n: 0`) |
| **Token Generation (19 tokens)** | **8.90 tk/s** | `2022.28 ms` total (`112.35 ms/token`, `max_tokens: 32`) |
| **Available RAM (`sleeping`)** | **7165–7821 MB** | `7165 MB` immediately prior to the benchmark call |
| **Available RAM (`ready`)** | **1986–2045 MB** | With `n_ctx_slot = 8192` and FP32 KV cache |
| **RAM Reclaimed on Auto-Sleep** | **~5.1 GB** | Delta between sleeping (`7165 MB`) and ready (`2018–2045 MB`) |
| **German Output Quality** | **Clean** | `finish_reason: "stop"`, no `@` loops |

### Quick Smoke Test (via Daemon Proxy on Port `8080`)

```bash
curl -i --max-time 35 [http://127.0.0.1:8080/v1/chat/completions](http://127.0.0.1:8080/v1/chat/completions) \
  -H "Content-Type: application/json" \
  -d '{"model":"dex-qwen3-4b-Q5_K_M.gguf","messages":[{"role":"user","content":"Kannst du deutsch?"}],"max_tokens":32}'
```

Reference response:

> `"Ja, ich verstehe und spreche gut Deutsch. Wie kann ich Ihnen helfen?"`

### Open / Planned Improvements
- Side-by-side **CPU vs. Adreno 840 Vulkan** benchmark using identical prompt and `max_tokens`.
- Automatic cold-start of `dex-daemon` in `sleeping` mode from the Termux-host Linux launcher script (e.g., `start-desktop.sh` / `dex-x11`) so the proxy is always ready without preloading the model.
- Optional `-c 4096` test to evaluate lower RAM consumption and faster cold-start times.