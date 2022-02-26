![BiomeRemap-wiki](https://user-images.githubusercontent.com/17748923/155857483-b291491d-983b-4cfc-bcb6-a42e8f8e7185.png)

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
⚠️ The biome list changed substantially in Minecraft 1.18. The configuration file has been updated to reflect the changes.

⚠️ **BiomeRemap 3.0.0** will be certified for **Spigot 1.18.x** and **Paper 1.18.x** only.

#### Renamed biomes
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
#### Deleted biomes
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

#### New biomes
Six new biomes were added in Minecraft 1.18-21w39a. These were added to the boilerroom and snowbound biomemaps.
```
      grove
      lofty_peaks
      meadow
      snowcapped_peaks
      snowy_slopes
      stony_peaks
```

#### diff BiomeRemap/releases/2.3.2/config.yml BiomeRemap/releases/3.0.0/config.yml
(Note that the header comment -- line 14 BiomeRemap 2.3.2 -- was incorrect. It should be 2.3.2.)
```
14c14,18
< #   BiomeRemap 2.3.1    Spigot and Paper 1.17.1
---
> #   BiomeRemap 2.3.2    Spigot and Paper 1.17.1
> #   BiomeRemap 3.0.0    Spigot and Paper 1.18
> #
> # This configuration file is compatible with Minecraft 1.18 only. Versions for previous Minecraft
> # versions may be found at https://github.com/SlimeDog/BiomeRemap/wiki/Configuration.
30,31c34,35
< # Due to the way Minecraft world creation and chunk generation work, BiomeRemap cannot automatically
< # remap the chunks initially-generated on world creation. These chunks must be remapped manually.
---
> # Due to the way MC world creation and chunk generation work, BiomeRemap does not automatically
> # remap the chunks initially generated on world creation. These chunks must be remapped manually.
34,39d37
< # Note that all 1.14/1.15/1.16/1.17 biomes are included in the configured biomemaps. These include
< # dripstone_caves and lush_caves, which cannot be created on vanilla servers, but are included for
< # completeness, since they are found in the 1.17 locatebiome list. We do not recommend that other
< # biomes be remapped to them until 1.18. Biomes that do not exist in your Minecraft version will
< # generate warnings in the console/log on plugin enable; these may be safely ignored.
< #
44a43,51
> # This configuration file is compatible with Minecraft 1.18 only. Versions for previous Minecraft
> # versions may be found at https://github.com/SlimeDog/BiomeRemap/wiki/Configuration.
> #
> # In Minecraft 1.18, 13 biomes were renamed, 25 biomes were deleted, and six new biomes were
> # introduced. See https://github.com/SlimeDog/BiomeRemap/wiki/ for details.
> #
> # Biomes that do not exist in your Minecraft version will generate errors in the console/log,
> # and BiomeRemap will fail to enable.
> #
47c54
< version: 4
---
> version: 1.18
67c74
< #     full-chunk-remap: true|false (default:false)
---
> #     floor: Y-VALUE (default:-64 for overworld, 0 for nether and end)
84,102c91,99
< # biomemaps.NAME.full-chunk-remap
< #   * Prior to MC 1.16.2, "chunk" referred to a 16x16 column, across all Y values; the biome of the
< #     entire column was specified by a single BIOME_ENUM value in the base chunk (Y=0).
< #   * Starting with MC 1.16.2, "chunk" refers to a 16x16x16 cube; the biome of each cubic chunk may
< #     be specified independently. BiomeRemap addresses this change in the following way:
< #        * biomemaps.NAME.full-chunk-remap: false (default)
< #          Only the base chunk (Y=0) will be remapped. This changes weather (for example, rain vs.
< #          snow) in the entire column, but changes the visual characteristics (for example, grass
< #          color) in the base chunk only. So the surface terrain characteristics remain unchanged.
< #        * biomemaps.NAME.full-chunk-remap: true
< #          The entire column will be remapped. This changes weather in the same way, but changes the
< #          the visual characteristics of the entire column, so the surface terrain characteristics
< #          will reflect the new biome. This will incur a small additional computational cost to loop
< #          through the entire column, but it should not be noticeable in practice, and will not affect
< #          game play if the chunks are pre-generated (which we recommend in any event).
< #   * WARNING: The configuration should be changed only after careful consideration and testing. The
< #     consequences of TRUE cannot be reversed, except by regenerating chunks after reverting to FALSE.
< 
< # biomes.BIOME_ENUM
---
> # biomemaps.NAME.floor
> #   * The floor is the minimal Y value that will be mapped. By default, floor is -64 for overworlds,
> #     and 0 for nether and end worlds. If the floor is not set, the default will be used.
> #   * Raising the floor results in negligible performance gain, at the cost of finding different biomes
> #     below the floor, which could result in different weather if a below-floor area is opened to the
> #     sky (for example, by open-pit mining).
> #   * We strongly recommend that worlds are pre-generated, so that in-game performance is not affected
> #     by the floor setting.
> # biomemaps.NAME.biomes.BIOME_ENUM
107,108c104,105
< #     but we use lowercase, which may be found at https://minecraft.gamepedia.com/Biome
< #   * Biome descriptions may be found at https://minecraft.gamepedia.com/Biome
---
> #     but we use lowercase, which may be found at https://minecraft.fandom.com/wiki/Biome
> #   * Biome descriptions may be found at https://minecraft.fandom.com/wiki/Biome
110c107
< # biomes.BIOME_ENUM.replacement-biome
---
> # biomemaps.NAME.biomes.BIOME_ENUM.replacement-biome
129c126
<     full-chunk-remap: false
---
>     floor: -64
132,134c129
<         replacement-biome: snowy_tundra
<       badlands_plateau:
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
137,138d131
<       bamboo_jungle_hills:
<         replacement-biome: snowy_taiga_hills
142,144c135
<         replacement-biome: snowy_tundra
<       birch_forest_hills:
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_plains
146c137
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
148,150c139
<         replacement-biome: snowy_tundra
<       dark_forest_hills:
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_plains
152c141
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
154c143
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
156c145
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
158,160c147
<         replacement-biome: frozen_river
<       deep_warm_ocean:
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
162,166c149
<         replacement-biome: snowy_tundra
<       desert_hills:
<         replacement-biome: snowy_taiga_hills
<       desert_lakes:
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
168c151
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
170c153
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_slopes
172c155
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
174c157
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
176c159,161
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
>       frozen_peaks:
>         replacement-biome: frozen_peaks
179,188c164,165
<       giant_spruce_taiga:
<         replacement-biome: snowy_taiga
<       giant_spruce_taiga_hills:
<         replacement-biome: snowy_taiga_hills
<       giant_tree_taiga:
<         replacement-biome: snowy_taiga
<       giant_tree_taiga_hills:
<         replacement-biome: snowy_taiga_hills
<       gravelly_mountains:
<         replacement-biome: snowy_taiga_mountains
---
>       grove:
>         replacement-biome: grove
190a168,169
>       jagged_peaks:
>         replacement-biome: frozen_peaks
192,196c171
<         replacement-biome: snowy_tundra
<       jungle_edge:
<         replacement-biome: snowy_tundra
<       jungle_hills:
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_plains
198c173
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
200,216c175,177
<         replacement-biome: snowy_tundra
<       modified_badlands_plateau:
<         replacement-biome: snowy_tundra
<       modified_gravelly_mountains:
<         replacement-biome: snowy_taiga_mountains
<       modified_jungle:
<         replacement-biome: snowy_tundra
<       modified_jungle_edge:
<         replacement-biome: snowy_tundra
<       modified_wooded_badlands_plateau:
<         replacement-biome: snowy_tundra
<       mountain_edge:
<         replacement-biome: snowy_tundra
<       mountains:
<         replacement-biome: snowy_taiga_mountains
<       mushroom_field_shore:
<         replacement-biome: snowy_beach
---
>         replacement-biome: snowy_plains
>       meadow:
>         replacement-biome: snowy_plains
218c179
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
220c181,187
<         replacement-biome: frozen_river
---
>         replacement-biome: frozen_ocean
>       old_growth_birch_forest:
>         replacement-biome: snowy_plains
>       old_growth_pine_taiga:
>         replacement-biome: snowy_taiga
>       old_growth_spruce_taiga:
>         replacement-biome: snowy_taiga
222c189
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
226c193
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
228,232c195
<         replacement-biome: snowy_tundra
<       shattered_savanna:
<         replacement-biome: snowy_tundra
<       shattered_savanna_plateau:
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
235,236c198,201
<       snowy_mountains:
<         replacement-biome: snowy_taiga_mountains
---
>       snowy_plains:
>         replacement-biome: snowy_plains
>       snowy_slopes:
>         replacement-biome: snowy_slopes
239,245c204,208
<       snowy_taiga_hills:
<         replacement-biome: snowy_taiga_hills
<       snowy_taiga_mountains:
<         replacement-biome: snowy_taiga_mountains
<       snowy_tundra:
<         replacement-biome: snowy_tundra
<       stone_shore:
---
>       sparse_jungle:
>         replacement-biome: snowy_plains
>       stony_peaks:
>         replacement-biome: snowy_slopes
>       stony_shore:
248c211
<         replacement-biome: snowy_tundra
---
>         replacement-biome: snowy_plains
250,252c213
<         replacement-biome: snowy_tundra
<       swamp_hills:
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_plains
254,262c215
<         replacement-biome: snowy_tundra
<       taiga_hills:
<         replacement-biome: snowy_taiga_hills
<       taiga_mountains:
<         replacement-biome: snowy_taiga_mountains
<       tall_birch_forest:
<         replacement-biome: snowy_tundra
<       tall_birch_hills:
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
264,270c217,227
<         replacement-biome: frozen_river
<       wooded_badlands_plateau:
<         replacement-biome: snowy_tundra
<       wooded_hills:
<         replacement-biome: snowy_taiga_hills
<       wooded_mountains:
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: frozen_ocean
>       windswept_forest:
>         replacement-biome: snowy_slopes
>       windswept_gravelly_hills:
>         replacement-biome: snowy_slopes
>       windswept_hills:
>         replacement-biome: snowy_slopes
>       windswept_savanna:
>         replacement-biome: snowy_plains
>       wooded_badlands:
>         replacement-biome: snowy_plains
281c238
<     full-chunk-remap: false
---
>     floor: -64
285,286d241
<       badlands_plateau:
<         replacement-biome: badlands_plateau
289,290d243
<       bamboo_jungle_hills:
<         replacement-biome: bamboo_jungle_hills
295,296d247
<       birch_forest_hills:
<         replacement-biome: birch_forest_hills
301,302d251
<       dark_forest_hills:
<         replacement-biome: dark_forest_hills
311,312d259
<       deep_warm_ocean:
<         replacement-biome: deep_warm_ocean
315,318d261
<       desert_hills:
<         replacement-biome: desert_hills
<       desert_lakes:
<         replacement-biome: desert_lakes
328a272,273
>       frozen_peaks:
>         replacement-biome: windswept_hills
331,340c276,277
<       giant_spruce_taiga:
<         replacement-biome: giant_spruce_taiga
<       giant_spruce_taiga_hills:
<         replacement-biome: giant_spruce_taiga_hills
<       giant_tree_taiga:
<         replacement-biome: giant_tree_taiga
<       giant_tree_taiga_hills:
<         replacement-biome: giant_tree_taiga_hills
<       gravelly_mountains:
<         replacement-biome: gravelly_mountains
---
>       grove:
>         replacement-biome: meadow
342c279,281
<         replacement-biome: ice_spikes
---
>         replacement-biome: windswept_hills
>       jagged_peaks:
>         replacement-biome: windswept_hills
345,348d283
<       jungle_edge:
<         replacement-biome: jungle_edge
<       jungle_hills:
<         replacement-biome: jungle_hills
353,368c288,289
<       modified_badlands_plateau:
<         replacement-biome: modified_badlands_plateau
<       modified_gravelly_mountains:
<         replacement-biome: modified_gravelly_mountains
<       modified_jungle:
<         replacement-biome: modified_jungle
<       modified_jungle_edge:
<         replacement-biome: modified_jungle_edge
<       modified_wooded_badlands_plateau:
<         replacement-biome: modified_wooded_badlands_plateau
<       mountain_edge:
<         replacement-biome: mountain_edge
<       mountains:
<         replacement-biome: mountains
<       mushroom_field_shore:
<         replacement-biome: desert
---
>       meadow:
>         replacement-biome: meadow
372a294,299
>       old_growth_birch_forest:
>         replacement-biome: old_growth_birch_forest
>       old_growth_pine_taiga:
>         replacement-biome: old_growth_pine_taiga
>       old_growth_spruce_taiga:
>         replacement-biome: old_growth_spruce_taiga
381,384d307
<       shattered_savanna:
<         replacement-biome: shattered_savanna
<       shattered_savanna_plateau:
<         replacement-biome: shattered_savanna_plateau
387,388c310,313
<       snowy_mountains:
<         replacement-biome: mountains
---
>       snowy_plains:
>         replacement-biome: plains
>       snowy_slopes:
>         replacement-biome: windswept_hills
391,397c316,320
<       snowy_taiga_hills:
<         replacement-biome: taiga_hills
<       snowy_taiga_mountains:
<         replacement-biome: taiga_mountains
<       snowy_tundra:
<         replacement-biome: plains
<       stone_shore:
---
>       sparse_jungle:
>         replacement-biome: sparse_jungle
>       stony_peaks:
>         replacement-biome: stony_peaks
>       stony_shore:
403,404d325
<       swamp_hills:
<         replacement-biome: swamp_hills
407,414d327
<       taiga_hills:
<         replacement-biome: taiga_hills
<       taiga_mountains:
<         replacement-biome: taiga_mountains
<       tall_birch_forest:
<         replacement-biome: tall_birch_forest
<       tall_birch_hills:
<         replacement-biome: tall_birch_hills
417,422c330,339
<       wooded_badlands_plateau:
<         replacement-biome: wooded_badlands_plateau
<       wooded_hills:
<         replacement-biome: wooded_hills
<       wooded_mountains:
<         replacement-biome: wooded_mountains
---
>       windswept_forest:
>         replacement-biome: windswept_forest
>       windswept_gravelly_hills:
>         replacement-biome: windswept_gravelly_hills
>       windswept_hills:
>         replacement-biome: windswept_hills
>       windswept_savanna:
>         replacement-biome: windswept_savanna
>       wooded_badlands:
>         replacement-biome: wooded_badlands
426c343
<   # It is unclear what you might want to do, but MC 1.16 nether biomes are listed here for reference.
---
>   # It is unclear what you might want to do, but MC 1.18 nether biomes are listed here for reference.
433c350
<     full-chunk-remap: false
---
>     floor: 0
```

## messages.yml
#### diff BiomeRemap/releases/2.3.2/messages.yml BiomeRemap/releases/3.0.0/messages.yml
```
8c8
< # A list of valid formatting codes may be found at https://minecraft.gamepedia.com/Formatting_codes
---
> # A list of valid formatting codes may be found at https://minecraft.fandom.com/wiki/Formatting_codes
22a23
> BIOMEREMAP_INFO_FLOOR: "The floor is set to {FLOOR} in world {WORLD_NAME} (default {DEFAULT_FLOOR})"
58c59
< INFO_FULL_CHUNK_REMAP: "Full chunk remap is {VALUE} in world {WORLD_NAME}"
---
> INFO_CHUNK_REMAP_FLOOR: "The floor is set to {FLOOR} in world {WORLD_NAME} (default {DEFAULT_FLOOR})"
81c82
< 
---
> ERROR_INCOMPATIBLE_FLOOR: "Incompatible floor found for biomemap {BIOMEMAP}: {FLOOR}"
```