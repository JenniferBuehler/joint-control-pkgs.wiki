This package provides a collection of Gazebo plugins to control robot joints.

There are 4 plugins:

1. The main joint controller plugin *gzplugin_joint_control*
2. A joint state client *gzplugin_joint_state_client* which accepts sensor_msgs/JointState messages to set the joint targets.
3. A joint state publisher *gzplugin_joint_state_publisher* which publishes sensor_msgs/JointState messages with the current values in Gazebo.
4. Joint trajectory execution in the plugin *gzplugin_joint_trajectory_server*

### Including the plugins

Ensure that the following gazebo plugins are loaded with the model in the URDF, for example through a macro
as below.
There is an example setup in the package [jaco_on_table][jaco_on_table] which already includes this.

```xml
<xacro:macro name="gzplugin_joint_control" params="robot_components_namespace trajectory_param_namespace">
	<gazebo>
        <plugin name="gzplugin_joint_control" filename="libgazebo_joint_control.so">
            <robot_components_namespace>
                ${robot_components_namespace} 
            </robot_components_namespace>
        </plugin>
		<plugin name="gzplugin_joint_state_client" filename="libgazebo_joint_state_client.so">
            <robot_components_namespace>
                ${robot_components_namespace} 
            </robot_components_namespace>
        </plugin>
		<plugin name="gzplugin_joint_state_publisher" filename="libgazebo_joint_state_publisher.so">
            <robot_components_namespace>
                ${robot_components_namespace} 
            </robot_components_namespace>
        </plugin>
         <!-- OPTIONAL: Load the joint trajectory server -->
        <plugin name="gzplugin_joint_trajectory_server" filename="libgazebo_joint_trajectory_server.so"> 
            <robot_components_namespace>
                ${robot_components_namespace} 
            </robot_components_namespace>
            <trajectory_param_namespace>
                ${trajectory_param_namespace} 
            </trajectory_param_namespace>
        </plugin>
	</gazebo>
</xacro:macro>
```

Then, the macro can be invoked from your main robot URDF as follows:

```xml
<robot name="the_robot_name" xmlns:xacro="http://ros.org/wiki/xacro">
    <!-- ... -->
    <xacro:arg name="robot_components_namespace" default="<your-namespace>"/>
    <xacro:arg name="trajectory_param_namespace" default="<your-namespace>"/>
    <xacro:include filename="$(find jaco_gazebo)/urdf/gzplugin_joint_control.urdf.xacro"/>
    <xacro:gzplugin_joint_control robot_components_namespace="$(arg robot_components_namespace)"/>
                                  trajectory_param_namespace="$(arg trajectory_param_namespace)"/>
    <!-- ... -->
</robot>
```

The ``robot_components_namespace`` argument specifies the namespace used in your arm 
configuration file, see also the [arm components name manager][arm_components_name_manager_wiki].
You will have to specify (and load) your robot configuration as given in the template [JointsTemplate.yaml][JointsTemplate.yaml]:

``rosed arm_components_name_manager JointsTemplate.yaml``

The parameter ``robot_components_namespace`` used above is the same namespace which you use in
the yaml file as top-level namespace.

Similarly, the ``trajectory_param_namespace`` is the top-level namespace of the trajectory execution paramters,
as in the template [JointTrajectoryParamsTemplate.yaml][JointTrajectoryParamsTemplate.yaml]:

``rosed joint_trajectory_execution JointTrajectoryParamsTemplate.yaml``


### gzplugin_joint_control

The main joint controller

- acts as position *and* velocity controller, and
- provides the option to control the joints with *velocities* (gazebo::Joint::SetVelocity())
    instead of applying forces (gazebo::Joint::SetForce()).

Please also check out the [tutorial for Jaco in Gazebo][jaco_gazebo_tutorial] which guides you 
through using the example setup [jaco_on_table][jaco_on_table] with Gazebo and joint controllers.

**Adjusting parameters**

The joint controller will use PID controllers for which you can specify the
PID values in a yaml configuration file.
A template is provided in [ControlTemplate.yaml][ControlTemplate.yaml]:

``rosed gazebo_joint_control ControlTemplate.yaml``

When loading velocity controllers, other PID values are used than when
using position controllers. You can adjust values for *both* position *and* velocity
controllers in the YAML file.

**Why this own implementation?**

The local controller implementation tries to address a current limitation of the [gazebo_ros_control][gazebo_ros_control]
*DefaultRobotHWSim* implementation, which does not allow the simultaneous use of both
position and velocity PID controllers.
However to effectively use velocity controllers, also position controllers are required. More
details about why this is required are explained [on this wiki page][VelocityPositionControllers].

