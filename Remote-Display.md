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
6. Save settings. The server broadcasts discovery packets (default UDP 5579; includes **`plugin_version`** when available), streams level data (default UDP 5580), and spectrum FFT data (default UDP 5581).

### Runtime behavior by mode

| Mode | Local rendering | Data broadcast |
|------|------------------|----------------|
| Server + Local | Standard render pipeline (meters/handlers/display updates) | Discovery + levels + spectrum |
| Server Only | Dedicated headless runtime (no local display/render callbacks) | Discovery + levels + spectrum |

In **Server Only** mode the plugin still runs metadata and random-meter sync logic for remote clients, but does not draw locally. On stop, the headless loop closes UDP sockets and the spectrum pipe handle before exit so a restart can bind the same ports cleanly.

## Client Installation

### Linux (Debian-based, with display)

On the remote machine:

```bash
curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.sh | bash
```

With server pre-configured:

```bash
curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.sh | bash -s -- --server volumio
```

Installation creates `~/peppy_remote/` with the client, Python environment, and desktop launchers: **PeppyMeter Remote** (start client) and **PeppyMeter Remote (Configure)** (wrench icon, opens the setup wizard). The installer installs `python3-tk` for the GUI wizard when a desktop is detected.

### Windows (10/11)

**Prerequisites:** The installer needs **Python 3.12+** and **Git** (Python version must match the server; Volumio uses 3.12). If either is missing, the script checks, lists what’s missing, and asks: *“Install missing dependencies via winget? [Y/n]”*. Answer **Y** (or Enter) to install via **winget** (Windows Package Manager); you may see a UAC prompt. If you answer **n**, the script exits with manual install links. If **winget** is not available, install Python and Git manually, then run the installer again.

**Execution policy (once):**

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**One-liner install:**

```powershell
irm https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.ps1 | iex
```

**With options** (download the script first, then run with parameters; `iex` cannot pass arguments):

```powershell
irm https://raw.githubusercontent.com/foonerd/peppy_remote/main/install.ps1 -OutFile install.ps1
.\install.ps1 -Server volumio
.\install.ps1 -Dir C:\peppy_remote
.\install.ps1 -b experimental   # peppy_screensaver branch (default: main)
.\install.ps1 -Help
```

**What the Windows installer does:**

