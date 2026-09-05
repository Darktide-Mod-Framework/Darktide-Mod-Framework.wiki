# Expanded Metadata
The `info.json` metadata object is an optional file that contains various details about the mod, intended to provide a standardized format for various tools to read. The main fields are fields which are used natively by DMF; see the [Creating Mods page](https://dmf-docs.darkti.de/#/creating-mods#infojson-optional). This page details the community convention for fields which can be used by non-DMF tools, such as mod managers, to present clearer information to users and/or implement additional functionality.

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
  "dependencies": {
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

English display name for the mod. This is technically independent from the `mod_name` in `mod_localization.lua`, but it's recommended to copy those values. The intent is to allow tools to access this information without having to read a lua file.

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

Each `field: value` pair contains strings for the donation medium name and URL to the donation medium. The idea behind having the field is to label the URL clearly, so non-DMF tools won't need to implement complicated logic to determine which URL leads where. Such as if a mod manager has specific icons for Kofi and Patreon, it'll be easy to find the associated URL.

### `dependencies`
+ Type: _[object]_

Holds rules that should be enforced in the mod load order, primarily for requirements and compatibility. 

#### `required`
+ Type: _[array (string)]_

A list of mods which must be included in the `mod_load_order.txt` in order for this mod to function. Use the internal names of the mod. I.e. Use the name of the folder and `.mod` file.

The convention is to include any mod that, if absent, would break some concrete functionality, even when the rest of the mod can work without that specific function. In contrast, when a mod's presence adds/changes functionality, but its absence does NOT break things, that mod should instead be noted in the mod description. 

For example, a mod `hadron_analysis` requires `varlet_combat_data` to track the amount of staggered enemies and `decorator_servitor` to have a cleaner view in the Mod Options. If `varlet_combat_data` is missing, it prevents the mod from functioning in terms of tracking data, so it goes into `required`. If `decorator_servitor` is missing, the Mod Options are still functional, so it goes into `mod_description` or the full description found in the `homepage`.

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