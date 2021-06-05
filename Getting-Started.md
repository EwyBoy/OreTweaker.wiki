## Configuration:

### Check out these chapters for information on specific topics
* [Disabling Ore Generation](https://github.com/EwyBoy/OreTweaker/wiki/Disabling-Ore-Generation)
* [Tweaking Ore Generation](https://github.com/EwyBoy/OreTweaker/wiki/Tweaking-Ore-Generation)
* [Custom Ore Generation](https://github.com/EwyBoy/OreTweaker/wiki/Custom-Ore-Generation)

### Understanding the json

#### Values:

|      Value     |      Explanation     | Optional |
| ------------ | -------------------- | ------------------------ |
| `ore` | The registry name of the block to generate. Can be found by pressing F3 + H and hover over in inventory | :x: |
| `filler` | What block to replace with the "ore", usually stone or nether rack | :x: |
| `minY` | Minimum Y-Level ore can spawn above | :x: |
| `maxY` | Maximum Y-Level ore can spawn below | :x: |
| `maxVeinSize` | Maximum size of ore vein | :x: |
| `spawnRate` | How many attempts at generating the ore per chunk | :x: |
| `biomeBlacklist` | List of forbidden biome names where the ore cannot generate **[Choose either blacklist or whitelist or none of them]** | :heavy_check_mark: |
| `biomeWhitelist` | List of allowed biome names where the ore can generate **[Prioritized above blacklist]** | :heavy_check_mark: |


### Example of how the `oretweaker.json` file can look like.
```json
{
  "oreConfig": [
    {
      "ore": "minecraft:coal_ore",
      "filler": "minecraft:stone",
      "minY": 32,
      "maxY": 96,
      "maxVeinSize": 22,
      "spawnRate": 16,
      "biomeBlacklist": [],
      "biomeWhitelist": []
    },
    {
      "ore": "minecraft:iron_ore",
      "filler": "minecraft:stone",
      "minY": 52,
      "maxY": 128,
      "maxVeinSize": 12,
      "spawnRate": 14,
      "biomeBlacklist": [
        "swamp",
        "jungle"
      ],
      "biomeWhitelist": []
    }
  ]
}
```
