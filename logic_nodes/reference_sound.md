# Logic Nodes Reference: *Sound* nodes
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
- ***Sound***
  - [Sound](https://github.com/armory3d/armory/wiki/reference_sound#sound)
- **Misc**
  - [Miscellaneous](https://github.com/armory3d/armory/wiki/reference_misc#miscellaneous)
  - [Layout](https://github.com/armory3d/armory/wiki/reference_misc#layout)

## Sound
### Pause Speaker
Pauses playback of the given speaker object. The playback will be resumed at the paused position.

**See also:**

- *[`Play Speaker`](#play-speaker)*
- *[`Stop Speaker`](#stop-speaker)*


![Pause Speaker node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/sound/LNPauseSoundNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/sound/LN_pause_speaker.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PauseSoundNode.hx)

### Play Sound
Plays the given sound.


![Play Sound node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/sound/LNPlaySoundRawNode.jpg)

**Inputs:**

- `Play`: Plays the sound, or if paused, resumes the playback. The exact behaviour depends on the Retrigger option (see below).
- `Pause`: Pauses the playing sound. If no sound is playing, nothing happens.
- `Stop`: Stops the playing sound. If the playback is paused, this will reset the playback position to the start of the sound.
- `Update Volume`: Updates the volume of the current playback.
- `Volume`: Volume of the playback. Typically ranges from 0 to 1.

**Outputs:**

- `Out`: activated once when Play is activated.
- `Running`: activated while the playback is active.
- `Done`: activated when the playback has finished or was stopped manually.

**Options:**

- `Sound`: The sound that will be played.
- `Loop`: Whether to loop the playback.
- `Retrigger`: If true, the playback position will be reset to the beginning on each activation of Play. If false, the playback will continue at the current position.
- `Sample Rate`: Manually override the sample rate of the sound (this controls the pitch and the playback speed).

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/sound/LN_play_sound.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PlaySoundRawNode.hx)

### Play Speaker
Starts the playback of the given speaker object. If the playback was paused, it is resumed from the paused position.

**See also:**

- *[`Pause Speaker`](#pause-speaker)*
- *[`Play Speaker`](#play-speaker)*


![Play Speaker node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/sound/LNPlaySoundNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/sound/LN_play_speaker.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/PlaySoundNode.hx)

### Stop Speaker
Stops playback of the given speaker object. The playback position will be reset to the start.

**See also:**

- *[`Pause Speaker`](#pause-speaker)*
- *[`Play Speaker`](#play-speaker)*


![Stop Speaker node](https://github.com/armory3d/armory_wiki_images/raw/master/logic_nodes/sound/LNStopSoundNode.jpg)

**Sources:** [Python](https://github.com/armory3d/armory/blob/main/blender/arm/logicnode/sound/LN_stop_speaker.py) | [Haxe](https://github.com/armory3d/armory/blob/main/Sources/armory/logicnode/StopSoundNode.hx)

