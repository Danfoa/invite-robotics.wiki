This tutorial offers an example of integration of a 3D vision system almost independent of camera reference. For this example we will use a gazebo-simulated Intel Realsense RS200 camera to generate a PointCloud which will be used by Moveit to create an octmap representation of thhe world, allowing for non-real time reactivve planning and collsion avoidance of 3D sensed data objects.

The tutorial will cover:  

    -[ ] Setup of cameras/sensors mounted on the robot.
    -[ ] Configuration of octmap for collision avoidance and reactive planning.


![csda10f-vision](https://user-images.githubusercontent.com/8356912/40623419-99101f7e-626c-11e8-96da-a6181e612f02.png)
![voxel-grid-planning](https://user-images.githubusercontent.com/8356912/40623422-9b755f40-626c-11e8-9d01-e62eac6b155c.png)

# Setup of Cameras/Sensors mounted on the robot.

For setting up the camera you should have:

    1. Robot macro.xacro function
    2. Camera macro.xacro funcion

### Robot macro.xacro function
Depending on whether you are integrating the camera for gazebo-simulated operation or real-life operation you will need to choose which macro function to edit:

* `invite_motoma_gazebo/urdf/invite_csda10f.xacro`: URDF robot macro with gazebo parameters ready.
* `invite_motoma_moveit_config/urdf/invite_csda10f.xacro`: URDF robot macro for real-life operation.

_Using the gazebo macro, you should be able to operate real-life and simulated robots, we separate them since the gazebo package for this robot is under development_ 

### Camera macro.xacro function

For this tutorial we will use a simulated Intel Realsense RS200 camera to show the integration process, the camera itself has some requirements:

Clone the following packages on your catkin_workspace: 

* [robot_eyes](https://github.com/Danfoa/robot_eyes): PointCloud image processing pipeline and camera urdf description.
* [realsense_gazebo_plugin](https://github.com/SyrianSpock/realsense_gazebo_plugin): Plugin to allow camera simulation.

And build your workspace with `catkin_make`.

## Configure robot_description urdf.

The `invite_motoman_gazebo` package has an example (`cda10f__with_vision.xacro`)file for integrating the camera with respect to a robot link, this urdf description is mostly similar to the robot only description file (`invite_csda10f.xacro`) :

Import all macro functions required for the robot, including csda10f robot, grippers and realsense-rs200 camera.
```
<?xml version="1.0" ?>

<robot name="motoman_csda10f_with_rs200" xmlns:xacro="http://ros.org/wiki/xacro">
	<!-- Import macros required-->
	<xacro:include filename="$(find invite_motoman_gazebo)/urdf/urdf_src/motoman_csda10f_support/csda10f_macro.xacro" />
	<!--Import macro for left arm gripper-->
	<xacro:include filename="$(find invite_motoman_gazebo)/urdf/left_gripper_macro.xacro" /> 
  	<!--Import macro for right arm gripper-->
	<xacro:include filename="$(find invite_motoman_gazebo)/urdf/right_gripper_macro.xacro" /> 
    <!--Import realsense rs200 camera macro-->
    <xacro:include filename="$(find robot_eyes)/urdf/realsense-RS200.macro.xacro" />
 ```

Instance the camera and configura the csda10f alone
 ``` 
    <!-- Create camera instance -->
    <xacro:realsense-rs200 />

	<!--Create instance of the macros imported-->
	<!--Create an instance of YASKAWA Motoman CSDA10F robot-->
	<xacro:motoman_csda10f prefix=""/>
	<!--Create an instance of the right arm gripper macro-->
	<xacro:invite_csda10f_right_gripper prefix="arm_right_"/> 
	<!--Create an instance of the right left gripper macro-->
	<xacro:invite_csda10f_left_gripper prefix="arm_left_"/> 

    <...>
    <...>
    <...>

    <!-- Fix robot to Gazebo world -->
    <link name="world"/>
    <joint name="world-base_link-fixed" type="fixed">
        <parent link="world"/>
        <child link="base_link"/>
    </joint>
```
Attached camera main link to the robot, the camera instance of the robot has already configured all gazebo parameters and camera plugin to publish depth data.
```
  <!-- Place camera referenced to world frame  -->
  <joint name="realsense_joint" type="fixed">
    <parent link="base_link" />
    <child link="rs200_camera" />
    <origin xyz="0.35 0 1.20" rpy="0 0.5 0"/>
  </joint>

</robot>
```










