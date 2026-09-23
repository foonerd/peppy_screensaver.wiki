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
| `meter.preview` | Theme gallery preview image for this meter section (optional; metadata only, not drawn at runtime) |

### Theme gallery preview resolution

The plugin **Browse themes** gallery picks one preview image per theme folder:

1. **Tier 1 (folder):** `preview.png`, `preview.jpg`, `preview.jpeg`, `art.png`, or `art.jpg` in the theme folder — always wins when present.
2. **Tier 1 fallback (meters.txt):** First valid file across all `[sections]`, in key order: `meter.preview` → `screen.bgr` → `bgr.filename`.

`meter.preview` lets skin authors supply a dedicated thumbnail per meter section without using the live background. It is parsed by the Volumio plugin for gallery/diagnostics only; PeppyMeter draw handlers do not load it.

Example:

```ini
[MyTurntable]
meter.preview = turntable_preview.png
screen.bgr = background.png
bgr.filename = platter_bgr.png
```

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

### Linear Meter Parameters

```ini
meter.type = linear
channels = 2
left.x = 6
left.y = 4
right.x = 6
right.y = 4
position.regular = 24
step.width.regular = 16
position.overload = 0
step.width.overload = 0
meter.x = 0
meter.y = 0
screen.bgr =
direction = left-right
indicator.type =
flip.left.x =
flip.right.x =
```

| Parameter | Description |
|-----------|-------------|
| `left.x` | Left channel indicator X offset within meter |
| `left.y` | Left channel indicator Y offset within meter |
| `right.x` | Right channel indicator X offset within meter |
| `right.y` | Right channel indicator Y offset within meter |
| `position.regular` | Number of regular (non-overload) steps |
| `step.width.regular` | Pixel width per regular step |
| `position.overload` | Number of overload steps (0 = none) |
| `step.width.overload` | Pixel width per overload step |
| `meter.x/y` | Meter position offset |
| `screen.bgr` | Full screen background (optional) |
| `direction` | Fill direction (see table below) |
| `indicator.type` | Set to `single` for a moving indicator instead of a growing bar |
| `flip.left.x` | Flip left channel image horizontally: `True` or omit |
| `flip.right.x` | Flip right channel image horizontally: `True` or omit |

#### Direction Values

| Value | Behavior |
|-------|----------|
| `left-right` | Fills left to right (default) |
| `right-left` | Fills right to left |
| `bottom-top` | Fills bottom to top |
| `top-bottom` | Fills top to bottom |
| `edges-center` | Left channel fills inward from left edge, right channel fills inward from right edge |
| `center-edges` | Left channel fills outward to left, right channel fills outward to right |

When `indicator.type = single`, the indicator image moves in the specified direction instead of masking/clipping a bar.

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

## Folder Image Layer (decorative art from the track folder)

An optional extra image taken from the **folder of the currently playing track**
(e.g. a `back.png` backdrop or a `logo.png`). The image is fetched from the track's
music folder on the device and scaled into the configured box. It updates when the
track folder changes and is cached otherwise. For non-file sources (Spotify, web
radio, etc.) no folder image is shown.

A skin can declare **multiple independent folder-image layers** - for example the album **back cover** in one place and the band **logo** in another. Use the indexed form `folderlayer.N.*` (N = 1 to 5); each layer has its own files, position, size, scale and z-order. The legacy single, non-indexed `folderlayer.*` (which needs `folderlayer.enabled = True`) still works and can be combined with indexed layers.

```ini
# Layer 1: album back cover, behind the meters
folderlayer.1.files = back.png,Back.png,back.jpg,Back.jpg
folderlayer.1.pos = 40,40
folderlayer.1.dimension = 300,300
folderlayer.1.scale = fit
folderlayer.1.zorder = background

# Layer 2: band logo, above the meters, elsewhere on screen
folderlayer.2.files = logo.png,Logo.png
folderlayer.2.pos = 980,40
folderlayer.2.dimension = 240,120
folderlayer.2.zorder = overlay
folderlayer.2.border = 2
```

| Parameter | Description |
|-----------|-------------|
| `folderlayer.N.files` | Comma-separated candidate filenames, tried in order; first match in the track folder is used. Default: `back.png,Back.png,back.jpg,Back.jpg,logo.png,Logo.png` |
| `folderlayer.N.pos` | Position `x,y` of the layer box. **Required** - declaring `.pos` + `.dimension` is what enables an indexed layer |
| `folderlayer.N.dimension` | Width,height of the layer box. **Required** |
| `folderlayer.N.scale` | `fit` (preserve aspect ratio, centred in the box) or `stretch` (fill the box). Default `fit` |
| `folderlayer.N.zorder` | `background` (drawn before the meters, like album art) or `overlay` (drawn above the meters, below the foreground mask). Default `overlay` |
| `folderlayer.N.border` | **Optional.** Border thickness in pixels around the layer box (same model as `albumart.border`). Colour uses global `font.color`. `0` or omit = no border (default). |

Legacy single-layer form (still supported, backward compatible):

```ini
folderlayer.enabled = True
folderlayer.files = back.png,Back.png,logo.png,Logo.png
folderlayer.pos = 40,40
folderlayer.dimension = 300,300
folderlayer.scale = fit
folderlayer.zorder = background
folderlayer.border = 2
```

| Parameter | Description |
|-----------|-------------|
| `folderlayer.enabled` | Enable the legacy single layer: `True` / `False` (default `False`) |
| `folderlayer.files` / `.pos` / `.dimension` / `.scale` / `.zorder` / `.border` | Same meaning as the indexed keys above |

Notes:
- Up to **5** indexed layers (`folderlayer.1.*` … `folderlayer.5.*`), plus the optional legacy layer.
- Like album art, `background` z-order draws the image behind the needles; place it in a region that does not fight moving needles for the cleanest result.
- Filenames are matched case-sensitively on the device filesystem, so list the case variants you expect.
- Supported formats: png, jpg, jpeg, gif, webp.
- The border frames the configured **box** (`pos` / `dimension`), not the fitted image inside it.

## Artist Fanart Slideshow (artist photos / backgrounds)

An optional art element that shows **fanart for the playing artist** and steps
through the available images. The image set is resolved by the plugin from this
cascade and cached on the device:

