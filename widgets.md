# Widgets

Darktide Mod Framework provides a mod options menu as a centralized way of managing mod settings.

Values are stored using the [Settings](settings.md) module and can be read/written using [`DMFMod:get`](settings.md#DMFModget) and [`DMFMod:set`](settings.md#DMFModset).
Settings managed by a widget *must* have a valid value for the widget.

Widgets are defined inside the `options` property of the `mod_data` table.
+ `widgets` - options widgets definition

All widgets have a `setting_id`. Widgets that store a setting also have a `default_value`; `group` and `button` do not.

When widgets that store settings are created, every unset setting will be initialized to `default_value`.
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
  type          = "group/button/checkbox/dropdown/keybind/numeric/text/color",
  title         = "title_localization_id",
  tooltip       = "tooltip_localization_id",
  default_value = --[[value]],  -- all except for 'group' and 'button'
  sub_widgets   = { --[[...]] } -- 'group', 'checkbox', 'dropdown'; required for 'group'
}
```

**Options**

+ `setting_id` _[string]_ Identifier for the widget and, for widgets that store values, the setting where the selected value is saved. If `title` and `tooltip` are not specified, the localization_id values will come from `setting_id` and `setting_id .. "_description"`, respectively.
+ `type` _[string]_ Determines how the user chooses values in the Mod Options menu. For example, `checkbox` allows the user to toggle between "On" and "Off".
+ `title` _[string]_ Optional. Localization id of the widget's title.
+ `tooltip` _[string]_ Optional. Localization id of the widget's tooltip. Tooltips appear when the user hovers over the widget.
+ `require_restart` _[boolean?]_ Optional. Whether the user should be forced to restart after changing the setting. It should only be used in cases where handling the change is otherwise impossible.
+ `default_value` _[any]_ If setting with `setting_id` wasn't set before, it will be set to this value. Widgets of type `group` and `button` do not use `default_value`.
+ `sub_widgets` _[table?]_ Supported by `group`, `checkbox`, and `dropdown` widgets. A `group` must contain at least one child widget; the field is optional for `checkbox` and `dropdown`. A `checkbox` or `dropdown` can control which child widgets are visible, as described for each widget type below.

In the Mod Options menu, eligible top-level widgets with `sub_widgets` automatically become tab navigation anchors when they contain at least one focusable descendant. Tabs affect navigation only and do not change the widget hierarchy.

> Because `setting_id` is already used to localize the title and tooltip, it is advised to not specify `title` and `tooltip`; specifying these options only adds visual clutter. These options will be skipped in the following examples.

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

<!--========================================================================-->
### Button
+ Setting type: _N/A_

Displays a button that calls a mod function. Button widgets do not store a setting and do not use `default_value` or `require_restart`.

```lua
{
  setting_id           = "run_action",
  type                 = "button",
  button_text          = "run_action_button_text",
  button_trigger       = "pressed", -- optional
  button_hold_duration = 1,         -- optional
  function_name        = "run_action"
}
```

```lua
function mod.run_action()
  -- Perform the action.
end
```

**Options**

+ `button_text` _[string]_ Localization id of the text displayed inside the button. When localization is disabled, this is used as literal text.
+ `button_trigger` _[string?]_ Defines how the button is triggered. Defaults to `pressed`.
  + `pressed` Calls the function when the button is pressed.
  + `held` Calls the function after the button has been held for `button_hold_duration` seconds.
+ `button_hold_duration` _[number?]_ Positive hold duration in seconds for a `held` button. Defaults to `1`.
+ `function_name` _[string]_ Name of the mod function to call. The function receives no arguments.

The required `setting_id` identifies and localizes the widget, but no value is saved under that id.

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

Child widgets will be hidden when widget's setting is set to `false`.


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
    {
      text         = "option_one_localization_id",
      value        = --[[value]],
      show_widgets = { --[[...]] },
      icon         = "content/ui/materials/example_icon", -- optional
      icon_style   = { size = {32, 32} }                  -- optional
    },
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
  + `show_widgets` _[table?]_ Table with indices of sub_widgets that will become visible when this option is picked. If no option defines `show_widgets`, all sub_widgets remain visible for every option. Once any option defines `show_widgets`, options without it or with an empty table hide all sub_widgets.
  + `icon` _[string | userdata?]_ Optional texture resource displayed beside the option text and the selected value. Both game texture paths and loaded texture userdata are supported.
  + `icon_style` _[table?]_ Optional overrides for the native icon style. Icons use a `32` by `32` slot by default. Common overrides include `size`, `color`, and `offset`; `offset` is applied relative to the default position.

!> **Dropdown icons do not load their texture packages.** If an icon uses a texture from a package that is not already loaded, declare it in the [`.mod` file's `packages` array](creating-mods.md) or [load it manually](useful-snippets.md#loading-packages) before the icon is displayed.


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
  decimals_number = 2,                           -- optional
  step_size_value = 0.25                         -- optional
}
```

