# meters.txt Reference

The `meters.txt` file in each skin folder defines meter behavior and overlay elements. Extended features require `config.extend = True`.

## Basic Meter Parameters

```ini
[MeterSectionName]
meter.type = circular
channels = 2
ui.refresh.period = 0.033
bgr.filename = background.png
fgr.filename = foreground.png
indicator.filename = needle.png
screen.bgr = 
```

| Parameter | Description |
|-----------|-------------|
| `meter.type` | Meter type: `circular` or `linear` |
| `channels` | Number of channels: `1` (mono) or `2` (stereo) |
| `ui.refresh.period` | Refresh period in seconds (0.033 = 30fps) |
| `bgr.filename` | Background image filename |
| `fgr.filename` | Foreground overlay image filename |
| `indicator.filename` | Needle/indicator image filename |
| `screen.bgr` | Full screen background (optional) |

### Circular Meter Parameters

```ini
steps.per.degree = 2
start.angle = 51
stop.angle = -51
distance = 140
left.origin.x = 313
left.origin.y = 720
right.origin.x = 973
right.origin.y = 720
meter.x = 0
meter.y = 0
```

| Parameter | Description |
|-----------|-------------|
| `steps.per.degree` | Needle rotation steps per degree |
| `start.angle` | Needle angle at minimum level |
| `stop.angle` | Needle angle at maximum level |
| `distance` | Distance from origin to needle pivot |
| `left.origin.x/y` | Left channel needle origin |
| `right.origin.x/y` | Right channel needle origin |
| `meter.x/y` | Meter position offset |

### Mono (Single Channel) Meter

For single meter display, use `channels = 1` and `mono.origin` instead of left/right:

```ini
channels = 1
start.angle = 75
stop.angle = -75
mono.origin.x = 401
mono.origin.y = 157
```

| Parameter | Description |
|-----------|-------------|
| `channels` | Set to `1` for mono |
| `mono.origin.x/y` | Single needle origin position |

## Extended Configuration

Enable extended features:

```ini
config.extend = True
meter.visible = True
```

| Parameter | Description |
|-----------|-------------|
| `config.extend` | Enable Volumio extensions (required for features below) |
| `meter.visible` | Show/hide VU meter needles |

## Album Art Parameters

```ini
albumart.pos = 27,28
albumart.dimension = 432,432
albumart.rotation = True
albumart.rotation.speed = 1.5
albumart.mask = mask.png
albumart.border = 2
```

| Parameter | Description |
|-----------|-------------|
| `albumart.pos` | Position x,y for album art |
| `albumart.dimension` | Width,height of album art |
| `albumart.rotation` | Enable rotation: `True` or `False` |
| `albumart.rotation.speed` | Rotation speed in RPM |
| `albumart.mask` | Optional mask image for shaping |
| `albumart.border` | Border width in pixels |

## Vinyl Turntable Parameters

Vinyl renders a spinning disc image beneath album art.

```ini
vinyl.filename = vinyl_disc.png
vinyl.pos = 269,42
vinyl.center = 466,242
vinyl.direction = cw
```

| Parameter | Description |
|-----------|-------------|
| `vinyl.filename` | PNG file for vinyl disc |
| `vinyl.pos` | Top-left position x,y |
| `vinyl.center` | Rotation center point x,y |
| `vinyl.direction` | Rotation direction: `cw` or `ccw` |

### Vinyl-Album Art Coupling

- When `albumart.rotation = True`: Album art rotates WITH vinyl (locked)
- When `albumart.rotation = False`: Vinyl spins, album art stays static
- Speed controlled by `albumart.rotation.speed` (applies to both)

## Cassette Reel Parameters

Reels display rotating tape spools for cassette-style skins.

```ini
reel.left.filename = reel_left.png
reel.left.pos = 100,150
reel.left.center = 137,187
reel.right.filename = reel_right.png
reel.right.pos = 300,150
reel.right.center = 355,187
reel.rotation.speed = 1.5
reel.direction = ccw
```

| Parameter | Description |
|-----------|-------------|
| `reel.left.filename` | Left reel PNG file |
| `reel.left.pos` | Left reel top-left position x,y |
| `reel.left.center` | Left reel rotation center x,y |
| `reel.right.filename` | Right reel PNG file |
| `reel.right.pos` | Right reel top-left position x,y |
| `reel.right.center` | Right reel rotation center x,y |
| `reel.rotation.speed` | Rotation speed in RPM |
| `reel.direction` | Rotation direction: `cw` or `ccw` |

