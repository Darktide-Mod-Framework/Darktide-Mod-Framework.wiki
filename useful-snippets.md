## Overlay the current UI with details on what each element is named
```lua
mod:command("debug_scenegraph", "", function()
    mod.debugging = not mod.debugging
end)

local UIRenderer = mod:original_require("scripts/managers/ui/ui_renderer")

mod:hook_safe(UIRenderer, "begin_pass", function(self, ui_scenegraph, input_service, dt, render_settings)
    if mod.debugging then
        UIRenderer.debug_render_scenegraph(self, ui_scenegraph)
    end
end)

```

## Set your locale to test other languages
You can add this text to **binaries\mod_loader** above `local localization_manager = LocalizationManager:new()` in `Main.init` to hardcode the game's localization id: 
```lua
local app_user_setting_orig = Application.user_setting
Application.user_setting = function(setting_id, ...)
  if setting_id == "language_id" then
    return "zh-cn" -- Change this to change locale
  else
    return app_user_setting_orig(setting_id, ...)
  end
end
```
This lets you view the game in other languages without needing to change your system language 

## Hooking Input Actions
In Darktide, all of your inputs are sent to the server as actions, and the server then processes what's supposed to happen before sending the result to the clients. As a consequence, you have to affect the actions the game receives in order to perform actions for the player.

All input actions are handled by `InputService.get(...)`, which points to either `InputService._get(...)` or `InputService._get_simulate(...)` depending on whether or not the service is simulating an action. Unless you have a good reason not to, you should probably hook both with the same function, like so:
```lua
local input_action_hook = function(func, self, action_name)
	local value = func(self, action_name) -- get original value
	-- do other logic here
	return value -- return original value for vanilla behavior
end
mod:hook(CLASS.InputService, "_get", input_action_hook)
mod:hook(CLASS.InputService, "_get_simulate", input_action_hook)
```
`InputService.get(...)` is called once per frame per action; essentially, the game is continually "asking" for the input value of every `action_name`. As such, the hook can be used to detect and/or manipulate inputs. In this snippet, the hook detects when a user presses the jump action and then changes it so that the game never receives that jump input:
```lua
local input_action_hook = function(func, self, action_name)
	local value = func(self, action_name)
	if value and action_name == "jump" then
		mod:echo("you just tried to jump but I won't let you")
		return false
	end
	return value
end
```
The type of the returned value depends on the `action_name`. Here's a snippet taken from ChatBlock by raindish that suppresses all inputs:
```lua
local input_action_hook = function(func, self, action_name)
	local value = func(self, action_name)
	local value_type = type(value)

	if value_type == "boolean" then
		return false
	elseif value_type == "number" then
		return 0
	elseif value_type == "userdata" then
		return Vector3(0, 0, 0)
	end
	return value
end
```

# Other Snippets
## Draw a Hitbox for the Trapper's Net
Basic hook onto the Trapper/"netgunner"'s visual effect that displays a wireframe sphere displaying the player netting scan radius, using a [LineObject](https://help.autodesk.com/view/Stingray/ENU/?guid=__lua_ref_obj_stingray_LineObject_html).
```lua
local Dodge = require("scripts/extension_systems/character_state_machine/character_states/utilities/dodge")
local renegade_netgunner_actions = require('scripts/settings/breed/breed_actions/renegade/renegade_netgunner_actions')

local monkeyname = '_' .. mod:get_name()
local monkeyname_line_object = monkeyname .. '_line_object'

assert(renegade_netgunner_actions.shoot_net.net_dodge_sweep_radius)
assert(renegade_netgunner_actions.shoot_net.net_sweep_radius)
mod:hook_require('scripts/settings/fx/effect_templates/renegade_netgunner_net', function(instance)
	mod:hook_safe(instance, 'start', function(template_data, template_context)
		local world = template_context.world
		local line_object = world:create_line_object()
		template_data[monkeyname_line_object] = line_object
	end)
	mod:hook_safe(instance, 'update', function(template_data, template_context, dt, t)
		local game_session = template_context.game_session
		local world = template_context.world
		local line_object = template_data[monkeyname_line_object]
		if not line_object then
			return
		end
		LineObject.reset(line_object)
		
		local net_game_object_id = template_data.game_object_id
		local pos = GameSession.game_object_field(game_session, net_game_object_id, 'net_sweep_position')
		local player = Managers.player:local_player(1).player_unit
		local radius = nil
		if player and ALIVE[player] and Dodge.is_dodging(player) then
			radius = renegade_netgunner_actions.shoot_net.net_dodge_sweep_radius
		else
			radius = renegade_netgunner_actions.shoot_net.net_sweep_radius
		end
		LineObject.add_sphere(line_object, Color.light_green(), pos, radius, 10, 2)
		
		LineObject.dispatch(world, line_object)
	end)
	mod:hook_safe(instance, 'stop', function(template_data, template_context)
		local world = template_context.world
		local line_object = template_data[monkeyname_line_object]
		if line_object then
			LineObject.reset(line_object)
			LineObject.dispatch(world, line_object)
			world:destroy_line_object(line_object)
			template_data[monkeyname_line_object] = nil
		end
	end)
end)
```

