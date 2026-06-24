# Widgets

Darktide Mod Framework provides a mod options menu as a centralized way of managing mod settings.

Values are stored using the [Settings](settings.md) module and can be read/written using [`DMFMod:get`](settings.md#DMFModget) and [`DMFMod:set`](settings.md#DMFModset).
Settings managed by a widget *must* have a valid value for the widget.

Widgets are defined inside the `options` property of the `mod_data` table.
+ `widgets` - options widgets definition
+ `collapsed_widgets` - list of `setting_id`s of widgets that should be collapsed by default (used only when mod is initialized for the first time).

All widgets (except `group`) have the `setting_id` and `default_value` fields.

When the widgets are created, all widgets with an unset setting will be initialized to `default_value`.
This happens _before_ the mod is loaded.

<!--========================================================================-->
## Starting Point

Define `options` and `widgets`.

```lua
--[[ _data.lua ]]
return {
  name = "",
      . . .
  options = {
    widgets = {

      {
        --[[ Widget Settings ]]
      },

    }
  }
}
```

Then fill in the widget settings. All widgets will use the following data options unless stated otherwise.

```lua
{
  setting_id    = "setting_id",
  type          = "group/checkbox/dropdown/keybind/numeric",
  title         = "title_localization_id",
  tooltip       = "tooltip_localization_id",
  default_value = --[[value]],  -- all except for 'group'
  sub_widgets   = { --[[...]] } -- 'group', 'checkbox', 'dropdown'
}
```

**Options**

+ `setting_id` _[string]_ Identifier for the setting that the currently selected value will be saved to. If `title` and `tooltip` are not specified, the localization_id values will come from `setting_id` and `setting_id .. "_description"`, respectively. 
+ `type` _[string]_ Determines how the user chooses values in the Mod Options menu. For example, `checkbox` allows the user to toggle between "On" and "Off".
+ `title` _[string]_ Optional. Localization id of the widget's title.
+ `tooltip` _[string]_ Optional. Localization id of the widget's tooltip. Tooltips appear when the user hovers over the widget.
+ `require_restart` _[boolean?]_ Optional. Whether the user should be forced to restart after changing the setting. It should only be used in cases where handling the change is otherwise impossible.
+ `default_value` _[boolean | number | string]_ If setting with `setting_id` wasn't set before, it will be set to this value. (Exception: widgets of type 'group' do not require `default_value`)
+ `sub_widgets` _[table]_ Child widgets of current widget. ~~They can be hidden by either collapsing parent widget or by meeting some condition in parent widget.~~

> Because `setting_id` is already used to localize the title and tooltip, it is advised to not specify `title` and `tooltip`; specifying these options only adds visual clutter. These options will be skipped in the following examples.

!> **Hiding child widgets is not yet implemented in DMF. Any mentions of this on this page are holdovers from VMF. Contributions welcome!**

<!--========================================================================-->
## Widget types
### Group
+ Setting type: _N/A_

Widget that groups other widgets.

```lua
{
  setting_id  = "setting_id",
  type        = "group",
  sub_widgets = { --[[...]] }
}
```

**Options**

There are no options because this widget type doesn't do anything with its setting. However, it still requires a `setting_id` for identification. Other widgets are grouped by being placed in the `sub_widgets` table, making them children of the group widget.

~~Child widgets can be hidden only by widget collapsing.~~


<!--========================================================================-->
### Checkbox
+ Setting type: _[boolean]_

Simple togglable widget with two states (on/off).

```lua
{
  setting_id    = "setting_id",
  type          = "checkbox",
  default_value = true,
  sub_widgets   = { --[[...]] } -- optional
}
```

**Options**

~~Child widgets will be hidden when widget's setting is set to `false`.~~


<!--========================================================================-->
### Dropdown
+ Setting type: _[boolean | number | string]_

Widget that allows to have 2 and more options to be picked from.

```lua
{
  setting_id    = "setting_id",
  type          = "dropdown",
  default_value = --[[value]],
  options = {
    {text = "option_one_localization_id",   value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_two_localization_id",   value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_three_localization_id", value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_four_localization_id",  value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_five_localization_id",  value = --[[value]], show_widgets = { --[[...]] }}
  },
  sub_widgets = { --[[...]] } -- optional
}
```

**Options**

+ `options` _[table]_ List of selectable options.
  + `text` _[string]_ Option's localization_id.
  + `value` Widget's setting will be set to this value, when this option is picked.
  + `require_restart` _[boolean?]_ Optional. Whether the user should be forced to restart after changing the setting. It should only be used in cases where handling the change is otherwise impossible.
  + `show_widgets` _[table?]_ Table with indices of sub_widgets that will become visible, when this option is picked. If not specified, all sub_widgets will be hidden.


<!--========================================================================-->
### Keybind
+ Setting type: _[table]_ (keybind data)

Allow the user to bind keys to actions.

!> **Do not ship a mod with pre-binded keybinds unless it's absolutely necessary.** You should let users define their own keybinds. Set the `default_value` to be an empty table.

!> **There are no checks for duplicated keybinds.**


```lua
{
  setting_id      = "setting_id",
  type            = "keybind",
  default_value   = { --[[...]] },
  keybind_global  = true,       -- optional
  keybind_trigger = "pressed/held",
  keybind_type    = "function_call/view_toggle/mod_toggle",
  function_name   = "whatever",   -- required, if (keybind_type == "function_call")
  view_name       = "whatever"    -- required, if (keybind_type == "view_toggle")
  transition_data = { --[[...]] } -- required, if (keybind_type == "view_toggle")
}
```

Widget's setting must be a `table` with 0-4 elements. 0 elements means the keybind is not specified. Specified keybind has to have at least `[1]` element. Elements `[2]`, `[3]` and `[4]` are optional. All 4 elements should have a `string` type.

**Options**

+ `keybind_global` _[boolean?]_ If `true`, keybind will be triggered even when pressed in some menu / loading screen etc.
+ `keybind_trigger` _[string]_ when specified keybind's action is triggered.
  + `pressed` Keybind is pressed.
  + `held` 2 times: when keybind is pressed and when it's released.
+ `keybind_type` _[string]_ specifies keybind's action.
  + `function_call` Calls function, specified as mod.`function_name`. If `keybind_trigger` is `held`, calls it 2 times and passes `true` as the first parameter on the first call.
  + `view_toggle` Opens / closes custom view with `view_name` name.
  + `mod_toggle` Toggles mod's state (enables / disables it).
+ `function_name` _[string]_ Mod's function name to be called (`keybind_type` is `"function_call"`).
+ `view_name` _[string]_ Custom view's name to be toggled (`keybind_type` is `"view_toggle"`).
+ `transition_data` _[table]_ Transition data used for view toggling (`keybind_type` is `"view_toggle"`).
  + `open_view_transition_name` _[string?]_ Transition name which is used to open view. Only transitions registered for this view can be used.
  + `close_view_transition_name` _[string?]_ Transition name which is used to close view.
  + `open_view_transition_params` _[any?]_ Parameter to be passed to open view transition and to 'on_enter' view method.
  + `open_view_transition_params` _[any?]_ Parameter to be passed to close view transition and to 'on_exit' view method.
  + `transition_fade` _[boolean?]_ If screen should be faded to black for a moment when opening view and when closing it.


<!--========================================================================-->
### Numeric
+ Setting type: _[number]_

Allow the user to select a number in a valid range.

Widget that allows user to set number value within certain range via widget's slider or manually.

```lua
{
  setting_id      = "setting_id",
  type            = "numeric",
  default_value   = 0,
  range           = {-100, 100},
  unit_text       = "unit_text_localization_id", -- optional
  decimals_number = 2                            -- optional
}
```

**Options**

+ `range` _[table]_ Defines minimum and maximum number's value. Must contain 2 elements of `number` type, such that `range[1] < range[2]`
+ `unit_text` _[string?]_ The `localization_id` of text which will be appended to the numeric value. It will be visible only in mod options and will not be appended to actual setting's value.
+ `decimals_number` _[any]_ Allowed number of decimal digits for widget's setting's value.


<!--========================================================================-->
### Text Input
+ Setting type: _[text_input]_

Widget that allows user to enter text, triggering a simulated keybind when the text box loses focus.

```lua
{
  setting_id      = "setting_id",
  type            = "text_input",
  default_value   = { "" }, -- required, must be a table that contains a string
  keybind_trigger = "pressed",
  keybind_type    = "function_call",
  function_name   = "whatever",   -- required
}
```

**Options**

+ `function_call` Calls function, specified as mod.`function_name`. If `keybind_trigger` is `held`, calls it 2 times and passes `true` as the first parameter on the first call.
+ `function_name` _[string]_ Mod's function name to be called (`keybind_type` is `"function_call"`).


<!--========================================================================-->
## Example

```lua
-- FILE: ./scripts/mods/my_mod/my_mod_data.lua
return {
  --[[ other mod data ]]
  options = {
    widgets = {
      {
        setting_id    = "foobar",
        type          = "checkbox",
        default_value = false,
      },
    },
  },
}
```