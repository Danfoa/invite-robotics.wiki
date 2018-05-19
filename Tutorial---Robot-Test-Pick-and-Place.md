## Summary 
This tutorial provides guidance on:

- [x] Develop applications on RVIZ simulation. 
- [x] Deploy application for real robot operation.

Besides it provides inside on the advantages on operating with ROS framework instead of the classical teach pendant and INFORM III approach.

## Start up robot control.

Fist follow the steps indicated in the [preparation section of the tutorial "Connect to Robot Controller"](https://github.com/Danfoa/invite-robotics/wiki/Tutorial---Connect-to-Robot-Controller).

Then launch the tutorial .launch file:
### For real robot operation
```
roslaunch invite_beginner_tutorials pick_and_place_tutorial.launch sim:=false robot_ip:=<ROBOT_IP> 
```
_Replace ROBOT_IP for the IP address of the robot controller._
### For simulation operation 
Start the tutorial.
```
rosrun invite_beginner_tutorials invite_move_group_interface_tutorial sim:=true
```
## Application file
This demo/tutorial is defined on the [invite_pick_and_place.cpp](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_beginner_tutorials/src/invite_pick_and_place.cpp) file, please open it and follow each of the steps of the tutorial while running.

## Expected output

The launch file will load the default scene collision objects, and if the `sim` argument is set to true, it will connect to the robot controller. The Rviz and Moveit graphical interface will be launched but for the moment we will not use the GUI.

As in the Move Group Interface Tutorial this demo will be controlled through the RvizVisualToolsGUI pannel ([see section on how to iterate through the tutorial steps](https://github.com/Danfoa/invite-robotics/wiki/Tutorial---Robot-Test-Pick-and-Place/_edit#iterate-through-the-tutorial-steps)) Steps:
1. The robot will move to a predefined _home_ position.
2. A manipulation object (glass cup) is added to the Rviz simulation environment.
3. The robot will use its right arm to approach to the glass cup.
4. To-Do: The gripper will be actuated and the glass will be grabbed.
5. The robot will use motion planning with kinematics constraints to move the glass accounting for possible contained liquid.
6. The robot will place and drop the glass cup on a determined position.   

## Advantages of ROS operation

* **Sampled Based Planning + Collision avoidance**: One of the most important features of ROS and Moveit robot operation is the use of sampled based motion planning algorithm library joined with collision aware planning that results in a greater level of flexibility in operation and manipulation of objects by the robot, for example:
    *   Capability to use motion planning of the 15 joints of the robot at a time, something that it is not possible in the standar Yaskawa operation framework.
    * Motion planning taking into account alien objects (static objects in robot workspace, objects that the robot will pick and manipulate, the grippers and its dynamics...etc).
* **Planning with kinematic constraints**: Simple limitation settings on the motion planning, i.g. orientation, position, dynamics constraints and joint constraints (i.g. keep elbow up). 

## Iterate through the tutorial steps
To go to the next step of the tutorial in Rviz locate the `RvizVisualToolsGui` panel (if the panel is not present add it by pressing the `Panels` button on the window menu and then `add new panel`) and press the `next` button.

