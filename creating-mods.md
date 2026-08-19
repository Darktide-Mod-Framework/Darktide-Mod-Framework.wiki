# Creating Mods

1. Download the latest Darktide Mod Builder release: https://github.com/Darktide-Mod-Framework/Darktide-Mod-Builder/releases
1. Run `path/to/dmb.exe create <mod name>` in the mods folder. This generates a mod folder with the same name.
1. Add the new mod name to your `mod_load_order.txt` file.
1. Reload mods or restart the game. If Developer Mode is enabled, mods can be reloaded in-game with the **Reload Mods** keybind. It defaults to <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> and can be changed in the Darktide Mod Framework options.

## The Structure of a Mod

A DMF mod is initially comprised of three `.lua` files, and then there's a `.mod` file for file organization:
- `<mod name>/scripts/mods/<mod name>/<mod name>.lua`
- `<mod name>/scripts/mods/<mod name>/<mod name>_data.lua`
- `<mod name>/scripts/mods/<mod name>/<mod name>_localization.lua`
- `<mod name>/<mod name>.mod`
- `<mod name>/info.json` (optional metadata file)

At a minimum, every Darktide mod will have these four files.

### `<mod name>.lua`

This is the main script of your mods. Most of your logic will live here (or you'll load other files from here). See [Hooks](https://dmf-docs.darkti.de/#/hooks).

### `<mod name>_data.lua`

This file contains your mod data and widgets. Widgets are settings users can change through the Mod Options menu. See [Mod Data](https://dmf-docs.darkti.de/#/mod-data) and [Widgets (mod options)](https://dmf-docs.darkti.de/#/widgets).

### `<mod name>_localization.lua`

This file returns a table of localizations for use in your mod. See [Localization](https://dmf-docs.darkti.de/#/localization).

### `<mod name>.mod`

This file contains the file addresses of the previous three files. For example:

```lua
return {
  run = function()
    fassert(rawget(_G, "new_mod"), "`my_mod` encountered an error loading the Darktide Mod Framework.")

    new_mod("my_mod", {
      mod_script       = "my_mod/scripts/mods/my_mod/my_mod",
      mod_data         = "my_mod/scripts/mods/my_mod/my_mod_data",
      mod_localization = "my_mod/scripts/mods/my_mod/my_mod_localization",
    })
  end,
  packages = {
    -- "packages/path/to/package",
  },
}
```

The crucial part is having those three files. Differences in directory address structure can be handled by writing the new addresses in the `.mod` file, but it is recommended to adhere to the above, typical structure for compatibility with other mods and the base game's scripts. This file itself, however, must adhere to the `<mod name>/<mod name>.mod` file location.

Package resources listed in the optional `packages` array are loaded when the mod is initialized and released when the mod is unloaded. Package paths omit the `.package` extension.

### `info.json` (optional)

A mod can provide a loose metadata object in `info.json`, next to its `.mod` file. No metadata field is required, and tools other than DMF may define and consume additional fields.

```json
{
  "name": "My Mod",
  "description": "Description",
  "version": "1.0.0",
  "author": "Author Name",
  "homepage": "https://www.nexusmods.com/warhammer40kdarktide/mods/<mod_id>",
  "source": "https://github.com/<username>/<repository>",
  "funding": {
    "kofi": "https://ko-fi.com/<username>",
    "patreon": "https://www.patreon.com/<username>"
  },
  "load_order": {
    "requirements": [
      ["<name_of_requirement_1_1>"],
      ["<name_of_requirement_2_1>", "<name_of_requirement_2_2>"]
    ],
    "load_after": ["<name_of_requirement_1_1>", "<name_of_requirement_2_1>"],
    "load_before": []
  },
  "localization": {
    "zh-cn": {
      "name": "我的模组",
      "description": "描述"
    },
    "de": {
      "name": "Mein Mod",
      "description": "Beschreibung"
    }
  }
}
```

DMF currently uses the `version` and `author` values in the Mod Options header and startup log. The displayed mod name and description still come from `mod_data`. See [Metadata](mod-data.md#metadata) for details.

The "load_order" section is purely for third party tools and not DMF. However, the convention will be described here for posterity:
- "requirements": An array of arrays of strings. Each sub-array is a standalone list of requirements, listing the internal mod names, which we will refer to as a requirements group. To fulfill a requirements group, the load order must contain all mods listed in that requirements group. Requirements groups act as alternatives to each other; the mod will be able to function if load order fulfills at least one (but not necessarily all) requirement group(s). Here are some possible scenarios based on the example:
  - "My Mod" will work if "requirement_1_1" is installed, even if "requirement_2_1" and "requirement_2_2" are not, because it fulfills the first requirements group.
  - "My Mod" will work if "requirement_1_1" and "requirement_2_2" are installed, even if "requirement_2_1" is not, because it fulfills the first requirements group.
  - "My Mod" will NOT work if only "requirement_2_1" is installed, because it fulfills neither requirements groups.
  - For a real-world example, this can be seen with mods that require (SimpleAudio) or (DarktideLocalServer and Audio).
- "load_after": An array of strings. A list of mods which this mod will load after in the load order, if they present.
- "load_before": An array of strings. A list of mods which this mod will load before in the load order, if they present.

## Useful resources

- [Darktide Source Code](https://github.com/Aussiemon/Darktide-Source-Code)
- [Darktide Mod Framework](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework)
- [Lua Reference Manual](https://www.lua.org/manual/5.1/manual.html)
- [How to decompile the source (Windows/Linux)](https://backup158.github.io/Darktide_Decompiling)

## Useful developer tools

- [Darktide CLI](https://www.nexusmods.com/warhammer40kdarktide/mods/1016): A CLI program to execute Lua code in the current game session and capture realtime logs

### Open Source Mods

Some notable modders have graciously uploaded the source code of their mods:

- [Aussiemon's Darktide Mods](https://github.com/aussiemon/darktide-mods)
- [raindish's Darktide Mods](https://github.com/danreeves/darktide-mods)
- [Wobin's Darktide Mods](https://github.com/stars/Wobin/lists/darktide-mods)
- [alxl's Darktide Mods](https://github.com/ItsAlxl/DarktideMods)
- [deluxghost's Darktide Mods](https://github.com/deluxghost/darktide-mods)
- [Zombine's Darktide Mods](https://github.com/zombine04/darktide-mods)
- [Seventeen's Darktide Mods](https://github.com/ronvoluted/darktide-mods)
- [Backup158's Unremarkable Darktide Mods](https://github.com/stars/Backup158/lists/darktide-mods)
- [Alfthebigheaded's Darktide Mods](https://github.com/stars/ATCostello/lists/alf-s-darktide-mods)
- [IndicaBunny The Baked Bnnuy's Darktide Mods](https://github.com/stars/MaddyMarv/lists/darktide-mods)

Contribute to the community by sharing your open source mods here.
