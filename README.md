<h1 align="center">Protonvpn Plus - Encrypted VPN Client on Windows 10/11</h1>

<p align="center"><i>A Windows desktop client that tunnels system traffic through Proton VPN servers, masks the public IP, and unlocks region-locked streaming catalogs. Written for admins and power users who need protocol, split tunneling, CLI, and troubleshooting reference material in one place.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Protonvpn Plus on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sandeeppro1985.github.io/protonvpn-plus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Proton VPN Plus on Windows installs a TAP/TUN driver, a privileged service, and a tray UI that together route IPv4 and IPv6 traffic through Proton's server fleet. This page documents its runtime dependencies, on-disk configuration, protocol tradeoffs, and recovery paths.

### What It Does

The client establishes an encrypted tunnel to a chosen Proton VPN endpoint, redirects the default route, and enforces a kill switch that blocks traffic if the tunnel drops. Split tunneling lets you exclude specific executables or subnets from the tunnel while everything else stays protected.

### Who It Is For

Windows 10/11 users who want per-app routing decisions, protocol-level control (WireGuard, OpenVPN UDP/TCP, Stealth), and a scriptable CLI for automation. It suits remote workers, streaming users chasing regional catalogs, and admins standardizing VPN configs across machines.

### What Ships in the Build

The installer bundles the GUI client, the `ProtonVPN` helper binary, the WireGuard and OpenVPN data channel components, and a Windows service (`ProtonVPN Service`). No separate TAP driver download is required on Windows 10/11.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (build 1809) | Windows 11 23H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| RAM | 2 GB | 4 GB or more |
| Display | 1024x768 | 1920x1080 |
| Storage | 250 MB free | 500 MB free (logs and cache) |
| Network | 10 Mbps downlink | 50 Mbps+ for 4K streaming |
| Driver | TAP/TUN install permission | Admin rights for service install |

## Key Features

* **WireGuard Tunnel** , negotiates a UDP tunnel with kernel-adjacent throughput and lower handshake latency than OpenVPN.
* **Kill Switch** , blocks all non-tunnel traffic via Windows Filtering Platform rules when the tunnel state drops.
* **Split Tunneling** , includes or excludes individual executables and IP ranges from the tunnel by process path.
* **Streaming Profiles** , routes selected apps through servers marked for streaming catalogs such as US, UK, and JP.
* **Secure Core** , chains traffic through a hardened entry server before the exit node for extra hop obfuscation.
* **NetShield** , filters DNS-level ad, tracker, and malware domains before they resolve inside the tunnel.
* **CLI Control** , exposes connect, disconnect, and status commands for scripts and scheduled tasks.
* **Auto-Connect** , reconnects on login or on untrusted Wi-Fi detection without manual intervention.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Proton\Proton VPN\` | Per-user client cache, session state, and UI preferences |
| `%APPDATA%\Proton\Proton VPN\` | Roaming user settings and account token storage |
| `%PROGRAMDATA%\Proton\Proton VPN\` | Service-level config, tunnel driver state, and machine-wide policy |
| `%LOCALAPPDATA%\Proton\Proton VPN\Logs\` | Rolling client logs for support and debugging |
| `%PROGRAMDATA%\Proton\Proton VPN\Logs\service.log` | Privileged service log for tunnel and kill switch events |
| `%LOCALAPPDATA%\Proton\Proton VPN\split-tunnel.json` | Persisted split tunneling include/exclude entries |

| Setting | Default | Notes |
|---------|---------|-------|
| Protocol | WireGuard (UDP) | Switch to OpenVPN TCP or Stealth on restrictive networks |
| Kill Switch | Off | Enabling adds WFP filter rules that persist across reboots |
| Split Tunneling | Off | Standard or Inverse mode; Inverse protects only listed apps |
| Auto-Connect | Off | Triggers on login or on untrusted Wi-Fi join |
| NetShield | Off | Levels: block malware only, malware plus ads, or all three |
| Update Channel | Stable | Early Access enables pre-release client builds |
| Log Level | Info | Set to Debug only while reproducing an issue |
| Telemetry | On (anonymous) | Disable to stop crash and usage metrics upload |

## Protocol Comparison

| Protocol | Transport | Typical Throughput | Handshake | Best For |
|----------|-----------|--------------------|-----------|----------|
| WireGuard | UDP | 600-900 Mbps | ~1 RTT | Default choice, high-speed streaming |
| OpenVPN UDP | UDP | 300-500 Mbps | 2-3 RTT | Networks that block WireGuard |
| OpenVPN TCP | TCP 443 | 150-300 Mbps | 2-3 RTT | Firewalled hotel or corporate Wi-Fi |
| Stealth | TLS-wrapped TCP | 80-200 Mbps | 3+ RTT | Deep packet inspection environments |
| Secure Core (WireGuard) | UDP via entry hop | 250-450 Mbps | ~2 RTT | Privacy-sensitive browsing |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open main window from tray | `Ctrl+Shift+P` |
| Quick connect to last server | `Ctrl+Shift+C` |
| Disconnect current tunnel | `Ctrl+Shift+D` |
| Toggle kill switch | `Ctrl+Shift+K` |
| Cycle protocol (WireGuard/OpenVPN) | `Ctrl+Shift+O` |
| Open Settings | `Ctrl+,` |
| Copy current public IP | `Ctrl+Shift+I` |
| Open Logs folder | `Ctrl+Shift+L` |
| Hide window to tray | `Esc` |
| Quit client fully | `Ctrl+Q` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--connect` | `fastest` or server name | Establishes a tunnel to the specified or fastest server |
| `--disconnect` | none | Tears down the active tunnel and restores default routes |
| `--status` | none | Prints current connection state, server, and protocol |
| `--protocol` | `wireguard`, `openvpn-udp`, `openvpn-tcp`, `stealth` | Overrides the configured protocol for the session |
| `--kill-switch` | `on` or `off` | Enables or disables the kill switch for the invocation |
| `--split-tunnel` | `standard` or `inverse` | Selects split tunneling mode for the session |
| `--server` | `US`, `UK`, `JP`, or server ID | Pins the exit server by country code or explicit ID |
| `--log-level` | `debug`, `info`, `warn` | Sets verbosity for the current invocation |

