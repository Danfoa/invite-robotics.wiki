# Tutorial: Modify Robot Grippers
This tutorial covers:
* Explanation of robot URDF configuration.
* Modification of the position and/or orientation of the gripper with respect to the robot arms.
* Modification of the Tool Center Points (TCP's)
* Modification of gripper models
## URDF and XACRO files
Some understanding of this files formats is required to completely comprehend how the robot is configured, nevertheless without any knowledge on this file formats you should still be able to do what you want to do. 

URDF (Universal Robot Description Files) is the standard way of describing a robot in ROS, it is a XML file compose of `Links` (robot parts) and `Joints` (unions of two links), which has information of the relative position and orientation of all parts of the robot and the nature of its actuated and non actuated joints.

XACRO is a ROS package with witch you can construct shorter and more readable XML files by using macros that expand to larger XML expressions. In the case of URDF it allows to construct robot description files in a more modular and scalable way. That is why thie repository uses XACRO files mostly.

_NOTE: If you want to get more insights on URDF and XACRO files see the original [URDF tutorials](http://wiki.ros.org/urdf/Tutorials)_

## Understanding `invite_csda10f.xacro` (the main xacro file)
The `invite_csda10f.xacro` file that is located in the `invite_motoman_support/urdf` folder, is in charge of defining and joining the robot and its grippers, please open it to see the code and launch it to see it in action.
```
roslaunch invite_motoman_support test_csda10f.launch 
```
We need to import three .xacro files to construct our robot
```
<!-- Import macros required-->
        <!--Import macro for the CSDA10F robot-->
	<xacro:include filename="$(find motoman_csda10f_support)/urdf/csda10f_macro.xacro" />
	<!--Import macro for left arm gripper-->
  	<xacro:include filename="$(find invite_motoman_support)/urdf/left_gripper_macro.xacro" />
  	<!--Import macro for right arm gripper-->
  	<xacro:include filename="$(find invite_motoman_support)/urdf/right_gripper_macro.xacro" />
```
Then once imported we instanciate each of the xacros.
```
<!--Create instance of the macros imported-->
	<!--Create an instance of YASKAWA Motoman CSDA10F robot-->
	<xacro:motoman_csda10f prefix=""/>
	<!--Create an instance of the right arm gripper macro-->
  	<xacro:invite_csda10f_right_gripper prefix="arm_right_"/>
	<!--Create an instance of the right left gripper macro-->
  	<xacro:invite_csda10f_left_gripper prefix="arm_left_"/>
```
### Changing position/orientation of the grippers with respect to the robot

 After instantiation we need to define the way the grippers are connected to the robot itself, for that we define two new `fixed` (rigidgly attached) joints.

 ```
<!--Joints joining the grippers to the robot-->
	<joint name="left_gripper_to_robot_joint" type="fixed">
    	<parent link="arm_left_link_tool0" />
    	<child link="arm_left_link_force_sensor_adapter_plate" />
		<origin xyz="0 0 0" rpy="0 0 ${111.42*pi/180}"/>
    </joint>

	<joint name="right_gripper_to_robot_joint" type="fixed">
		<parent link="arm_right_link_tool0" />
		<child link="arm_right_link_gripper_adapter_plate" />
		<origin xyz="0 0 0" rpy="${pi/2} 0 0"/>
    </joint>
 ```
The `<origin>` item defines the relative position of the child link with respect to the parent coordinate frame, thus if you want to change the position and orientation of the grippers with respect to the robot flange (`arm_left_link_tool0`, `arm_right_link_tool0`) you need to modify the `xyz` and `rpy` parameter. 
The child links `arm_left_link_force_sensor_adapter_plate` and `arm_right_link_gripper_adapter_plate` are defined in each gripper xacro file.

### Defining grippers Tool Center Points (TCP's)

Once the grippers are propertly connected to the robot arms we need to indicate the TCP of each arm, since all the motion planning is going to be based on it.

As standard in ROS the `arm_left_link_tool0` and `arm_right_link_tool0` indicate the flange of each of the robot arms, this are links without a rigid body (i.e. they are only a coordinate frame), and should not be modified. The arms TCP's (they can be multiple or single) should be childs of the arm flange.

We create the TCP's as bodyless links (coordinate frames).
```
<!--Define the TCP of the grippers -->
    <link name="arm_right_link_tcp" />
    <link name="arm_left_link_tcp" />
```
And then their position and orientation with respect to the flange with joints the same way as with the grippers.

```
<!--Define the position of the TCP with respect to the arm flange-->
    <joint name="arm_right_joint_tcp" type="fixed" >
      <origin xyz="0 0 0.1994" rpy="0 0 0"/>
      <parent link="arm_right_link_tool0" />
      <child link="arm_right_link_tcp" />
    </joint>

    <joint name="arm_left_joint_tcp" type="fixed" >
      <origin xyz="0 0 0.2094" rpy="0 0 ${111.42*pi/180}"/>
      <parent link="arm_left_link_tool0" />
      <child link="arm_left_link_tcp" />
    </joint>
```
_NOTE: If you create different TCP you sill havve to configure them in the moveit configuration package as the end effectors parent link, but if you change the position/orientation of the current ones the configuration is updated automatically_
***
## Understanding `left_gripper_macro.xacro`
_NOTE: The same process/analysis can be applied to the right gripper by changin the word `left` for `right`_.

Launch the `test_left_gripper.launch` file to see the gripper isolated and check the configuration.

```
roslaunch invite_motoman_support test_left_gripper.launch
```
<img src="https://user-images.githubusercontent.com/8356912/38005589-993231f0-3241-11e8-8c69-ba92b9c3e55e.png" width="400"> 


The `left_gripper_macro.xacro` defines the following links and joints in a tree like structure (i.e. Each item is rigidly attached to the item below):
* 2-finger adaptive gripper from Robotiq
* Robotiq coupling (holding the electronic board of the grippepr)
* Gripper adapter plate (Aluminium)
* DynPick force/trque sensor 
* DynPick force/torque sensor adapter plate (Aluminium)

On Rviz on the _Displays_ menu open the `TF` and the `Tree` item to see the tree structure defined in the xacro file.

### Using the 2-Finger Adaptive Gripper 

The gripper URDF is imported from the  [beta-robots](https://github.com/beta-robots/robotiq) repository.

```
<!--Import macro from 2-finger adaptative robotiq gripper-->
    <xacro:include filename="$(find robotiq_2f_model)/model/robotiq_2f_85.urdf.xacro" />
```
Following the structure of the imported macro, an instance of the gripper is defined, using as parameters the parent link to which the gripper is connected (`arm_left_robotiq_coupling`) and the `<origin>` item defining its relative location.

```
<!--ROBOTIQ 85mm Gripper instance creation-->
    <xacro:robotiq_2f_85 name="arm_left" parent="${prefix}link_robotiq_coupling" precise_collision="true" adaptive_transmission="false">
        <origin xyz="0 0 0.0039" rpy="0 0 ${pi}"/>
    </xacro:robotiq_2f_85>
```
### Changing Gripper
If the gripper, adapter plates, sensors or something else in the hardwaree setup change the links and joints that relates to the part/s changed should be modified, to check the changes launch again the test launch files as performed above.  