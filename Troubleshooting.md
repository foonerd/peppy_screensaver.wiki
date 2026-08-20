# Troubleshooting

Common issues and solutions for PeppyMeter Screensaver.

## Debug Logging

Enable debug logging to diagnose issues:

1. Settings > Plugins > PeppyMeter Screensaver > Settings
2. Debug Settings > Debug Level
3. Select level: Basic, Verbose, or Trace
4. If Trace selected, enable specific component switches
5. Apply settings and reproduce the issue
6. Check `/tmp/peppy_debug.log`

### Log Levels

| Level | Description |
|-------|-------------|
| Off | No logging (production use) |
| Basic | Essential events and errors |
| Verbose | Detailed diagnostic information |
| Trace | Component-specific per-frame logging |

For comprehensive debug documentation including all 20 trace switches, scenario guides, and overlap zone diagrams, see **[[Debug-and-Logging]]**.

**Important:** Disable after troubleshooting - log file uses RAM disk space.

### Viewing Logs

```bash
# Live tail
tail -f /tmp/peppy_debug.log

# Full log
cat /tmp/peppy_debug.log

# Search for errors
grep -i error /tmp/peppy_debug.log
```

## Configuration Diagnostic

Dump current meter configuration:

```bash
cd /data/plugins/user_interface/peppy_screensaver/screensaver
python3 diagnose_config.py
```

Shows:
- Current meter name and settings
- Background image paths
- Meter folder contents
- Available files

## Common Issues

### Plugin Won't Start

**Symptoms:** Screensaver never activates, no display

**Check:**
```bash
journalctl -u volumio -f | grep -i peppy
```

**Solutions:**
- Verify plugin is enabled in settings
- Check timeout value isn't too high
- Restart Volumio service
- Manual test: `./run_peppymeter.sh`

### Screensaver dies / OOM with fanart

**Symptoms:** Peppy Screensaver freezes, exits, or Volumio becomes unresponsive while artist fanart is enabled — especially on Raspberry Pi or other low-RAM devices.

**Likely cause:** **Unlimited fanart images per artist** is On in Themes & Artwork. Without the default 30-image cap, large artist folders can exhaust RAM/CPU.

**Fix:**
1. Turn **Unlimited fanart images per artist** **Off** and Apply.
2. Use **Clear fanart cache** in the same section (or rely on the automatic clear when toggling the switch).
3. Restart the screensaver / Volumio if the device is still struggling.

Leave the unlimited switch Off unless you accept the crash risk on your hardware.

### Black Screen

**Symptoms:** Screen goes black, nothing displays

**Causes:**
- Missing background image
- Wrong meter folder path
- Display output misconfiguration

**Debug:**
- Enable verbose logging
- Check for "File not found" errors
- Verify bgr.filename exists in meter folder

### Missing Libraries

**Symptoms:** SDL2 or library errors on startup

**Solution:**
```bash
sudo apt-get install -y libsdl2-ttf-2.0-0 libsdl2-image-2.0-0 libsdl2-mixer-2.0-0 libfftw3-double3
```

### Permission Errors

**Symptoms:** Cannot uninstall, file access errors

**Solution:**
```bash
sudo chown -R volumio:volumio /data/plugins/user_interface/peppy_screensaver
```

### No Audio Visualization

**Symptoms:** Meters display but don't move

**Causes:**
- Wrong ALSA device selected
- Audio source not configured
- ALSA meter not receiving data

**Debug:**
- Check ALSA device in plugin settings
- Verify audio is playing
- Check peppyalsa process is running

### Server Only mode shows no local display

**Symptoms:** Plugin is enabled with remote server active, but nothing is drawn on the Volumio screen.

**Expected behavior:** When **Remote Display > Server Mode = Server Only**, the plugin runs headless and intentionally skips local window/render processing. It still streams discovery/level/spectrum data to remote clients.

**If you want local rendering:** Change mode to **Server + Local** in plugin settings.

### Remote client: version mismatch or client exits before meter

**Symptoms:** peppy_remote shows a message about the server plugin being too old, version mismatch, or “server not reachable,” then exits; or it sits on “waiting for server” until timeout.

**Checks:**
- Use the same **release** for **peppy_remote** and **PeppyMeter Screensaver** (e.g. both 3.3.x). Run `peppy_remote --version` on the client and compare to the plugin version on Volumio.
- From the client, confirm Volumio HTTP: `curl "http://<volumio_ip>:3000/api/v1/pluginEndpoint?endpoint=peppy_screensaver&method=getRemoteConfig"` (adjust IP/hostname). The client needs this during startup—not only UDP discovery.
- If Volumio is slow to boot, increase **`--server-wait-timeout`** on the client (default 120 seconds).
- On the server, **Verbose** debug can log **`client_version`** when remotes connect; use that to confirm what the client reports.
- Avoid **`--skip-version-check`** except short tests; mismatched releases can misbehave.

### High CPU Usage

**Symptoms:** System sluggish, CPU higher than expected

**Solutions:**

