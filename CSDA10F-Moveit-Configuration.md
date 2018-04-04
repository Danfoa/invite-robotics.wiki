# CSDA10F Moveit Configuration

The [invite_motoman_moveit_config](https://github.com/Danfoa/invite-robotics/tree/stable/invite_motoman_moveit_config) package host the MoveIt! configuration of the Motoman CSDA10F with robotiq (85mm and 140mm stroke) [2-finger adaptive grippers](https://robotiq.com/support/2-finger-adaptive-robot-gripper).

## Move Groups

The following move groups were configured:
* `csda10f`: Move group of all actuated joints in the CSDA10F robot.
* `arms`:  Move group of both arms without the torso joint.
* `arm_left`: Move group of all the joints in the left arm with the 85mm Robotiq gripper.
* `arm_right`: Move group of all the joints in the right arm with the 140mm Robotiq gripper.
* `torso`: Move group with only the torso as actuated joint.

In order to see the move groups in link level detail, launch the Moveit setup assistant and go through the configuration.
```
roslaunch invite_motoman_moveit_config setup_assistant.launch
```
![final](https://user-images.githubusercontent.com/8356912/38282211-9613ba4c-3774-11e8-88ec-1848b63b7a98.png)
_Top left clockwise: `csda10f`, `arms`, `arm_left`, `arm_right`_
## End effectors
Both robotiq grippers are already configured as end effectors with TCP in the `arm_left_link_tcp` and `arm_right_link_tcp` links.

![37992258-7c5dc7dc-320b-11e8-8a8a-cf8d08433623](https://user-images.githubusercontent.com/8356912/38282338-38129778-3775-11e8-90da-3661dd5368fe.png)
 _left_gripper, right_gripper_

## Kinematic Solver

* `csda10f`:  _KDL_kinematics_plugin_
* `arms`:   _KDL_kinematics_plugin_
* `arm_left`: _trac_ik_kinematics_plugin_
* `arm_right`: _trac_ik_kinematics_plugin_
* `torso`:  _KDL_kinematics_plugin_

 [Track_IK](https://bitbucket.org/traclabs/trac_ik) is selected since it has proven its superiority over KDL over a different set of robots (none of them Motoman), specifically on 7 DoF arms used in two arm robots (i.g. Valkyre, Pr2, Baxter, Robonaut). Currently it doesnt support mimic joints which makes it impossible to integrate over any moove group that uses the torsoo joint. 

 <img src="https://user-images.githubusercontent.com/8356912/38168982-5c523022-355d-11e8-96eb-1c79a1f6dd19.png" width="700">

_Comparison between KDL and Track IK kineamics solvers_
