# Tweaking Ore Generation using Ore-Tweaker

## Intro

Ore Tweaker has the option to let you tweak how ores spawn in the world. This is achieved by disabling the original ore-generation and replacing it with our own custom ore generation settings.

### Tweaking Modded Ores

Ore Tweaker works with some mods that use the standard vanilla Minecraft ore generation like Thermal Expansion. Mods
that use their own custom generation can not be tweaked by default.

Most mods allow you to disable their world-gen in their own config files so if you can do it you can then add your own [Custom Ore-Generation](https://github.com/EwyBoy/OreTweaker/wiki/Custom-Ore-Generation) by following this guide [here](https://github.com/EwyBoy/OreTweaker/wiki/Custom-Ore-Generation).

### Tweaking Ore-Generation

Tweaking ore-generation is fairly easy and can be done by editing the files inside `../config/oretweaker/data/`.

#### Example:
The example below will first disable both coal and iron ores normal world-generation and then replace it with our own custom generation as defined below.  
`coal_ore.json`
```json
{
  "oreConfig": [
    {
      "ore": "minecraft:coal_ore",
      "fillers": [
        "STONE_ORE_REPLACEABLES"
      ],
      "distribution": "UNIFORM",
      "minY": 136,
      "maxY": 256,
      "maxVeinSize": 17,
      "spawnRate": 30.0,
      "discardChanceOnAirExposure": 0.0,
      "biomeFilters": {
        "biomeBlacklist": [],
        "biomeWhitelist": [
          "OVERWORLD"
        ]
      },
      "replace": true
    }
  ]
}
```
* Coal ores in the overworld will now only spawn between y-136 and y-256 in veins up to 17 block large. The world-generator will attempt to spawn these veins 30 times per chunk with a uniform distribution. It will replace the vanilla minecraft coal generation with its own. 

## Multiple spawns for same ore
You can add multiple spawns for the same ore. In this case iron will spawn in huge veins in mountains, small veins inside desert sandstone and some extra iron ore spawns in badlands biomes.
```json
{
  "oreConfig": [
    {
      "ore": "minecraft:iron_ore",
      "fillers": [
        "STONE_ORE_REPLACEABLES"
      ],
      "distribution": "TRIANGLE",
      "minY": 64,
      "maxY": 384,
      "maxVeinSize": 30,
      "spawnRate": 15.0,
      "discardChanceOnAirExposure": 0.0,
      "biomeFilters": {
        "biomeBlacklist": [],
        "biomeWhitelist": [
          "MOUNTAIN"
        ]
      },
      "replace": true
    },
    {
      "ore": "minecraft:iron_ore",
      "fillers": [
        "minecraft:sandstone"
      ],
      "distribution": "TRIANGLE",
      "minY": 55,
      "maxY": 70,
      "maxVeinSize": 6,
      "spawnRate": 30.0,
      "discardChanceOnAirExposure": 1.0,
      "biomeFilters": {
        "biomeBlacklist": [],
        "biomeWhitelist": [
          "DESERT"
        ]
      },
      "replace": true
    },
    {
      "ore": "minecraft:iron_ore",
      "fillers": [
        "STONE_ORE_REPLACEABLES"
      ],
      "distribution": "UNIFORM",
      "minY": 32,
      "maxY": 256,
      "maxVeinSize": 9,
      "spawnRate": 50.0,
      "discardChanceOnAirExposure": 0.0,
      "biomeFilters": {
        "biomeBlacklist": [],
        "biomeWhitelist": [
          "minecraft:badlands",
          "minecraft:eroded_badlands",
          "minecraft:wooded_badlands"
        ]
      },
      "replace": true
    }
  ]
}
```