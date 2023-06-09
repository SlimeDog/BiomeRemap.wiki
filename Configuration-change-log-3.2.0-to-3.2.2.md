![BiomeRemap-wiki](https://user-images.githubusercontent.com/17748923/155857483-b291491d-983b-4cfc-bcb6-a42e8f8e7185.png)

These changes must be performed manually; **BiomeRemap** does not change the files automatically.

## config.yml
```
15c15
< # This configuration file is  compatible with Minecraft 1.19.4 only.
---
> # This configuration file is  compatible with Minecraft 1.19.4 and 1.20 only.
54a55,56
> # Update source may be either Hangar (default) or SpigotMC.
> update-source: Hangar
```

## messages.yml
```
1c1,4
< # messages.yml
---
> # Message text may be localized to suit.
> # Both legacy and MiniMessage format codes are supported.
> # See https://github.com/SlimeDog/SlimeDogCore/wiki/Formatting-Codes.
> # Undefined messages default to internal values (ie., US English).
3,8c6
< # All messages produced by BiomeRemap may be localized here.
< # This file must contain valid YAML code.
< # A YAML checker may be found at http://www.yamllint.com
< #
< # Message may contain color codes and other format codes. Both & and § are recognized.
< # A list of valid formatting codes may be found at https://minecraft.fandom.com/wiki/Formatting_codes
---
> # This file must contain valid YAML code. A YAML checker may be found at http://www.yamllint.com
```