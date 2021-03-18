# Physics

## Sections

* [Introduction](#introduction)
* [Rigid bodies](#rigid-bodies)
  * [Rigid body configuration](#rigid-body-configuration)
  * [Basics of moving a rigid body](#basics-of-moving-a-rigid-body)
  * [`RigidBody` API Explained](#basics-of-moving-a-rigid-body)
* [Static bodies](#static-bodies)
  * [Creating a static body](#creating-a-static-body)
* [Trigger bodies](#trigger-bodies)
  * [Creating a trigger body](#creating-a-trigger-body)
* [Ray cast](#raycast)
* [Physics World](#physics-world)
* [Vehicle simulations](#vehicle-simulations)
* [Soft Bodies](#soft-bodies)
  * [Creating a soft body](#creating-a-soft-body)
* [Cloth simulation](#cloth-simulation)
  * [Creating cloth simulation](#creating-cloth-simulation)
* [ Common pitfalls / troubleshoot](#common-pitfalls--troubleshoot)
  * [Wrong scale may break simulations](#wrong-scale-may-break-simulations)


## Introduction

Armory is designed to work with any physics engine. Internally, a glue code is written which binds the physics simulation. This lets you pick the most suitable physics engine depending on project needs and makes Armory future-proof.

If no rigid body is detected in the scene, Armory skips including the physics module to save space and performance. To force the physics module, set `Armory Project - Modules - Physics` from `Auto` to `Enabled`.

By default, Armory is configured to use a full featured [Bullet physics](https://github.com/armory3d/haxebullet). If lighter engine is sufficient, [Oimo physics](https://github.com/armory3d/oimo_module) is provided. With Oimo, triangle mesh shapes are approximated using convex hulls.

To pick active physics engine, set `Armory Project - Modules - Physics Engine` property.

---

## Rigid bodies

A rigid body is a type of body that can be used to simulate physical interactions between solid bodies.

![Rigid body demonstration](https://github.com/armory3d/armory_wiki_images/blob/master/physics/gravity.gif "The wonder of gravity")

To start using rigid body simulations in Armory, they have to be enabled for Blender first. To do so, simply select the object that will interact in the physic simulation, then go to the `Physics properties` tab, on the `Properties` editor, and click on the `Rigid Body` button.

![Enabling rigid body demonstration](https://github.com/armory3d/armory_wiki_images/blob/master/physics/enabling-rigid-body.gif)

If you hit `Play` (default F5), the object should be immediately free falling out of view:

![Free falling demonstration](https://github.com/armory3d/armory_wiki_images/blob/master/physics/fall-ground.gif)

If this doesn't occur for any reason, you may want to give the [`troubleshoot` section a look](#common-pitfalls--troubleshoot).

After you click `Rigid Body`, you will notice that an array of options will appear. These options allow configuring rigid bodies and are explained in details below:

### Rigid body configuration

#### Type

Allow defining what role in the simulation a rigid body has. 

There are two roles or types of rigid bodies, `Active` and `Passive`. 

* `Active` are mostly used for physics objects that must be controlled through physics interactions (e.g. a character or a car). They are affected by gravity by default.

* `Passive` rigid bodies may be used for objects that are not controlled by physics and should interact with `Active` rigid bodies (e.g. a platform or a wall). They are not affected by gravity by default.

### Basics of moving a rigid body

### `RigidBody` API explained

---

## Static bodies

### Creating a static body

---

### Trigger bodies

### Creating a trigger body

---

### Raycast

---

### Physics World

---

### Vehicle body

---

## Soft bodies

### Creating a soft body

---

## Cloth simulation

### Creating cloth simulation

---

## Common pitfalls / troubleshoot

### Wrong scale may break simulations

Make sure your Blender **objects** that interact in physics simulations always have scale of (1.0, 1.0, 1.0) inside of Blender. Rotation and location may be arbitrary.

![How to check scale and rotation in blender]()

You can always apply the scale from within Blender by selecting the object, opening the `Object` menu entry and then navigating to `Apply` and then clicking on `Scale`, or simply hitting the shortcut `Ctrl + A` and then hitting the `s` key or simply selecting the option from the floating menu.

![location of apply rotation and scale option]()

