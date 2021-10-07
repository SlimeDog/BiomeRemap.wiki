These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
### Comments
There were a few corrections to comments. These do not affect **BiomeRemap** operationally, but are useful to human readers.

### Remap correction
ice_spikes should be remapped to mountains in the boilerroom biomemap. Consequently, ice_spikes may be found in remapped regions. These may be corrected by commands when found.

### Differences
```
101,102c101
< 
< # biomes.BIOME_ENUM
---
> # biomemaps.NAME.biomes.BIOME_ENUM
110c109
< # biomes.BIOME_ENUM.replacement-biome
---
> # biomemaps.NAME.biomes.BIOME_ENUM.replacement-biome
341,342c340,341
<       ice_spikes:
<         replacement-biome: ice_spikes
---
<       ice_spikes:
>         replacement-biome: mountains
```