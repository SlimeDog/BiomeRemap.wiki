### Synopsis

```
/biomeremap region [ <world> <x> <z> ]
```

### Description

The **region** command remaps the specified region, according to the assigned biomemap.

### Required console parameters

* World
* Region X
* Region Z

### Optional in-game parameters, if not the current region

* World
* Region X
* Region Z

### Output

* Completion message

### Examples

At console
```
> biomeremap region world_whitedog 0 0
[16:59:38 INFO]: Remapping region world:world_whitedog x:0 z:0
[16:59:43 INFO]: 5%
[16:59:44 INFO]: 10%
[16:59:44 INFO]: 15%
...
[16:59:49 INFO]: 85%
[16:59:50 INFO]: 90%
[16:59:50 INFO]: 95%
[16:59:55 INFO]: Remap complete
```

In-game at region 0 0
```
/biomeremap region
Remapping region world:world_whitedog x:0 z:0
5%
10%
15%
...
85%
90%
95%
Remap complete
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/BiomeRemap/wiki/Localization).