# Introduction to Logic Nodes

Armory's **logic nodes** provide a visual way of creating interactive behaviour. Nodes are "building blocks" for some common procedures, which grouped together create a **node tree** that describes the behaviour of a [trait](https://github.com/armory3d/armory/wiki/traits). Each node can be executed and will then run the functionality it represents. When you build your project, the logic node trees that you've created are automatically translated into Haxe code.

> A common mistake is to forget to add a trait to an object or scene when a new logic node tree was created. A logic tree alone is not a trait, it needs to be referenced from a node trait to be used!

> The compilation to Haxe can lead to warnings depending on the name of the node tree. If you see such a warning, please read [this note](https://github.com/armory3d/armory/wiki/troubleshooting#warning-trait-names-differ).

The functionality of individual logic nodes is described in the [reference](https://github.com/armory3d/armory/wiki/reference), for an in-depth look over the internals of logic nodes, please read the page on [logic node development](https://github.com/armory3d/armory/wiki/logicnodes).

## Table of Content:
- [Logic Node Editor](#logic-node-editor)
- [Logic Nodes](#logic-nodes)
- [Sockets](#sockets)
  - [Socket Types](#socket-types)
  - [Variable Sockets](#variable-sockets)
- [Tree Variables](#tree-variables)
- [Node Groups](#node-groups)
- [Performance](#performance)

## Logic Node Editor

Logic nodes can be edited in the **Logic Node Editor**. To open it, change the type of an area in the Blender user interface to `Logic Node Editor` as shown in the following screenshot:

![Open the logic editor](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/open_logic_editor.jpg)

To create a new node tree, click on `New` at the header of the node editor. A node tree contains all logic nodes that belong to the trait.

![Create a logic tree](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/create_logic_tree.jpg)

You can add nodes to the current tree with `Shift + A` or via `Add` in the node editor's menu bar. If you press `S` while the `Add` menu is opened, you can search for logic nodes. Logic nodes can also be added via Blender's search operator (`F3`). Logic nodes are grouped into categories for easier navigation.

![Add logic nodes](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/add_logic_nodes.jpg)

## Logic Nodes
A logic node looks like this:

![Logic node screenshot](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/node_anatomy.jpg)

The inputs and outputs of Blender nodes are called **sockets**. To connect nodes, simply drag with the mouse from one input socket to another output socket.

- Input sockets can either activate the node (execute it) or can be used by the node to retrieve data from other node's outputs.
- Output sockets can send impulses to other connected nodes to activate them or hold data to be retrieved.

So sockets allow you to send information between connected nodes. The kind of information is explained in more detail [further below](#sockets).

> **Tip**:  
> Because most nodes need an active input to be activated, nodes from the [event](https://github.com/armory3d/armory/wiki/reference_basic#event) and [input](https://github.com/armory3d/armory/wiki/reference_basic#input) categories are a good starting point for your node tree!

In addition to that, nodes can have further settings (**operators** and **properties** in Blender terminology), which can alter the functionality of a node. Operators are buttons in the user interface with some functionality (for example adding new outputs). Properties are values that are unique to a node, they behave like input sockets but without the ability to connect them to another node.

## Sockets
Each socket has a **type** which is denoted by the socket's color. The type defines the kind of data with which the socket can interact, for example this could be numbers or objects. If the socket is an input socket it expects to receive data of its type, and if it's an output socket, it holds data of its type. When connecting nodes, make sure to only connect sockets that are compatible with each other and do not create cyclic connections.

### Socket Types

The following is a list of sockets used in Armory's logic nodes. External logic node packages might define their own socket types. Please click on a socket type below to see its corresponding description.

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_action.svg"/> <strong>Action</strong> socket</summary>
 <br>
 <p>Special socket that represents an impulse to activate connected nodes. If an output with an action socket is activated, all nodes that are connected to it are activated through the connected inputs. A node can have different functionality depending on what input is activated. This is usually described by the input's name, and in more detail in the node's documentation in the <a href="https://github.com/armory3d/armory/wiki/reference">Logic Nodes Reference</a>.</p>

 <p><strong>Please do not confuse action sockets with boolean sockets! Action sockets do <i>not</i> have a value, they're either active or not. They're simply connections between nodes, nothing more.</strong></p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_animation.svg"/> <strong>Animation</strong> socket</summary>
 <br>
 <p>Represents an animation.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_array.svg"/> <strong>Array</strong> socket</summary>
 <br>
 <p>Represents a sequence of arbitrary data. The contained data might have different types depending on the use case, please make sure to only use types that fit the specific use case.</p>

 <p>More information: <a href="https://haxe.org/manual/std-Array.html">Haxe manual: Array</a>.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_bool.svg"/> <strong>Boolean</strong> socket</summary>
 <br>
 <p>Represents a value that is either <code>true</code> or <code>false</code>.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_color.svg"/> <strong>Color</strong> socket</summary>
 <br>
 <p>Represents a color value. Internally, this is stored as a <a href="https://armory3d.org/api/iron/math/Vec4.html"><code>iron.math.Vec4</code></a> object.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_dynamic.svg"/> <strong>Dynamic</strong> socket</summary>
 <br>
 <p>Special socket for values of arbitrary/dynamic types. For more information on this, please read <a href="https://haxe.org/manual/types-dynamic.html">Haxe manual: Dynamic</a>.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_float.svg"/> <strong>Float</strong> socket</summary>
 <br>
 <p>Represents a floating point number, the precision might vary between platforms. Many math related logic nodes use the 32 bit <a href="http://api.kha.tech/kha/FastFloat.html"><code>kha.FastFloat</code></a> type.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_integer.svg"/> <strong>Integer</strong> socket</summary>
 <br>
 <p>Represents an integer number.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_object.svg"/> <strong>Object</strong> socket</summary>
 <br>
 <p>Represents an object in the scene.</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_rotation.svg"/> <strong>Rotation</strong> socket</summary>
 <br>
 <p>Represents an 3-dimensional rotation. Rotation sockets let you specify rotations in a large variety of representations. Internally the socket data is converted to a quaternion.</p>

 <p><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/rotation_socket.png" alt="Screenshot of the rotation socket UI"/></p>

 <p>There are the following ways of specifying a rotation:
   <ul>
     <li><code>Euler Angles</code>: specifies the amount of rotation (in degrees or radians) around the X, Y and Z axis.<br/> The order of the <a href="https://en.wikipedia.org/wiki/Euler_angles">Euler representation</a> (here shown as its default value, <code>XYZ</code>) specifies in which order the 1-axis rotations are applied. For instance <code>XYZ</code> corresponds to having a pure-X rotation on the object, but also having a parent object with a pure-Y rotation, which itself has a parent object with a pure-Z rotation.</li>
     <li><code>Axis/Angle</code>: The XYZ vector describes the axis around which to rotate. The angle is the amount of rotation in degrees or radians.</li>
     <li><code>Quaternion</code>: specifies the rotation with a <a href="https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation">quaternion</a>.</li>
   </ul>
 </p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_string.svg"/> <strong>String</strong> socket</summary>
 <br>
 <p>Represents a sequence of characters (text).</p>
 <hr>
</details>

<details>
 <summary><img src="https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/sockettype_vector.svg"/> <strong>Vector</strong> socket</summary>
 <br>
 <p>Represents a vector of <a href="https://armory3d.org/api/iron/math/Vec4.html"><code>iron.math.Vec4</code></a>. The actual used dimension might vary between nodes.</p>
 <hr>
</details>

> **Tip**:  
> Connections between sockets have something like an "inherent direction":
> - Connections between *Action* sockets go from output to input. An output will activate all inputs of other nodes that are connected to it and thus execute the connected nodes.
> - All other connections used for data transfer are the other way around: each input socket will "grab" the value from the connected output socket.

### Variable Sockets

Some sockets have a small dot inside of them. This dot tells you that this socket is an interface to a variable value that is stored between executions of this trait (over multiple frames). Nodes with those sockets are called *variable nodes*, documentation for the individual nodes can be found in the [reference](https://github.com/armory3d/armory/wiki/reference#variable).

## Tree Variables

By default, indiviual [variable nodes](#variable-sockets) have a unique identity just like any other node. However, multiple variable nodes can be linked together so that they share the same value at runtime. This helps to make node trees more readable.

> In previous versions of Armory, this could be done by assigning an ID to variable nodes, but since SDK 2022.03 there exists a new system for so-called *tree variables* as explained below. Files saved with older versions of Armory are automatically updated to the new system.

Variable nodes share their values by linking them to the same *tree variable*. Each tree variable has a unique name, a color, and a data type that is identical to the type of the variable nodes linked to it. Variable nodes can only be linked to tree variables of the same type.

Tree variables are managed in the `Tree Variables` panel of the `Armory` tab in the node editor's sidebar (default shortcut: <kbd>N</kbd>):

![Tree Variables panel](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/tree_variables_panel_annotated.png)

Explanations of the highlighted areas in the screenshot above:

1. **New Var From Node**: creates a new tree variable and links the selected variable node to it. After linking, the selected node is colored in the variable's color, hides its input sockets and other settings, and shows that it is linked:
   
   ![Tree variable node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/_introduction/tree_variable_node.png)

   The tree variable's values can now be edited in the sidebar when the tree variable is selected in the list (see **7.** below).

   > This operator is only available if the selected variable node is not yet linked to a tree variable.

2. **Make Node Local**: unlinks the selected variable node from the selected tree variable. If the selected node was the last to link to the tree variable, the tree variable is removed since tree variables only exist as long as there are nodes that link to them. This is due to [technical reasons](https://github.com/armory3d/armory/pull/2439).

   > This operator is only available if the selected variable node is linked to a tree variable.

3. The list of tree variables that belong to the current logic tree. The color of a variable can be changed by clicking on the colored square and the name of the variable by double-clicking on the name. The arrows on the right next to the variable list move the selected variable up or down in the list.

4. **Assign To Node**: assign the selected tree variable to the selected variable node.

5. **Add Getter**: Convenience operator to add a new variable node that links to the selected tree variable. This operation is identical to creating a new variable node and using the **Assign To Node** operator.

6. **Add Setter**: Convenience operator to add a new variable node that links to the selected tree variable and a [node that sets the variable's value](https://github.com/armory3d/armory/wiki/reference_values#set-variable).

7. The value of the selected tree variable.

> If tree variables are used in [node groups](#node-groups), their values are unique per group instance. More information can be found in the [Special Cases](#special-cases) section of the node group documentation.

## Node Groups

Node groups may be used to reduce the repetitive usage of logic nodes in a node tree and make the tree more elegant.

### Usage

Armory `logic node trees` can be used as `node groups` in other `logic node trees`. To create a new `node group`, first create a new `logic tree`. In this tree, add a `Group Input Node` and/or a `Group Output Node`. So a `node group` may have just an input, just an output or both an input and an output. 

Note that each `logic node tree` can have only one `Group Input Node` and one `Group Output Node`.

Once the group inputs and/ or outputs are added, they may be connected with more logic nodes for functionality. To use this `node group` in other `logic node trees`, add a `Call Node Group` node in the other tree and select the node tree to be used as a group.

### Examples
#### Example 1
Group with both inputs and outputs:
![Example 1](https://github.com/armory3d/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_1.PNG)
#### Example 2
Group with outputs only:
![Example 2](https://github.com/armory3d/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_2.PNG)
#### Example 3
Group inputs only:
![Example 3](https://github.com/armory3d/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_3.PNG)

### Special Cases
- Function nodes will not work when used inside a `node group`. However, it will work if used outside of the `node groups` itself.
- [Variable nodes](#variable-sockets) are fully supported in a `node group`.

  Each variable node in a *group instance* (a group instance is one individual reference to a node group, so there is one instance per `Call Node Group` node) is also a unique instance at runtime (just as any other node), so variables are local per group instance.

  When a variable node in a group is linked to a [tree variable](#tree-variables), the tree variable's value is only shared locally within a group instance and can't be changed from outside the group, the same goes for tree variables in the main tree which are also not accessible from inside the group. This holds true even if two tree variables with the same name and type exist in the main tree and the group tree. In this case the two variables with the same name are still treated as two different variables, depending on which tree references them.
- Live patching does not work for nodes inside a `node group`. Any node outside a `node group` supports live patching.

## Performance
Although logic nodes are automatically converted to Haxe code, using them results in a slight overhead compared to hand-made Haxe scripts. The connections between nodes have to be followed before executing a connected node and calling functions of node classes usually requires a *very small* amount of time, with no [inlining](https://haxe.org/manual/class-field-inline.html) possible.

Also, logic nodes don't know anything about their surrounding context which can lead to redundant calculations, for example due to two different nodes doing the same sub-task twice. If in doubt, you can check the source code of each logic node by selecting `Open [.hx/.py] source in the browser` in its right-click context menu in Blender or by clicking the links in its documentation on the [Logic Nodes Reference](https://github.com/armory3d/armory/wiki/reference) page.