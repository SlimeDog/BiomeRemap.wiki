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

### ❗ Caveats and warnings

The most important caveats:
* <u>Biome remapping cannot be reversed.</u> Always backup the server before using this plugin, and test the functionality before you use it on a production server.
* <u>Region remapping is a cpu-intensive activity.</u> During region remapping, TPS will drop well below levels that support interactive play. It should be performed only on a quiescent server, with no players on-line. For the best player experience, worlds should be pre-generated using tools such as **[Chunky](https://www.spigotmc.org/resources/chunky.81534/)** (preferred) or [Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/) or **[WorldBorder](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/)**.

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/BiomeRemap/wiki/Localization).