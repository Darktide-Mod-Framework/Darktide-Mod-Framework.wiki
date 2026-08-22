# Expanded Metadata
The `info.json` metadata object is an optional file that contains various details about the mod, intended to provide a standardized format for various tools to read. The main fields are used natively by DMF, but they are not required; these fields are described in the [Creating Mods page](https://dmf-docs.darkti.de/#/creating-mod#info-json-optional). This page details the expanded community convention for other fields which we've found useful.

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
  "required": ["<requirement_1>"],
  "self_after": ["<requirement_1>", "<some_other_mod>"],
  "self_before": []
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

### `required`
+ Type: _[array (string)]_


array of arrays of strings. Each sub-array is a standalone list of requirements, listing the internal mod names, which we will refer to as a requirements group. To fulfill a requirements group, the load order must contain all mods listed in that requirements group. Requirements groups act as alternatives to each other; the mod will be able to function if load order fulfills at least one (but not necessarily all) requirement group(s). Here are some possible scenarios based on the example:
  - "My Mod" will work if "requirement_1_1" is installed, even if "requirement_2_1" and "requirement_2_2" are not, because it fulfills the first requirements group.
  - "My Mod" will work if "requirement_1_1" and "requirement_2_2" are installed, even if "requirement_2_1" is not, because it fulfills the first requirements group.
  - "My Mod" will NOT work if only "requirement_2_1" is installed, because it fulfills neither requirements groups.
  - For a real-world example, this can be seen with mods that require (SimpleAudio) or (DarktideLocalServer and Audio).
- "load_after": An array of strings. A list of mods which this mod will load after in the load order, if they present.
- "load_before": An array of strings. A list of mods which this mod will load before in the load order, if they present.
optional support for required:
```json
    "required": [
      ["<name_of_requirement_1_1>"],
      ["<name_of_requirement_2_1>", "<name_of_requirement_2_2>"]
    ],

```