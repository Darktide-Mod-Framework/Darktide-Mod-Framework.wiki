# Mod data

The mod data is defined when the mod is created with [`new_mod`](globals.md#new_mod). It cannot be changed afterwards. The mod data file is a Lua script that returns a table.


<!--========================================================================-->
## Properties

<!--========================================================================-->
### `name`
+ Type: _[string]_
+ Default: `mod_name`

The mod name that is be displayed to the user.

<!--========================================================================-->
### `description`
+ Type: _[string]_
+ Default: `nil`

The mod description that is be displayed to the user.


<!--========================================================================-->
### `is_togglable`
+ Type: _[boolean]_
+ Default: `false`

Is this mod toggable on and off?


<!--========================================================================-->
### `is_mutator`
+ Type: _[boolean]_
+ Default: `false`

Is this mod a mutator?

Mutators are always [toggable](#is_togglable).


<!--========================================================================-->
### `mutator_settings`
+ Type: _[table]_
+ Default: `{}`

Extra mutator settings. See [Mutators](mutators.md#mutator-settings)


<!--========================================================================-->
### `options`
+ Type: _[table]_
+ Default: `{}`

Mod widget options definitions. See [Widgets](widgets)


<!--========================================================================-->
### `allow_rehooking`
+ Type: _[boolean]_
+ Default: `false`

When this setting is set to `true`, the mod is allowed to replace a hook by hooking into it again.


<!--========================================================================-->
## Accessor functions
Some methods are provided to get the mod data from other files.


<!--========================================================================-->
### `DMFMod:get_name`
+ **Return type:** _[string]_

The internal name of the mod.


<!--========================================================================-->
### `DMFMod:get_readable_name`
+ **Return type:** _[string]_

Returns the mod name defined in its `mod_data`, or its internal name otherwise


<!--========================================================================-->
### `DMFMod:get_description`
+ **Return type:** _[string]_

Returns the mod description defined in its `mod_data`, or its internal name otherwise.


<!--========================================================================-->
### `DMFMod:is_enabled`
+ **Return type:** _[boolean]_

Returns `true` if the mod is currently is enabled or is non-toggleable mods.

!> **This function will return `true` when the mod is being loaded, even if the mod is disabled.** This behaviour may change in a future release of DMF, so to guarantee forward compatibility avoid calling `DMFMod:is_enabled` until the mod script finishes executing.


<!--========================================================================-->
### `DMFMod:get_internal_data`
Universal function for retrieving any internal mod data.

!> **Returned table values are read-only.** The behaviour of DMF when a value is modified is undefined.

**Parameters**

+ `key` _[string]_ Data entry name. One of the following:
  + `"name"`,
  + [`"readable_name"`](#name),
  + [`"description"`](#description),
  + [`"is_togglable"`](#is_togglable),
  + `"is_enabled"`,
  + [`"is_mutator"`](#is_mutator),
  + [`"options"`](#options),
  + [`"mutator_config"`](#mutator_config),
  + [`"allow_rehooking"`](#allow_rehooking),
  + `"mod_handle"`,
  + `"workshop_id"`,
  + `"workshop_name"`.

**Returns**

Associated value.


<!--========================================================================-->
## Example

```lua
-- FILE: .my_mod/scripts/mods/my_mod/my_mod_data.lua
local mod = get_mod("my_mod")
return {
    name = mod:localize("mod_name"),
    description = mod:localize("mod_description"),
    is_togglable = true,
}
```