Meanwhile, the controllers may help to work around those issues.


### gzplugin_joint_state_client


### gzplugin_joint_state_publisher

Theh joint state publisher publishes sensor_msgs/JointState messages with the current values in Gazebo.

* You can set the topic to publish on with the ROS parameter ``publish_joint_states_topic``
* Use the parameter ``preserve_original_angles`` to specify a comma-separated list of joint names for
  which the original gazebo angles are to be published, instead of capping values to [-PI,PI].
  See also note below.

**Note**
It may be necessary to publish values uncapped ( *not* in range [-PI,PI])
when the lower limit is smaller than -PI.
When using Gazebo, currently it is not possible to use a lower limit value greater than
the higher limit in the URDF, e.g. [2.5..0.73].    
While this generally does not present a problem, it does in conjunction with MoveIt!.
MoveIt will detect an angle of eg. 3.0 as invalid if we have limits such as [-3.9..0.73].
So we need to publish angles in this range as well. This has to be done for all *revolute* joints
where lower limit value is greater than higher limit.
Use ROS paramter ``preserve_original_angles`` to specify comma-separated list of joint names
for which the original gazebo angles are to be published.


### gzplugin_joint_trajectory_server


The package [joint_trajectory_execution][joint_trajectory_execution]
offers a ROS action server which provides joint trajectory execution of
a [control_msgs/FollowJointTrajectoryAction][FollowJointTrajectoryAction].
This action server is used here for running on a Gazebo model.

The trajectories are executed by a controller which adjusts joint velocities on-line
according on how accurate the execution is happening. Please also refer to the documentation
of class [TrajectoryActionServer][TrajectoryActionServer] for details about this controller.


**Prerequisite**

In order to be able to execute a joint trajectory, you need to additionally
add the plugin *gazebo_joint_trajectory_server*, as described in the xml above,
here the relevant extract:

```xml
    <xacro:macro name="gzplugin_joint_control" params="robot_components_namespace">
        <gazebo>
            <!-- ... -->
            <!-- NOW MANDATORY: Load the joint trajectory server -->
            <plugin name="gzplugin_joint_trajectory_server" filename="libgazebo_joint_trajectory_server.so"> 
                <robot_components_namespace>
                    ${robot_components_namespace} 
                </robot_components_namespace>
                <trajectory_param_namespace>
                    ${trajectory_param_namespace} 
                </trajectory_param_namespace>
            </plugin>
        </gazebo>
    </xacro:macro>
```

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



[JacoControlConfig]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JacoControl.yaml
[JacoControlLocalConfig]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JacoControlLocalImpl.yaml
[gzplugin_joint_control.urdf.xacro]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/urdf/gzplugin_joint_control.urdf.xacro 
[gzplugin_ros_control.urdf.xacro]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/urdf/gzplugin_ros_control.urdf.xacro 
[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_on_table_gazebo.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_tutorial/jaco_on_table/launch/jaco_on_table_gazebo.launch
[jaco_on_table_gazebo_controlled.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_tutorial/jaco_on_table/launch/jaco_on_table_gazebo_controlled.launch
[JacoGazeboJointControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/include/jaco_gazebo/JacoGazeboJointControl.h
[JacoGazeboJointControlLocalImpl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/include/jaco_gazebo/JacoGazeboJointControlLocalImpl.h
[config/JointTrajectoryParams.yaml]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JointTrajectoryParams.yaml
[GazeboROSTutorial]: http://gazebosim.org/tutorials?tut=ros_control.
[KinovaJaco]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_joints]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_joints
[VelocityPositionControllers]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/Controlling-joints-with-velocity-commands
[JacoROSControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Using-gazebo_ros_control-for-the-Jaco-arm
[joint_state_publisher]: http://wiki.ros.org/joint_state_publisher
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[FollowJointTrajectoryAction]: http://docs.ros.org/hydro/api/control_msgs/html/action/FollowJointTrajectory.html
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_gazebo_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Jaco-example-in-Gazebo
[TrajectoryActionServer]: https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/joint_trajectory_execution/include/joint_trajectory_execution/TrajectoryActionServer.h
[arm_components_name_manager_wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/Arm-components-name-manager
[JointsTemplate.yaml]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/config/JointsTemplate.yaml
[JointTrajectoryParamsTemplate.yaml]: https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/joint_trajectory_execution/config/JointTrajectoryParamsTemplate.yaml
[ControlTemplate.yaml]: https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/config/ControlTemplate.yaml
[joint_trajectory_execution]: https://github.com/JenniferBuehler/joint-control-pkgs/tree/master/joint_trajectory_execution
