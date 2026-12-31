# zerotier-client-rust

A native, cross-platform **ZeroTier** desktop client built with **Rust** and **[GPUI](https://www.gpui.rs/)** for **Windows (`x86_64`)**, **macOS (`arm64`, `x86_64`)**, and **Linux (`x86_64`)**, plus a companion **headless Linux TUI** (`zerotier-client-rust-tui`).

Works both in **Standalone Mode** (bundling [`zerotier-one-rust`](https://github.com/jinweijie/zerotier-one-rust-releases) + WHQL-signed `wintun.dll` on Windows so no official ZeroTier installation is needed) and alongside the official `zerotier-one` daemon, adding first-class **Custom Planet** management on top of standard ZeroTier desktop features.

## Download

Download the latest release archives and `SHA256SUMS.txt` from the **[Releases page](https://github.com/jinweijie/zerotier-client-rust-releases/releases/latest)**:

- **Windows (`x86_64`)**: `zerotier-client-rust-v*-windows-x86_64.zip`
- **macOS Apple Silicon (`arm64`)**: `zerotier-client-rust-v*-macos-arm64.zip`
- **macOS Intel (`x86_64`)**: `zerotier-client-rust-v*-macos-x86_64.zip`
- **Linux GUI (`x86_64`)**: `zerotier-client-rust-v*-linux-x86_64.tar.gz`
- **Linux Headless TUI (`x86_64`)**: `zerotier-client-rust-tui-v*-linux-x86_64.tar.gz`

Verify downloads with `sha256sum -c SHA256SUMS.txt` (or `Get-FileHash` on Windows).

## Features

- **Standalone Built-in Daemon (Zero Official Dependency)**: Bundles `zerotier-one-rust` (Wintun + L2↔L3 bridge on Windows, kernel `utun` on macOS, `/dev/net/tun` on Linux). Install, start, restart, or uninstall it in one click as an isolated OS service that never conflicts with official ZeroTier One.
- **Overview & System Tray**: Live Node ID (one-click copy), active backend badge (`Standalone Rust` / `Official ZeroTier` / `Custom`), Online/Offline & TCP-fallback indicators, Active Planet summary, Quick Join Network input, and OS service Start / Stop / Restart controls.
- **Networks**: View joined networks, copy assigned IPv4/IPv6 addresses, toggle `Allow Managed`, `Allow Global`, `Allow Default Route`, and `Allow DNS` live, leave networks, and rejoin from history.
- **Custom Planets & Moons**:
  - Inspects any binary `planet` file before installation (World ID, timestamp, root node addresses, stable IPv4/IPv6 UDP endpoints).
  - Import custom planets from **URL** (supports direct URLs and ZeroTier Admin public links `/api/public/planet?nwid=...&key=...` with automatic network join), **Local File**, or **Base64**.
  - Save named **Planet Profiles** locally, switch in one click with automatic backup, native OS elevation, service restart, and `/status` verification; one-click **Restore Official Earth** + Moon orbit/deorbit controls.
- **Peers**: Searchable peer table with role filter (`All`, `PLANET`, `MOON`, `LEAF`), `DIRECT` / `RELAY` indicator, color-coded RTT latency, version, and active physical path.
- **Themes, Localization & TUI**: Light (default), Dark, and System themes; English & 简体中文 UI; Launch at Login; Minimize to System Tray; plus a zero-GUI headless Linux TUI (`zerotier-client-rust-tui`).

## Keyboard Shortcuts & Configuration

| Shortcut | Action |
| --- | --- |
| `1` – `5` | Switch views (`1` Overview, `2` Networks, `3` Planets & Moons, `4` Peers, `5` Settings) |
| `Ctrl+R` / `Cmd+R` | Refresh daemon snapshot |
| `T` | Cycle color theme (`Light` / `Dark` / `System`) |

Config (`config.json`), saved `planets/`, and logs (`zerotier-client-rust.log`) are stored in your platform's user configuration directory for `zerotier-client-rust`.

## License & Distribution

This repository hosts **public binary releases** only; the source code is private.

Distributed under the **WTFPL v2** license — see [LICENSE](./LICENSE) for details.
