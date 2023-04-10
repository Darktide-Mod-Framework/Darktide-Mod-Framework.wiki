# Hooks

This module provides utilities for modifying the behaviour of other functions.

In essence, it allows mods to [monkey patch](https://en.wikipedia.org/wiki/Monkey_patch) any function.
Its purpose is to allow multiple mods to hook into the same function in a compatible way.
Also see [advice](https://en.wikipedia.org/wiki/Advice_%28programming%29) on Wikipedia.

!> **When a toggleable mod is disabled, all of its hooks are disabled.** If this isn't desirable, you can re-enable them inside [`on_disabled`](events.md#on_disabled).


<!--========================================================================-->
## Hook types
There are three types of hooks. Here's a quick overview of the differences between each. Read this carefully to choose the most suitable hook type.

#### Safe
+ **Executed when** the hooked function has fully executed but just before it returns.
+ **Protected context?** Yes (errors are _not_ propagated).
+ **Use when** you want to be notified of an event.
+ **Caveats:** Think before modifying the arguments.
+ **Order of execution:** hook order, FIFO.

#### Regular
+ **Executed when** the hooked function is called. The first hook is called which may in turn call the next one in the chain. The original function is always at the root (called last).
+ **Protected context?** No. Errors will crash the game.
+ **Use when** you want to modify the behaviour of a function.
+ **Caveats:** Hooks are _not_ required to call the next one in the chain, so your function may never be executed.
+ **Order of execution:** reverse hook order, LIFO.

#### Origin
+ **Executed when** the hook chain reaches the end.
+ **Protected context?** No. Errors will crash the game.
+ **Use when** you want to _replace_ the original function.  The original function will never be executed.
+ **Caveats:** There can only be one origin hook per function, across all mods.
+ **Order of execution:** N/A.


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `DMFMod:hook_safe`
Adds a listener to be executed whenever a function is called.

The handler is executed in _protected mode_: any errors are not propagated, but they are logged as an error (see [Logging](logging.md#DMFModerror)).
Furthermore, the handler is executed _after_ the method has finished executing but just _before_ it returns.

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until all mods have finished loading.

**Parameters**

+ `obj` _[string | table]_ Table holding the method. When this argument is a string, the hooking is defered.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.


<!--========================================================================-->
### `DMFMod:hook`
Hook into a function, allowing to replace its behaviour.

This is the core function that allows modders to alter any behaviour of Vermintide in a compatible way.

!> **A hook may not be executed when the function is called.** Hook handlers are _not_ required to call the next one in the chain. Thus, any hook may cut the chain short by not calling `func`. Any subsequent hooks in the chain will never be executed. If this is a dealbreaker, consider the alternative [`hook_safe`](#DMFModhook_safe) that is always executed.

!> **Handlers are NOT executed in protected mode.** Any uncaught error inside a hook handler will **crash the game**. Before using `hook`, check if [hook_safe](#DMFModhook_safe) can suit your needs.

> **Each mod can only hook into a function once.** Hooking into the same function twice wil lhave no effect, unless the mod specifically tags itself to [`allow_rehooking`](mod-data.md#allow_rehooking).

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until the game enters `StateIngame` for the first time.

**Parameters**

+ `obj` _[string | table]_ Table holding the method. When this argument is a string, the hooking is deferred.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `func` _[function]_ Next function.
  + `...` _[any]_ Function arguments.

See the [Examples](#Examples) below for more information.


<!--========================================================================-->
### `DMFMod:hook_origin`
Replace a function with a custom handler.

!> **The same caveats of [`DMFMod:hook`](#DMFModhook) also apply here.** Before using `hook_origin`, check if [hook_safe](#hook_safe) can suit your needs.

!> **There can only be one origin hook per function.** Avoid `hook_origin` whenever possible to improve compatibility with other mods.

Allows you to directly hook a function, replacing it. The original function will never be called. This hook will not be part of the hook chain proper, instead taking the place of the original function. There is a limit of a single origin hook for any given function.

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be deferred until all mods have finished loading.

**Parameters**

+ `obj` _[string | table]_ Table holding the method. When this argument is a string, the hooking is deferred.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.

<!--========================================================================-->
### `DMFMod:hook_require`
`hook_require` allows you to hook every past and future version of a game file, executing a callback function on every instance.
This also can be used to hook functions inside the file (see [examples](#hook-inside-hook_require)).
The chain of events is determined by mod load order.

Note that this hook cannot be disabled, although other types of hook made within its callback can still be enabled/disabled.

**Parameters**

+ `obj_str` _[string]_ The filename of the target`
+ `callback_func` _[function]_ hook handler

<!--========================================================================-->
### `DMFMod:hook_enable`
Re-enables all hooks belonging to this mod that are attached to the given function.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.


<!--========================================================================-->
### `DMFMod:hook_disable`
Disables all hooks belonging to this mod that are attached to the given function.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.


<!--========================================================================-->
### `DMFMod:enable_all_hooks`
Enable all hooks belonging to this mod.


<!--========================================================================-->
### `DMFMod:disable_all_hooks`
Disable all hooks belonging to this mod.


<!--========================================================================-->
## Examples

### Simple hook pattern
Hooking into a function allows modifying arguments and the output before it is returned.

```lua
mod:hook(math, "cos", function(func, angle)
    -- (1) Arguments to the function are modified.
    angle = angle - math.pi
    local val = func(angle)

    -- (2) Return values are modified.
    val = -val
    return val
end)
```
### Hook inside hook_require
```lua
mod:hook_require("scripts/utilities/items", function(instance)
  mod:hook_safe(instance, "character_level", function(item, ...)
    mod:notify("Hook is working!")
  end)
end)
```

### Kill all downed elves
**Vermintide 1 only.** This simple hook kills the elf whenever she is downed.

```lua
mod:hook(PlayerUnitHealthExtension, "_knock_down", function(func, self, unit, ...)
    local unit_owner = Managers.player:owner(unit)
    local hero_name = unit_owner:profile_display_name()

    -- If the elf is being knocked down, then she is instantly killed.
    -- Notice that in this case `func` will never be called, so later hooks
    -- and the original function won't execute.
    if hero_name == "wood_elf" then
        self:die(unit)
        return
    end

    -- Tail-call the original function. Passing along a vararg with remaining
    -- arguments makes the mod more robust to API changes in the game.
    return func(self, unit, ...)
end)
```
