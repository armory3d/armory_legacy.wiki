# Logic Nodes Reference: *Misc* nodes
*This reference was generated automatically. Please do not edit the page directly, instead change the docstrings of the nodes in their [Python files](https://github.com/armory3d/armory/tree/main/blender/arm/logicnode) or the [generator script](https://github.com/armory3d/armory_tools/blob/main/mkdocs/make_node_reference.py) and [open a pull request](https://github.com/armory3d/armory/wiki/contribute#creating-a-pull-request). Thank you for contributing!*

*This reference was built for **Armory 2023.11**.*

---
## Node Categories
- **Basic**
  - [Logic](https://github.com/armory3d/armory/wiki/reference_basic#logic)
  - [Event](https://github.com/armory3d/armory/wiki/reference_basic#event)
  - [Input](https://github.com/armory3d/armory/wiki/reference_basic#input)
  - [Native](https://github.com/armory3d/armory/wiki/reference_basic#native)
- **Data**
  - [Camera](https://github.com/armory3d/armory/wiki/reference_data#camera)
  - [Material](https://github.com/armory3d/armory/wiki/reference_data#material)
  - [Light](https://github.com/armory3d/armory/wiki/reference_data#light)
  - [Object](https://github.com/armory3d/armory/wiki/reference_data#object)
  - [Scene](https://github.com/armory3d/armory/wiki/reference_data#scene)
  - [Trait](https://github.com/armory3d/armory/wiki/reference_data#trait)
  - [Network](https://github.com/armory3d/armory/wiki/reference_data#network)
- **Motion**
  - [Animation](https://github.com/armory3d/armory/wiki/reference_motion#animation)
  - [Navmesh](https://github.com/armory3d/armory/wiki/reference_motion#navmesh)
  - [Transform](https://github.com/armory3d/armory/wiki/reference_motion#transform)
  - [Physics](https://github.com/armory3d/armory/wiki/reference_motion#physics)
- **Values**
  - [Array](https://github.com/armory3d/armory/wiki/reference_values#array)
  - [Map](https://github.com/armory3d/armory/wiki/reference_values#map)
  - [Math](https://github.com/armory3d/armory/wiki/reference_values#math)
  - [Random](https://github.com/armory3d/armory/wiki/reference_values#random)
  - [String](https://github.com/armory3d/armory/wiki/reference_values#string)
  - [Variable](https://github.com/armory3d/armory/wiki/reference_values#variable)
- **Graphics**
  - [Draw](https://github.com/armory3d/armory/wiki/reference_graphics#draw)
  - [Canvas](https://github.com/armory3d/armory/wiki/reference_graphics#canvas)
  - [Postprocess](https://github.com/armory3d/armory/wiki/reference_graphics#postprocess)
  - [Renderpath](https://github.com/armory3d/armory/wiki/reference_graphics#renderpath)
- **Sound**
  - [Sound](https://github.com/armory3d/armory/wiki/reference_sound#sound)
- ***Misc***
  - [Miscellaneous](https://github.com/armory3d/armory/wiki/reference_misc#miscellaneous)
  - [Layout](https://github.com/armory3d/armory/wiki/reference_misc#layout)

## Miscellaneous
### Boolean to Int
Returns an int depending on the respective boolean state.


![Boolean to Int node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNIntFromBooleanNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_boolean_to_int.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/IntFromBooleanNode.hx)

### Boolean to Vector
Returns a vector depending on the respective boolean state.


![Boolean to Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNVectorFromBooleanNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_boolean_to_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorFromBooleanNode.hx)

### Call Node Group
Calls the given group of nodes.


![Call Node Group node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNCallGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_call_group.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CallGroupNode.hx)

### Default if Null
Returns the connected value only if it is not `null`, otherwise the `default` value is returned.


![Default if Null node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNDefaultIfNullNode.jpg)

**Inputs:**

- `Value`: the one that will be eventually null
- `Default`: will be returned in case the primary value is null

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_default_if_null.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DefaultIfNullNode.hx)

### Get Application Time
Returns the application execution time and the delta time.


![Get Application Time node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNTimeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_get_application_time.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TimeNode.hx)

### Get Debug Console Settings
Returns the debug console settings.


![Get Debug Console Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNGetDebugConsoleSettings.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_get_debug_console_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetDebugConsoleSettings.hx)

### Get Display Resolution
Returns the current display resolution.

**See also:**

- *[`Get Window Resolution`](#get-window-resolution)*


![Get Display Resolution node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNDisplayInfoNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_get_display_resolution.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DisplayInfoNode.hx)

### Get Frames Per Second
Get the frames per second count.


![Get Frames Per Second node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNGetFPSNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_get_fps.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetFPSNode.hx)

### Get Window Resolution
Returns the current window resolution.

**See also:**

- *[`Get Display Resolution`](#get-display-resolution)*


![Get Window Resolution node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNWindowInfoNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_get_window_resolution.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/WindowInfoNode.hx)

### Group Input Node
Input for a node group.


![Group Input Node node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNGroupInputsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_group_input.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GroupInputsNode.hx)

### Group Nodes (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Group Input Node`](#group-input-node). 

Sets the connected chain of nodes as a group of nodes.


![Group Nodes (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNGroupOutputNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_group_nodes.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GroupOutputNode.hx)

### Group Output Node
Output for a node group.


![Group Output Node node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNGroupOutputsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_group_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GroupOutputsNode.hx)

### Regular Expression
The first argument is a string with a regular expression pattern, the second one is a string with flags.


![Regular Expression node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNRegularExpressionNode.jpg)

**Inputs:**

- `RegExp Pattern`: regular expression patterns such as
  - `.`: any character
  - `*`: repeat zero-or-more
  - `+`: repeat one-or-more
  - `?`: optional zero-or-one
  - `[A-Z0-9]`: character ranges
  - `[^\r\n\t]`: character not-in-range
  - `(...)`: parenthesis to match groups of characters
  - `^`: beginning of the string (beginning of a line in multiline matching mode)
  - `$`: end of the string (end of a line in multiline matching mode)
  - `|`: "OR" statement.
- `RegExp Flags`: possible flags are the following
  - `i`: case insensitive matching
  - `g`: global replace or split, see below
  - `m`: multiline matching, ^ and $ represent the beginning and end of a line
  - `s`: the dot . will also match newlines (not supported by C# and JavaScript versions before ES2018)
  - `u`: use UTF-8 matching (Neko and C++ targets only)
- `String`: String to match, split or replace
- `Replace`: String to use when replace

**Outputs:**

- `Match`: boolean result comparing the regular expression pattern with the string
- `Matched`: array containing list of matched patterns
- `Split`: array string of string splits using the pattern
- `Replace`: new string with the pattern replaced

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_regular_expression.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RegularExpressionNode.hx)

### Set Debug Console Settings
Sets the debug console settings.


![Set Debug Console Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNSetDebugConsoleSettings.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_set_debug_console_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetDebugConsoleSettings.hx)

### Set Time Scale
Sets the global time scale.


![Set Time Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNSetTimeScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_set_time_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetTimeScaleNode.hx)

### Sleep
Waits a specified amount of seconds until passing through the incoming signal.


![Sleep node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNSleepNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_sleep.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SleepNode.hx)

### Timer
Runs a timer with a specified amount of repetitions.


![Timer node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/miscellaneous/LNTimerNode.jpg)

**Inputs:**

- `Start`: Start the timer or continue if paused. In both cases, the values of `Duration` and `Repeat` are (re-)evaluated.
- `Pause`: Pause the timer.
- `Stop`: Stop and reset the timer. This does not activate any outputs.
- `Duration`: The time in seconds that the timer runs.
- `Repeat`: The number of times the timer will repeat, or 0 for infinite repetition.

**Outputs:**

- `Out`: Activated after each repetition.
- `Done`: Activated after the last repetition (never activated if `Repeat` is 0).
- `Running`: Whether the timer is currently running.
- `Time Passed`: The time in seconds that has passed since the current repetition started, excluding pauses.
- `Time Left`: The time left in seconds until the timer is done or the next repetition starts.
- `Progress`: Percentage of the timer's progress of the current repetition (`Time Passed/Duration`).
- `Repetitions`: The index of the current repetition, starting at 0.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/miscellaneous/LN_timer.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TimerNode.hx)

## Layout
### Frame
### Reroute
