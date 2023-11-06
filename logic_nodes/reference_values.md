# Logic Nodes Reference: *Values* nodes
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
- ***Values***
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

## Array
### Array Add
Adds the given value to the given array.


![Array Add node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayAddNode.jpg)

**Inputs:**

- `Array`: the array to manipulate.
- `Modify Original`: if `false`, the input array is copied before adding the value.
- `Unique Values`: if `true`, values may occur only once in that array (only primitive data types are supported).

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_add.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayAddNode.hx)

### Array Boolean
Stores an array of boolean elements as a variable.


![Array Boolean node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayBooleanNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_boolean.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayBooleanNode.hx)

### Array Color
Stores an array of color elements as a variable.


![Array Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayColorNode.hx)

### Array Compare
Compare arrays.


![Array Compare node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayCompareNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_compare.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayCompareNode.hx)

### Array Concat
Join arrays.


![Array Concat node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayConcatNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_concat.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayConcatNode.hx)

### Array Contains
Returns whether the given array contains the given value.


![Array Contains node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayInArrayNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_contains.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayInArrayNode.hx)

### Array Count
Returns an array with the item counts of the given array.


![Array Count node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayCountNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_count.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayCountNode.hx)

### Array Display
Returns the length of the given array.


![Array Display node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayDisplayNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_display.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayDisplayNode.hx)

### Array Distinct
Returns the Distinct and Duplicated items of the given array.


![Array Distinct node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayDistinctNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_distinct.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayDistinctNode.hx)

### Array Dynamic
Stores the given array as a variable.


![Array Dynamic node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayNode.hx)

### Array Filter
Returns the length of the given array.


![Array Filter node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayFilterNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_filter.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayFilterNode.hx)

### Array Float
Stores an array of float elements as a variable.


![Array Float node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayFloatNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_float.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayFloatNode.hx)

### Array Get
Returns the value of the given array at the given index.


![Array Get node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_get.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayGetNode.hx)

### Array Get Next
Returns the next value to be retrieve by looping the array.


![Array Get Next node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayGetNextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_get_next.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayGetNextNode.hx)

### Array Get Previous/Next
Returns the previous or next value to be retrieve by looping the array according to the boolean condition.


![Array Get Previous/Next node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayGetPreviousNextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_get_PreviousNext.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayGetPreviousNextNode.hx)

### Array Index
Returns the array index of the given value.


![Array Index node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayIndexNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_index.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayIndexNode.hx)

### Array Integer
Stores an array of integer elements as a variable.


![Array Integer node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayIntegerNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_integer.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayIntegerNode.hx)

### Array Length
Returns the length of the given array.


![Array Length node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayLengthNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_length.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayLengthNode.hx)

### Array Loop
Loops through each item of the given array.


![Array Loop node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayLoopNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_loop_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayLoopNode.hx)

### Array Object
Stores an array of object elements as a variable.


![Array Object node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayObjectNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_object.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayObjectNode.hx)

### Array Pop
Removes the last element of the given array.

**See also:**

