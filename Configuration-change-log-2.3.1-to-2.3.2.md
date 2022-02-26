![BiomeRemap-wiki](https://user-images.githubusercontent.com/17748923/155857483-b291491d-983b-4cfc-bcb6-a42e8f8e7185.png)

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
### Comments
There were a few corrections to comments. These do not affect **BiomeRemap** operationally, but are useful to human readers.

#### Remap correction
ice_spikes should be remapped to mountains in the boilerroom biomemap. Consequently, ice_spikes may be found in remapped regions. These may be corrected by commands when found.

#### diff BiomeRemap/releases/2.3.1/config.yml BiomeRemap/releases/2.3.2/config.yml
(Note that the header comments -- line 14 BiomeRemap versions -- were incorrect. They should be 2.3.1 and 2.3.2, respectively.)
```
14c14
< #   BiomeRemap 3.0.0    Spigot and Paper 1.17
---
> #   BiomeRemap 2.3.1    Spigot and Paper 1.17.1
72c72
< # biomeremap.NAME
---
> # biomemaps.NAME
77c77
< # biomeremap.NAME.description
---
> # biomemaps.NAME.description
79c79
< # biomeremap.NAME.enabled-worlds
---
> # biomemaps.NAME.enabled-worlds
84c84
< # biomeremap.NAME.full-chunk-remap
---
> # biomemaps.NAME.full-chunk-remap
89c89
< #        * biomeremap.NAME.full-chunk-remap: false (default)
---
> #        * biomemaps.NAME.full-chunk-remap: false (default)
93c93
< #        * biomeremap.NAME.full-chunk-remap: true
---
> #        * biomemaps.NAME.full-chunk-remap: true
101,102c101
< 
< # biomes.BIOME_ENUM
---
> # biomemaps.NAME.biomes.BIOME_ENUM
110c109
< # biomes.BIOME_ENUM.replacement-biome
---
> # biomemaps.NAME.biomes.BIOME_ENUM.replacement-biome
342c341
<         replacement-biome: ice_spikes
---
>         replacement-biome: mountains
```
## messages.yml
No changes