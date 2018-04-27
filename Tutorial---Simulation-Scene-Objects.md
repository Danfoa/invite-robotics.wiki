# Tutorial: Simulation Scene Objects
This tutorial covers topics in relation with simulation objects, called _scene objects_ which can be static objects (objects rigidly fixed on the robot workspace) or dynamic objects (objects with witch the robot can interact, i.g. pick, place, push ...etc), that can be considered in the motion planing for a collision free interpolation. This document covers specifically:

* Static Objects: 
    - [x] Preparatin of scene objects CAD files
    - [x] Set up of scene objetcs through the MoveIt Rviz panel
    - [x] Loading of default simulation scene 
* Dynamic Objects:
    - [x] Programatic insertion/deletion of scene objects 
    - [ ] Interaction of scene object with robot

## Static Objects
### Preparation of scene objects CAD files
Rviz and MoveIt allow only for `.stl` or `.dae` file formats, this are both human readable files that define a 3D meshes. In this tutorial we will use `.stl` files which requires some preparation before importing to ROS.

STL files do not have units by definition but most 3D modeling softwares export meshes in Milimiters, since ROS uses Meters as default unit of measurment, importing this files directly will lead to enormous 3D meshes. This is why we need to scale the `.stl` files initially to have units of Meters and a origin point in a desired location; for this it is recomended to use [Autodesk Print Studio](https://support.ember.autodesk.com/hc/en-us/articles/212823998-Install-Print-Studio) (a free software that allows scaling and translation of mesh before the generation of the stl).

### Set-up of scene objects through the Moveit Rviz panel

In this tutorial we are going to use the file [structure.stl](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_moveit_config/scenes/STL/structure.stl) located in the `invite_motoman_moveit_config/scenes/STL` folder.

First launch the robot demo file.
```
roslaunch invite_motoman_moveit_config demo.launch
``` 
Then in the MoveIt _Motion Planning_ panel open the _Scene Objects_ window and click on the import file button on the bottom left part of the panel and select the `structure.stl` file, the mesh will be imported and in the pannel the position and orientation can be modified (scaling is not recomended with this pannel since scaling of STL files do not mantain the origin of the mesh relative to itself). 

<img src="https://user-images.githubusercontent.com/8356912/38159470-4b836964-34a9-11e8-962d-39d6de6dfc2b.png" width="500"> 

Modify the position of the structure to familiarize yourself with the panel, and then remove the mesh by clicking the _remove_ button.

### Loading of default simulation scene

A default group of scene objects is already setup for easy loading and use; to load it on the _Scene Objects_ window press the _Import from text_ button, then find the `invite_motoman_moveit_config/scenes/default_scene_objects.scene` file, once loaded you should get a result like the one shown below.

<img src="https://user-images.githubusercontent.com/8356912/38159472-4d8dde1a-34a9-11e8-9875-53fa23d6927a.png" width="500"> 

###  Programatic insertion/deletion of scene objectsAdding objects dynamich





