In UITweaks, each module is referenced as a Panel Modifier since Beat Saber's HUD consists of multiple different panels that come together to form the HUD we all know and love. For example, there is a panel that controls the Multiplier, one that controls the Energy Bar, and so on and so forth. 

Every Panel Modifier has an `Enabled` option that can be toggled, so they will not be covered in each Panel Modifier's breakdown.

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
The Multiplier Ring Panel Modifier controls the customization of the Multiplier Ring, but does not effect the text itself. 

## Options
1. Ring Color (1x, 2x, 4x, 8x)
2. Rainbow Animation on 8x Multiplier
3. Smooth Transition

## Ring Color [ Color Setting ]
As the name suggests, this configuration option controls the color of the multiplier ring depending on your current multiplier.

## Rainbow Animation [ True / False ]
This option controls whether the multiplier ring should have a rainbow animation when the player is at an 8x (full) multiplier.

## Smooth Transition [ True / False ]
This option is a bit clunky, and will enable a smooth transition from one multiplier's color to another. This effect is sometimes unnoticeable depending on the map and colors that are being used.

This setting **will not** smoothly transition into the Rainbow animation if it is enabled, but instead will always transition into the configured 8x color.

[Jump to Top](#table-of-contents)

***

# _Energy Bar_
The Energy Bar Panel Modifier controls the color of the Energy Bar, but does not control the color of the No and Full Energy images that are on either side of the bar.

## Options
1. Energy Bar Color (Low, Middle, High)
2. Rainbow Animation on Full Energy

## Energy Bar Color [ Color Setting ]
The Energy Bar's color is controlled by three child settings; one for Low Energy; one for Half Energy; and one for Full Energy.

The color of the energy bar is determined by taking the current energy value and finding the average color between the anchor points:
| Energy Value | Anchor Points |
| --- | --- |
| 0 | Low |
| 0.01 - 0.49 | Low, Half |
| 0.5 | Half |
| 0.51 - 0.99 | Half, Full |
| 1 | Full |

In 1-Life or 4-Lives mode, the energy bar colors work as expected:

### 4-Lives
Each Battery Segment is colored based on the anchors above using the values of `0`, `0.34`, `0.66`, and `1` from left to right.

### 1-Life
The Energy Bar is colored using the Full Energy color _UNLESS_ the Rainbow option is enabled, in which case the Energy Bar will animate.

## Rainbow Animation [ True / False ]
This option controls whether the energy bar should have a rainbow animation when the player is at full energy. This animation is always synchronized with the Multiplier Ring animation, as they run on the same clock.

This animation is also active when playing with 1-Life Mode enabled.

[Jump to Top](#table-of-contents)

***

# Full-Combo Lines


[Jump to Top](#table-of-contents)

***

# Progress Bar


[Jump to Top](#table-of-contents)

***

# Multiplayer Position


[Jump to Top](#table-of-contents)

***

# Miscellaneous


[Jump to Top](#table-of-contents)