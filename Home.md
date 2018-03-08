# Installation instructions 
The following section will explain the required steps to bring the project to work. It is assumed that a ROS [full desktop installation ](http://wiki.ros.org/kinetic/Installation/Ubuntu) is already present.

1.  Clone this project, [Betha-Robots](https://github.com/beta-robots/robotiq/tree/new_2_finger_models/robotiq_2f_hw_usb) and [Robotiq](https://github.com/ros-industrial/robotiq) repositories, into your catkin workspace or a new workspace (see [this tutorial](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) for instructions on the creation of catkin workspaces)

2. The last two repositories will be cloned to a folder called `robotiq`, all packages must be joined together under the same folder, or one of the folders names must change its name (i.g. robotiq-betha-robots). Remove all robotiq_s_model and force sensor packages from the [Robotiq](https://github.com/ros-industrial/robotiq) repository since they will not be used.

3. Run the following commands on your terminal:
```
# Move to root of workspace
cd [path_to_your_catkin_package]
# Install all dependencies of packages in workspace
rosdep install --from-paths src --ignore-src -r -y
# Build your workspace
catkin_make
```
If catkin make is not successful try installing the following packages: 
```
sudo apt-get install libmodbus-deb
sudo apt-get install ros-kinetic-soem
sudo apt-get install ros-kinetic-controller-manager
sudo apt-get install ros-kinetic-socketcan-interface
sudo apt-get install ros-kinetic-joint-limits-interface
```
And try running step (3) again.

 



