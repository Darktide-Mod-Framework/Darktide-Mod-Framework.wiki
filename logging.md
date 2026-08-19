# Logging

DMF provides logging facilities for mods.

All functions receive a variable number of arguments optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.
Whether the message is written to the log file, chat, none or both is controlled in the DMF options menu. When the developer console is open, messages that are written to the log file can also be mirrored to it by enabling **Output Logs to Developer Console** under **Developer Mode**.

Here's a quick summary of all the log levels:

| Level     | Default output    | Intended purpose |
| --------- | ----------------- | :- |
| Notify    | Log and popup     | Message to the user. |
| Echo      | Log and chat      | Message to the user. |
| Echo Localized | Log and chat | Localizable message to the user. |
| Error     | Log and chat      | A problem was detected, and the mod has not been able to perform some function. |
| Warning   | Log and chat      | A problem was detected, but the the mod is still working as expected. |
| Info      | Log               | Confirmation that things are working as expected. |
| Debug     | None              | Detailed information for diagnosing problems. |


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `DMFMod:notify`
Log an echo message.

A message to the user that appears in the notifications bar (right side of the screen).

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.


<!--========================================================================-->
### `DMFMod:echo`
Log an echo message.

A message to the user.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.

<!--========================================================================-->
### `DMFMod:echo_localized`
Log an echo message.

A localizable message to the user.

**Parameters**

+ `localization_id` _[variable]_ Variable name for a string message stored in `<mod_name>_localization.lua`.
+ `...` _[any]_ Formatting parameters.


<!--========================================================================-->
### `DMFMod:error`
Log an error message.

Due to a more serious problem, the mod has not been able to perform some function.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.


<!--========================================================================-->
### `DMFMod:warning`
Log a warning message.

An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The mod is still working as expected.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.


<!--========================================================================-->
### `DMFMod:info`
Log an info message.

Confirmation that things are working as expected.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.


<!--========================================================================-->
### `DMFMod:debug`
Log a debug message.

Detailed information, typically of interest only when diagnosing problems.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.
