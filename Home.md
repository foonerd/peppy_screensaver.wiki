> **This project is closed (October 2026) and this repository is archived.**
>
> PeppyMeter Screensaver for Volumio is succeeded by **[Glass](https://github.com/foonerd/glass)**, a display for Volumio players that draws the same meter, spectrum, turntable and cassette themes with an engine of its own. Glass takes over an installed PeppyMeter Screensaver's themes and settings when it is first installed. Releases, documentation and support continue there: the [repository](https://github.com/foonerd/glass), its [wiki](https://github.com/foonerd/glass/wiki) and its [issues](https://github.com/foonerd/glass/issues). The themes continue in [glass_templates](https://github.com/foonerd/glass_templates).
>
> Nothing here is updated any more. The repository stays readable for reference.

# PeppyMeter Screensaver for Volumio 4

VU meter and spectrum analyzer screensaver plugin for Volumio 4.x (Bookworm).

> **Glass has taken over.** [Glass](https://github.com/foonerd/glass) is the successor of this plugin: the same themes, painted by a native display that needs about half the processor time and a tenth of the memory. Release 3.5.0 is the transition release and the last one of PeppyMeter Screensaver. It installs and runs as before, and stays stopped while Glass is enabled. To move: install Glass from its [releases](https://github.com/foonerd/glass/releases) and enable it; Glass takes over the themes and settings and offers to disable this plugin. Uninstall this plugin once Glass runs; with the themes set to be kept on uninstall, they stay for Glass to adopt.

## Overview

PeppyMeter Screensaver displays real-time audio visualizations including VU meters, spectrum analyzers, and animated turntable/cassette deck skins. The plugin captures audio data via ALSA and renders visualizations with album art, track info, playback state indicators, and animated elements. Skins can also show decorative art from the track folder and an artist fanart slideshow (see [[Plugin-Settings]] → Themes & Artwork). You can also stream the visualization to other devices on your network (Remote Display).

## Quick Links

- [[Installation]] - Getting started
- [[Plugin-Settings]] - UI configuration options
- [[Backup-and-Restore]] - Continuity Engine: save and restore plugin settings across reinstalls
- [[meters.txt-Reference]] - Skin configuration parameters
- [[Spectrum-Configuration]] - Spectrum analyzer setup
- [[Skin-Creation-Guide]] - Creating custom skins
- [[Community-Templates]] - Download and contribute templates
- [[Troubleshooting]] - Common issues and solutions
- [[Debug-and-Logging]] - Debug levels and trace switches
- [[Remote-Display]] - Stream visualization to other devices

## Requirements

| Device | Status | Notes |
|--------|--------|-------|
| Pi 5 | Excellent | Best performance |
| Pi 4 | Good | Recommended |
| Pi 3B/3B+ | Minimum | Use 800x480, avoid heavy skins |
| Pi Zero 2 W | Marginal | Not recommended |
| x64 | Excellent | Lowest CPU usage |

## Credits

- PeppyMeter/PeppySpectrum: [project-owner](https://github.com/project-owner)
- Original Volumio plugin: [2aCD](https://github.com/2aCD-creator)
- Volumio 4 adaptation: [foonerd](https://github.com/foonerd)
- Testing and Python work: [Wheaten](https://github.com/WheatenSudo)