## Tonearm Parameters

Tonearm animates based on track progress.

```ini
tonearm.filename = tonearm.png
tonearm.pos = 727,129
tonearm.pivot.screen = 727,129
tonearm.pivot.image = 75,102
tonearm.angle.rest = -5
tonearm.angle.start = -21
tonearm.angle.end = -39
tonearm.drop.duration = 1.8
tonearm.lift.duration = 1.2
```

| Parameter | Description |
|-----------|-------------|
| `tonearm.filename` | Tonearm PNG file |
| `tonearm.pos` | Draw position (usually same as pivot.screen) |
| `tonearm.pivot.screen` | Screen coordinates of pivot point |
| `tonearm.pivot.image` | Pivot point within the PNG image |
| `tonearm.angle.rest` | Angle when parked (degrees) |
| `tonearm.angle.start` | Angle at track start (outer groove) |
| `tonearm.angle.end` | Angle at track end (inner groove) |
| `tonearm.drop.duration` | Drop animation duration (seconds) |
| `tonearm.lift.duration` | Lift animation duration (seconds) |

### Angle Convention

- 0 degrees = pointing RIGHT
- Negative angles = clockwise rotation
- -90 = pointing DOWN

### Tonearm States

1. **REST**: Parked at rest angle
2. **DROP**: Animated descent to record
3. **TRACKING**: Following track progress
4. **LIFT**: Animated return to rest

## Playinfo Text Parameters

```ini
playinfo.title.pos = 830,205,bold
playinfo.title.color = 255,255,255
playinfo.title.maxwidth = 441
playinfo.artist.pos = 830,40,bold
playinfo.artist.color = 255,255,255
playinfo.artist.maxwidth = 441
playinfo.album.pos = 830,123,bold
playinfo.album.color = 255,255,255
playinfo.album.maxwidth = 441
playinfo.center = False
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.*.pos` | Position x,y,style (style: bold/regular/light) |
| `playinfo.*.color` | RGB color r,g,b |
| `playinfo.*.maxwidth` | Maximum width before scrolling |
| `playinfo.center` | Center text: `True` or `False` |

### Sample Rate and Format

```ini
playinfo.type.pos = 838,285
playinfo.type.color = 204,176,97
playinfo.type.dimension = 53,53
playinfo.samplerate.pos = 1030,300,bold
playinfo.samplerate.maxwidth = 100
```

### Time Display

```ini
time.remaining.pos = 585,605
time.remaining.color = 255,255,255
```

## Font Parameters

```ini
font.size.light = 25
font.size.regular = 20
font.size.bold = 25
font.size.digi = 30
font.color = 255,255,255
```

| Parameter | Description |
|-----------|-------------|
| `font.size.light` | Light font size |
| `font.size.regular` | Regular font size |
| `font.size.bold` | Bold font size |
| `font.size.digi` | Digital clock font size |
| `font.color` | Default font color r,g,b |

## Scrolling Parameters

```ini
playinfo.scrolling.speed = 40
playinfo.scrolling.speed.artist = 15
playinfo.scrolling.speed.title = 25
playinfo.scrolling.speed.album = 20
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.scrolling.speed` | Global scrolling speed (pixels/sec) |
| `playinfo.scrolling.speed.artist` | Artist field speed |
| `playinfo.scrolling.speed.title` | Title field speed |
| `playinfo.scrolling.speed.album` | Album field speed |

Per-field speeds override global speed.

## Spectrum Parameters

```ini
spectrum.visible = True
spectrum.name = spectrum_analyzer
spectrum.size = 400,200
spectrum.pos = 100,300
```

| Parameter | Description |
|-----------|-------------|
| `spectrum.visible` | Show spectrum: `True` or `False` |
| `spectrum.name` | Spectrum configuration name |
| `spectrum.size` | Width,height |
| `spectrum.pos` | Position x,y |

## Deprecated Parameters

The following are deprecated and will be removed:

| Deprecated | Replacement |
|------------|-------------|
| `playinfo.maxwidth` | Use field-specific `playinfo.*.maxwidth` |
