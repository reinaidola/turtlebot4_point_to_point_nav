# turtlebot4_point_to_point_nav

# Description
This project is the implementation of an autonomous delivery robot system using TurtleBot4 and ROS, This system integrates all stages from Setup	&	Configuration,	Map	Generation,	dan	
Navigation.
The robot is tasked with delivering goods from Room 203 to the BRAIL Lobby on the 2nd floor of the Main Building of the Batam State Polytechnic. The robot performs localization, mapping, path planning, and autonomous navigation execution. The pick and place system is simulated using a buzzer/speaker with the following rules: 1 beep when the robot reaches the pick location (Room 203) and 2 beeps when the robot reaches the place location (BRAIL Lobby). 

# Step
**1. Creating Folder Workspace**
		
		mkdir kelompok4a_uts/src
		cd kelompok4a_uts/src

**2. Creating Packages and Dependencies**

	source /opt/ros/jazzy/setup.bash
	ros2 pkg create --build-type ament_cmake --node-name navkel4a navkel4a --dependencies rclcpp nav2_msgs rclcpp_action tf2

**3. Build Package**

	colcon build
After the build process is complete, the workspace environment can be activated using:

	source install/setup.bash

# Connecting form PC to TurtleBot4
**Connecting Via Ethernet**
Set the IP on the computer manually: (IP Address: 192.168.185.6; Netmask: 255.255.255.0; Gateway / Robot IP: 192.168.185.3) After that, open the terminal and perform SSH:

	ssh ubuntu@192.168.185.3

# Mapping (SLAM)
**Running SLAM**

	ros2 launch turtlebot4_navigation slam.launch.py

**Running Rviz**

	ros2 launch turtlebot4_viz view_navigation.launch.py

# Running Program 
**Running Node Program**

	ros2 run nav_kel4a nav_kel4a
