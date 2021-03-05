### Synopsis

```
/biomeremap scan region [ <world> <x> <z> ]
```

### Description

The **scan region** command scans the specified region.

### Required console parameters

* World
* Region X
* Region Z

### Optional in-game parameters, if not the current region

* World
* Region X
* Region Z

### Output

* Summary of scanned biomes

### Examples

At console
```
> biomeremap scan region world_whitedog 0 0
[17:14:09 INFO]: Scanning region world:world_whitedog x:0 z:0
[17:14:09 INFO]: 10%
[17:14:09 INFO]: 20%
...
[17:14:10 INFO]: 80%
[17:14:10 INFO]: 90%
[17:14:11 INFO]: Scan complete
[17:14:12 INFO]: Biomes in region world:world_whitedog x:0 z:0
[17:14:12 INFO]:   4% FROZEN_RIVER (9232)
[17:14:12 INFO]:  11% ICE_SPIKES (29888)
[17:14:12 INFO]:  32% SNOWY_TAIGA_MOUNTAINS (82784)
[17:14:12 INFO]:  53% SNOWY_TUNDRA (140240)
[17:14:12 INFO]: 100% TOTAL (262144)
```

In-game at scan chunk 0 0
```
/biomeremap scan region
Scanning region world:world_whitedog x:0 z:0
10%
20%
...
80%
90%
Scan complete
Biomes in region world:world_whitedog x:0 z:0
  4% FROZEN_RIVER (9232)
 11% ICE_SPIKES (29888)
 32% SNOWY_TAIGA_MOUNTAINS (82784)
 53% SNOWY_TUNDRA (140240)
100% TOTAL (262144)
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/BiomeRemap/wiki/Localization).