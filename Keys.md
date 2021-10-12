# Keys
PewPewJson consists of many keys and many possible values.
## Note:
The values in this page show what they mean. If you try to add them as-is, they <ins>will not work</ins>.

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

## `integer` _shields_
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

## `number` _camera_distance_
```json
{
  "options": {
    "camera_distance": "zoom"
  }
}
```
`camera_distance` defines camera's zoom. Bigger values cause zoom out, while smaller values cause zoom in.

## `string` _move_joystick_color / shoot_joystick_color_
```json
{
  "options": {
    "move_joystick_color": "rgba hex value without any # or 0x'es",
    "shoot_joystick_color": "rgba hex value without any # or 0x'es"
  }
}
```
`move_joystick_color` and shoot_joystick_color define move joystick's and shoot joystick's colors respectively.

## `number` _camera_rotation_x_axis_
```json
{
  "options": {
    "camera_rotation_x_axis": "rotation"
  }
}
```
`camera_rotation_x_axis` defines camera's rotation along the `x` axis. If you want to make the game look like third person 3D game, try values before -1, and if you want cursed pewpew, try values above 1.

## `boolean` _respawn_enemies_
```json
{
  "options": {
    "respawn_enemies": "true / false"
  }
}
```
`respawn_enemies` instructs the compiler to add a piece of code that lets enemies respawn once they were killed.

## `boolean` _use_helpers_
```json
{
  "options": {
    "use_helpers": "true / false"
  }
}
```
`use_helpers` instructs the compiler to add a piece of code that lets you have shield and cannon boxes. **Warning**: the compiler **DOES NOT** give the helpers, but they can be easily gotten by copying `helpers` folder from `sample_useful_helpers` sample level.

## `object` _mesh_options_
```json
{
  "mesh_options": {
  }
}
```
`mesh_options` object contains information for compiler generated mesh.

## `string` _mesh_color_
```json
{
  "mesh_options": {
    "mesh_color": "rgba hex value without any # or 0x'es",
  }
}
```
`mesh_color` defines color for compiler generated mesh.

## `object` _helper_extras_
```json
{
  "helper_extras": {
  }
}
```
`helper_extras` object holds settings for helper-exclusive options. To use them, make sure you have `use_helpers` turned on.

## `boolean` _use_shield_box / use_cannon_box_
```json
{
  "helper_extras": {
    "use_shield_box": "true / false",
    "use_cannon_box": "true / false"
  }
}
```
`use_shield_box` and `use_cannon_box` instruct the compiler whether to add shield box and (or) cannon box code or not respectively.

## `integer` _shield_box_modulo / cannon_box_modulo_
```json
{
  "helper_extras": {
    "shield_box_modulo": "ticks",
    "cannon_box_modulo": "ticks"
  }
}
```
`shield_box_modulo` and `cannon_box_modulo` define what modulo has to be at that time to spawn a shield box and (or) a cannon box respectively.


## `integer` _modulo_max_
```json
{
  "helper_extras": {
    "modulo_max": "ticks"
  }
}
```
`modulo_max` defines the max modulo.

## `object_array` _entities_
```json
{
  "entities": [
  ]
}
```
`entities` array holds all objects containing entity information.

## `object` _Asteroid entity_
```json
{
  "entity_type": "ASTEROID",
  "attributes": ["number: x", "number: y"]
}
```

## `object` _BAF entity_
```json
{
  "entity_type": "BAF",
  "attributes": ["number: x", "number: y", "number: angle", "number: speed", "integer: lifetime (-1 to disable this feature)"]
}
```

## `object` _Blue BAF entity_
```json
{
  "entity_type": "BAF_BLUE",
  "attributes": ["number: x", "number: y", "number: angle", "number: speed", "integer: lifetime (-1 to disable this feature)"]
}
```

## `object` _Red BAF entity_
```json
{
  "entity_type": "BAF_RED",
  "attributes": ["number: x", "number: y", "number: angle", "number: speed", "integer: lifetime (-1 to disable this feature)"]
}
```

## `object` _Bomb entity_
```json
{
  "entity_type": "BOMB",
  "attributes": ["number: x", "number: y"],
  "bomb_type": "BombType enum"
}
```
More information on enums: [ppl-utils wiki](https://github.com/jyaif/ppl-utils/wiki/API_pewpew_lib#enums)

## `object` _Customizable entity_
```json
{
  "entity_type": "CUSTOMIZABLE_ENTITY",
  "attributes": ["number: x", "number: y"],
  "mesh_path": "path to mesh, but without /dynamic/"
}
```

## `object` _Inertiac entity_
```json
{
  "entity_type": "INERTIAC",
  "attributes": ["number: x", "number: y", "number: acceleration", "number: angle"]
}
```

## `object` _Mothership entity_
```json
{
  "entity_type": "MOTHERSHIP",
  "attributes": ["number: x", "number: y", "number: angle"],
  "mothership_type": "MothershipType enum"
}
```
More information on enums: [ppl-utils wiki](https://github.com/jyaif/ppl-utils/wiki/API_pewpew_lib#enums)

## `object` _Rolling cube entity_
```json
{
  "entity_type": "ROLLING_CUBE",
  "attributes": ["number: x", "number: y"],
  "wall_collisions": "true / false"
}
```

## `object` _Rolling sphere entity_
```json
{
  "entity_type": "ROLLING_SPHERE",
  "attributes": ["number: x", "number: y", "number: angle", "number: speed"]
}
```

## `object` _Wary entity_
```json
{
  "entity_type": "WARY",
  "attributes": ["number: x", "number: y"]
}
```

## `object` _UFO entity_
```json
{
  "entity_type": "UFO",
  "attributes": ["number: x", "number: y"],
  "wall_collisions": "true / false"
}
```