1. Reduce frame rate to 20 FPS (or 15 FPS for spectrum)
2. Increase update interval to 3-4
3. Increase meter timing delay to 15-20ms
4. Use lower resolution skin (800x480)
5. Disable spectrum if not needed
6. Disable album art rotation
7. Use basic templates instead of turntable/cassette

**Expected CPU by device and template type:**

| Device | VU Meters (30fps) | Spectrum (30fps) | Spectrum (15fps) |
|--------|-------------------|------------------|------------------|
| Pi 5 | 15-25% | 75-80% | 45-50% |
| Pi 4 | 20-35% | 80-90% | 50-60% |
| Pi 3B | 35-50% | Not recommended | 60-70% |
| x64 | 1-3% | 5-10% | 3-5% |

**Note:** Spectrum templates render ~57 animated bars per frame vs 2 meter needles, so CPU usage is significantly higher. Use 15-20 fps for spectrum templates.

### Thermal Throttling

**Symptoms:** Performance degrades over time

**Solutions:**
- Add heatsink/cooling to Pi
- Reduce frame rate
- Use lighter skins
- Check ambient temperature

### Album Art Not Showing

**Symptoms:** Album art area blank or wrong

**Causes:**
- albumart.pos/dimension not set
- Network timeout fetching art
- Wrong Volumio URL

**Debug:**
- Check albumart.* parameters in meters.txt
- Verify album art URL in Volumio works
- Check network connectivity

### Rotation Not Working

**Symptoms:** Vinyl/reels/album art static

**Causes:**
- rotation speed = 0
- rotation = False
- Missing center point

**Check meters.txt:**
```ini
albumart.rotation = True
albumart.rotation.speed = 1.5
vinyl.center = 300,250
```

### Tonearm Issues

**Symptoms:** Arm doesn't move, wrong position

**Causes:**
- Angle values incorrect
- Pivot point wrong
- Duration too short

**Debug:**
- Check angle.rest, angle.start, angle.end values
- Verify pivot.screen and pivot.image coordinates
- Increase drop.duration for visibility

### Text Not Scrolling

**Symptoms:** Long text truncated, or no scrolling.

**Causes:**
- `maxwidth` not set (or box width too small)
- Scrolling speed = 0
- Scrolling mode wrong (e.g. "Use skin value" but no speed in meters.txt)

**Check (artist/title/album):**
```ini
playinfo.title.maxwidth = 300
playinfo.scrolling.speed = 40
```

**Ticker not showing:** Ensure `playinfo.ticker = True` and `playinfo.ticker.pos = x,y,style` are set in your meter section in meters.txt. Ticker width is always capped to the visible screen; see the [meters.txt reference](meters.txt-Reference) for all ticker options.

### Wrong Display Position

**Symptoms:** Meter window offset or partial

**Solutions:**
- Set Meter Position to "Centered"
- Adjust Position X/Y manually
- Check display resolution matches skin

## Spotify Connect and Soloist

Stock Spotify Connect (`spop`) and Soloist Connect cannot be metered at the same time. Enable one plugin in Volumio.

- **Stock Spotify:** Use Spotify integration (and USB DAC if needed). Apply rewrites librespot YAML.
- **Soloist, modular ALSA:** Meters already run on `pcm.volumio`. Soloist stays on `plug:volumio`.
- **Soloist, DSD native:** Enable Soloist integration and Apply. Peppy names `pcm.spotify` as the 4-channel meter and asks Soloist to play `plug:spotify`. `pcm.Peppyalsa` stays empty so DSD remains bit-perfect.

If both plugins are started, Peppy shows a conflict warning and leaves the Spotify ALSA path empty.

## x64 Spotify Configuration

On x64 systems, Spotify playback with PeppyMeter requires a reduced audio buffer time. Without this change, playback may fail on pause/resume.

**Symptoms:**
- Spotify plays initially but fails after pause/resume
- Log shows: `ALSA error at snd_pcm_hw_params_set_buffer_time_near: Invalid argument`

**Solution:**

1. Go to Plugins > Installed Plugins
2. Click Settings on the Spotify plugin
3. Change **Audio Buffer Time** from 500000 to **100000**
4. Click Save

This issue does not affect Raspberry Pi systems.

## Manual Testing

Test peppymeter directly:

```bash
cd /data/plugins/user_interface/peppy_screensaver
./run_peppymeter.sh
```

Press Ctrl+C to exit.

## Reset to Defaults

If configuration is corrupted:

1. Uninstall plugin via Volumio UI
2. Remove data directory:
   ```bash
   rm -rf /data/plugins/user_interface/peppy_screensaver
   rm -rf /data/INTERNAL/peppy_screensaver
   ```
3. Reinstall plugin

## Reporting Issues

When reporting issues, include:

1. Volumio version
2. Device (Pi model or x64)
3. Skin name and resolution
4. Template type (basic, turntable, cassette, spectrum)
5. Debug log output
6. Steps to reproduce
7. Expected vs actual behavior

Submit issues at: https://github.com/foonerd/peppy_screensaver/issues