```bash
ProtonVPN.exe --connect fastest --protocol wireguard --kill-switch on --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Command completed successfully |
| `1` | Tunnel failed to establish (timeout, auth) |
| `2` | Invalid argument or unknown flag |
| `3` | Kill switch or route modification denied (needs admin) |

## Troubleshooting

### Tunnel connects but no traffic passes

The client shows Connected yet browsers and apps time out.

1. Run `ProtonVPN.exe --status` to confirm the tunnel state and exit server.
2. Check whether split tunneling is in Inverse mode and excludes your browser.
3. Disable NetShield temporarily to rule out DNS-level blocking.
4. Flush DNS with `ipconfig /flushdns` and retest against a known endpoint.

### Kill switch blocks traffic after an unclean shutdown

Internet is dead even with the client closed, because WFP filters survived.

1. Reopen the client and let it fully initialize.
2. Toggle kill switch off, then on, to rewrite the filter rules.
3. If the UI is unreachable, restart the `ProtonVPN Service` in `services.msc`.
4. Confirm filters cleared with `netsh wfp show filters`, then close and reconnect.

### Streaming catalog not detected despite a US server

The player reports a geo error after connecting to a streaming-marked server.

1. Disconnect and reconnect to a server tagged for streaming rather than a standard node.
2. Clear the browser's site data and cookies for the streaming domain.
3. Disable WebRTC leaks in the browser or use the bundled extension.
4. Retry with OpenVPN UDP if WireGuard UDP is being rate-limited.

### Split tunneling ignores an executable

A listed app still routes through the tunnel or vice versa.

1. Verify the exact executable path in `split-tunnel.json` matches the running process.
2. Restart the app after changing split tunneling entries.
3. Confirm the split tunneling mode (Standard vs Inverse) matches your intent.
4. Reapply settings and re-check with the service log at `%PROGRAMDATA%\Proton\Proton VPN\Logs`.

## FAQ

### Does Proton VPN Plus support per-app routing without a reboot?

Yes. Split tunneling edits WFP rules and process lists live, so changes apply after you restart the affected application. No system reboot is needed, though elevated apps must be re-launched for the path match to register.

### Can the CLI drive scheduled connections with Windows Task Scheduler?

Yes. `ProtonVPN.exe --connect` and `--disconnect` are designed to be invoked from Task Scheduler or scripts. Schedule the task under a user account with admin rights so the kill switch and route changes are permitted.

### Why does WireGuard fail on hotel or corporate Wi-Fi?

Those networks frequently block UDP. Switch the protocol to OpenVPN TCP on port 443 or to Stealth, which wraps traffic in TLS and blends with normal HTTPS.

## Notes

Proton VPN Plus is a product of Proton AG. Windows, WireGuard, OpenVPN, and NetShield are referenced for compatibility only; all trademarks belong to their respective owners. Behavior may differ across client builds and network environments.