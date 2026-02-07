# Installation

## Requirements

- Volumio 4.x (Bookworm-based)
- Minimum: Raspberry Pi 3B or equivalent
- Recommended: Raspberry Pi 4 or Pi 5
- Supported architectures: armv7, armv8, x64

## Standard Installation

If previously installed, uninstall first:

```bash
cd ~
rm -rf peppy_screensaver
```

Then install:

```bash
git clone --depth=1 https://github.com/foonerd/peppy_screensaver.git
cd peppy_screensaver
volumio plugin install
```

## Post-Installation

1. Settings > Plugins > Installed Plugins
2. Enable "PeppyMeter Screensaver"
3. Click Settings to configure

## Dependencies

The plugin includes pre-built binaries for all supported architectures. If SDL2 libraries are missing:

```bash
sudo apt-get install -y libsdl2-ttf-2.0-0 libsdl2-image-2.0-0 libsdl2-mixer-2.0-0 libfftw3-double3
```

## Verify Installation

Test manually:

```bash
cd /data/plugins/user_interface/peppy_screensaver
./run_peppymeter.sh
```

Check logs:

```bash
journalctl -u volumio -f | grep -i peppy
```

## Uninstallation

Via Volumio UI or manually:

```bash
volumio plugin uninstall peppy_screensaver
```

If permission errors occur:

```bash
sudo chown -R volumio:volumio /data/plugins/user_interface/peppy_screensaver
```

## Remote Display Client

To display the visualization on another device (Ubuntu, Raspberry Pi OS, etc.), enable **Remote Display Server** in plugin settings, then install the standalone client on the remote machine:

```bash
curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.sh | bash
```

Then run `~/peppy_remote/peppy_remote` to auto-discover and connect. For configuration: `~/peppy_remote/peppy_remote --config` (GUI wizard when display available) or `~/peppy_remote/peppy_remote --config-text` (terminal-only). See [[Remote-Display]] for full documentation.

## Architecture Detection

The plugin automatically detects system architecture and loads appropriate binaries:

| Plugin Path | Target Devices |
|-------------|----------------|
| armv7 | Pi 3/4/5 32-bit |
| armv8 | Pi 3/4/5 64-bit |
| x64 | x86_64 PCs |

ARM builds include NEON SIMD optimization for better performance.
