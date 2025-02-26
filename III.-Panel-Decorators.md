In UITweaks, each module is referenced to as a Panel Modifier since Beat Saber's HUD consists of multiple different panels that come together to form the HUD we all know and love. For example, there is a panel that controls the Multiplier, one that controls the Energy Bar, and so on and so forth. 

Every Panel Modifier has an `Enabled` option, and as such it will not be covered in each Panel Modifier's breakdown.


# Table of Contents
UITweaks has a total of 6 unique Panel Modifiers for the (up to) five panels that can be present. Click on one to jump to its section:
1. [Multiplier Ring](#multiplier-ring)
2. [Energy Bar](#energy-bar)
3. [FC Lines](#full-combo-lines)
4. [Progress Bar](#progress-bar)
5. [Multiplayer Position](#multiplayer-position)
6. [Miscellaneous](#miscellaneous)


# **Multiplier Ring**
This Panel Modifier controls the customization of the Multiplier Ring, but does not effect the text itself. 

| Setting | Value Type |
| --- | --- |
| Ring Color (1x, 2x, 4x, 8x) | Color |
| Rainbow Animation on 8x Multiplier | True/False |
| Smooth Transition | True/False |

## Ring Color
As the name suggests, this configuration option controls the color of the multiplier ring depending on your current multiplier.

## Rainbow Animation
If enabled, this option controls whether the multiplier ring should have a rainbow animation when the player is at an 8x (full) multiplier.

## Smooth Transition
If enabled, this option will enable a smooth transition from one multiplier stage's color to another. This setting **will not** smoothly transition into the Rainbow animation if it is enabled, but instead will always transition into the configured 8x color.

_[Jump to Top](#table-of-contents)_


# **Energy Bar**
The Energy Bar Panel Modifier controls the color of the Energy Bar, but does not control the color of the No and Full Energy images that are on either side of the bar.

| Setting | Value Type |
| --- | --- |
| Energy Bar Colors (Low, Middle, High) | Color |
| Rainbow Animation on Full Energy | True/False |

## Energy Bar Colors
The Energy Bar's color is controlled by three child settings; one for Low Energy; one for Half Energy; and one for Full Energy.

The color of the energy bar is determined by taking the current energy value and finding the average color between the anchor points (settings):
| Energy Value | Anchor Points |
| --- | --- |
| 0 | Low |
| 0.01 - 0.49 | Low, Half |
| 0.5 | Half |
| 0.51 - 0.99 | Half, Full |
| 1 | Full |

> **4-Lives**

Each battery bar segment is colored according to the colors defined in the energy bar, with the corresponding anchor points, in order from left to right: **0%, 25%, 75%, 100%.**

> **1-Life**

The Energy Bar is colored using the Full Energy color. If the Rainbow Animation option is enabled, the Energy Bar will animate.

## Rainbow Animation
If enabled, this option controls whether the energy bar should have a rainbow animation when the player is at full energy. This animation is also active when playing with 1-Life Mode enabled.

_[Jump to Top](#table-of-contents)_


# **FC Lines**
The Combo Panel Modifier only controls the lines that are present whenever the player has a full-combo, but does not effect the Combo text or number itself.

| Setting | Value Type |
| --- | --- |
| Top / Bottom Line Colors (Solid) | Color |
| Gradient Lines | True/False |
| Top / Bottom Line Colors (Left/Right) | Color |
| Mirror Top Line | True/False |

## Top / Bottom Line Colors (Solid)
The Panel Modifier will use these two colors to color the Full-Combo lines. The top and bottom lines are independent and can be configured separately.

## Gradient Lines
This setting unlocks extensive customization of the Full-Combo lines by allowing each line to have a gradient, both of which can be independent from each other.

**Every setting from this point on will only be active if this specific setting is enabled!**

## Top / Bottom Line Colors (Left/Right with Gradient) 
This setting group controls the gradient points that are used for each line. By default, the top and bottom line gradients are independent and can be configured separately, but this can be changed by enabling "Mirror Top Line".

## Mirror Top Line [True / False]
This option will cause both lines' gradients to be the same, except the bottom line's gradient will be reflected horizontally from the top line. Enabling this option will result in easy parity for both lines.

_[Jump to Top](#table-of-contents)_


# **Progress Bar**
The Progress Bar's Panel Modifier controls the color of the progress bar, but does not effect the text elements.

| Setting | Value Type |
| --- | --- |
| Component Colors (Group) | Color |
| Display Type | UITweaks.DisplayType | 
| Song Start / End Colors | Color |

## Component Colors (Background, Fill, Handle)
There are three different components that make up the Progress Bar as a whole: the background, the fill, and the handle.

| Panel Component | Description |
| --- | --- |
| Background | The (slightly transparent) background of the progress bar |
| Fill | The bar that shows how far you are into a song |
| Handle | The tick mark at the front of the progress bar |

Each of these components can be colored individually.

## Display Type (Fixed or Fade)
Changes the rendering mode of the progress panel:
- Fixed : All components keep their colors as the song progresses.
- Fade : The "Fill" component of the progress bar will fade between two colors as the song progresses.

## Song Start / End Colors
**These settings are only applied if the previous setting is enabled!**

The Song Start and End colors are the two colors the Panel Modifier uses to color the Fill component as the song progresses, and the Panel Modifier will average out the two for a given time within the song.

_[Jump to Top](#table-of-contents)_


# **Multiplayer Position**
This Panel Modifier controls the color of the Position panel while in a multiplayer game.

| Setting | Value Type |
| --- | --- |
| Position Place Colors | Color |
| Disable First Place Animation | True/False |
| Static Color for Static Panel | True/False |
| Static Panel Color | True/False |

## Position Color (1st - 5th)
The Panel Modifier will color the entire panel with a given color depending on your position within the lobby. Each position has its own setting.

## Disable First Place Animation
This option determines whether the Panel Modifier should hide the animation (pulsating "1") whenever the player is in 1st Place.

## Static Color for Static Panel
The Panel Modifier can make the Static Panel ("/ x" where x is the lobby player count) use a static color instead of it being dynamic based off of your current position in the lobby.

## Static Panel Color
**This setting is only active if the previous setting is enabled!**

This setting determines the color of the static component of the Position Panel.

_[Jump to Top](#table-of-contents)_


# **Miscellaneous**
The Miscellaneous Panel Modifier is always present and provides minor tweaks to some UI elements.

| Setting | Value Type |
| --- | --- |
| Italicize Combo, Score, or Rank Panels | True/False |
| Rainbow Speed | Number |
| Color Rank Letters | True/False |
| Rank Colors | Color |
| Rainbow on SS Rank | True/False |

## Restore Italics
Restores italics on certain HUD elements. There are 3 HUD elements with toggle-able italics settings.

| Panel | Description |
| --- | --- |
| Combo | Italicizes the Texts on the Combo Panel |
| Score | Italicizes the Numbers on the Score Panel |
| Rank | Italicizes the Rank Letter and Percentage on the Score Panel |

## Rainbow Speed [Range: 0.1, 1]
Controls how fast or slowly the rainbow animation plays on a global level.

## Allow Rank Coloring
Allows you to color the rank letters on the rank panel, similarly to how Counters+ does so. This part of the mod automatically disables itself if Counters+ is installed.

## Rainbow on SS Rank
Enables a rainbow animation on SS rank.

## Rank Colors
Allows you to choose unique colors for every possible rank (SS, S, etc.)

| Rank Letter | Rank Percent |
| --- | --- |
| SS | 100% - 90% |
| S | 89.9% - 80% |
| A | 79.9% - 65% |
| B | 64.9% - 50% |
| C | 49.9% - 35% |
| D | 34.9% - 20% |
| E | 19.9% - 0% |

_[Jump to Top](#table-of-contents)_