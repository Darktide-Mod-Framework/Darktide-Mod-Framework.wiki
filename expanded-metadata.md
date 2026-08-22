# Expanded Metadata
The `info.json` metadata object is an optional file that contains various details about the mod, intended to provide a standardized format for various tools to read. The main fields are used natively by DMF, but they are not required; these fields are described in the [Creating Mods page](https://dmf-docs.darkti.de/#/creating-mods#infojson-optional). This page details the expanded community convention for other fields which we've found useful.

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
  "load_order_rules": {
    "required": ["<requirement_1>"],
    "self_after": ["<requirement_1>", "<some_other_mod>"],
    "self_before": []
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

<!--========================================================================-->
## Fields

<!--========================================================================-->
### `name`
+ Type: _[string]_

English display name for the mod. This is technically independent from the `mod_name` in `mod_localization.lua` but it's recommended to copy those values over. The intent is to allow tools to access this information without having to read a lua file.

### `description`
+ Type: _[string]_

Same as `name`, but for the `mod_description`.

### `homepage`
+ Type: _[string]_

A URL to the webpage where the mod is primarily hosted, including the full mod description and downloadable files.

### `source`
+ Type: _[string]_

A URL to the webpage where the mod's source code is hosted, if this is a different page from the `homepage`. This field is explicitly included to facilitate and encourage collaboration among mod authors, as opposed to hiding it under a generic `mirrors` field.

### `funding`
+ Type: _[object (string)]_

Each `field: value` pair contains strings for the donation medium name and URL to the donation medium. The idea behind having the field is to make it clear for the third party tools.

### `load_order_rules`
+ Type: _[object]_

Holds the rules pertaining to the mod load order, primarily for dependency and compatibility. 

#### `required`
+ Type: _[array (string)]_

A list of mods which must be included in the `mod_load_order.txt` in order for this mod to function. Use the internal names of the mod. I.e. Use the name of the folder and `.mod` file.

#### `alternative_required`
+ Type: _[array (array (string))]_

When there are interchangeable requirements, each value array contains a standalone list of required mods, which we'll call a requirements group. 

To fulfill a requirements group, the load order must contain all mods included in that requirements group. Requirements groups act as equivalent alternatives to each other; the mod will be able to function if load order fulfills at least one requirement group(s).

Say there is "My Mod" that includes:
```json
    "required": ["<requirement_1_1>"],
    "alternative_required: [
        ["<requirement_2_1>", "<requirement_2_2>"]
    ],
```

"My Mod" will work if "requirement_1_1" is installed, even if "requirement_2_1" and "requirement_2_2" are not, because it fulfills the main requirements group.  \
"My Mod" will work if "requirement_1_1" and "requirement_2_2" are installed, even if "requirement_2_1" is not, because it fulfills the first alternative requirements group.  \
"My Mod" will NOT work if only "requirement_2_1" is installed, because it fulfills neither requirements groups.

For a real-world example, this can be seen with mods that require (SimpleAudio) or (DarktideLocalServer and Audio).

#### `self_after`
+ Type: _[array (string)]_

A list of mods which this mod will load after in the load order, if they are present. Uses the internal mod name.

#### `self_before`
+ Type: _[array (string)]_

A list of mods which this mod will load before in the load order, if they are present. Uses the internal mod name.

### `localization`
+ Type: _[object (object (string))]_

This object contains the localizations for the other fields here. Each field in `localization` is the language id, and the associated value is an object containing the field names and what string replaces the default value.

Which fields are localized is left to the localizer's discretion. Typically, the `name` and `description` are the only fields localized.