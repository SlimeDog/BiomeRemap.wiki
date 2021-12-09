# 🛑 DRAFT 🛑

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
⚠️ The biome list changed substantially in Minecraft 1.18. The configuration file has been updated to reflect the changes.

⚠️ **BiomeRemap 3.0.0** will be certified for **Spigot 1.18.x** and **Paper 1.18.x** only.

### Renamed biomes
Thirteen biomes were renamed in Minecraft 1.18-21w40a.
```
      frozen_peaks                      formerly snowcapped_peaks
      jagged_peaks                      formerly lofty_peaks
      old_growth_birch_forest           formerly tall_birch_forest
      old_growth_pine_taiga             formerly giant_tree_taiga
      old_growth_spruce_taiga           formerly giant_spruce_taiga
      snowy_plains                      formerly snowy_tundra
      sparse_jungle                     formerly jungle_edge
      stony_shore                       formerly stone_shore
      windswept_forest                  formerly wooded_mountains
      windswept_gravelly_hills          formerly gravelly_mountains
      windswept_hills                   formerly extreme_hills/mountains
      windswept_savanna                 formerly shattered_savanna
      wooded_badlands                   formerly wooded_badlands_plateau
```
### Deleted biomes
Twenty-five biomes were deleted from the code in Minecraft 1.18-21w40a, and another one in 1.18-21w43a.
```
      badlands_plateau
      bamboo_jungle_hills
      birch_forest_hills
      dark_forest_hills
      deep_warm_ocean                   (21w43a)
      desert_hills
      desert_lakes
      giant_spruce_taiga_hills
      giant_tree_taiga_hills
      jungle_hills
      modified_badlands_plateau
      modified_gravelly_mountains 
      modified_jungle
      modified_jungle_edge
      modified_wooded_badlands_plateau 
      mountain_edge
      mushroom_field_shore
      shattered_savanna_plateau
      snowy_mountains 
      snowy_taiga_hills 
      snowy_taiga_mountains 
      swamp_hills
      taiga_hills
      taiga_mountains
      tall_birch_hills
      wooded_hills
```
Started with Minecraft 1.18, they cannot be used as replacement biomes in **BiomeRemap**.
The following changes were made to the default replacement biomes:
```
      snowy_taiga_hills     changed to  snowy_taiga
      snowy_taiga_mountains changed to  snowy_slopes
```

⚠️ Previously generated chunks containing deleted biomes may be changed by [commands](https://github.com/SlimeDog/BiomeRemap/wiki/Commands), if desired, after appropriate configuration changes.

### New biomes
Six new biomes were added in Minecraft 1.18-21w39a. These were added to the boilerroom and snowbound biomemaps.
```
      grove
      lofty_peaks
      meadow
      snowcapped_peaks
      snowy_slopes
      stony_peaks
```

### Differences
```
TBD
```