- *[Haxe API](https://api.haxe.org/Array.html#pop)*


![Array Pop node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayPopNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_pop.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayPopNode.hx)

### Array Remove by Index
Removes the element from the given array by its index.

**See also:**

- *[`Array Remove by Value`](#array-remove-by-value)*


![Array Remove by Index node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayRemoveNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_remove_by_index.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayRemoveNode.hx)

### Array Remove by Value
Removes the element from the given array by its value.

**See also:**

- *[`Array Remove by Index`](#array-remove-by-index)*


![Array Remove by Value node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayRemoveValueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_remove_by_value.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayRemoveValueNode.hx)

### Array Resize
Resize the array to the given length. For more details, please take a look at the documentation of `Array.resize()` in the [Haxe API](https://api.haxe.org/Array.html#resize).


![Array Resize node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayResizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_resize.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayResizeNode.hx)

### Array Reverse
Reverse the items order of the array.


![Array Reverse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayReverseNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_reverse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayReverseNode.hx)

### Array Sample
Take a sample of n items from an array (boolean option to remove those items from original array)


![Array Sample node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArraySampleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_sample.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArraySampleNode.hx)

### Array Set
Sets the value of the given array at the given index.


![Array Set node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArraySetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_set.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArraySetNode.hx)

### Array Shift
Removes the first element of the given array.

**See also:**

- *[Haxe API](https://api.haxe.org/Array.html#shift)*


![Array Shift node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayShiftNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_shift.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayShiftNode.hx)

### Array Shuffle
Shuffle the items in the array and return a new array


![Array Shuffle node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayShuffleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_shuffle.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayShuffleNode.hx)

### Array Slice
Creates a shallow copy of the given array in the specified range.

**See also:**

- *[Haxe API](https://api.haxe.org/Array.html#slice)*


![Array Slice node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArraySliceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_slice.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArraySliceNode.hx)

### Array Sort
Sort the items order of the array by ascending or descending.


![Array Sort node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArraySortNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_sort.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArraySortNode.hx)

### Array Splice
Removes the given amount of elements from the given array.

**See also:**

- *[Haxe API](https://api.haxe.org/Array.html#splice)*


![Array Splice node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArraySpliceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_splice.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArraySpliceNode.hx)

### Array String
Stores an array of string elements as a variable.


![Array String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayStringNode.hx)

### Array Vector
Stores an array of vector elements as a variable.


![Array Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/array/LNArrayVectorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/array/LN_array_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ArrayVectorNode.hx)

## Map
### Clear Map
Clear Map


![Clear Map node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNClearMapNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_clear_map.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ClearMapNode.hx)

### Create Map
Create Map


![Create Map node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNCreateMapNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_create_map.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CreateMapNode.hx)

### Get Map Value
Get Map Value


![Get Map Value node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNGetMapValueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_get_map_value.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetMapValueNode.hx)

### Map Key Exists
Map Key Exists


![Map Key Exists node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNMapKeyExistsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_map_key_exists.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MapKeyExistsNode.hx)

### Map Loop
Map Loop


![Map Loop node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNMapLoopNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_map_loop.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MapLoopNode.hx)

### Remove Map Key
Remove Map Key


![Remove Map Key node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNRemoveMapKeyNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_remove_map_key.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RemoveMapKeyNode.hx)

### Set Map Value
Set Map Value


![Set Map Value node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/map/LNSetMapValueNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/map/LN_set_map_value.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetMapValueNode.hx)

## Math
### Bitwise Math
Perform bitwise math on integer values.


![Bitwise Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNBitwiseMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_bitwise_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BitwiseMathNode.hx)

### Clamp
Keeps the value inside the given bound.

**See also:**

- *[`Map Range`](#map-range)*


![Clamp node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNClampNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_clamp.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ClampNode.hx)

### Combine HSVA
Combines the given HSVA() components to a color value. If any input is `null`, the respective channel of the output color is set to `0.0`. formula from // https://stackoverflow.com/a/17243070


![Combine HSVA node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNCombineColorHSVNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_combine_hsv.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CombineColorHSVNode.hx)

### Combine RGBA
Combines the given RGBA (red, green, blue, and alpha) components to a color value. If any input is `null`, the respective channel of the output color is set to `0.0`.


![Combine RGBA node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNCombineColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_combine_rgb.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CombineColorNode.hx)

### Compare
Compares values.


![Compare node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNCompareNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_compare.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CompareNode.hx)

### Deg to Rad
Converts degrees to radians.


![Deg to Rad node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNDegToRadNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_deg_to_rad.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DegToRadNode.hx)

### Float Delta Interpolate
Linearly interpolate to a new value with specified interpolation `Rate`.


![Float Delta Interpolate node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNFloatDeltaInterpolateNode.jpg)

**Inputs:**

- `From`: Value to interpolate from.
- `To`: Value to interpolate to.
- `Delta Time`: Delta Time.
- `Rate`: Rate of interpolation.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_float_delta_interpolate.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/FloatDeltaInterpolateNode.hx)

### Key Interpolate Node
Linearly interpolate to 1.0 if input is true and interpolate to 0.0 if input is false.


![Key Interpolate Node node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNKeyInterpolateNode.jpg)

**Inputs:**

- `Key State`: Interpolate to 1.0 if true and 0.0 if false.
- `Init`: Initial value in the range 0.0 to 1.0.
- `Rate`: Rate of interpolation.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_key_interpolate.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/KeyInterpolateNode.hx)

### Map Range
Converts the given value from a range to another range.

**See also:**

- *[`Clamp`](#clamp)*


![Map Range node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMapRangeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_map_range.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MapRangeNode.hx)

### Math
Mathematical operations on values.


![Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MathNode.hx)

### Math Expression
Mathematical operations on values.


![Math Expression node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMathExpressionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_math_expression.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MathExpressionNode.hx)

### Math Term
Formula for symbolic Math


![Math Term node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMathTermNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_math_term.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MathTermNode.hx)

### Matrix Math
Multiplies matrices.


![Matrix Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMatrixMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_matrix_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MatrixMathNode.hx)

### Mix
Interpolates between the two given values.


![Mix node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNMixNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_mix.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MixNode.hx)

### Mix Vector
Interpolates between the two given vectors.


![Mix Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNVectorMixNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_mix_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorMixNode.hx)

### Quaternion Math
Mathematical operations on quaternions.


![Quaternion Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNQuaternionMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_quaternion_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/QuaternionMathNode.hx)

### Rad to Deg
Converts radians to degrees.


![Rad to Deg node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNRadToDegNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_rad_to_deg.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RadToDegNode.hx)

### Rotation Math
Mathematical operations on rotations.


![Rotation Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNRotationMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_rotation_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RotationMathNode.hx)

### Screen to World Space
Transforms the given screen coordinates into world coordinates.


![Screen to World Space node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNScreenToWorldSpaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_screen_to_world_space.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ScreenToWorldSpaceNode.hx)

### Separate HSVA
Splits the given color into its HSVA components (hue, saturation, value, and alpha). If the input color is `null`, the outputs are each set to `0.0`. formula from: https://axonflux.com/handy-rgb-to-hsl-and-rgb-to-hsv-color-model-c


![Separate HSVA node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNSeparateColorHSVNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_separate_hsv.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateColorHSVNode.hx)

### Separate Quaternion (do not use: quaternions sockets have been 
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Do not use quaternion sockets.

Splits the given quaternion into X, Y, Z and W.


![Separate Quaternion (do not use: quaternions sockets have been  node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNSeparateQuaternionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_separate_quaternion.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateQuaternionNode.hx)

### Separate RGBA
Splits the given color into its RGBA components (red, green, blue, and alpha). If the input color is `null`, the outputs are each set to `0.0`.


![Separate RGBA node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNSeparateColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_separate_rgb.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateColorNode.hx)

### Separate XYZ
Splits the given vector into X, Y and Z.


![Separate XYZ node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNSeparateVectorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_separate_xyz.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SeparateVectorNode.hx)

### Tween Float
Tween a float value.


![Tween Float node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNTweenFloatNode.jpg)

**Inputs:**

- `Start`: Start tweening
- `Stop`: Stop a tweening. tweening can be re-started via the `Start`input
- `From`: Tween start value
- `To`: Tween final value
- `Duration`: Duartion of the tween in seconds

**Outputs:**

- `Out`: Executed immidiately after `Start` or `Stop` is called
- `Tick`: Executed at every time step in the tween duration
- `Done`: Executed when tween is successfully completed. Not executed if tweening is stopped mid-way
- `Value`: Current tween value

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_tween_float.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TweenFloatNode.hx)

### Tween Rotation
Tween rotation.


![Tween Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNTweenRotationNode.jpg)

**Inputs:**

- `Start`: Start tweening
- `Stop`: Stop a tweening. tweening can be re-started via the `Start`input
- `From`: Tween start value
- `To`: Tween final value
- `Duration`: Duartion of the tween in seconds

**Outputs:**

- `Out`: Executed immidiately after `Start` or `Stop` is called
- `Tick`: Executed at every time step in the tween duration
- `Done`: Executed when tween is successfully completed. Not executed if tweening is stopped mid-way
- `Value`: Current tween value

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_tween_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TweenRotationNode.hx)

### Tween Transform
Tween Transform.


![Tween Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNTweenTransformNode.jpg)

**Inputs:**

- `Start`: Start tweening
- `Stop`: Stop a tweening. tweening can be re-started via the `Start`input
- `From`: Tween start value
- `To`: Tween final value
- `Duration`: Duartion of the tween in seconds

**Outputs:**

- `Out`: Executed immidiately after `Start` or `Stop` is called
- `Tick`: Executed at every time step in the tween duration
- `Done`: Executed when tween is successfully completed. Not executed if tweening is stopped mid-way
- `Value`: Current tween value

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_tween_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TweenTransformNode.hx)

### Tween Vector
Tween a vector value.


![Tween Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNTweenVectorNode.jpg)

**Inputs:**

- `Start`: Start tweening
- `Stop`: Stop a tweening. tweening can be re-started via the `Start`input
- `From`: Tween start value
- `To`: Tween final value
- `Duration`: Duartion of the tween in seconds

**Outputs:**

- `Out`: Executed immidiately after `Start` or `Stop` is called
- `Tick`: Executed at every time step in the tween duration
- `Done`: Executed when tween is successfully completed. Not executed if tweening is stopped mid-way
- `Value`: Current tween value

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_tween_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TweenVectorNode.hx)

### Vector Clamp
Clamp the vector's value inside the given range and return the result as a new vector.


![Vector Clamp node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNVectorClampToSizeNode.jpg)

**Options:**

- `Clamping Mode`: Whether to clamp the length of the vector or the value of each individual component.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_vector_clamp.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorClampToSizeNode.hx)

### Vector Math
Mathematical operations on vectors.


![Vector Math node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNVectorMathNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_vector_math.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorMathNode.hx)

### Vector Move Towards
Add a constant value to the given vector until it reach the target vector.


![Vector Move Towards node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNVectorMoveTowardsNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_vector_move_towards.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorMoveTowardsNode.hx)

### World to Screen Space
Transforms the given world coordinates into screen coordinates, using the active camera or a selected camera.


![World to Screen Space node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/math/LNWorldToScreenSpaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/math/LN_world_to_screen_space.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/WorldToScreenSpaceNode.hx)

## Random
### Random Boolean
Generates a random boolean.


![Random Boolean node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomBooleanNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_boolean.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomBooleanNode.hx)

### Random Choice
Choose a random value from a given array.


![Random Choice node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomChoiceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_choice.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomChoiceNode.hx)

### Random Color
Generates a random color.


![Random Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomColorNode.hx)

### Random Float
Generates a random float.


![Random Float node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomFloatNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_float.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomFloatNode.hx)

### Random Integer
Generates a random integer.


![Random Integer node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomIntegerNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_integer.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomIntegerNode.hx)

### Random Output
Activate a random output when the input is activated.


![Random Output node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomOutputNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_output.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomOutputNode.hx)

### Random String
Generate a random string based on a provided characters list.


![Random String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomStringNode.jpg)

**Inputs:**

- `Length`: The length of the string to generate. If the length is 0 or negative, an empty string is returned.
- `Characters`: A string containing the characters from which the random generator can choose. For each letter in the output, the generator randomly samples a character in the input string, so the more often a character occurs in the input, the higher is its chance of appearance in each letter of the result. For example, if you provide `aaab` as a character string, approximately 75% percent of the characters in all generated strings are `a`, the remaining 25% are `b`.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomStringNode.hx)

### Random Vector
Generates a random vector.


![Random Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/random/LNRandomVectorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/random/LN_random_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RandomVectorNode.hx)

## String
### Concatenate String
Concatenates the given string.


![Concatenate String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNConcatenateStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_concatenate_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ConcatenateStringNode.hx)

### Parse Float
Returns the floats that are in the given string.


![Parse Float node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNParseFloatNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_parse_float.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ParseFloatNode.hx)

### Parse Int
Returns the Ints that are in the given string.


![Parse Int node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNParseIntNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_parse_int.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ParseIntNode.hx)

### Split String
Splits the given string.


![Split String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNSplitStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_split_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SplitStringNode.hx)

### String
Stores the given string as a variable.


![String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/StringNode.hx)

### String Case
Changes the given string case.


![String Case node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNCaseStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_string_case.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CaseStringNode.hx)

### String Contains
Returns whether the given string contains a given part.


![String Contains node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNContainsStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_string_contains.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ContainsStringNode.hx)

### String Length
Returns the length of the given string.


![String Length node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNLengthStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_string_length.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LengthStringNode.hx)

### String Replace
Replace all ocurrences of string to find in the input String


![String Replace node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNStringReplaceNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_string_replace.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/StringReplaceNode.hx)

### Sub String
Returns a part of the given string.


![Sub String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/string/LNSubStringNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/string/LN_sub_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SubStringNode.hx)

## Variable
### Boolean
Stores the given boolean as a variable. A boolean value has just two states: `true` and `false`.


![Boolean node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNBooleanNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_boolean.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BooleanNode.hx)

### Color
Stores the given color as a variable.


![Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorNode.hx)

### Dynamic
Stores the given dynamic value (a value with an arbitrary type) as a variable.


![Dynamic node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNDynamicNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_dynamic.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DynamicNode.hx)

### Float
Stores the given float as a variable. If the set float value has more than 3 decimal places, the displayed value in the node will be rounded, but when you click on it you can still edit the exact value which will be used in the game as well.


![Float node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNFloatNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_float.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/FloatNode.hx)

### Integer
Stores the given integer (a whole number) as a variable.


![Integer node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNIntegerNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_integer.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/IntegerNode.hx)

### Mask
TO DO.


![Mask node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNMaskNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_mask.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/MaskNode.hx)

### Quaternion (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Do not use quaternion sockets.

TO DO.


![Quaternion (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNQuaternionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_quaternion.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/QuaternionNode.hx)

### Retain Value
Retains the input value.


![Retain Value node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNRetainValueNode.jpg)

**Inputs:**

- `Retain`: Retains the value when exeuted.
- `Value`: The value that should be retained.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_retain_value.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RetainValueNode.hx)

### Rotation
A rotation, created from one of its possible mathematical representations


![Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RotationNode.hx)

### Scene
Stores the given scene as a variable.


![Scene node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNSceneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_scene.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SceneNode.hx)

### Set Variable
Sets the value of the given variable.


![Set Variable node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNSetVariableNode.jpg)

**Inputs:**

- `Variable`: this socket must be connected to a variable node (recognized by the little dot inside the socket). The value that is stored inside the connected node is changed upon activation.
- `Value`: the value that should be written into the variable.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_set_variable.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetVariableNode.hx)

### Transform
Stores the location, rotation and scale values as a transform.


![Transform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNTransformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_transform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/TransformNode.hx)

### Vector
Stores the given 3D vector as a variable.


![Vector node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/variable/LNVectorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/variable/LN_vector.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/VectorNode.hx)

