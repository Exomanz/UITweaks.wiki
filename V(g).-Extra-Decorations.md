# `ExtraPanelDecorator` Settings
The ExtraPanelDecorator doesn't focus on one specific panel to modify, and instead contains a set of smaller tweaks that don't necessitate their own `PanelDecorator`.

- `bool` Enabled (true)
  - Controls the active state of the `PanelDecorator`.
  - In the `ExtraPanelDecorator`, this setting is always `true`. Individual tweaks can be enabled or disabled.
- `float` GlobalRainbowSpeed (0.5)
  - Controls the speed that all rainbow effects are applied.
  - Range: 0.1 - 1
- `bool` ItalicizeComboPanel (false)
  - Controls whether to apply italics to the Combo number and text.
- `bool` ItalicizeScore (false)
  - Controls whether to apply italics to the score number.
- `bool` ItalicizeImmediateRank (false)
  - Controls whether to apply italics to the immediate rank letter and percentage.
- `bool` AllowRankColoring (true)
  - Controls whether the immediate rank letter should be colored.
***
**Note:** The settings below are only active when `AllowRankColoring` is `true`.

- `bool` RainbowOnSSRank (false)
  - Controls whether to apply a rainbow effect to the immediate rank letter when the current player has an SS rank.
- `Color` RankSSColor (cyan)
  - The Color to apply to the immediate rank letter when the player has an SS rank.
  - This setting is ignored when `RainbowOnSSRank` is `true`.
- `Color` RankSColor (green)
  - The Color to apply when the immediate rank is S.
- `Color` RankAColor (yellow)
  - The Color to apply when the immediate rank is A.
- `Color` RankBColor (yellow-orange)
  - The Color to apply when the immediate rank is B.
- `Color` RankCColor (orange-red)
  - The Color to apply when the immediate rank is C.
- `Color` RankDColor (red)
  - The Color to apply when the immediate rank is D.
- `Color` RankEColor (red)
  - The Color to apply when the immediate rank is E.