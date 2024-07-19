# `ScoreMultiplierPanelDecorator` Settings

- `bool` Enabled (true)
  - Controls the active state of the `PanelDecorator`.
- `bool` SmoothTransition (false)
  - Controls the animation of the multiplier ring. If enabled, the color will fade into the next step as the ring closes.
- `bool` RainbowOnMaxMultiplier (true)
  - Controls whether the `PanelDecorator` will use a rainbow effect on an "8x" mutliplier.
- `Color` One (red)
  - The Color to use when the multiplier is "1x".
- `Color` Two (yellow)
  - The Color to use when the multiplier is "2x".
- `Color` Four (green)
  - The Color to use when the multiplier is "4x".
- `Color` Eight (cyan)
  - The Color to use when the multiplier is "8x". 
  - This setting is ingored when `RainbowOnMaxMultiplier` is enabled.