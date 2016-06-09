### Step 1. Install required system packages (only on ROS Jade)

Following system libraries are required if you would like to use the specified packages.

- gazebo (ubuntu package *libgazebo{version}-dev*, using the version number for your ROS release)

For example, if you are on Ubuntu/Debian and ROS Jade, install them with:

``sudo apt-get install libgazebo5-dev``

### Step 2. Install required catkin packages

The following catkin packages are required:

- Standard ROS packages incl. xacro and urdf
- [gazebo_ros][gazebo_ros]
- [roslint][roslint] (only while the packages are still in beta)

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-gazebo-ros \
    ros-<distro>-roslint
```

### Step 3. Install the required repositories

You will need the following packages in your catkin workspace:

- [arm_components_name_manager][arm_components_name_manager] in repository [convenience-pkgs][convenience-pkgs]
- [convenience_math_functions][convenience_math_functions] in repository [convenience-pkgs][convenience-pkgs]
- All packages in this repository: [joint-control-pkgs][joint-control-pkgs].

Clone the depending repositories into your catkin workspace:

```
cd <catkin_ws>/src
git clone https://github.com/JenniferBuehler/convenience-pkgs.git
git clone https://github.com/JenniferBuehler/joint-control-pkgs.git
```

**Compile**
 
To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```

### Step 4 [Optional]. Generate doxygen documentation

You can generate doxygen documentation for the following packages:

```
catkin_make joint_trajectory_execution_doc
catkin_make gazebo_joint_control_doc
```

the documentation will be generated in the directories:

``<your-catkin-ws>/build/joint-control-pkgs/<package-name>/docs/html/``

When installing the packages with *catkin_make install*,
the documentation will install into the CATKIN_PACKAGE_SHARE_DESTINATION/doc destination.

[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_joints]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_joints
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[kinova_ros]: https://github.com/Kinovarobotics/kinova-ros
[common_sensors]: https://github.com/JenniferBuehler/common-sensors
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[roslint]: http://wiki.ros.org/roslint
[arm_components_name_manager]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/arm_components_name_manager
[convenience_math_functions]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/convenience_math_functions
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[joint-control-pkgs]: https://github.com/JenniferBuehler/joint-control-pkgs
[joint-control-pkgs-wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki 
[joint-control-pkgs-wiki-install]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/Install.md 
