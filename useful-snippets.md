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
```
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


***
**Sample Custom View** [Boilerplate](https://github.com/ronvoluted/darktide-mods/tree/main/CustomViewBoilerplate) from [Seventeen Ducks in a trenchcoat](https://github.com/ronvoluted)
***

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