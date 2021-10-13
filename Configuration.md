The default configuration file should be fine to get started, with one exception: The snowbound biomemap must be assigned to one or more worlds; as discussed above, this should be a new world. To assign a biomemap to a world, find this line in `plugins/BiomeRemap/config.yml`
```
  - world_name_goes_here
```
and substitute the desired world(s). Then reload the BiomeRemap configuration or restart the server. Remember that the configuration file must contain valid YAML.

The biome assignments in any biomemap may also be changed, and different biomemaps may be created. But to begin, we recommend using the default snowbound biomemap. Once you have gained experience with the plugin, feel free to experiment. But remember that existing chunks will not be remapped, regardless of any configuration changes.

All biomes for 1.14 through 1.18 are included in the configured biomemaps. Biomes that do not exist in your Spigot version will generate warnings in the console/log on server start-up; these may be safely ignored.

It is a vanilla Minecraft feature that rain and snow are interspersed in FROZEN_OCEAN and DEEP_FROZEN_OCEAN biomes, due to variable internal temperatures. In order to work around this feature and produce snow worldwide, ocean biomes are remapped to FROZEN_RIVER in the default snowbound biomemap, starting with version 2.0.x. You may change this mapping in the configuration.

[Draft config.yml for BiomeRemap 3.0.0 (MC 1.18)](https://github.com/SlimeDog/BiomeRemap/blob/one18/src/main/resources/config.yml) &mdash; subject to change

<!--
[Current config.yml in source code](https://github.com/SlimeDog/BiomeRemap/blob/one17d1/src/main/resources/config.yml)
-->

[Default config.yml for BiomeRemap 2.3.1 (MC 1.17.1)](https://github.com/SlimeDog/BiomeRemap/wiki/Default-config.yml-for-BiomeRemap-2.3.1)

[Default config.yml for BiomeRemap 2.2.1 (MC 1.16.5)](https://github.com/SlimeDog/BiomeRemap/wiki/Default-config.yml-for-BiomeRemap-2.2.1)

[Default config.yml for BiomeRemap 2.0.3 (MC 1.15.2)](https://github.com/SlimeDog/BiomeRemap/wiki/Default-config.yml-for-BiomeRemap-2.0.3)

[Default config.yml for BiomeRemap 1.0.1 (MC 1.14.4)](https://github.com/SlimeDog/BiomeRemap/wiki/Default-config.yml-for-BiomeRemap-1.0.1)


