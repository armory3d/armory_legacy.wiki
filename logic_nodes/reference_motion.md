# Logic Nodes Reference: *Motion* nodes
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
- ***Motion***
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

## Animation
### Action
Stores the given action as a variable.


![Action node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNAnimActionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_action.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AnimActionNode.hx)

### Blend Action
Interpolates between the two given actions.


![Blend Action node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNBlendActionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_blend_action.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BlendActionNode.hx)

### Bone FK
Applies forward kinematics in the given object bone.


![Bone FK node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNBoneFKNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_bone_fk.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BoneFKNode.hx)

### Bone IK
Performs inverse kinematics on the selected armature with specified bone.


![Bone IK node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNBoneIKNode.jpg)

**Inputs:**

- `Object`: Armature on which IK should be performed.
- `Bone`: Effector or tip bone for the inverse kinematics
- `Goal Position`: Position in world coordinates the effector bone will track to
- `Enable Pole`: Bend IK solution towards pole location
- `Pole Position`: Location of the pole in world coordinates
- `Chain Length`: Number of bones to include in the IK solver including the effector. If set to 0, all bones from effector to the root bone of the armature will be considered.
- `Max Iterations`: Maximum allowed FABRIK iterations to solve for IK. For longer chains, more iterations are needed.
- `Precision`: Presition of IK to stop at. It is described as a tolerence in length. Typically 0.01 is a good value.
- `Roll Angle`: Roll the bones along their local axis with specified radians. set 0 for no extra roll.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_bone_ik.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BoneIKNode.hx)

### Get Action State
Returns the information about the current action of the given object.


![Get Action State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNAnimationStateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_get_action_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AnimationStateNode.hx)

### Get Bone FK IK Only
Get if a particular bone is animated by Forward kinematics or Inverse kinematics only.


![Get Bone FK IK Only node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNGetBoneFkIkOnlyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_get_bone_fk_ik_only.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetBoneFkIkOnlyNode.hx)

### Get Bone Transform
Returns bone transform in world space.


![Get Bone Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNGetBoneTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_get_bone_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetBoneTransformNode.hx)

### Get Tilesheet State
Returns the information about the current tilesheet of the given object.


![Get Tilesheet State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNGetTilesheetStateNode.jpg)

**Outputs:**

- `Active Tilesheet`: Current active tilesheet.
- `Active Action`: Current action in the tilesheet.
- `Frame`: Frame offset with 0 as the first frame of the active action.
- `Absolute Frame`: Absolute frame index in this tilesheet.
- `Is Paused`: Tilesheet action paused.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_get_tilesheet_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetTilesheetStateNode.hx)

### On Action Marker
Activates the output when the object action reaches the action marker.


![On Action Marker node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNOnActionMarkerNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_on_action_marker.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/OnActionMarkerNode.hx)

### Pause Action (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Action Paused`](#set-action-paused). 

Pauses the given action.


