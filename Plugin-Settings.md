# Plugin Settings

Settings are accessed via: Settings > Plugins > PeppyMeter Screensaver > Settings

## Global Settings

| Setting | Description |
|---------|-------------|
| ALSA Device | Audio input source for visualization |
| DSP | Enable DSP processing |
| Use Spotify | Include Spotify playback |
| Use USB DAC | Include USB DAC playback |
| Use Airplay | Include Airplay playback |
| Timeout | Idle timeout (seconds) before screensaver activates |
| Meter | Select active meter skin |
| Meter Position | Window position: centered or manual coordinates |
| Position X/Y | Manual position coordinates (when not centered) |
| Start/Stop Animation | Enable fade animation on start/stop |
| Smooth Buffer | Audio smoothing buffer size |
| Needle Cache | Cache rotated needle images (reduces CPU, uses more RAM) |

## Playback Behavior

Controls display persistence during pause and track changes.

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| Keep display active | Disabled/15s/30s/1min/2min/5min | 30s | Delay before display turns off after pause/stop |
| Time display during persist | Freeze/Countdown | Freeze | What to show in time area when paused |

### Keep Display Active

Prevents screen flicker during track changes by keeping the display running briefly after playback stops. Volumio sends a stop-play sequence on next/prev, which would otherwise cause visible restart.

- **Disabled**: Display stops immediately on pause/stop
- **15s-5min**: Display remains active for selected duration

### Time Display Modes

- **Freeze**: Shows track time at moment of pause (default)
- **Countdown**: Shows time until display turns off (orange color)

## Performance Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Frame Rate | 10-60 | 30 | Display refresh rate (FPS) |
| Update Interval | 1-10 | 2 | Spectrum/needle updates per N frames |
| Debug Logging | Off/Basic/Verbose/Trace | Off | Enable logging to /tmp/peppy_debug.log |

### Frame Rate Guidelines

- **30 FPS**: Smooth animation, moderate CPU (recommended)
- **20 FPS**: Reduced CPU, slight animation stutter
- **15 FPS**: Low CPU, noticeable stutter

### Update Interval

Higher values reduce CPU but make needle/spectrum response less smooth:
- **1**: Update every frame (smoothest, highest CPU)
- **2**: Update every 2nd frame (balanced)
- **4**: Update every 4th frame (lowest CPU)

## Scrolling Settings

| Setting | Description |
|---------|-------------|
| Scrolling Mode | Use skin value / System default (40) / Custom |
| Artist Scrolling Speed | Custom speed for artist text (5-200 pixels/sec) |
| Title Scrolling Speed | Custom speed for title text (5-200 pixels/sec) |
| Album Scrolling Speed | Custom speed for album text (5-200 pixels/sec) |

### Scrolling Modes

- **Use skin value**: Reads speed from skin meters.txt, falls back to 40
- **System default**: Always uses 40 pixels/second
- **Custom**: Uses individual speed values specified

## Animation Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Transition Effect | None/Fade | Fade | Visual transition type |
| Transition Duration | 0.1-5.0 | 0.5 | Fade duration in seconds |
| Transition Color | Black/White | Black | Fade overlay color |
| Transition Opacity | 0-100 | 100 | Fade overlay opacity percentage |

## Rotation Settings

Controls album art, vinyl, and cassette reel rotation.

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Rotation Quality | Low/Medium/High/Custom | Medium | Rotation smoothness vs CPU usage |
| Rotation FPS | 4-30 | 8 | Custom rotation update rate |
| Vinyl Rotation Speed | 0.1-5.0 | 1.0 | Album art/vinyl rotation multiplier |
| Left Spool Speed | 0.1-5.0 | 1.0 | Left cassette reel multiplier |
| Right Spool Speed | 0.1-5.0 | 1.0 | Right cassette reel multiplier |
| Reel Rotation Direction | CCW/CW | CCW | Cassette reel rotation direction |

### Rotation Quality Presets

| Quality | FPS | Step | CPU Impact |
|---------|-----|------|------------|
| Low | 6 | 6 | Lowest |
| Medium | 8 | 6 | Balanced |
| High | 15 | 3 | Higher |
| Custom | User | 3 | Variable |

## Recommended Settings by Device

### Pi 5

- Frame Rate: 30
- Update Interval: 2
- Rotation Quality: High

### Pi 4

- Frame Rate: 30
- Update Interval: 2
- Rotation Quality: Medium

### Pi 3B

- Frame Rate: 20
- Update Interval: 3
- Rotation Quality: Low
- Use 800x480 skins only
