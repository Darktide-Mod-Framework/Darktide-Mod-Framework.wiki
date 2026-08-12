# Creating Mods

1. Download the latest Darktide Mod Builder release: https://github.com/Darktide-Mod-Framework/Darktide-Mod-Builder/releases
1. Run `path/to/dmb.exe create <mod name>` in the mods folder. This generates a mod folder with the same name.
1. Add the new mod name to your `mod_load_order.txt` file.
1. Reload mods or restart the game. Mods can be reloaded in-game by pressing <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> if Developer Mode is enabled. Enable it in the Darktide Mod Framework options.

## The Structure of a Mod

A DMF mod is initially comprised of three `.lua` files, and then there's a `.mod` file for file organization:
- `<mod name>/scripts/mods/<mod name>/<mod name>.lua`
- `<mod name>/scripts/mods/<mod name>/<mod name>_data.lua`
- `<mod name>/scripts/mods/<mod name>/<mod name>_localization.lua`
- `<mod name>/<mod name>.mod`

At a minimum, every Darktide mod will have these four files.

### `<mod name>.lua`

This is the main script of your mods. Most of your logic will live here (or you'll load other files from here). See [Hooks](https://dmf-docs.darkti.de/#/hooks).

### `<mod name>_data.lua`

This file contains your mod data and widgets. Widgets are settings users can change through the Mod Options menu. See [Mod Data](https://dmf-docs.darkti.de/#/mod-data) and [Widgets (mod options)](https://dmf-docs.darkti.de/#/widgets).

### `<mod name>_localization.lua`

This file returns a table of localizations for use in your mod. See [Localization](https://dmf-docs.darkti.de/#/localization).

### `<mod name>.mod`

This file contains the file addresses of the previous three files.

The crucial part is having those three files. Differences in directory address structure can be handled by writing the new addresses in the `.mod` file, but it is recommended to adhere to the above, typical structure for compatibility with other mods and the base game's scripts. This file itself, however, must adhere to the `<mod name>/<mod name>.mod` file location.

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

Contribute to the community by sharing your open source mods here.