1. **Dependencies:** Checks for Python 3.12+ and Git. If missing, prompts to install via winget (Python.Python.3.12, Git.Git). After install, refreshes PATH and re-checks; if still not visible, asks you to close and reopen PowerShell and run the script again.
2. **Directory:** Creates the install folder (default: `%USERPROFILE%\peppy_remote`). If it already exists, asks whether to remove and reinstall.
3. **Downloads:** Fetches `peppy_remote.py`, `uninstall.ps1`, and icons.
4. **Repos:** Clones PeppyMeter and PeppySpectrum via Git into `screensaver\peppymeter` and `screensaver\spectrum`.
5. **Volumio handlers:** Downloads Volumio custom handlers and format icons into `screensaver\`. Stock icons are the plugin defaults; a skin can still override per type with `<meter_folder>/format-icons/{fmt}.png|.svg` when that meter folder is available to the client (same as on the host).
6. **Python env:** Creates a virtual environment in `venv\` and installs required packages (pygame, pillow, python-socketio, etc.).
7. **Launchers:** Creates `peppy_remote.cmd` and `peppy_remote.ps1`. Optional Desktop and Start Menu shortcuts: **PeppyMeter Remote** (run client) and **PeppyMeter Remote (Configure)** (setup wizard).
8. **Config:** Writes `config.json`; use `-Server` to pre-fill the server host.

**Templates on Windows:** The client does **not** mount SMB. It uses **UNC paths** (e.g. `\\volumio\Internal Storage\peppy_screensaver\templates`). Ensure Volumio SMB is enabled and the share is reachable from Windows. You can also choose “local” in the wizard and point to a folder on your PC.

**Running the client on Windows:**

```powershell
# From the install folder (e.g. %USERPROFILE%\peppy_remote)
.\peppy_remote.cmd
.\peppy_remote.cmd --windowed
.\peppy_remote.cmd --config
.\peppy_remote.cmd --server volumio
.\peppy_remote.cmd --test
.\peppy_remote.cmd --config-text
```

Or double-click **PeppyMeter Remote** or **PeppyMeter Remote (Configure)** if shortcuts were created.

**Uninstall (Windows):** From the install folder run `.\uninstall.ps1`. Removes the install directory and shortcuts. Python and Git are **not** removed. To specify path: `.\uninstall.ps1 -Dir "C:\Users\You\peppy_remote"`.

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

**Version / HTTP wait:** `--server-wait-timeout <seconds>` (default 120) — how long to retry Volumio HTTP during the plugin version check. `--skip-version-check` skips the semver compare (not recommended for normal use). See [peppy_remote README — Version compatibility and startup](https://github.com/foonerd/peppy_remote/blob/main/README.md#version-compatibility-and-startup).

### Version compatibility

- Use the same **release** for **peppy_remote** and **PeppyMeter Screensaver**. Run `peppy_remote --version` on the client.
- The client trusts **HTTP** `getRemoteConfig` for the server plugin version, not UDP discovery alone (discovery may include **`plugin_version`**, but it can reflect other devices on the LAN).
- The server may log **`client_version`** from remote control messages when plugin **Debug Level** is **Verbose** or higher.
- On the Volumio device, **`PEPPY_PLUGIN_VERSION`** can override the version seen by the plugin (development only; must match the installed code).

## How It Works

1. **Discovery**: Server broadcasts on UDP (default 5579). Packets include ports, **`config_version`**, **`active_meter`**, and may include **`plugin_version`** (informational).
2. **HTTP and version check**: Client waits for Volumio to answer **`getRemoteConfig`** and compares the plugin release with **peppy_remote** (unless `--skip-version-check`). Retries for up to **`--server-wait-timeout`** (default 120 s).
3. **Handler sync**: Client fetches the handler manifest and pulls any handler/font files whose `sha256` differs from the server (integrity-checked, atomic; no-op on older servers), so it runs the same code as the server.
4. **UDP sync screen**: Before the full meter starts, the client waits for the first UDP announcement so theme/random-meter state matches the server.
5. **Config**: Client fetches `config.txt` via `getRemoteConfig`. Config version in discovery notifies clients when to re-fetch. Server checks for config changes at the **Config Sync Interval** (default 1 second) and immediately broadcasts when changes are detected. A theme change on the host, including an edition-tag switch (see [Plugin Settings](Plugin-Settings#edition-tag-themes)), is one of those config changes: the client reloads onto the same theme folder.
6. **Templates**: Client mounts template skins from the server via SMB (Internal Storage), or uses local copies if configured.
7. **Meter Levels**: Server streams audio level data via UDP (default 5580).
8. **Spectrum Data**: Server streams FFT frequency bins via UDP (default 5581) for spectrum visualizations.
9. **Metadata**: Client connects to Volumio socket.io (port 3000) for track info and album art URLs.
10. **Rendering**: Client uses the same Volumio PeppyMeter rendering code (turntable, cassette, meters, spectrum, indicators).

## Server API (handler manifest)

The plugin exposes a **server-authoritative handler manifest** so a remote client can run byte-identical handler code to the server it connects to, without depending on a particular GitHub branch or a hardcoded file list:

- `peppy_screensaver_manifest` — returns the plugin version, an `api` / `min_remote_api` contract, a `capabilities` list, and the exact set of handler (`.py`) and font files the plugin runs, each with a `sha256` and size. The list is generated live from disk, so it can never drift from what actually ships.
- `peppy_screensaver_file` — returns a single manifest-listed handler or font as base64 (with its `sha256`). Strictly whitelisted by filename (no path traversal): `POST { endpoint: 'peppy_screensaver_file', data: { kind: 'handler'|'font', name } }`.

Capability `type_display_mode` means the server supports format/type display modes (`icon` / `text` / `both`) via shared helper `volumio_typeformat.py` (synced with other `volumio_*.py` handlers). Skin `playinfo.type.mode` and the host Display setting apply on the remote the same way as on Volumio.

Example:

```bash
curl -s -X POST 'http://<server_ip>:3000/api/v1/pluginEndpoint' \
  -H 'Content-Type: application/json' \
  -d '{"endpoint":"peppy_screensaver_manifest"}'
