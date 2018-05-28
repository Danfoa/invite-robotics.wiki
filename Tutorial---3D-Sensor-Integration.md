This tutorial offers an example of integration of a 3D vision system almost independent of camera reference. For this example we will use a gazebo-simulated Intel Realsense RS200 camera to generate a Point Cloud which will be used by Moveit to create an octomap representation of the world, allowing for non-real time reactive planning and collision avoidance of 3D sensed data objects.

The tutorial will cover:  

    -[x] Setup of cameras/sensors mounted on the robot.
    -[x] Configuration of octomap for collision avoidance and reactive planning.


![csda10f-vision](https://user-images.githubusercontent.com/8356912/40623419-99101f7e-626c-11e8-96da-a6181e612f02.png)
![voxel-grid-planning](https://user-images.githubusercontent.com/8356912/40623422-9b755f40-626c-11e8-9d01-e62eac6b155c.png)
_Octomap creation from PointCloud2 data obtained from simulated Intel Realsense RS200 camera, allowing non-realtime reactive planning_
# Launching
This example can be seen by launching:
```
roslaunch invite_motoman_gazebo invite_test_vision.launch 
```
_This launch file has by default no GUI for Gazebo in order to improve performance, nevertheless you can set the parameter `gazebo_gui:=true`_

Await for all the Nodes to load and configure properly and then launch:
```
roslaunch invite_motoman_moveit_config moveit_planning_execution_invite_gazebo.launch
```
# Setup of Cameras/Sensors mounted on the robot.

For setting up the camera you should have:

1. Robot macro.xacro function
2. Camera macro.xacro function: This macro definition must have the sensor gazebo plug-in already defined.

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

## Configure robot URDF with camera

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
# Configuration of octomap for collision avoidance and reactive planning.
Moveit offers a service to process PointCloud of Depth images in order to create octomaps; a voxelization of the depth information in order to obtain geometric primitives that can be easily process for collision avoidance. The octtrees structures allow for easy detection of new cloud data and stable object for reduction of processing time.

The configuration instructions can be found in [Moveit's perception tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/perception_configuration/perception_configuration_tutorial.html?highlight=perception)

## `sensors` ros parameter:

You require a YAML configuration file describing some parameters of the sensor to use, for the case of the RS200 this file is: 

[sensors_rs200.yaml]:(https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_moveit_config/config/sensors_rs200.yaml)
```
sensors:
  - sensor_plugin: occupancy_map_monitor/PointCloudOctomapUpdater   # Plugin to create octmap from PointCloud2 data (do not change)
    point_cloud_topic: /realsense/camera/depth_registered/points    # Topic to which the PointCloud2 data is being publish.
    max_range: 3.0                                                  # Max range for considering cloud point for voxelization (distance of point to camera origin)
    point_subsample: 1                                              
    padding_offset: 0.1                                             # Size of the padding in cm
    padding_scale: 1.0                                              # Scale of padding 
    filtered_cloud_topic: /moveit/points/self_filtered              # Topic to which the self filtered cloud will be published (Cloud data without points belonging to robot geometries)
```

This parameter file is being load by the [invite_motoman_moveit_config/launch/sensor_manager.launch.xml](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_moveit_config/launch/sensor_manager.launch.xml) which at the time is being called by the [move_group.launch](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_moveit_config/launch/move_group.launch). 

## Octomap parameters
You should also edit the octomap parameters on the [motoman_csda10f_moveit_sensor_manager.launch.xml
](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_moveit_config/launch/motoman_csda10f_moveit_sensor_manager.launch.xml), specifically the `octmap_frame` which should be a frame to which also your robot is referenced to (i.e. it should not be a frame belonging to the robots links, but rather a static global frame)
```
    <!-- Params for the octomap monitor -->
    <param name="octomap_frame" type="string" value="base_link" />
    <param name="octomap_resolution" type="double" value="0.025" />
    <param name="max_range" type="double" value="5.0" />
```