# Tutorial: Connect to robot controller
This tutorial covers:
* Explanation of the connection process with the FS100 Motoman controller
* Operation of the CSDA10F robot through Rviz and Moveit interfaces.

It is important to note that some of the content is taken from the [motoman_driver tutorial "Using the Motoman FS/DX interface"](http://wiki.ros.org/motoman_driver/Tutorials/Usage), and that it is recomended to the user to refer to this tutorial for further understanding.
### Disclaimer
This tutorial is under betha development. 

## Preparation

Prior to executing ROS motion
    
* Make sure the FS/DX controller is ready:

   * Installation and setup of MotoROS driver must be complete
   
   * Pendant key switch must be in Remote mode

   * The E-stop latch must be released

* "robot_enable" service is called.

    When a new ROS motion command is received, the robot will check for the required conditions. If the controller is not ready to execute motion, an [error message](http://wiki.ros.org/motoman_driver/Troubleshooting#trajectory_ABORTED) will be printed, and the motion command will be rejected. Make sure to re-enable the robot by calling "robot_enable" again before re-sending the motion commands.

* After the motion is complete, call the "robot_disable". This stops the job when the Motoplus is in the IDLE state.

## Connect with the robot controller
To iniate connection with the robot contoller it is required to know the IP address of the controller, once we know it type the following in the terminal.

```
roslaunch invite_motoman_support robot_interface_streaming_csda10f.launch robot_ip:="<controller_ip>"
```
_Replace <controller_ip> for the ip address of the controller_

This launch file loads specific parameters of the CSDA10F robot and start the [motoman_driver robot_multigroup_interface_streaming_fs100.launch](https://github.com/ros-industrial/motoman/blob/kinetic-devel/motoman_driver/launch/robot_multigroup_interface_streaming_fs100.launch) to bring all the required interface nodes to achive comunication and robot operation.

If no error appear, a way to test the connection is to see the joint positions, to do this open a new terminal and type:
```
rostopic echo joint_states
```
This will publish all the messages of the _joint_states_ topic, which is used by the robot controller to comunicate back to the ROS computer the current position of all joints.

## Operate the robot through Rviz and Moveit graphical interface

Using the Rviz and Moveit interfaces we could visualize in real-time the status of the robot and controll it (plan movements) using Moveit motion planning framework.

In order to accomplish this you need to open a new terminal and type:

```
roslaunch invite_motoman_moveit_config moveit_planning_execution
.launch robot_ip:="<robot_ip>"
```

This file launch the previously used _robot_interface_streaming_csda10f.launch_ (openning a connection with the robot controller), a robot state publisher, the move group interface and finally Rviz.

## Configuration files requirements 

### [csda10f_motion_interface.yaml](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_support/config/csda10f_motion_interface.yaml)
This file defines the mapping between various motion groups on the robot controller, for both state information and motion control. The parameter `topic_list` parameter is used by various nodes of the `motoman_driver` package on startup.

```
topic_list:
    - name: csda10f_r1_controller
      ns: csda10f
      group: 1
      joints: ['arm_left_joint_1_s','arm_left_joint_2_l','arm_left_joint_3_e','arm_left_joint_4_u','arm_left_joint_5_r','arm_left_joint_6_b','arm_left_joint_7_t','arm_left_joint_tool0','arm_left_joint_tcp']
    - name: csda10f_r2_controller
      ns: csda10f
      group: 2
      joints: ['arm_right_joint_1_s','arm_right_joint_2_l','arm_right_joint_3_e','arm_right_joint_4_u','arm_right_joint_5_r','arm_right_joint_6_b','arm_right_joint_7_t','arm_right_joint_tool0','arm_right_joint_tcp']
    - name: csda10f_b1_controller
      ns: csda10f
      group: 3
      joints: ['torso_joint_b1']
    - name: csda10f_b2_controller
      ns: csda10f
      group: 4
      joints: ['torso_joint_b2']
```
### [joint_names_csda10f.yaml](https://github.com/Danfoa/invite-robotics/blob/developmental/invite_motoman_support/config/joint_names_csda10f.yaml)
This file defines the naming convention of all the robot joints, this is required since the standard ROS naming convention is not used commonly for Motoman robots.

The `controller_joint_names` parameter is used by the `robot_state_interface` and `joint_trajectory_interface` nodes from the `motoman_driver` package.

_Note/To-Do: The ordering of the joint names is something to be confirmed, currently we do not have confirmation whether this is the correct order_
```
controller_joint_names: ['arm_left_joint_1_s','arm_left_joint_2_l','arm_left_joint_3_e'
,'arm_left_joint_4_u','arm_left_joint_5_r','arm_left_joint_6_b','arm_left_joint_7_t',
'arm_right_joint_1_s','arm_right_joint_2_l','arm_right_joint_3_e','arm_right_joint_4_u',
'arm_right_joint_5_r','arm_right_joint_6_b','arm_right_joint_7_t','torso_joint_b1','torso_joint_b2']
```
