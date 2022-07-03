# Welcome to the ObjectsSpawnerSystemDoc wiki!

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/CoverDocOSS.png">
</p>

# Summary

Objects Spawner System, aka OSS, is an Unreal Engine content that allows
the end-user to place meshes and blueprint actors at runtime using the mouse cursor, delete
unwanted objects that had been spawned, edit the spawned objects, save scenes and load previously
saved ones. OSS can spawn unlimited types of meshes and blueprint actors, all you need to do
is create your list of meshes and your list of actors and it will produce its proper components
from them. OSS uses **Hierarchical Instanced Meshes** to reduce the
number of draw calls made by the meshes. With OSS, you can save your
scene and you can also load your previous ones.

<p align="center">
  <img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/OSS-Logo.png">
</p>


# Introduction

**OSS** allows users to place objects in the scene at runtime. It also
allows them to start with a base level and design it as they wish. They
are able to save the current level, stop the game, run the game over
again and load previous levels.

Example of a base level that can be designed to be a more complex one:

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/EmptyLevel.png" width="720">
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/Example1.png" width="720">
</p>


# Getting Started

Watch [**this video**](https://youtu.be/Mi1JrY0QAmg) for a quick
showcase of the content utility.  
The [**video**](https://youtu.be/Mi1JrY0QAmg) will show you how to:

  - Place the **BP\_Spawner** in the scene.

  - Create your list of meshes.

  - Create your list of actors.

  - Add instances of objects to the scene.

  - Save your level to a save slot

  - Load your saved level.

  - Remove instances from the level.

  - Select and edit already spawned instances.

This [**video**](https://youtu.be/hMpEfgUrQLY) will show you how to spawn static meshes and actors to transform your simple level to a lively one.

The content includes two example maps:

  - [**TestMap**](https://youtu.be/Mi1JrY0QAmg) : A basic map with a
    plane and the spawner. This map allows you to place the objects the
    second you start the game.

  - [**ExampleMap**](https://youtu.be/_YxQsnvmYAM) : This map is the
    Third Person tutorial map, with the third person as the main
    character. It shows an example of how to use the content with a
    third person character and a trigger button that puts you in the
    level editor mode. In this mode you can edit your scene by placing
    your objects, and then switching to your player to play in the
    edited level.

## Main actors

**OSS** comes with mainly two actors: the **BP\_Spawner** and the
**BP\_Pawn**.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/ContentBrowser.png" width="720">
</p>

The **BP\_Spawner** is the actor in charge of accomplishing the major
work. This actor, takes the list of meshes and creates the different
components used to spawn static instances and takes a list of blueprint
classes that can be spawned as actors with all the projections from the 2D
to the 3D environment.

The **BP\_Pawn** is the default pawn used by the game mode in the level
**TestMap**. Its role is to receive the input events from either the
mouse or the keyboard and signals the **BP\_Spawner** to do the work.

## Setting up the actors

You would need to place the **BP\_Spawner** in the scene. Then, you
would have to fill the parameters **Static Meshes** and **Blueprints to spawn** which contain the
list of meshes and the list of actors you would want to use to edit your scene.  
The second variable you may want to adjust, is the **Show UI**. It’s a
Boolean that decides whether or not to show the **user interface** at
the beginning.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/ListOfmeshes.png" width="720">
</p>

You can also fill these parameters at run-time and update the Spawner
and the user interface. For example, in the level **ExampleMap**, the
third person character is the one who spawns the **BP\_Spawner and the
BP\_PawnExample** and then fills their lists of meshes using his own
list of meshes. You can follow the example given in the map
**ExampleMap** that shows another way to use the spawner.

## Importing and using meshes with OSS

**OSS** can be used by any type of mesh, you only need to import your
own meshes to the editor, adjust some settings and then start using them
with **OSS**.  
**OSS** uses **Hierarchical Instanced Static Mesh Components, HISMC** to
reduce the number of calls and achieve better performance. Therefore,
some major adjustments need to be done on the meshes to get them to
function with HISMC.  
To adjust the meshes, there are two major points that we would need to
cover:

  - **Collisions**

  - **Materials**

### Adjusting collisions

To be able to generate collisions with your instances, you would need
to:

  - Set the mesh’s **Collision Complexity** to **Use Complex Collision
    As Simple**.

  - Set the mesh’s **Collision Presets** to **Block All**.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/Collisions.png" width="720">
</p>

### Adjusting materials

Sometimes, when you add instances to your scene using **OSS**, you may
notice that your meshes are without any materials as you can see in this
example:

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/NoShader.png" width="720">
</p>


This means that your mesh material is not adjusted to be working with
**Instanced Static Meshes**. In this case, no panic, all you need to do
is:

  - Open your material

  - Go under **Details -\> Usage -\> Used with Instanced Static Meshes**

  - Or simply search for **Used with Instanced Static Meshes** with the
    search bar.

  - Check that box

  - Apply and Save your material

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/MaterialEditor.png" width="720">
</p>

## Using blueprints with OSS

You can spawn blueprints using OSS. All you need to do is create your blueprint class
and add it to your **Blueprints to spawn** in the spawner parameters.
You can add as many meshes as you want in you blueprint.
The only mesh components that are taken into account are:

* Static Mesh Component
* Skeletal Mesh Component

## Using OSS

Once everything is set up, you can now use **OSS**.  
When you hit play, if your variable **Show UI** is set to **True**, an
arrow will appear at the view-port left edge.  
Once you click on the arrow, the main menu containing the different
usage modes will appear.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/MainMenu.png" width="720">
</p>

### Add instances mode

In this mode you will be able to add objects to your scene (Meshes and Blueprint actors). When you are
in this mode, a list containing all your meshes will appear on the top
right corner. You can select your mesh from this list.
A blueprint tab also is available and shows you the list of the blueprint actors
that can be spawned.
You can choose to add single instances at a time or multiple ones using the foliage feature.

#### Single instance mode

It is the default mode. Use your mouse to choose where you want to add the selected object. A
yellow object with the shape of your selected one will appear to show
you exactly where and how your object will appear on the scene.  
In this mode you can:

  - Select a mesh or an actor from the desired list

  - Rotate your object clockwise and counter-clockwise by an angle of 15°

  - Scale up and down your object by a scale factor of 0.1. (Scaling is by
    a percentage of the selected object)

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/AddInstances.png" width="720">
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/AddInstance.gif" width="720"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/AddBlueprint.png" width="720">
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/AddBlueprint.gif" width="720"/>
</p>

#### Multiple instances mode (foliage mode)

In this mode you can spawn multiple instances at a time in a specific area.
This mode has multiple settings that cat be adjusted via the foliage tab.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageTab.png" width="720"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageTab.gif" width="720"/>
</p>

Using this you can edit the following settings:

* **Spawn single or multiple instances**

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/SingleOrMultipleInstances.png" width="128"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/SingleOrMultipleInstances.gif" width="720"/>
</p>

* **Set the foliage scale variation**

This option allows to spawn instances with different scales.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageRandomScale.png" width="64"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageSize.gif" width="720"/>
</p>

* **Sets the foliage density**

This option allows to adjust the number of instances to be spawned. The minimum number of instances is 1 and the maximum number depends on the size of the mesh to be spawned. Two meshes with two different sizes will have different maximum number of instances to be spawned in the same surface.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageDensity.png" width="64"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageDensity.gif" width="720"/>
</p>

* **Sets the brush size that defines the area in which meshes will be spawned**

This option allows to set the size of the brush that defines the area in which instances will be spawned.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageBrushSize.png" width="64"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageBrushSize.gif" width="720"/>
</p>

* **Align instance to the plane normal**

This option allows to choose whether to align the instance to the plane's normal vector or not.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageAlignToNormal.png" width="128"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/FoliageAlignToNormal.gif" width="720"/>
</p>

### Delete instances mode

In this mode you will be able to delete one added object at a time. To
delete an object, you need to click on it using your mouse.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/DeleteInstances.png" width="720">
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/DeleteInstance.gif" width="720"/>
</p>

You can also remove all instances spawned using the **Clear all** button from the foliage tab.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/ClearAll.png" width="64"/>
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/ClearAll.gif" width="720"/>
</p>

### Edit instances mode

In this mode you will be able to select one added object at a time. To
select an object, you need to click on it using your mouse. The selected
object will be outlined following the mesh wireframe.
A transform widget will appear at the bottom right corner. With it you can
edit the object location, rotation and scale at runtime.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/EditInstance.png" width="720">
</p>

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/EditInstance.gif" width="720"/>
</p>

### Save/Load mode

This mode allows you to save your edited levels and load previous saved
ones.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/SaveLoadMenu.png" width="720">
</p>

#### Save levels

You can save as many scenes as you want. To save a scene, you would need
to open the **Save/Load menu**, and then click to save the scene.  
Of course a save slot must have a name, and the name must:  

  - Have a non **empty** name, if not, an error message will pop up.

  - Be unique.

  - Have less then 23 characters (This is an aesthetic choice), if not
    an error message will pop up.

When you save your level, a **.sav** file will be saved in your **Saved
folder in the project directory**. If you stop the game and then re-run
it, you will find your previously saved levels.  
If you want to overwrite an existing slot, all you need to do is click
on the **overwrite** button instead of creating a new slot.

#### Load levels

You can load your saved levels by clicking on the **Load** button of the
wanted slot.  
When loading a scene, your actual level will be lost forever. All
instances will be removed and the ones from the save slot will be placed
instead. Also, if the saved slot has objects that are not included in
your current mesh list, these ones will be added to your list so you can
add and remove instances of that type of object.  
Remember, even if you stop the game then re-run it, you can still load
your levels (as long as the .sav files exist).

#### Remove levels

You are also able to delete unwanted slots by clicking on the **Delete**
button of the slot that is meant to be deleted. However, you have to
keep in mind that: **Once deleted, it’s gone forever. Even the .sav file
will no longer exist**.

### Free mode

The free mode, is the mode where no actions are taken. You can move your
pawn, check the scene or implement your own mode. In this mode, you are
able to roam freely in your map without having to worry about mistakenly
deleting your instances or having the visual mesh to spawn as such
actions cannot be taken while you are in the free mode.

### Help button

This button will show you Default inputs to use with the pawn to send
actions to the spawner:

  - **Mouse Left:** Add instances and Delete instances (it depends on
    which mode you are using).

  - **Mouse Middle:** Rotate the object by 15° clockwise.

  - **Shift + Mouse Middle:** Rotate the object by 15°
    counter-clockwise.

  - **Mouse Scroll Up:** Scale Up the object by 10% its own scale.

  - **Mouse Scroll Down:** Scale Down the object by 10% its own scale.

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/Help.png" width="720">
</p>

# Notes

There are some notes worth mentioning about **OSS**.

* **OSS** comes with some basic content from the Unreal
Engine’s starter content. All the content used for showcase in the
documentation, the [**Test
Demo**](https://drive.google.com/drive/folders/1DDVCAvaxqMjmEbL2gzoFELyp1QZ0uPri?usp=sharing)
and the [**showcase videos**](https://www.youtube.com/playlist?list=PLLxFKtGWnRFXQtEcALHTUlJ9p9I_wLFLz) are not
included. All those assets are available for free on [**The megascan
contents**](https://www.unrealengine.com/marketplace/en-US/content-cat/assets/megascans).

<p align="center">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/megascan1.jpg" width="360">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/megascan2.png" width="360">

<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/megascan3.png" width="360">
<img src="https://github.com/AhmedAzizYedes/ObjectsSpawnerSystemDoc/blob/main/OSSImages/megascan4.png" width="360">
</p>

* **OSS** comes with two maps for two different use cases. The
**TestMap** is used in case we would like the spawner to be the
immediate level editor. Whereas the **ExampleMap** is in case we
integrate the spawner to a Third Person game and interact with the
level.
