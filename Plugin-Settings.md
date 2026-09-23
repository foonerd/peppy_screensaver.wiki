# Plugin Settings

Settings are accessed via: Settings > Plugins > PeppyMeter Screensaver > Settings

## Global Settings


| Setting              | Description                                              |
| -------------------- | -------------------------------------------------------- |
| ALSA Device          | Audio input source for visualization                     |
| DSP                  | Enable DSP processing                                    |
| Use Spotify          | Meter stock Spotify Connect (`spop`). Hidden when Soloist is the active Connect plugin |
| Use Soloist          | Meter Soloist Connect on DSD native. Hidden when stock Spotify Connect is active. Modular already meters `pcm.volumio` |
| Use USB DAC          | Include USB DAC playback (stock Spotify Connect only)    |
| Use Airplay          | Include Airplay playback                                 |
| Timeout              | Seconds of idle time before the screensaver appears. A touch or click dismisses it, and this full timeout runs again before it returns. Pausing playback turns it off until playback resumes; the timeout then runs again. |
| Meter                | Select active meter skin                                 |
| Meter Position       | Window position: centered or manual coordinates          |
| Position X/Y         | Manual position coordinates (when not centered)          |
| Format / type display | Icon, Text, or Icon and text for the track format/service area (`playinfo.type`). Stored in `config.txt` as `playinfo.type.mode`. A skin may override with `playinfo.type.mode` in `meters.txt`. Skin `playinfo.type.dimension` rules still apply: required for icon/both; optional for text (omit for auto-size at `pos`). |
| Start/Stop Animation | Enable fade animation on start/stop                      |
| Smooth Buffer        | Audio smoothing buffer size                              |
| Needle Cache         | Cache rotated needle images (reduces CPU, uses more RAM) |

**Spotify Connect and Soloist are exclusive.** Enable only one music-service plugin. The Audio Source section shows that plugin's meter switch. If both are started, Peppy hides both switches and will not rewrite either Spotify ALSA path until one is disabled.


## Themes & Artwork

Browse and manage meter themes, and configure the artist fanart slideshow. The
section has a single **Apply** button: it saves the fanart settings, and removes a
theme only when you explicitly pick one (the remove dropdown defaults to *— none —*,
so a normal Apply never deletes anything).

