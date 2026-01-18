# Community Templates

User-contributed skins and templates for PeppyMeter Screensaver.

## Template Repository

Community templates are hosted separately from the plugin:

**https://github.com/foonerd/peppy_templates**

## Browsing Templates

The template repository includes a catalog organized by resolution:

- 800x480 (Pi displays)
- 1024x600
- 1280x720 (720p)
- 1920x1080 (1080p)

Each template includes a preview image and configuration files.

## Installing Templates

### VU Meter Templates

1. Download the zip file from `template_peppy/` folder
2. Extract the zip
3. Copy extracted folder to `/data/INTERNAL/peppy_screensaver/templates/`
4. Restart plugin or select new meter in settings

### Spectrum Templates

1. Download the zip file from `templates_spectrum/` folder
2. Extract the zip
3. Copy extracted folder to `/data/INTERNAL/peppy_screensaver/templates_spectrum/`

### Combined Templates (Meter + Spectrum)

1. Download the zip file from `templates_peppy_spectrum/` folder
2. Extract the zip
3. Copy `templates/` contents to `/data/INTERNAL/peppy_screensaver/templates/`
4. Copy `templates_spectrum/` contents to `/data/INTERNAL/peppy_screensaver/templates_spectrum/`

## Contributing Templates

Want to share your custom skins?

See the contribution guidelines in the template repository:

**[CONTRIBUTING.md](https://github.com/foonerd/peppy_templates/blob/main/CONTRIBUTING.md)**

### Quick Summary

1. Create template with meters.txt and preview.png
2. Package as zip file
3. Submit via pull request to peppy_templates repo
4. Automation generates catalog entry

### Documentation

Configuration reference for template creators:

- [METERS.md](https://github.com/foonerd/peppy_templates/blob/main/docs/METERS.md) - VU meter parameters
- [SPECTRUM.md](https://github.com/foonerd/peppy_templates/blob/main/docs/SPECTRUM.md) - Spectrum parameters

## Template Features

Templates can include:

| Feature | Description |
|---------|-------------|
| VU meters | Circular (needle) or linear (bar) |
| Spectrum analyzer | Frequency visualization |
| Album art | Static or rotating |
| Vinyl turntable | Spinning disc under album art |
| Cassette reels | Rotating tape spools |
| Tonearm | Animated arm tracking playback |
| Track info | Scrolling artist/title/album |

## Support

For template issues:
- Check template repository issues
- Volumio community forum

For plugin issues:
- See [[Troubleshooting]]