1. your personal artist-art folder on the device (`/data/albumart/personal/artist/<Artist>/`);
2. a **`fanart` folder inside the artist's folder** in your music library/NAS (`…/<Artist>/fanart/` — the artist folder is the parent of the album folders, **not** inside an album);
3. [fanart.tv](https://fanart.tv) (artist backgrounds, looked up via MusicBrainz);
4. Volumio's artist art proxy (`meta.volumio.org`) as a single-image fallback.

The slideshow advances one image per track within the same artist, and can also
advance on a timer. For non-file / streaming sources without an identifiable
artist, nothing is shown. Your own `<Artist>/fanart/` images take priority over
fanart.tv — see [Plugin Settings → Using your own images](Plugin-Settings#using-your-own-images-local--nas--recommended) for the exact folder layout, formats and ordering.

```ini
fanart.pos = 0,0
fanart.dimension = 1280,720
fanart.scale = fit
fanart.zorder = background
```

| Parameter | Description |
|-----------|-------------|
| `fanart.pos` | Position `x,y` of the fanart box. **Required** to enable the element. |
| `fanart.dimension` | Width,height of the fanart box. **Required** to enable the element. |
| `fanart.scale` | `fit` (preserve aspect ratio, centred in the box) or `stretch` (fill the box). Default `fit` |
| `fanart.zorder` | `background` (drawn before the meters, like album art) or `overlay` (drawn above the meters, below the foreground mask). Default `background` |

Notes:
- **There is no `fanart.enabled` key.** A skin *offers* the element by declaring
  `fanart.pos` and `fanart.dimension`. It only renders when the user also turns on
  **Artist fanart slideshow** in the plugin's **Themes & Artwork** settings (a master
  switch). This keeps shipped skins quiet unless the listener opts in.
- The change interval, the transition (none / fade / merge) and its duration, the
  fanart.tv key mode/key, and the **per-artist image cap** (default 30; optional
  unlimited with a crash-risk warning) are **global** plugin settings, not skin keys. See the
  [Plugin Settings — Themes & Artwork](Plugin-Settings#themes--artwork). Transitions
  apply to `background` z-order fanart only.
- `background` z-order is the usual choice for a full-screen artist backdrop behind
  the meters; use `overlay` only for a small framed photo above the visualisation.
- Works identically on the local screensaver and remote displays (the image set is
  resolved by the plugin and streamed over HTTP).

## Vinyl Turntable Parameters

Vinyl renders a spinning disc image beneath album art.

```ini
vinyl.filename = vinyl_disc.png
vinyl.pos = 269,42
vinyl.center = 466,242
vinyl.dimension = 432,432
vinyl.direction = cw
```

| Parameter | Description |
|-----------|-------------|
| `vinyl.filename` | PNG file for vinyl disc. Accepts: (1) single filename = theme only (no album search, backward compat); (2) `filename,theme.png` = album folder first, theme file as fallback; (3) `,theme.png` = theme only. Works on both local display and remote clients (remote fetches album-folder vinyl from server endpoint). |
| `vinyl.pos` | Top-left position x,y |
| `vinyl.center` | Rotation center point x,y |
| `vinyl.dimension` | Optional width,height for vinyl scaling before album art is composited. If omitted, vinyl uses native image size (backward compatible). |
| `vinyl.direction` | Rotation direction: `cw` or `ccw` |

*Examples:* `PLX_vinyl.png` (theme only) · `vinyl.jpg,PLX_vinyl.png` (album first, theme fallback) · `,PLX_vinyl.png` (theme only). Only the user-specified filename is searched in the album folder; no implicit fallbacks.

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

Album-folder art on a reel (same comma syntax as `vinyl.filename`):

```ini
# Prefer cdart.png from the playing track's folder; fall back to the theme reel PNG
reel.left.filename = cdart.png,reel_left.png
```

| Parameter | Description |
|-----------|-------------|
| `reel.left.filename` | Left reel image. Forms: (1) `theme.png` = theme only; (2) `cdart.png,theme.png` = album-folder file first, theme fallback; (3) `,theme.png` = theme only |
| `reel.left.pos` | Left reel top-left position x,y |
| `reel.left.center` | Left reel rotation center x,y |
| `reel.right.filename` | Right reel image (same forms as left) |
| `reel.right.pos` | Right reel top-left position x,y |
| `reel.right.center` | Right reel rotation center x,y |
| `reel.rotation.speed` | Rotation speed in RPM |
| `reel.direction` | Rotation direction: `cw` or `ccw` |
| `spool.adaptive` | Adaptive spool speeds: `true` or `false` (overrides global) |

When an album source is set, the image is loaded from the track folder (or via the host vinyl endpoint on remotes), scaled to the theme reel size, and swapped on track change. Existing single-filename skins are unchanged.

### Adaptive Spool Speeds

When enabled, spool speeds adjust dynamically based on playback progress to simulate real cassette physics. Tape speed over the head is constant, so angular velocity is inversely proportional to spool radius (larger spool = slower spin).

**CCW mode** (tape path at bottom - standard):
- Start (0%): Left spool full (slow), right spool empty (fast)
- End (100%): Left spool empty (fast), right spool full (slow)

**CW mode** (tape path at top): Roles reversed - left is take-up, right is supply.

Uses queue progress when Queue Mode is set to Full Queue, otherwise uses single track progress.

## Tonearm Parameters

Tonearm animates based on track progress.

![Tonearm Reference](images/tonearm-reference.png)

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
playinfo.align = left
# Legacy alias (still supported): playinfo.center = True  → same as align = center
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.*.pos` | Position x,y,style (style: bold/regular/light/italic) |
| `playinfo.*.color` | RGB color r,g,b |
| `playinfo.*.maxwidth` | Maximum width before scrolling |
| `playinfo.align` | Text alignment inside the box: `left` (default), `center`, or `right`. Applies when the text fits; scrolling overflow still clips from the left. |
| `playinfo.center` | **Legacy.** `True` = same as `playinfo.align = center` when `align` is unset. Prefer `playinfo.align`. |

**Font style values:** the position style field accepts `light`, `regular`, `bold`, or `italic`. `italic` uses the dedicated italic face (`font.italic`, defaulting to `PeppyFont-Italic.ttf`): genuine italics for Latin/Cyrillic/Greek and upright for scripts that have no italic (CJK, Arabic, Indic, etc.). If no italic face is installed, `italic` falls back to the regular font. The italic size is set by `font.size.italic` (defaults to `font.size.regular`) — note `font.italic` is the **font file path**, not a size.

The same parameters apply to **next track** (queue position +1) by prefixing with `next.`: `playinfo.next.title.*`, `playinfo.next.artist.*`, `playinfo.next.album.*`. Each has its own position, color, and maxwidth. Uses the same font, scrolling, and anti-collision behavior as other playinfo text.

```ini
playinfo.next.title.pos = 830,205,bold
playinfo.next.title.color = 200,200,200
playinfo.next.title.maxwidth = 441
playinfo.next.artist.pos = 830,40,bold
playinfo.next.artist.color = 200,200,200
playinfo.next.artist.maxwidth = 441
playinfo.next.album.pos = 830,123,bold
playinfo.next.album.color = 200,200,200
playinfo.next.album.maxwidth = 441
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.next.title.pos` | Position x,y,style for next track title |
| `playinfo.next.title.color` | RGB color (defaults to font color if omitted) |
| `playinfo.next.title.maxwidth` | Maximum width before scrolling (optional) |
| `playinfo.next.artist.pos` | Position x,y,style for next track artist |
| `playinfo.next.artist.color` | RGB color |
| `playinfo.next.artist.maxwidth` | Maximum width (optional) |
| `playinfo.next.album.pos` | Position x,y,style for next track album |
| `playinfo.next.album.color` | RGB color |
| `playinfo.next.album.maxwidth` | Maximum width (optional) |

If a next.*.pos is not set, that field is not shown.

### Sample Rate and Format

The samplerate line shows samplerate and bit depth when Volumio sends them. When both are empty it shows bitrate, if the stream has one (`192 Kbps`). When samplerate, bit depth, and bitrate are all empty, the line is cleared.

```ini
playinfo.type.pos = 838,285
playinfo.type.color = 204,176,97
playinfo.type.dimension = 53,53
playinfo.type.mode = icon
playinfo.type.fontsize = 18
playinfo.type.align = center
playinfo.samplerate.pos = 1030,300,bold
playinfo.samplerate.maxwidth = 100
playinfo.samplerate.color = 180,180,180
```

Text-only example (no dimension needed):

```ini
playinfo.type.pos = 838,285
playinfo.type.color = 204,176,97
playinfo.type.mode = text
playinfo.type.fontsize = 18
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.type.pos` | **Required** for any type display. Top-left origin (`x,y`). |
| `playinfo.type.dimension` | Box size (`w,h`). Rules depend on mode (see table below). |
| `playinfo.type.color` | RGB colour (`r,g,b`) for the format/type text and **SVG** icon tint. |
| `playinfo.type.mode` | How to show the type area: `icon` (default), `text`, or `both`. Skin value wins over the plugin Display setting when set to a valid mode. |
| `playinfo.type.fontsize` | Point size for type text (`text` / `both` / missing-icon fallback). Skin-only. Uses the same font face as the samplerate field. If set, that size wins. If omitted and a real type box exists: `min(samplerate style size, max(10, 0.45 * type height))`. If omitted and there is no real box (`text` mode without dimension): samplerate style size. |
| `playinfo.type.align` | Horizontal align inside a real type box: `left`, `center` (default), or `right`. Skin-only. Applies to icon, text, and both (both fills the box so align is a no-op). Does **not** inherit `playinfo.align` / `playinfo.center`. Ignored when there is no real dimension (text at `pos` stays left-aligned at that point). |
| `playinfo.samplerate.color` | RGB colour (`r,g,b`) for the samplerate text only. Optional; if omitted it falls back to `playinfo.type.color` (existing skins are unchanged). The format icon always uses `playinfo.type.color`. |

**`playinfo.type.dimension` by mode**

| Mode | `pos` | `dimension` |
|------|-------|-------------|
| `text` | Required | **Optional.** Omit it for a label that auto-sizes like a time field (drawn at the top-left of `pos`). If you set a real box (for example `53,53`), the label is clipped to that box and aligned with `playinfo.type.align` (default center). `1,1` is treated as "no box" (same as omitting); you do not need `1,1` as a workaround. |
| `icon` | Required | **Required.** A real width and height. Missing or `1,1` means no type draw (the plugin will not invent a box). |
| `both` | Required | **Required.** Same as `icon`. |

**Clip-to-box (real dimension):** when a real `playinfo.type.dimension` is set, the type clear area stays that fixed rectangle. Text (including missing-icon fallback) is clipped to the box width and height so paint never spills outside the clear. Icons are already scaled to fit inside the box. The box size does not grow with the label.

**Display modes**

| Mode | Behaviour |
|------|-----------|
| `icon` | Format icon only (default; same as older skins). Icon is scaled to fit the box, then aligned with `playinfo.type.align`. If no icon file exists, shows the text label clipped to the box and aligned the same way. |
| `text` | Text label only (codecs UPPERCASE such as FLAC, MP3, DSD; services in proper case such as Tidal, Qobuz, Spotify, Webradio). Without a real dimension: blit at `pos` and clear/blit using the label size. With a real dimension: clip to the box, then align with `playinfo.type.align` (default center). |
| `both` | Icon on the left, text on the right inside `playinfo.type.dimension`, 3px gap, text clipped if too wide. Surface fills the box so `playinfo.type.align` has no visible effect. |

**Precedence for mode:** valid `playinfo.type.mode` in this meter section, else valid `playinfo.type.mode` in `config.txt` `[current]` (plugin Display setting), else `icon`.

**Custom format icons (per skin):** place files in the meter folder under `format-icons/`:

```
MyMeter/format-icons/flac.png
MyMeter/format-icons/wav.png
MyMeter/format-icons/mp3.png
```

Resolution order for a given type key (e.g. `flac`):

1. `<meter_folder>/format-icons/{key}.png` (authored colours preserved — not tinted)
2. `<meter_folder>/format-icons/{key}.svg` (tinted with `playinfo.type.color`)
3. Plugin-local `format-icons/{key}.svg` (any key)
4. Volumio stock SVG under `/volumio/http/www3/app/assets-common/format-icons/`
5. Full text label fallback (clipped to the box when a real dimension is set, then aligned with `playinfo.type.align`)

Omit the skin files and icon mode behaviour stays the same aside from the improved text fallback.

### Time Display

Time remaining (countdown), elapsed time (MM:SS from track start), and total duration (MM:SS) can each have their own **position**, **color**, **font**, and **font size**. If you do not set a font or font size for a field, that field falls back to the global digital font: `font.size.digi` and the built-in digi TTF (DSEG7). This keeps older themes working without change.

```ini
time.remaining.pos = 585,605,bold
time.remaining.color = 255,255,255
time.remaining.font = fonts/MyDigi.ttf
time.remaining.fontsize = 32
time.elapsed.pos = 400,605,regular
time.elapsed.color = 255,255,255
time.elapsed.fontsize = 28
time.total.pos = 520,605
time.total.color = 255,255,255
time.total.font = fonts/Another.ttf
time.total.fontsize = 30
```

Each `time.*.pos` can be **x,y** or **x,y,style**. The optional third value **style** selects which font to use for that field: `light`, `regular`, `bold`, or `digi`. If omitted (or set to `digi`), that field uses the per-field digi font (from `time.*.font` / `time.*.fontsize` or the default). If set to `light`, `regular`, or `bold`, the field uses the corresponding text font (`font.light`, `font.regular`, `font.bold`) instead of the digi font. This matches the same pattern as `playinfo.title.pos = 416,669,bold`.

| Parameter | Description |
|-----------|-------------|
| `time.remaining.pos` | x,y position, or x,y,style (style: `light` \| `regular` \| `bold` \| `digi`; omit = digi font) |
| `time.remaining.color` | RGB color for time remaining |
| `time.remaining.font` | **Optional.** Path to TTF for time remaining. Relative to meter folder or global font path. Omit to use the default digi font. |
| `time.remaining.fontsize` | **Optional.** Font size in points for time remaining. Omit to use `font.size.digi`. |
| `time.elapsed.pos` | x,y or x,y,style for elapsed time (optional; when set, shows MM:SS from track start) |
| `time.elapsed.color` | RGB color for elapsed time (defaults to time remaining color if omitted) |
| `time.elapsed.font` | **Optional.** Path to TTF for elapsed time. Omit to use the default digi font. |
| `time.elapsed.fontsize` | **Optional.** Font size for elapsed time. Omit to use `font.size.digi`. |
| `time.total.pos` | x,y or x,y,style for total track duration (optional; when set, shows MM:SS) |
| `time.total.color` | RGB color for total time (defaults to time remaining color if omitted) |
| `time.total.font` | **Optional.** Path to TTF for total time. Omit to use the default digi font. |
| `time.total.fontsize` | **Optional.** Font size for total time. Omit to use `font.size.digi`. |

**Backward compatibility:** Older themes that use two-value pos (`x,y`) or only set `time.remaining.pos`, `time.remaining.color`, and optionally elapsed/total pos and colors (and do **not** set any `time.*.font` or `time.*.fontsize`) behave exactly as before: all three fields use the single digital font from `font.size.digi` and the built-in DSEG7 TTF.

**What is shown.** A file with a duration counts down from that duration. A source with no duration, such as internet radio, clears the countdown. The previous file's remaining time does not stay on screen. Elapsed and total follow the duration Volumio sends for the current item.

**Full control:** You can set a different font and/or size for remaining, elapsed, and total. Font paths are resolved in this order: absolute path (if the value starts with `/` or is absolute), then meter folder (skin directory), then global font path. If a path is not found, the default digi font is used.

Time fields use the same layer composition as before: they are cleared from the background before drawing and report dirty rects for updates. On cassette and turntable, they participate in overlap detection so that when reels or tonearm sweep over these areas, the labels are redrawn on top.

## Font Parameters

```ini
font.size.light = 25
font.size.regular = 20
font.size.bold = 25
font.size.digi = 30
font.size.italic = 20
font.color = 255,255,255
```

| Parameter | Description |
|-----------|-------------|
| `font.size.light` | Light font size |
| `font.size.regular` | Regular font size |
| `font.size.bold` | Bold font size |
| `font.size.digi` | Default digital clock font size. Used for **all** time fields (remaining, elapsed, total) when a field does not specify its own `time.*.fontsize`. Also used when no per-field font path is set (`time.*.font`). |
| `font.size.italic` | **Optional.** Size for text styled `italic` (including an italic ticker). Omit to use `font.size.regular`, so existing themes are unchanged. |
| `font.color` | Default font color r,g,b |

**Sizing text by style:** each text element picks a style via the 3rd value of its `*.pos` key (`light` / `regular` / `bold` / `italic`), and that style sets the size from its bucket above — `light` → `font.size.light`, `regular` → `font.size.regular`, `bold` → `font.size.bold`, `italic` → `font.size.italic` (default `font.size.regular`). This applies to artist/title/album, the **ticker**, and next-track text. (Volume, progress, and time fields have their own dedicated size keys.)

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

### Ticker (single scrolling line)

A ticker shows artist, title, and album (and optionally "Next: ...") in one **continuously looping** scrolling line. It can **replace** the separate artist/title/album/next fields or **coexist** with them. All ticker options (direction, speed, separator, spacing, and position) are set per meter in `meters.txt`. The ticker uses the same layer composition as other text (clears from background, clips to box), so it is **collision-free**.

```ini
playinfo.ticker = True
playinfo.ticker.replace = False
playinfo.ticker.direction = rtl
playinfo.ticker.append_next = True
playinfo.ticker.pos = 40,420,regular
playinfo.ticker.color = 255,255,255
playinfo.ticker.maxwidth = 720
playinfo.ticker.speed = 40
playinfo.ticker.separator =  · 
playinfo.ticker.space_between = 0
playinfo.ticker.end_spaces = 8
```

| Parameter | Description |
|-----------|-------------|
| `playinfo.ticker` | Enable ticker: `True` or `False` |
| `playinfo.ticker.replace` | If `True`, hide separate artist/title/album/next fields and show only the ticker |
| `playinfo.ticker.direction` | Scroll direction: `rtl` (right-to-left, default) or `ltr` (left-to-right). When ltr/rtl, the line **loops** continuously with no pause. |
| `playinfo.ticker.append_next` | If `True`, append " · Next: Artist - Title" when a next track is available. |
| `playinfo.ticker.pos` | Position and font style: `x,y,style` (e.g. `40,420,regular`; style: light, regular, or bold). |
| `playinfo.ticker.color` | RGB color (e.g. `255,255,255`). Defaults to title color if omitted. |
| `playinfo.ticker.maxwidth` | Maximum width in pixels. **Always capped** to the visible width (screen width minus pos X), so the ticker never extends off-screen on small displays. Omit to use the full visible width. |
| `playinfo.ticker.speed` | Scrolling speed in pixels per second (default: same as global `playinfo.scrolling.speed`). |
| `playinfo.ticker.separator` | Character(s) between artist, title, and album (e.g. ` · `, ` - `, ` && `). Default is ` · ` if not set. |
| `playinfo.ticker.space_between` | Number of spaces between each term and the separator (adds padding around the separator). Default 0. |
| `playinfo.ticker.end_spaces` | Number of spaces after the text ends, forming the gap before the loop repeats. Default 8. Makes the loop gap predictable. |

**Line format:** **Artist** + separator + **Title** + separator + **Album** (non-empty parts only; spacing from `space_between`). With `append_next = True`, **Next: NextArtist - NextTitle** is appended. The full line is then repeated three times with `end_spaces` after each copy, so it scrolls in a **continuous loop** with no pause at the end.

**Example (copy into your meter section in meters.txt):**

```ini
# Ticker: single looping line (artist - title - album), right-to-left
playinfo.ticker = True
playinfo.ticker.replace = True
playinfo.ticker.direction = rtl
playinfo.ticker.append_next = True
playinfo.ticker.pos = 40,420,regular
playinfo.ticker.color = 255,255,255
playinfo.ticker.speed = 40
playinfo.ticker.separator =  - 
playinfo.ticker.space_between = 1
playinfo.ticker.end_spaces = 10
```

Omit `playinfo.ticker.maxwidth` to use the full visible width (always capped to the screen). Use `replace = False` to show the ticker alongside the normal artist/title/album lines. Use `separator =  && ` for "Artist && Title && Album", or leave separator unset for the default " · ".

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

## Playback Indicators

Indicators display Volumio playback control states. All indicators require `config.extend = True`.

### Indicator Types

| Indicator | States | Source |
|-----------|--------|--------|
| Volume | 0-100 | `pushState.volume` |
| Mute | on/off | `pushState.mute` |
| Shuffle | off/shuffle (+ legacy infinity) | `pushState.random` (+ infinity event, legacy only) |
| Repeat | off/all/single (+ optional infinity) | `pushState.repeat` + `repeatSingle` + infinity event |
| Play/Pause/Stop | play/pause/stop | `pushState.status` |
| Progress | 0-100% | `pushState.seek` / `duration` |

### Display Modes

Indicators support two display modes:

- **LED mode**: Colored shapes (circle/rectangle) with optional glow
- **Icon mode**: PNG images per state with optional glow frame/edge

![Playback Indicator Reference](images/playback-indicators.png)

### Mute Indicator

Mute has 3 states: off (0), on (1), zero (2).

- **off**: volume > 0 and not muted
- **on**: explicitly muted via toggle command
- **zero**: volume = 0 (but not explicitly muted)

LED mode (9 color values for 3 states):

```ini
mute.pos = 50,680
mute.led = 16,16
mute.led.shape = circle
mute.led.color = 64,64,64,255,0,0,255,128,0
mute.led.glow = 8
mute.led.glow.intensity = 0.7
mute.led.glow.color = 32,32,32,255,100,100,255,160,80
```

Icon mode (3 icons):

```ini
mute.pos = 50,680
mute.icon = mute_off.png,mute_on.png,mute_zero.png
mute.icon.glow = 6
mute.icon.glow.intensity = 0.6
mute.icon.glow.color = 64,64,64,255,0,0,255,128,0
```

| Parameter | Description |
|-----------|-------------|
| `mute.pos` | Position x,y |
| `mute.led` | LED size width,height (enables LED mode) |
| `mute.led.shape` | Shape: `circle` or `rect` |
| `mute.led.color` | Colors for 3 states: off_r,g,b,on_r,g,b,zero_r,g,b |
| `mute.led.glow` | Glow radius in pixels (0 = no glow) |
| `mute.led.glow.intensity` | Glow opacity 0.0-1.0 |
| `mute.led.glow.color` | Glow colors (9 values for 3 states) |
| `mute.icon` | Icon filenames: off.png,on.png,zero.png |
| `mute.icon.glow` | Icon glow radius |
| `mute.icon.glow.intensity` | Icon glow opacity |
| `mute.icon.glow.color` | Icon glow colors (9 values for 3 states) |

**Backward Compatibility:** If only 2 states are provided (6 color values or 2 icons), the zero state will use the on state appearance (clamped to highest available state).

### Infinity: where it belongs (read this first)

Volumio cycles **repeat** as: off → all → single → **infinity**.
Shuffle / random is a separate control.

Peppy follows that. Where the ∞ icon appears depends only on your `meters.txt`:

| Skin setup | Where ∞ appears when Volumio is in infinity mode | Result |
|------------|---------------------------------------------------|--------|
| **Correct (recommended)** — 4th file on `repeat.icon` (or 12 LED colours on repeat) | On the **repeat** slot | One icon changes. Shuffle stays off/on only. Clean. |
| **Legacy** — only 3 repeat icons, and a 3rd file on `shuffle.icon` | On the **shuffle** slot | ∞ replaces shuffle, while **repeat can still show All or Single**. Looks like two modes at once / “wrong layers”. |

**Rule of thumb:** put infinity on **repeat**. Leave shuffle as two icons (off, on).

#### Example A — correct (matches Volumio)

```ini
shuffle.pos = 420,223
shuffle.icon = shuffle_off.png,shuffle_on.png

repeat.pos = 344,223
repeat.icon = repeat_off.png,repeat_all.png,repeat_single.png,repeat_infinity.png
```

When Volumio enters infinity: only the repeat icon becomes ∞. Shuffle is unchanged unless random is on.

#### Example B — legacy (looks like a layer bug, but is config)

```ini
shuffle.pos = 1343,343
shuffle.icon = shuffle_off.png,shuffle_on.png,shuffle_infinity.png

repeat.pos = 1200,343
repeat.icon = repeat_off.png,repeat_all.png,repeat_single.png
```

When Volumio enters infinity: the **shuffle** icon becomes ∞, and the **repeat** icon can still show All or Single next to it. That is expected legacy behaviour, not a compositor failure.

If you already shipped Example B, fix the skin: move the infinity PNG to `repeat.icon` as the 4th filename, and drop it from `shuffle.icon`.

### Shuffle Indicator

Shuffle has 2 states: off (0), shuffle (1). It reflects `pushState.random`.

An optional 3rd state (infinity) exists only for **old skins** (see [Infinity: where it belongs](#infinity-where-it-belongs-read-this-first)). Infinity is shown on shuffle **only** when repeat does not provide a 4th state. New skins must not use a 3rd shuffle icon for infinity.

LED mode (9 values for 3 states; the 3rd is the legacy infinity state):

```ini
shuffle.pos = 50,720
shuffle.led = 16,16
shuffle.led.shape = circle
shuffle.led.color = 64,64,64,0,200,255,200,0,200
```

Icon mode (2 filenames recommended; a 3rd infinity icon is legacy only):

```ini
shuffle.pos = 50,720
shuffle.icon = shuffle_off.png,shuffle_on.png
```

| Parameter | Description |
|-----------|-------------|
| `shuffle.led.color` | 9 values: off_rgb, shuffle_rgb, infinity_rgb (infinity is legacy; prefer repeat for infinity) |
| `shuffle.icon` | 2 filenames: off.png,on.png (a 3rd infinity.png is legacy only) |

### Repeat Indicator

Repeat has 3 states: off (0), all (1), single (2), and an **optional 4th state**:
infinity (3). That 4th state is how Peppy matches Volumio’s repeat cycle. See
[Infinity: where it belongs](#infinity-where-it-belongs-read-this-first).

```ini
repeat.pos = 50,760
repeat.led = 16,16
repeat.led.shape = circle
# 9 values = off/all/single; 12 values adds infinity
repeat.led.color = 64,64,64,0,255,0,255,200,0,0,200,255
```

Icon mode with infinity (recommended):

```ini
repeat.pos = 50,760
repeat.icon = repeat_off.png,repeat_all.png,repeat_single.png,repeat_infinity.png
```

| Parameter | Description |
|-----------|-------------|
| `repeat.led.color` | 9 values: off_rgb, all_rgb, single_rgb (12 values adds infinity_rgb) |
| `repeat.icon` | 3 filenames: off.png,all.png,single.png — **add a 4th** (`repeat_infinity.png`) for Volumio infinity |

### Play/Pause/Stop Indicator

Playstate has 3 states: stop (0), pause (1), play (2).

```ini
playstate.pos = 50,640
playstate.led = 16,16
playstate.led.shape = circle
playstate.led.color = 64,64,64,255,200,0,0,255,0
```

| Parameter | Description |
|-----------|-------------|
| `playstate.led.color` | 9 values: stop_rgb, pause_rgb, play_rgb |
| `playstate.icon` | 3 filenames: stop.png,pause.png,play.png |

### Volume Indicator

Volume supports multiple display styles.

#### Numeric Style

```ini
volume.pos = 100,50
volume.style = numeric
volume.color = 255,255,255
volume.font.size = 32
```

#### Procedural Slider (bar)

A simple filled bar indicator - no images required.

```ini
volume.pos = 100,50
volume.dim = 200,20
volume.style = slider
volume.color = 0,200,255
volume.bg.color = 40,40,40
```

| Parameter | Description |
|-----------|-------------|
| `volume.pos` | Top-left position x,y |
| `volume.dim` | Width,height of slider area |
| `volume.style` | Must be `slider` |
| `volume.color` | Fill color r,g,b (0-255 each) |
| `volume.bg.color` | Background color r,g,b |
| `volume.slider.orientation` | `vertical` or `horizontal` (optional, auto-detected from dim) |
| `volume.fill.radius` | **Optional.** Corner radius in pixels for rounded ends on the procedural bar (rounds both background and fill). `0` = square (default). Same key used for the image-slider tail. |

**Orientation Detection**

Orientation can be set explicitly or auto-detected from dimensions:

```ini
volume.slider.orientation = vertical
```

| Value | Fill Direction |
|-------|----------------|
| `vertical` | Bottom to top |
| `horizontal` | Left to right |

If not specified, orientation is auto-detected from `volume.dim`:
- `height > width` = vertical (fills bottom to top)
- `width > height` = horizontal (fills left to right)

**Procedural vs Image-Based**

When no `volume.slider.tip` parameter is set, the slider renders as a procedural bar. Add slider image parameters (below) to use PNG-based fader style.

![Procedural Volume Slider Reference](images/volume-slider-procedural.png)

#### Image-Based Slider (fader)

```ini
volume.pos = 580,150
volume.dim = 42,256
volume.style = slider
volume.slider.track = fader_track.png
volume.slider.tip = fader_tip.png
volume.slider.orientation = vertical
volume.slider.travel = 5,211
volume.slider.tip.offset = 0,0
volume.fill.color = 200,0,0
volume.fill.width = 10
volume.fill.offset = 0,0
volume.fill.radius = 5
```

| Parameter | Description |
|-----------|-------------|
| `volume.slider.track` | Track/groove image (optional, may be in background) |
| `volume.slider.tip` | Tip/handle image (required for image-based) |
| `volume.slider.orientation` | `vertical` or `horizontal` |
| `volume.slider.travel` | Pixel range start,end for tip movement |
| `volume.slider.tip.offset` | Tip anchor offset x,y |
| `volume.fill.color` | **Optional.** RGB colour of a fill/tail drawn from the zero end up to the knob (like the progress bar). Omit = no fill (knob only). Lets you combine an image knob **and** a coloured tail. |
| `volume.fill.width` | **Optional.** Fill thickness in pixels across the track. Defaults to the knob's cross-axis size. Any width is allowed (not capped). |
| `volume.fill.offset` | **Optional.** `dx,dy` nudge of the fill from the knob-centred position, so it lines up with the visual groove when the knob image isn't groove-centred. Default `0,0`. |
| `volume.fill.radius` | **Optional.** Corner radius in pixels for rounded fill ends (e.g. to match a slot with a rounded top/bottom). `0` = square (default). A radius of about half the fill width gives a capsule/pill shape. |

**Knob + fill (slider + bar combined):** set `volume.fill.color` alongside `volume.slider.tip`. The fill is drawn from the zero end (bottom for vertical, left for horizontal) up to the knob, centred on the knob (plus `volume.fill.offset`) and below it. This is the volume equivalent of the progress bar's filled portion. Without `volume.fill.color`, behaviour is unchanged (knob only).

**Aligning the fill to the groove:** the fill defaults to the knob's centre. If your knob/fader image isn't centred over the visual track, use `volume.fill.offset` to move the fill onto the groove and `volume.fill.width` to match the groove width — both are free and the dirty-rect is sized to fit, so there are no redraw artefacts. To frame the fill, put the track slot as a transparent cutout in the foreground (`fgr.filename`): the fill (and knob) sit under the foreground and show through the slot.

**Travel Calculation**

The travel parameter defines where the tip moves within the slider area. Values are relative to `volume.pos` and represent where the tip's top edge (vertical) or left edge (horizontal) sits.

Formula for vertical slider:
```
travel[0] = top_padding
travel[1] = slider_height - tip_height - bottom_padding
```

Example calculation:
```
Slider track image: 42px wide, 256px tall
Tip image: 38px wide, 40px tall
Desired padding: 5px top and bottom

travel[0] = 5                       (top padding)
travel[1] = 256 - 40 - 5 = 211      (height - tip - bottom padding)

Result: volume.slider.travel = 5,211
```

Visual diagram:
```
volume.pos -----------+
                      |
5px padding ----------+
travel[0]=5 -----> [tip] <- tip at 100% volume
                      |
                      |  <- tip slides in this range
                      |
travel[1]=211 ---> [tip] <- tip at 0% volume
                   [   ]    (tip is 40px tall)
5px padding ----------+
dim ends at 256 ------+
```

![Vertical Slider Travel Reference](images/volume-slider-travel.png)

Travel logic:
- Vertical: volume 100% at travel[0] (top), 0% at travel[1] (bottom)
- Horizontal: volume 0% at travel[0] (left), 100% at travel[1] (right)

![Horizontal Slider Travel Reference](images/volume-slider-travel-horizontal.png)

The tip is automatically centered horizontally (vertical slider) or vertically (horizontal slider) within the dim area.

#### Knob Style

```ini
volume.pos = 100,100
volume.dim = 80,80
volume.style = knob
volume.knob.image = volume_knob.png
volume.knob.angle.start = 225
volume.knob.angle.end = -45
```

| Parameter | Description |
|-----------|-------------|
| `volume.knob.image` | Knob image filename |
| `volume.knob.angle.start` | Start angle at volume 0% (degrees) |
| `volume.knob.angle.end` | End angle at volume 100% (degrees) |

**Angle Convention**

- 0 degrees = pointing RIGHT (3 o'clock position)
- Positive angles = counterclockwise rotation
- Negative angles = clockwise rotation
- 90 = up (12 o'clock), 180 = left (9 o'clock), -90 = down (6 o'clock)

**Standard Knob Setup (270 degree sweep)**

Most real-world knobs use a 270-degree sweep from 7 o'clock to 5 o'clock:
- `angle.start = 225` (7 o'clock position, 0% volume)
- `angle.end = -45` (5 o'clock position, 100% volume)

The knob image rotates from start angle to end angle as volume increases from 0% to 100%.

![Volume Knob Angle Reference](images/volume-knob-angle.png)

**Knob Image Requirements**

- Image should have indicator mark pointing RIGHT (0 degrees) in source file
- Transparent PNG recommended
- Will be rotated automatically based on volume level
- Center of rotation is center of image

#### Arc Style

A curved gauge indicator - no images required.

```ini
volume.pos = 100,100
volume.dim = 160,160
volume.style = arc
volume.color = 0,255,100
volume.bg.color = 50,50,50
volume.arc.width = 12
volume.arc.angle.start = 225
volume.arc.angle.end = -45
```

| Parameter | Description |
|-----------|-------------|
| `volume.pos` | Top-left position of bounding box |
| `volume.dim` | Width,height of bounding box (use square for circular arc) |
| `volume.style` | Must be `arc` |
| `volume.color` | Fill arc color r,g,b |
| `volume.bg.color` | Background arc color r,g,b |
| `volume.arc.width` | Arc stroke width in pixels |
| `volume.arc.angle.start` | Start angle at volume 0% (degrees) |
| `volume.arc.angle.end` | End angle at volume 100% (degrees) |

**Arc Geometry**

- Center is automatically calculated as dim/2 from pos
- Radius = (min(dim.width, dim.height) - arc.width) / 2
- Arc fills from angle.start toward angle.end as volume increases
- Uses same angle convention as knob (0 = right, positive = counterclockwise)
- Stroke is a solid annular sector (not a gappy thick `pygame.draw.arc`), rasterized at 4x and downsampled with PIL LANCZOS so the rim is anti-aliased while the fill stays a uniform color at any `arc.width`

**Common Presets**

| Sweep | angle.start | angle.end | Description |
|-------|-------------|-----------|-------------|
| 270 deg | 225 | -45 | Standard knob style (7 to 5 o'clock) |
| 180 deg | 180 | 0 | Half circle (left to right) |
| 180 deg | -90 | 90 | Bottom half (6 to 12 o'clock) |

![Volume Arc Style Reference](images/volume-arc.png)

### Progress Indicator

Progress indicator displays track progress (0-100%). Starting with v3.2.4, progress supports all the same styles as volume: slider, arc, knob, and numeric.

#### Slider Style (default)

Horizontal bar that fills from left to right.

```ini
progress.pos = 50,700
progress.dim = 400,6
progress.color = 0,200,255
progress.bg.color = 40,40,40
progress.border = 1
progress.border.color = 100,100,100
progress.fill.radius = 3
```

| Parameter | Description |
|-----------|-------------|
| `progress.pos` | Position x,y |
| `progress.dim` | Width,height |
| `progress.style` | Display style: `slider` (default), `arc`, `knob`, `numeric` |
| `progress.color` | Fill color r,g,b |
| `progress.bg.color` | Background color r,g,b |
| `progress.border` | Border width (0 = no border) |
| `progress.border.color` | Border color r,g,b |
| `progress.fill.radius` | **Optional.** Corner radius in pixels for rounded ends on the procedural bar (rounds both the background and the fill). `0` = square (default). A radius of about half the bar height gives a capsule/pill shape. This is the same key used for the image-slider tail; on a plain bar (no `progress.slider.tip`) it rounds the bar itself. |

**Rounded ends:** the procedural bar honours `progress.fill.radius`. This works on a plain bar that uses `progress.head.image` (a head icon on a bar) as well as a bar with no head. It does not require `progress.slider.tip`. pygame clamps the radius to the drawn rectangle, so at low progress the narrow fill rounds automatically.

#### Vertical Slider

Set orientation to `vertical` for bottom-to-top fill.

```ini
progress.pos = 50,200
progress.dim = 10,400
progress.slider.orientation = vertical
progress.color = 0,200,255
progress.bg.color = 40,40,40
```

| Parameter | Description |
|-----------|-------------|
| `progress.slider.orientation` | `horizontal` (default) or `vertical` |

**Orientation behavior:**
- `horizontal`: Fills left to right (0% = left, 100% = right)
- `vertical`: Fills bottom to top (0% = bottom, 100% = top)

If not specified, orientation can be auto-detected from `progress.dim`:
- `height > width` = vertical
- `width > height` = horizontal

#### Image-Based Slider

Use PNG images for track and moving tip/handle.

```ini
progress.pos = 100,680
progress.dim = 500,20
progress.style = slider
progress.slider.track = progress_track.png
progress.slider.tip = progress_tip.png
progress.slider.orientation = horizontal
progress.slider.travel = 0,470
progress.slider.tip.offset = 0,0
progress.fill.color = 0,200,255
progress.fill.width = 8
progress.fill.offset = 0,0
progress.fill.radius = 4
```

| Parameter | Description |
|-----------|-------------|
| `progress.slider.track` | Track/groove image (optional, may be in background) |
| `progress.slider.tip` | Tip/handle image (required for image-based) |
| `progress.slider.travel` | Pixel range start,end for tip movement |
| `progress.slider.tip.offset` | Tip anchor offset x,y |
| `progress.fill.color` | **Optional.** RGB fill/tail behind the tip (parity with `volume.fill.color`). Omit = no fill. |
| `progress.fill.width` | **Optional.** Fill thickness (cross-axis). Defaults to tip size. |
| `progress.fill.offset` | **Optional.** `dx,dy` nudge of the fill. Default `0,0`. |
| `progress.fill.radius` | **Optional.** Rounded fill ends in pixels (`0` = square, default). Same meaning as `volume.fill.radius`. |

Travel calculation is identical to volume slider - see [Volume Slider Travel](#image-based-slider-fader) for detailed explanation and diagrams.

**Travel logic for progress:**
- Horizontal: 0% at travel[0] (left), 100% at travel[1] (right)
- Vertical: 0% at travel[1] (bottom), 100% at travel[0] (top)

#### Arc Style

Curved gauge indicator - no images required.

```ini
progress.pos = 100,100
progress.dim = 100,100
progress.style = arc
progress.color = 0,255,100
progress.bg.color = 50,50,50
progress.arc.width = 8
progress.arc.angle.start = 180
progress.arc.angle.end = 0
```

| Parameter | Description |
|-----------|-------------|
| `progress.style` | Must be `arc` |
| `progress.arc.width` | Arc stroke width in pixels |
| `progress.arc.angle.start` | Start angle at 0% progress (degrees) |
| `progress.arc.angle.end` | End angle at 100% progress (degrees) |

Uses same angle convention as volume arc - see [Volume Arc Style](#arc-style) for angle reference diagram.

**Common arc presets for progress:**

| Use Case | angle.start | angle.end | Description |
|----------|-------------|-----------|-------------|
| Top half | 180 | 0 | Left to right (9 to 3 o'clock) |
| Bottom half | 0 | 180 | Right to left semicircle |
| Full 270 | 225 | -45 | Standard gauge sweep |

#### Knob Style

Rotary indicator using PNG image.

```ini
progress.pos = 100,100
progress.dim = 80,80
progress.style = knob
progress.knob.image = progress_knob.png
progress.knob.angle.start = 225
progress.knob.angle.end = -45
```

| Parameter | Description |
|-----------|-------------|
| `progress.style` | Must be `knob` |
| `progress.knob.image` | Knob image filename |
| `progress.knob.angle.start` | Start angle at 0% (degrees) |
| `progress.knob.angle.end` | End angle at 100% (degrees) |

Uses same angle convention as volume knob - see [Volume Knob Style](#knob-style) for angle reference diagram.

**Knob image requirements:**
- Image should have indicator mark pointing RIGHT (0 degrees) in source file
- Transparent PNG recommended
- Center of rotation is center of image

#### Progress Bar Markers (optional)

You can add fixed signs or buttons along the progress bar (e.g. chapter marks). Markers are visual only (no click/touch). Up to 10 markers per section. Each marker has a position (0–100% along the bar) and either an image filename or a text label. Markers must be numbered contiguously from 1; the first missing `.pos` stops parsing.

| Parameter | Description |
|-----------|-------------|
| `progress.marker.N.pos` | Position along bar in percent (0–100). N = 1 to 10. |
| `progress.marker.N.image` | PNG filename in meter folder (optional; use with or instead of label) |
| `progress.marker.N.label` | Text label (optional; use with or instead of image) |
| `progress.marker.N.fontsize` | Font size in points for this marker's label (optional; defaults to progress.font.size, then font.size.regular) |

At least one of `image` or `label` must be set for each marker. Position 0% = start of bar (left for horizontal, bottom for vertical); 100% = end.

#### Progress Bar Head Icon (optional)

A single icon that moves with the current progress (e.g. a forward arrow at the “head” of the bar). The head position matches bar orientation: **horizontal** bars move the icon left to right; **vertical** bars move it bottom to top.

| Parameter | Description |
|-----------|-------------|
| `progress.head.image` | PNG filename in meter folder (e.g. forward arrow). Drawn centered at current progress. |
| `progress.head.offset` | Pixel offset x,y (default 0,0) to nudge the head icon. |

Example (markers + head icon):
```ini
progress.marker.1.pos = 0
progress.marker.1.label = |
progress.marker.2.pos = 100
progress.marker.2.label = |
progress.head.image = progress_head_arrow.png
progress.head.offset = 0,0
```

#### Numeric Style

Text percentage display.

```ini
progress.pos = 100,100
progress.dim = 60,30
progress.style = numeric
progress.color = 255,255,255
progress.font.size = 24
```

| Parameter | Description |
|-----------|-------------|
| `progress.style` | Must be `numeric` |
| `progress.font.size` | Font size in pixels |
| `progress.color` | Text color r,g,b |

Displays progress as "42%" text.

#### Progress Style Summary

| Style | Images Required | Parameters |
|-------|-----------------|------------|
| `slider` | None (procedural) | orientation, color, bg.color |
| `slider` | tip (+ optional track) | travel, tip.offset, orientation |
| `arc` | None | arc.width, arc.angle.start/end |
| `knob` | knob.image | knob.angle.start/end |
| (all) | optional marker images | marker.1–10.pos, marker.N.image or .label |
| (all) | optional head icon | head.image, head.offset (moves with progress; matches orientation) |
| `numeric` | None | font.size, color |

### LED Glow Effect

LED glow creates a soft luminescence around the indicator.

| Parameter | Description |
|-----------|-------------|
| `*.led.glow` | Blur radius in pixels |
| `*.led.glow.intensity` | Opacity 0.0-1.0 (default: 0.5) |
| `*.led.glow.color` | Separate glow colors (optional, defaults to led.color) |

### Icon Glow Effect

Icon glow creates an edge or frame glow around PNG icons.

![Icon Indicator Reference](images/icon-indicators.png)

| Parameter | Description |
|-----------|-------------|
| `*.icon.glow` | Blur radius in pixels |
| `*.icon.glow.intensity` | Opacity 0.0-1.0 (default: 0.5) |
| `*.icon.glow.color` | Glow colors per state |

### Z-Order

Indicators render after tonearm and before metadata text (step 6.5 in render order).

### Complete Example

```ini
[MyTurntableSkin]
config.extend = True

# LED indicators (vertical stack)
playstate.pos = 42,502
playstate.led = 14,14
playstate.led.shape = circle
playstate.led.color = 64,64,64,255,200,0,0,220,0
playstate.led.glow = 5
playstate.led.glow.intensity = 0.6

mute.pos = 42,540
mute.led = 14,14
mute.led.shape = circle
mute.led.color = 220,50,50,64,64,64
mute.led.glow = 5

shuffle.pos = 42,578
shuffle.led = 14,14
shuffle.led.shape = circle
shuffle.led.color = 64,64,64,0,200,255,200,0,200

repeat.pos = 42,616
repeat.led = 14,14
repeat.led.shape = circle
repeat.led.color = 64,64,64,0,220,0,220,180,0

# Volume numeric display
volume.pos = 835,145
volume.style = numeric
volume.color = 255,255,255
volume.font.size = 28

# Progress bar (horizontal)
progress.pos = 900,700
progress.dim = 350,4
progress.color = 0,180,220
progress.bg.color = 50,50,50

# Alternative: Vertical progress bar
# progress.pos = 40,200
# progress.dim = 8,400
# progress.slider.orientation = vertical
# progress.color = 0,200,255
# progress.bg.color = 40,40,40

# Alternative: Arc progress indicator
# progress.pos = 600,50
# progress.dim = 80,80
# progress.style = arc
# progress.arc.width = 6
# progress.arc.angle.start = 180
# progress.arc.angle.end = 0
# progress.color = 0,255,100
# progress.bg.color = 40,40,40
```

## Deprecated Parameters

The following are deprecated and will be removed:

| Deprecated | Replacement |
|------------|-------------|
| `playinfo.maxwidth` | Use field-specific `playinfo.*.maxwidth` |
