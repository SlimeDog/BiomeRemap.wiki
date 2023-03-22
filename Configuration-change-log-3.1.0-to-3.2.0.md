![BiomeRemap-wiki](https://user-images.githubusercontent.com/17748923/155857483-b291491d-983b-4cfc-bcb6-a42e8f8e7185.png)

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
```
2,3d1
< # This file must contain valid YAML code. A YAML checker may be found at http://www.yamllint.com
< #
5a4,5
> # This file must contain valid YAML code. A YAML checker may be found at http://www.yamllint.com
> #
10,19c10,17
< # Minecraft version support:
< #   BiomeRemap 1.0.1    Spigot 1.14.4     
< #   BiomeRemap 2.0.3    Spigot 1.15.2     
< #   BiomeRemap 2.2.1    Spigot and Paper 1.16.5     
< #   BiomeRemap 2.3.2    Spigot and Paper 1.17.1
< #   BiomeRemap 3.0.0    Spigot and Paper 1.18.2
< #   BiomeRemap 3.1.0    Spigot and Paper 1.19
< #
< # This configuration file is compatible with Minecraft 1.19 only. Versions for previous Minecraft
< # versions may be found at https://github.com/SlimeDog/BiomeRemap/wiki/Configuration.
---
> # Supported MC version:
> # https://github.com/SlimeDog/BiomeRemap/wiki/
> # Default configuration:
> # https://github.com/SlimeDog/BiomeRemap/wiki/Configuration
> #
> # This configuration file is  compatible with Minecraft 1.19.4 only.
> # Configurations for previous Minecraft versions
> # https://github.com/SlimeDog/BiomeRemap/wiki/Configuration.
44c42
< # This configuration file is compatible with Minecraft 1.18 only. Versions for previous Minecraft
---
> # This configuration file is compatible with Minecraft 1.19.4 only. Versions for previous Minecraft
47,48c45,46
< # In Minecraft 1.18, 13 biomes were renamed, 25 biomes were deleted, and six new biomes were
< # introduced. See https://github.com/SlimeDog/BiomeRemap/wiki/ for details.
---
> # In Minecraft 1.19.4, one new biome was introduced.
> # See https://github.com/SlimeDog/BiomeRemap/wiki/ for details.
53,55d50
< # Do not edit the version string unless you know what you are dolng.
< file: config.yml
< version: 1.18
136a132,133
>       cherry_grove:
>         replacement-biome: snowy_plains
252a250,251
>       cherry_grove:
>         replacement-biome: cherry_grove
```