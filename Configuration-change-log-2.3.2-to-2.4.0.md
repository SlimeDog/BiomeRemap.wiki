These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
### Comments
There were many corrections to comments. These do not affect **BiomeRemap** operationally, but are useful to human readers.

### Demoted biomes
Twenty-four biomes were demoted in Minecraft 1.18, and are no longer naturally generated. For completeness, they are included in the biomemaps, but are no longer used as replacement biomes:
- snowy_taiga_hills &rarr; snowy_taiga
- snowy_taiga_mountains &rarr; snowy_slopes

See the comments for a list of these biomes.

⚠️ The biomes of previously generated chunks with the demoted biomes will not be changed.

### New biomes
Six new biomes were added in Minecraft 1.18. These were added to the boilerroom and snowbound biomemaps:
- grove
- lofty_peaks
- meadow
- snowcapped_peaks
- snowy_slopes
- stony_peaks

### Differences
```
14c14,15
< #   BiomeRemap 3.0.0    Spigot and Paper 1.17
---
> #   BiomeRemap 2.3.1    Spigot and Paper 1.17.1
> #   BiomeRemap 2.4.0    Spigot and Paper 1.18
47c48
< version: 4
---
> version: 5
72c73
< # biomeremap.NAME
---
> # biomemaps.NAME
77c78
< # biomeremap.NAME.description
---
> # biomemaps.NAME.description
79c80
< # biomeremap.NAME.enabled-worlds
---
> # biomemaps.NAME.enabled-worlds
84c85
< # biomeremap.NAME.full-chunk-remap
---
> # biomemaps.NAME.full-chunk-remap
89c90
< #        * biomeremap.NAME.full-chunk-remap: false (default)
---
> #        * biomemaps.NAME.full-chunk-remap: false (default)
93c94
< #        * biomeremap.NAME.full-chunk-remap: true
---
> #        * biomemaps.NAME.full-chunk-remap: true
101,102c102
< 
< # biomes.BIOME_ENUM
---
> # biomemaps.NAME.biomes.BIOME_ENUM
110c110
< # biomes.BIOME_ENUM.replacement-biome
---
> # biomemaps.NAME.biomes.BIOME_ENUM.replacement-biome
116a117,127
> #
> # Starting with MC 1.18, the following biomes do not generate naturally.
> #   badlands_plateau                   bamboo_jungle_hills                 birch_forest_hills
> #   dark_forest_hills                  desert_hills                        desert_lakes
> #   giant_spruce_taiga_hills           giant_tree_taiga_hills              jungle_hills
> #   modified_badlands_plateau          modified_gravelly_mountains         modified_jungle
> #   modified_jungle_edge               modified_wooded_badlands_plateau    mushroom_field_shore
> #   shattered_savanna_plateau          snowy_mountains                     snowy_taiga_hills
> #   snowy_taiga_mountains              swamp_hills                         taiga_hills
> #   taiga_mountains                    tall_birch_hills                    wooded_hills
> # They are included in the biomemaps for compatibility, but are no longer used as default replacement biomes.
138c149
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
144c155
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
150c161
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
164c175
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
182c193
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
186c197
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
188c199,201
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
>       grove
>         replacement-biome: grove
196c209,211
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
>       lofty_peaks
>         replacement-biome: lofty_peaks
200a216,217
>       meadow
>         replacement-biome: snowy_tundra
204c221
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
214c231
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
232a250,251
>       snowcapped_peaks
>         replacement-biome: snowcapped_peaks
236c255,257
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
>       snowy_slopes
>         replacement-biome: snowy_slopes
246a268,269
>       stony_peaks
>         replacement-biome: snowy_slopes
252c275
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
256c279
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
258c281
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
262c285
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
268c291
<         replacement-biome: snowy_taiga_hills
---
>         replacement-biome: snowy_taiga
270c293
<         replacement-biome: snowy_taiga_mountains
---
>         replacement-biome: snowy_slopes
340a364,365
>       grove
>         replacement-biome: meadow
342c367
<         replacement-biome: ice_spikes
---
>         replacement-biome: mountains
348a374,375
>       lofty_peaks
>         replacement-biome: mountains
352a380,381
>       meadow
>         replacement-biome: meadow
384a414,415
>       snowcapped_peaks:
>         replacement-biome: mountains
388a420,421
>       snowy_slopes
>         replacement-biome: mountains
398a432,433
>       stony_peaks:
>         replacement-biome: stony_peaks
```