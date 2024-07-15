# Heck Suite Integration (Mapping)
As of UITweaks v3.0.9, `SettableSetting` wrappers were publicly exposed within the UITweaks namespace, which allow mappers to modify the mod's configuration prior to starting a level.

An example of a map that takes advantage of this feature would be the map [Heliov](https://beatsaver.com/maps/27ade) by Swifter and Mawntee. (In fact, it was this map that provoked me to add these wrappers into the mod! Thanks Mawntee!)

## Exposed Settings
Mappers are only given access to the `enabled` property within a given `PanelDecorator`'s configuration. There may be support for more settings in the future, but this is unlikely due to how extensive the configuration system is.

### Available Properties:
- `<bool> _multiplierEnabled`
- `<bool> _energyEnabled`
- `<bool> _comboEnabled`
- `<bool> _positionEnabled`<sub>[1]</sub>
- `<bool> _progressEnabled`

_[1]: The Position Panel is only present within a multiplayer environment._  

## Using UITweaks' `SettableSettings`' Wrappers
To use these settings in your map, add the following information to your `info.dat` file within your chart's folder:

```json
"_customData": {
  "_settings": {
    "_uiTweaks": {
      "_multiplierEnabled": false,
      // ...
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
          // ...
        }
      }
    }
  }]
}]
```