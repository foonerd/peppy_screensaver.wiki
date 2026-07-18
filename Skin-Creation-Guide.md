# Skin Creation Guide

This guide covers creating custom PeppyMeter skins for Volumio.

## File Structure

Each skin resides in its own folder under the templates directory:

```
templates/
  1280x720_MySkin/
    meters.txt          # Configuration file (required)
    background_bgr.png  # Background image
    background_fgr.png  # Foreground overlay
    needle.png          # VU meter needle
    vinyl.png           # Vinyl disc (optional)
    tonearm.png         # Tonearm (optional)
    reel_left.png       # Left reel (optional)
    reel_right.png      # Right reel (optional)
    preview.png         # Preview image for UI
```

## Naming Convention

Folder names should follow the pattern:
```
{resolution}_{name}
```

Examples:
- `1280x720_MyTurntable`
- `800x480_SimpleMeter`
- `1920x1080_CassetteDeck`

## Preview images (theme gallery)

The plugin **Browse themes** gallery shows one thumbnail per theme folder. You can supply previews in two ways:

### Tier 1 — folder preview (recommended)

Place one of these files in the theme folder root:

| File | Notes |
|------|-------|
| `preview.png` | Preferred |
| `preview.jpg` / `preview.jpeg` | Alternative |
| `art.png` / `art.jpg` | Legacy/alternate name |

When any folder preview exists, it is used for the gallery tile and **meters.txt keys are not consulted** for that theme.

### Tier 1 fallback — meters.txt keys

If no folder preview file exists, the gallery scans all `[section]` blocks in `meters.txt` and uses the **first valid file** found, in this key order:

1. `meter.preview` — dedicated gallery thumbnail (optional; **not drawn at runtime**)
2. `screen.bgr` — full-screen background
3. `bgr.filename` — meter background

Example per-section preview (used when no `preview.png` exists):

```ini
[VinylDeck]
meter.preview = vinyl_gallery.png
screen.bgr = background.png
```

### Debugging gallery resolution

Set **Debug level** to Basic, Verbose, or Trace in plugin settings, open **Browse themes**, then check the Volumio log for lines prefixed with `peppy_screensaver: GALLERY:` — they show which file and source key were chosen for each theme.

## Image Requirements

### General

- Format: PNG with transparency (32-bit RGBA)
- Resolution: Match your target screen size
- Color depth: 24-bit or 32-bit

### Background (bgr.filename)

- Full skin background
- Opaque areas where meters display
- Transparent areas not recommended (use fgr for overlays)

### Foreground (fgr.filename)

- Overlay elements drawn LAST (topmost layer)
- Use transparency for see-through areas
- Good for bezels, frames, glass effects

### Needle (indicator.filename)

- VU meter needle/indicator
- Transparent background
- Pivot point typically at bottom center or specified location
- Oriented for 0-degree position

### Vinyl Disc

- Transparent background
- Circular vinyl record image
- Center should align with rotation center

### Tonearm

- Transparent background
- Include headshell and cartridge
- Pivot point defined in config

### Cassette Reels

- Transparent background
- Hub and spokes visible
- Center hub should align with rotation center

## Coordinate System

- Origin (0,0) is TOP-LEFT corner
- X increases rightward
- Y increases downward
- Angles: 0 = RIGHT, negative = clockwise

```
(0,0) -------- X+ -------->
  |
  |
  Y+
  |
  |
  v
```

## Z-Order (Render Layers)

Bottom to top:

1. **Background** (bgr.filename)
2. *Decorative art (background z-order)* — folder image / artist fanart when set to `zorder = background`
3. **Meters/Spectrum** - VU needles and spectrum bars
4. **Reels** - Cassette reels
5. **Vinyl** - Turntable disc
6. **Album Art** - Cover image
7. **Tonearm** - Turntable arm
8. **Text/Metadata** - Track info, time
9. *Decorative art (overlay z-order)* — folder image / artist fanart when set to `zorder = overlay`
10. **Foreground** (fgr.filename)

Design your images knowing this layer order.

