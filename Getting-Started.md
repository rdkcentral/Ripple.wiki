# Getting Started

This page shows a minimal local setup to get Ripple running against a device on your network.

## Prerequisites
- Rust toolchain (stable)
- (Optional) VS Code + Rust Analyzer
- Networked RDK device reachable from your machine

For detailed system requirements and setup instructions, see the [README.md](https://github.com/rdkcentral/Ripple/blob/main/README.md) in the Ripple repository.

## Clone and init
```bash
git clone https://github.com/rdkcentral/Ripple.git
cd Ripple
git submodule update --init --recursive
```

## First‑time bootstrap
```bash
# Creates ~/.ripple and seeds default manifests
./ripple init
```

## Manifests you’ll touch (quick peek)
- **Device manifest**: device/platform, capabilities, settings, library reference
- **Extension manifest**: where to find .so/.dll/.dylib extensions + which contracts they **fulfill**/**use**
- **App library**: launch URLs and app metadata

See [[Manifests]] for details and sample paths.

## Common tweaks before running
- In `~/.ripple/firebolt-extn-manifest.json` set:
  - `default_path` → your Ripple build output (typically `target/debug/`)
  - `default_extension` → `so` (Linux), `dylib` (macOS), `dll` (Windows)
- In `~/.ripple/firebolt-device-manifest.json` ensure `library` points to your app library JSON.
- In your app library, add `__firebolt_endpoint` to the `start_page` query so apps can connect back over WebSocket:
  - `__firebolt_endpoint=ws%3A%2F%2F<RIPPLE_IP>%3A3473%3FappId%3D<app_id>%26session%3D<app_id>`

## Run Ripple against a device
```bash
# Host must be reachable from the target and vice‑versa
ripple run <DEVICE_IP>
```

Next: [[Debugging]] (VS Code LLDB), or dive into [[Brokers & Rules (jq)]].
