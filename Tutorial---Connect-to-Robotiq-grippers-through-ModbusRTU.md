### Tutorial: Connect to Robotiq grippers through Modbus RTU 

This tutorial covers the connection and control of both Robotiq grippers (85 and 150mm stroke ones) with a ROS computer through the Modbus RTU interface.

## Preparation
Prior to execute control of the grippers

* Make sure you have connected a [_2-finger adaptive gripper model_](https://robotiq.com/support/2-finger-adaptive-robot-gripper) to a USB port of your computer. The RS-485 to USB converter _ACC-ADT-USB-RS485_ that comes by default when you order this grippers allow to connect the 2-finger gripper directly to a computer through a USB 2.0 port using Modbus RTU communication protocol (_see image for connection instructions_). 
![usb-connection](https://user-images.githubusercontent.com/8356912/39091634-87ca4292-45bd-11e8-8f36-6007056356fc.png)


## Modbus RTU configuration
 
 By default the grippers come configured with the following communication parameters. For now we are going to test only one gripper at the time (TO-DO: instructions for changing the Slave ID of the second gripper).

![modbusrtu-default](https://user-images.githubusercontent.com/8356912/39029174-1478eec2-4420-11e8-95df-ce2a88106bc7.png)

_NOTE: To test your gripper and the serial interface you can try the windows driver as explained in the [Robotiq software installation page](https://robotiq.com/support/2-finger-adaptive-robot-gripper/software-robotiq-user-interface-instruction-manual?301=%2Fsupport%2Fdisplay%2FRUI%2F3.1(%5B%2B%5D)Software(%5B%2B%5D)Installation), specifically in chapters 6, 7 and 8_.

### Serial Port Configuration

To control the gripper over a serial port, you may need to give proper privileges to the user:
```
usermod -a -G dialout <YOUR_USERNAME>
# or try
sudo adduser <YOUR_USERNAME> dialout
```
To find out the port on which the controller is connected, use:
```
dmesg | grep tty
```
The output should look something similar to:
```
[####.#####] usb 1-2: FTDI USB Serial Device converter now attached to ttyUSB0
```
If no other usb device is around, the default port should be `ttyUSB0`. Note the port number since it will be used later.

## Connect to the gripper (Alternative 1)
This alternative uses the `robotiq_c_model_control` package of the ros/robotiq repository (already installed).

First launch the following file:
```
roslaunch invite_motoman_support test_robotiq_gripper_connection.launch com_port:="<COM_PORT>"
```
_replace <COM_PORT> with the name of the port previously found, i.g. `ttyUSB0`._

If connection is achived a simple controller node will be launch allowing the user to control the gripper with keyboard shortcuts:
```
Available commands

r: Reset
a: Activate
c: Close
o: Open
(0-255): Go to that position
f: Faster
l: Slower
i: Increase force
d: Decrease force
```
Please do a `Reset` and then an `Activate`, and then try any of the other commands.

## Connect to the gripper (Alternative 2)

Clone the following package in your `src` folder of your catkin workspace:

`git clone https://github.com/waypointrobotics/robotiq_85_gripper.git `

Delete the folder _robotiq_85_simulation_ and compile your workspace:
```
  cd <PATH_TO_YOUR_CATKIN_WORKSPACE>
  catkin_make
```
Connect the Gripper to USB port of the computer and execute the launch file `robotiq_85.launch`

```
roslaunch robotiq_85_bringup robotiq_85.launch run_test:=true comport:="<COM_PORT>"
```
_replace <COM_PORT> with the name of the port previously found, i.g. `ttyUSB0`._