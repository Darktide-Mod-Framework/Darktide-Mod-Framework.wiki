# Commands

This module makes it easy to create custom chat commands.

Chat commands are instructions prefixed by `'/'` that the user can execute by typing into the chat window.

!> **When a toggable mod is disabled, all of its commands are disabled.** If this isn't desirable, you can re-enable them inside [`on_disabled`](events.md#on_disabled).


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `DMFMod:command`
Adds a new chat command.

Whenever the user types a chat message starting with `/command_name`, the chat command will be executed.
The `command_function` handler will receive the rest of the phrase as arguments, separated at whitespace.

Note that other players won't receive the message.

It is recommended that you [localize](localization.md) the command description.

**Parameters**

+ `command_name` _[string]_ Command name, without the leading `/`.
  Should contain only alphanumeric characters and underscores.
+ `command_description` _[string?]_ Short command description. Can include newlines (`'\n'`).
+ `command_function` _[function]_ Command handler.
  + `...` _[string]_ Command arguments.


<!--========================================================================-->
### `DMFMod:command_remove`
Removes a chat command registered by this mod.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
### `DMFMod:command_disable`
Disables a chat command registered by this mod.

The effect of disabling a command is the same as if the command had been removed, but it can be re-enabled later with just the name.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
### `DMFMod:command_enable`
Re-enables a disabled chat command registered by this mod.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
### `DMFMod:remove_all_commands`
Removes all commands registered by this mod.

This is equivalent to calling [`command_remove`](#VMFModcommand_remove) on all commands registered by this mod.


<!--========================================================================-->
### `DMFMod:disable_all_commands`
Disables all commands registered by this mod.

This is equivalent to calling [`command_disable`](#VMFModcommand_disable) on all commands registered by this mod.


<!--========================================================================-->
### `DMFMod:enable_all_commands`
Re-enables all disabled chat commands registered by this mod.

This is equivalent to calling [`command_enable`](#VMFModcommand_enable) on all commands registered by this mod.


<!--========================================================================-->
## Example

This example adds a `/delayed` command that sends chat messages after a short delay.


```lua
-- FILE: ./scripts/mods/my_mod/my_mod.lua
local _reminders = {}

-- The help string can have multiple lines.
local CMD_REMINDER_HELP = [[
Send a chat message after a delay.
Usage: /delayed <delay> <message>
]]

mod:command("reminder", CMD_REMINDER_HELP, function(...)
    local phrase = table.concat({...}, " ")
    if phrase == "" then
        mod:error("No phrase provided.")
        return
    end

    table.insert(_reminders, delay)
end)

-- AUXILIARY METHOD: Sends chat messages that are due.
function mod.update(dt)
    for phrase, t in pairs(_delayed_phrases) do
        t = t - dt -- Decrement the timer

        if t < 0 then
            Managers.chat:send_chat_message(1, phrase)
            _delayed_phrases[phrase] = nil
        else
            _delayed_phrases[phrase] = t
        end
    end
end
```
