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

### High CPU Usage

**Symptoms:** System sluggish, CPU > 80%

**Solutions:**

1. Reduce frame rate to 20 FPS
2. Increase update interval to 3-4
3. Use lower resolution skin (800x480)
4. Disable spectrum if not needed
5. Disable album art rotation

**Expected CPU by device:**

| Device | Normal CPU |
|--------|------------|
| Pi 5 | 15-25% |
| Pi 4 | 20-35% |
| Pi 3B | 30-45% |
| x64 | 1-3% |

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

**Symptoms:** Long text truncated, no scroll

**Causes:**
- maxwidth not set
- Scrolling speed = 0
- Scrolling mode wrong

**Check:**
```ini
playinfo.title.maxwidth = 300
playinfo.scrolling.speed = 40
```

### Wrong Display Position

**Symptoms:** Meter window offset or partial

**Solutions:**
- Set Meter Position to "Centered"
- Adjust Position X/Y manually
- Check display resolution matches skin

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
4. Debug log output
5. Steps to reproduce
6. Expected vs actual behavior

Submit issues at: https://github.com/foonerd/peppy_screensaver/issues
