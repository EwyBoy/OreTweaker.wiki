## Configuration:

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

![img](https://i.imgur.com/83AT7Ah.png)
