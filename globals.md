# Globals

These objects are added to the global environment.


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `new_mod`
Creates and registers a new DMF-based mod.

Mod resources can be specified as either a table, a function or a string.
+ _[table]_: used as-is for the given field.
+ _[function]_: executed. Return value used.
+ _[string]_: interpreted as a file path that is executed. Return value used.

**Parameters**

+ `mod_name` _[string]_ System mod name. Must be globally unique.
+ `mod_resources` _[table]_ Mod resources definitions.
  + `mod_data` _[function | nil | string | table]_ See [Mod data](mod-data.md).
  + `mod_localization` _[function | nil | string | table]_ See [Localization](localization.md).
  + `mod_script` _[function | nil | string]_ Main mod script.

**Returns**

The newly created mod object.

<!--========================================================================-->
### `get_mod`
Get a DMF-based mod instance.

**Parameters**

+ `mod_name` _[string]_ System mod name.

**Returns**

The mod instance, or `nil` if it doesn't exist.


<!--========================================================================-->
## Properties

<!--========================================================================-->
### `VT1`
+ Type: _[boolean]_

A global flag that is set to `true` if the game is Vermintide 1, or `false` otherwise.