```

The remote client uses this on connect: it fetches the manifest, diffs by `sha256`, and pulls only changed handler/font files from the server (atomic, integrity-checked), then keeps going with the bundled files if the server is older and has no manifest. This makes the client **self-healing and branchless** - it always runs the same handler code as the server it connects to, so adding a handler module to the plugin never requires an installer change. The version footlock still gates gross incompatibility (different `major.minor.patch`); the sync corrects same-version handler drift.

## Troubleshooting

**No servers found**
- Ensure Remote Display Server is enabled on the Volumio plugin.
- Check network connectivity: `ping volumio.local` (Linux) or `ping volumio.local` / `ping <volumio_ip>` (Windows).
- Try manual server: `~/peppy_remote/peppy_remote --server <ip_address>` (Linux) or `.\peppy_remote.cmd --server <ip_address>` (Windows).

**SMB mount fails (templates) – Linux**
- Ensure Volumio SMB is enabled and accessible: `smbclient -L //volumio.local -N`.
- Install `cifs-utils` if needed. Check sudoers entry for mount: `cat /etc/sudoers.d/peppy_remote`.

**Templates not loading – Windows**
- On Windows the client uses **UNC paths** (no SMB mount). Ensure Volumio SMB is enabled and reachable: in File Explorer try `\\volumio\Internal Storage` or `\\<volumio_ip>\Internal Storage`.
- If UNC fails, use the config wizard and choose **local** templates; copy `Internal Storage\peppy_screensaver\templates` (and `templates_spectrum`) from the server to a folder on your PC and point the wizard there.
- Check Windows Firewall allows SMB (File and Printer Sharing) for the relevant network.

**Install fails with a 404 / "file not found"**
- This means the chosen **branch** doesn't contain a file - almost always a branch mix-up. Two things must use the same branch: the installer you download **and** the branch flag.
- Use `-b`/`--both` so *both* repos (peppy_remote + peppy_screensaver) use one branch; setting only `--screensaver-branch` (or `-ScreensaverBranch`) leaves the remote files on the wrong branch.
- Experimental build:
  - Linux: `curl -sSL https://raw.githubusercontent.com/foonerd/peppy_remote/experimental/install.sh | bash -s -- -b experimental`
  - Windows: `irm https://raw.githubusercontent.com/foonerd/peppy_remote/experimental/install.ps1 -OutFile install.ps1` then `powershell -ExecutionPolicy Bypass -File install.ps1 -b experimental`

**Config fetch fails**
- Test API: `curl "http://<server_ip>:3000/api/v1/pluginEndpoint?endpoint=peppy_screensaver&method=getRemoteConfig"`.
- Ensure the plugin is installed and running on Volumio.

**Client exits after “waiting for server” / version mismatch**
- Match **peppy_remote** to the **PeppyMeter Screensaver** version on Volumio; update either side so semver matches.
- Ensure Volumio is fully up and port **3000** is reachable from the client (firewall, wrong IP, Wi‑Fi isolation).
- Increase wait: `peppy_remote --server-wait-timeout 180` (or higher if the device is slow to boot).
- Emergency only: `--skip-version-check` (unsupported if versions differ).
- If the server plugin is too old to advertise a version in HTTP, update PeppyMeter Screensaver on Volumio.

**No audio levels**
- Verify server is broadcasting: `nc -ul 5580` on client (replace 5580 with your Level Port).
- Ensure music is playing on Volumio. Check firewall allows UDP on Level Port and Discovery Port.
- On Windows, allow the client (or Python) for Private networks if discovery/levels fail.

**Display issues ("windows not available") – Linux**
- Run on a system with X11/Wayland (desktop). Set `DISPLAY=:0` if needed.
- Use `--windowed` for a normal movable window.

**Windows – Dependencies not found after winget install**
- Close PowerShell, open a **new** PowerShell, then run the install script again so the updated PATH (Python/Git) is visible.
- If winget is missing, install [App Installer](https://apps.microsoft.com/store/detail/app-installer/9NBLGGH4NNS1) from Microsoft Store, or install Python and Git manually from [python.org](https://www.python.org/downloads/) and [git-scm.com](https://git-scm.com/download/win).

**Windows – Script won’t run (execution policy)**
- Run: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
- Or download `install.ps1` and run: `powershell -ExecutionPolicy Bypass -File install.ps1`

For more detail, configuration options, and client settings, see the [peppy_remote repository](https://github.com/foonerd/peppy_remote).