## Sample Custom View
[Boilerplate](https://github.com/ronvoluted/darktide-mods/tree/main/CustomViewBoilerplate) from [Seventeen Ducks in a trenchcoat](https://github.com/ronvoluted)

# General terminology
### Husks 
Husks are the "marionette mirror" of a unit that is controlled by a remote peer.
The common case is the player, as the main/controlling version of a player is naturally on the machine that particular human is sitting in front of, while everyone else sees a "mirror" of that, which isn't controlled locally, but from the remote machine
### Entity
An Entity is a "discrete thing that exists". Units with or without script extensions are entities, but so are light sources, static units in the level, collision volumes, ... An entity can even be an empty thing that merely exists to mark a position for something else (e.g. like the "Empty" in Blender that doesn't have any vertices of its own, but still behaves like an object in the scene)

### Widgets, Passes, Scenegraphs
A view is composed of widgets and widgets are composed of passes. Widgets are single pieces of UI (e.g. the stamina bar) while passes are the different components of those widgets (e.g. the individual bars, the text "STAMINA," the percentage text, etc.)
Widgets are placed via a scenegraph, which is a hierarchical collection of nodes that act as anchors for said widgets and describes the visual layout of the view.
Widget definitions are typically placed in a definitions table (alongside the associated scenegraph definition), and created using `UIWidget.create_definition`, which is where passes come into play.
A widget is composed of one or more passes that each define an individual aspect of the widget (a texture, rectangle, triangle, simple logic, text, etc.). You can dig into `UIPasses `to see what pass types there are and how they can be configured.

This definitions table is supplied to `BaseView.init` (via `[class].super.init` calls), which automates the creation of the scenegraph and any widgets defined there. You can manually define and create more widgets yourself, of course.

A view element is essentially a collection of widgets and associated logic that together comprise a single (usually modular) component of a larger view


# Custom table merge with vararg parameter
This is a custom version of table.merge_recursive that is defined in the games source code.
```lua
table.merge_recursive_n = function (dest, ...)
    local dest = dest or {}
    local num_args = select('#', ...)
    local arg = {...}
    for i = 1, num_args do
        local source = arg[i]
        for key, value in pairs(source) do
            local is_table = type(value) == "table"
            if value == source then
                dest[key] = dest
            elseif is_table and type(dest[key]) == "table" then
                table.merge_recursive_n(dest[key], value)
            elseif is_table then
                dest[key] = table.clone(value)
            else
                dest[key] = value
            end
        end
    end
    return dest
end
```
It can replace constructs like these:
```lua
magazine = table.merge_recursive(
    table.merge_recursive(
        table.merge_recursive(
            magazine_autopistol,
            magazine_autogun_double
        ),
    magazine_autopistol_double),
magazine_autogun)
```
With this:
```lua
magazine = table.merge_recursive_n(nil, magazine_autopistol, magazine_autogun_double, magazine_autopistol_double, magazine_autogun)
```

# Easier quaternion <> vector transformation
```lua
quaternion.to_vector = function(quaternion)
    local x, y, z = quaternion.to_euler_angles_xyz(quaternion)
    return vector3(x, y, z)
end
quaternion.from_vector = function(vector)
    return quaternion.from_euler_angles_xyz(vector[1], vector[2], vector[3])
end
```

# Master items modifications and loading listener
In case you want to modify the master items in the game as soon as they are loaded there is a listener one can subscribe to for a callback.
```lua
local MasterItems = mod:original_require("scripts/backend/master_items")

if not mod.master_item_listener then
    mod.master_item_listener = MasterItems.add_listener(function()
        mod:echo("master items loaded")
        -- do stuff
    end)
end
```

# Small extension for the localization manager to check if a particular key is localized.
```lua
local managers = Managers

mod:hook_require("scripts/managers/localization/localization_manager", function(instance)
    instance.has_localization = function(self, key)
        local raw_str = self:_lookup(key)
        if not raw_str then
            return false
        end
        return true
    end
end)

HasLocalization = function(key)
    return managers.localization:has_localization(key)
end
```
----
# Loading packages

The game bundles its assets into packages that must be loaded before their resources can be used. For example, if your mod tries to use a texture when the corresponding package is not loaded, the texture is instead rendered as a solid white rectangle. You need to figure out which package(s) contain the textures you're using and load them.

Packages can be listed in the optional [`packages` array in the mod's `.mod` file](creating-mods.md). DMF loads declared packages when the mod is initialized and releases them when the mod is unloaded.

The [views list within the game's source code](https://github.com/Aussiemon/Darktide-Source-Code/blob/master/scripts/ui/views/views.lua) indicates which packages are loaded by which views, which can help you figure out which package you need. For example, if you're using the loadout icons, those are in `packages/ui/views/inventory_background_view/inventory_background_view`

Declaration and manual loading are independent; a mod can use either or both. In most cases, it should be fine to simply load all needed packages straight away with `Managers.package:load("path/to/package", mod.name, nil, true)` and not bother with unloading them. The game will not actually re-load a package that is already loaded, so multiple mods loading the same package at the same time is not an issue. You should probably ensure your mod loads all the packages it needs by testing it with no other mods installed - if one of the other mods you have installed is loading the relevant package, you may not realize that your mod isn't loading that package itself.

Although unloading the package when your mod isn't using it could benefit performance, it's also likely to be more hassle than it's worth. For example, if your mod uses a package during missions that the base game uses in the hub, then there will almost never be a time when the package is unloaded, so there's no practical benefit in adding unload functionality to your mod.

Here's the `Managers.package:load` function if you want to dive deeper into it: [source](https://github.com/Aussiemon/Darktide-Source-Code/blob/6a065543d8cce32f5a32430068ecac49501f498f/scripts/foundation/managers/package/package_manager.lua#L93)
