# Logic Nodes Reference: *Data* nodes
*This reference was generated automatically. Please do not edit the page directly, instead change the docstrings of the nodes in their [Python files](https://github.com/armory3d/armory/tree/main/blender/arm/logicnode) or the [generator script](https://github.com/armory3d/armory_tools/blob/main/mkdocs/make_node_reference.py) and [open a pull request](https://github.com/armory3d/armory/wiki/contribute#creating-a-pull-request). Thank you for contributing!*

*This reference was built for **Armory 2023.11**.*

---
## Node Categories
- **Basic**
  - [Logic](https://github.com/armory3d/armory/wiki/reference_basic#logic)
  - [Event](https://github.com/armory3d/armory/wiki/reference_basic#event)
  - [Input](https://github.com/armory3d/armory/wiki/reference_basic#input)
  - [Native](https://github.com/armory3d/armory/wiki/reference_basic#native)
- ***Data***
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

## Camera
### Get Camera Active
Returns the active camera.

**See also:**

- *[`Set Active Camera`](#set-active-camera)*


![Get Camera Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNActiveCameraNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ActiveCameraNode.hx)

### Get Camera Aspect
Returns the aspect of the given camera.


![Get Camera Aspect node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNGetCameraAspectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_aspect.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetCameraAspectNode.hx)

### Get Camera FOV
Returns the field of view (FOV) of the given camera.

**See also:**

- *[`Set Camera FOV`](#set-camera-fov)*


![Get Camera FOV node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNGetCameraFovNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_fov.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetCameraFovNode.hx)

### Get Camera Ortho Scale
Returns the scale of the given camera.


![Get Camera Ortho Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNGetCameraScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetCameraScaleNode.hx)

### Get Camera Start End
Returns the Start & End of the given camera.

**See also:**

- *[`Set Camera Start & End`](#set-camera-start-&-end)*


![Get Camera Start End node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNGetCameraStartEndNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_start_end.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetCameraStartEndNode.hx)

### Get Camera Type
Returns the camera Type: 0 : Perspective 1 : Ortographic .


![Get Camera Type node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNGetCameraTypeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_get_camera_type.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetCameraTypeNode.hx)

### Set Camera Active
Sets the active camera.

**See also:**

- *[`Get Active Camera`](#get-active-camera)*


![Set Camera Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraNode.hx)

### Set Camera Aspect
Sets the aspect of the given camera.


![Set Camera Aspect node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraAspectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_aspect.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraAspectNode.hx)

### Set Camera FOV
Sets the field of view (FOV) of the given camera.

**See also:**

- *[`Get Camera FOV`](#get-camera-fov)*


![Set Camera FOV node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraFovNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_fov.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraFovNode.hx)

### Set Camera Ortho Scale
Sets the aspect of the given camera.


![Set Camera Ortho Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraScaleNode.hx)

### Set Camera Start End
Sets the Start & End of the given camera.

**See also:**

- *[`Get Camera Start & End`](#get-camera-start-&-end)*


![Set Camera Start End node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraStartEndNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_start_end.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraStartEndNode.hx)

### Set Camera Type
Sets the camera type.


![Set Camera Type node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/camera/LNSetCameraTypeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/camera/LN_set_camera_type.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetCameraTypeNode.hx)

## Material
### Get Object Material
Returns the material of the given object.


![Get Object Material node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNGetMaterialNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_get_object_material.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetMaterialNode.hx)

### Material
Stores the given material as a variable.


![Material node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNMaterialNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_material.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MaterialNode.hx)

### Set Material Image Param
Set an image value material parameter to the specified object.

**See also:**

- *[`Get Scene Root`](#get-scene-root)*


![Set Material Image Param node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNSetMaterialImageParamNode.jpg)

**Inputs:**

- `Object`: Object whose material parameter should change. Use `Get Scene Root` node to set parameter globally.
- `Per Object`: - `Enabled`: Set material parameter specific to this object. Global parameter will be ignored.
  - `Disabled`: Set parameter globally, including this object.
- `Material`: Material whose parameter to be set.
- `Node`: Name of the parameter.
- `Image`: Name of the image.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_set_material_image_param.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMaterialImageParamNode.hx)

### Set Material RGB Param
Set a color or vector value material parameter to the specified object.

**See also:**

- *[`Get Scene Root`](#get-scene-root)*


![Set Material RGB Param node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNSetMaterialRgbParamNode.jpg)

**Inputs:**

- `Object`: Object whose material parameter should change. Use `Get Scene Root` node to set parameter globally.
- `Per Object`: - `Enabled`: Set material parameter specific to this object. Global parameter will be ignored.
  - `Disabled`: Set parameter globally, including this object.
- `Material`: Material whose parameter to be set.
- `Node`: Name of the parameter.
- `Color`: Color or vector input.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_set_material_rgb_param.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMaterialRgbParamNode.hx)

### Set Material Value Param
Set a float value material parameter to the specified object.

**See also:**

- *[`Get Scene Root`](#get-scene-root)*


![Set Material Value Param node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNSetMaterialValueParamNode.jpg)

**Inputs:**

- `Object`: Object whose material parameter should change. Use `Get Scene Root` node to set parameter globally.
- `Per Object`: - `Enabled`: Set material parameter specific to this object. Global parameter will be ignored.
  - `Disabled`: Set parameter globally, including this object.
- `Material`: Material whose parameter to be set.
- `Node`: Name of the parameter.
- `Float`: float value.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_set_material_value_param.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMaterialValueParamNode.hx)

### Set Object Material (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Object Material Slot`](#set-object-material-slot). 

Sets the material of the given object.


![Set Object Material (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNSetMaterialNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_set_object_material.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMaterialNode.hx)

### Set Object Material Slot
TO DO.


![Set Object Material Slot node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/material/LNSetMaterialSlotNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/material/LN_set_object_material_slot.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMaterialSlotNode.hx)

## Light
### Set Area Light Size
Sets the size of the given area light.


![Set Area Light Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/light/LNSetAreaLightSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/light/LN_set_area_light_size.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetAreaLightSizeNode.hx)

### Set Light Color
Sets the color of the given light.


![Set Light Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/light/LNSetLightColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/light/LN_set_light_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetLightColorNode.hx)

### Set Light Strength
Sets the strenght of the given light.


![Set Light Strength node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/light/LNSetLightStrengthNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/light/LN_set_light_strength.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetLightStrengthNode.hx)

### Set Spot Light Blend
Sets the blend of the given spot light.


![Set Spot Light Blend node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/light/LNSetSpotLightBlendNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/light/LN_set_spot_light_blend.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetSpotLightBlendNode.hx)

### Set Spot Light Size
Sets the size of the given spot light.


![Set Spot Light Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/light/LNSetSpotLightSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/light/LN_set_spot_light_size.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetSpotLightSizeNode.hx)

## Object
### Get Distance
Returns the euclidian distance between the two given objects.

**See also:**

- *For distance between two locations, use the `Distance` operator
        in the *[`Vector Math`](#vector-math)* node.*


![Get Distance node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetDistanceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_distance.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetDistanceNode.hx)

### Get Object By Uid
Searches for a object with this uid in the current active scene and returns it.


![Get Object By Uid node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetObjectByUidNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_by_uid.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetObjectByUidNode.hx)

### Get Object Child
Returns the child of the given object by the child object's name.


![Get Object Child node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetChildNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_child.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetChildNode.hx)

### Get Object Children
Returns the children of the given object.


![Get Object Children node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetChildrenNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_children.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetChildrenNode.hx)

### Get Object Mesh
Returns the mesh of the given object.


![Get Object Mesh node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetMeshNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_mesh.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetMeshNode.hx)

### Get Object Name
Returns the name of the given object.


![Get Object Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetNameNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetNameNode.hx)

### Get Object Offscreen
Returns if the given object is offscreen. Don't works if culling is disabled.


![Get Object Offscreen node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetObjectOffscreenNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_offscreen.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetObjectOffscreenNode.hx)

### Get Object Parent
Returns the direct parent (nearest in the hierarchy) of the given object.

**See also:**

- *[`Set Object Parent`](#set-object-parent)*


![Get Object Parent node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetParentNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_parent.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetParentNode.hx)

### Get Object Property
Returns the value of the given object property.

**See also:**

- *[`Set Object Property`](#set-object-property)*


![Get Object Property node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetPropertyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_property.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetPropertyNode.hx)

### Get Object Uid
Returns the uid of the given object.


![Get Object Uid node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetUidNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_uid.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetUidNode.hx)

### Get Object Visible
Returns whether the given object or its visual components are visible.

**See also:**

- *[`Set Object Visible`](#set-object-visible)*


![Get Object Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetVisibleNode.hx)

### Get Object by Name
Searches for a object that uses the given name in the current active scene and returns it.


![Get Object by Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNGetObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_get_object_by_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetObjectNode.hx)

### Mesh
Stores the given mesh as a variable.


![Mesh node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNMeshNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_mesh.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MeshNode.hx)

### Object
Stores the given object as a variable.


![Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ObjectNode.hx)

### Raycast Closest Object
it takes an objects array and returns true of false if at least one of those objects is touched at screen (x, y), the object that is touched and the (x,y, z) position of that touch if returned


![Raycast Closest Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNRaycastClosestObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_raycast_closest_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RaycastClosestObjectNode.hx)

### Raycast Object
it takes an object and returns true or false if the object is touched at screen (x, y) and the (x,y, z) position of that touch if returned


![Raycast Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNRaycastObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_raycast_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RaycastObjectNode.hx)

### Remove Object
This node will remove a scene object or a scene object and its children.


![Remove Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNRemoveObjectNode.jpg)

**Inputs:**

- `Object`: Scene object to remove.
- `Remove Children`: Remove scene object's children too.
- `Keep Children Transforms`: Scene object's children will maintain current transforms when the scene object is removed, else children transforms revert to scene origin transforms.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_remove_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveObjectNode.hx)

### Remove Object Parent
Removes the parent of the given object.


![Remove Object Parent node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNClearParentNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_remove_object_parent.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ClearParentNode.hx)

### Self Object
Returns the object that owns the trait.


![Self Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSelfNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_self_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SelfNode.hx)

### Set Object Mesh
Sets the mesh of the given object.


![Set Object Mesh node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetMeshNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_mesh.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMeshNode.hx)

### Set Object Name
Sets the name of the given object.


![Set Object Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetNameNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetNameNode.hx)

### Set Object Parent
Sets the direct parent (nearest in the hierarchy) of the given object.

**See also:**

- *[`Get Object Parent`](#get-object-parent)*


![Set Object Parent node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetParentNode.jpg)

**Inputs:**

- `Object`: Object to be parented.
- `Parent`: New parent object. Use `Get Scene Root` node to unparent object.
- `Keep Transform`: Keep transform after unparenting from old parent
- `Parent Inverse`: Preserve object transform after parenting to new object.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_parent.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetParentNode.hx)

### Set Object Property
Sets the value of the given object property.

This node can be used to share variables between different traits. If the trait(s) you want to access the variable with are on different objects, use the *[`Global Object`](#global-object)* node to store the data. Every trait can access this one.

**See also:**

- *[`Get Object Property`](#get-object-property)*


![Set Object Property node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetPropertyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_property.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetPropertyNode.hx)

### Set Object Shape Key
Sets shape key value of the object


![Set Object Shape Key node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetObjectShapeKeyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_shape_key.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetObjectShapeKeyNode.hx)

### Set Object Visible
Sets whether the given object is visible.

**See also:**

- *[`Get Object Visible`](#get-object-visible)*


![Set Object Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSetVisibleNode.jpg)

**Inputs:**

- `Object`: Object whose property to be set.
- `Visible`: Visibility.
- `Children`: Set the visibility of the children too. Visibility is set only to the immediate children.
- `Recursive`: If enabled, visibility of all the children in the tree is set. Ignored if `Children` is disabled.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_set_object_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetVisibleNode.hx)

### Spawn Object
Spawns the given object if present in the current active scene. The spawned object has the same name of its instance, but they are treated as different objects.


![Spawn Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSpawnObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_spawn_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SpawnObjectNode.hx)

### Spawn Object By Name
Spawns an object bearing the given name, even if not present in the active scene


![Spawn Object By Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/object/LNSpawnObjectByNameNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/object/LN_spawn_object_by_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SpawnObjectByNameNode.hx)

## Scene
### Add Object to Collection
Add Object to a collection.


![Add Object to Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNAddObjectToGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_add_object_to_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AddObjectToGroupNode.hx)

### Collection
Returns the objects of the given collection as an array.

**See also:**

- *[`Get Collection`](#get-collection)*


![Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GroupNode.hx)

### Create Collection
Creates a collection.


![Create Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNAddGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_create_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AddGroupNode.hx)

### Get Collection
Searches for a collection of objects with the given name and outputs the collection's objects as an array, if found.

**See also:**

- *[`Collection`](#collection)*


![Get Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNGetGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_get_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetGroupNode.hx)

### Get Object Collection
Get Object collection.


![Get Object Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNGetObjectGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_get_object_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetObjectGroupNode.hx)

### Get Scene Active
Returns the active scene.


![Get Scene Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNActiveSceneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_get_scene_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ActiveSceneNode.hx)

### Get Scene Root
Returns the root object of the current scene.


![Get Scene Root node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNSceneRootNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_get_scene_root.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SceneRootNode.hx)

### Global Object
Gives access to a global object which can be used to share information between different traits.


![Global Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNGlobalObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_global_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GlobalObjectNode.hx)

### Remove Collection
Removes the given collection from the scene.


![Remove Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNRemoveGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_remove_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveGroupNode.hx)

### Remove Object from Collection
Remove Object from a collection.


![Remove Object from Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNRemoveObjectFromGroupNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_remove_object_from_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveObjectFromGroupNode.hx)

### Remove Scene Active
Removes the active scene.


![Remove Scene Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNRemoveActiveSceneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_remove_scene_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveActiveSceneNode.hx)

### Set Scene Active
Sets the active scene.


![Set Scene Active node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNSetSceneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_set_scene_active.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetSceneNode.hx)

### Spawn Collection
Spawns a new instance of the selected `collection` from the given `scene`. If the `scene` is empty or null, the current active scene is used. Each spawned instance has an empty owner object to control the instance as a whole (like Blender uses it for collection instances).


![Spawn Collection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNSpawnCollectionNode.jpg)

**Inputs:**

- `Scene`: Scene in which the collection belongs.
- `Collection`: Collection to be spawned.
- `In`: activates the node.
- `Transform`: the transformation of the instance that should be spawned. Please note that the collection's instance offset is also taken into account.

**Outputs:**

- `Out`: activated when a collection instance was spawned. It is not activated when no collection is selected.
- `Top-Level Objects`: all objects in the last spawned collection that are direct children of the owner object of the collection's instance.
- `All Objects`: all objects in the last spawned collection.
- `Owner Object`: The owning object of the last spawned collection's instance.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_spawn_collection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SpawnCollectionNode.hx)

### Spawn Scene
Spawns the given scene.


![Spawn Scene node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/scene/LNSpawnSceneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/scene/LN_spawn_scene.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SpawnSceneNode.hx)

## Trait
### Add Trait to Object
Adds trait to the given object.


![Add Trait to Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNAddTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_add_trait_to_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/AddTraitNode.hx)

### Get Object Trait
Searches for a trait with the specified name which is applied to the given object and returns that trait.


![Get Object Trait node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNGetTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_get_object_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetTraitNode.hx)

### Get Object Traits
Returns all traits from the given object.


![Get Object Traits node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNGetObjectTraitsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_get_object_traits.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetObjectTraitsNode.hx)

### Get Trait Name
Returns the name and the class type of the given trait.


![Get Trait Name node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNGetTraitNameNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_get_trait_name.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetTraitNameNode.hx)

### Get Trait Paused
Returns whether the given trait is paused.


![Get Trait Paused node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNGetTraitPausedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_get_trait_paused.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetTraitPausedNode.hx)

### Pause Trait (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Trait Paused`](#set-trait-paused). 

Pauses the given trait.


![Pause Trait (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNPauseTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_pause_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PauseTraitNode.hx)

### Remove Trait
Removes the given trait.


![Remove Trait node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNRemoveTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_remove_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveTraitNode.hx)

### Remove Trait from Object
Remove trait from the given object.


![Remove Trait from Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNRemoveTraitObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_remove_trait_from_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveTraitObjectNode.hx)

### Resume Trait (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Trait Paused`](#set-trait-paused). 

Resumes the given trait.


![Resume Trait (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNResumeTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_resume_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ResumeTraitNode.hx)

### Self Trait
Returns the trait that owns this node.


![Self Trait node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNSelfTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_self_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SelfTraitNode.hx)

### Set Trait Paused
Sets the paused state of the given trait.


![Set Trait Paused node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNSetTraitPausedNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_set_trait_paused.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetTraitPausedNode.hx)

### Trait
Stores the given trait as a variable. If the trait was not found or was not exported, an error is thrown ([more information](https://github.com/armory3d/armory/wiki/troubleshooting#trait-not-exported)).


![Trait node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/trait/LNTraitNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/trait/LN_trait.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TraitNode.hx)

## Network
### Close Connection
Close connection on the network


![Close Connection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkCloseConnectionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_close_connection.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkCloseConnectionNode.hx)

### Create Client
Network client to connect to an existing host


![Create Client node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkClientNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_client.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkClientNode.hx)

### Create Host
Network host for other clients to connect


![Create Host node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkHostNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_host.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkHostNode.hx)

### Host Close Client
Close a client from a host connection by ID


![Host Close Client node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkHostCloseClientNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_host_close_client.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkHostCloseClientNode.hx)

### Host Get IP
Return an IP from the ID of a connection


![Host Get IP node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkHostGetIpNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_host_get_ip.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkHostGetIpNode.hx)

### Http Request
Network Http Request


![Http Request node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkHttpRequestNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_http_request.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkHttpRequestNode.hx)

### Message Parser
Parses message type from data packet


![Message Parser node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkMessageParserNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_message_parser.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkMessageParserNode.hx)

### Network Event
Triggers an event from the network getting both message data and sender ID


![Network Event node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkEventNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_event.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkEventNode.hx)

### Open Connection
Open connection on the network


![Open Connection node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkOpenConnectionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_open.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkOpenConnectionNode.hx)

### Send Message
Send messages directly to a host as a client or to all of the network clients connected to a host send messages directly


![Send Message node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/network/LNNetworkSendMessageNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/network/LN_network_send_message.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/NetworkSendMessageNode.hx)