| Setting | Options | Default | Description |
| ------- | ------- | ------- | ----------- |
| Browse themes | button | — | Opens a gallery of preview images for installed themes. Click a theme name under its preview to apply it. |
| Theme to remove | dropdown | — none — | Select an installed theme to delete. It is removed from both the meter and spectrum templates, after a confirmation dialog. Deleted built-in themes return after a plugin update or reinstall. |
| Artist fanart slideshow | On/Off | Off | Master switch for the artist fanart slideshow. |
| fanart.tv key | Personal / Project | Personal | Which [fanart.tv](https://fanart.tv) API key to use. *Project* uses the plugin's built-in key (testing/development only). |
| Personal fanart.tv key | text | (empty) | Your own fanart.tv API key. Required when key mode is *Personal*. |
| Fanart change interval | 0–3600 | 0 | Seconds between automatic fanart image changes. `0` = change only when the track changes. |
| Fanart order | Sequential / Random | Sequential | **Sequential** follows filename order. **Random** picks a different image each advance. The current image is kept when random meter mode switches skins (same artist). |
| Fanart transition | None / Fade / Merge | None | How the slideshow changes between images (background-area fanart only). |
| Transition duration | 50–3000 ms | 600 | Length of the fanart transition. |
| Unlimited fanart images per artist | On/Off | **Off** | Default keeps a safe **30 images per artist** cap. When On, that cap is removed. **Can crash Peppy Screensaver or Volumio** (RAM/CPU, especially on Raspberry Pi). Apply shows a confirmation warning; Cancel leaves the safe limit. Host setting — also affects Peppy Remote clients that load fanart from the host. Toggling clears the fanart cache; if images still look wrong, use **Clear fanart cache** and restart the screensaver. |
| Active meter folder | dropdown | the folder already in use | Home theme. This is the theme used when no edition tag matches. Picking a folder here, or in Browse themes, saves it as home. |
| Edition tag themes | text | (empty) | Maps a bracket tag in the album or folder name to a theme folder. Empty means the home theme stays on every album. See below. |

### Edition tag themes

Use this when different editions of your library should open different themes. A vinyl rip can show a turntable theme and a tape rip a cassette theme, without changing the home theme by hand.

The list starts empty. While it is empty the plugin does not change themes on its own.

**Rules.** Separate entries with commas or with new lines:

```
Vinyl=1920x1080_name_Vinyl, Tape=1920x1080_name_Tape, SACD=1920x1080_name_Sacd
```

The left side is the text inside the brackets. Matching ignores case, so `Tape` and `tape` are the same rule. The right side is the theme folder name, exactly as Browse themes lists it. The folder has to already be installed. If it is missing, the plugin keeps the home theme and writes a log line. A rule whose folder contains `/` or `..` is ignored.

**Which name is read.** At the start of playback the plugin looks at the album name first, then at the folder that contains the file. It uses the last `[...]` group in that name. Anything after the closing bracket is ignored.

| Name | Tag that is used |
| ---- | ---------------- |
| `The Dark Side Of The Moon [Vinyl]` | Vinyl |
| `Meddle [Tape] 1971` | Tape |
| `Animals [Vinyl] DSD128 2016` | Vinyl |
| `[1973] The Dark Side Of The Moon [SACD] MCH` | SACD |
| `The Dark Side Of The Moon` with the file in `[1973] The Dark Side Of The Moon [Vinyl] 2016` | Vinyl, from the folder, because the album's only bracket is `1973` and that is not a rule |
| `Dark Side Vinyl` | none |

The track title is not read. A word that is not inside brackets does not match, so `Vinyl` in the album title does not select the Vinyl theme.

If the album's last bracket is one of your rules, that rule wins even when the folder name carries a different tag. If the album's last bracket is not a rule, the folder name is tried the same way. If neither matches, the running theme returns to the home folder (Active meter folder).

**What changes.** A match switches the running meter and spectrum theme the same way as choosing that theme in the gallery: the meter restarts on the new folder. The Active meter folder setting is left as the home theme, so the next album with no tag comes back to it. Another track from the same album does not switch again. A remote client follows the folder change.

Apply saves the list. You do not add a rule for the home theme.

### Theme Gallery

The gallery thumbnails use `preview.png` (or `preview.jpg` / `art.*`) when present in
the theme folder, otherwise `meter.preview`, `screen.bgr`, or `bgr.filename` from
`meters.txt`. See the [Skin Creation Guide](Skin-Creation-Guide) for how to ship a
preview image with a theme.

### Artist Fanart Slideshow

When enabled, themes that declare a fanart area show photos of the playing artist,
stepping through the available images. This is a **master switch**: fanart appears
only when this is **on** *and* the active theme declares a fanart area
(`fanart.pos` / `fanart.dimension` in `meters.txt` — see the
[meters.txt reference](meters.txt-Reference#artist-fanart-slideshow-artist-photos--backgrounds)).

Images are resolved from this cascade (first source that has images wins) and cached on the device:

1. **Personal artist‑art folder on the device** — `/data/albumart/personal/artist/<Artist>/`
2. **`fanart` folder inside the artist's folder in your music library / NAS** — `…/<Artist>/fanart/` (the artist folder is the **parent of the album folders**, *not* inside an album)
3. **fanart.tv** — artist backgrounds, looked up via MusicBrainz (needs a key)
4. **Volumio's artist art proxy** — a single image, as a last resort

**Cache behaviour:** the plugin copies resolved images into  
`/data/plugins/user_interface/peppy_screensaver/fanart-cache/<artist-slug>/`  
for display (served via `/albumart?sectionimage=…`). That folder is **not** where you edit images — put your files in the source folders above.

- **Local folders (1 and 2):** when you add, remove or replace images, the plugin detects the change automatically on the next track (or on the next timed fanart advance, if configured). No manual cache clearing is usually needed.
- **Online sources (fanart.tv / Volumio art):** cached for up to **14 days**.
- **Manual refresh:** in **Themes & Artwork**, use **Clear fanart cache** to wipe cached copies immediately and restart the screensaver. This does not delete your NAS or personal source folders; it only removes the plugin's working copies (MusicBrainz ID cache `mbid.json` is kept).

```mermaid
flowchart TD
    A[Playing artist] --> B{"Personal folder has images?<br/>/data/albumart/personal/artist/&lt;Artist&gt;/"}
    B -- yes --> Z([Show those images])
    B -- no --> C{"&lt;Artist&gt;/fanart/ in your library / NAS?"}
    C -- yes --> Z
    C -- no --> D{"fanart.tv has art?<br/>(key + MusicBrainz match)"}
    D -- yes --> Z
    D -- no --> E([Volumio artist art - single image])
```

#### Using your own images (local / NAS) — recommended

Put a **`fanart` folder inside the artist's folder** in your music library and drop images in it. The artist folder is the one that *contains the album folders* (the plugin walks track → album → **artist**). Your images take **priority over fanart.tv**, so this is how you curate exactly what's shown.

```text
<your library / NAS share>/
├── Queen/                        ← artist folder
│   ├── fanart/                   ← put slideshow images HERE
│   │   ├── 01.jpg
│   │   ├── 02.jpg
│   │   └── 03.jpg
│   ├── A Night at the Opera/     ← album
│   │   └── 01 - Death on Two Legs.flac
│   └── News of the World/        ← album
│       └── ...
└── Pink Floyd/                   ← another artist, its own fanart
    ├── fanart/
    │   ├── 01.jpg
    │   └── 02.jpg
    └── The Dark Side of the Moon/
        └── ...
```

- **Where:** `…/<Artist>/fanart/` — at the **artist** level, next to the album folders. **Not** `…/<Artist>/<Album>/fanart/`.
- **Formats:** `.jpg`, `.jpeg`, `.png`, `.webp`. By default the plugin uses at most **30 images per artist**. To remove that cap, enable **Unlimited fanart images per artist** in Themes & Artwork (confirmation warns that this **can crash** the screensaver / device). Use at your own risk.
- **Order:** shown in filename order — name them `01`, `02`, `03`… to control the sequence.
- **Priority:** if this folder exists for the artist, it is used **instead of** fanart.tv.
- **Scope:** works for library / NAS / USB file playback (it needs the track's folder). Web radio and streaming have no folder, so they fall back to fanart.tv / Volumio art.
- **Remote displays:** work too — the host resolves the folder and streams the images; the unlimited-images setting is on the host and applies to remotes automatically.
- **Alternative (device, name‑keyed):** `/data/albumart/personal/artist/<Artist>/` — handy when there's no library folder (e.g. for streamed artists), but the `fanart` folder next to your music is the easiest.

- **fanart.tv key mode**:
  - **Personal** (default, recommended): fanart.tv lookups use *your own* API key
    (entered below) as the `api_key`. This is required for general use — register a
    project at fanart.tv (Account > API) to get a key. If the key is blank, the
    fanart.tv tier is skipped and the slideshow falls back to local art and Volumio's
    artist art.
    > **Why personal?** The built-in project key is tied to the plugin author's
    > fanart.tv account; using your own key keeps lookups on your account and avoids
    > overloading a shared key.
  - **Project** (testing/development only): uses the plugin's built-in key. Convenient
    for quick testing, but not intended for everyday use.
- **Fanart change interval**: with `0` (default) the image changes only on track
  change. Set a value in seconds to also cross to the next image on a timer.
- **Fanart transition**: how the slideshow moves between images — **None** (instant
  cut), **Fade in/out** (old fades out, new fades in), or **Merge** (the two images
  cross-fade) — with a configurable **duration** (default 600 ms). Transitions apply
  to background-area fanart only (an overlay fanart always cuts), and are separate
  from the screensaver's start/stop transition in *Animation Settings*.
- The slideshow works identically on remote displays.

## VU-Meter Settings

Template/meter selection and randomization options.


| Setting          | Description                                    |
| ---------------- | ---------------------------------------------- |
| Meter Selection  | Select specific meter or use random/list mode  |
| Random Selection | Comma-separated list of meters for list mode   |
| Random Mode      | Trigger: on title change or at interval        |
| Random Interval  | Seconds between random meter changes (15-1000) |


## Performance Settings


| Setting            | Range | Default | Description                          |
| ------------------ | ----- | ------- | ------------------------------------ |
| Frame Rate         | 10-60 | 30      | Display refresh rate (FPS)           |
| Update Interval    | 1-10  | 2       | Spectrum/needle updates per N frames |
| Meter Timing Delay | 0-20  | 10      | Render loop delay in milliseconds    |


### Frame Rate Guidelines

- **30 FPS**: Smooth animation, moderate CPU (recommended for VU meters)
- **20 FPS**: Reduced CPU, slight animation stutter
- **15 FPS**: Low CPU, noticeable stutter (recommended for spectrum)

### Update Interval

Higher values reduce CPU but make needle/spectrum response less smooth:

- **1**: Update every frame (smoothest, highest CPU)
- **2**: Update every 2nd frame (balanced)
- **4**: Update every 4th frame (lowest CPU)

### Meter Timing Delay

Controls the pause between render frames. Balances CPU usage and meter responsiveness:

- **10ms (default)**: Good balance of CPU and responsive meters
- **15-20ms**: Lower CPU usage, meters may feel slightly sluggish
- **0-5ms**: Higher CPU usage, more responsive meters

**Warning:** Values below 10ms can significantly increase CPU usage.

### Spectrum Template Performance

Spectrum analyzer templates have higher CPU usage than VU meter templates. CPU scales directly with frame rate:


| Frame Rate | Approximate CPU (Pi 5) |
| ---------- | ---------------------- |
| 30 fps     | ~75-80%                |
| 20 fps     | ~60-65%                |
| 15 fps     | ~45-50%                |


**Recommendation:** Use 15-20 fps for spectrum templates.

## Rotation Settings

Controls album art, vinyl, and cassette reel rotation.


| Setting                 | Range                  | Default | Description                                    |
| ----------------------- | ---------------------- | ------- | ---------------------------------------------- |
| Rotation Quality        | Low/Medium/High/Custom | Medium  | Rotation smoothness vs CPU usage               |
| Rotation FPS            | 4-30                   | 8       | Update rate (Custom quality only)              |
| Vinyl Rotation Speed    | 0.1-5.0                | 1.0     | Album art/vinyl rotation multiplier (Custom quality only) |
| Left Spool Speed        | 0.1-5.0                | 1.0     | Left cassette reel multiplier (Custom quality only) |
| Right Spool Speed       | 0.1-5.0                | 1.0     | Right cassette reel multiplier (Custom quality only) |
| Adaptive Spool Speeds   | On/Off                 | Off     | Dynamic spool speed based on playback progress |
| Reel Rotation Direction | CCW/CW                 | CCW     | Cassette reel rotation direction               |

> The Rotation FPS and the speed multipliers (vinyl, left/right spool) are shown and applied only when **Rotation Quality = Custom**. On the Low/Medium/High presets the multipliers are treated as `1.0` (the skin's own rotation speed is used as-is); your custom values are kept and reappear when you switch back to Custom. Adaptive Spool Speeds still works on any quality.


### Rotation Quality Presets


| Quality | FPS  | Step | CPU Impact |
| ------- | ---- | ---- | ---------- |
| Low     | 6    | 6    | Lowest     |
| Medium  | 8    | 6    | Balanced   |
| High    | 15   | 3    | Higher     |
| Custom  | User | 3    | Variable   |


## Scrolling Settings

The plugin UI controls only scrolling **speed**. Scroll direction and the optional **ticker** (a single continuously looping line showing artist · title · album) are configured per theme in `meters.txt`; see the [meters.txt reference](meters.txt-Reference).

| Setting                | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| Scrolling Mode         | Use skin value / System default (40) / Custom                   |
| Artist Scrolling Speed | Custom speed for artist text (5-200 pixels/sec)                |
| Title Scrolling Speed  | Custom speed for title text (5-200 pixels/sec)                 |
| Album Scrolling Speed  | Custom speed for album text (5-200 pixels/sec)                  |


### Scrolling Modes

- **Use skin value**: Reads speed from skin meters.txt, falls back to 40
- **System default**: Always uses 40 pixels/second
- **Custom**: Uses individual speed values specified

## Animation Settings


| Setting             | Range       | Default | Description                     |
| ------------------- | ----------- | ------- | ------------------------------- |
| Transition Effect   | None/Fade   | Fade    | Visual transition type          |
| Transition Duration | 0.1-5.0     | 0.5     | Fade duration in seconds        |
| Transition Color    | Black/White | Black   | Fade overlay color              |
| Transition Opacity  | 0-100       | 100     | Fade overlay opacity percentage |


## Playback Behavior

Controls display persistence during pause and track changes.


| Setting                     | Options                            | Default      | Description                                      |
| --------------------------- | ---------------------------------- | ------------ | ------------------------------------------------ |
| Keep display active         | Disabled/5s/15s/30s/1min/2min/5min | 30s          | Delay before display turns off after pause/stop  |
| Time display during persist | Freeze/Countdown                   | Freeze       | What to show in time area when paused            |
| Queue progress mode         | Single Track/Full Queue            | Single Track | How cassette/turntable animations track progress |


### Keep Display Active

Prevents screen flicker during track changes by keeping the display running briefly after playback stops. Volumio sends a stop-play sequence on next/prev, which would otherwise cause visible restart.

- **Disabled**: Display stops immediately on pause/stop
- **5s-5min**: Display remains active for selected duration

### Time Display Modes

- **Freeze**: Shows track time at moment of pause (default)
- **Countdown**: Shows time until display turns off (orange color)

Soloist (and stock Spotify Connect) sessions stay `volatile: true` for the whole session. Pause is still a genuine persist: the host keeps `/tmp/peppy_persist` so freeze/countdown work, including on turntable skins. The file is cleared on volatile stop or handoff, not on pause.

**Time fonts:** Position and color for time remaining, elapsed, and total are set in the plugin; **font and font size** for each of the three time fields are configured per theme in `meters.txt` (`time.remaining.font`, `time.remaining.fontsize`, and the same for elapsed and total). If not set, each field uses the global `font.size.digi` and the default digi TTF. See the [meters.txt reference — Time Display](meters.txt-Reference#time-display) for full control and backward compatibility.

### Queue Progress Mode

Controls how cassette reels and turntable tonearm track playback progress:

- **Single Track**: Animations based on current track duration (default)
- **Full Queue**: Animations span the entire playlist - reels/tonearm move across all queued tracks

Falls back to single track for webstreams or when queue is empty.

## Remote Display Settings

Stream visualization data to remote displays on your network (e.g. another Pi or Ubuntu PC). See [[Remote-Display]] for client installation and usage.


| Setting              | Options                      | Default        | Description                                    |
| -------------------- | ---------------------------- | -------------- | ---------------------------------------------- |
| Enable Remote Server | On/Off                       | Off            | Enable network streaming of visualization data |
| Server Mode          | Server Only / Server + Local | Server + Local | Display mode when server is enabled            |
| Discovery Port       | 1024-65535                   | 5579           | UDP port for server discovery broadcasts       |
| Meters Data Port     | 1024-65535                   | 5580           | UDP port for audio level data                  |
| Spectrum Data Port   | 1024-65535                   | 5581           | UDP port for spectrum FFT data                 |
| Config Sync Interval | 1-60                         | 1              | Seconds between config checks for remote sync  |


**Server modes:**

- **Server Only**: Headless mode — runs dedicated network+metadata runtime only (no local render pipeline/window/display updates).
- **Server + Local**: Streams data and shows visualization locally (default render pipeline).

Clients discover the server via UDP broadcast (Discovery Port), receive meter level data on Meters Data Port, and spectrum FFT data on Spectrum Data Port. Configuration and templates are fetched from the plugin API and SMB.

## Backup and Restore

The **Continuity Engine** saves named snapshots of your plugin settings to Internal Storage, where they survive plugin uninstall and reinstall. Use it before updates, before experiments, or to juggle multiple setups.

Settings are split into three sub-sections, each with its own Apply button:

### Create Backup

Type a short descriptive name (letters, digits, spaces, dots, hyphens and underscores, max 64 characters) and click **Create backup**. The current plugin settings are saved as a new snapshot. If the name already exists the request is rejected with a toast - delete the existing one first or pick a different name.

### Restore Backup

Pick an existing backup from the dropdown and click **Restore selected backup**. The backup is validated before any live file is touched, so a corrupt backup cannot damage your current config. On success the meter restarts with the restored settings on its next trigger.

### Delete Backup

Pick an existing backup from the dropdown and click **Delete selected backup**. The backup directory and all its files are removed from Internal Storage. Deletion is permanent.

Each backup contains `config.json`, the PeppyMeter `config.txt`, and the PeppySpectrum `config.txt`, plus a manifest describing the backup. Backups live at `/data/INTERNAL/peppy_screensaver/backups/<n>/` and are never touched by plugin uninstall.

See [[Backup-and-Restore]] for the full guide.

## Debug Settings


| Setting     | Options                 | Default | Description       |
| ----------- | ----------------------- | ------- | ----------------- |
| Debug Level | Off/Basic/Verbose/Trace | Off     | Logging verbosity |


### Debug Levels

- **Off**: No logging (recommended for normal use)
- **Basic**: Startup, errors, key state changes
- **Verbose**: Configuration details (includes Basic)
- **Trace**: Component-specific logging (includes Verbose)

When **Trace** is selected, 20 additional switches appear to enable logging for specific components. See [[Debug-and-Logging]] for details.

Log output: `/tmp/peppy_debug.log`

## Profiling Settings

Optional performance profiling for development and troubleshooting.


| Setting                 | Description                     |
| ----------------------- | ------------------------------- |
| Enable Timing Profiling | Record function execution times |
| Enable Count Profiling  | Record function call counts     |


Profiler output: `/tmp/peppy_profile.txt`

**Note:** Profiling adds overhead. Disable after troubleshooting.

## Recommended Settings by Device

### Pi 5

- Frame Rate: 30 (VU meters) / 15-20 (spectrum)
- Update Interval: 2
- Rotation Quality: High
- Meter Timing Delay: 10

### Pi 4

- Frame Rate: 30 (VU meters) / 15-20 (spectrum)
- Update Interval: 2
- Rotation Quality: Medium
- Meter Timing Delay: 10

### Pi 3B

- Frame Rate: 20
- Update Interval: 3
- Rotation Quality: Low
- Meter Timing Delay: 15
- Use 800x480 skins only