The optional **folder image** and **artist fanart** layers can sit either before the
meters (`zorder = background`, like album art) or above the dynamic content but below
the foreground mask (`zorder = overlay`). See the meters.txt reference for both:
[Folder Image Layer](meters.txt-Reference#folder-image-layer-decorative-art-from-the-track-folder)
and [Artist Fanart Slideshow](meters.txt-Reference#artist-fanart-slideshow-artist-photos--backgrounds).

## Skin Type Detection

The plugin automatically detects your skin type based on the elements you configure. This determines which rendering handler processes your skin.

### Detection Rules

| Skin Type | Detection Criteria | Handler |
|-----------|-------------------|---------|
| **Cassette** | Has `reel.left.center` OR `reel.right.center`, WITHOUT tonearm or vinyl | CassetteHandler |
| **Turntable** | Has `vinyl.center` OR `tonearm.*` OR `albumart.rotation = True` | TurntableHandler |
| **Basic** | Everything else (meters only, static album art) | BasicHandler |

### What This Means for Template Authors

Your element choices affect performance and behavior:

**Basic skins** (lowest CPU):
- No backing buffer management needed
- Simplest render path
- Best for: simple VU meters with static album art

**Turntable skins** (medium CPU):
- Pre-computed rotation frames
- FPS-gated vinyl/album art updates
- Tonearm state machine (REST/DROP/TRACKING/LIFT)
- Best for: vinyl turntable aesthetics

**Cassette skins** (medium-high CPU):
- Dual reel rotation with independent speeds
- Force-redraw logic for text in reel overlap zones
- Best for: tape deck aesthetics

### Avoiding Unintended Handler Selection

If you only want static album art but accidentally set `albumart.rotation = True`, your skin becomes a turntable skin with higher CPU usage.

To keep a skin as Basic type:
- Do NOT set `albumart.rotation = True`
- Do NOT configure `vinyl.*` parameters
- Do NOT configure `tonearm.*` parameters
- Do NOT configure `reel.*.center` parameters

## Creating a Basic VU Meter Skin

### Step 1: Design Background

Create `background_bgr.png` with:
- VU meter scales/faces
- Decorative elements
- Album art placeholder area (if desired)

### Step 2: Create Needle

Create `needle.png`:
- Needle pointing at 0-degree reference
- Transparent background
- Note pivot point location

### Step 3: Configure meters.txt

```ini
[My VU Meter]
meter.type = circular
channels = 2
ui.refresh.period = 0.033
bgr.filename = background_bgr.png
fgr.filename = 
indicator.filename = needle.png
steps.per.degree = 2
start.angle = 45
stop.angle = -45
distance = 100
left.origin.x = 200
left.origin.y = 300
right.origin.x = 600
right.origin.y = 300
meter.x = 0
meter.y = 0
```

### Step 4: Add Extended Features

```ini
config.extend = True

# Album art
albumart.pos = 50,50
albumart.dimension = 200,200

# Track info
playinfo.title.pos = 300,50,bold
playinfo.artist.pos = 300,80,regular
font.color = 255,255,255
```

**Font style:** the optional third value on a `*.pos` field selects the font: `light`, `regular`, `bold`, or `italic`. `italic` uses the dedicated italic face (real italics for Latin/Cyrillic/Greek, upright for scripts that have no italic, and a regular-font fallback if no italic face is installed). Example: `playinfo.artist.pos = 300,80,italic`. Each style takes its size from its bucket (`font.size.light` / `regular` / `bold` / `italic`); `font.size.italic` defaults to `font.size.regular`. This is how you size an italic ticker, e.g. `playinfo.ticker.pos = 100,400,italic` + `font.size.italic = 28`. (`font.italic` is the font **file**, not a size.)

**Optional decorative art layers:** a skin can also show images from the playing
track's folder (`folderlayer.*`, or several at once via `folderlayer.1.*` …
`folderlayer.5.*` - e.g. back cover in one place and band logo in another) or an
artist fanart slideshow (`fanart.*`). All support `background` / `overlay` z-order;
folder layers also accept `.border` (px) like `albumart.border`. See
[Folder Image Layer](meters.txt-Reference#folder-image-layer-decorative-art-from-the-track-folder)
and [Artist Fanart Slideshow](meters.txt-Reference#artist-fanart-slideshow-artist-photos--backgrounds)
in the meters.txt reference. (The fanart slideshow also needs the listener to enable
it in the plugin's Themes & Artwork settings.)

**Custom format (type) icons:** put `{fmt}.png` or `{fmt}.svg` under
`<meter_folder>/format-icons/` (e.g. `flac.png`, `wav.png`). PNG keeps authored
colours; SVG is tinted with `playinfo.type.color`. Optional skin keys:
`playinfo.type.mode` (`icon` / `text` / `both`), `playinfo.type.fontsize`,
and `playinfo.type.align` (`left` / `center` / `right`; default `center`).
For `mode = text` you only need `playinfo.type.pos` (and optional
`fontsize` / `color`); omit `playinfo.type.dimension` unless you want a
fixed box. With a real box, text is clipped to that box and aligned with
`playinfo.type.align` (it does not inherit `playinfo.align`). For `icon` or
`both`, `dimension` is required; align applies inside that box (icons
included; `both` fills the box so align is a no-op). See meters.txt-Reference
(Sample Rate and Format).

## Creating a Turntable Skin

### Required Elements

1. Background with platter area
2. Vinyl disc image
3. Album art (as record label)
4. Tonearm image
5. Foreground overlay (optional)

### Configuration

```ini
[My Turntable]
meter.type = circular
config.extend = True
bgr.filename = turntable_bgr.png
fgr.filename = turntable_fgr.png

# Vinyl configuration
vinyl.filename = vinyl_disc.png
vinyl.pos = 100,50
vinyl.center = 300,250
vinyl.direction = cw

# Album art as label
albumart.pos = 200,150
albumart.dimension = 200,200
albumart.rotation = True
albumart.rotation.speed = 1.5

# Tonearm
tonearm.filename = tonearm.png
tonearm.pivot.screen = 550,100
tonearm.pivot.image = 40,30
tonearm.angle.rest = -70
tonearm.angle.start = -45
tonearm.angle.end = -15
```

## Creating a Cassette Skin

### Required Elements

1. Background with cassette body
2. Left and right reel images
3. VU meters or level indicators

### Configuration

```ini
[My Cassette]
meter.type = linear
config.extend = True
bgr.filename = cassette_bgr.png

# Reels (theme only)
reel.left.filename = reel.png
reel.left.pos = 100,150
reel.left.center = 150,200
reel.right.filename = reel.png
reel.right.pos = 300,150
reel.right.center = 350,200
reel.rotation.speed = 2.0
reel.direction = ccw

# Optional: album-folder cdart on a reel (vinyl-like comma syntax)
# reel.left.filename = cdart.png,reel.png
```

Text alignment: `playinfo.align = left|center|right` (legacy `playinfo.center = True` still works for center). Progress image sliders support `progress.fill.*` including `progress.fill.radius` (same as volume fill).

## Adding Playback Indicators

Indicators display playback control states (volume, mute, shuffle, repeat, play/pause, progress).

### LED Indicators

Simple colored shapes with optional glow:

```ini
# Mute indicator - red when muted, gray when unmuted
mute.pos = 50,680
mute.led = 16,16
mute.led.shape = circle
mute.led.color = 255,0,0,64,64,64
mute.led.glow = 6
mute.led.glow.intensity = 0.6
```

### Icon Indicators

PNG images per state:

```ini
# Play/Pause/Stop with custom icons
playstate.pos = 50,640
playstate.icon = stop.png,pause.png,play.png
playstate.icon.glow = 4
```

### Volume Display

Multiple styles available:

```ini
# Numeric
volume.pos = 100,50
volume.style = numeric
volume.color = 255,255,255

# Image-based fader
volume.pos = 580,150
volume.dim = 50,350
volume.style = slider
volume.slider.tip = fader_tip.png
volume.slider.orientation = vertical
volume.slider.travel = 20,310
```

### Progress Indicator

Multiple styles available (same as volume):

```ini
# Horizontal bar (default)
progress.pos = 50,700
progress.dim = 400,4
progress.color = 0,200,255
progress.bg.color = 40,40,40

# Vertical bar
progress.pos = 40,200
progress.dim = 8,400
progress.slider.orientation = vertical
progress.color = 0,200,255
progress.bg.color = 40,40,40

# Arc gauge
progress.pos = 600,50
progress.dim = 80,80
progress.style = arc
progress.arc.width = 6
progress.arc.angle.start = 180
progress.arc.angle.end = 0
progress.color = 0,255,100
progress.bg.color = 40,40,40

# Image-based slider
progress.pos = 100,680
progress.dim = 500,20
progress.style = slider
progress.slider.tip = progress_tip.png
progress.slider.orientation = horizontal
progress.slider.travel = 0,470
```

See [[meters.txt-Reference]] for complete indicator parameter documentation.

**Infinity (∞):** Volumio cycles infinity on the **repeat** control, not shuffle. Put a 4th file on `repeat.icon` (off, all, single, infinity). Leave `shuffle.icon` as two files (off, on). If you put infinity as a 3rd shuffle icon instead, Peppy still shows All/Single on repeat while ∞ appears on shuffle - that looks like a layer bug but is skin config. Full examples: [[meters.txt-Reference#infinity-where-it-belongs-read-this-first]].

## Testing Your Skin

1. Copy skin folder to templates directory
2. Select skin in plugin settings
3. Enable debug logging (verbose)
4. Check `/tmp/peppy_debug.log` for errors
5. Verify all images load correctly
6. Test playback to see animations

## Common Issues

### Images Not Showing

- Check filenames match exactly (case sensitive)
- Verify PNG format and transparency
- Check file paths in debug log

### Wrong Rotation Center

- Use image editor to find center coordinates
- Center is screen coordinates, not image coordinates
- Test with slow rotation speed first

### Needle/Arm Orientation Wrong

- Check angle values (0 = right, negative = clockwise)
- Verify pivot point location in image
- Adjust start/stop angles

### Z-Order Problems

- Elements appearing behind/in front incorrectly
- Review Z-order documentation
- Use fgr.filename for topmost overlay

## Performance Tips

- Optimize PNG file sizes
- Use appropriate resolution for target device
- Avoid very large transparent areas
- Test on target hardware (Pi 3 vs Pi 5)

## Example Skins

Study existing skins in the templates folder for reference implementations of different styles.
