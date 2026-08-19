# Events

Provides a callback system to notify mods of important events. To listen for an specific event, just define that method in a `DMFMod` instance.

!>**Callbacks are executed even if the mod is disabled.** If this isn't desirable, you should check [`mod:is_enabled()`](mod-data.md#DMFModis_enabled).

<!--========================================================================-->
## Callbacks

<!--========================================================================-->
### `update`
Callback executed every game tick.

!> **Doing slow operations every tick can incur a performance penalty.**

**Parameters**

+ `dt` _[number]_ Time elapsed since the last update, in seconds.


<!--========================================================================-->
### `on_unload`
Callback executed when mods are unloaded by the game.

This happens when either:

+ Mods are being reloaded, eg. <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> has been pressed.
+ The game is exiting.

**Parameters**

+ `exit_game` _[boolean]_ True if the game is exiting.


<!--========================================================================-->
### `on_game_state_changed`
Callback executed when the game state changes. Game state names can be found in the source code under `scripts/game_states/game`.

**Parameters**

+ `status` _[string]_ Either `"enter"` or `"exit"`.
+ `state_name` _[string]_ New state being entered. Usually one of the following:
  + `"StateSplash"`: Initial loading and splash screens.
  + `"StateMainMenu"`: Character select screen.
  + `"StateLoading"`: Loading screen.
  + `"StateGameplay"`: In a mission, Mourningstar hub, Psykhanium, etc.


<!--========================================================================-->
### `on_setting_changed`
Callback executed when a mod setting is changed.

This callback is executed whenever [`mod:set`](settings.md#dmfmodset) is called with it's `notify_mod` argument set to `true`. Eg,

```lua
mod:set("foo", 42, true) --> Will trigger mod.on_setting_changed
```

This can happen if the setting has an associated [widget](widgets.md).

Use [`mod:get(setting_id)`](settings.md#dmfmodset) inside the callback to get the new value.

**Parameters**

+ `setting_id` _[string]_ Name of the setting.


<!--========================================================================-->
### `on_settings_reset`
Callback executed after the user confirms resetting all settings on the mod's current options page to their default values.

The callback is executed once after the reset operation, including when every setting was already at its default value. Individual values changed by the reset still trigger [`on_setting_changed`](#on_setting_changed).

This callback has no parameters.


<!--========================================================================-->
### `on_enabled`
Callback executed when the mod is enabled.

> This callback is only executed for togglable mods. When this callback is executed, all hooks and chat commands will already have been re-enabled. You can disable them here to counteract this behaviour.

**Parameters**

+ `initial_call` _[boolean]_ True if this is the first call after initialization.


<!--========================================================================-->
### `on_disabled`
Callback executed whenever the mod is disabled.

> This callback is only executed for togglable mods. When this callback is executed, all hooks and chat commands will already have been disabled. You can re-enable them here to counteract this behaviour.

**Parameters**

+ `initial_call` _[boolean]_ True if this is the first call after initialization.


<!--========================================================================-->
### `on_user_joined`
Callback executed when a player with the same mod joins the game. 

!> This event will _only_ be called for mods which have registered a network call. See [Networking](networking.md).

**Parameters**

+ `player` _[Player]_ Player joining the game.


<!--========================================================================-->
### `on_user_left`
Callback executed when a player with the same mod leaves the game.

!> This event will _only_ be called for mods which have registered a network call. See [Networking](networking.md).

**Parameters**

+ `player` _[Player]_ Player leaving the game.


<!--========================================================================-->
### `on_all_mods_loaded`
Callback executed when the game finishes loading all mods.


## Example

```lua
local mod = get_mod("my_mod")

mod.on_game_state_changed = function(status, state_name)
    if status == "enter" and state_name == "StateIngame" then
        mod:chat_broadcast("Attention everyone, we are now entering the Rat Zone.")
    end
end
```
