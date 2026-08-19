# Commands

Provides methods to create custom chat commands.

Chat commands are instructions prefixed by `'/'` that the user can execute by typing into the chat window.

!> **When a toggable mod is disabled, all of its commands are disabled.** If this isn't desired, you can re-enable them inside [`on_disabled`](events.md#on_disabled).


<!--========================================================================-->
## Autocomplete

While entering a command name and keeping the caret at the end, press <kbd>Tab</kbd> or <kbd>Right Arrow</kbd> to autocomplete it. DMF first completes the common prefix shared by matching commands, then cycles through individual matches. After the first space, completion stops and the remaining text is treated as command arguments.

<kbd>Tab</kbd> keeps its normal chat channel behavior when the message does not start with `/`.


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
+ `command_description` _[string]_ Short command description. Can include newlines (`'\n'`).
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

This is equivalent to calling [`command_remove`](#dmfmodcommand_remove) on all commands registered by this mod.


<!--========================================================================-->
### `DMFMod:disable_all_commands`
Disables all commands registered by this mod.

This is equivalent to calling [`command_disable`](#dmfmodcommand_disable) on all commands registered by this mod.


<!--========================================================================-->
### `DMFMod:enable_all_commands`
Re-enables all disabled chat commands registered by this mod.

This is equivalent to calling [`command_enable`](#dmfmodcommand_enable) on all commands registered by this mod.


<!--========================================================================-->
## Built-in DMF Commands

### `DMFMod:clean_chat_notifications`
If there are notifications when this command is called, it triggers Darktide's notification clear function, which removes all events from the notifications pop-up bar on the right side of the screen. 

Called by `/clean_chat_notifications`. It's typically used to clear excessive error messages.

### `DMFMod:clean_chat_history`
When DMF is set to track chat command history, calling this empties that list.

Called by `/clean_chat_history`.

<!--========================================================================-->
## Example

This example adds a `/delayed` command that sends chat messages after a short delay.


```lua
-- FILE: ./scripts/mods/delayed_message/delayed_message.lua

local mod = get_mod("DelayedMessage")
local DESCRIPTION = "<seconds> <message> (Send chat message after a delay)"
local delayedMessages = {}

mod:command("delayed", DESCRIPTION, function(delay, ...)
	delay = tonumber(delay)

	if delay == nil then
		mod:error("No delay provided.")
		return
	end

	local message = table.concat({...}, " ")

	if message == "" then
		mod:error("No phrase provided.")
		return
	end

	table.insert(delayedMessages, {
		message = message,
		time = os.clock() + delay,
	})
end)


function mod.update()
	if #delayedMessages == 0 then
		return
	end

	for i, delayed in pairs(delayedMessages) do
		if os.clock() >= delayed.time then
			mod:echo(delayed.message)

			table.remove(delayedMessages, i)
		end
	end
end

```

Running `/delayed 3 Blood for the emperor, skulls for the golden throne` will insert the following item in the `delayedMessages` table:
```lua
{ message = "Blood for the emperor, skulls for the golden throne", time = 13.002818 } -- if os.clock() is currently 10.002818
```

`mod.update()` will be called every frame, checking whether each message's delayed time is equal to or greater than the current CPU clock time. If so, the message is sent and removed from the table.