![Pause Action (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNPauseActionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_pause_action.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PauseActionNode.hx)

### Pause Tilesheet (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Tilesheet Paused`](#set-tilesheet-paused). 

Pauses the given tilesheet action.


![Pause Tilesheet (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNPauseTilesheetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_pause_tilesheet.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PauseTilesheetNode.hx)

### Play Action (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Play Action From`](#play-action-from). 

Plays the given action.


![Play Action (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNPlayActionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_play_action.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PlayActionNode.hx)

### Play Action From
Plays animation action, that starts from given frame, and ends at given frame.


![Play Action From node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNPlayActionFromNode.jpg)

**Inputs:**

- `In`: Activates the node logic.
- `Object`: States object/armature to run the animation action on.
- `Action`: States animation action to be played.
- `Start Frame`: Sets frame the animation should start at.
- `End Frame`: Sets frame the animation should end at. HINT: Set to "-1" if you want the total frames length of the animation.
- `Blend`: Sets rate to blend multiple animations together.
- `Speed`: Sets rate the animation plays at.
- `Loop`: Sets whether the animation should rewind itself after finishing.

**Outputs:**

- `Out`: Executes whenever the node is run.
- `Done`: Executes whenever the played animation is finished. (Only triggers if looping is false.)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_play_action_from.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PlayActionFromNode.hx)

### Play Tilesheet
Plays the given tilesheet action.


![Play Tilesheet node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNPlayTilesheetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_play_tilesheet.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PlayTilesheetNode.hx)

### Remove Parent Bone
Removes the given object parent to the given bone.


![Remove Parent Bone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNRemoveParentBoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_remove_parent_bone.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveParentBoneNode.hx)

### Resume Action (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Action Paused`](#set-action-paused). 

Resumes the given action.


![Resume Action (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNResumeActionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_resume_action.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ResumeActionNode.hx)

### Resume Tilesheet (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Tilesheet Paused`](#set-tilesheet-paused). 

Resumes the given tilesheet action.


![Resume Tilesheet (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNResumeTilesheetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_resume_tilesheet.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ResumeTilesheetNode.hx)

### Set Action Paused
Sets the action paused state of the given object.


![Set Action Paused node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetActionPausedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_action_paused.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetActionPausedNode.hx)

### Set Action Speed
Sets the current action playback speed of the given object.


![Set Action Speed node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetActionSpeedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_action_speed.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetActionSpeedNode.hx)

### Set Active Tilesheet
Set the active tilesheet.


![Set Active Tilesheet node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetActiveTilesheetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_active_tilesheet.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetActiveTilesheetNode.hx)

### Set Bone FK IK Only
Set particular bone to be animated by Forward kinematics or Inverse kinematics only. All other animations will be ignored


![Set Bone FK IK Only node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetBoneFkIkOnlyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_bone_fk_ik_only.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetBoneFkIkOnlyNode.hx)

### Set Parent Bone
Sets the given object parent to the given bone.


![Set Parent Bone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetParentBoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_parent_bone.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetParentBoneNode.hx)

### Set Particle Speed
Sets the speed of the given particle source.


![Set Particle Speed node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetParticleSpeedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_particle_speed.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetParticleSpeedNode.hx)

### Set Tilesheet Frame
Set the frame of the current tilesheet action.


![Set Tilesheet Frame node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetTilesheetFrameNode.jpg)

**Inputs:**

- `Frame`: Frame offset to set with 0 as the first frame of the active action.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_tilesheet_frame.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetTilesheetFrameNode.hx)

### Set Tilesheet Paused
Sets the tilesheet paused state of the given object.


![Set Tilesheet Paused node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/animation/LNSetTilesheetPausedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/animation/LN_set_tilesheet_paused.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetTilesheetPausedNode.hx)

## Navmesh
### Crowd Go to Location
Makes a NavCrowd agent go to location.


![Crowd Go to Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNCrowdGoToLocationNode.jpg)

**Inputs:**

- `In`: Start navigation.
- `Object`: The object to navigate. Object must have `NavCrowd` trait applied.
- `Location`: Closest point on the navmesh to navigate to.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_crowd_go_to_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CrowdGoToLocationNode.hx)

### Get Agent Data
Gets the speed and turn duration of the agent


![Get Agent Data node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNGetAgentDataNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_get_agent_data.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetAgentDataNode.hx)

### Go to Location
Makes a NavMesh agent go to location.


![Go to Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNGoToLocationNode.jpg)

**Inputs:**

- `In`: Start navigation.
- `Object`: The object to navigate. Object must have `NavAgent` trait applied.
- `Location`: Closest point on the navmesh to navigate to.
- `Speed`: Rate of movement.
- `Turn Duration`: Rate of turn.
- `Height Offset`: Height of the object from the navmesh.
- `Use Raycast`: Use physics ray cast to get more precise z positioning.
- `Ray Cast Depth`: Depth of ray cast from the object origin.
- `Ray Cast Mask`: Ray cast mask for collision detection.

**Outputs:**

- `Out`: Executed immidiately after start of the navigation.
- `Tick Position`: Executed at every step of navigation translation.
- `Tick Rotation`: Executed at every step of navigation rotation.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_go_to_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GoToLocationNode.hx)

### Navigable Location
TO DO.


![Navigable Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNNavigableLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_navigable_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NavigableLocationNode.hx)

### Pick NavMesh Location
Pick a location coordinates in the given NavMesh.


![Pick NavMesh Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNPickLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_pick_navmesh_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PickLocationNode.hx)

### Stop Agent
Stops the given NavMesh agent.


![Stop Agent node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/navmesh/LNStopAgentNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/navmesh/LN_stop_agent.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/StopAgentNode.hx)

## Transform
### Append Transform
Appends transform to the given object.


![Append Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNAppendTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_append_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AppendTransformNode.hx)

### Get Object Dimension
Returns the dimension of the given object.


![Get Object Dimension node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetDimensionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_object_dimension.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetDimensionNode.hx)

### Get Object Location
Get the location of the given object in world coordinates.

**See also:**

- *[`Set Object Location`](#set-object-location)*
- *[`World Vector to Local Space`](#world-vector-to-local-space)*
- *[`Vector to Object Orientation`](#vector-to-object-orientation)*


![Get Object Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetLocationNode.jpg)

**Inputs:**

- `Parent Relative`: If enabled, transforms the world coordinates into object parent local coordinates

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_object_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetLocationNode.hx)

### Get Object Rotation
Returns the current rotation of the given object.


![Get Object Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_object_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetRotationNode.hx)

### Get Object Scale
Returns the scale of the given object.


![Get Object Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_object_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetScaleNode.hx)

### Get Object Transform
Returns the transformation of the given object. An object's transform consists of vectors describing its global location, rotation and scale.


![Get Object Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_object_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetTransformNode.hx)

### Get World Orientation
Returns the world orientation of the given object.


![Get World Orientation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNGetWorldNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_get_world_orientation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetWorldNode.hx)

### Look At
Returns *a* rotation that makes something look away from X,Y or Z, and instead look in the 'from->to' direction


![Look At node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNLookAtNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_look_at.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LookAtNode.hx)

### Rotate Object
Rotates the given object.


![Rotate Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNRotateObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_rotate_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RotateObjectNode.hx)

### Rotate Object Around Axis (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Rotate Object`](#rotate-object). 

Deprecated. It is recommended to use the 'Rotate Object' node instead.


![Rotate Object Around Axis (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNRotateObjectAroundAxisNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_rotate_object_around_axis.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RotateObjectAroundAxisNode.hx)

### Scale Object (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Object Scale`](#set-object-scale). 

Deprecated. 'Use Set Object Scale' instead.


![Scale Object (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNScaleObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_scale_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ScaleObjectNode.hx)

### Separate Rotation
Decompose a rotation into one of its mathematical representations


![Separate Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSeparateRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_separate_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateRotationNode.hx)

### Separate Transform
Separates the transform of the given object.


![Separate Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSeparateTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_separate_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateTransformNode.hx)

### Set Object Location
Set the location of the given object in world coordinates.

**See also:**

- *[`Get Object Location`](#get-object-location)*
- *[`World Vector to Local Space`](#world-vector-to-local-space)*
- *[`Vector to Object Orientation`](#vector-to-object-orientation)*


![Set Object Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSetLocationNode.jpg)

**Inputs:**

- `Parent Relative`: If enabled, transforms the world coordinates into object parent local coordinates

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_set_object_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetLocationNode.hx)

### Set Object Rotation
Sets the rotation of the given object.


![Set Object Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_set_object_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetRotationNode.hx)

### Set Object Scale
Sets the scale of the given object.


![Set Object Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_set_object_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetScaleNode.hx)

### Set Object Transform
Sets the transform of the given object.


![Set Object Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNSetTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_set_object_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetTransformNode.hx)

### Transform Math
Operates the two given transform values.


![Transform Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNTransformMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_transform_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TransformMathNode.hx)

### Transform to Vector
Returns vector from the given transform.


![Transform to Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNVectorFromTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_transform_to_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorFromTransformNode.hx)

### Translate Object
Translates (moves) the given object using the given vector in world coordinates.


![Translate Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNTranslateObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_translate_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TranslateObjectNode.hx)

### Translate On Local Axis
Translates (moves) the given object using the given vector in the local coordinates.


![Translate On Local Axis node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNTranslateOnLocalAxisNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_translate_on_local_axis.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TranslateOnLocalAxisNode.hx)

### Vector to Object Orientation
Transform world coordinates into object oriented coordinates (in other words: apply object rotation to it).

**See also:**

- *[`World Vector to Object Space`](#world-vector-to-object-space)*
- *[`Get World Orientation`](#get-world-orientation)*
- *[`Vector From Transform`](#vector-from-transform)*


![Vector to Object Orientation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNVectorToObjectOrientationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_vector_to_object_orientation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorToObjectOrientationNode.hx)

### World Vector to Local Space
Transform world coordinates into object local coordinates.

**See also:**

- *[`Vector to Object Orientation`](#vector-to-object-orientation)*
- *[`Get World Orientation`](#get-world-orientation)*
- *[`Vector From Transform`](#vector-from-transform)*


![World Vector to Local Space node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/transform/LNWorldVectorToLocalSpaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/transform/LN_world_vector_to_local_space.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/WorldVectorToLocalSpaceNode.hx)

## Physics
### Add Physics Constraint
Add a physics constraint to constrain two rigid bodies if not already present.

**See also:**

- *[`Physics Constraint`](#physics-constraint)*


![Add Physics Constraint node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNAddPhysicsConstraintNode.jpg)

**Options:**

- `Fixed`: No fredom of movement. Relative positions and rotations of rigid bodies are fixed
- `Point`: Both rigid bodies are constrained at the pivot object.
- `Hinge`: Constrained objects can move only along angular Z axis of the pivot object.
- `Slider`: Constrained objects can move only along linear X axis of the pivot object.
- `Piston`: Constrained objects can move only and rotate along X axis of the pivot object.
- `GenericSpring`: Fully custimizable generic 6 degree of freedom constraint with optional springs. All liner and angular axes can be constrained along with spring options. Use `Physics Constraint Node` to set a combination of constraints and springs.

**Inputs:**

- `Pivot object`: The object to which the physics constraint traint is applied. This object will not be affected by the constraint but is necessary to specify the constraint axes and location. Hence, the pivot object need not be a rigid body. Typically an `Empty` object may be used. Each pivot object can have only one constraint trait applied. Moving/rotating/parenting the pivot object after the constraint is applied has no effect. However, removig the pivot object removes the constraint and `RB 1` and `RB 2` are no longer constrained.
- `RB 1`: The first rigid body to be constrained. Must be a rigid body. This object can be constrained by more than one constraint.
- `RB 2`: The second rigid body to be constrained. Must be a rigid body. This object can be constrained by more than one constraint.
- `Disable Collisions`: Disable collisions between `RB 1` and `RB 2`
- `Breakable`: Constraint can break if stress on the constraint is more than the set threshold. Disable this option to disable breaking.
- `Breaking threshold`: Stress on the constraint above which the constraint breaks. Depends on the mass, velocity of rigid bodies and type of constraint.
- `Limit Lower`: Lower limit of the consraint in that particular axis
- `Limit Upper`: Upper limit of the constraint in that particular axis. (`lower limit` = `upper limit`) --> Fully constrained. (`lower limit` < `upper limit`) --> Partially constrained (`lower limit` > `upper limit`) --> Full freedom.
- `Angular limits`: Limits to constarin rotation. Specified in degrees. Range (-360 to +360)
- `Add Constarint`: Option to add custom constraint to `Generic Spring` type.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_add_physics_constraint.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AddPhysicsConstraintNode.hx)

### Add Rigid Body
Adds a rigid body to an object if not already present.


![Add Rigid Body node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNAddRigidBodyNode.jpg)

**Options:**

- `Advanced`: Shows optional advanced options for rigid body.
- `Shape`: Shape of the rigid body including Box, Sphere, Capsule, Cone, Cylinder, Convex Hull and Mesh

**Inputs:**

- `Object`: Object to which rigid body is added.
- `Mass`: Mass of the rigid body. Must be > 0.
- `Active`: Rigid body actively participates in the physics world and will be affected by collisions
- `Animated`: Rigid body follows animation and will affect other active non-animated rigid bodies.
- `Trigger`: Rigid body behaves as a trigger and detects collision. However, rigd body does not contribute to or receive collissions.
- `Friction`: Surface friction of the rigid body. Minimum value = 0, Preferred max value = 1.
- `Bounciness`: How elastic is the surface of the rigid body. Minimum value = 0, Preferred max value = 1.
- `Continuous Collision Detection (CCD)`: Detects for collisions in between frames. Use only for very fast moving objects.
- `Collision Margin`: Enable an external margin for collision detection
- `Margin`: Length of the collision margin. Must be > 0.
- `Linear Damping`: Damping for linear translation. Recommended range 0 to 1.
- `Angular Damping`: Damping for angular translation. Recommended range 0 to 1.
- `Angular Friction`: Rolling or angular friction. Recommended range >= 0
- `Use Deactivation`: Deactive this rigid body when below the Linear and Angular velocity threshold. Enable to improve performance.
- `Linear Velocity Threshold`: Velocity below which decativation occurs if enabled.
- `Angular Velocity Threshold`: Velocity below which decativation occurs if enabled.
- `Collision Group`: A set of rigid bodies that can interact with each other
- `Collision Mask`: Bitmask to filter collisions. Collision can occur between two rigid bodies if they have atleast one bit in common.

**Outputs:**

- `Rigid body`: Object to which rigid body was added.
- `Out`: activated after rigid body is added.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_Add_rigid_body.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AddRigidBodyNode.hx)

### Apply Force
Applies force in the given rigid body.

**See also:**

- *[`Apply Force At Location`](#apply-force-at-location)*
- *[`Apply Impulse`](#apply-impulse)*
- *[`Apply Impulse At Location`](#apply-impulse-at-location)*


![Apply Force node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyForceNode.jpg)

**Inputs:**

- `Force`: the force vector
- `On Local Axis`: if `true`, interpret the force vector as in object space

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_force.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyForceNode.hx)

### Apply Force At Location
Applies force in the given rigid body at the given position.

**See also:**

- *[`Apply Force`](#apply-force)*
- *[`Apply Impulse`](#apply-impulse)*
- *[`Apply Impulse At Location`](#apply-impulse-at-location)*


![Apply Force At Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyForceAtLocationNode.jpg)

**Inputs:**

- `Force`: the force vector
- `Force On Local Axis`: if `true`, interpret the force vector as in object space
- `Location`: the location where to apply the force
- `Relative Location`: if `true`, use the location relative to the objects location, otherwise use world coordinates

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_force_at_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyForceAtLocationNode.hx)

### Apply Impulse
Applies impulse in the given rigid body.

**See also:**

- *[`Apply Impulse At Location`](#apply-impulse-at-location)*
- *[`Apply Force`](#apply-force)*
- *[`Apply Force At Location`](#apply-force-at-location)*


![Apply Impulse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyImpulseNode.jpg)

**Inputs:**

- `Impulse`: the impulse vector
- `On Local Axis`: if `true`, interpret the impulse vector as in object space

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_impulse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyImpulseNode.hx)

### Apply Impulse At Location
Applies impulse in the given rigid body at the given position.

**See also:**

- *[`Apply Impulse`](#apply-impulse)*
- *[`Apply Force`](#apply-force)*
- *[`Apply Force At Location`](#apply-force-at-location)*


![Apply Impulse At Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyImpulseAtLocationNode.jpg)

**Inputs:**

- `Impulse`: the impulse vector
- `Impulse On Local Axis`: if `true`, interpret the impulse vector as in object space
- `Location`: the location where to apply the impulse
- `Relative Location`: if `true`, use the location relative to the objects location, otherwise use world coordinates

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_impulse_at_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyImpulseAtLocationNode.hx)

### Apply Torque
Applies torque to the given rigid body.


![Apply Torque node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyTorqueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_torque.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyTorqueNode.hx)

### Apply Torque Impulse
Applies torque impulse in the given rigid body.


![Apply Torque Impulse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNApplyTorqueImpulseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_apply_torque_impulse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ApplyTorqueImpulseNode.hx)

### Convex Cast
Casts a convex rigid body and get the closest hit point. Also called Convex Sweep Test.

**See also:**

- *[`Mask`](#mask)*


![Convex Cast node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNPhysicsConvexCastNode.jpg)

**Inputs:**

- `Convex RB`: A convex Rigid Body object to be used for the sweep test.
- `From`: The initial location of the convex object.
- `To`: The final location of the convex object.
- `Rotation`: Rotation of the Convex RB during sweep test.
- `Mask`: A bit mask value to specify which objects are considered

**Outputs:**

- `Hit Position`: The hit position in world coordinates
- `Convex Position`: Position of the convex RB at the time of collision.
- `Normal`: The surface normal of the hit position relative to the world.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_convex_cast.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PhysicsConvexCastNode.hx)

### Convex Cast On
Casts a convex rigid body and get the closest hit point. Also called Convex Sweep Test.

**See also:**

- *[`Mask`](#mask)*


![Convex Cast On node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNPhysicsConvexCastOnNode.jpg)

**Inputs:**

- `In`: Input trigger
- `Convex RB`: A convex Rigid Body object to be used for the sweep test.
- `From`: The initial location of the convex object.
- `To`: The final location of the convex object.
- `Rotation`: Rotation of the Convex RB during sweep test.
- `Mask`: A bit mask value to specify which objects are considered

**Outputs:**

- `Out`: Output after hit
- `Hit Position`: The hit position in world coordinates
- `Convex Position`: Position of the convex RB at the time of collision.
- `Normal`: The surface normal of the hit position relative to the world.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_convex_cast_on.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PhysicsConvexCastOnNode.hx)

### Get RB Contacts
Returns an array with all objects that are colliding with the given object.

**See also:**

- *[`Get First Contact`](#get-first-contact)*


![Get RB Contacts node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetContactsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_rb_contacts.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetContactsNode.hx)

### Get RB Data
Returns the data of the given rigid body.


![Get RB Data node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetRigidBodyDataNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_rb_data.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetRigidBodyDataNode.hx)

### Get RB First Contact
Returns the first object that is colliding with the given object.

**See also:**

- *[`Get Contacts`](#get-contacts)*


![Get RB First Contact node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetFirstContactNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_rb_first_contact.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetFirstContactNode.hx)

### Get RB Point Velocity
Returns the world velocity of the given point along the rigid body.


![Get RB Point Velocity node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetPointVelocityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_rb_point_velocity.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetPointVelocityNode.hx)

### Get RB Velocity
Returns the world velocity of the given rigid body.


![Get RB Velocity node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetVelocityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_rb_velocity.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetVelocityNode.hx)

### Get World Gravity
Returns the world gravity.

**See also:**

- *[`Set Gravity`](#set-gravity)*


![Get World Gravity node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNGetGravityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_get_world_gravity.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetGravityNode.hx)

### Has Contact
Returns whether the given rigid body has contact with another given rigid body.


![Has Contact node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNHasContactNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_has_contact.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/HasContactNode.hx)

### Has Contact Array
Returns whether the given rigid body has contact with other given rigid bodies.


![Has Contact Array node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNHasContactArrayNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_has_contact_array.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/HasContactArrayNode.hx)

### On Contact
Activates the output when the rigid body make contact with another rigid body.


![On Contact node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNOnContactNode.jpg)

**Options:**

- `Begin`: the output is activated on the first frame when the two objects have contact
- `End`: the output is activated on the frame after the last frame when the two objects had contact
- `Overlap`: the output is activated on each frame the object have contact

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_on_contact.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/OnContactNode.hx)

### On Contact Array
Activates the output when the given rigid body make contact with other given rigid bodies.


![On Contact Array node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNOnContactArrayNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_on_contact_array.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/OnContactArrayNode.hx)

### On Volume Trigger
Activates the output when the given object enters, overlaps or leaves the bounding box of the given trigger object. (Note: Works even if objects are not Rigid Bodies).


![On Volume Trigger node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNOnVolumeTriggerNode.jpg)

**Inputs:**

- `RB`: this object is taken as the entering object
- `Trigger`: this object is used as the volume trigger

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_on_volume_trigger.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/OnVolumeTriggerNode.hx)

### Physics Constraint
Custom physics constraint to add to `Add Physics Constarint` node.

**See also:**

- *[`Add Physics Constraint`](#add-physics-constraint)*


![Physics Constraint node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNPhysicsConstraintNode.jpg)

**Options:**

- `Linear/Angualr`: Select if constrint is applied along linear or angular axis.
- `Axis`: Local axis of the pivot object along which the constraint is applied.
- `Spring`: Constraint is a Spring along the selected axis.

**Inputs:**

- `Limit Lower`: Lower limit of the consraint in that particular axis
- `Limit Upper`: Upper limit of the constraint in that particular axis. (`lower limit` = `upper limit`) --> Fully constrained. (`lower limit` < `upper limit`) --> Partially constrained (`lower limit` > `upper limit`) --> Full freedom.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_physics_constraint.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PhysicsConstraintNode.hx)

### Pick RB
Picks the rigid body in the given location using the screen coordinates (2D).

**See also:**

- *[`Mask`](#mask)*


![Pick RB node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNPickObjectNode.jpg)

**Inputs:**

- `Screen Coords`: the location at which to pick, in screen coordinates
- `Mask`: a bit mask value to specify which objects are considered

**Outputs:**

- `RB`: the object that was hit
- `Hit`: the hit position in world coordinates
- `Normal`: the hit normal in world coordinates

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_pick_rb.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PickObjectNode.hx)

### RB Is Active
Returns whether the given rigid body is active or sleeping.


![RB Is Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNIsRigidBodyActiveNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_is_rb_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/IsRigidBodyActiveNode.hx)

### Ray Cast
Casts a physics ray and returns the first object that is hit by this ray.

**See also:**

- *[`Mask`](#mask)*


![Ray Cast node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNCastPhysicsRayNode.jpg)

**Inputs:**

- `From`: the location from where to start the ray, in world coordinates
- `To`: the target location of the ray, in world coordinates
- `Mask`: a bit mask value to specify which objects are considered

**Outputs:**

- `RB`: the object that was hit
- `Hit`: the hit position in world coordinates
- `Normal`: the surface normal of the hit position relative to the world

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_ray_cast.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CastPhysicsRayNode.hx)

### Ray Cast On
Casts a physics ray and returns the first object that is hit by this ray.

**See also:**

- *[`Mask`](#mask)*


![Ray Cast On node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNCastPhysicsRayOnNode.jpg)

**Inputs:**

- `In`: Input trigger
- `From`: the location from where to start the ray, in world coordinates
- `To`: the target location of the ray, in world coordinates
- `Mask`: a bit mask value to specify which objects are considered

**Outputs:**

- `Out`: Output after hit
- `RB`: the object that was hit
- `Hit`: the hit position in world coordinates
- `Normal`: the surface normal of the hit position relative to the world

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_ray_cast_on.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CastPhysicsRayOnNode.hx)

### Remove RB
Removes the rigid body from the given object.


![Remove RB node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNRemovePhysicsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_remove_rb.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemovePhysicsNode.hx)

### Set RB Activation State
Sets the rigid body simulation state of the given object.


![Set RB Activation State node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNSetActivationStateNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_set_rb_activation_state.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetActivationStateNode.hx)

### Set RB Friction
Sets the friction of the given rigid body.


![Set RB Friction node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNSetFrictionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_set_rb_friction.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetFrictionNode.hx)

### Set RB Gravity Enabled
Sets whether the gravity is enabled for the given rigid body.


![Set RB Gravity Enabled node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNSetGravityEnabledNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_set_rb_gravity_enabled.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetGravityEnabledNode.hx)

### Set RB Velocity
Sets the velocity of the given rigid body.


![Set RB Velocity node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNSetVelocityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_set_rb_velocity.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetVelocityNode.hx)

### Set World Gravity
Sets the world gravity.

**See also:**

- *[`Get World Gravity`](#get-world-gravity)*


![Set World Gravity node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNSetGravityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_set_world_gravity.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetGravityNode.hx)

### Volume Trigger
Returns `true` if the given rigid body enters, overlaps or leaves the given volume trigger.


![Volume Trigger node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/physics/LNVolumeTriggerNode.jpg)

**Inputs:**

- `RB`: this object is taken as the entering object
- `Trigger`: this object is used as the volume trigger

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/physics/LN_volume_trigger.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VolumeTriggerNode.hx)

