### Gripper Connection USB


Install the next package **robotiq_85_gripper** , or open the terminal into the src folder of your workspace and paste the next line:

`git clone https://github.com/waypointrobotics/robotiq_85_gripper.git `

Delete the folder _robotiq_85_simulation_ and compile your workspace (catkin_make).

Connect the Gripper to USB port of the computer and execute the launch file `robotiq_85.launch`

`roslaunch robotiq_85_bringup robotiq_85.launch run_test:=true`