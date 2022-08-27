In UITweaks, each module is referenced as a Panel Modifier since Beat Saber's HUD consists of multiple different panels that come together to form the HUD we all know and love. For example, there is a panel that controls the Multiplier, one that controls the Energy Bar, and so on and so forth. 

Every Panel Modifier has an `enabled` option that can be toggled, so they will not be covered in each Panel Modifier's breakdown.

***

# Table of Contents
UITweaks has a total of 6 unique Panel Modifiers for the (up to) five panels that can be present:
1. [Multiplier Ring](#multiplier-ring)
2. [Energy Bar](#energy-bar)
3. [Full-Combo Lines](#full-combo-lines)
4. [Progress Bar](#progress-bar)
5. [Multiplayer Position](#multiplayer-position)
6. [Miscellaneous Tweaks](#miscellaneous)

Click on one to jump to it's section!
***

# _Multiplier Ring_
This Panel Modifier controls the customization of the Multiplier Ring, but does not effect the text itself. 

## Options
1. Ring Color (1x, 2x, 4x, 8x)
2. Rainbow Animation on 8x Multiplier
3. Smooth Transition

## Ring Color [Color Setting]
As the name suggests, this configuration option controls the color of the multiplier ring depending on your current multiplier.

## Rainbow Animation [True / False]
This option controls whether the multiplier ring should have a rainbow animation when the player is at an 8x (full) multiplier.

## Smooth Transition [True / False]
This option will enable a smooth transition from one multiplier's color to another; but sometimes, this effect is unnoticeable depending on the map and colors that are being used.

This setting **will not** smoothly transition into the Rainbow animation if it is enabled, but instead will always transition into the configured 8x color.

[Jump to Top](#table-of-contents)
***

# _Energy Bar_
The Energy Bar Panel Modifier controls the color of the Energy Bar, but does not control the color of the No and Full Energy images that are on either side of the bar.

## Options
1. Energy Bar Color (Low, Middle, High)
2. Rainbow Animation on Full Energy

## Energy Bar Color [Color Setting]
The Energy Bar's color is controlled by three child settings; one for Low Energy; one for Half Energy; and one for Full Energy.

The color of the energy bar is determined by taking the current energy value and finding the average color between the anchor points (settings):
| Energy Value | Anchor Points |
| --- | --- |
| 0 | Low |
| 0.01 - 0.49 | Low, Half |
| 0.5 | Half |
| 0.51 - 0.99 | Half, Full |
| 1 | Full |

In 1-Life or 4-Lives mode, the energy bar colors work as expected:

### 4-Lives
Each Battery Segment is colored based on the anchors above using the values of `0`, `0.34`, `0.66`, and `1` from left (no energy) to right (full energy).

### 1-Life
The Energy Bar is colored using the Full Energy color. If the Rainbow Animation option is enabled, the Energy Bar will animate.

## Rainbow Animation [True / False]
This option controls whether the energy bar should have a rainbow animation when the player is at full energy. This animation is always synchronized with the Multiplier Ring animation, as they run on the same clock.

This animation is also active when playing with 1-Life Mode enabled.

[Jump to Top](#table-of-contents)
***

# _Full-Combo Lines_
The Combo Panel Modifier only controls the lines that are present whenever the player is sustaining a full-combo, but does not effect the Combo text or number.

## Options
1. Top / Bottom Line Color (Solid)
2. Gradient
3. Top / Bottom Line Color (Left / Right)
4. Mirror Top Line

## Top / Bottom Line Colors (Solid) [Color Setting] 
The Panel Modifier will use these two colors to color the Full-Combo lines--the top and bottom lines are independent and can be configured separately.

## Gradient [True / False]
This setting unlocks extensive customization of the Full-Combo lines by allowing each line to have a gradient, both of which can be independent from each other.

Every setting from this point on will only be active if this setting is `true`.

## Top / Bottom Line Colors (Left/Right with Gradient) [Color Setting]
This setting group controls the gradient points that are used for each line. By default, the top and bottom line gradients are independent and can be configured separately, but this can be changed by setting "Mirror Top Line" to `true`. See the option for an explanation.

## Mirror Top Line [True / False]
This option will cause both lines' gradients to be the same, except the bottom line's gradient will be reflected horizontally from the top line.
Enabling this option will result in easy parity for both lines.

[Jump to Top](#table-of-contents)
***

# _Progress Bar_
The Progress Bar's Panel Modifier controls the color of the progress bar, but does not effect the text elements.

## Options
1. Component Colors
2. Fade Fill Type
3. Song Start / End Colors

## Component Colors (Background, Fill, Handle) [Color Setting]
There are three different components that make up the Progress Bar as a whole: the background, the fill, and the handle.

| Component | Description |
| --- | --- |
| Background | The (slightly transparent) background of the progress bar |
| Fill | The bar that shows how far you are into a song |
| Handle | The tick mark at the front of the progress bar |

Each of these components can be colored individually.

## Fade Fill Type [True / False]
This option determines whether the Panel Modifier should use a solid color for the Fill, or fade from one color to another as the song progresses.

## Song Start / End Colors [Color Setting]
These settings are only applied if the previous setting is `true`.

The Song Start and End colors are the two colors the Panel Modifier uses to color the Fill component as the song progresses, and the Panel Modifier will average out the two for a given time within the song.

[Jump to Top](#table-of-contents)
***

# _Multiplayer Position_
**CURRENTLY BROKEN AS OF SIRAUTIL V3, BUT WILL BE FIXED EVENTUALLY.**

This Panel Modifier controls the color of the Position panel while in a multiplayer game.

## Options
1. Position Place Color
2. Disable First Place Animation
3. Static Color for Static Panel
4. Static Panel Color

## Position Color (1st - 5th) [Color Setting]
The Panel Modifier will color the entire panel with a given color depending on your position within the lobby. Each position has its own setting.

## Disable First Place Animation [True / False]
This option determines whether the Panel Modifier should hide the animation (pulsating "1") whenever the player is in 1st Place.

## Static Color for Static Panel [True / False]
The Panel Modifier can make the Static Panel ("/ x" where x is the lobby player count) use a static color instead of it being dynamic based off of your current position in the lobby.

## Static Panel Color [Color Setting]
This setting is only active if the previous setting is `true`.

This setting determines the color of the Static component of the Position Panel.

[Jump to Top](#table-of-contents)
***

# _Miscellaneous_
The Miscellaneous Panel Modifier is always present and provides minor tweaks to some UI elements.

## Options
1. Italicize Combo, Score, or Rank Panels

## Restore Italics [True / False]
Over the years and various UI updates, Beat Games alternated between straight and italicized HUD elements. Some players, such as myself, preferred the look of the italic HUD elements, so I brought them back.

There are 3 HUD Elements with toggle-able italics settings: Combo Panel, Score Panel, and Rank Panel.

| Panel | Description |
| --- | --- |
| Combo | Italicizes the Texts on the Combo Panel |
| Score | Italicizes the Numbers on the Score Panel |
| Rank | Italicizes the Rank Letter and Percentage on the Score Panel |

[Jump to Top](#table-of-contents)