**Options**

+ `range` _[table]_ Defines minimum and maximum number's value. Must contain 2 elements of `number` type, such that `range[1] < range[2]`
+ `unit_text` _[string?]_ The `localization_id` of text which will be appended to the numeric value. It will be visible only in mod options and will not be appended to actual setting's value.
+ `decimals_number` _[number]_ Allowed number of decimal digits for widget's setting's value. Must be a non-negative integer.
+ `step_size_value` _[number?]_ Defines the positive increment used by the slider. Steps are anchored to `range[1]`. If omitted, it defaults to `10 ^ -decimals_number`.


<!--========================================================================-->
### Text
+ Setting type: _[string]_

Allow the user to type in a freeform string.

```lua
{
  setting_id      = "setting_id",
  type            = "text",
  default_value   = "Hello, World",
  max_length      = 15,             -- optional
  validate        = function(value) -- optional
      return true                   -- optional
  end                               -- optional
}
```

**Options**

+ `max_length` _[number?]_ Defines the maximum number of characters allowed in the value.
+ `validate` _[function?]_ Defines a custom function which can restrict what values are considered valid for this setting. It takes a _[string]_ input and returns true if the input should be considered valid, or false/nil otherwise. If both `max_length` and `validate` are defined, then values will have to pass both checks.
+ `placeholder_text` _[string?]_ Defines the placeholder shown while the value is empty. It is localized when localization is enabled for the widget.
+ `show_length_limit` _[boolean?]_ Defines whether the current and maximum character counts are displayed when `max_length` is set. Defaults to `true`.


<!--========================================================================-->
### Text Input
+ Setting type: _[string]_

Widget that allows user to enter text, triggering a simulated keybind when the text box loses focus.

!> **Deprecated.** The `text_input` widget has known implementation issues. It also lacks features and bug fixes available to [`text`](#text). It is retained only for compatibility with existing mods and may be removed without notice in a future release. New code should use `text`.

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

!> **Use `on_setting_changed` instead.** The `function_call` callback unnecessarily duplicates [`mod.on_setting_changed`](events.md#on_setting_changed) and should not be used. Move the callback logic to `mod.on_setting_changed` and filter by `setting_id`.

+ `function_name` _[string]_ Mod's function name to be called (`keybind_type` is `"function_call"`).


<!--========================================================================-->
### Color
+ Setting type: _[table]_ (ARGB color)

Allow the user to select a color. The saved value is an array-like table containing four channel values in ARGB order.

```lua
{
  setting_id    = "setting_id",
  type          = "color",
  default_value = {255, 255, 255, 255},
  has_alpha     = false -- optional
}
```

**Options**

+ `has_alpha` _[boolean?]_ Defines whether the widget exposes the alpha channel. Defaults to `false`. Editing a color without alpha through the widget sets its alpha value to `255`; merely loading or assigning the setting does not rewrite an existing alpha value.

Each channel must be an integer from `0` to `255`. `default_value` and [`DMFMod:set`](settings.md#DMFModset) also accept a `Vector4` userdata, including values returned by game `Color` functions. Vector values are converted before storage, and [`DMFMod:get`](settings.md#DMFModget) always returns an array-like `{A, R, G, B}` table.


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
