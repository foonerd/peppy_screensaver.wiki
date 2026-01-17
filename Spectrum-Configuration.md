# Spectrum Configuration

The spectrum analyzer displays real-time frequency visualization alongside VU meters.

## Enabling Spectrum in meters.txt

Add spectrum parameters to your meter section:

```ini
[MyMeterSkin]
config.extend = True

# Spectrum configuration
spectrum.visible = True
spectrum.name = spectrum_analyzer
spectrum.size = 400,200
spectrum.pos = 100,300
```

## Parameters

| Parameter | Description |
|-----------|-------------|
| `spectrum.visible` | Enable spectrum display: `True` or `False` |
| `spectrum.name` | Name of spectrum configuration in spectrum config |
| `spectrum.size` | Width,height in pixels |
| `spectrum.pos` | Position x,y on screen |

## Spectrum Config File

Spectrum behavior is defined in:
```
screensaver/spectrum/config.txt
```

This file controls bar count, colors, decay rates, and visual style.

## Integration with Meters

The spectrum renders within its defined rect and is clipped to prevent overflow. It draws at the meter layer in the Z-order:

1. Background
2. **Meters/Spectrum**
3. Reels/Vinyl
4. Album Art
5. Tonearm
6. Text/Metadata
7. Foreground

## Performance Considerations

Spectrum analysis adds CPU load:

- Reduce `spectrum.size` for lower CPU
- Spectrum updates follow the global Update Interval setting
- On Pi 3B, consider disabling spectrum or using small sizes

## Available Spectrum Styles

Spectrum styles are defined in the spectrum module's config. Common styles include:

- Bar graphs (vertical bars)
- Mirrored bars (reflection effect)
- Gradient fills
- Peak hold indicators

Refer to the spectrum module documentation for customization options.

## Example: Small Spectrum Overlay

```ini
spectrum.visible = True
spectrum.name = small_bars
spectrum.size = 200,80
spectrum.pos = 540,600
```

## Example: Full Width Spectrum

```ini
spectrum.visible = True
spectrum.name = wide_spectrum
spectrum.size = 1200,150
spectrum.pos = 40,550
```

## Disabling Spectrum

To disable spectrum for a skin:

```ini
spectrum.visible = False
```

Or simply omit all spectrum parameters.
