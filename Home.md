# DeX Linux Workstation Wiki

Welcome to the documentation for **dex-linux-workstation** — a rootless, low-latency **Debian 13 (Trixie)** desktop environment running natively on Samsung DeX via Termux, Termux:X11, and PRoot (Knox `0x0` intact).

## Guides & Reference

* **[Android Setup & Prerequisites](Android-Setup)** — Required APKs, disabling Android's Phantom Process Killer, battery settings, and home-screen widgets.
* **[Architecture & Stack](Architecture)** — How direct X11 UNIX sockets, PulseAudio loopback audio, VirGL acceleration, and LMK-safe browser wrappers work under the hood.
* **[Hardware & Benchmarks](Hardware-and-Benchmarks)** — Validated devices (Galaxy S25/S26 Ultra, Galaxy Tab S10 Ultra), `glmark2` scores, 32-minute thermal soak telemetry, and Redis compile benchmarks.
* **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Solutions for common PRoot limitations, VPN routing, and GitHub raw cache delays.
