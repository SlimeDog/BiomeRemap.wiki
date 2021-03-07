### Synopsis

```
/biomeremap chunk [ <world> <x> <z> ]
```

### Description

The **chunk** command remaps the specified chunk, according to the assigned biomemap.

### Required console parameters

* World
* Chunk X
* Chunk Z

### Optional in-game parameters, if not the current chunk

* World
* Chunk X
* Chunk Z

### Output

* Completion message

### Examples

At console
```
> biomeremap chunk world_whitedog 0 0
[16:54:30 INFO]: Remapping chunk world:world_whitedog x:0 z:0
[16:54:30 INFO]: Remap complete
```

In-game at chunk 0 0
```
/biomeremap chunk
Remapping chunk world:world_whitedog x:0 z:0
Remap complete
```

### ❗ Caveats and warnings

The most important caveats:
* <u>Biome remapping cannot be reversed.</u> Always backup the server before using this plugin, and test the functionality before you use it on a production server.
* <u>Region remapping is a cpu-intensive activity.</u> During region remapping, TPS will drop well below levels that support interactive play. It should be performed only on a quiescent server, with no players on-line. For the best player experience, worlds should be pre-generated using tools such as **[Chunky](https://www.spigotmc.org/resources/chunky.81534/)** (preferred) or [Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/) or **[WorldBorder](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/)**.

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/BiomeRemap/wiki/Localization).