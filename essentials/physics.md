# Physics

## Sections

* [Introduction](#introduction)
* [Rigid bodies](#rigid-bodies)
  * [Creating a rigid body](#creating-a-rigid-body)
  * [Basics of moving a rigid body](#basics-of-moving-a-rigid-body)
* [Static bodies](#static-bodies)
  * [Creating a static body](#creating-a-static-body)
* [Soft bodies](#soft-bodies)
  * [Creating a soft body](#creating-a-soft-body)
* [Cloth simulation](#cloth-simulation)
  * [Creating cloth simulation](#creating-cloth-simulation)
* [ Common pitfalls / troubleshoot](#common-pitfalls--troubleshoot)
  * [Wrong scale / rotations may break simulations](#wrong-scale--rotations-may-break-simulations)

## Introduction

Armory is designed to work with any physics engine. Internally, a glue code is written which binds the physics simulation. This lets you pick the most suitable physics engine depending on project needs and makes Armory future-proof.

If no rigid body is detected in the scene, Armory skips including the physics module to save space and performance. To force the physics module, set `Armory Project - Modules - Physics` from `Auto` to `Enabled`.

By default, Armory is configured to use a full featured [Bullet physics](https://github.com/armory3d/haxebullet). If lighter engine is sufficient, [Oimo physics](https://github.com/armory3d/oimo_module) is provided. With Oimo, triangle mesh shapes are approximated using convex hulls.

To pick active physics engine, set `Armory Project - Modules - Physics Engine` property.

## Rigid bodies

### Creating a rigid body

### Basics of moving a rigid body

## Static bodies

### Creating a static body

## Soft bodies

### Creating a soft body

## Cloth simulation

### Creating cloth simulation

## Common pitfalls / troubleshoot

### Wrong scale / rotations may break simulations

Make sure your Blender **objects** that do interact in physics simulations like rigid bodies or static bodies always have scale of (1.0, 1.0, 1.0) and rotation of (0.0, 0.0, 0.0) inside of Blender:

![How to check scale and rotation in blender]()

You can always apply rotation and scale from within Blender by selecting the object, opening the `Object` menu entry and then navigating to `Apply` and then clicking on `Rotation & Scale`, or simply hitting the shortcut `Ctrl + A` and then hitting the `o` key or simply selecting the option from the floating menu.

![location of apply rotation and scale option]()

