# Logic Nodes Reference: *Graphics* nodes
*This reference was generated automatically. Please do not edit the page directly, instead change the docstrings of the nodes in their [Python files](https://github.com/armory3d/armory/tree/master/blender/arm/logicnode) or the [generator script](https://github.com/armory3d/armory_tools/blob/master/make_node_reference.py) and [open a pull request](https://github.com/armory3d/armory/wiki/contribute#creating-a-pull-request). Thank you for contributing!*

*This reference was built for **Armory 2021.12**.*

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
- **Motion**
  - [Animation](https://github.com/armory3d/armory/wiki/reference_motion#animation)
  - [Navmesh](https://github.com/armory3d/armory/wiki/reference_motion#navmesh)
  - [Transform](https://github.com/armory3d/armory/wiki/reference_motion#transform)
  - [Physics](https://github.com/armory3d/armory/wiki/reference_motion#physics)
- **Values**
  - [Array](https://github.com/armory3d/armory/wiki/reference_values#array)
  - [Math](https://github.com/armory3d/armory/wiki/reference_values#math)
  - [Random](https://github.com/armory3d/armory/wiki/reference_values#random)
  - [String](https://github.com/armory3d/armory/wiki/reference_values#string)
  - [Variable](https://github.com/armory3d/armory/wiki/reference_values#variable)
- ***Graphics***
  - [Canvas](https://github.com/armory3d/armory/wiki/reference_graphics#canvas)
  - [Postprocess](https://github.com/armory3d/armory/wiki/reference_graphics#postprocess)
  - [Renderpath](https://github.com/armory3d/armory/wiki/reference_graphics#renderpath)
- **Sound**
  - [Sound](https://github.com/armory3d/armory/wiki/reference_sound#sound)
- **Misc**
  - [Miscellaneous](https://github.com/armory3d/armory/wiki/reference_misc#miscellaneous)
  - [Layout](https://github.com/armory3d/armory/wiki/reference_misc#layout)

## Canvas
Note: To get the canvas, be sure that the node(s) and the canvas (UI) is attached to the same object.

### Get Canvas Checkbox
Returns whether the given UI checkbox is checked.


![Get Canvas Checkbox node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetCheckboxNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_checkbox.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetCheckboxNode.hx)

### Get Canvas Input Text
Returns the input text of the given UI element.


![Get Canvas Input Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetInputTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_input_text.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetInputTextNode.hx)

### Get Canvas Location
Returns the location of the given UI element (pixels).


![Get Canvas Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_location.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetLocationNode.hx)

### Get Canvas Position
TO DO.


![Get Canvas Position node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetPositionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_position.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetPositionNode.hx)

### Get Canvas Progress Bar
Returns the value of the given UI progress bar.


![Get Canvas Progress Bar node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetPBNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_progress_bar.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetPBNode.hx)

### Get Canvas Rotation
Returns the rotation of the given UI element.


![Get Canvas Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetRotationNode.hx)

### Get Canvas Scale
Returns the scale of the given UI element.


![Get Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetScaleNode.hx)

### Get Canvas Slider
Returns the value of the given UI slider.


![Get Canvas Slider node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetSliderNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_slider.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetSliderNode.hx)

### Get Canvas Visible
Returns whether the given UI element is visible.


![Get Canvas Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_canvas_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasGetVisibleNode.hx)

### Get Global Canvas Font Size
Returns the font size of the entire UI Canvas.


![Get Global Canvas Font Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNGetGlobalCanvasFontSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_global_canvas_font_size.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/GetGlobalCanvasFontSizeNode.hx)

### Get Global Canvas Scale
Returns the scale of the entire UI Canvas.


![Get Global Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNGetGlobalCanvasScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_get_global_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/GetGlobalCanvasScaleNode.hx)

### On Canvas Element
Activates the output whether an action over the given UI element is done.


![On Canvas Element node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNOnCanvasElementNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_on_canvas_element.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/OnCanvasElementNode.hx)

### Set Canvas Asset
Sets the asset of the given UI element.


![Set Canvas Asset node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetAssetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_asset.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetAssetNode.hx)

### Set Canvas Checkbox
Sets the state of the given UI checkbox.


![Set Canvas Checkbox node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetCheckBoxNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_checkbox.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetCheckBoxNode.hx)

### Set Canvas Location
Sets the location of the given UI element.


![Set Canvas Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_location.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetLocationNode.hx)

### Set Canvas Progress Bar
Sets the value of the given UI progress bar.


![Set Canvas Progress Bar node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetPBNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_progress_bar.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetPBNode.hx)

### Set Canvas Progress Bar Color
Sets the color of the given UI element.


![Set Canvas Progress Bar Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetProgressBarColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_progress_bar_color.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetProgressBarColorNode.hx)

### Set Canvas Rotation
Sets the rotation of the given UI element.


![Set Canvas Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetRotationNode.hx)

### Set Canvas Scale
Sets the scale of the given UI element.


![Set Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetScaleNode.hx)

### Set Canvas Slider
Sets the value of the given UI slider.


![Set Canvas Slider node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetSliderNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_slider.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetSliderNode.hx)

### Set Canvas Text
Sets the text of the given UI element.


![Set Canvas Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_text.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetTextNode.hx)

### Set Canvas Text Color
Sets the color of the given UI element.


![Set Canvas Text Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetTextColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_text_color.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetTextColorNode.hx)

### Set Canvas Visible
Sets whether the given UI element is visibile.


![Set Canvas Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_canvas_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CanvasSetVisibleNode.hx)

### Set Global Canvas Font Size
Sets the font size of the entire UI Canvas.


![Set Global Canvas Font Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNSetGlobalCanvasFontSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_global_canvas_font_size.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SetGlobalCanvasFontSizeNode.hx)

### Set Global Canvas Scale
Sets the scale of the entire UI Canvas.


![Set Global Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNSetGlobalCanvasScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/canvas/LN_set_global_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SetGlobalCanvasScaleNode.hx)

## Postprocess
### Colorgrading Get Global
TO DO.


![Colorgrading Get Global node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetGlobalNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_get_global_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingGetGlobalNode.hx)

### Colorgrading Get Highlight
TO DO.


![Colorgrading Get Highlight node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetHighlightNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_get_highlight_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingGetHighlightNode.hx)

### Colorgrading Get Midtone
TO DO.


![Colorgrading Get Midtone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetMidtoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_get_midtone_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingGetMidtoneNode.hx)

### Colorgrading Get Shadow
TO DO.


![Colorgrading Get Shadow node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetShadowNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_get_shadow_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingGetShadowNode.hx)

### Colorgrading Set Global
TO DO.


![Colorgrading Set Global node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetGlobalNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_set_global_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingSetGlobalNode.hx)

### Colorgrading Set Highlight
TO DO.


![Colorgrading Set Highlight node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetHighlightNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_set_highlight_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingSetHighlightNode.hx)

### Colorgrading Set Midtone
TO DO.


![Colorgrading Set Midtone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetMidtoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_set_midtone_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingSetMidtoneNode.hx)

### Colorgrading Set Shadow
TO DO.


![Colorgrading Set Shadow node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetShadowNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_colorgrading_set_shadow_node.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ColorgradingSetShadowNode.hx)

### Get Bloom Settings
Returns the bloom post-processing settings.


![Get Bloom Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNBloomGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_bloom_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/BloomGetNode.hx)

### Get CA Settings
Returns the chromatic aberration post-processing settings.


![Get CA Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNChromaticAberrationGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_ca_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ChromaticAberrationGetNode.hx)

### Get Camera Post Process
Returns the post-processing effects of a camera.


![Get Camera Post Process node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNCameraGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_camera_post_process.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CameraGetNode.hx)

### Get Lenstexture Settings
Returns the lens texture settings.


![Get Lenstexture Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLenstextureGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_lenstexture_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/LenstextureGetNode.hx)

### Get SSAO Settings
Returns the SSAO post-processing settings.


![Get SSAO Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSAOGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_ssao_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SSAOGetNode.hx)

### Get SSR Settings
Returns the SSR post-processing settings.


![Get SSR Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSRGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_get_ssr_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SSRGetNode.hx)

### Set Bloom Settings
Set the bloom post-processing settings.


![Set Bloom Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNBloomSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_set_bloom_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/BloomSetNode.hx)

### Set CA Settings
Set the chromatic aberration post-processing settings.


![Set CA Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNChromaticAberrationSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_set_ca_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/ChromaticAberrationSetNode.hx)

### Set Camera Post Process
Set the post-processing effects of a camera.


![Set Camera Post Process node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNCameraSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_set_camera_post_process.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/CameraSetNode.hx)

### Set Lenstexture
Set the lens texture settings.


![Set Lenstexture node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLenstextureSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_lenstexture_set.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/LenstextureSetNode.hx)

### Set SSAO Settings
Set the SSAO post-processing settings.


![Set SSAO Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSAOSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_set_ssao_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SSAOSetNode.hx)

### Set SSR Settings
Set the SSR post-processing settings.


![Set SSR Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSRSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/postprocess/LN_set_ssr_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SSRSetNode.hx)

## Renderpath
### Set MSAA Quality
Sets the MSAA quality.


![Set MSAA Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpMSAANode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/renderpath/LN_set_msaa_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/RpMSAANode.hx)

### Set Post Process Quality
Sets the post process quality.


![Set Post Process Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpConfigNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/renderpath/LN_set_post_process_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/RpConfigNode.hx)

### Set SSAA Quality
Sets the supersampling quality.


![Set SSAA Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpSuperSampleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/renderpath/LN_set_ssaa_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/RpSuperSampleNode.hx)

### Set Shader Uniform
Set a global shader uniform value.


![Set Shader Uniform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNSetShaderUniformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/renderpath/LN_set_shader_uniform.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/SetShaderUniformNode.hx)

### Set Shadows Quality
Sets the shadows quality.


![Set Shadows Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpShadowQualityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/master/blender/arm/logicnode/renderpath/LN_set_shadows_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/master/Sources/armory/logicnode/RpShadowQualityNode.hx)

