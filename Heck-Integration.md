As of UITweaks v3.0.9, `SettableSetting` wrappers were publicly exposed within UITweaks which allow mappers to modify the mod's configuration prior to starting a level.

An example of a mod that takes advantage of this feature would be the map [Heliov](https://beatsaver.com/maps/27ade) by Swifter and Mawntee.

***

# Table of Contents
1. [Currently Available Settings](#currently-available-settings)
2. [Implementation](#implementation)

***

# _Currently Available Settings_
Since UITweaks is a very highly configurable mod, it would take many hours to fully implement the configuration and expose it to Heck's `SettableSettings` system. 

As of right now, there are only 5 settings that you as a mapper can use:
- `_multiplierEnabled`
- `_energyEnabled`
- `_comboEnabled`
- `_positionEnabled` <sup>[1]</sup>
- `_progressEnabled`

Each setting can only be assigned a boolean `true` or `false` value.

[1]: While this setting is available, the Position Panel is only present within multiplayer games, meaning that this setting will almost never (realistically) need to be used.

[Jump to Top](#table-of-contents)
***

# _Implementation_
In order to implement these settings into your map, you need to add the following information to your `info.dat` file within your chart's folder:

```json
"_customData": {
  "_settings": {
    "_uiTweaks": {
      "_multiplierEnabled": false,
      // and so on...
    }
  }
}
```
A more expanded view would look more like this:
```json
"_difficultyBeatmapSets": [{
  "_beatmapCharacteristicName": "Standard",
  "_difficultyBeatmaps": [{
    "_difficulty": "Easy",
    "_difficultyRank": 1,
    "_beatmapFileName": "EasyStandard.dat",
    "_noteJumpMovementSpeed": 16,
    "_noteJumpStartBeatOffset": 0,
    "_customData": {
      "_settings": {
        "_uiTweaks": {
          "_multiplierEnabled": false,
          // and so on...
        }
      }
    }
  }]
}]
```
If for some reason this implementation is not working, please open an [issue](https://github.com/Exomanz/UITweaks/issues) and I will attempt to assist you.

[Jump to Top](#table-of-contents)