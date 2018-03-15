This package provides a collection of Gazebo plugins to control robot joints.

There are 4 plugins:

1. The main joint controller plugin *gzplugin_joint_control* which
   implements some PID controllers to control any robot (provided the right
   configuration .yaml files).
   Described in more detail [below](#gzplugin_joint_control).
2. A joint state client *gzplugin_joint_state_client* which
   accepts sensor_msgs/JointState messages to set the joint targets and
   uses the main joint controller *gzplugin_joint_control* to control the robot.
   Described in more detail [below](#gzplugin_joint_state_client).
3. A joint state publisher *gzplugin_joint_state_publisher* which publishes
   sensor_msgs/JointState messages with the current values in Gazebo.
   Described in more detail [below](#gzplugin_joint_state_publisher).
4. Joint trajectory execution in the plugin *gzplugin_joint_trajectory_server*
   Described in more detail [below](#gzplugin_joint_trajectory_server).


## How to use

This section provides a brief HOWTO for using the plugins with your own robot.

Make sure you have followed the [install instructions](Install) before you start.

An example using a simplified version of the
[rrbot](https://github.com/ros-simulation/gazebo_ros_demos)
can be found in the directory
[gazebo_joint_control/rrbot_example](https://github.com/JenniferBuehler/joint-control-pkgs/tree/master/gazebo_joint_control/rrbot_example).

To start the example rrbot:

``roslaunch gazebo_joint_control rrbot_simplified_gazebo.launch``

A good point to start is to look at the [rrbot example launch file](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/rrbot_example/launch/rrbot_simplified_gazebo.launch).

A more complex example can be found in the package [jaco_on_table][jaco_on_table].

### 1. Robot configuration

For the plugins to work, you will need the
[arm components name manager][arm_components_name_manager_wiki]
and you need to configure it for your robot. You can us the template 
[JointsTemplate.yaml][JointsTemplate.yaml]
and adjust it for your robot.    
Copy the template to your package and adjust it:

```bash
roscp arm_components_name_manager JointsTemplate.yaml <PATH-TO-YOUR-PACKAGE>/JointConfig.yaml
```

Note that specifying position and velocity controllers is required to use the 
joint control plugin (see also [this wiki page][VelocityPositionControllers]
for more about the controller implementation provided with this package).
You can choose any names for the controllers.
You will need to use the same names to set up the joint control plugin (we will do this shortly).
You need to specify one controller for each of your robot joints you wish to control.
See also [the rrbot example config](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/rrbot_example/config/JointConfig.yaml).

Don't forget to load the parameters for your robot in the launch file:

```xml
  <!-- load the arm components configuration -->
  <rosparam command="load" file="$(find YOUR_PACKAGE)/JointConfig.yaml"/>
```

**Prerequisite for joint control**

To use the joint control plugin you will also need to adjust the configuration of
[ControlParams.yaml](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/config/ControlTemplate.yaml)
for your robot by adding the joint name. You can use the following template and adjust
for your own robot:

```bash
roscp gazebo_joint_control ControlTemplate.yaml <PATH-TO-YOUR-PACKAGE>/ControlParams.yaml
```

You need to specify one controller for each of your robot joints you wish to control.
You may choose to leave the PID values at their defaults in the template
to start with, you can adjust them later when you try it out.
See also the [rrbot example config](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/rrbot_example/config/ControlParams.yaml).

Don't forget to load the parameters from your launch file:

```xml
  <!-- Load joint controller configurations from YAML file to parameter server -->
  <rosparam file="$(find PATH-TO-YOUR-PACKAGE)/ControlParams.yaml" command="load"/> 
```

To control the robot joints via ``sensor_msgs/JointState`` messages (as will be
done in the following of this guide), you will need to use the
plugin [gzplugin_joint_state_client](#gzplugin-joint-state-client) which
receives the messages and forwards the desired state to the joint controller.
You can set the topic on which
the *gzplugin_joint_state_client* receives the messages with the ROS parameter
``joint_control_topic``, e.g. set it in your launch file:

```xml
<rosparam param="joint_state_control_topic">YOUR_CHOSEN_TOPIC</rosparam>
```

To send messages to the client, you can publish ``sensor_msgs/JointState``
messages on YOUR_CHOSEN_TOPIC yourself, or you can use the publicly available
[joint_state_publisher](http://wiki.ros.org/joint_state_publisher),
which conveniently comes with a GUI.
The *joint_state_publisher* will need to use the same topic as
the *gzplugin_joint_state_client*. You can achieve this by re-mapping the topic
in your launch file:

```xml
  <!-- joint_state_publisher is the GUI to set the target joint angles. -->
  <!-- It publishes to joint_states, which we will remap to joint_control -->
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="true" />
    <param name="rate" value="10" />
    <remap from="joint_states" to="YOUR_CHOSEN_TOPIC"/>
  </node>
```

**Prerequisite for joint trajectory execution plugin**

To use the joint trajectory execution plugin, you will need
to set parameters for it as well. You can use the template
[JointTrajectoryParamsTemplate](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/joint_trajectory_execution/config/JointTrajectoryParamsTemplate.yaml).

```bash
roscp joint_trajectory_execution JointTrajectoryParamsTemplate.yaml <PATH-TO-YOUR-PACKAGE>/JointTrajectoryParams.yaml
```

See also the [rrbot example config](https://github.com/JenniferBuehler/joint-control-pkgs/blob/master/gazebo_joint_control/rrbot_example/config/JointTrajectoryParams.yaml).

### 2. Including the plugins in your URDF

You need to load the following gazebo plugins with the model in your URDF,
for example through a macro as below.
You can copy this for your own robot and
save it to a file, which will be called ``FILE_WITH_YOUR_MACRO.xacro`` in the following.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root 
  xmlns:sensor="http://playerstage.sourceforge.net/gazebo/xmlschema/#sensor"
  xmlns:controller="http://playerstage.sourceforge.net/gazebo/xmlschema/#controller"
  xmlns:interface="http://playerstage.sourceforge.net/gazebo/xmlschema/#interface"
  xmlns:xacro="http://ros.org/wiki/xacro">

<xacro:macro name="gzplugin_joint_control"
  params="robot_components_namespace
          trajectory_param_namespace
          load_trajectory_server:=false">
  <gazebo>
    <plugin name="gzplugin_joint_control" filename="libgazebo_joint_control.so">
      <robot_components_namespace>
          ${robot_components_namespace} 
      </robot_components_namespace>
    </plugin>
    <!-- Load the joint state controller client -->
    <!-- will subscribe to topic read from ROS parameter publish_joint_states_topic -->
    <plugin name="gzplugin_joint_state_client" filename="libgazebo_joint_state_client.so">
      <robot_components_namespace>
          ${robot_components_namespace} 
      </robot_components_namespace>
    </plugin>
    <!-- OPTIONAL: Load the joint state publisher -->
    <!-- will publish to topic read from ROS parameter publish_joint_states_topic -->
    <!--
    <plugin name="gzplugin_joint_state_publisher" filename="libgazebo_joint_state_publisher.so">
      <robot_components_namespace>
          ${robot_components_namespace} 
      </robot_components_namespace>
    </plugin>
    -->
    <!-- OPTIONAL: Load the joint trajectory server -->
    <xacro:if value="${load_trajectory_server}">
      <plugin name="gzplugin_joint_trajectory_server" filename="libgazebo_joint_trajectory_server.so"> 
        <robot_components_namespace>
            ${robot_components_namespace} 
        </robot_components_namespace>
        <trajectory_param_namespace>
            ${trajectory_param_namespace} 
        </trajectory_param_namespace>
      </plugin>
    </xacro:if>
  </gazebo>
</xacro:macro>
</root>
```

The *gzplugin_joint_state_publisher* is commented out because it's not used 
in the following. It's been left in there in case you want to try it out, 
you just need to remove the comment markers.

The macro can be invoked from your main robot URDF as follows.
Insert this into your robot URDF 
(note that loading the trajectory execution plugin is disabled by default
in parameter ``load_trajectory_server``):

```xml
  <!-- load the joint control plugins -->
  <xacro:arg name="robot_components_namespace" default="rrbot"/>
  <xacro:arg name="trajectory_param_namespace" default="rrbot"/>
  <xacro:include filename="$(find YOUR-PACKAGE)/FILE_WITH_YOUR_MACRO.xacro"/>
  <xacro:gzplugin_joint_control robot_components_namespace="$(arg robot_components_namespace)"
                                trajectory_param_namespace="$(arg trajectory_param_namespace)"
                                load_trajectory_server="false"/>
```

The ``robot_components_namespace`` argument specifies the namespace used in your arm 
configuration file of the [arm components name manager][arm_components_name_manager_wiki]
(see [above](#1-robot-configuration)).
Similarly, the ``trajectory_param_namespace`` is the namespace of the trajectory execution paramters
as in the template [JointTrajectoryParamsTemplate.yaml][JointTrajectoryParamsTemplate.yaml]
(see [above](#1-robot-configuration)).

### 3. Adjusting parameters

When you first try the controls of your robot, it may still collapse or show
weird behaviour.

The first two things to check are:

* Adjust the PID values you set in the control plugin parameters
  (see [above](#1-robot-configuration)):    
  ``rosed YOUR-PACKAGE ControlParams.yaml`` 
* Adjust the max force and velocities you allowed in the arm components
  manager configuration file (see [above](#1-robot-configuration)):    
  ``rosed YOUR-PACKAGE JointConfig.yaml``  

Try the example rrbot and see how changing parameters influences the behaviour:

``roslaunch gazebo_joint_control rrbot_simplified_gazebo.launch``

To adjust the max allowed forces and velocities:

``rosed gazebo_joint_control JointConfig.yaml``

To adjust PID values:

``rosed gazebo_joint_control ControlParams.yaml``





## Desciption of plugins

This section gives a brief description of the individual plugins.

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
A template is provided in [gazebo_joint_control/ControlTemplate.yaml][ControlTemplate.yaml].

You can adjust the PID values for position and velocity controllers in the YAML file.

**Why this own implementation?**

The local controller implementation tries to address a current limitation of the [gazebo_ros_control][gazebo_ros_control]
*DefaultRobotHWSim* implementation, which does not allow the simultaneous use of both
position and velocity PID controllers.
However to effectively use velocity controllers, also position controllers are required. More
details about why this is required are explained [on this wiki page][VelocityPositionControllers].

Meanwhile, the controllers may help to work around those issues.

### gzplugin_joint_state_client

This is a gazebo plugin which accepts ``sensor_msgs/JointState`` messages to
set the joint targets in the Gazebo model JointController.
To use this client, you will need the *gzplugin_joint_control* plugin loaded as well.

You can then send joint state messages to set the robot to a joint state.

The topic to subscribe to is read from ROS parameter ``joint_state_control_topic``.


### gzplugin_joint_state_publisher

The joint state publisher publishes sensor_msgs/JointState messages with the current values in Gazebo.

* You can set the topic to publish on with the ROS parameter ``publish_joint_states_topic``
* Use the ROS parameter ``preserve_original_angles`` to specify a comma-separated list of joint names for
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

Please also see the [joint_trajectory_execution wiki page][joint_trajectory_execution_wiki].

**Prerequisite**

In order to be able to execute a joint trajectory in Gazebo with the plugin,
you need to additionally use the plugin *gazebo_joint_trajectory_server*.
See also the xacro macro [described earlier](#2-including-the-plugins-in-your-urdf).
Set ``load_trajectory_server`` to true in your robot URDF when calling the
macro:

```xml
  ...
  <xacro:gzplugin_joint_control robot_components_namespace="$(arg robot_components_namespace)"
                                trajectory_param_namespace="$(arg trajectory_param_namespace)"
                                load_trajectory_server="true"/>
  ...                                
```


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
[joint_trajectory_execution_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/joint_trajectory_execution 

