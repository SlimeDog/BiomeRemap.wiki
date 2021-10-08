# 🛑 DRAFT 🛑

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
⚠️ The biome list changed substantially in Minecraft 1.18. The configuration file has been updated to reflect the changes.

⚠️ **BiomeRemap** will be certified for Minecraft 1.18 only.

### Renamed biomes
Fourteen biomes were renamed in Minecraft 1.18.
```
      frozen_peaks                      formerly snowcapped_peaks
      jagged_peaks                      formerly lofty_peaks
      old_growth_birch_forest           formerly tall_birch_forest
      old_growth_pine_taiga             formerly giant_pine_taiga
      old_growth_spruce_taiga           formerly giant_spruce_taiga
      small_end_islands                 formerly
      snowy_plains                      formerly snowy_tundra
      sparse_jungle                     formerly jungle_edge
      stony_shore                       formerly stone_shore
      windswept_forest                  formerly wooded_mountains
      windswept_gravelly_hills          formerly gravelly_hills
      windswept_hills                   formerly extreme_hills
      windswept_savanna                 formerly shattered_savanna
      wooded_badlands                   formerly wooded_badlands_plateau
```
### Demoted biomes
Twenty-four biomes were demoted in Minecraft 1.18, and are no longer naturally generated.
```
      badlands_plateau
      bamboo_jungle_hills
      birch_forest_hills
      dark_forest_hills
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
      swamp_hills
      taiga_hills
      taiga_mountain
      tall_birch_hills
      wooded_hills
```
For completeness, they are included in the biomemaps, but they should no longer be used as replacement biomes.
The following changes were made to the default replacement biomes:
```
      snowy_taiga_hills &rarr; snowy_taiga
      snowy_taiga_mountains &rarr; snowy_slopes
```

⚠️ The biomes of previously generated chunks with the demoted biomes will not be changed.

### New biomes
Six new biomes were added in Minecraft 1.18. These were added to the boilerroom and snowbound biomemaps:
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