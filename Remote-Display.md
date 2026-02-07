# Remote Display

Stream PeppyMeter visualization to other devices on your network. The Volumio plugin acts as a server; a standalone client runs on another machine (Ubuntu, Raspberry Pi OS, etc.) and displays the same meters, turntable, cassette, and metadata.

## Server Setup (Volumio)

1. Install and enable the PeppyMeter Screensaver plugin.
2. Go to **Settings > Plugins > PeppyMeter Screensaver > Settings**.
3. Under **Remote Display Settings**, enable **Enable Remote Server**.
4. Choose **Server Mode**:
   - **Server + Local**: Streams data and shows visualization on the Volumio display (default).
   - **Server Only**: Headless — streams data only, no local display.
5. Optionally adjust **Config Sync Interval** (default 1 second) to control how quickly remote clients detect config changes.
6. Save settings. The server broadcasts discovery packets (default UDP 5579) and streams level data (default UDP 5580).

## Client Installation

On the remote machine (Debian-based Linux with a display):

```bash
curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.sh | bash
```

With server pre-configured:

```bash
curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.sh | bash -s -- --server volumio
```

Installation creates `~/peppy_remote/` with the client, Python environment, and desktop launchers: **PeppyMeter Remote** (start client) and **PeppyMeter Remote (Configure)** (wrench icon, opens the setup wizard). The installer installs `python3-tk` for the GUI wizard when a desktop is detected.

## Client Usage

```bash
# Auto-discover server on network
~/peppy_remote/peppy_remote

# Connect to specific server (hostname or IP)
~/peppy_remote/peppy_remote --server volumio

# Configuration wizard (GUI when display + python3-tk available, else terminal)
~/peppy_remote/peppy_remote --config

# Configuration wizard in terminal (text) only
~/peppy_remote/peppy_remote --config-text

# Simple test display (VU bars only)
~/peppy_remote/peppy_remote --test

# Debugging
~/peppy_remote/peppy_remote --debug verbose
~/peppy_remote/peppy_remote --debug trace --trace-spectrum

# Spectrum tuning (bar decay speed)
~/peppy_remote/peppy_remote --decay-rate 0.97
```

**Display options:** `--windowed` (movable window, default), `--fullscreen`. Or use the `--config` wizard to set windowed/fullscreen, server, templates, spectrum, and debug options.

**Debug options:** `--debug off|basic|verbose|trace`, `--trace-spectrum`, `--trace-network`

**Spectrum options:** `--decay-rate 0.85-0.98` (lower = faster bar drop), `--spectrum-templates /path`

## How It Works

1. **Discovery**: Server broadcasts on UDP (default 5579). Client discovers server and gets ports, config version, and active meter.
2. **Config**: Client fetches `config.txt` from Volumio plugin API (`getRemoteConfig`). Config version in discovery notifies clients when to re-fetch. Server checks for config changes at the **Config Sync Interval** (default 1 second) and immediately broadcasts when changes are detected.
3. **Templates**: Client mounts template skins from the server via SMB (Internal Storage), or uses local copies if configured.
4. **Meter Levels**: Server streams audio level data via UDP (default 5580).
5. **Spectrum Data**: Server streams FFT frequency bins via UDP (default 5581) for spectrum visualizations.
6. **Metadata**: Client connects to Volumio socket.io for track info and album art URLs.
7. **Rendering**: Client uses the same Volumio PeppyMeter rendering code (turntable, cassette, meters, spectrum, indicators).

## Troubleshooting

**No servers found**
- Ensure Remote Display Server is enabled on the Volumio plugin.
- Check network connectivity: `ping volumio.local`.
- Try manual server: `~/peppy_remote/peppy_remote --server <ip_address>`.

**SMB mount fails (templates)**
- Ensure Volumio SMB is enabled and accessible: `smbclient -L //volumio.local -N`.
- Install `cifs-utils` if needed. Check sudoers entry for mount: `cat /etc/sudoers.d/peppy_remote`.

**Config fetch fails**
- Test API: `curl "http://<server_ip>:3000/api/v1/pluginEndpoint?endpoint=peppy_screensaver&method=getRemoteConfig"`.
- Ensure the plugin is installed and running on Volumio.

**No audio levels**
- Verify server is broadcasting: `nc -ul 5580` on client (replace 5580 with your Level Port).
- Ensure music is playing on Volumio. Check firewall allows UDP on Level Port and Discovery Port.

**Display issues ("windows not available")**
- Run on a system with X11/Wayland (desktop). Set `DISPLAY=:0` if needed.
- Use `--windowed` for a normal movable window.

For more detail, configuration options, and client settings, see the [peppy_remote repository](https://github.com/foonerd/peppy_remote).
