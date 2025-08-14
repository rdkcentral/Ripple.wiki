# Getting Started with Ripple

This page shows a minimal local setup to get Ripple running against a device on your network.

## Prerequisites

### Development Environment
- **Rust Toolchain**
  - Stable channel (minimum version 1.70.0)
  - Install via [rustup](https://rustup.rs/)
  - Components needed: `rustc`, `cargo`, `rust-std`

- **Build Tools**
  - Linux: `build-essential`, `pkg-config`, `libssl-dev`
  - macOS: Xcode Command Line Tools
  - Windows: Visual Studio Build Tools with C++ workload

- **Development Tools** (Recommended)
  - Visual Studio Code
  - Rust Analyzer Extension
  - LLDB Extension for debugging

### Target Environment
- RDK device accessible on your network
- Network connectivity between development machine and device
- Device management access (e.g., SSH, Web UI)

For detailed requirements and troubleshooting, see the [Ripple Repository](https://github.com/rdkcentral/Ripple).

## Installation

### 1. Clone Repository
```bash
git clone https://github.com/rdkcentral/Ripple.git
cd Ripple
```

### 2. Initialize Environment
```bash
# Bootstrap Ripple configuration
./ripple init
```
This creates the `~/.ripple` directory and sets up default manifests.


### Manifest Setup
Ripple uses three key manifest types:

1. **Device Manifest**
   - Defines device capabilities
   - Platform settings
   - Library references
   - Located at `~/.ripple/firebolt-device-manifest.json`

2. **Extension Manifest**
   - Extension binary locations
   - Contract definitions
   - Located at `~/.ripple/firebolt-extn-manifest.json`

3. **App Library**
   - Application metadata
   - Launch configurations
   - Referenced in device manifest

See [[Manifests]] for detailed configuration options.p you set up Ripple in your development environment and get it running against an RDK device.

## Manifests you’ll touch (quick peek)


See [[Manifests]] for details and sample paths.

### Essential Configuration Steps

1. **Extension Settings**
   In `~/.ripple/firebolt-extn-manifest.json`:
   ```json
   {
     "default_path": "target/debug/",
     "default_extension": "so"  # or "dylib" (macOS), "dll" (Windows)
   }
   ```

2. **Device Configuration**
   Verify in `~/.ripple/firebolt-device-manifest.json`:
   ```json
   {
     "library": "path/to/your/app-library.json"
   }
   ```

3. **App Configuration**
   Add Firebolt endpoint to your app's launch URL:
   ```
   __firebolt_endpoint=ws%3A%2F%2F<RIPPLE_IP>%3A3473%3FappId%3D<app_id>%26session%3D<app_id>
   ```

## Running Ripple

### Launch
```bash
ripple run <DEVICE_IP>
```
Ensure your development machine and the target device have bidirectional network connectivity.

### Verification
1. Check Ripple logs for successful initialization
2. Verify WebSocket server is listening
3. Confirm device connection status

## Next Steps

- Set up [[Debugging]] with VS Code and LLDB
- Explore the [[Brokers and Rules System]]
- Learn about [[Service Development]]
- Review [[Security Guidelines]]

## Troubleshooting

Common issues and solutions are documented in our [[Troubleshooting Guide]].

For additional support:
- Check the [GitHub Issues](https://github.com/rdkcentral/Ripple/issues)
- Join our [Developer Community](https://wiki.rdkcentral.com/display/RDK/RDK+Community)
- Review the [[FAQ]]
