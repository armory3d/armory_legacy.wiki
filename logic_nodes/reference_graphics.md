# Logic Nodes Reference: *Graphics* nodes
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
- ***Graphics***
  - [Draw](https://github.com/armory3d/armory/wiki/reference_graphics#draw)
  - [Canvas](https://github.com/armory3d/armory/wiki/reference_graphics#canvas)
  - [Postprocess](https://github.com/armory3d/armory/wiki/reference_graphics#postprocess)
  - [Renderpath](https://github.com/armory3d/armory/wiki/reference_graphics#renderpath)
- **Sound**
  - [Sound](https://github.com/armory3d/armory/wiki/reference_sound#sound)
- **Misc**
  - [Miscellaneous](https://github.com/armory3d/armory/wiki/reference_misc#miscellaneous)
  - [Layout](https://github.com/armory3d/armory/wiki/reference_misc#layout)

## Draw
### Draw Arc
Draws an arc (part of a circle).

**See also:**

- *[`kha.graphics2.GraphicsExtension.drawArc()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#drawArc).*
- *[`kha.graphics2.GraphicsExtension.fillArc()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#fillArc).*


![Draw Arc node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawArcNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the arc on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the arc.
- `Filled`: Whether the arc is filled or only the outline is drawn.
- `Strength`: The line strength if the arc is not filled.
- `Segments`: How many line segments should be used to draw the arc. 0 (default) = automatic.
- `Center X/Y`: The position of the arc's center, in pixels from the top left corner.
- `Radius`: The radius of the arc in pixels.
- `Start Angle/End Angle`: The angles in radians where the arc starts/ends, starting right of the arc's center.
- `Exterior Angle`: Whether the angles describe an exterior angle.

**Outputs:**

- `Out`: Activated after the arc has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_arc.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawArcNode.hx)

### Draw Camera
Renders the scene from the view of specified cameras and draws the render targets to the screen.


![Draw Camera node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawCameraNode.jpg)

**Inputs:**

- `Start`: Evaluate the inputs and start drawing the camera render targets.
- `Stop`: Stops the rendering and drawing of the camera render targets.
- `Camera`: The camera from which to render.
- `X/Y`: Position where the camera's render target is drawn, in pixels from the top left corner.
- `Width/Height`: Size of the camera's render target in pixels.

**Outputs:**

- `On Start`: Activated after the `Start` input has been activated.
- `On Stop`: Activated after the `Stop` input has been activated.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_camera.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawCameraNode.hx)

### Draw Camera to Texture
Renders the scene from the view of a specified camera and draws its render target to the diffuse texture of the given material.


![Draw Camera to Texture node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawCameraTextureNode.jpg)

**Inputs:**

- `Start`: Evaluate the inputs and start drawing the camera render target.
- `Stop`: Stops the rendering and drawing of the camera render target.
- `Camera`: The camera from which to render.
- `Object`: Object of which to choose the material in the `Material Slot` input.
- `Material Slot`: Index of the material slot of which the diffuse texture is replaced with the camera's render target.

**Outputs:**

- `On Start`: Activated after the `Start` input has been activated.
- `On Stop`: Activated after the `Stop` input has been activated.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_camera_texture.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawCameraTextureNode.hx)

### Draw Circle
Draws a circle.

**See also:**

- *[`kha.graphics2.GraphicsExtension.drawCircle()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#drawCircle).*
- *[`kha.graphics2.GraphicsExtension.fillCircle()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#fillCircle).*


![Draw Circle node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawCircleNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the circle on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the circle.
- `Filled`: Whether the circle is filled or only the outline is drawn.
- `Strength`: The line strength if the circle is not filled.
- `Segments`: How many line segments should be used to draw the circle. 0 (default) = automatic.
- `Center X/Y`: The position of the circle's center, in pixels from the top left corner.
- `Radius`: The radius of the circle in pixels.

**Outputs:**

- `Out`: Activated after the circle has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_circle.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawCircleNode.hx)

### Draw Curve
Draws a cubic bezier curve with two control points.

**See also:**

- *[`kha.graphics2.GraphicsExtension.drawCubicBezier()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#drawCubicBezier).*


![Draw Curve node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawCurveNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the curve on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the curve.
- `Strength`: The line strength.
- `Segments`: How many line segments should be used to draw the curve.
- `Start Point X/Y`: The position of starting point of the curve, in pixels from the top left corner.
- `Control Point 1/2 X/Y`: The position of control points of the curve, in pixels from the top left corner.
- `End Point X/Y`: The position of end point of the curve, in pixels from the top left corner.

**Outputs:**

- `Out`: Activated after the curve has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_curve.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawCurveNode.hx)

### Draw Ellipse
Draws an ellipse.

**See also:**

- *[`kha.graphics2.GraphicsExtension.drawCircle()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#drawCircle).*
- *[`kha.graphics2.GraphicsExtension.fillCircle()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#fillCircle).*


![Draw Ellipse node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawEllipseNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the ellipse on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the ellipse.
- `Filled`: Whether the ellipse is filled or only the outline is drawn.
- `Strength`: The line strength if the ellipse is not filled.
- `Segments`: How many line segments should be used to draw the ellipse. 0 (default) = automatic.
- `Center X/Y`: The position of the ellipse's center in pixels.
- `Width`: Width of the ellipse in pixels.
- `Height`: Height of the ellipse in pixels.
- `Angle`: Rotation angle in radians. Rotation is clockwise.

**Outputs:**

- `Out`: Activated after the circle has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_ellipse.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawEllipseNode.hx)

### Draw Image
Draws an image.

**See also:**

- *[`kha.graphics2.Graphics.drawImage()`](http://kha.tech/api/kha/graphics2/Graphics.html#drawImage).*


![Draw Image node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawImageNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the image on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Image`: The filename of the image.
- `Color`: The color that the image's pixels are multiplied with.
- `Left/Center/Right`: Horizontal anchor point of the image. 0 = Left, 1 = Center, 2 = Right
- `Top/Middle/Bottom`: Vertical anchor point of the image. 0 = Top, 1 = Middle, 2 = Bottom
- `X/Y`: Position of the anchor point in pixels.
- `Width/Height`: Size of the image in pixels.
- `Angle`: Rotation angle in radians. Image will be rotated cloclwiswe at the anchor point.

**Outputs:**

- `Out`: Activated after the image has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_image.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawImageNode.hx)

### Draw Image Sequence
Draws a sequence of image (images changing over time). The file names of images used in a sequence need to follow a certain pattern: `<prefix><frame-index>.<extension>`, `<prefix>` is an arbitrary filename that must be constant for the entire sequence, `<frame-index>` corresponds to the frame number of the image in the sequence. `<extension>` is the file extension (without a period ".").

Image file names for a valid 2-frame sequence would for example look like this:

``` myImage1.png myImage2.png ```


![Draw Image Sequence node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawImageSequenceNode.jpg)

**Inputs:**

- `Start`: Evaluate the image filenames and start the sequence. If the sequence is currently running, nothing happens. If the sequence has finished and `Loop` is false, this input restarts the sequence.
- `Stop`: Stops the sequence and its drawing.
- `Image File Prefix`: See `<prefix>` above.
- `Image File Extension`: See `<extension>` above.
- `Color`: The color that the pixels of the images are multiplied with.
- `X/Y`: Position of the images, in pixels from the top left corner.
- `Width/Height`: Size of the images in pixels. The images grow towards the bottom right corner.
- `Start Index`: The first `<frame-index>` of the sequence (inclusive).
- `End Index`: The last `<frame-index>` of the sequence (inclusive).
- `Frame Duration`: Duration of a frame in seconds.
- `Loop`: Whether the sequence starts again from the first frame after the last frame.
- `Wait For Load`: If true, start the sequence only after all image files have been loaded. If false, the sequence starts immediately, but images that are not yet loaded are not rendered.

**Outputs:**

- `On Start`: Activated after the sequence has started. This output is influenced by the `Wait For Load` input.
- `On Stop`: Activated if the sequence ends or the `Stop` input is activated. This is not activated when the sequence restarts due to looping.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_image_sequence.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawImageSequenceNode.hx)

### Draw Line
Draws a line.

**See also:**

- *[`kha.graphics2.Graphics.drawLine()`](http://kha.tech/api/kha/graphics2/Graphics.html#drawLine).*


![Draw Line node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawLineNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the line on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the line.
- `Strength`: The line strength.
- `X1/Y1/X2/Y2`: The position of line's two end points, in pixels from the top left corner.

**Outputs:**

- `Out`: Activated after the line has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_line.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawLineNode.hx)

### Draw Polygon
Draws a polygon.

**See also:**

- *[`kha.graphics2.GraphicsExtension.drawPolygon()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#drawPolygon).*
- *[`kha.graphics2.GraphicsExtension.fillPolygon()`](http://kha.tech/api/kha/graphics2/GraphicsExtension.html#fillPolygon).*


![Draw Polygon node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawPolygonNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the polygon on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the polygon.
- `Filled`: Whether the polygon is filled or only the outline is drawn.
- `Strength`: The line strength if the polygon is not filled.
- `Origin X/Origin Y`: The origin position of the polygon, in pixels from the top left corner. This position is added to all other points, so they are defined relative to this position.
- `Xn/Yn`: The position of polygon's points, in pixels from `Origin X`/`Origin Y`.

**Outputs:**

- `Out`: Activated after the polygon has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_polygon.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawPolygonNode.hx)

### Draw Rect
Draws a rectangle.

**See also:**

- *[`kha.graphics2.Graphics.drawRect()`](http://kha.tech/api/kha/graphics2/Graphics.html#drawRect).*
- *[`kha.graphics2.Graphics.fillRect()`](http://kha.tech/api/kha/graphics2/Graphics.html#fillRect).*


![Draw Rect node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawRectNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the rectangle on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the rectangle.
- `Filled`: Whether the rectangle is filled or only the outline is drawn.
- `Strength`: The line strength if the rectangle is not filled.
- `Left/Center/Right`: Horizontal anchor point of the rectangel. 0 = Left, 1 = Center, 2 = Right
- `Top/Middle/Bottom`: Vertical anchor point of the rectangel. 0 = Top, 1 = Middle, 2 = Bottom
- `X/Y`: Position of the anchor point in pixels.
- `Width/Height`: Size of the rectangle in pixels.
- `Angle`: Rotation angle in radians. Rectangle will be rotated cloclwiswe at the anchor point.

**Outputs:**

- `Out`: Activated after the rectangle has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_rect.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawRectNode.hx)

### Draw String
Draws a string.

**See also:**

- *[`kha.graphics2.Graphics.drawString()`](http://kha.tech/api/kha/graphics2/Graphics.html#drawString).*


![Draw String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawStringNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the string on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `String`: The string to draw.
- `Font File`: The filename of the font (including the extension). If empty and Zui is _enabled_, the default font is used. If empty and Zui is _disabled_, nothing is rendered.
- `Font Size`: The size of the font in pixels.
- `Color`: The color of the string.
- `X/Y`: Position of the string, in pixels from the top left corner.

**Outputs:**

- `Out`: Activated after the string has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawStringNode.hx)

### Draw Text Area String
Draws a string.

**See also:**

- *[`kha.graphics2.Graphics.drawString()`](http://kha.tech/api/kha/graphics2/Graphics.html#drawString).*


![Draw Text Area String node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawTextAreaStringNode.jpg)

**Inputs:**

- `Length`: length of the text area string can be determined by the amount of lines desired or the amount of characters in a line.
- `Draw`: Activate to draw the string on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `String`: The string to draw as a text area.
- `Font File`: The filename of the font (including the extension). If empty and Zui is _enabled_, the default font is used. If empty and Zui is _disabled_, nothing is rendered.
- `Font Size`: The size of the font in pixels.
- `Color Font`: The color of the string, supports alpha.
- `Color Background`: The color background of the text area, supports alpha, if no color is wanted used alpha 0.
- `X/Y`: Position of the string, in pixels from the top left corner.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_Text_Area_string.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawTextAreaStringNode.hx)

### Draw To Material Image
Sets the image render target to draw to. The render target must be created using the `Create Render Target Node` first.

**See also:**

- *[`Create Render Target Node`](#create-render-target-node)*


![Draw To Material Image node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawToMaterialImageNode.jpg)

**Inputs:**

- `In`: Executes a 2D draw sequence connected to this node
- `Object`: Object whose material image should be drawn to. Use `Get Scene Root` node to draw globally (all objects that share this image, and not per-object).
- `Material`: Material whose image to be drawn to.
- `Node`: Name of the parameter.
- `Clear Image`: Clear the image before drawing to it

**Outputs:**

- `Out`: Action output to be connected to other Draw Nodes
- `Width`: Width of the image
- `Height`: Height of the image

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_to_material_image.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawToMaterialImageNode.hx)

### Draw Triangle
Draws a triangle.

**See also:**

- *[`kha.graphics2.Graphics.fillTriangle()`](http://kha.tech/api/kha/graphics2/Graphics.html#fillTriangle).*


![Draw Triangle node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/draw/LNDrawTriangleNode.jpg)

**Inputs:**

- `Draw`: Activate to draw the triangle on this frame. The input must be (indirectly) called from an `On Render2D` node.
- `Color`: The color of the triangle.
- `Filled`: Whether the triangle is filled or only the outline is drawn.
- `Strength`: The line strength if the triangle is not filled.
- `X/Y`: Positions of the vertices of the triangle, in pixels from the top left corner.

**Outputs:**

- `Out`: Activated after the triangle has been drawn.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/draw/LN_draw_triangle.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/DrawTriangleNode.hx)

## Canvas
Note: To get the canvas, be sure that the node(s) and the canvas (UI) is attached to the same object.

### Get Canvas Checkbox
Returns whether the given UI checkbox is checked.


![Get Canvas Checkbox node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetCheckboxNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_checkbox.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetCheckboxNode.hx)

### Get Canvas Input Text
Returns the input text of the given UI element.


![Get Canvas Input Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetInputTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_input_text.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetInputTextNode.hx)

### Get Canvas Location
Returns the location of the given UI element (pixels).


![Get Canvas Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetLocationNode.hx)

### Get Canvas Position
TO DO.


![Get Canvas Position node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetPositionNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_position.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetPositionNode.hx)

### Get Canvas Progress Bar
Returns the value of the given UI progress bar.


![Get Canvas Progress Bar node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetPBNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_progress_bar.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetPBNode.hx)

### Get Canvas Rotation
Returns the rotation of the given UI element.


![Get Canvas Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetRotationNode.hx)

### Get Canvas Scale
Returns the scale of the given UI element.


![Get Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetScaleNode.hx)

### Get Canvas Slider
Returns the value of the given UI slider.


![Get Canvas Slider node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetSliderNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_slider.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetSliderNode.hx)

### Get Canvas Text
Sets the text of the given UI element.


![Get Canvas Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_text.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetTextNode.hx)

### Get Canvas Visible
Returns whether the given UI element is visible.


![Get Canvas Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasGetVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_canvas_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasGetVisibleNode.hx)

### Get Global Canvas Font Size
Returns the font size of the entire UI Canvas.


![Get Global Canvas Font Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNGetGlobalCanvasFontSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_global_canvas_font_size.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetGlobalCanvasFontSizeNode.hx)

### Get Global Canvas Scale
Returns the scale of the entire UI Canvas.


![Get Global Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNGetGlobalCanvasScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_get_global_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/GetGlobalCanvasScaleNode.hx)

### On Canvas Element
Activates the output whether an action over the given UI element is done.


![On Canvas Element node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNOnCanvasElementNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_on_canvas_element.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/OnCanvasElementNode.hx)

### Set Canvas Asset
Sets the asset of the given UI element.


![Set Canvas Asset node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetAssetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_asset.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetAssetNode.hx)

### Set Canvas Checkbox
Sets the state of the given UI checkbox.


![Set Canvas Checkbox node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetCheckBoxNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_checkbox.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetCheckBoxNode.hx)

### Set Canvas Color
Sets the selected color attribute of the given UI element.

This node does not override theme colors, only colors of individual elements are affected.


![Set Canvas Color node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetColorNode.jpg)

**Inputs:**

- `Element`: The name of the canvas element whose color to set.
- `Color`: The color to set.

**Options:**

- `Attribute`: The color attribute to set by this node. Not all attributes work for all canvas element types. If in doubt, see [`CanvasScript.hx`](https://github.com/armory3d/armory/blob/main/Sources/armory/ui/Canvas.hx) for details.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetColorNode.hx)

### Set Canvas Input Text
Sets the input text of the given UI element.


![Set Canvas Input Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetInputTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_input_text.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetInputTextNode.hx)

### Set Canvas Input Text Focus
Sets the input text focus of the given UI element.


![Set Canvas Input Text Focus node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetInputTextFocusNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_input_text_focus.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetInputTextFocusNode.hx)

### Set Canvas Location
Sets the location of the given UI element.


![Set Canvas Location node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetLocationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_location.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetLocationNode.hx)

### Set Canvas Progress Bar
Sets the value of the given UI progress bar.


![Set Canvas Progress Bar node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetPBNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_progress_bar.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetPBNode.hx)

### Set Canvas Progress Bar Color (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Canvas Color`](#set-canvas-color). 

Sets the color of the given UI element.


![Set Canvas Progress Bar Color (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetProgressBarColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_set_canvas_progress_bar_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetProgressBarColorNode.hx)

### Set Canvas Rotation
Sets the rotation of the given UI element.


![Set Canvas Rotation node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetRotationNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_rotation.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetRotationNode.hx)

### Set Canvas Scale
Sets the scale of the given UI element.


![Set Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetScaleNode.hx)

### Set Canvas Slider
Sets the value of the given UI slider.


![Set Canvas Slider node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetSliderNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_slider.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetSliderNode.hx)

### Set Canvas Text
Sets the text of the given UI element.


![Set Canvas Text node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetTextNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_text.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetTextNode.hx)

### Set Canvas Text Color (Deprecated)
> **DEPRECATED.** This node is deprecated and will be removed in future versions of Armory. Please use the following node(s) instead: [`Set Canvas Color`](#set-canvas-color). 

Sets the text color of the given UI element.


![Set Canvas Text Color (Deprecated) node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetTextColorNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/deprecated/LN_set_canvas_text_color.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetTextColorNode.hx)

### Set Canvas Visible
Sets whether the given UI element is visible.


![Set Canvas Visible node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNCanvasSetVisibleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_canvas_visible.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CanvasSetVisibleNode.hx)

### Set Global Canvas Font Size
Sets the font size of the entire UI Canvas.


![Set Global Canvas Font Size node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNSetGlobalCanvasFontSizeNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_global_canvas_font_size.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetGlobalCanvasFontSizeNode.hx)

### Set Global Canvas Scale
Sets the scale of the entire UI Canvas.


![Set Global Canvas Scale node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNSetGlobalCanvasScaleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_global_canvas_scale.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetGlobalCanvasScaleNode.hx)

### Set Global Canvas Visibility
Set whether the active canvas is visible.

Note that elements of invisible canvases are not rendered and computed, so it is not possible to interact with those elements on the screen


![Set Global Canvas Visibility node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/canvas/LNSetGlobalCanvasVisibilityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/canvas/LN_set_global_canvas_visibility.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetGlobalCanvasVisibilityNode.hx)

## Postprocess
### Colorgrading Get Global
TO DO.


![Colorgrading Get Global node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetGlobalNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_get_global_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingGetGlobalNode.hx)

### Colorgrading Get Highlight
TO DO.


![Colorgrading Get Highlight node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetHighlightNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_get_highlight_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingGetHighlightNode.hx)

### Colorgrading Get Midtone
TO DO.


![Colorgrading Get Midtone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetMidtoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_get_midtone_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingGetMidtoneNode.hx)

### Colorgrading Get Shadow
TO DO.


![Colorgrading Get Shadow node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingGetShadowNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_get_shadow_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingGetShadowNode.hx)

### Colorgrading Set Global
TO DO.


![Colorgrading Set Global node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetGlobalNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_set_global_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingSetGlobalNode.hx)

### Colorgrading Set Highlight
TO DO.


![Colorgrading Set Highlight node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetHighlightNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_set_highlight_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingSetHighlightNode.hx)

### Colorgrading Set Midtone
TO DO.


![Colorgrading Set Midtone node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetMidtoneNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_set_midtone_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingSetMidtoneNode.hx)

### Colorgrading Set Shadow
TO DO.


![Colorgrading Set Shadow node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNColorgradingSetShadowNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_colorgrading_set_shadow_node.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ColorgradingSetShadowNode.hx)

### Get Bloom Settings
Return the current bloom post-processing settings. This node requires `Armory Render Path > Renderer > Realtime postprocess` to be enabled in order to work.


![Get Bloom Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNBloomGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_bloom_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BloomGetNode.hx)

### Get CA Settings
Returns the chromatic aberration post-processing settings.


![Get CA Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNChromaticAberrationGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_ca_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ChromaticAberrationGetNode.hx)

### Get Camera Post Process
Returns the post-processing effects of a camera.


![Get Camera Post Process node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNCameraGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_camera_post_process.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CameraGetNode.hx)

### Get Lenstexture Settings
Returns the lens texture settings.


![Get Lenstexture Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLenstextureGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_lenstexture_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LenstextureGetNode.hx)

### Get Letterbox Settings
Returns the letterbox post-processing settings.


![Get Letterbox Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLetterboxGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_letterbox_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LetterboxGetNode.hx)

### Get SSAO Settings
Returns the SSAO post-processing settings.


![Get SSAO Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSAOGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_ssao_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SSAOGetNode.hx)

### Get SSR Settings
Returns the SSR post-processing settings.


![Get SSR Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSRGetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_get_ssr_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SSRGetNode.hx)

### Set Bloom Settings
Set the bloom post-processing settings. This node requires `Armory Render Path > Renderer > Realtime postprocess` to be enabled in order to work.


![Set Bloom Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNBloomSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_bloom_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/BloomSetNode.hx)

### Set CA Settings
Set the chromatic aberration post-processing settings.


![Set CA Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNChromaticAberrationSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_ca_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/ChromaticAberrationSetNode.hx)

### Set Camera Post Process
Set the post-processing effects of a camera.


![Set Camera Post Process node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNCameraSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_camera_post_process.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CameraSetNode.hx)

### Set Lenstexture
Set the lens texture settings.


![Set Lenstexture node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLenstextureSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_lenstexture_set.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LenstextureSetNode.hx)

### Set Letterbox Settings
Set the letterbox post-processing settings.


![Set Letterbox Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNLetterboxSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_letterbox_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/LetterboxSetNode.hx)

### Set SSAO Settings
Set the SSAO post-processing settings.


![Set SSAO Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSAOSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_ssao_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SSAOSetNode.hx)

### Set SSR Settings
Set the SSR post-processing settings.


![Set SSR Settings node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/postprocess/LNSSRSetNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/postprocess/LN_set_ssr_settings.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SSRSetNode.hx)

## Renderpath
### Create Render Target
Create a render target and set it as parameter to the specified object material. This image can be then drawn to using `Draw To Material Image Node`. In most cases, the render target needs to be created just once.

**See also:**

- *[`Get Scene Root`](#get-scene-root)*
- *[`Draw To Material Image Node`](#draw-to-material-image-node)*


![Create Render Target node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNCreateRenderTargetNode.jpg)

**Inputs:**

- `Object`: Object whose material parameter should change. Use `Get Scene Root` node to set parameter globally.
- `Per Object`: - `Enabled`: Set material parameter specific to this object. Global parameter will be ignored.
  - `Disabled`: Set parameter globally, including this object.
- `Material`: Material whose parameter to be set.
- `Node`: Name of the parameter.
- `Width`: Width of the render target image created.
- `Height`: Height of the render target image created.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_create_render_target.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/CreateRenderTargetNode.hx)

### Pause Active Camera Render
Pause only the rendering of active camera. The logic behaviour remains active.


![Pause Active Camera Render node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNPauseActiveCameraRenderNode.jpg)

**Inputs:**

- `In`: Activate to set property.
- `Pause`: Pause the rendering when enabled.

**Outputs:**

- `Out`: Activated after property is set.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_pause_active_camera_render.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PauseActiveCameraRenderNode.hx)

### Rotate Render Target
Rotates the render target.

**See also:**

- *[`kha.graphics2.Graphics.rotate()`](http://kha.tech/api/kha/graphics2/Graphics.html#rotate).*


![Rotate Render Target node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRotateRenderTargetNode.jpg)

**Inputs:**

- `In`: Activate to rotate render target. The input must be (indirectly) called from an `On Render2D` node.
- `Angle`: Angle in radians to rotate.
- `Center X`: X coordinate to rotate around.
- `Center Y`: Y coordinate to rotate around.
- `Revert After`: Revert rotation after all the draw calls are activated from this node.

**Outputs:**

- `Out`: Activated after the render target is rotated.

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_rotate_render_target.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RotateRenderTargetNode.hx)

### Set MSAA Quality
Sets the MSAA quality.


![Set MSAA Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpMSAANode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_set_msaa_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RpMSAANode.hx)

### Set Post Process Quality
Sets the post process quality.


![Set Post Process Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpConfigNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_set_post_process_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RpConfigNode.hx)

### Set SSAA Quality
Sets the supersampling quality.


![Set SSAA Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpSuperSampleNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_set_ssaa_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RpSuperSampleNode.hx)

### Set Shader Uniform
Set a global shader uniform value.


![Set Shader Uniform node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNSetShaderUniformNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_set_shader_uniform.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/SetShaderUniformNode.hx)

### Set Shadows Quality
Sets the shadows quality.


![Set Shadows Quality node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/renderpath/LNRpShadowQualityNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/renderpath/LN_set_shadows_quality.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/RpShadowQualityNode.hx)

