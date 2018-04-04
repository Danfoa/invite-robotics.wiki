# Installation instructions 
The following section will explain the required steps to bring the project to work. 

Initially this repository support ROS Kinetic and newer distributions.
## Prerequisites 
* **ROS Kinetic**: For obtaining and configuring ROS follow the installation instructions for [full-desktop kinetic installation](http://wiki.ros.org/kinetic/Installation/Ubuntu).
* **Catkin workspace**: If you don't have a workspace already configured follow this [instructions](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) to create one (it is recommended to create it in a directory where you have full access permissions).

## Required Repositories

Clone [this](https://github.com/Danfoa/invite-robotics) and the following repositories in your catkin workspace: 
* [Motoman packages - Kinetic Devel](http://wiki.ros.org/motoman)
* [Motoman experimental - motoman_csda10f_support](https://github.com/amrith1007/motoman_experimental/tree/kinetic-devel/motoman_csda10f_support) (Only the `motoman_csda10f_support` package is required, after cloning delete all other packages of this repo).
* [Betha-Robots](https://github.com/beta-robots/robotiq/tree/new_2_finger_models/robotiq_2f_hw_usb) 
* [Robotiq](https://github.com/ros-industrial/robotiq) (After cloning remove the `robotiq_force_torque_sensor` package and `robotiq_s_...gazebo` packages)

_For most of this repositories installation through apt-get or synaptic is not possible_
## Dependencies 
Run the following commands on your terminal:
```
# Install third party dependencies
sudo apt-get update
sudo apt-get install libmodbus-dev ros-kinetic-soem ros-kinetic-controller-manager ros-kinetic-socketcan-interface ros-kinetic-joint-limits-interface ros-kinetic-trac-ik-kinematics-plugin
# Move to root of workspace
cd [path_to_your_catkin_package]
# Install all dependencies of packages in workspace
rosdep install --from-paths src --ignore-src -r -y
# Build your workspace
catkin_make
source devel/setup.bash
```
## Build catkin workspace
To check that all dependencies were installed, type the following commands on your terminal.
```
# Move to root of workspace
cd [path_to_your_catkin_package]
# Build catkin workspace, this will compile all node files and check for dependencies errors
catkin_make
```
Once the workspace build process is completed you are ready to start playing...have fun.
### Install missing dependencies
If the catkin build fail, it occurs usually to missing package dependencies or missing third party (non-ros) packages. When this occurs the build log in the terminal indicates the name of the package dependency that it is missing, then try:
```
sudo apt-get update ros-kinetic-[package-name]
# separate the package name words with a '-'
```   
If package is not found it is probably a third party dependency, google the name of the package and search for installation instructions :s.

## Recommendations

### IDE - Integrated Developing Environment
It is strongly recommended to use an IDE to edit and manage the Catkin workspace and all ROS related files, there are [several IDS's available](http://wiki.ros.org/IDEs) that work properly with ROS, you can select the one you want, but we recommend to use [RoboWare Studio](http://www.roboware.me/#/home) since it is an free and specifically design for ROS application development.

_Note: That you can use multiple IDS's_


