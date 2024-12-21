# Logic Nodes Reference: *Basic* nodes
*This reference was generated automatically. Please do not edit the page directly, instead change the docstrings of the nodes in their [Python files](https://github.com/armory3d/armory/tree/main/armory/blender/arm/logicnode) or the [generator script](https://github.com/armory3d/armory_tools/blob/main/mkdocs/make_node_reference.py) and [open a pull request](https://github.com/armory3d/armory/wiki/contribute#creating-a-pull-request). Thank you for contributing!*

*This reference was built for **Armory 2023.11**.*

---
## Node Categories
- ***Basic***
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
- **Misc**
  - [Miscellaneous](https://github.com/armory3d/armory/wiki/reference_misc#miscellaneous)
  - [Layout](https://github.com/armory3d/armory/wiki/reference_misc#layout)

## Logic
Logic nodes are used to control execution flow using branching, loops, gates etc.

### Alternate Output
Activates the outputs alternating every time it is active.


![Alternate Output node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNAlternateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_alternate_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/AlternateNode.hx)

### Branch
Activates its `true` or `false` output, according to the state of the plugged-in boolean.


![Branch node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNBranchNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_branch.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/BranchNode.hx)

### Call Function
Calls the given function that was created by the [Function](#function) node.


![Call Function node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNCallFunctionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_call_function.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/CallFunctionNode.hx)

### Case Index
Compare the given `Compare` value with the other inputs for equality and return the index of the first match. This is particularly helpful in combination with the `Select` node.

**See also:**

- *[`Select`](#select)*


![Case Index node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNCaseIndexNode.jpg)

**Inputs:**

- `Compare`: the value to be compared
- `Value`: values for the dynamic comparison

**Outputs:**

- `Index`: the index of the first equal value, or `null` if no equal value was found.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_case_index.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/CaseIndexNode.hx)

### Function
Creates a reusable function that can be called by the [Call Function](#call-function) node.


![Function node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNFunctionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_function.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/FunctionNode.hx)

### Function Output
Sets the return value for the given function.

**See also:**

- *[`Function`](#function)*


![Function Output node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNFunctionOutputNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_function_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/FunctionOutputNode.hx)

### Gate
Logic nodes way to do "if" statements. When activated, it compares if its two inputs are being Equal, Greater Equal, Less Equal, Not Equal, or Between, regardless of variable type, and passes through its active input to the output that matches the result of the comparison.

"And" and "Or" are being used for booleans only, and pass through the input when both booleans are true (And) or at least one (Or).


![Gate node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNGateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_gate.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GateNode.hx)

### Invert Boolean
Inverts the plugged-in boolean. If its input is `true` it outputs `false`.


![Invert Boolean node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNNotNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_invert_boolean.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/NotNode.hx)

### Invert Output
Activates the output if the input is not active.


![Invert Output node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNInverseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_invert_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/InverseNode.hx)

### Is False
Passes through its activation only if the plugged-in boolean equals `false`.

**See also:**

- *[`Is True`](#is-true)*


![Is False node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNIsFalseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_is_false.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/IsFalseNode.hx)

### Is Not Null
Passes through its activation only if the plugged-in value is not `null`.

**See also:**

- *[`Is Null`](#is-null)*


![Is Not Null node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNIsNotNoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/armory/blender/arm/logicnode/logic/LN_is_not_null.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/armory/Sources/armory/logicnode/IsNotNoneNode.hx)

### Is Null
Passes through its activation only if the plugged-in value is `null` (no value).

**See also:**

- *[`Is Not Null`](#is-not-null)*


![Is Null node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNIsNoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_is_null.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/IsNoneNode.hx)

### Is True
Passes through its activation only if the plugged-in boolean equals `true`.

**See also:**

- *[`Is False`](#is-false)*


![Is True node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNIsTrueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_is_true.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/IsTrueNode.hx)

### Loop
Resembles a for-loop (`for (i in from...to)`) that is executed at once when this node is activated.

**See also:**

- *[`While`](#while)*
- *[`Loop Break`](#loop-break)*


![Loop node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNLoopNode.jpg)

**Inputs:**

- `From`: The value to start the loop from (inclusive)
- `To`: The value to end the loop at (exclusive)

**Outputs:**

- `Loop`: Active at every iteration of the loop
- `Index`: The index for the current iteration
- `Done`: Activated once when the looping is done

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_loop.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/LoopNode.hx)

### Loop Break
Terminates the currently executing loop (only one loop is executed at once).

**See also:**

- *[`Loop`](#loop)*
- *[`While`](#while)*


![Loop Break node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNLoopBreakNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_loop_break.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/LoopBreakNode.hx)

### Loop Continue
continues to the next loop.

**See also:**

- *[`Loop`](#loop)*
- *[`While`](#while)*


![Loop Continue node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNLoopContinueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_loop_continue.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/LoopContinueNode.hx)

### Merge
Activates the output when at least one connected input is activated. If multiple inputs are active, the behaviour is specified by the `Execution Mode` option.


![Merge node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNMergeNode.jpg)

**Outputs:**

- `Active Input Index`: [*Available if Execution Mode is set to Once Per Input*] The index of the last input that activated the output, -1 if there was no execution yet on the current frame.

**Options:**

- `Execution Mode`: The node's behaviour if multiple inputs are active on the same frame.
  - `Once Per Input`: If multiple inputs are active on one frame, activate the output for each active input individually (simple forwarding).
  - `Once Per Frame`: If multiple inputs are active on one frame, trigger the output only once.
- `New`: Add a new input socket.
- `X Button`: Remove the lowermost input socket.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_merge.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergeNode.hx)

### Null
A `null` value that can be used in comparisons and conditions.


![Null node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNNoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_null.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/NoneNode.hx)

### Once Per Frame
Activates the output only once per frame if receives one or more inputs in that frame If there is no input, there will be no output


![Once Per Frame node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNOncePerFrameNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_once_per_frame.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OncePerFrameNode.hx)

### Output Sequence
Activates the outputs one by one sequentially and repeatedly.


![Output Sequence node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNSequenceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_output_sequence.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SequenceNode.hx)

### Output to Boolean
Converts a signal to a boolean value. If the input signal is active, the boolean is `true`; if not, the boolean is `false`.


![Output to Boolean node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNToBoolNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_output_to_boolean.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ToBoolNode.hx)

### Pulse
Sends a signal repeatedly between the given time interval until you stop it.


![Pulse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNPulseNode.jpg)

**Inputs:**

- `Start`: Starts to send the signals
- `Stop`: Stops to send the signals
- `Interval`: The interval between the signals

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_pulse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/PulseNode.hx)

### Select
Selects one of multiple values (of arbitrary types) based on some input state. The exact behaviour of this node is specified by the `Execution Mode` option (see below).


![Select node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNSelectNode.jpg)

**Outputs:**

- `Out`: [*Available if Execution Mode is set to From Input*] Activated after the node was executed.
- `Value`: The last selected value. This value is not reset until the next execution of this node.

**Options:**

- `Execution Mode`: Specifies the condition that determines what value to choose.
  - `From Index`: Select the value at the given index. If there is no value at that index, the value plugged in to the `Default` input is used instead (`null` if unconnected).
  - `From Input`: This mode uses input pairs of one action socket and one value socket. Depending on which action socket is activated, the associated value socket (the value with the same index as the activated action input) is forwarded to the `Value` output.
- `New`: Add a new value to the list of values.
- `X Button`: Remove the value with the highest index.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_select.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SelectNode.hx)

### Switch Output
Activates the outputs depending of the value. If the "value" is equal to "case 1", the output "case 1" will be activated.


![Switch Output node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNSwitchNode.jpg)

**Outputs:**

- `Default`: Activated if the input value does not match any case.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_switch_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SwitchNode.hx)

### Value Changed
Upon activation through the `In` input, this node checks whether the given value is different than the value from the last execution of this node.


![Value Changed node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNValueChangedNode.jpg)

**Outputs:**

- `Changed`: Activates if the value has changed compared to the last time the node was executed or if the node is executed for the first time and there is no value for comparison yet.
- `Unchanged`: Activates if the value is the same as it was when the node was executed the last time.
- `Is Initial`: Activates if the value is equal to the value at the first time the node was executed or if the node is executed for the first time. This output works independently of the `Changed` or `Unchanged` outputs.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_value_changed.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ValueChangedNode.hx)

### Wait for All Inputs
Activate the output when all inputs have been activated at least once since the node's initialization. Use This node for parallel flows. Inputs don't need to be active at the same point in time.


![Wait for All Inputs node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNWaitForNode.jpg)

**Inputs:**

- `Input[0-n]`: list of inputs to be activated

**Outputs:**

- `Output`: output triggered when all inputs are activated

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_wait_for.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/WaitForNode.hx)

### While True
Loops while the condition is `true`.

**See also:**

- *[`Loop`](#loop)*
- *[`Loop Break`](#loop-break)*


![While True node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/logic/LNWhileNode.jpg)

**Inputs:**

- `Condition`: boolean that resembles the result of the condition

**Outputs:**

- `Loop`: Activated on every iteration step
- `Done`: Activated when the loop is done executing

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/logic/LN_while_true.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/WhileNode.hx)

## Event
### On Application State
Listens to different application state changes.


![On Application State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnApplicationStateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_application_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnApplicationStateNode.hx)

### On Event
Activates the output when the given event is received.

**See also:**

- *[`Send Event to Object`](#send-event-to-object)*
- *[`Send Global Event`](#send-global-event)*


![On Event node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnEventNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_event.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnEventNode.hx)

### On Init
Activates the output on the first frame of execution of the logic tree.


![On Init node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnInitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_init.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnInitNode.hx)

### On Remove
Activates the output when logic tree is removed


![On Remove node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnRemoveNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_remove.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnRemoveNode.hx)

### On Render2D
Registers a 2D rendering callback to activate its output on each frame after the frame has been drawn and other non-2D render callbacks have been executed.


![On Render2D node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnRender2DNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_render2d.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnRender2DNode.hx)

### On Timer
Activates the output when a given time elapsed (optionally repeating the timer).


![On Timer node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnTimerNode.jpg)

**Inputs:**

- `Duration`: the time in seconds after which to activate the output
- `Repeat`: whether to repeat the timer

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_timer.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnTimerNode.hx)

### On Update
Activates the output on every frame.


![On Update node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNOnUpdateNode.jpg)

**Options:**

- `Update`: (default) activates the output every frame.
- `Late Update`: activates the output after all non-late updates are calculated.
- `Physics Pre-Update`: activates the output before calculating the physics. Only available when using a physics engine.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_on_update.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnUpdateNode.hx)

### Send Event to Object
Sends a event to the given object.

**See also:**

- *[`Send Event`](#send-event)*
- *[`On Event`](#on-event)*


![Send Event to Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNSendEventNode.jpg)

**Inputs:**

- `Event`: the identifier of the event
- `Object`: the receiving object

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_send_event_to_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SendEventNode.hx)

### Send Global Event
Sends the given event to all objects in the scene.

**See also:**

- *[`Send Event to Object`](#send-event-to-object)*
- *[`On Event`](#on-event)*


![Send Global Event node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/event/LNSendGlobalEventNode.jpg)

**Inputs:**

- `Event`: the identifier of the event

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/event/LN_send_global_event.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SendGlobalEventNode.hx)

## Input
### Cursor In Region
Detect cursor in specific region.


![Cursor In Region node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNCursorInRegionNode.jpg)

**Inputs:**

- `Center X/Y`: The position of the center in pixels.
- `Width`: Width of the region in pixels.
- `Height`: Height of the region in pixels.
- `Angle`: Rotation angle in radians. Rotation is clockwise.

**Outputs:**

- `On Enter`: Activated after the cursor enters the region.
- `On Exit`: Activated after the cursor exits the region.
- `Is Inside`: True if inside the region. False otherwise.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_cursor_in_region.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/CursorInRegionNode.hx)

### Gamepad
Activates the output on the given gamepad event.

**See also:**

- *[`Gamepad Coords`](#gamepad-coords)*


![Gamepad node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMergedGamepadNode.jpg)

**Inputs:**

- `Gamepad`: the ID of the gamepad.

**Options:**

- `State`: the state of the gamepad button to listen to.
- `Button`: the gamepad button that should activate the output.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_gamepad.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergedGamepadNode.hx)

### Gamepad Coords
Returns the coordinates of the given gamepad.

**See also:**

- *[`Gamepad`](#gamepad)*


![Gamepad Coords node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGamepadCoordsNode.jpg)

**Inputs:**

- `Gamepad`: the ID of the gamepad.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_gamepad_coords.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GamepadCoordsNode.hx)

### Gamepad Sticks
Activates the output on the given gamepad event.

**See also:**

- *[`Gamepad Coords`](#gamepad-coords)*


![Gamepad Sticks node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGamepadSticksNode.jpg)

**Inputs:**

- `Gamepad`: the ID of the gamepad.

**Options:**

- `state`: the state of the gamepad stick to listen to.
- `stick`: the gamepad stick that should activate the output.
- `axis`: the gamepad stick axis value

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_gamepad_sticks.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GamepadSticksNode.hx)

### Get Cursor Location
Returns the mouse cursor location in screen coordinates (pixels).


![Get Cursor Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetCursorLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_cursor_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetCursorLocationNode.hx)

### Get Cursor State
Returns the state of the mouse cursor.

**See also:**

- *[`Set Cursor State`](#set-cursor-state)*


![Get Cursor State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetCursorStateNode.jpg)

**Outputs:**

- `Is Hidden Locked`: `true` if the mouse cursor is both hidden and locked.
- `Is Hidden`: `true` if the mouse cursor is hidden.
- `Is Locked`: `true` if the mouse cursor is locked.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_cursor_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetCursorStateNode.hx)

### Get Gamepad Started
.


![Get Gamepad Started node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetGamepadStartedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_gamepad_started.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetGamepadStartedNode.hx)

### Get Input Map Key
Get key data if it exists in the input map.


![Get Input Map Key node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetInputMapKeyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_input_map_key.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetInputMapKeyNode.hx)

### Get Keyboard Started
.


![Get Keyboard Started node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetKeyboardStartedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_keyboard_started.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetKeyboardStartedNode.hx)

### Get Mouse Lock (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Get Cursor State`](#get-cursor-state). 

Deprecated. It is recommended to use the 'Get Cursor State' node instead.


![Get Mouse Lock (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetMouseLockNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_get_mouse_lock.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetMouseLockNode.hx)

### Get Mouse Movement
Get the movement coordinates of the mouse and the mouse wheel delta. The multiplied output variants default to -1 to invert the values.


![Get Mouse Movement node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetMouseMovementNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_mouse_movement.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetMouseMovementNode.hx)

### Get Mouse Started
.


![Get Mouse Started node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetMouseStartedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_mouse_started.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetMouseStartedNode.hx)

### Get Mouse Visible (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Get Cursor State`](#get-cursor-state). 

Deprecated. It is recommended to use the 'Get Cursor State' node instead.


![Get Mouse Visible (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetMouseVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_get_mouse_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetMouseVisibleNode.hx)

### Get Touch Location
Returns the location of the last touch event in screen coordinates (pixels).


![Get Touch Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetTouchLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_touch_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetTouchLocationNode.hx)

### Get Touch Movement
Returns the movement values of the current touch event.


![Get Touch Movement node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNGetTouchMovementNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_get_touch_movement.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetTouchMovementNode.hx)

### Keyboard
Activates the output on the given keyboard button event.


![Keyboard node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMergedKeyboardNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_keyboard.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergedKeyboardNode.hx)

### Mouse
Activates the output on the given mouse event.


![Mouse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMergedMouseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_mouse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergedMouseNode.hx)

### Mouse Coords (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Get Cursor Location`](#get-cursor-location). 

Deprecated. It is recommended to use 'Get Cursor Location' node and the 'Get Mouse Movement' node instead.


![Mouse Coords (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMouseCoordsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_mouse_coords.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MouseCoordsNode.hx)

### On Gamepad (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Gamepad`](#gamepad). 

Deprecated. It is recommended to use the 'Gamepad' node instead.


![On Gamepad (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnGamepadNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_on_gamepad.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnGamepadNode.hx)

### On Input Map
Send a signal if any input map key is started or released.


![On Input Map node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnInputMapNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_on_input_map.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnInputMapNode.hx)

### On Keyboard (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Keyboard`](#keyboard). 

Deprecated. It is recommended to use the 'Keyboard' node instead.


![On Keyboard (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnKeyboardNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_on_keyboard.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnKeyboardNode.hx)

### On Mouse (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Mouse`](#mouse). 

Deprecated. It is recommended to use the 'Mouse' node instead.


![On Mouse (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnMouseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_on_mouse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnMouseNode.hx)

### On Surface (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Surface`](#surface). 

Deprecated. Is recommended to use the 'Surface' node instead.


![On Surface (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnSurfaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_on_surface.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnSurfaceNode.hx)

### On Swipe
Activates the output on the given swipe event.


![On Swipe node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnSwipeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_on_swipe.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnSwipeNode.hx)

### On Tap Screen
Activates the output on tap screen event.

![On Tap Screen node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnTapScreen.jpg)

**Inputs:**

- `Duration`: touching time
- `Interval`: interval between taps
- `Repeat`: repetitions amount to validate

**Outputs:**

- `Done`: the sequence success
- `Fail`: the the sequence failure
- `Tap Number`: number of the last tap
- `Coords`: the coordinates of the last tap

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_on_tap_screen.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnTapScreen.hx)

### On Virtual Button (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Virtual Button`](#virtual-button). 

Deprecated. Is recommended to use 'Virtual Button' node instead.


![On Virtual Button (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNOnVirtualButtonNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_on_virtual_button.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/OnVirtualButtonNode.hx)

### Remove Input Map Key
Remove input map key.


![Remove Input Map Key node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNRemoveInputMapKeyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_remove_input_map_key.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/RemoveInputMapKeyNode.hx)

### Sensor Coords
TO DO.


![Sensor Coords node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNSensorCoordsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_sensor_coords.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SensorCoordsNode.hx)

### Set Cursor State
Sets the state of the mouse cursor.

**See also:**

- *[`Get Cursor State`](#get-cursor-state)*


![Set Cursor State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNSetCursorStateNode.jpg)

**Options:**

- `Hide Locked`: hide and lock or unhide and unlock the mouse cursor.
- `Hide`: hide/unhide the mouse cursor.
- `Lock`: lock/unlock the mouse cursor.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_set_cursor_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SetCursorStateNode.hx)

### Set Input Map Key
Set input map key.


![Set Input Map Key node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNSetInputMapKeyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_set_input_map_key.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SetInputMapKeyNode.hx)

### Set Mouse Lock (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Cursor State`](#set-cursor-state). 

Deprecated. It is recommended to use the 'Set Cursor State' node instead.


![Set Mouse Lock (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNSetMouseLockNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_set_mouse_lock.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SetMouseLockNode.hx)

### Set Mouse Visible (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Cursor State`](#set-cursor-state). 

Deprecated. It is recommended to use the 'Set Cursor State' node instead.


![Set Mouse Visible (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNShowMouseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_set_mouse_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ShowMouseNode.hx)

### Surface Coords (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Get Touch Movement`](#get-touch-movement), [`Get Touch Location`](#get-touch-location). 

Deprecated. Is recommended to use 'Get Touch Location' and 'Get Touch Movement' node instead.


![Surface Coords (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNSurfaceCoordsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/deprecated/LN_surface_coords.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SurfaceCoordsNode.hx)

### Touch
Activates the output on the given touch event.


![Touch node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMergedSurfaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_touch.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergedSurfaceNode.hx)

### Touch In Region
Detect touch in specific region.


![Touch In Region node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNTouchInRegionNode.jpg)

**Inputs:**

- `Center X/Y`: The position of the center in pixels.
- `Width`: Width of the region in pixels.
- `Height`: Height of the region in pixels.
- `Angle`: Rotation angle in radians. Rotation is clockwise.

**Outputs:**

- `On Enter`: Activated after the cursor enters the region.
- `On Exit`: Activated after the cursor exits the region.
- `Is Inside`: True if inside the region. False otherwise.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_touch_in_region.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/TouchInRegionNode.hx)

### Virtual Button
Activates the output on the given virtual button event.


![Virtual Button node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/input/LNMergedVirtualButtonNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/input/LN_virtual_button.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/MergedVirtualButtonNode.hx)

## Native
The Native category contains nodes which interact with the system (Input/Output functionality, etc.) or Haxe.

### Call Haxe Static
Calls the given static Haxe function and optionally passes arguments to it.

**Compatibility info**: prior versions of this node didn't accept arguments and instead implicitly passed the current logic tree object as the first argument. In newer versions you need to pass that argument explicitly if the called function expects it.


![Call Haxe Static node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNCallHaxeStaticNode.jpg)

**Inputs:**

- `Function`: the full module path to the function.

**Outputs:**

- `Result`: the result of the function.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_call_haxe_static.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/CallHaxeStaticNode.hx)

### Clear Console
Clears the system console.


![Clear Console node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNClearConsoleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_clear_console.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ClearConsoleNode.hx)

### Detect Mobile Browser
Determines the mobile browser or not (works only for web browsers).


![Detect Mobile Browser node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNDetectMobileBrowserNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_detect_mobile_browser.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/DetectMobileBrowserNode.hx)

### Expression
Evaluates a Haxe expression and returns its output.


![Expression node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNExpressionNode.jpg)

**Outputs:**

- `Result`: the result of the expression.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_expression.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ExpressionNode.hx)

### Get Date and Time
Returns the values of the current date and time.


![Get Date and Time node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNGetDateTimeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_get_date_time.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetDateTimeNode.hx)

### Get Haxe Property
Returns a property of an Haxe object (via the Reflection API).

**See also:**

- *[`Set Haxe Property`](#set-haxe-property)*


![Get Haxe Property node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNGetHaxePropertyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_get_haxe_property.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetHaxePropertyNode.hx)

### Get System Language
Returns the language of the current system.


![Get System Language node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNGetSystemLanguage.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_get_system_language.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetSystemLanguage.hx)

### Get System Name
Returns the name of the current system.


![Get System Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNGetSystemName.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_get_system_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/GetSystemName.hx)

### Load URL
Load the given URL in a new tab (works only for web browsers).


![Load URL node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNLoadUrlNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_loadUrl.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/LoadUrlNode.hx)

### Print
Print the given value to the console.


![Print node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNPrintNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_print.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/PrintNode.hx)

### Read File
Reads the given file and returns its content.

**See also:**

- *[`Write File`](#write-file)*


![Read File node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNReadFileNode.jpg)

**Inputs:**

- `File`: the asset name of the file as used by Kha.
- `Use cache`: if unchecked, re-read the file from disk every time the node is executed. Otherwise, cache the file after the first read and return the cached content.

**Outputs:**

- `Loaded`: activated after the file has been read. If the file doesn't exist, the output is not activated.
- `Content`: the content of the file.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_read_file.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ReadFileNode.hx)

### Read JSON
Reads the given JSON file and returns its content.

**See also:**

- *[`Write JSON`](#write-json)*


![Read JSON node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNReadJsonNode.jpg)

**Inputs:**

- `File`: the asset name of the file as used by Kha.
- `Use cache`: if unchecked, re-read the file from disk every time the node is executed. Otherwise, cache the file after the first read and return the cached content.

**Outputs:**

- `Loaded`: activated after the file has been read. If the file doesn't exist, the output is not activated.
- `Dynamic`: the content of the file.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_read_json.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ReadJsonNode.hx)

### Read Storage
Reads a value from the application's default storage file. Each value is uniquely identified by a key.

For a detailed explanation of the storage system, please read the documentation for the [`Write Storage`](#write-storage) node.

**See also:**

- *[`Write Storage`](#write-storage)*


![Read Storage node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNReadStorageNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_read_storage.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ReadStorageNode.hx)

### Script
Executes the given script.


![Script node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNScriptNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_script.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ScriptNode.hx)

### Set Haxe Property
Sets a property of an Haxe object (via the Reflection API).

**See also:**

- *[`Get Haxe Property`](#get-haxe-property)*


![Set Haxe Property node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNSetHaxePropertyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_set_haxe_property.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SetHaxePropertyNode.hx)

### Set Vibrate
Pulses the vibration hardware on the device for time in milliseconds, if such hardware exists.


![Set Vibrate node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNSetVibrateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_set_vibrate.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/SetVibrateNode.hx)

### Shutdown
Closes the application.


![Shutdown node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNShutdownNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_shutdown.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/ShutdownNode.hx)

### Write File
Writes the given string content to the given file. If the file already exists, the existing content of the file is overwritten.

> **This node is currently only implemented on Krom**

**See also:**

- *[`Read File`](#read-file)*


![Write File node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNWriteFileNode.jpg)

**Inputs:**

- `File`: the name of the file, relative to `Krom.getFilesLocation()`
- `Content`: the content to write to the file.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_write_file.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/WriteFileNode.hx)

### Write JSON
Writes the given content to the given JSON file. If the file already exists, the existing content of the file is overwritten.

> **This node is currently only implemented on Krom**

**See also:**

- *[`Read JSON`](#read-json)*


![Write JSON node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNWriteJsonNode.jpg)

**Inputs:**

- `File`: the name of the file, relative to `Krom.getFilesLocation()`, including the file extension.
- `Dynamic`: the content to write to the file. Can be any type that can be serialized to JSON.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_write_json.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/WriteJsonNode.hx)

### Write Storage
Writes a given value to the application's default storage file. Each value is uniquely identified by a key, which can be used to later read the value from the storage file.

Each key can only refer to one value, so writing a second value with a key that is already used overwrites the already stored value with the second value.

The location of the default storage file varies on different platforms, as implemented by the Kha storage API:
- *Windows*: `%USERPROFILE%/Saved Games/<application name>/default.kha`
- *Linux*: one of `$HOME/.<application name>/default.kha`, `$XDG_DATA_HOME/.<application name>/default.kha` or `$HOME/.local/share/default.kha`
- *MacOS*: `~/Library/Application Support/<application name>/default.kha`
- *iOS*: `~/Library/Application Support/<application name>/default.kha`
- *Android*: `<internalDataPath>/<application package name>/files/default.kha`
- *HTML 5*: saved in the local storage (web storage API) for the project's [origin](https://developer.mozilla.org/en-US/docs/Glossary/Origin).

`<application name>` refers to the name set at `Armory Exporter > Name`, `<application package name>` is the generated package name on Android.

**See also:**

- *[`Read Storage`](#read-storage)*


![Write Storage node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/native/LNWriteStorageNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/armory/blender/arm/logicnode/native/LN_write_storage.py) | [Haxe](https://github.com/armory3d/armory/blob/main/armory/Sources/armory/logicnode/WriteStorageNode.hx)

