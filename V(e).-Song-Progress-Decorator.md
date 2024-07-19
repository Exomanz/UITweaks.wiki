# `SongProgressPanelDecorator` Settings

- `bool` Enabled (true)
  - Controls the active state of the `PanelDecorator`
- `UITweaks.RenderMode` RenderMode (RenderMode.Fixed)
  - Controls the render mode of the `PanelDecorator`.
  - Possible Values:
    - `Fixed (0)` - The Background, Knob, and Fill will all be statically colored for the entire song.
    - `Fade (1)` - The Background and Knob will be statically colored, but the Fill component will fade between two colors as the song progresses. *<sub>see below</sub>*
- `Color` BG (white)
  - Controls the color of the background component of the progress bar. 
This is always colored with an alpha of 25%.
- `Color` Handle (white)
  - Controls the color of the knob component of the progress bar.
- `Color` Fill (white)
  - The Color of the Fill component of the progress bar.
  - This setting is ignored when `RenderMode` is set to `Fade`.
- `Color` StartColor (red)
  - The Color the Fill component will be at the start of the song.
- `Color` EndColor (green)
  - The Color the Fill component will be at the end of the song.