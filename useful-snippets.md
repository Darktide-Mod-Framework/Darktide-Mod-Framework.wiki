# Snippets from Fracticality
## Recreate the HUD 
The UI definitions are just data that is used to construct widgets, so you need the UI to re-construct those widgets from the changed data.
```lua
local function recreate_hud()
    local ui_manager = Managers.ui
    if ui_manager then
        local hud = ui_manager._hud
        if hud then
            local player_manager = Managers.player
            local player = player_manager:local_player(1)
            local peer_id = player:peer_id()
            local local_player_id = player:local_player_id()
            local elements = hud._element_definitions
            local visibility_groups = hud._visibility_groups

            ui_manager:destroy_player_hud()
            ui_manager:create_player_hud(peer_id, local_player_id, elements, visibility_groups)
        end
    end
end

mod:command("recreateUI", "", function()
    recreate_hud()
end)
```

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