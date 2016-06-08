This package  offers a ROS action server which provides joint trajectory execution of
a [control_msgs/FollowJointTrajectoryAction][FollowJointTrajectoryAction].

The trajectories are executed by a controller which adjusts joint velocities on-line
according on how accurate the execution is happening. Please also refer to the documentation
of class [TrajectoryActionServer][TrajectoryActionServer] for details about this controller.

There is a Gazebo plugin which uses this trajectory action server, which is described
[on the gazebo_joint_control wiki][gazebo_joint_control_wiki].

Please also refer to the [tutorial for Jaco in Gazebo][jaco_gazebo_tutorial].

**Adjusting trajectory execution parameters**

Use the template [JointTrajectoryParamsTemplate.yaml][JointTrajectoryParamsTemplate.yaml]
and set the right values for your robot.

``rosed joint_trajectory_execution JointTrajectoryParamsTemplate.yaml``

This configuration file will need to be loaded on the ROS paramter server.

The trajectory execution works most accurately if the robot is controlled by velocity controllers (i.e. sending
velocity commands to the joints). 
The trajectory can also be executed with position controllers *instead* of velocity controllers. 
To use position controllers, set *use_angle_poses: true* and *use_online_control: false* in the YAML file.


[TrajectoryActionServer]: https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/joint_trajectory_execution/include/joint_trajectory_execution/TrajectoryActionServer.h
[JointTrajectoryParamsTemplate.yaml]: https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/joint_trajectory_execution/config/JointTrajectoryParamsTemplate.yaml
[jaco_gazebo_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Jaco-example-in-Gazebo
[gazebo_joint_control_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/gazebo_joint_control
[FollowJointTrajectoryAction]: http://docs.ros.org/hydro/api/control_msgs/html/action/FollowJointTrajectory.html
