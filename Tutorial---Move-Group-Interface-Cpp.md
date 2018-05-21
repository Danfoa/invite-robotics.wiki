## Summary 
This tutorial provides a simple introduction to the [MoveGroup](http://docs.ros.org/kinetic/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html) class which provides easy to use functionality for most operations that a user may want to carry out, specifically setting joint or pose goals, creating motion plans, moving the robot, adding objects into the environment and attaching/detaching objects from the robot.

The following functions are covered in this tutorial, using the Move Group c++ interface:
- [x] Move planning group in joint space.
- [x] Move planning group in Cartesian space.
- [x] Insert collision object into planning scene, and plan motions avoiding collision.
- [x] Dual arm motion.
- [x] Cartesian Motion planning.
- [x] Move planning group with kinematic constraints.

_Planning Group: Set of joints of the robot to be actuated/manipulated_

This tutorial is a modification of the [MoveIt! Move Group Interface Tutorial for the Pr2 robot](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/move_group_interface_tutorial.html), with changes in configuration to work with the CSDA10F robot and in some other little details.

## Start Rviz and run the tutorial
Start Rviz with the motoman CSDA10F robot loaded, and wait for everything to load. 
```
roslaunch invite_motoman_moveit_config demo.launch
```
Start the tutorial.
```
rosrun invite_beginner_tutorials invite_move_group_interface_tutorial 
```
## Expected output
As soon as the tutorial is launch log text will be shown on top the robot torso indicating the current process and motion type being performed. Then before going to the next step visualize the code on the [c++ node](https://github.com/Danfoa/invite-robotics/blob/stable/invite_beginner_tutorials/src/invite_move_group_interface_tutorial.cpp) to understand how the process is being performed, further details are displayed in the code comments.

The steps overflow is the following:
1. Motion planning of the right arm in joint space (rotating the 7 (T) joint by 90 degrees).
2. Motion planning of the right arm in Cartesian space to a fix target pose (orientation and position).
3. Same planning as in the previous step but with collision avoidance (a geometric primitive is placed on the robot working space forcing it to re-plan in a safe manner to reach the target pose).
4. Motion planning with kinematics constraints, this feature allows to restraints the available motion possibilities to address certain motion characteristics; In this example we plan without changing the roll and pitch angles of the TCP (useful when handling containers with liquids)
5. Cartesian motion planning, analog to Yaskawa linear motion (`IMOV` and `LMOV` functions). 
6. Motion planning of both arms to some fix target poses.

### Tutorial Video: 
[![Tutorial Video](https://user-images.githubusercontent.com/8356912/40334669-c3697d4e-5d24-11e8-8c0a-7ac5a563d689.png)](https://www.youtube.com/watch?v=vSAEeoGq27g&feature=youtu.be)
### Tutorial Images:
<img src="https://user-images.githubusercontent.com/8356912/37572015-fa5c0c10-2b04-11e8-8603-d6c1bdf29533.png" width="700"> _Cartesian space planning_
***
<img src="https://user-images.githubusercontent.com/8356912/37572016-fa6f2eee-2b04-11e8-9499-66fb62982557.png" width="700"> _Collision avoidance planning_
***
<img src="https://user-images.githubusercontent.com/8356912/38331724-9a1c1440-3819-11e8-91a5-dc2e24760158.png" width="700"> _Kinematics constraints planning_
***
<img src="https://user-images.githubusercontent.com/8356912/38331723-99f93e02-3819-11e8-85a5-11c5451173db.png" width="700"> _Cartesian motion planning (Linear motion)_
***
<img src="https://user-images.githubusercontent.com/8356912/37572017-fa8b24be-2b04-11e8-8f25-c2ea9d584550.png" width="700"> _Dual arm motion planning_



## Iterate through the tutorial steps
To go to the next step of the tutorial in Rviz locate the `RvizVisualToolsGui` panel (if the panel is not present add it by pressing the `Panels` button on the window menu and then `add new panel`) and press the `next` button.

## Tutorial Explanation
### Setup 
MoveIt! operates on sets of joints called “planning groups” and stores them in an object called the JointModelGroup. Throughout MoveIt! the terms “planning group” and “joint model group” are used interchangeably.
```
static const std::string PLANNING_GROUP = "arm_right";
```
The MoveGroup class can be easily setup using just the name of the planning group you would like to control and plan for.
```
moveit::planning_interface::MoveGroupInterface move_group(PLANNING_GROUP);
```
We will use the PlanningSceneInterface class to add and remove collision objects in our “virtual world” scene
```
moveit::planning_interface::PlanningSceneInterface planning_scene_interface;
```
Raw pointers are frequently used to refer to the planning group for improved performance.
```
const robot_state::JointModelGroup *joint_model_group = move_group.getCurrentState()->getJointModelGroup(PLANNING_GROUP); 
```