# Troubleshooting & FAQ

### `curl` still runs an older version of a script I just updated
GitHub's `raw.githubusercontent.com` CDN caches files for up to ~5 minutes. To bypass the cache during testing, append a query string:
```bash
curl -fsSL "[https://raw.githubusercontent.com/thecbr600/dex-linux-workstation/main/setup.sh?nocache=$(date](https://raw.githubusercontent.com/thecbr600/dex-linux-workstation/main/setup.sh?nocache=$(date) +%s)" | bash
```

### Add-on installation order (`install-gpu.sh` vs. `autoclose.sh`)
If you use both GPU acceleration and the automatic X11 logout hook, always run `addon/autoclose.sh` **after** `addon/install-gpu.sh`. Otherwise, `install-gpu.sh` regenerates `~/desktop` and `~/mobile` without the auto-close wrapper.

### VPN connections inside PRoot fail (`/dev/net/tun` missing)
Because PRoot runs without root privileges, Linux tools like `openvpn` or `wg-quick` cannot create kernel `tun` interfaces inside Debian.
- **Solution:** Connect your VPN (OpenVPN Connect, WireGuard, etc.) natively on **Android**. Android automatically routes all traffic from Termux and the Debian PRoot container through the active VPN tunnel.

### Binding network servers to ports `< 1024` fails
Unprivileged Android processes cannot bind to privileged ports (`80`, `443`, `53`).
- **Solution:** Always bind local web servers, proxies, or listeners to ports above `1024` (e.g., `8080`, `8443`, `4444`).

### Raw sockets (`nmap -sS`, `ping` with raw flags) do not work
Android blocks `CAP_NET_RAW` for unprivileged apps. Use TCP connect scans instead (e.g., `nmap -sT --unprivileged <target>`).

---

## DeX AI & Local GPU AI

### `dex-ctl restart` prints usage help instead of restarting
`~/bin/dex-ctl` only supports `start`, `stop`, `status`, `wake`, and `sleep` (`Nutzung: dex-ctl {start|stop|status|wake|sleep}`).
- **Solution:** Stop and start explicitly:
  ```bash
  "$HOME/bin/dex-ctl" stop && "$HOME/bin/dex-ctl" start
  ```

### `pgrep -af dex-daemon` returns no output even though the daemon is running
The Python daemon filename uses an underscore (`dex_daemon.py`), not a hyphen.
- **Solution:** Search for `pgrep -af dex_daemon.py` or check `"$HOME/bin/dex-ctl" status`.

### DeX AI reports "server unreachable" after a full RAM/Linux reset
Because `dex-daemon` runs on the **Termux host** (isolated from PRoot), a full process reset stops it or leaves an earlier `startup_failed` entry in `daemon.log`.
- **Solution:** Inspect the logs and restart the proxy on the Termux host:
  ```bash
  cat "$HOME/dex-agent/daemon.log"
  tail -n 25 "$HOME/dex-agent/llama-server.log"
  "$HOME/bin/dex-ctl" stop
  "$HOME/bin/dex-ctl" start
  "$HOME/bin/dex-ctl" status
  ```

### Output repeats `@` characters or shows garbled text on Adreno 840
Triggered by Adreno Vulkan shader quirks or Flash Attention (`-fa on`) passed by `dex-daemon`.
- **Solution:** Export `GGML_VK_DISABLE_COOPMAT=1`, `GGML_VK_DISABLE_INTEGER_DOT_PRODUCT=1`, and `GGML_VK_DISABLE_F16=1` in `/data/data/com.termux/files/usr/bin/llama-server`, and append `-ngl 99 -fa off -np 1 -ctk f32 -ctv f32` **after** `"$@"`. Confirm the final order with `pgrep -af llama-server-vulkan`. See [Local GPU AI](Local-GPU-AI) for the full wrapper snippet.

### 60-second auto-sleep does not trigger while the DeX AI UI tab stays open
The open web UI periodically sends background polling requests (beyond `/health`, `/slots`, and `/props`) that reset `last_activity` in `dex_daemon.py`.
- **Solution:** This is intentional so the model stays warm during active use without paying a ~7–10 s cold start between messages. Close the DeX AI tab/window and wait ~60 seconds; `dex-ctl status` will switch to `"state": "sleeping"` with `"pid": null`.

### Incoming `GET` poll requests do not appear in `llama-server.log`
At the default log level (`verbosity = 3`, adjustable via `-lv N`), `llama-server` does not log incoming `GET` requests.

### Harmless warnings in `llama-server.log`
The following log messages are expected and do not indicate a malfunction on local-only setups:
- `DEPRECATED: argument '-ngl' specified multiple times` / `'-fa' specified multiple times` — expected because the wrapper intentionally appends override flags after `"$@"` (last value wins).
- `Setting 'enable_thinking' via --chat-template-kwargs is deprecated. Use --reasoning on / --reasoning off instead.` — originates from `dex-daemon`.
- `load: control-looking token: 128247 '</s>' was not control-type` — model metadata quirk overridden automatically at load time.
- `security: no API key is set and CORS allows all origins` — safe as long as `llama-server` remains bound to localhost (`127.0.0.1` / `localhost`).