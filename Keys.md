# Keys
PewPewJson consists of many keys and many possible values.
## Note:
The values in this page show what they mean. If you try to add them as-is, it <ins>will fail</ins>.
***
 not work

## `object` _options_
```json
{
  "options": {
  }
}
```
`options` object holds options for level and player.

## `number_array` _level_size_
```json
{
  "options": {
    "level_size": ["width", "height"]
  }
}
```
`level_size` defines the size of the level. It must be in range between 1 and 6000.

## `int` _shields_
```json
{
  "options": {
    "shields": "amount_of_shields"
  }
}
```
`shields` defines how much shields should player have at the beginning of the game.

## `number_array` _player_position_
```json
{
  "options": {
    "player_position": ["x", "y"]
  }
}
```
`player_position` defines the place where player will begin the game.

## `string` _cannon_type_
```json
{
  "options": {
    "cannon_type": "CannonType enum"
  }
}
```
`cannon_type` defines the weapon player will be using. More information on enums: [ppl-utils wiki](https://github.com/jyaif/ppl-utils/wiki/API_pewpew_lib#enums)

## `string` _cannon_frequency_
```json
{
  "options": {
    "cannon_frequency": "CannonFrequency enum"
  }
}
```
`cannon_frequency` defines the weapon's frequency. More information on enums: [ppl-utils wiki](https://github.com/jyaif/ppl-utils/wiki/API_pewpew_lib#enums)