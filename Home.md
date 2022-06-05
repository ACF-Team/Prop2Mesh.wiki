Welcome to the Prop2Mesh wiki!

**Use the side bar to navigate to a specific help page.**

## What is Prop2Mesh?

The purpose of this addon is to reduce server entity counts and client draw calls by converting selections of props into one rendered model. It does this by storing a list of models, positions, angles and other information, and then combines the vertices of these models with their specific manipulations to generate a completely new model. It does not generate a collision mesh or hitbox. Unfortunately, these meshes are limited to one per material/color pair, however, any number of controllers can be stored on a single entity.

## Basic usage steps

1. left click with the tool to spawn an entity

1. right click that entity to select it

1. select props by right clicking them (or shift right click to area filter select)

1. hover on spawned entity with the first option selected to add a controller *

1. right click with the desired controller highlighted

* alternatively, you can hold shift and left click to automatically add controllers for each color/material pair

## Supported tools

This addon has full duplicator support. Various other tools can be used on the entity to manipulate the attached controllers. These include:

**Default Garry's Mod tools**

* Remover (to remove controllers from the entity)

![remover](https://user-images.githubusercontent.com/2807409/167635040-6382d88a-9a77-4408-bb4a-8c92a0b36e4a.png)
* Material (to set the material of a controller)

![material](https://user-images.githubusercontent.com/2807409/167635038-ca3de2f5-6ed3-459d-ad03-45faba44424d.png)
* Color (to set the color of a controller)

![color](https://user-images.githubusercontent.com/2807409/167635034-6bbed545-2bcc-49f1-9742-919b380608c4.png)

**Third-party tools**

* [ColorMater](https://steamcommunity.com/sharedfiles/filedetails/?id=117567045)

* [Proper Clipping](https://steamcommunity.com/sharedfiles/filedetails/?id=2256491552) (can clip controllers, will also store clip data for selected props)

* [Visual Clip](https://steamcommunity.com/sharedfiles/filedetails/?id=106753151) (can clip controllers, will also store clip data for selected props)

* [Resizer](https://steamcommunity.com/sharedfiles/filedetails/?id=116892991) (can resize controllers, will also store scale data for selected props)


## Supported properties

When selecting [supported entities](#supported-entities) for conversion, these properties set by other tools are saved and carried over to the mesh data.

* scale

* bodygroups

* clips 

**Controllers and meshes can be affected in further specific detail by using the [P2M Editor](Editor).** This is a full list of fields stored per part in the data:

```
prop        -- modelpath
holo 	    -- modelpath
objd        -- crc of uncompressed data

pos 	    -- local pos
ang 	    -- local ang

scale       -- x y z scales
bodygroup   -- mask
vsmooth     -- unset to use model normals, 0 to use flat shading, degrees to calculate
vinvert     -- flip normals
vinside     -- render inside
objn        -- prettyprint
submodels   -- lookup table of bools that hides submeshes by index
```

## Supported entities

The following entity classes can be selected for mesh conversion. If you have a suggestion for more support, please open an issue.

* sent_prop2mesh_legacy

* prop_physics

* prop_effect

* acf_armor 

* gmod_wire_hologram

* starfall_hologram


