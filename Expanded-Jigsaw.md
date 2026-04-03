The expanded jigsaw structure class is essentially a jailbroken version of minecraft's in-built jigsaw system. This feature is only available on 1.20.1 and will not be forward ported by me.

## Setup & Usage
To use the Expanded Jigsaw, your structure must be registered like a normal jigsaw
```json
{
  "type": "dotzip:expanded_jigsaw",
  "biomes": "#minecraft:is_overworld",
  "step": "underground_structures",
  "terrain_adaptation": "bury",
  "spawn_overrides": {},
  "start_pool": "dotzip:example/start_pool",
  "size": 10,
  "start_height": {
    "type": "minecraft:uniform",
    "min_inclusive": { "absolute": -40 },
    "max_inclusive": { "absolute": -20 }
  },
  "max_distance_from_center": 1160,
  "use_expansion_hack": false
}
```
After creating your structure json, continue adding you structure_set and pools as you would with normal jigsaw structures

For reading on how to create structures, please refer to the [Minecraft Wiki](https://minecraft.wiki/w/Tutorial:Custom_structures)