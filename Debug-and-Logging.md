# Debug and Logging Guide

The PeppyMeter debug logging system provides multi-level logging with component-specific trace switches for targeted debugging.

## Log File Location

All debug output is written to:
```
/tmp/peppy_debug.log
```

The log file is cleared on each screensaver start. To view in real-time:
```bash
tail -f /tmp/peppy_debug.log
```

## Debug Levels

Configure via **Plugin Settings > Debug Settings > Debug Level**

![Debug Level Hierarchy](images/debug-levels.png)

| Level | Description |
|-------|-------------|
| **Off** | No logging (production) |
| **Basic** | Startup, errors, key state changes |
| **Verbose** | Basic + configuration parsing, asset loading |
| **Trace** | Verbose + per-frame component details (requires switches) |

## Trace Switches

When **Trace** level is selected, component switches appear. Each controls detailed logging for a specific subsystem. The number of switches varies based on enabled features (e.g., Remote Display adds 2 extra switches).

![Trace Switch Quick Reference](images/trace-scenarios.png)

### Visual Elements (8 switches)

| Switch | Log Prefix | Details Logged |
|--------|------------|----------------|
| Meters/Needles | `[Meters]` | Audio levels, needle angles, render decisions |
| Spectrum | `[Spectrum]` | FFT updates, bar heights, throttling |
| Vinyl rotation | `[Vinyl]` | Rotation angle, FPS gating, backing ops |
| Reel left | `[ReelLeft]` | Spool angle, render decisions |
| Reel right | `[ReelRight]` | Spool angle, render decisions |
| Tonearm | `[Tonearm]` | State machine, angles, RESTORE/CAPTURE |
| Album art | `[AlbumArt]` | URL changes, rotation, cache hits |
| Text scrolling (and ticker) | `[Scrolling]` | Offset, backing ops, STATIC/SCROLL mode, loop wrap for ticker |

### Indicators (6 switches)

| Switch | Log Prefix | Details Logged |
|--------|------------|----------------|
| Volume indicator | `[Volume]` | Level changes, bar rendering |
| Mute indicator | `[Mute]` | 3-state logic (off/muted/vol=0) |
| Shuffle indicator | `[Shuffle]` | State changes, infinity mode |
| Repeat indicator | `[Repeat]` | State (off/all/single) |
| Playstate indicator | `[Playstate]` | Play/pause/stop transitions |
| Progress bar | `[Progress]` | Percentage, seek input |

### System (6 switches)

| Switch | Log Prefix | Details Logged |
|--------|------------|----------------|
| Metadata (pushState) | `[pushState]` | Every Volumio state event |
| Seek interpolation | `[Seek]` | Raw vs interpolated seek |
| Time remaining | `[Time]` | Calculations, display updates |
| Initialization | `[overlay_init]` | Meter init, backing captures |
| Fade transitions | `[Fade]` | Timing, lock states |
| Frame timing | `[Frame]` | Render loop, status changes |

### Remote Display (2 switches)

| Switch | Log Prefix | Details Logged |
|--------|------------|----------------|
| Remote server | `[REMOTE:*]` | Client connections, registrations, timeouts, unknown traffic |
| Remote packets | `[REMOTE:*]` | Per-packet details, hex data (high volume) |

**Note:** Remote switches only apply when Remote Display Server is enabled.

## Scenario Guide

| Problem | Enable These Switches |
|---------|----------------------|
| Tonearm not moving | Tonearm, Metadata |
| Text garbled/artifacts | Tonearm, Scrolling |
| Album art not showing | Album art, Metadata |
| Album art not rotating | Album art, Vinyl |
| Vinyl not spinning | Vinyl, Metadata |
| Reels not moving | Reel left, Reel right |
| Indicators wrong | (specific indicator) |
| Seek position wrong | Seek, Metadata, Time |
| High CPU usage | Frame |
| Slow startup | Initialization |
| Track change issues | Metadata, Tonearm, Fade |
| Spotify / Soloist problems | Metadata, Seek |
| Remote client not connecting | Remote server |
| Unknown network traffic | Remote server |
| Remote data inspection | Remote packets |

## Element Overlap Reference

Understanding screen regions helps diagnose visual artifacts.

![Screen Layout - Overlap Zones](images/overlap-zones.png)

### Overlap Zone

The overlap zone (x=907-924) is where tonearm backing and scroller areas intersect:

| Tonearm Angle | Right Edge | Status |
|---------------|------------|--------|
| 0 deg | x=846 | Safe |
| -26 deg | x=910 | Overlap begins |
| -33 deg | x=924 | Maximum overlap |

**Solution:** Exclusion zones prevent tonearm from restoring stale content in scroller areas.

### Scroller Positions

| Field | Y Position | Height |
|-------|------------|--------|
| Artist | 537 | 33 |
| Album | 580 | 33 |
| Title | 627 | 30 |

## Log Message Patterns

| Pattern | Meaning |
|---------|---------|
| `DECISION:` | Render decision (will/won't draw) |
| `INPUT:` | State received for processing |
| `OUTPUT:` | Result of render operation |
| `CAPTURE:` | Backing captured for restore |
| `RESTORE:` | Backing restored before draw |
| `UPDATE:` | Content/state updated |
| `CHANGE:` | State transition detected |

### Tonearm State Machine

```
REST -> DROP -> TRACKING -> LIFT -> REST
         \                    /
          \-- (track change) --/
```

Log patterns:
```
[Tonearm] REST->DROP: progress=X%, target=Y
[Tonearm] DROP->TRACKING: progress=X%, sync_angle=Y
[Tonearm] TRACKING->LIFT: early lift / playback stopped
[Tonearm] LIFT->REST: not playing
[Tonearm] LIFT->DROP: pending target=X (quick track change)
```

## Performance Notes

### Trace Impact

| Impact | Switches |
|--------|----------|
| Minimal | Metadata, Initialization, Fade |
| Low | Indicators, Time, Seek |
| Moderate | Scrolling, Tonearm, Album art |
| Higher | Meters, Spectrum, Vinyl, Reels |
| Highest | Frame (every render cycle) |

### Recommendations

1. **Production:** Keep debug level at **Off**
2. **Quick check:** Use **Basic** level only
3. **Configuration issues:** Use **Verbose** without trace
4. **Deep debugging:** Use **Trace** with minimal switches enabled
5. **Never enable all trace switches** - log file grows rapidly

### Log File Size

With all traces enabled at 30 FPS:
- ~50-100 lines per second
- ~3-6 MB per minute
- Can fill `/tmp` partition on resource-constrained systems
