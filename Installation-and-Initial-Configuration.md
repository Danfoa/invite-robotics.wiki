# Installation instructions 
The following section will explain the required steps to bring the project to work. It is assumed that a ROS [full desktop installation ](http://wiki.ros.org/kinetic/Installation/Ubuntu) is already present.

1.  Clone the following repositories, into your catkin workspace or a new catkin workspace (see [this tutorial](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) for instructions on the creation of catkin workspaces):
* This project, 
* [motoman_csda10f_support](https://github.com/amrith1007/motoman_experimental/tree/kinetic-devel/motoman_csda10f_support) (after cloining this repository remove all packages but the `motoman_csda10f_support`).
* [Motoman packages](http://wiki.ros.org/motoman)
* [Betha-Robots](https://github.com/beta-robots/robotiq/tree/new_2_finger_models/robotiq_2f_hw_usb) 
* [Robotiq](https://github.com/ros-industrial/robotiq) (After cloning remove all `robotiq_s_...` and force sensor packages)

_For most of this repositories installation through apt-get or synaptic is not possible_

2. Run the following commands on your terminal:
```
# Move to root of workspace
cd [path_to_your_catkin_package]
# Install all dependencies of packages in workspace
rosdep install --from-paths src --ignore-src -r -y
# Build your workspace
catkin_make
source devel/setup.bash
```
If `catkin_make` is not successful try installing the following packages: 
```
sudo apt-get update
sudo apt-get install libmodbus-dev ros-kinetic-soem ros-kinetic-controller-manager ros-kinetic-socketcan-interface ros-kinetic-joint-limits-interface
```
And try running step (2) again.

 



