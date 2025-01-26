# Localization

DMF provides some utilities to assist with mod localization.

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `DMFMod:localize`
Returns a localized version of a string, with optional formatting.

The formatting follows the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.

**Parameters**

+ `text_id` _[string]_ Localization text id.
+ `...` _[string]_ Parameters used in the formatting.

**Returns**

A formatted localized string, or a string containing an error message. If the `text_id` wasn't found, it is wrapped in angled brackets and returned (eg, `<text_id>`).


<!--========================================================================-->
## Mod Localization File
The localization file is defined when the mod is created with [`new_mod`](globals.md#new_mod). It cannot be changed afterwards. The localization file is a Lua script that returns a table of localization definitions:

```lua
return {
    mod_description = {
        en = "This is my awesome mod!",
        fr = "Voulez-vous coucher avec moi ?",
    },
    text_id_2 = {
        language_code = "<localized text>",
    },
    --[[ ... ]]
}
```

Within the tables identified by each `text_id` variable, there are strings assigned to its respective language code. Language codes follow the formatting from Microsoft Windows's Locale ID (LCID), which is similar to ISO 639. Example language codes can be found in the [localization manager in the Darktide Source Code](https://github.com/Aussiemon/Darktide-Source-Code/blob/master/scripts/managers/localization/localization_manager.lua). 

If the user's current game language does not have a localization option defined, DMF defaults to the value defined in English, `en`. See [dmf.quick_localization](https://github.com/Darktide-Mod-Framework/Darktide-Mod-Framework/blob/master/dmf/scripts/mods/dmf/modules/core/localization.lua).